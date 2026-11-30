# Architecture Quality Attributes

Use this as a review checklist, not a mandatory scorecard. Assess only attributes relevant to the system and supported by evidence.

## Modularity

Questions:
- Are responsibilities cohesive within modules?
- Are boundaries explicit?
- Do modules depend on implementation details of other modules?
- Are there circular dependencies?
- Is shared code creating accidental coupling?

Signals:
- Cross-module imports into internal folders.
- Modules reaching directly into another module's persistence layer.
- Dependency cycles.
- Large modules with unrelated responsibilities.

## Reliability and resilience

Questions:
- What happens when a dependency is slow or unavailable?
- Are timeouts explicit?
- Are retries bounded and safe?
- Are operations idempotent where duplicate delivery is possible?
- Is failure isolated or can it cascade?

Signals:
- Unbounded network calls.
- Retry loops without limits or backoff.
- Non-idempotent queue consumers.
- Missing error handling around critical external calls.

Repository evidence cannot prove production availability or actual failure rates.

## Scalability and performance

Questions:
- Are expensive operations bounded?
- Are pagination and limits applied?
- Are database access patterns appropriate?
- Are synchronous operations unnecessarily blocking critical flows?
- Are shared resources likely contention points?

Signals:
- Unbounded list queries.
- N+1 query patterns.
- Large in-memory processing.
- Repeated expensive computation.
- Missing indexes where query and schema evidence strongly indicates a need.

Do not claim a bottleneck without runtime profiling or production measurements. Label code-level risks as potential bottlenecks.

## Security architecture

Questions:
- Where are authentication and authorization enforced?
- Are trust boundaries clear?
- Are secrets loaded and handled safely?
- Is input validated at system boundaries?
- Are sensitive operations protected consistently?

Signals:
- Authorization checks only in client code.
- Hard-coded credentials.
- Sensitive values logged.
- Unsafe default configuration.
- Trusting caller-controlled identity or role fields.

A repository review is not a penetration test or complete threat model.

## Data architecture

Questions:
- Who owns each data entity?
- Where are transaction boundaries?
- How are consistency and duplicate writes handled?
- Are migrations backward compatible?
- Is data access isolated behind clear boundaries?

Signals:
- Multiple modules writing the same tables without clear ownership.
- External side effects inside database transactions.
- Destructive migrations without transition strategy.
- Inconsistent transaction handling across a critical flow.

## Operability

Questions:
- Can operators determine whether the application is healthy?
- Are important operations observable?
- Is configuration explicit and validated?
- Is deployment and rollback strategy represented?
- Are background jobs and queues observable?

Signals:
- No health/readiness endpoints where relevant.
- Missing structured logging around critical workflows.
- No visible metrics/tracing integration.
- Deployment configuration with no clear rollback approach.

Absence from the inspected repository does not prove the capability is absent in the deployed environment.

## Testability

Questions:
- Can important business logic be tested independently?
- Are external dependencies replaceable in tests?
- Are critical integration flows covered?
- Do tests verify failure paths as well as happy paths?

Signals:
- Business logic tightly coupled to infrastructure.
- Critical flows without tests.
- Tests relying on shared mutable state.
- No coverage for retry, timeout, or duplicate-event behavior.
