# Metrics economics worksheet

Complete one sheet per candidate change. Keep customer inputs private. Label each figure measured, estimated, or unknown.

| Input | Baseline | Candidate |
| --- | --- | --- |
| Metric family, owner, receiver, environment | | |
| Measurement period, workload and node-hours | | |
| Collection interval and retained dimensions | | |
| Accepted points per minute and active series | | |
| Stored GiB per day and retention | | |
| Collector CPU, memory, drops and retries | | |
| Contract meter, tiers, included usage and minimum spend | | |
| Monthly modeled invoice and incremental infrastructure cost | | |

**Compare invoices, not just points.** Apply the same contract to total account usage before and after replacing the affected workload. Use invoice aggregation windows. Count storage only if billed separately. Show capacity freed under a commitment separately from cash saved. Net monthly saving = baseline invoice minus candidate invoice minus incremental monthly infrastructure cost. List one-time work separately.

**Worked example (illustrative rates).** At $2 per million points with a $1,000 monthly minimum, moving total usage from 600M to 450M points moves the invoice from $1,200 to $1,000. With $50/month additional infrastructure, net saving is $150/month. At a flat active-series price with unchanged series count, the same interval change alone saves $0 on that meter.

| Replay check | Owner and agreed tolerance | Baseline | Candidate | Pass? |
| --- | --- | --- | --- | --- |
| Known incident: did the alert fire, and how late? | | | | |
| SLO: numerator, denominator and burn-rate decision | | | | |
| Incident query: can on-call still isolate the affected workload? | | | | |
| Dashboard: missing series, changed units or misleading aggregation | | | | |

For interval tests, replay at multiple collection offsets to expose short spikes. For label changes, verify aggregation semantics before dropping dimensions; merging counters or histogram series incorrectly can distort rates or quantiles. Validate actual ingestion with a shadow pipeline when feasible. Mark untested behavior unknown.

**Decision:** keep / canary / reject. Record projected monthly cash change, capacity freed, evidence period, confidence, owner and expiry date. For a canary, pin the previous config and limit the rollout to one workload. Roll back if any agreed fidelity check fails or telemetry drops exceed baseline tolerance. Reconcile the estimate with the next invoice.
