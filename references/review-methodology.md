# Architecture Review Methodology

## Purpose

Provide a repeatable process for understanding and reviewing an existing software system from repository evidence.

## Review modes

### Quick review

- Inspect manifests, README, top-level structure, key entry points, and representative modules.
- Identify the observed architecture style.
- Report only high-confidence, high-impact findings.
- State that the review is limited.

### Standard review

Default mode.

- Map major components and dependencies.
- Inspect important request, event, and data flows.
- Review relevant architecture quality attributes.
- Check tests, deployment configuration, and operational support.
- Produce a prioritized report.

### Deep review

Use when explicitly requested and sufficient repository access exists.

- Trace critical flows end to end.
- Inspect module boundaries and dependency direction.
- Review data ownership, transaction boundaries, integration failure modes, and migration strategy.
- Compare architecture documentation with implementation.
- Identify areas requiring runtime validation or specialist testing.

## Repository discovery checklist

1. Read README and development documentation.
2. Inspect manifests and workspace configuration.
3. Inspect source directory structure.
4. Identify application entry points and bootstrap logic.
5. Identify modules, services, controllers, handlers, and consumers.
6. Inspect persistence adapters, schemas, migrations, and repositories.
7. Identify queues, caches, external APIs, and scheduled jobs.
8. Inspect tests and CI workflows.
9. Inspect container, deployment, and infrastructure configuration.
10. Compare architecture documentation with the code.

## Architecture mapping

Represent the system at three useful levels:

- Context: users, external systems, and system boundary.
- Container/application: deployable applications, services, databases, queues, and caches.
- Component/module: major modules and their dependencies.

Do not infer deployment boundaries from folder names alone. Look for deployment manifests, Dockerfiles, process definitions, or independent build artifacts.

## Analysis approach

For each important flow, trace:

1. Entry point.
2. Validation and authorization.
3. Business logic.
4. Data access or external call.
5. Transaction or consistency boundary.
6. Async publication/consumption, if present.
7. Error handling and observability.

Assess whether the design supports the required behavior. A pattern is not inherently good or bad; judge it against the problem and constraints.

## Recommendation approach

Recommendations should be specific, proportional to demonstrated risk, sequenced by dependency and priority, explicit about trade-offs, and compatible with the current architecture unless a larger change is justified.

Prefer incremental migration plans over broad rewrites.
