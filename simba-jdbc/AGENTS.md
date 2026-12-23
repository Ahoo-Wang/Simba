# AGENTS.md — simba-jdbc

JDBC backend (`JdbcLeaseBackend` + `Dialect` for MySQL 8 and PostgreSQL 14+). Root rules in
[../AGENTS.md](../AGENTS.md) also apply.

## Wire Contract

- Tables: `simba_session`, `simba_lease`, `simba_member` (schemas in
  `src/main/resources/me/ahoo/simba/jdbc/init-simba-*.sql`).
- Every time comparison uses the dialect's `now` (database UTC epoch ms, constant within a statement, never through the
  session `time_zone`).
- `simba_lease` rows are never deleted (the token never resets); release clears `session_id` only.
- A lease belongs to its `session_id` only while that session is live.
- The MySQL acquire assigns `token` before `session_id` (left-to-right `SET`).
- Anything that frees a lease because its session expired (take-over, purge) must read that session row with a lock
  (`for share` / `for update`), never the statement snapshot: otherwise it can race a keep-alive that commits
  concurrently, at `READ COMMITTED` on both databases.
- Lease and group names are case-sensitive (binary collations).
- `purgeExpired()` runs at most once per `purgeInterval` after `openSession` / `keepAlive`.

## Change Playbook

- **SQL / schema changes:** update both dialects (`MYSQL`, `POSTGRESQL`) and both init scripts together; every time
  decision must use the database `now`.
- Verify with `./gradlew simba-jdbc:check` (requires Docker: Testcontainers `mysql:8.4` and `postgres:17` via
  `LeaseDatabaseFixture`).
