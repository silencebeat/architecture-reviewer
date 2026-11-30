# Architecture Reviewer

A reusable AI skill for evidence-based software architecture reviews.

Architecture Reviewer helps an AI assistant inspect a software repository, understand how the system is structured, identify architectural risks, and produce practical recommendations grounded in source-code evidence.

## What it reviews

- System structure and architectural style
- Module boundaries, coupling, and cohesion
- Dependency direction and circular dependencies
- Data ownership and database access patterns
- API and service integration
- Reliability, failure handling, and resilience
- Scalability and performance risks
- Security boundaries and configuration handling
- Testing, observability, and operational readiness
- Architecture drift between documentation and implementation

## Core principles

1. Evidence before conclusions: findings must point to files, symbols, configuration, or dependency paths.
2. Understand before judging: discover the actual system before recommending changes.
3. Context over dogma: do not impose microservices, DDD, Clean Architecture, or other patterns without a concrete reason.
4. Separate facts from hypotheses: label uncertainty and explain what could not be verified.
5. Prioritize practical risk: recommendations should consider impact, likelihood, effort, and business context.
6. No invented scores: scores must be explained and traceable to observed evidence.

## Repository structure

- SKILL.md — the main skill instructions
- references/ — methodology, quality attributes, risk classification, and evidence rules
- templates/ — reusable report template
- examples/ — illustrative finding examples

## Using with Claude

Use the Agent Skills workflow supported by your Claude client. The skill entry point is SKILL.md. Keep the accompanying references, templates, and examples directories alongside it.

## Using with ChatGPT

A GitHub URL by itself does not guarantee that ChatGPT will automatically load and follow a skill.

To use this framework in ChatGPT:

1. Make this repository available through your connected GitHub integration, if repository access is enabled.
2. Provide SKILL.md and the relevant reference files as uploaded knowledge/instructions, or paste them into the conversation.
3. Ask ChatGPT to review the target repository using the Architecture Reviewer methodology.
4. Ensure ChatGPT can access the target repository. If it cannot, upload the source files or provide an accessible repository connection.

Example request:

> Use the Architecture Reviewer methodology from https://github.com/silencebeat/architecture-reviewer. Review OWNER/REPOSITORY. First map the system and its dependencies, then assess architecture risks. Cite concrete file paths and symbols for every finding. Do not invent evidence. Clearly label anything you cannot verify.

For repeated use, the methodology can be added to a Custom GPT's instructions and knowledge files. Availability of GitHub access depends on the user's ChatGPT integrations and account capabilities.

## Expected output

- Executive summary
- Repository and review scope
- Observed architecture overview
- Findings with severity and evidence
- Risks and trade-offs
- Prioritized recommendations
- Suggested next steps
- Limitations and unverified areas

## Important limitations

Architecture Reviewer is an AI-guided review methodology, not a formal proof of system correctness or a replacement for security testing, load testing, threat modeling, or review by engineers who understand the production environment.

A repository review cannot reliably infer runtime traffic, production topology, real incident history, business criticality, or operational constraints unless that information is provided.

## Status

Initial framework release: v1.0.0. The methodology is language- and framework-agnostic.

## License

MIT
