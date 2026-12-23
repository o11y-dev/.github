# OTel Metrics Economics Audit

Which metrics can you collect less often, aggregate, or stop sending without missing the next incident? We test that question against your alerts and your billing contract.

**Who it is for:** platform and SRE leads facing a metrics overage, a series quota, or a renewal. The result is a decision your on-call lead and budget owner can both use.

**Scope:** one cluster or environment, one metrics backend, and up to three high-volume metric families. Bring a redacted usage breakdown, Collector or scrape configuration, relevant pricing terms, and three operational checks: an alert, an SLO query, and an incident dashboard or investigation. No production write access required.

## How it works

1. **Baseline.** Identify which families drive billed usage. Separate active series, samples, stored bytes, and infrastructure. Record current detection time and what responders can diagnose.
2. **Compare.** Where appropriate, compare 10-, 30-, and 60-second collection with a targeted filter or aggregation. Replay the same workload and known incident across candidates. Check for missed pages, delayed detection, and lost drill-down dimensions.
3. **Decide.** Model baseline and candidate invoices under your actual terms. Rank changes by net savings and fidelity. An unchanged bill or a failed alert test is a reason to keep the current policy.

## What you take away

A per-family decision sheet, a monthly cost range with assumptions, before-and-after operational checks, and a staged configuration change with an owner and rollback criteria. See the [worksheet and worked example](metrics-economics-worksheet.md).

We quote a fixed fee and agree a delivery date after confirming the inputs. The audit covers analysis and a pilot plan. Production rollout is separate. If the available history cannot establish detection impact, we specify a shadow test before recommending a change.

**[Request the audit](mailto:contact@o11y.dev?subject=OTel%20Metrics%20Economics%20Audit)**. Tell us your backend, what drives your bill, and one alert you cannot afford to slow down. Estimates are fine. Please leave out credentials, raw telemetry, and customer identifiers.
