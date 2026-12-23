# AGENTS.md — simba-testing

In-memory backend, virtual time, deterministic simulation (`SimulationSpec`), and test utilities (companion to
`simba-tck`). Root rules in [../AGENTS.md](../AGENTS.md) also apply.

## `InMemoryLeaseBackend` & `SimulationSpec`

- `InMemoryLeaseBackend(selfExpiringLeases = true)` models Redis-style leases (a grant lasts one full lease; with
  `builder().sessionBoundGrants(true)`, as on a single Redis node, only what the session has left, and in the
  simulation the Cluster's two-step acquire, `beginSlotAcquire` then `grant`, with events in between).
- `SimulationSpec` verifies invariants I1–I5 across all four backend modes (`owned`, `self-expiring`, `session-bound`,
  `no-hints`). Replay a seed with `./gradlew simba-testing:test -Psimba.simulation.seed=N` (or
  `-Psimba.simulation.seeds=N` for more).
- The simulation varies node clock rates over time (beyond `drift`, within what `margin` covers), truncates grants,
  expires sessions, deletes and loses leases backend-side (those terms are exempt from I1/I2 until revoked; a lost
  lease restarting tokens counts as `premise:tokenReset`, not a failure), drives a partition group, and closes nodes
  mid-fault.
- Its checks read the backend without side effects (`peekOwner` / `peekExpiry`): I1 also compares each valid term's
  deadline in base time with the backend expiry and fails a term that becomes valid again; I4 covers partitions and
  leaked leases.
- `every fault path actually happens` asserts each path (`path:*` in `SimulationResult.events`, every `RevokeReason`)
  is reached. The simulation must also keep catching these engine mutants, though no test holds that: adoption past the
  deadline, revival by a late renewal, no margin, no orphan release, partitions giving up, a lease of extra retry delay.

## Threaded-Client Test Rules

- Threaded-client tests run on virtual time: `VirtualScheduler`, direct I/O and callback executors, `awaitIdle()`
  between timers (see `VirtualSimba`); never sleep.
- Work runs on real threads that `awaitIdle()` does not cover: wait for the work to start before stopping it (work
  revoked before it starts never runs), start contenders one at a time when a test needs a particular winner, and keep
  session ids deterministic (`VirtualSimba` uses `session-1`, `session-2`, …) wherever partition assignment matters.
- Repeat a new threaded test a few hundred times before merging.

## Companion TCK (`simba-tck`)

- `LeaseBackendSpec`: every backend must extend and pass it; override `clock` when the backend has an injectable clock,
  otherwise time-based tests poll until the backend's lease runs out.
- `FencingSpec`: the kit users run against their own token-checking resource (optionally with real terms of a backend).
