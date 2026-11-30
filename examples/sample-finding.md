# Sample Finding (Illustrative Only)

This example demonstrates the expected format. It is not a claim about any real repository.

## [F-001] External request has no visible timeout configuration

- Severity: Medium
- Priority: P2
- Status: Verified (for the inspected client configuration only)
- Confidence: Medium
- Evidence: src/integrations/catalog.client.ts, CatalogClient.fetchItems()

**Observation**

The inspected HTTP client call does not specify a request timeout, and no shared timeout configuration was found in the inspected client setup.

**Impact**

If the remote service becomes slow or unresponsive, requests using this client may remain pending longer than intended and consume application resources. The actual impact depends on the HTTP library defaults and runtime configuration, which must be confirmed.

**Recommendation**

Set an explicit timeout appropriate to the operation. Consider bounded retries only for safe/idempotent requests, with backoff and observability.

**Trade-offs**

A timeout that is too aggressive can fail legitimate slow requests. Choose the value based on service-level expectations and measured latency.

**Validation**

Confirm library defaults, inspect shared client configuration, and test behavior against a delayed or unresponsive mock service.
