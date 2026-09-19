# Examples

Runnable programs in `examples/`. Run any of them with `go run ./examples/<name>`
from the repository root.

## `examples/simple`

Simplest possible quacker app: define a task, enqueue it, await the result.

[Source](https://github.com/KartikBazzad/quacker/blob/main/examples/simple/main.go) · `go run ./examples/simple`

<details><summary>main.go</summary>

```go
// Simplest possible quacker app: define a task, enqueue it, await the result.
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/kartikbazzad/quacker"
)

type Order struct {
	ID    string
	Total int
}

type Confirmation struct {
	OrderID   string
	Amount    int
	WaitedFor time.Duration
}

func main() {
	q, err := quacker.Open() // ephemeral in-memory state
	if err != nil {
		log.Fatal(err)
	}
	defer q.Close(context.Background())

	charge := quacker.NewTask("orders.charge", func(ctx context.Context, o Order) (Confirmation, error) {
		return Confirmation{OrderID: o.ID, Amount: o.Total}, nil
	})

	h, err := quacker.Enqueue(context.Background(), q, charge, Order{ID: "o-1", Total: 4200})
	if err != nil {
		log.Fatal(err)
	}

	conf, err := h.Result(context.Background())
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("charged %+v\n", conf)
}
```
</details>

## `examples/dag`

A workflow DAG: charge, then ship, then notify — with data flowing from step to step via dependency outputs.

[Source](https://github.com/KartikBazzad/quacker/blob/main/examples/dag/main.go) · `go run ./examples/dag`

<details><summary>main.go</summary>

```go
// A workflow DAG: charge, then ship, then notify — with data flowing from
// step to step via dependency outputs.
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/kartikbazzad/quacker"
)

type Order struct{ ID string }
type Receipt struct{ ChargeID string }
type Shipment struct{ Tracking string }

func main() {
	q, err := quacker.Open()
	if err != nil {
		log.Fatal(err)
	}
	defer q.Close(context.Background())

	charge := quacker.NewTask("charge", func(ctx context.Context, o Order) (Receipt, error) {
		return Receipt{ChargeID: "ch_" + o.ID}, nil
	})
	ship := quacker.NewTask("ship", func(ctx context.Context, o Order) (Shipment, error) {
		rec, err := quacker.DepOutput[Receipt](ctx, "charge") // upstream output
		if err != nil {
			return Shipment{}, err
		}
		return Shipment{Tracking: rec.ChargeID + "_track"}, nil
	}, quacker.Retries(2))
	notify := quacker.NewTask("notify", func(ctx context.Context, o Order) (string, error) {
		ship, _ := quacker.DepOutput[Shipment](ctx, "ship")
		return "email for " + o.ID + ": " + ship.Tracking, nil
	})

	wf := quacker.NewWorkflow("fulfill",
		quacker.Step("charge", charge),
		quacker.Step("ship", ship, "charge"),             // after charge
		quacker.Step("notify", notify, "charge", "ship"), // after both
	)

	h, err := quacker.EnqueueWorkflow[string](context.Background(), q, wf, Order{ID: "o-9"})
	if err != nil {
		log.Fatal(err)
	}
	out, err := h.Result(context.Background())
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(out)
}
```
</details>

## `examples/cron`

Cron and delayed triggers: a task that runs on a schedule, plus one-off delayed runs, cancellable while waiting.

[Source](https://github.com/KartikBazzad/quacker/blob/main/examples/cron/main.go) · `go run ./examples/cron`

<details><summary>main.go</summary>

```go
// Cron and delayed triggers: a task that runs on a schedule, plus one-off
// delayed runs, cancellable while waiting.
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/kartikbazzad/quacker"
)

type Report struct{ Day string }

func main() {
	q, err := quacker.Open()
	if err != nil {
		log.Fatal(err)
	}
	defer q.Close(context.Background())

	report := quacker.NewTask("send-report", func(ctx context.Context, r Report) (string, error) {
		log := quacker.TaskLogger(ctx)
		log.Info("generating report", "day", r.Day)
		return "report for " + r.Day, nil
	})

	// Standard 5-field specs and @descriptors both work; "@every" supports
	// sub-second intervals (e.g. "@every 250ms").
	if err := quacker.Cron(q, "nightly", "@every 2s", report, Report{Day: "yesterday"}); err != nil {
		log.Fatal(err)
	}

	// One-off delayed run.
	h, err := quacker.Enqueue(context.Background(), q, report, Report{Day: "today"},
		quacker.WithDelay(1*time.Second), quacker.WithPriority(5))
	if err != nil {
		log.Fatal(err)
	}

	for _, c := range q.Crons() {
		fmt.Printf("cron %s (%s) next fire: %s\n", c.Name, c.Spec, c.Next.Format(time.Kitchen))
	}

	out, err := h.Result(context.Background())
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(out)

	_ = q.RemoveCron("nightly")
}
```
</details>

## `examples/events`

In-process events: emit an event and every bound task runs with the event payload as its input.

[Source](https://github.com/KartikBazzad/quacker/blob/main/examples/events/main.go) · `go run ./examples/events`

<details><summary>main.go</summary>

```go
// In-process events: emit an event and every bound task runs with the event
// payload as its input.
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/kartikbazzad/quacker"
)

type OrderPlaced struct {
	ID    string
	Total int
}

func main() {
	q, err := quacker.Open()
	if err != nil {
		log.Fatal(err)
	}
	defer q.Close(context.Background())

	receipt := quacker.NewTask("orders.receipt", func(ctx context.Context, o OrderPlaced) (string, error) {
		return fmt.Sprintf("receipt for %s ($%d)", o.ID, o.Total), nil
	})
	notify := quacker.NewTask("orders.notify", func(ctx context.Context, o OrderPlaced) (string, error) {
		return "notified " + o.ID, nil
	})

	if err := quacker.On(q, "order.placed", receipt); err != nil {
		log.Fatal(err)
	}
	if err := quacker.On(q, "order.placed", notify); err != nil {
		log.Fatal(err)
	}

	n, err := q.Emit(context.Background(), "order.placed", OrderPlaced{ID: "o-1", Total: 4200})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("dispatched %d runs\n", n)

	time.Sleep(200 * time.Millisecond) // let the runs finish
	events, _ := q.Events(context.Background(), 10)
	for _, e := range events {
		fmt.Printf("event %s at %s: %s\n", e.Name, e.At.Format(time.Kitchen), e.Payload)
	}
}
```
</details>

## `examples/children`

Child runs: a parent task fans out to per-item child runs, and the lineage is visible through Execution/Runs.

[Source](https://github.com/KartikBazzad/quacker/blob/main/examples/children/main.go) · `go run ./examples/children`

<details><summary>main.go</summary>

```go
// Child runs: a parent task fans out to per-item child runs, and the lineage
// is visible through Execution/Runs.
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/kartikbazzad/quacker"
)

func main() {
	q, err := quacker.Open()
	if err != nil {
		log.Fatal(err)
	}
	defer q.Close(context.Background())

	process := quacker.NewTask("rows.process", func(ctx context.Context, row string) (string, error) {
		return "processed " + row, nil
	})

	importTask := quacker.NewTask("rows.import", func(ctx context.Context, rows []string) (int, error) {
		for _, row := range rows {
			// Runs independently, recorded as a child of this run.
			if _, err := quacker.EnqueueChild(ctx, q, process, row); err != nil {
				return 0, err
			}
		}
		return len(rows), nil
	})

	h, err := quacker.Enqueue(context.Background(), q, importTask, []string{"a", "b", "c"})
	if err != nil {
		log.Fatal(err)
	}
	if _, err := h.Result(context.Background()); err != nil {
		log.Fatal(err)
	}

	time.Sleep(300 * time.Millisecond) // let the children finish
	kids, err := q.Runs(context.Background(), quacker.RunFilter{ParentID: h.RunID()})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("parent queued %d children:\n", len(kids))
	for _, k := range kids {
		fmt.Printf("  %s %s\n", k.RunID, k.Status)
	}
}
```
</details>

## `examples/durable`

Durable execution: a task that sleeps and waits for an event without holding a worker slot, resuming where it left off with side effects that run exactly once.

[Source](https://github.com/KartikBazzad/quacker/blob/main/examples/durable/main.go) · `go run ./examples/durable`

<details><summary>main.go</summary>

```go
// Durable execution: a task that sleeps and waits for an event without
// holding a worker slot, resuming where it left off with side effects that
// run exactly once.
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/kartikbazzad/quacker"
)

func main() {
	q, err := quacker.Open()
	if err != nil {
		log.Fatal(err)
	}
	defer q.Close(context.Background())

	order := quacker.NewTask("orders.fulfill", func(ctx context.Context, id string) (string, error) {
		// RunOnce makes this side effect happen exactly once even though the
		// task replays from the top after each suspension.
		receipt, err := quacker.RunOnce(ctx, "reserve", func() (string, error) {
			return "reserved " + id, nil
		})
		if err != nil {
			return "", err
		}

		// Suspend for a while: no worker, queue, or key slot is held, and
		// with File storage this survives a process restart.
		if err := quacker.SleepDurable(ctx, 500*time.Millisecond); err != nil {
			return "", err
		}

		// Suspend until the payment event arrives (or time out).
		payment, err := quacker.WaitFor[string](ctx, "payment.received", 5*time.Second)
		if err != nil {
			return "", err
		}
		return receipt + " -> shipped (" + payment + ")", nil
	})

	h, err := quacker.Enqueue(context.Background(), q, order, "o-1")
	if err != nil {
		log.Fatal(err)
	}
	time.Sleep(200 * time.Millisecond)
	if snap, err := q.Execution(context.Background(), h.RunID()); err == nil {
		fmt.Printf("while sleeping: %s\n", snap.Steps[0].Status)
	}

	// Wait until the task has moved on to waiting for the event, then deliver
	// it (an event emitted before the wait registers does not count).
	for {
		snap, err := q.Execution(context.Background(), h.RunID())
		if err == nil && len(snap.Steps) == 1 && snap.Steps[0].WaitEvent == "payment.received" {
			break
		}
		time.Sleep(10 * time.Millisecond)
	}
	if _, err := q.Emit(context.Background(), "payment.received", "paid-42"); err != nil {
		log.Fatal(err)
	}

	out, err := h.Result(context.Background())
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(out)
}
```
</details>

## `examples/introspect`

Live introspection: watch a slow workflow's state change in real time while it keeps executing — nothing is paused or slowed down.

[Source](https://github.com/KartikBazzad/quacker/blob/main/examples/introspect/main.go) · `go run ./examples/introspect`

<details><summary>main.go</summary>

```go
// Live introspection: watch a slow workflow's state change in real time
// while it keeps executing — nothing is paused or slowed down.
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"time"

	"github.com/kartikbazzad/quacker"
)

type Job struct{ Name string }

func main() {
	q, err := quacker.Open(
		quacker.WithQueue("workers", 2),
	)
	if err != nil {
		log.Fatal(err)
	}
	defer q.Close(context.Background())

	process := quacker.NewTask("process", func(ctx context.Context, j Job) (string, error) {
		quacker.TaskLogger(ctx).Info("working", "job", j.Name)
		time.Sleep(300 * time.Millisecond)
		return "done:" + j.Name, nil
	}, quacker.Queue("workers"))

	wf := quacker.NewWorkflow[Job]("pipeline",
		quacker.Step("process", process),
		quacker.Step("audit", process, "process"),
	)
	h, err := quacker.EnqueueWorkflow[string](context.Background(), q, wf, Job{Name: "demo"})
	if err != nil {
		log.Fatal(err)
	}

	// 1) Live transition stream — push, no polling.
	events, stop := q.Subscribe(h.RunID())
	defer stop()
	go func() {
		for ev := range events {
			what := ev.Step
			if what == "" {
				what = "run"
			}
			fmt.Printf("  event: %-8s %-10s -> %s\n", what, ev.From, ev.To)
		}
	}()

	// 2) Point-in-time snapshots — safe to hammer while workers write.
	ticker := time.NewTicker(120 * time.Millisecond)
	defer ticker.Stop()
	result := make(chan error, 1)
	go func() { _, err := h.Result(context.Background()); result <- err }()
	for done := false; !done; {
		select {
		case err := <-result:
			if err != nil {
				log.Fatal(err)
			}
			done = true
		case <-ticker.C:
			snap, err := q.Execution(context.Background(), h.RunID())
			if err != nil {
				log.Fatal(err)
			}
			b, _ := json.Marshal(snap)
			fmt.Printf("  snapshot: %s\n", b)
			m, _ := q.Metrics(context.Background())
			fmt.Printf("  metrics:  %+v\n", m.Runs)
		}
	}

	snap, _ := q.Execution(context.Background(), h.RunID())
	fmt.Printf("final: %s (steps: %d)\n", snap.Status, len(snap.Steps))
	logs, _ := q.Logs(context.Background(), h.RunID(), 10)
	for _, l := range logs {
		fmt.Printf("  log: [%s] %s\n", l.Level, l.Message)
	}
}
```
</details>

## `examples/dagsvg`

DAG visualization: run a workflow, then emit its current step graph as JSON and as a standalone SVG file.

[Source](https://github.com/KartikBazzad/quacker/blob/main/examples/dagsvg/main.go) · `go run ./examples/dagsvg`

<details><summary>main.go</summary>

```go
// DAG visualization: run a workflow, then emit its current step graph as
// JSON and as a standalone SVG file.
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"os"

	"github.com/kartikbazzad/quacker"
)

func main() {
	q, err := quacker.Open()
	if err != nil {
		log.Fatal(err)
	}
	defer q.Close(context.Background())

	charge := quacker.NewTask("charge", func(ctx context.Context, in string) (string, error) {
		return "charged " + in, nil
	})
	ship := quacker.NewTask("ship", func(ctx context.Context, in string) (string, error) {
		return "", errors.New("carrier unavailable") // makes the DAG colourful
	})
	notify := quacker.NewTask("notify", func(ctx context.Context, in string) (string, error) {
		return "notified", nil
	})

	wf := quacker.NewWorkflow[string]("fulfill",
		quacker.Step("charge", charge),
		quacker.Step("ship", ship, "charge"),
		quacker.Step("notify", notify, "ship"),
	)
	h, err := quacker.EnqueueWorkflow[string](context.Background(), q, wf, "order-42")
	if err != nil {
		log.Fatal(err)
	}
	_, _ = h.Result(context.Background()) // expected to fail at "ship"

	// The current state of the whole DAG, as JSON...
	js, err := q.DAGJSON(context.Background(), h.RunID())
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(string(js))

	// ...and as an SVG image.
	svg, err := q.DAGSVG(context.Background(), h.RunID())
	if err != nil {
		log.Fatal(err)
	}
	const path = "dag.svg"
	if err := os.WriteFile(path, svg, 0o644); err != nil {
		log.Fatal(err)
	}
	fmt.Printf("wrote %s (%d bytes)\n", path, len(svg))
}
```
</details>
