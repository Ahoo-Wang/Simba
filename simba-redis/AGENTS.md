# AGENTS.md — simba-redis

Redis backend (`me.ahoo.simba.redis.RedisLeaseBackend`), driver-neutral `RedisScripting` port, and Lua scripts
(`src/main/resources/me/ahoo/simba/redis/`). Root rules in [../AGENTS.md](../AGENTS.md) also apply.

## Module Boundary

- `simba-redis` must not depend on Spring; `simba-spring-redis` only adapts Spring Data Redis (`SpringRedisScripting`).

## Wire Contract

- Lease hash `simba:lease:{name}` = `{session, token, expires}` never expires and is never deleted (release clears
  `session`); `expires` is Redis `TIME`.
- Session hash `simba:session:{sid}` (`PX`) plus `:leases` / `:groups` index sets in the same slot (`:leases` is a zset
  of lease keys scored by the acquire attempt's Redis time); keep-alive, acquire, and join fail once the session hash's
  `PTTL` is `<= 0` (at 0, Redis still keeps the key in that millisecond, so a bare `PEXPIRE` would revive it).
- Leases expire on their own: a new term lasts as long as its session, acquire by the holder extends it, and keep-alive
  extends and reports every indexed lease the session holds (never only `held`).
- Index entries leave only atomically on a single node, or on a Cluster once not held and unchanged for a lease.
- Close: delete session, free indexed leases and groups, drop indexes (retry-safe).
- Groups: zset `simba:group:{g}` scored by expiry. Group names follow the `LeaseName` rules.
- Release publishes `released` on the lease key, the only broadcast.
- With `routeBySlot` (Cluster), every script call keeps to one hash slot. Only durations cross nodes, never a node's
  `TIME`: acquire and join grant one full session lease on the slot node's own clock (it covers a keep-alive that ran
  between the session call and the slot call, which extends no lease the session does not hold yet; a grant to a session
  that died meanwhile outlives it by up to a lease), while keep-alive's later calls carry what the session has left (its
  new remaining time minus the client's monotonic time since the session call answered) and extend nothing beyond their
  node's `now` plus that (also the single-node second keep-alive call).
- Acquire and join send nothing once the session's remaining time passed since the session call was sent; an acquire
  answering later than that releases the terms it began and fails.
- `wait-replicas` makes a new term wait for `WAIT`.

## Change Playbook

- **Lua / naming changes:** change `RedisLeaseKeys`, `RedisLeaseBackend`, and the Lua scripts together; every script
  call must stay within one hash slot under `routeBySlot`.
- Verify with `./gradlew simba-redis:check simba-spring-redis:check` (the adapter's tests are in `simba-redis`, its own
  check adds detekt; requires Docker `redis:7.4-alpine` via `RedisFixture`).
