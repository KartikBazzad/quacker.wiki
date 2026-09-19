# API reference

The public surface of `package quacker`, generated from the source's
doc comments.

Package quacker is an embeddable task and workflow orchestration engine —
a single-process alternative to Hatchet. State lives in in-memory SQLite
(or a file, if you want durability), tasks are plain Go functions, and
execution state is readable at any moment without pausing execution:

	q := quacker.Open()  // ephemeral in-memory state
	task := quacker.NewTask("greet", func(ctx context.Context, in Input) (string, error) {
	    return "hi " + in.Name, nil
	})
	h, _ := quacker.Enqueue(ctx, q, task, Input{Name: "world"})
	out, _ := h.Result(ctx)
	snap, _ := q.Execution(ctx, h.RunID()) // QUEUED/RUNNING/... at any instant


## Types

### `Backoff`

```go
type Backoff = engine.Backoff
```

Backoff configures retry delays. A zero value is not "no delay": empty
fields fall back to the library defaults (base 500ms, factor 2, cap 30s,
no jitter) — use Exponential or Constant (or set fields) for real policies.


#### `Constant`

```go
func Constant(d time.Duration) Backoff
```

Constant returns a fixed retry delay with no jitter.


#### `Exponential`

```go
func Exponential(base time.Duration) Backoff
```

Exponential returns a backoff that doubles from base, capped at 30s, with
the default 10% upward jitter.


### `CronInfo`

```go
type CronInfo struct {
	Name	string		`json:"name"`
	Spec	string		`json:"spec"`
	Task	string		`json:"task"`
	Next	time.Time	`json:"next"`
}
```

CronInfo describes a registered cron trigger.


### `DAG`

```go
type DAG struct {
	RunID		string		`json:"run_id"`
	Workflow	string		`json:"workflow"`
	Kind		Kind		`json:"kind"`
	Status		Status		`json:"status"`
	Queue		string		`json:"queue"`
	Nodes		[]DAGNode	`json:"nodes"`
	Edges		[]DAGEdge	`json:"edges"`
}
```

DAG is a run's step graph with the current state of every node. It is a
point-in-time snapshot: reads never pause execution, so a later call sees
later states.


#### `DAG.JSON`

```go
func (d *DAG) JSON() ([]byte, error)
```

JSON renders the DAG (with current state) as indented JSON.


#### `DAG.SVG`

```go
func (d *DAG) SVG() []byte
```

SVG renders the DAG as a standalone SVG document.


### `DAGEdge`

```go
type DAGEdge struct {
	From	string	`json:"from"`
	To	string	`json:"to"`
}
```

DAGEdge is a dependency edge: From must succeed before To runs.


### `DAGNode`

```go
type DAGNode struct {
	Name	string	`json:"name"`
	// Task is the registered task that executes the step (differs from Name
	// for named workflow steps).
	Task		string		`json:"task,omitempty"`
	Status		Status		`json:"status"`
	Deps		[]string	`json:"deps,omitempty"`
	Attempts	int		`json:"attempts"`
	MaxAttempts	int		`json:"max_attempts"`
	Error		string		`json:"error,omitempty"`
}
```

DAGNode is one step of a run's DAG with its current state.


### `DebugRecord`

```go
type DebugRecord = engine.DebugRecord
```

DebugRecord is one engine debug log line, streamed via DebugLogs.


### `EnqueueOption`

```go
type EnqueueOption func(*enqueueConfig)
```

EnqueueOption configures a single enqueued run.


#### `WithDelay`

```go
func WithDelay(d time.Duration) EnqueueOption
```

WithDelay schedules the run to start at least d from now.


#### `WithPriority`

```go
func WithPriority(p int64) EnqueueOption
```

WithPriority orders the run ahead of lower-priority work in the same
queue. Higher numbers run first.


#### `WithRunAt`

```go
func WithRunAt(t time.Time) EnqueueOption
```

WithRunAt schedules the run to start no earlier than t.


### `Event`

```go
type Event struct {
	RunID	string		`json:"run_id"`
	Step	string		`json:"step,omitempty"`	// empty for run-level transitions
	From	Status		`json:"from"`
	To	Status		`json:"to"`
	At	time.Time	`json:"at"`
	Error	string		`json:"error,omitempty"`
}
```

Event is a live status transition delivered by Subscribe.


### `EventRecord`

```go
type EventRecord struct {
	Name	string		`json:"name"`
	Payload	json.RawMessage	`json:"payload,omitempty"`
	At	time.Time	`json:"at"`
}
```

EventRecord is one persisted emit, returned by Events.


### `Execution`

```go
type Execution struct {
	RunID		string		`json:"run_id"`
	Workflow	string		`json:"workflow"`
	Kind		Kind		`json:"kind"`
	Status		Status		`json:"status"`
	Queue		string		`json:"queue"`
	Priority	int64		`json:"priority"`
	Attempts	int		`json:"attempts"`
	MaxAttempts	int		`json:"max_attempts"`
	Input		json.RawMessage	`json:"input,omitempty"`
	Output		json.RawMessage	`json:"output,omitempty"`
	Error		string		`json:"error,omitempty"`
	// Key mirrors the first step's concurrency key (per-step keys in
	// workflows may differ).
	Key	string	`json:"key,omitempty"`
	// TraceParent is the W3C traceparent captured at enqueue ("" without
	// tracing), for correlating this run with your traces.
	TraceParent	string		`json:"trace_parent,omitempty"`
	RunAt		time.Time	`json:"run_at"`
	CreatedAt	time.Time	`json:"created_at"`
	StartedAt	time.Time	`json:"started_at,omitempty"`
	CompletedAt	time.Time	`json:"completed_at,omitempty"`
	Steps		[]StepState	`json:"steps"`
	// Children are runs enqueued from inside this run (via EnqueueChild),
	// oldest first. They run independently; the parent does not wait for them.
	Children	[]RunSummary	`json:"children,omitempty"`
}
```

Execution is a consistent point-in-time view of a run. Reads never pause
task execution.


### `Handler`

```go
type Handler = engine.Handler
```

Handler is a task body at the engine's JSON level: it receives the step
context and the JSON input and returns the JSON output. Middleware wraps
Handlers.


### `Kind`

```go
type Kind string
```

Kind distinguishes single-task runs from workflow runs.


#### `KindTask, KindWorkflow`

```go
const (
	KindTask	Kind	= store.KindTask
	KindWorkflow	Kind	= store.KindWorkflow
)
```

### `LogEntry`

```go
type LogEntry struct {
	RunID	string		`json:"run_id"`
	Step	string		`json:"step"`
	At	time.Time	`json:"at"`
	Level	string		`json:"level"`
	Message	string		`json:"message"`
}
```

LogEntry is one task log line captured via TaskLogger.


### `Metrics`

```go
type Metrics struct {
	Runs	map[Status]int64	`json:"runs"`
	Queues	map[string]QueueStats	`json:"queues"`
}
```

Metrics is a global state snapshot.


### `MetricsSnapshot`

```go
type MetricsSnapshot = Metrics
```

MetricsSnapshot is the value handed to the WithMetricsFunc callback; it has
the same shape as Metrics.


### `Middleware`

```go
type Middleware = engine.Middleware
```

Middleware decorates task execution. Compose with WithMiddleware /
Quacker.Use (engine-wide) or Wrap (per task). The first middleware
registered is the outermost: global middlewares run before per-task ones,
which run before the task body. A middleware may short-circuit by
returning without calling next.

Inside a middleware the step identity is available via StepFromContext,
dependency outputs via DepOutput, and task logs can be redirected with
WithLogSink:

	q.Use(func(next quacker.Handler) quacker.Handler {
	    return func(ctx context.Context, in json.RawMessage) (json.RawMessage, error) {
	        started := time.Now()
	        ctx = quacker.WithLogSink(ctx, myLogStore)
	        out, err := next(ctx, in)
	        observe(quacker.RunIDFromContext(ctx), time.Since(started), err)
	        return out, err
	    }
	})


### `Option`

```go
type Option func(*config)
```

Option configures Open.


#### `WithCheckpointInterval`

```go
func WithCheckpointInterval(d time.Duration) Option
```

WithCheckpointInterval sets how often WAL-backed storage (Ephemeral,
File) runs a passive wal_checkpoint to bound WAL growth. The checkpoint
never blocks readers or the writer. <=0 uses the 60s default; values
below 10ms are clamped to 10ms. Memory storage has no WAL and never
checkpoints.


#### `WithLeaseTTL`

```go
func WithLeaseTTL(d time.Duration) Option
```

WithLeaseTTL sets how long a claimed step's lease lasts before a reaper may
requeue it (multi-instance leases only). Keep it comfortably longer than a
scheduler stall; a running step's lease is extended by a heartbeat at a
third of this interval. Default 30s.


#### `WithLogStorage`

```go
func WithLogStorage(enabled bool) Option
```

WithLogStorage enables the built-in SQLite task-log store (and q.Logs).
It is off by default so a long-lived engine does not grow logs it never
reads; when off, lines go to the base sink (engine logger unless
WithTaskLogSink is set). When on and no custom sink is set, logs persist
to SQLite only. Log lines are written through the same batched path as
before.


#### `WithLogger`

```go
func WithLogger(l *slog.Logger) Option
```

WithLogger sets the engine logger (default slog.Default()).


#### `WithMetricsFunc`

```go
func WithMetricsFunc(fn func(*Metrics)) Option
```

WithMetricsFunc registers a callback invoked with a fresh snapshot every
WithMetricsInterval (default 15s). Panics in the callback are recovered
and logged. The callback should not block for long; it runs on its own
goroutine and never delays the scheduler.


#### `WithMetricsInterval`

```go
func WithMetricsInterval(d time.Duration) Option
```

WithMetricsInterval sets how often the metrics callback runs. <=0 uses the
15s default; values below 100ms are clamped to 100ms. Without
WithMetricsFunc no loop is started.


#### `WithMiddleware`

```go
func WithMiddleware(mw ...Middleware) Option
```

WithMiddleware registers engine-wide middleware, applied outside every
task's own Wrap middleware. The first registered is outermost.


#### `WithPollInterval`

```go
func WithPollInterval(d time.Duration) Option
```

WithPollInterval sets how often the scheduler scans for due work. Enqueues
and retries wake the scheduler immediately, so the interval only bounds
how late a delayed run can start after its run_at passes. Default 50ms.


#### `WithQueue`

```go
func WithQueue(name string, concurrency int) Option
```

WithQueue sets a queue's maximum concurrency. Queues that are never
configured run with a default concurrency of 10.


#### `WithRate`

```go
func WithRate(queue string, n int, per time.Duration) Option
```

WithRate caps how many runs a queue may start per window — a sliding
window counted over claim timestamps, so the cap survives a File-mode
restart instead of allowing a fresh-process burst. The scheduler simply
holds due work QUEUED while the window is full; nothing is rejected.
n<=0 disables the cap; per<=0 is treated as one second.


#### `WithRetention`

```go
func WithRetention(p RetentionPolicy) Option
```

WithRetention enables automatic purging of terminal runs older than the
policy's OlderThan, on its own interval. Purging is storage-agnostic and
bounds growth in every mode (Memory included). OlderThan must be > 0 for
the loop to act; interval defaults to one minute.


#### `WithStorage`

```go
func WithStorage(s Storage) Option
```

WithStorage selects the storage backend (default Ephemeral).


#### `WithTaskLogSink`

```go
func WithTaskLogSink(fn func(LogEntry)) Option
```

WithTaskLogSink sets the base destination for task log lines, replacing
the default engine-logger sink. It composes with WithLogStorage(true),
which adds SQLite persistence in addition. A nil fn is ignored.


#### `WithTracerProvider`

```go
func WithTracerProvider(tp trace.TracerProvider) Option
```

WithTracerProvider enables OpenTelemetry tracing: a span per enqueue, one
per step execution (a new root linked to the enqueue span, the standard
async shape), and one per emit. The library imports only the OTel API —
pass the provider from your SDK/exporter setup, or omit this to disable
tracing entirely (no overhead). When enabled, the W3C traceparent active at
enqueue is persisted on the run, so execution links back across restarts.


#### `WithWorkerID`

```go
func WithWorkerID(id string) Option
```

WithWorkerID sets this engine's identity for multi-instance step leases.
Must be unique per running engine against a shared database; empty generates
one. Only meaningful for leases backends (Postgres).


#### `WithWorkerLabels`

```go
func WithWorkerLabels(labels ...string) Option
```

WithWorkerLabels declares this engine's worker labels. It claims a task's
steps only when their WithLabels set is a subset of these; an engine with
no labels claims only unlabeled tasks. Use it to route work to the workers
that can run it (e.g. "gpu", "linux").


### `PurgeOptions`

```go
type PurgeOptions struct {
	// OlderThan is how long a terminal run must have been finished before it
	// is eligible. Required (> 0). Purging is storage-agnostic: it bounds
	// growth in every mode, including Memory.
	OlderThan	time.Duration
	// Statuses restricts the purge to these terminal statuses; empty means
	// all four. A non-terminal status returns ErrNonTerminalPurge.
	Statuses	[]Status
	// KeepLogs retains the logs of purged runs (and skips the orphan sweep).
	// The default (false) deletes them with the run.
	KeepLogs	bool
	// BatchSize bounds rows deleted per transaction. <= 0 uses 500.
	BatchSize	int
}
```

PurgeOptions selects terminal runs to delete with Quacker.Purge.


### `PurgeResult`

```go
type PurgeResult = store.PurgeResult
```

PurgeResult reports how many rows a purge removed.


### `Quacker`

```go
type Quacker struct {
	// contains filtered or unexported fields
}
```

Quacker is an embedded orchestration engine. Create with Open; safe for
concurrent use.


#### `Open`

```go
func Open(opts ...Option) (*Quacker, error)
```

Open starts an engine. State is stored per WithStorage (default
Ephemeral: a temp-file WAL database deleted on Close).


#### `Quacker.Cancel`

```go
func (q *Quacker) Cancel(runID string) error
```

Cancel cancels a run. Queued/blocked steps become CANCELLED immediately;
running steps have their contexts cancelled. Waiters receive
ErrRunCancelled. Cancelling an unknown or finished run is a no-op.


#### `Quacker.Close`

```go
func (q *Quacker) Close(ctx context.Context) error
```

Close shuts down gracefully: no new work is claimed, in-flight tasks drain
until ctx expires (30s if ctx has no deadline), leftovers are marked
INTERRUPTED, and pending Results return ErrRunInterrupted. Ephemeral and
Memory storage are deleted; File storage is kept for the next Open.


#### `Quacker.Crons`

```go
func (q *Quacker) Crons() []CronInfo
```

Crons lists registered cron triggers.


#### `Quacker.DAG`

```go
func (q *Quacker) DAG(ctx context.Context, runID string) (*DAG, error)
```

DAG returns the step graph of a run with the current state of every node.
For a single-task run it is one node with no edges. Returns ErrNotFound for
an unknown run.


#### `Quacker.DAGJSON`

```go
func (q *Quacker) DAGJSON(ctx context.Context, runID string) ([]byte, error)
```

DAGJSON returns a run's DAG, with the current state of every step, as
indented JSON — easy to persist or expose over HTTP.


#### `Quacker.DAGSVG`

```go
func (q *Quacker) DAGSVG(ctx context.Context, runID string) ([]byte, error)
```

DAGSVG returns a run's DAG rendered as a standalone SVG document: steps as
status-coloured boxes in dependency order, edges as arrows.


#### `Quacker.DebugLogger`

```go
func (q *Quacker) DebugLogger() *slog.Logger
```

DebugLogger returns a logger whose records join the engine's debug stream.
Use it to interleave your own diagnostics with the engine's.


#### `Quacker.DebugLogs`

```go
func (q *Quacker) DebugLogs() <-chan DebugRecord
```

DebugLogs returns a bounded stream of engine debug records — claims,
retries, suspensions, run completions, and anything logged through
DebugLogger — so the engine can be observed without serving HTTP:

	for rec := range q.DebugLogs() {
	    fmt.Println(rec.Level, rec.Message, rec.Attrs)
	}

The stream drops records when the consumer falls behind (it never blocks
the engine) and closes on Close, ending a range. Only one consumer should
read it; use Subscribe for a lossless-per-subscriber transition stream.


#### `Quacker.Emit`

```go
func (q *Quacker) Emit(ctx context.Context, event string, payload any) (int, error)
```

Emit persists an event and dispatches it to every bound task, one run each,
returning how many runs were enqueued. payload is marshaled as JSON (a
json.RawMessage is used as-is) and becomes each task's input; a payload
that does not decode to a bound task's input type fails that run at
execution, like any other input. Delivery is best-effort and in-process:
unbound events still persist, but a crash between the persist and the
enqueues can lose those dispatches.


#### `Quacker.Events`

```go
func (q *Quacker) Events(ctx context.Context, limit int) ([]EventRecord, error)
```

Events lists up to limit recent emitted events, newest first.


#### `Quacker.Execution`

```go
func (q *Quacker) Execution(ctx context.Context, runID string) (*Execution, error)
```

Execution returns a snapshot of a run. Safe to call at any moment: it reads
through the read-only connection pool and never blocks (or is blocked by)
the workers' write path. The run row is read before its steps and step
statuses only advance forward, so a terminal run is never shown with
non-terminal steps. Returns ErrNotFound for unknown runs.

For workflow runs, Attempts counts total step attempts across the DAG and
MaxAttempts mirrors the first step's setting; per-step values are on Steps.


#### `Quacker.Logs`

```go
func (q *Quacker) Logs(ctx context.Context, runID string, limit int) ([]LogEntry, error)
```

Logs returns up to limit task log lines for a run, oldest first. Lines are
emitted with TaskLogger inside task functions and are batched (~50ms), so
very recent lines may lag slightly.


#### `Quacker.Metrics`

```go
func (q *Quacker) Metrics(ctx context.Context) (*Metrics, error)
```

Metrics returns run counts by status and per-queue depths.


#### `Quacker.Purge`

```go
func (q *Quacker) Purge(ctx context.Context, opts PurgeOptions) (PurgeResult, error)
```

Purge deletes terminal runs older than opts.OlderThan, along with their
steps and (unless KeepLogs) their logs, in batches. It is safe to call
while work is running: a run is never eligible while any of its steps is
still RUNNING. Use it to bound a long-lived process's growth.


#### `Quacker.RemoveCron`

```go
func (q *Quacker) RemoveCron(name string) error
```

RemoveCron deletes a cron trigger.


#### `Quacker.Runs`

```go
func (q *Quacker) Runs(ctx context.Context, f RunFilter) ([]RunSummary, error)
```

Runs lists runs matching the filter, newest first.


#### `Quacker.SetQueue`

```go
func (q *Quacker) SetQueue(name string, concurrency int)
```

SetQueue adjusts a queue's concurrency at runtime.


#### `Quacker.SetRateLimit`

```go
func (q *Quacker) SetRateLimit(name string, n int, window time.Duration)
```

SetRateLimit adjusts a queue's start-rate cap at runtime — at most n runs
started per sliding window. n<=0 disables the cap; window<=0 is one second.


#### `Quacker.Subscribe`

```go
func (q *Quacker) Subscribe(runID string) (<-chan Event, func())
```

Subscribe returns a channel of live status transitions for runID (pass ""
to observe all runs) and a cancel function that stops the stream and closes
the channel. Events are dropped rather than delivered late if a consumer
stalls — use Execution for an authoritative snapshot.


#### `Quacker.Use`

```go
func (q *Quacker) Use(mw ...Middleware)
```

Use appends engine-wide middleware at runtime; safe before or after work
starts. The first registered middleware is the outermost wrapper.


### `QueueStats`

```go
type QueueStats struct {
	Queued		int64	`json:"queued"`
	Running		int64	`json:"running"`
	Blocked		int64	`json:"blocked"`
	Suspended	int64	`json:"suspended"`
}
```

QueueStats is a per-queue depth snapshot.


### `RetentionPolicy`

```go
type RetentionPolicy struct {
	// OlderThan must be > 0 for the loop to act.
	OlderThan	time.Duration
	// Statuses restricts which terminal statuses may be purged; empty means
	// all of them.
	Statuses	[]Status
	// KeepLogs retains the logs of purged runs.
	KeepLogs	bool
	// Interval is how often the purge runs; <= 0 uses one minute (min 1s).
	Interval	time.Duration
}
```

RetentionPolicy configures automatic purging via WithRetention.


### `RunError`

```go
type RunError struct {
	RunID	string
	Status	Status
	Message	string
}
```

RunError is returned by RunHandle.Result when a run fails.


#### `RunError.Error`

```go
func (e *RunError) Error() string
```

### `RunFilter`

```go
type RunFilter struct {
	Status		Status
	Queue		string
	Workflow	string
	// ParentID limits the result to a run's children.
	ParentID	string
	Limit		int
	Offset		int
}
```

RunFilter selects runs for Runs.


### `RunHandle`

```go
type RunHandle[O any] struct {
	// contains filtered or unexported fields
}
```

RunHandle tracks an enqueued run.


#### `Enqueue`

```go
func Enqueue[I any, O any](ctx context.Context, q *Quacker, t *Task[I, O], input I, opts ...EnqueueOption) (*RunHandle[O], error)
```

Enqueue enqueues one run of task with input.


#### `EnqueueBatch`

```go
func EnqueueBatch[I any, O any](ctx context.Context, q *Quacker, t *Task[I, O], inputs []I, opts ...EnqueueOption) ([]*RunHandle[O], error)
```

EnqueueBatch enqueues one run of task per input in a single write
transaction, returning handles in input order. It is all-or-nothing: a
validation or insert failure creates no runs. Use it to fan out many runs
cheaply instead of calling Enqueue in a loop.


#### `EnqueueChild`

```go
func EnqueueChild[I any, O any](ctx context.Context, q *Quacker, t *Task[I, O], input I, opts ...EnqueueOption) (*RunHandle[O], error)
```

EnqueueChild enqueues one run of task as a child of the run currently
executing (from RunIDFromContext). It is only valid inside a task or
workflow step; the child runs independently (no implicit join), and
Execution exposes it under Children.


#### `EnqueueWorkflow`

```go
func EnqueueWorkflow[O any, I any](ctx context.Context, q *Quacker, wf *Workflow[I], input I, opts ...EnqueueOption) (*RunHandle[O], error)
```

EnqueueWorkflow enqueues a workflow run. All steps receive input; the
handle's Result decodes the output of the last declared step, so callers
specify O explicitly while I is inferred from the workflow:

	h, err := quacker.EnqueueWorkflow[Shipment](ctx, q, wf, order)


#### `EnqueueWorkflowChild`

```go
func EnqueueWorkflowChild[O any, I any](ctx context.Context, q *Quacker, wf *Workflow[I], input I, opts ...EnqueueOption) (*RunHandle[O], error)
```

EnqueueWorkflowChild enqueues a workflow run as a child of the currently
executing run. Only valid inside a task or workflow step.


#### `RunHandle.Done`

```go
func (h *RunHandle[O]) Done() <-chan struct{}
```

Done returns a channel closed when the run reaches a terminal status.


#### `RunHandle.Result`

```go
func (h *RunHandle[O]) Result(ctx context.Context) (O, error)
```

Result waits for the run to finish and decodes its output. A failed run
returns a *RunError; a cancelled run returns ErrRunCancelled.


#### `RunHandle.RunID`

```go
func (h *RunHandle[O]) RunID() string
```

RunID returns the run's stable identifier.


### `RunSummary`

```go
type RunSummary struct {
	RunID		string		`json:"run_id"`
	Workflow	string		`json:"workflow"`
	Kind		Kind		`json:"kind"`
	Status		Status		`json:"status"`
	Queue		string		`json:"queue"`
	Priority	int64		`json:"priority"`
	Error		string		`json:"error,omitempty"`
	ParentID	string		`json:"parent_id,omitempty"`
	CreatedAt	time.Time	`json:"created_at"`
	StartedAt	time.Time	`json:"started_at,omitempty"`
	CompletedAt	time.Time	`json:"completed_at,omitempty"`
}
```

RunSummary is a run without payloads, for list views.


### `Status`

```go
type Status string
```

Status is the lifecycle state of a run or step.


#### `StatusQueued, StatusRunning, StatusBlocked, StatusSuspended, StatusSucceeded, StatusFailed, StatusCancelled, StatusInterrupted`

```go
const (
	StatusQueued		Status	= store.StatusQueued
	StatusRunning		Status	= store.StatusRunning
	StatusBlocked		Status	= store.StatusBlocked
	StatusSuspended		Status	= store.StatusSuspended
	StatusSucceeded		Status	= store.StatusSucceeded
	StatusFailed		Status	= store.StatusFailed
	StatusCancelled		Status	= store.StatusCancelled
	StatusInterrupted	Status	= store.StatusInterrupted
)
```

### `StepContext`

```go
type StepContext = engine.StepContext
```

StepContext identifies the currently executing step inside a task function.


#### `StepFromContext`

```go
func StepFromContext(ctx context.Context) (StepContext, bool)
```

StepFromContext returns the executing step's identity inside a task
function (ok=false otherwise).


### `StepDef`

```go
type StepDef[I any] struct {
	// contains filtered or unexported fields
}
```

StepDef declares one step of a workflow. Create with Step.


#### `Step`

```go
func Step[I any, O any](name string, t *Task[I, O], deps ...string) StepDef[I]
```

Step declares a workflow step running task t (which takes the workflow
input type I). Optional deps name steps that must succeed first; a step
with dependencies stays BLOCKED until all of them succeed.


### `StepState`

```go
type StepState struct {
	Name	string	`json:"name"`
	// Task is the registered task that executes the step; it differs from
	// Name for named workflow steps.
	Task	string		`json:"task,omitempty"`
	Status	Status		`json:"status"`
	Deps	[]string	`json:"deps,omitempty"`
	// Key is the step's concurrency key (empty when unkeyed). Steps
	// sharing a key run at most KeyConcurrency at a time.
	Key		string		`json:"key,omitempty"`
	Attempts	int		`json:"attempts"`
	MaxAttempts	int		`json:"max_attempts"`
	Timeout		time.Duration	`json:"timeout,omitempty"`
	Input		json.RawMessage	`json:"input,omitempty"`
	Output		json.RawMessage	`json:"output,omitempty"`
	Error		string		`json:"error,omitempty"`
	RunAt		time.Time	`json:"run_at"`
	CreatedAt	time.Time	`json:"created_at"`
	StartedAt	time.Time	`json:"started_at,omitempty"`
	CompletedAt	time.Time	`json:"completed_at,omitempty"`
	// WaitEvent is the event a SUSPENDED step awaits ("" for a sleep or a
	// non-suspended step); ResumeAt is when a sleeping/suspended step becomes
	// claimable again (zero for event-only waits).
	WaitEvent	string		`json:"wait_event,omitempty"`
	ResumeAt	time.Time	`json:"resume_at,omitempty"`
	// Labels are the worker labels the step requires (empty = any engine).
	Labels	[]string	`json:"labels,omitempty"`
}
```

StepState is a point-in-time snapshot of one step.


### `Storage`

```go
type Storage struct {
	// contains filtered or unexported fields
}
```

Storage selects where run state lives. Construct with Memory, Ephemeral,
File, or Postgres.


#### `Ephemeral`

```go
func Ephemeral() Storage
```

Ephemeral keeps state in a temporary WAL-backed database that is deleted
on Close. Durability semantics are identical to Memory (nothing survives
the process), but readers never block the write path. This is the default.


#### `File`

```go
func File(path string) Storage
```

File persists state to path (WAL mode) so runs survive restarts. Runs
interrupted by a previous process are handled according to
RecoverRunningOnBoot.


#### `Memory`

```go
func Memory() Storage
```

Memory keeps all state in a pure in-memory SQLite database. Nothing is
written to the filesystem and everything is lost on Close. Note: SQLite
:memory: databases cannot use WAL journaling, so under heavy write load
introspection reads may briefly wait for an in-flight write transaction.


#### `Postgres`

```go
func Postgres(dsn string) Storage
```

Postgres persists state to the database at dsn. It requires importing the
driver package for its side effect:

	import _ "github.com/kartikbazzad/quacker/postgres"

Without that import, Open fails with a clear "backend not registered" error.
Single-instance only for now: boot recovery and shutdown assume one engine
owns the database; multi-instance leases are a later phase.


#### `Storage.RecoverRunningOnBoot`

```go
func (s Storage) RecoverRunningOnBoot(requeue bool) Storage
```

RecoverRunningOnBoot configures startup recovery for File storage: when
true (default) runs left RUNNING/INTERRUPTED by a previous process are
re-queued; when false they are marked FAILED.


### `Task`

```go
type Task[I, O any] struct {
	// contains filtered or unexported fields
}
```

Task is a named, typed unit of work. Create with NewTask; the same value
is used to enqueue runs, register for restart recovery, and attach crons.


#### `NewTask`

```go
func NewTask[I, O any](name string, fn func(ctx context.Context, in I) (O, error), opts ...TaskOption) *Task[I, O]
```

NewTask creates a task named name. Names must be unique per process and
are persisted with run state, so they are part of the storage format:
renaming a task orphans its in-flight runs.


#### `Task.Name`

```go
func (t *Task[I, O]) Name() string
```

Name returns the task's registered name.


### `TaskOption`

```go
type TaskOption func(*taskConfig)
```

TaskOption configures a Task.


#### `BackoffPolicy`

```go
func BackoffPolicy(b Backoff) TaskOption
```

Backoff sets the retry delay policy (default: exponential from 500ms,
capped at 30s, with 10% jitter).


#### `Queue`

```go
func Queue(name string) TaskOption
```

Queue routes the task to a named queue with its own concurrency limit.
Default: "default".


#### `Retries`

```go
func Retries(n int) TaskOption
```

Retries sets how many times a failed attempt is retried (maxAttempts =
retries + 1). Default: no retries.


#### `Timeout`

```go
func Timeout(d time.Duration) TaskOption
```

Timeout bounds each attempt. A timed-out attempt is treated like any other
failure (retried when retries remain). Default: no timeout.


#### `WithKey`

```go
func WithKey[I any](fn func(I) string) TaskOption
```

WithKey extracts a concurrency key from the task input. Steps sharing a
key are capped at WithKeyConcurrency (default 1) simultaneous executions
across all queues — the scheduler holds a due step QUEUED until its key
has a free slot. The cap is enforced by counting RUNNING rows at claim
time, so it survives restarts and needs no per-key bookkeeping. A task
without WithKey is never key-gated; a key function returning "" leaves
that run unkeyed.


#### `WithKeyConcurrency`

```go
func WithKeyConcurrency(n int) TaskOption
```

WithKeyConcurrency sets how many runs sharing one WithKey may execute
concurrently (default 1 = strict serialization per key). Meaningless
without WithKey; values <1 are treated as 1.


#### `WithLabels`

```go
func WithLabels(labels ...string) TaskOption
```

WithLabels requires worker labels for this task: only an engine opened with
WithWorkerLabels covering all of them claims its steps (labels are a
subset — an engine with extra labels may still run it). Without a matching
engine the runs stay QUEUED. No labels means any engine.


#### `Wrap`

```go
func Wrap(mw ...Middleware) TaskOption
```

Wrap attaches per-task middleware around this task's body. Engine-wide
middleware (WithMiddleware / Quacker.Use) still wraps the result, so the
order is global → per-task → body.


### `Workflow`

```go
type Workflow[I any] struct {
	// contains filtered or unexported fields
}
```

Workflow is a DAG of steps sharing one input. Steps run as soon as their
dependencies succeed; the run output is the output of the last declared
step. If any step exhausts its retries the run fails and remaining steps
are cancelled.


#### `NewWorkflow`

```go
func NewWorkflow[I any](name string, steps ...StepDef[I]) *Workflow[I]
```

NewWorkflow creates a workflow from step declarations. Step names must be
unique and dependencies must form a DAG (cycles are rejected at enqueue).


#### `Workflow.Name`

```go
func (w *Workflow[I]) Name() string
```

Name returns the workflow's registered name.


## Functions

### `Cron`

```go
func Cron[I any, O any](q *Quacker, name, spec string, t *Task[I, O], input I) error
```

Cron registers a trigger that enqueues task with input on the cron spec
(standard 5-field syntax plus descriptors like "@hourly" and "@every 5m").
Crons are in-memory: re-register at startup, ideally before Open resumes
work.


### `DepOutput`

```go
func DepOutput[T any](ctx context.Context, name string) (T, error)
```

DepOutput decodes the recorded output of a succeeded dependency step. Only
usable inside workflow steps that declared the named step as a dependency
via Step(name, task, "dependency-name").


### `Off`

```go
func Off[I any, O any](q *Quacker, event string, t *Task[I, O]) error
```

Off removes an event→task binding. Removing an unknown binding is a no-op.


### `On`

```go
func On[I any, O any](q *Quacker, event string, t *Task[I, O]) error
```

On binds an event name to a task: every Emit of that event enqueues one run
of t with the event payload as the task input. The binding is persisted, so
with File storage it re-arms on the next Open once the task is registered
(typically via Register). Registering the same (event, task) pair again is
idempotent and refreshes the task definition.


### `Register`

```go
func Register[I, O any](q *Quacker, t *Task[I, O])
```

Register makes a task executable without enqueuing a run. Needed when
using File storage: register tasks at startup so runs recovered from the
previous process can execute. Registration also happens automatically on
Enqueue and Cron.


### `RunIDFromContext`

```go
func RunIDFromContext(ctx context.Context) string
```

RunIDFromContext returns the current run's ID inside a task function
(empty otherwise).


### `RunOnce`

```go
func RunOnce[T any](ctx context.Context, key string, fn func() (T, error)) (T, error)
```

RunOnce runs fn at most once per call site across suspensions and retries,
memoizing its result. Use it for side effects that must not repeat when a
durable task replays after a SleepDurable or WaitFor. fn's error is
propagated without being memoized, so a retry re-runs fn (exactly-once on
success, at-least-once on failure). It never suspends. Only valid inside a
task or workflow step.


### `SleepDurable`

```go
func SleepDurable(ctx context.Context, d time.Duration) error
```

SleepDurable suspends the running step for at least d, durably. It does not
consume an attempt or hold a queue or per-key slot while sleeping, and it
survives a process restart (File storage): when the wake time passes the
step is claimed again and the task is re-invoked from the top, at which
point this call returns nil immediately.

Because the task re-runs from the beginning after a suspension, any
side effects before a durable await happen again on resume; wrap them in
RunOnce to execute exactly once. Do not recover() around a durable helper.
Only valid inside a task or workflow step.


### `TaskLogger`

```go
func TaskLogger(ctx context.Context) *slog.Logger
```

TaskLogger returns a logger whose lines are persisted with the run and
readable via Logs. Outside a task function it returns slog's default.


### `WaitFor`

```go
func WaitFor[T any](ctx context.Context, event string, timeout time.Duration) (T, error)
```

WaitFor suspends the running step until an event named event is emitted
(via Quacker.Emit), then decodes the event's payload into T. A timeout > 0
bounds the wait and returns ErrWaitTimeout; timeout <= 0 waits indefinitely.

Delivery is durable: when an event is emitted the engine records it and
wakes every waiting step in one transaction, so a wait survives a restart.
Only events emitted after the wait registers count — an event emitted
earlier does not satisfy a later WaitFor. Emitting also triggers any On
bindings as usual. Only valid inside a task or workflow step.


### `WithLogSink`

```go
func WithLogSink(ctx context.Context, fn func(LogEntry)) context.Context
```

WithLogSink returns a context whose TaskLogger writes each line to fn
instead of the engine's configured sink. Outside a task function it is a
no-op; a nil fn is ignored. Middleware uses it to route task logs to its
own storage or forwarder.

fn runs synchronously in the task's goroutine, so it must be fast — buffer
or hand off if your destination can block.


## Variables

### `ErrRunCancelled, ErrRunInterrupted, ErrNotFound, ErrClosed`

```go
var (
	// ErrRunCancelled is returned by Result when the run was cancelled.
	ErrRunCancelled	= engine.ErrRunCancelled
	// ErrRunInterrupted is returned by Result when the engine shut down
	// before the run finished.
	ErrRunInterrupted	= engine.ErrRunInterrupted
	// ErrNotFound is returned by Execution for unknown run IDs.
	ErrNotFound	= store.ErrNotFound
	// ErrClosed is returned by enqueue calls after Close has begun.
	ErrClosed	= engine.ErrClosed
)
```

Sentinel errors surfaced by Result and Cancel.


### `ErrJournalMisaligned`

```go
var ErrJournalMisaligned = engine.ErrJournalMisaligned
```

ErrJournalMisaligned is returned when a durable task's replayed durable
calls do not match its persisted journal — almost always because task code
changed while runs were suspended. It fails the step loudly instead of
resuming with wrong data.


### `ErrNonTerminalPurge`

```go
var ErrNonTerminalPurge = store.ErrNonTerminalPurge
```

ErrNonTerminalPurge is returned when a purge is asked to delete a
non-terminal status. Only terminal runs may ever be purged.


### `ErrWaitTimeout`

```go
var ErrWaitTimeout = engine.ErrWaitTimeout
```

ErrWaitTimeout is returned by WaitFor when its timeout elapses before the
awaited event arrives.


