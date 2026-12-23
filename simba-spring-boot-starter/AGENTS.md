# AGENTS.md — simba-spring-boot-starter

Spring Boot auto-configuration, properties, scheduling annotations, Micrometer metrics, and Actuator integration. Root
rules in [../AGENTS.md](../AGENTS.md) also apply.

## Auto-Configuration & Properties

- `simba.*` properties are defined by the `*Properties` classes; `simba.scheduling.enabled` and `simba.metrics.enabled`
  only by conditions on their auto-configurations.
  `src/main/resources/META-INF/additional-spring-configuration-metadata.json` only describes them, and
  `ConfigurationMetadataTest` compares the metadata with its own list, so neither notices a changed default: change all
  three together.
- Each backend auto-configuration activates on `simba.enabled`, `simba.<backend>.enabled` (both default `true`), and
  `simba.backend` (unset, or naming it), and defines the `LeaseBackend` bean unless the application has one.
  `SimbaAutoConfiguration` fails startup when several backends are active without `simba.backend`, and builds the one
  `Simba` bean over the `LeaseBackend` with every `SimbaEventListener` bean.
- Shutdown order: `SimbaScheduledBeanPostProcessor` (phase `DEFAULT_PHASE`) stops `@SimbaScheduled` /
  `@SimbaPartitioned` work and waits for the handover; `SimbaLifecycle` (phase `DEFAULT_PHASE - 4096`) then closes the
  client, before lower-phase infrastructure such as connection factories stops.
- JDBC `query-timeout` and Zookeeper `connection-timeout` default to the session renew interval (the engine gives up on
  a call after it anyway).
- The properties classes are Kotlin data classes bound through their primary constructor, which needs `kotlin-reflect`
  at runtime: the starter declares it (without it Boot falls back to JavaBean binding and fails on any non-default
  value). Tests must not rely on MockK bringing it in; `ExampleBackendTest` runs without MockK.
- The Redis backend requires a Lettuce `RedisConnectionFactory` (startup check): Jedis blocks on subscribe and lacks
  the native `WAIT`.
- `@SimbaScheduled` names, `@SimbaPartitioned` partition leases (`{group}.{p}`), and groups share one namespace,
  checked at startup.

## Observability

- Health indicator (`simba`): `healthy` = not live for at most `leaseDuration` (same rule as `Simba.snapshot()`).
  Actuator endpoint id: `simba`.
- Micrometer metrics: `simba.session.renew` (timer), `simba.session.state` (gauge per `state`, `closed` from
  `SessionClosed`), `simba.leadership` (gauge per `name`, elections and partitions only, removed when a term of the
  name ends `STOPPED`), `simba.locks.held` (gauge, no tags), `simba.revocations` (counter per `reason` and `kind`),
  `simba.work` (timer per `name`, `outcome`).
- Locks (`ElectionKind.LOCK`) are never tagged by name: their names come from data.

## Change Playbook

- Keep `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`,
  `additional-spring-configuration-metadata.json`, and `ConfigurationMetadataTest` in sync with the properties.
- Verify with `./gradlew simba-spring-boot-starter:check` (no Docker required).
