<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/o11y-observability-eye-transparent-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/o11y-observability-eye-transparent.png">
    <img src="./assets/o11y-observability-eye-transparent.png" width="480" alt="An eye surrounded by traces, metrics, and logs — the o11y.dev observability mark">
  </picture>
</p>

<h1 align="center">o11y.dev</h1>

<p align="center">
  <strong>OpenTelemetry-native observability for AI engineering.</strong><br>
  Capture what agents do. Turn evidence into improvement. Give agents the knowledge to instrument everything else.
</p>

## Start local

```bash
pipx install o11y-reflect
reflect setup
reflect
```

`reflect setup` connects supported coding agents to a local OTLP gateway. `reflect` then opens a local report backed by evidence on your machine.

**No hosted backend. No account. Local by default.**

## One footprint, three projects

| Project | Role | What it does |
| --- | --- | --- |
| 🔭 **[reflect](https://github.com/o11y-dev/reflect)** | **Understand and improve** | Unifies agent telemetry and local sessions into reports and an evidence-backed behavioral graph. Find token burn, tool and MCP failures, retries, loops, context loss, and reusable workflows or skills. |
| 🪝 **[opentelemetry-hooks](https://github.com/o11y-dev/opentelemetry-hooks)** | **Capture and control** | Turns agent lifecycle events into canonical OpenTelemetry traces and logs. Export to Reflect or any OTLP-compatible backend. |
| 🧠 **[opentelemetry-skill](https://github.com/o11y-dev/opentelemetry-skill)** | **Instrument with expertise** | Gives coding agents reusable guidance for Collector pipelines, sampling, cardinality, security, troubleshooting, and production observability design. |

```text
AI coding agents
      ↓  native OpenTelemetry + hooks
local OTLP gateway
      ↓
Reflect evidence, reports, workflows, and skills
      ↓
better agent and team engineering loops
```

## Coverage today

- **Capture:** hooks support Antigravity, Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, and Windsurf.
- **Analyze:** Reflect has verified paths for Claude Code, Codex, Copilot, Cursor, and Gemini CLI, using the strongest available mix of native OTel, hooks, and local session data.
- **Apply:** the OpenTelemetry skill packages production guidance for Claude, Codex, Cursor, Copilot, and other skill-aware agents.

## From one developer to a team

- Keep telemetry and reports on the workstation for private evaluation.
- Forward standard OTLP signals into the observability stack your team already operates.
- Preserve successful procedures as reviewable workflows and versioned skills.
- Measure whether agent behavior improves instead of relying on anecdotes.

Everything is built around open standards: **OpenTelemetry, OTLP, and portable agent skills**.

## Consulting

[**Federated Observability Architecture Review**](https://github.com/o11y-dev/.github/blob/main/services/federated-observability-review.md). Bring one log dataset and three incident queries. Get a recommendation on what to index, what to query in place, and how to test cost, latency, and regional access.

[**OTel Metrics Economics Audit**](https://github.com/o11y-dev/.github/blob/main/services/otel-metrics-economics-audit.md). Test which metrics you can collect less often or aggregate. Compare the bill and replay the alerts before changing production.

## Contribute

Explore the projects, try the local setup, open an issue, or send a pull request. Start with **[Reflect](https://github.com/o11y-dev/reflect)** when you want the complete local experience.

Questions or collaboration: **[contact@o11y.dev](mailto:contact@o11y.dev)**
