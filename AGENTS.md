# Agent Engineering Standards

Use this file as the entrypoint for agent-assisted work in this repository and
as the default standard to copy into future projects. It defines the minimum
engineering discipline expected before changing code, docs, configuration,
tests, deployment assets, or generated artifacts.

These standards are intentionally generic. Project-specific runtime contracts,
company paths, hostnames, credentials, customer examples, and deployment
commands belong in the target project's own docs, not in this portable baseline.

## Reading Order

Before important edits, read the docs that define the affected contract:

- Root orientation docs such as `README.md`, `CONTRIBUTING.md`, and package
  README files.
- Architecture docs such as `docs/architecture/` or the closest equivalent.
- Operations docs and runbooks such as `docs/operations/` and `docs/runbooks/`.
- Architecture decision records such as `docs/decisions/`.
- Agent guidance under `.agents/` and any package-local agent guidance.
- Existing tests for the subsystem being changed.
- The implementation files that own the behavior, including callers and public
  entrypoints that may depend on the contract.

If a project does not have one of those files yet, use the nearest local
equivalent and consider whether the change should add missing documentation.

## Working Standard

- Keep changes focused on the requested behavior and the affected subsystem.
- Preserve user changes and unrelated worktree state.
- Avoid broad reformatting, import churn, generated-file churn, and opportunistic
  rewrites outside the requested scope.
- Prefer explicit behavior over cleverness. Make failure modes, dependencies,
  and data ownership visible.
- Use small, testable units with typed boundaries and injected dependencies
  where practical.
- Keep imports lightweight. Importing a package should not require live secrets,
  network access, database connections, filesystem mutation, or service startup.
- Add abstractions only when they remove real duplication, isolate a real
  boundary, or match an established local pattern.
- Update tests with behavior changes. Broaden coverage when shared contracts,
  cross-module behavior, or user-facing workflows move.
- Update docs in the same work as the behavior they describe.
- Keep secrets out of code, logs, docs examples, test fixtures, screenshots, and
  generated artifacts.

## Before Implementation

For non-trivial work, identify and state:

- Subsystem: the package, service, feature, CLI, config surface, docs area, or
  deployment boundary being changed.
- Contract impact: schemas, migrations, public imports, CLI flags, environment
  variables, config files, generated paths, external APIs, retries, dedupe,
  idempotency, metrics, admin endpoints, persistence, or deployment model.
- Compatibility impact: what existing users, jobs, data, integrations, or
  operators expect to keep working.
- Docs impact: README, architecture, operations, runbook, reference docs, or ADR
  updates.
- Test plan: focused tests, integration tests, build/package smoke checks, and
  the full local quality gate expected before handoff.
- ADR need: whether the change is durable enough to update or create an
  architecture decision record.

## Contract-Impact Checklist

Treat these as public contracts unless the project explicitly says otherwise:

- Database schemas, migrations, indexes, data retention, and transaction
  boundaries.
- Public imports, package names, console scripts, command-line flags, and exit
  behavior.
- Environment variables, config files, config rendering, generated paths, and
  dry-run output.
- External APIs, message formats, payload schemas, filenames, storage layout,
  and durable queue semantics.
- Retry, leasing, batching, dedupe, idempotency, timeout, and backoff behavior.
- Metrics, logs, health checks, readiness checks, status endpoints, and admin
  endpoints.
- Deployment artifacts, service ownership, write paths, migration flow, rollback
  expectations, and operator commands.
- Secret handling, credential loading, audit output, generated examples, and
  support bundles.

When a change intentionally updates a contract, make the compatibility story,
tests, docs, and migration path explicit.

## Quality Gate

Use focused checks while iterating, then run the quality gate that matches the
risk before handoff. A mature Python backend should normally have a single local
gate equivalent to:

```bash
make check
```

That gate should cover formatting, linting, type checking, tests with coverage,
package/build smoke checks, dependency audit, and compile checks. If the project
does not yet provide a single command, run the closest available commands and
record the gap.

Docs-only changes should at minimum pass whitespace/link validation appropriate
for the project, plus:

```bash
git diff --check
```

If a required gate cannot run in the current environment, report what was run,
what failed or was unavailable, and what risk remains.

## Detailed Guidance

- [.agents/principal-engineering-standard.md](.agents/principal-engineering-standard.md)
- [.agents/python-backend-standard.md](.agents/python-backend-standard.md)
- [.agents/testing-quality-gate.md](.agents/testing-quality-gate.md)
- [.agents/review-checklist.md](.agents/review-checklist.md)
- [.agents/docs-decisions.md](.agents/docs-decisions.md)
- [.agents/security-secrets.md](.agents/security-secrets.md)
- [.agents/operations-reliability.md](.agents/operations-reliability.md)
