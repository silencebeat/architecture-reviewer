# Evidence and Reporting Rules

## Acceptable evidence

Prefer direct repository evidence:

- File path and symbol name.
- Relevant configuration key.
- Import/dependency path.
- Call chain or data flow.
- Schema, migration, or query.
- Test that demonstrates behavior.
- Deployment or infrastructure definition.

Include line numbers only when the inspection tool provides reliable line numbers. Never guess line numbers.

## Evidence quality

A finding should explain how the evidence supports the conclusion.

Weak:
"The application may not scale because it uses a monolith."

Strong:
"The order request handler performs a synchronous call to the reporting service before returning. The inspected path has no visible timeout or fallback. This may increase request latency or propagate reporting-service failures into order creation. Evidence: src/orders/order.service.ts, createOrder(), and the reporting client configuration. Runtime impact requires load and failure testing."

## Facts, inferences, and unknowns

Use explicit labels:

- Verified: directly visible in the inspected repository.
- Inferred: supported by evidence but not directly proven.
- Unknown: requires runtime, infrastructure, business, or owner context.

## Avoid false positives

Before reporting:
- Search for central middleware, guards, interceptors, decorators, or shared clients that may implement the control.
- Inspect call sites and configuration.
- Check tests and deployment configuration.
- Consider whether behavior is provided by a managed platform or external gateway.
- Do not assume a feature is absent just because it is not in the first file inspected.

## Reporting

Keep the report focused. Group symptoms that share one root cause. Separate architectural risks from code defects and style preferences.

For every recommendation, state the intended risk reduction and any meaningful trade-off.
