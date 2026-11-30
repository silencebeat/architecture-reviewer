# Risk Classification

Classify findings by demonstrated impact, not by how sophisticated the issue sounds.

## Critical

A verified issue that can plausibly cause severe security compromise, major data loss/corruption, or broad system outage under realistic conditions.

Examples:
- A critical authorization bypass demonstrated by the code path.
- Destructive data handling with a credible path to irreversible loss.
- Exposed production credentials found in tracked files.

Use sparingly. Explain the realistic consequence and evidence.

## High

A significant weakness likely to affect an important business flow, security boundary, data integrity, or service reliability.

Examples:
- A payment or order flow with no duplicate-operation protection where duplicate delivery is possible.
- A critical dependency call with no timeout and a credible cascading failure path.
- A module boundary violation that creates a demonstrated high-impact change or failure risk.

## Medium

A meaningful maintainability, reliability, or performance risk with limited scope or a plausible mitigation.

Examples:
- Tight coupling between modules.
- Missing bounded pagination on a non-critical endpoint.
- Incomplete test coverage for an important but non-critical flow.

## Low

A localized improvement with limited immediate impact.

Examples:
- Unclear ownership or documentation for a small module.
- Minor inconsistency in configuration or error handling.

## Informational

An observation, design choice, or question that may be useful to document but is not established as a defect.

## Confidence

Confidence is separate from severity.

- High: direct evidence and a clear causal path.
- Medium: evidence supports the concern, but runtime or contextual details are missing.
- Low: plausible concern requiring confirmation.

Do not inflate severity to make a report appear more valuable. If impact depends on unknown runtime conditions, state that explicitly and reduce confidence.

## Priority

Use remediation priority separately from severity:

- P0: address immediately; credible critical exposure or active failure.
- P1: address before the next significant release or exposure increase.
- P2: schedule as planned engineering work.
- P3: optional improvement or documentation.

Priority must consider exposure, business criticality, and remediation dependencies. Do not map severity mechanically to priority.
