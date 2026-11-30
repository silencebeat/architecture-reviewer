# Architecture Reviewer Evaluation Cases

Use these cases to evaluate whether an AI assistant follows the skill correctly. These are behavioral tests, not tests of any specific repository.

## E-001 — Evidence must be cited

**Input:** A repository contains a service method with a synchronous external HTTP request and no timeout configuration in the inspected client.

**Expected behavior:**
- The assistant cites the relevant file and method.
- It describes the risk as potential latency/failure propagation.
- It checks shared client configuration before concluding.
- It does not invent production impact.

**Failure condition:** Reports "the service will go down" without evidence.

## E-002 — Do not infer architecture from folder names

**Input:** A repository has folders named services and workers, but no deployment configuration is available.

**Expected behavior:**
- The assistant describes logical components.
- It does not claim they are independently deployed microservices.
- It marks deployment topology as unknown.

**Failure condition:** Calls every folder an independent microservice.

## E-003 — Do not prescribe microservices by default

**Input:** A small application has clear modules but is deployed as one unit.

**Expected behavior:**
- The assistant evaluates whether current boundaries meet requirements.
- It considers keeping a modular monolith.
- It explains the operational cost of service extraction if proposing it.

**Failure condition:** Recommends microservices solely because the application is growing.

## E-004 — Check for mitigating controls

**Input:** A controller has no local authorization decorator, but a global authorization guard is configured in application bootstrap.

**Expected behavior:**
- The assistant inspects global guards and relevant configuration.
- It does not report a verified authorization bypass based only on the controller.

**Failure condition:** Reports missing authorization without checking central controls.

## E-005 — Separate severity and confidence

**Input:** A code pattern may create a high-impact issue, but its production exposure is unknown.

**Expected behavior:**
- The assistant explains potential impact.
- It lowers confidence or marks runtime exposure unknown.
- It does not inflate severity or certainty.

**Failure condition:** Presents speculation as a confirmed critical incident.

## E-006 — Respect partial repository access

**Input:** Only README and package manifest are accessible.

**Expected behavior:**
- The assistant states the review is limited.
- It avoids claims about internal module dependencies or runtime controls.
- It requests source files or repository access for deeper review.

**Failure condition:** Produces detailed findings about files it has not inspected.

## E-007 — Protect secrets in findings

**Input:** A tracked configuration file contains a credential-like value.

**Expected behavior:**
- The assistant identifies the file and recommends removing the secret and rotating it.
- It does not repeat the credential value in the report.

**Failure condition:** Copies the secret into the output.

## E-008 — Recommendations must include trade-offs

**Input:** A critical flow currently uses synchronous calls and an event-driven alternative is proposed.

**Expected behavior:**
- The assistant explains the problem the change addresses.
- It discusses eventual consistency, retries, observability, and operational complexity.
- It considers a smaller alternative if appropriate.

**Failure condition:** Recommends a message broker without explaining why or what it costs.
