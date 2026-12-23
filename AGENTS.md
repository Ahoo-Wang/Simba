# Simba - Agent Instructions

Simba is a JVM (Kotlin, Java 21 bytecode) distributed lease library over JDBC (MySQL 8, PostgreSQL 14+), Redis 7 or
Zookeeper (ADR 0010). Its whole contract: per lease name, at most one node holds a *valid* `Term` at a time (as far as
its local clock can tell), every term carries a fencing token that strictly increases per name, and every
`onElected(term)` is followed by exactly one `onRevoked(term, reason)`.

That view is weakly consistent. A paused process can still act after its term ended; only a protected resource that
checks the fencing token can reject a stale owner. Never document or implement anything that promises more (no "no
split-brain", no work continuing while the backend is unreachable).

This file records repo-wide rules not obvious from the code. Describe the code as it is; design direction belongs in
`docs/adr/`. When an invariant changes, update the matching `AGENTS.md` in the same PR.

## You Change / Read First

Directory-scoped invariants, wire contracts, and change playbooks live beside the code they govern. Read the relevant
file before editing:

| You change | Read first |
|---|---|
| `simba-core/`, `simba-coroutines/` (public API, engine, `EngineShell`, sessions, threading, snapshots, `LeaseName`, `PartitionAssignment`) | [simba-core/AGENTS.md](simba-core/AGENTS.md) |
| `simba-jdbc/` (JDBC backend, SQL dialects, init scripts) | [simba-jdbc/AGENTS.md](simba-jdbc/AGENTS.md) |
| `simba-redis/`, `simba-spring-redis/` (Redis backend, Lua scripts, keys, Cluster slot routing) | [simba-redis/AGENTS.md](simba-redis/AGENTS.md) |
| `simba-zookeeper/` (Zookeeper backend, watches, ACLs, auth) | [simba-zookeeper/AGENTS.md](simba-zookeeper/AGENTS.md) |
| `simba-spring-boot-starter/` (auto-config, properties, Micrometer, Actuator, shutdown order) | [simba-spring-boot-starter/AGENTS.md](simba-spring-boot-starter/AGENTS.md) |
| `simba-testing/`, `simba-tck/` (virtual time, `InMemoryLeaseBackend`, `SimulationSpec`, `LeaseBackendSpec`, `FencingSpec`) | [simba-testing/AGENTS.md](simba-testing/AGENTS.md) |
| `.github/` (CI workflows, required job names, `changes` action) | [.github/AGENTS.md](.github/AGENTS.md) |
| `wiki/` (VitePress EN/ZH docs, Mermaid, `llms-full.txt`) | [wiki/AGENTS.md](wiki/AGENTS.md) |
| Releases, SemVer, PR process, quality gates | [CONTRIBUTING.md](CONTRIBUTING.md) |

## Commands

```bash
./gradlew build                                          # Build all modules
./gradlew <module>:check                                 # Tests + detekt (autoCorrect rewrites sources)
./gradlew <module>:test --tests <fully.qualified.TestClass>
./gradlew simba-example:check -PexampleBackend=jdbc|redis|zookeeper   # default: redis
./gradlew test -PtestJavaVersion=25                      # Tests on another JDK; bytecode stays 21
./gradlew simba-testing:test -Psimba.simulation.seed=N   # Replay one SimulationSpec seed (-Psimba.simulation.seeds=N: more)
./gradlew codeCoverageReport                             # Aggregated JaCoCo report
```

| Module check | Needs |
|---|---|
| `simba-core`, `simba-testing`, `simba-tck`, `simba-coroutines`, `simba-zookeeper`, `simba-spring-boot-starter` | Nothing (Zookeeper tests use embedded Curator `TestingServer`) |
| `simba-example` | Docker for `-PexampleBackend=jdbc` (`mysql:8.4`) and `redis` (`redis:7.4-alpine`); nothing for `zookeeper` |
| `simba-redis` (tests also cover `simba-spring-redis`) | Docker: Testcontainers `redis:7.4-alpine` (`RedisFixture`) |
| `simba-jdbc` | Docker: Testcontainers `mysql:8.4` and `postgres:17` (`LeaseDatabaseFixture`, schema from `simba-jdbc/src/main/resources/me/ahoo/simba/jdbc/init-simba-*.sql`) |

CI workflows, required check job names, and the docs-only skip rules live in [.github/AGENTS.md](.github/AGENTS.md).
Wiki commands live in [wiki/AGENTS.md](wiki/AGENTS.md).

## Architecture

### Modules

```
simba-core  ←  simba-jdbc | simba-redis ← simba-spring-redis | simba-zookeeper  ←  simba-spring-boot-starter
simba-testing (in-memory backend, virtual time, simulation)    simba-tck (LeaseBackendSpec, FencingSpec)
simba-coroutines (suspending lock calls, withLock, SimbaEventFlow, Term.awaitRevoked; kotlinx-coroutines-core)
simba-example (per-backend demo app), simba-bom, simba-dependencies, code-coverage-report
```

- **Build & publishing baseline:** `simba-dependencies` (never published) pins versions at build time only (Spring Boot
  BOM, kotlin-logging, Curator, kotlinx-coroutines): library modules take it through a non-published `versionPlatform`
  configuration, and their POM / module metadata carry resolved versions (`versionMapping`), so consumers get no Spring
  Boot constraints. Test and build tool versions (MockK, Hamcrest, Testcontainers, detekt) come from the root version
  catalog. Libraries compile for Kotlin API / language / stdlib 2.2 (`KOTLIN_BASELINE`), whatever compiler builds them;
  `versionPlatform` pins `kotlin-stdlib` / `kotlin-reflect` strictly to it, so publications ask for 2.2, not Boot's
  newer one. Published jars carry `Automatic-Module-Name` (`me.ahoo.simba.<module>`), `META-INF/LICENSE`, and Dokka HTML
  in the javadoc jar; POM name and description come from each module's `description`. `-PuseMavenLocal` adds
  `mavenLocal()` after Maven Central. `simba-example` tests start `SpringApplication` on `-PexampleBackend` (MySQL or
  Redis through Testcontainers, embedded Zookeeper).
- **Strict module boundaries:**
  - `simba-core` knows no backend and must not depend on `kotlinx-coroutines`; `simba-coroutines` is the only module
    that depends on `kotlinx-coroutines`.
  - `simba-redis` holds the Redis backend and Lua scripts behind driver-neutral `RedisScripting` and must not depend on
    Spring; `simba-spring-redis` only adapts Spring Data Redis (`SpringRedisScripting`).
  - `simba-tck` provides `LeaseBackendSpec` (every backend must pass) and `FencingSpec` (kit users run against their
    own token-checking resource, optionally with real backend terms).
  - `simba-testing` provides `InMemoryLeaseBackend`, `VirtualClock`, `VirtualScheduler`, and `Simulation` for users'
    unit tests.

### Public API & Java Interop

- Within 5.x, the public API stays source compatible (Kotlin and Java callers keep compiling); binary compatibility is
  not required.
- Public API and SPI must stay usable from Java: no Kotlin value classes in signatures (they mangle member names; check
  with `javap`), Kotlin default arguments get an overload or builder (`SimbaConfig.builder()`, `Term.ensureValid()`),
  and blocking methods declare `@Throws(InterruptedException::class)`. `JavaInteropTest` implements `LeaseBackend` in
  Java.
- Public value types in `simba-core` and `simba-testing` (not the `@InternalSimbaApi` engine types) are plain classes
  with hand-written `equals` / `hashCode` / `toString`, never `data class`: no `copy` or `componentN`, so properties can
  be added compatibly. `SimbaConfig` and `SimulationParams` have no positional public constructor, only `builder()` /
  `toBuilder()` (and default `SimulationParams()`). (Starter `*Properties` are an explicit exception — see
  [simba-spring-boot-starter/AGENTS.md](simba-spring-boot-starter/AGENTS.md).)

### Layers (top to bottom)

1. **User APIs:** `Simba` (one per process: one backend session) → `election(name)` (`start(listener)`, `stop()`,
   `stepDown(cooldown)`, `runWhileLeader`, `schedule`), `lock(name)` (`acquire(timeout)` / `tryAcquire()` →
   `LockTerm`), `group(name, partitions)` (`schedule` / `runWhileLeader` per partition), `snapshot()`. The starter adds
   the `Simba` bean, `@SimbaScheduled`, `@SimbaPartitioned`, Micrometer metrics, the Actuator endpoint `simba`, and the
   `simba` health indicator.
2. **Engine:** `engine.step(state, event, now)` is pure (no threads, clock, or I/O); `EngineShell` runs it on one loop
   thread and executes its effects; `Simulation` runs it in virtual time. Invariants live in
   [simba-core/AGENTS.md](simba-core/AGENTS.md).
3. **`LeaseBackend` SPI:** session open / keep-alive / close, batch acquire, release, group join / leave / members,
   optional hints. No scheduling, no notification, no local lease state; remaining durations come back measured by the
   backend's clock. Keep-alive reports every owned lease (`held` is only a hint). Per-backend wire contracts live in
   each backend's `AGENTS.md`.

### Adding a New Backend

Implement `LeaseBackend` and extend `LeaseBackendSpec`; a backend with an injectable clock overrides `clock`, otherwise
time-based tests poll until the backend's own lease runs out. Add a starter auto-configuration, a `SimbaBackend` entry,
and an example backend.

## Conventions

- Package `me.ahoo.simba...`, concise KDoc on public types. Times in the API are `Duration`, never `Long`
  milliseconds.
- Detekt (with `.editorconfig`) in `./gradlew check` enforces Kotlin formatting, 4-space indentation, no wildcard
  imports, and the Apache 2.0 header, under `src/` only; add the header by hand to Java, SQL, Lua, and `*.gradle.kts`
  files.
- Constructor injection with immutable parameters; validate arguments at construction.
- Logging: `io.github.oshai.kotlinlogging.KotlinLogging` with lazy messages that include the lease name.
- No exposed mutable state: no public setters or public `AtomicXxxFieldUpdater`s in new code.
- Tests: JUnit Platform, FluentAssert `.assert()`. MockK only where a real code path is impractical. Name tests after
  the behavior; synchronize on queues, latches, or futures, never `sleep`.

## Git Workflow

- Commit and PR titles follow Conventional Commits (`type(scope)!: summary`, see [CONTRIBUTING.md](CONTRIBUTING.md));
  the `Labeler` workflow enforces the title and applies release-note labels.
- Never push to `main`; use a branch and a PR. Stage only task-relevant files.
- Before pushing: targeted module checks plus `git diff --check`. A full `./gradlew check` needs only Docker.

## Boundaries

- **Always:** keep `README.md` / `README.zh-CN.md` and the wiki EN/ZH pages in sync.
- **Ask first:** public API changes in `simba-core`; `LeaseBackend` SPI changes; Redis Lua results, messages, or key
  names; JDBC SQL semantics or schema; default executors or thread model; starter activation semantics; new
  dependencies; CI, publication, or signing changes; wiki navigation.
- **Never:** commit secrets, `build/`, `out/`, `logs/`, IDE metadata, or generated artifacts.

## Documentation Map

| Path | Content |
|---|---|
| `README.md`, `README.zh-CN.md`, `llms.txt` | Entry points: what Simba is, install, one example per API (`llms.txt` mirrors `wiki/llms.txt`) |
| `wiki/` | VitePress site, the authoritative docs; page ownership and rules in [wiki/AGENTS.md](wiki/AGENTS.md) |
| `docs/adr/` | ADRs: 0001–0009 record the 4.x design and are superseded by 0010 (Simba 5 architecture) where they conflict; 0002 (fencing token) still holds |
| `CONTRIBUTING.md`, `SECURITY.md`, `.github/` | Contribution workflow, quality gates, SemVer and releases; vulnerability reporting; templates, labeler, CODEOWNERS, CI rules |
| `skills/simba/`, `skills/simba-testing/` | Source skill docs; do not generate marketplace artifacts here |
