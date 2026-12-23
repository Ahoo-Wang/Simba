# AGENTS.md — simba-core

Core API, pure lease engine, `EngineShell`, and `LeaseBackend` SPI. Root rules in [../AGENTS.md](../AGENTS.md) also
apply.

## Packages

- `simba-core` knows no backend and depends only on `kotlin-logging` (plus `slf4j-api` added by the root build).
- Packages:
  - `me.ahoo.simba` — public API (`Simba`, `SimbaConfig`, `Election`, `LeadershipListener`, `Term`, `RevokeReason`,
    `LeaderTask`, `Schedule`, `DistributedLock`, `LockTerm`)
  - `me.ahoo.simba.partition` — `PartitionGroup`, `GroupTask`, `PartitionAssignment`
  - `me.ahoo.simba.event` — `SimbaEvent`, `SimbaEventListener`, `SimbaSnapshot`
  - `me.ahoo.simba.spi` — `LeaseBackend`, `LeaseName`, `SessionId`, results and hints
  - `me.ahoo.simba.engine` — `@InternalSimbaApi` (opt-in, not public API)

## SPI & Naming Rules

- `LeaseBackend` provides session open / keep-alive / close, batch acquire, release, group join / leave / members, and
  optional hints. No scheduling, no notification, no local lease state; remaining durations come back as durations
  measured by the backend's clock.
- Keep-alive reports every owned lease (`held` is only a hint); inputs are validated alike
  (`LeaseBackend.requireLease` ≥ 1 ms, `requireGroup` = `LeaseName` rules, `requireBatch` ≤ `MAX_BATCH` 64).
- `LeaseName`: 1–128 characters of `[A-Za-z0-9._:-]`, not `.` or `..`.
- Partition `p` of group `g` is the lease `{g}.{p}`; `PartitionAssignment.weight` (FNV-1a 64 of `"$partition@$member"`
  mixed with SplitMix64, members = session ids) must stay identical across versions.

## Session and Terms

- One session per `Simba` client incarnation; a `SessionId` is never reused. An expired session is never revived: the
  engine opens a new one and contends again.
- Local deadline of a session = `sentAt + remaining × (1 − drift) − margin`, measured from when the keep-alive was
  *sent* (`SimbaConfig` validates the lease/renew/drift/margin bounds, see `SimbaConfigTest`, and holds the defaults;
  the starter's `SimbaProperties.Session` repeats them and no test compares the two: change both).
- A term is adopted only from the reply to the election's current attempt, before the session's local deadline, and
  only with a token above every token the session released for that name. A term is revoked before its lease is
  released; releases carry the token, so a late one is a no-op.
- `Term.isValid` / `remaining()` are pure functions of the monotonic clock and the session's volatile deadline (no
  watchdog thread); a revoked term never becomes valid again, and a keep-alive reply arriving after the local deadline
  expires the session (`DEADLINE_PASSED`) instead of extending it. They are hints to start a step, never a substitute
  for the fencing check. Monotonic instants are compared by difference, never with `maxOf`.
- Keep-alive replies list the leases the session owns: a term adopted before the request but missing from the reply is
  revoked (`TAKEN_OVER`); an owned lease nobody holds or is acquiring is released.
- A hint is never dropped because its request is in flight (the reply may predate the change): a release hint makes a
  losing in-flight attempt retry at once, a membership hint repeats an in-flight members read at once.
- Handover (ADR 0010 contract 3): an election started with work (`runWhileLeader`, `schedule`, groups) keeps the lease
  of a stopped or stepped-down term in `ElectionState.Handover` until `Event.WorkExited` for that term or the session's
  local deadline at the stop, whichever comes first; terms without work release at once. A step-down cooldown counts
  from the step-down. Terms lost otherwise (deadline, take-over, expiry) are not waited for.

## Threading

- The engine state is touched only by the loop thread. Backend calls run on the I/O executor (default: a virtual thread
  per call) with a timeout of the renew period in effect (`Effect.Call.timeout`: shorter than the renew interval when
  the backend grants less than the lease); at most one keep-alive per session and one acquire per election are in
  flight.
- Callbacks run on one serial dispatcher per election over the callback executor (default virtual threads); the engine
  never waits for a callback except through the futures of `stop()` / `stepDown()`. `close()` and `LockTerm.close()` do
  not wait when called from a callback or leader work (they would wait for themselves).
- Work runs once per term on a task of the work executor (virtual threads), interrupted on revocation; failures (any
  `Throwable`) become `SimbaEvent.WorkCompleted` and never touch the election, except a `VirtualMachineError`: it ends
  the term's work, the election steps down for one lease duration and the error is rethrown to the work thread.
  Schedules loop on that one task, call `ensureValid` before each run and survive other `Error`s.
- Names are claimed per client under one lifecycle lock: claim-and-start and remove-and-stop are atomic, so the loop
  sees every stop before the next start of the name, and the shell never swaps the listener of a started election. A
  `LeaderTask` or `LockTerm` stops only its own run (closing it again never touches a later run of the name).
- `lock(name)`: one holder per name per client; a lock term lost other than by release is released for good, not
  re-acquired, but `acquire(timeout)` keeps contending until its timeout when the term it won ended before it returned.
  `acquireAsync` / `tryAcquireAsync` wait without a thread and complete on the callback executor, marked as a callback
  (`close()` in a dependent does not wait), and never with a term that already ended (the lock contends again);
  `LockTerm.releaseAsync()` completes the same way. The blocking calls check the loop before starting an attempt and
  wait on it. Cancelling one (or interrupting a blocking caller) abandons the attempt, releases a term it already won
  and ends its waits, so nothing stays registered on the client's close future (`footprint()` `closeWaiters`). A
  blocking `close()` of a stage already complete returns at once, on the loop too. Timers that are no longer needed
  (lock deadlines, schedule wake-ups, call timeouts) are cancelled.
- Groups: the engine joins the group with every session and publishes member views (`Effect.Members`); each node runs
  the partitions `PartitionAssignment` gives it over the session ids and hands the others over. Leaving while a join is
  in flight sends the leave once the join answers (even a failed one); a failed leave retries; the membership of an
  ended session ends with it. Joining again while leaving forgets the membership and the published view (the new joiner
  has seen none): a pending leave joins anew whatever it answers (a failed reply may hide a leave that went through),
  and without one the group joins at once. A members view without the session it was joined with (a timed-out leave that
  reached the backend after the rejoin) joins again. `GroupTask.stop()` also waits for partitions still handing over.
- Events are delivered in order on one serial dispatcher over the callback executor, never on the loop, and `close()`
  waits for them; listener failures are logged and ignored. On a loop thread (reachable only with a direct callback
  executor) `snapshot()` / `footprint()` read in place and blocking calls (`acquire`, blocking `close()`, `awaitIdle()`)
  throw `IllegalStateException` instead of deadlocking, and every stage the client returns is a `LoopGuardedStage` whose
  `toCompletableFuture()` throws there while pending (the client itself uses the raw futures). A rejecting callback
  executor never strands a future: completions run on the caller, events are delivered inline; a rejected `onElected`
  reports the work exited and steps the election down for one lease duration, and that term's `onRevoked` is never
  delivered (pairing holds). `Simba.awaitEvents()` (`@InternalSimbaApi`) waits for event delivery in tests.
- Renewal adapts to the backend: when it grants less than `leaseDuration` and two keep-alives at `renewInterval` no
  longer fit in the local validity (e.g. Zookeeper's `maxSessionTimeout`), the session renews every third of that
  validity and `SessionLeaseShortened` is published once. Closing publishes empty group views.

## Snapshot & Observability

- `Simba.snapshot()` is read on the loop: session id, status (`OPENING`, `LIVE`, `SUSPENDED`, `CLOSED`), `validFor`,
  `notLiveFor`, and per election status, token, remaining and `kind` (`ElectionKind`: `ELECTION`, `LOCK`, `GROUP`, also
  on `Elected` / `Revoked`). Close publishes `SessionClosed` once. `healthy` = not live for at most `leaseDuration`.

## Change Playbook

- Change `engine.step(state, event, now)` and cover it with `EngineTest`-style table tests (events in, effects out);
  keep `SimulationSpec` green (see [../simba-testing/AGENTS.md](../simba-testing/AGENTS.md)).
- Verify Java interop with `JavaInteropTest` and `javap` (no value classes, overloads/builders for defaults, `@Throws`
  on blocking methods).
- Locks, leader work, groups, and snapshots are tested with threaded clients in `simba-testing/src/test`
  (`simba-coroutines` likewise); follow the test rules in [../simba-testing/AGENTS.md](../simba-testing/AGENTS.md),
  including the few hundred repeats. Run `./gradlew simba-core:check simba-testing:check simba-coroutines:check`;
  `simba-core:check` alone runs neither these nor `SimulationSpec`.
