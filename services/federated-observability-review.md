# Federated Observability Architecture Review

Decide which logs need a fast index and which can stay in object storage. o11y.dev helps platform, SRE, and network teams make that decision against their own incident queries, budget, and regional data rules.

**Start with one dataset.** A useful first case is AWS VPC Flow Logs. An on-call engineer may need recent rejected connections in seconds, while an occasional investigation needs months of history. Those workloads do not necessarily need the same storage or query path.

## What we review

Bring a platform owner, an on-call engineer, and the person who owns data access policy. We scope one dataset, one regional boundary, and three representative queries. We agree on acceptable time to answer before comparing options.

1. Map the existing path from producer and OpenTelemetry gateway through storage and query execution. Track raw records, metadata, and returned results separately.
2. Compare the current indexed baseline with querying an archive in place and a hybrid design. Options can include New Relic Federated Logs, Elastic data federation, or a customer-operated path such as Athena on S3.
3. Compare retention, indexing, gateway processing, query compute, object requests, and transfer at normal and incident query volumes. Separate measured results, estimates, and unknowns.
4. Check whether on-call staff can correlate results with traces, restrict access by tenant, and investigate during a query service outage.

## What you receive

- A placement decision for the dataset: keep indexed, federate, or split by age or use case.
- A diagram showing who can read each copy, where queries run, and where results travel.
- A cost comparison with assumptions, query latency targets, and the usage level at which the recommendation changes.
- A pilot plan with named owners, acceptance tests, and a rollback path. Keeping the current architecture is a valid outcome.

This is an architecture review. Production changes and compliance certification are outside its scope. We agree the fee and delivery window after scoping.

**[Request a review by email](mailto:contact@o11y.dev?subject=Federated%20Observability%20Architecture%20Review)**

Tell us which dataset you want to review, its approximate daily volume and retention, where it lives today, and one question your on-call team needs it to answer. Estimates are fine. Please do not send credentials, raw logs, or customer identifiers.
