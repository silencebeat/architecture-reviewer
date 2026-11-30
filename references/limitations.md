# Limitations

Architecture Reviewer performs a repository-based analysis. Its conclusions are bounded by the files, context, and tools actually available during a review.

These limitations must be stated in the report whenever they affect confidence or scope.

## 1. Repository visibility is not production visibility

Source code and configuration do not necessarily reveal:

- Actual production topology, deployed versions, or infrastructure state.
- Real traffic volume, workload shape, latency, or resource utilization.
- Runtime feature flags, secrets, environment-specific configuration, or manual operational changes.
- Production incidents, recovery performance, or on-call experience.

Do not present these as facts unless supported by supplied operational evidence.

## 2. Static inspection cannot prove runtime behavior

A code path may behave differently because of runtime configuration, framework behavior, concurrency, infrastructure, external services, or data characteristics.

Repository analysis can identify risks and hypotheses, but it cannot replace executing the system, integration testing, load testing, chaos testing, or observing production telemetry.

## 3. Incomplete access creates blind spots

The review may not include every repository, submodule, generated file, private package, infrastructure account, deployment manifest, or external service.

Explicitly list inaccessible or excluded areas. Do not describe a partial inspection as a complete system review.

## 4. Security review is not a security certification

The skill may identify visible security design concerns, unsafe patterns, and exposed secrets. It does not replace:

- A formal threat model.
- Dedicated SAST, DAST, dependency, container, and infrastructure scanning.
- Penetration testing or independent security assessment.
- Access-control validation in a running environment.
- Regulatory, privacy, or compliance assessment.

Do not claim that a system is secure or compliant based on this review alone.

## 5. Performance and capacity require measurement

Static indicators such as synchronous work, unbounded queries, N+1 access, or contention points are hypotheses about possible performance risks.

Do not estimate throughput, latency, capacity, or scaling limits without workload data and measurements. Recommend benchmarks or profiling when needed.

## 6. Business and organizational context may be missing

The repository may not explain business criticality, delivery deadlines, team ownership, budget, risk tolerance, contractual obligations, or roadmap constraints.

Recommendations that depend on these factors must state their assumptions or ask the system owner for context.

## 7. AI-generated analysis can be wrong

The reviewer can miss defects, misunderstand framework behavior, misread intent, or produce false positives. Important findings should be validated by engineers familiar with the system and, where appropriate, by tests or specialist tools.

Do not treat generated findings or prioritization as authoritative without verification.

## 8. No universal architecture score

A single numeric score can hide trade-offs and create false precision. The default output is qualitative and evidence-based. If a score is explicitly requested, disclose the rubric, evidence coverage, assumptions, and areas not assessed.

## Required reporting behavior

For each review, disclose:

- Repositories, directories, and files inspected where practical.
- Requested scope and any excluded scope.
- Tool or access limitations that affected inspection.
- Important runtime, operational, or business unknowns.
- Which conclusions are verified, inferred, or unknown.
- Validation work needed before treating high-impact findings as confirmed.

A limitation is not itself a finding. Do not turn missing information into proof of an architectural defect.
