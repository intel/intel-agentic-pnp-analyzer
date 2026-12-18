# Intel® Agentic Power and Performance Analyzer (Intel® Agentic PnP Analyzer)

Intel® Agentic PnP Analyzer is a benchmark for measuring how responsive, efficient, and power-hungry
agentic AI workloads are when they run on local client hardware. It runs complete agent tasks, such as
turning a whitepaper into a presentation, against a locally served model.

## How it works

```text
Benchmark runner
  |- starts or validates a local OpenAI-compatible model server (OVMS, llama.cpp, ...)
  |- launches an agent harness (e.g. Microsoft Agent Framework)
  |    |- discovers Agent Skills (SKILL.md) and MCP tool servers from a registry
  |    `- lets the model choose its own tool order and workflow
  |- records timing, token usage, tool-call efficiency, and power telemetry
  `- scores the artifacts and renders a standalone dashboard.html for each run
```

- **Open agent workflow:** the runner does not script the task. The model has to find the skills and
  tools it needs and produce the result itself.
- **Pluggable capabilities:** skills (`SKILL.md`) explain how to do the work, and MCP servers carry it
  out. Either can be swapped through configuration.
- **Agent efficiency metrics:** model turns, tool calls and success rate, repeated or failed calls, and
  input/output tokens, attributed to each turn.
- **Energy and power telemetry:** optional CodeCarbon estimates and pluggable hardware telemetry providers.
- **Deterministic scoring:** quality gates check the artifacts, and a 0–100 workload score combines
  duration and energy targets.

## Outputs

Each run writes `result.json` (status and timing), `score.json` (quality checks and score), optional
telemetry JSON files, and `dashboard.html`, a self-contained offline report with KPIs, timeline, quality
checks, artifacts, and telemetry. Batch runs also write `batch.json` and a comparison dashboard.

Scores are workload-specific and provisional. They describe one combination of model, backend,
capabilities, and workload, so they are not universal hardware scores.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

The documentation in this repository is licensed under the
[Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)
license. See [LICENSE](LICENSE).
