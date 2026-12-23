# AGENTS.md — .github (CI & Workflows)

CI workflows, required check job names and PR automation. Root rules in [../AGENTS.md](../AGENTS.md)
also apply.

## Required Checks & Docs-Only Skips

- `workflows/integration-test.yml` job names are branch-ruleset required checks — keep them unchanged:
  `Simba Core Test` (core, testing, tck, coroutines, starter), `Simba Spring Redis Test` (`simba-redis` and
  `simba-spring-redis`), `Simba Zookeeper Test`, `Simba Jdbc Test`, `Simba Example (jdbc|redis|zookeeper)`, and
  `Simba Test (JDK 25)`. They run in parallel.
- The ruleset also requires CodeQL (`Analyze (java-kotlin)`, `Analyze (actions)`), Codecov (the job `Codecov` and the
  statuses `codecov/patch` and `codecov/project`), and the PR title check (`Check title and label by type`): keep these
  names in `workflows/codeql.yml`, `workflows/codecov.yml`, and `workflows/labeler.yml` too.
- A pull request changing only documentation (`wiki/**`, `docs/**`, `skills/**`, `llms.txt`, `*.md`, and
  `.github/workflows/deploy-wiki.yml`, which builds the wiki itself; decided by `.github/actions/changes`) skips
  integration tests, Codecov, and Java / Kotlin CodeQL analysis through `if:` conditions, never `paths-ignore` (a
  workflow skipped by path leaves its required checks pending):
  - A job skipped by `if:` reports success; matrix jobs skip their steps instead.
  - Every condition builds unless `changes` answered `false`.
  - Codecov posts `codecov/patch` and `codecov/project` itself on docs-only PRs.

## PR Automation

- `workflows/labeler.yml` runs on `pull_request_target` (never check out PR code); it enforces Conventional Commits PR
  titles and manages release-note labels.
- Keep `pull_request_template.md` aligned with current TCK (`LeaseBackendSpec`) and documentation commands.
