# Intel® Agentic Power and Performance Analyzer

**Intel® Agentic Power and Performance Analyzer** (`Intel® Agentic PnP Analyzer`) is a plug-and-play benchmarking tool for evaluating the **quality, latency, power, and energy** of agentic AI workloads on Intel® platforms.

It unifies workload execution, hardware telemetry collection, automated scoring, and comparative reporting into a single workflow — making it easy to compare how models, agent frameworks, inference backends, and tool configurations behave end to end on Intel AI PCs.

---

## Key Capabilities

- **End-to-End Agentic PnP Analysis:** Run realistic multi-step agentic workloads while automatically capturing task quality, time-to-first-token (TTFT), decode throughput (tokens/sec), end-to-end duration, and energy consumption.
- **Synchronized Hardware Telemetry:** Collect hardware power, frequency, residency, and thermal data with **Intel® SoCWatch** and other platform telemetry tools, with interactive timeline charts aligned to model and tool execution phases.
- **Plug-and-Play Architecture:** Swap models, agent frameworks, inference backends, skills, and MCP servers through declarative JSON manifests without modifying application code.
- **Interactive GUI & Unattended Lab Automation:** Configure and compare runs visually in the desktop dashboard (HTML reports + Excel matrix export), or automate multi-platform sweeps via the bundled CLI batch scripts (`batch-test.ps1` on Windows, `batch-test.sh` on Linux).
- **Automated Setup:** Automatically downloads and configures supported inference backends and workload models on first run.

<br />

<p align="center">
  <img width="1660" height="611" alt="Agentic Workflow Comparison dashboard displaying illustrative synthetic metrics across runs" src="https://github.com/user-attachments/assets/14f6d0c7-35f9-45d1-ad3d-e9cc07176cfc" />
  <br />
  <em>Figure 1: Compare agentic workflows across frameworks, models, and inference backends. Evaluate task quality, execution time, token usage, throughput, tool reliability, and result repeatability in a unified dashboard. (Synthetic data shown for illustration.)</em>
</p>


<p align="center">
  <img width="1490" height="688" alt="Hardware telemetry and workflow correlation chart showing illustrative synthetic power and frequency traces" src="https://github.com/user-attachments/assets/cb06b71b-f37d-4e57-b957-62546f3646a3" />
  <br />
  <em>Figure 2: Correlate agent execution events, model turns, and tool calls with hardware power and frequency telemetry. Identify workload phases and investigate system-level performance and energy behavior beyond model inference alone. (Synthetic data shown for illustration.)</em>
</p>

> *Note: Screenshots use synthesized data for illustration purposes only and do not represent real platform measurements. Displayed results illustrate Agentic-PnP-Analyzer capabilities and should not be interpreted as generalized hardware, model, or framework performance rankings.*


---

## Built-in Workloads

| Workload | Category | Primary Focus | Typical Devices |
|---|---|---|---|
| **App Icons** (`app_icons`) | Creative / Image Gen | Multi-icon generation and validation using an LLM + diffusion image generator | GPU |
| **Stock Market Presentation** (`stock_market_presentation`) | Office / Productivity | Financial data reading and automated PowerPoint deck creation | GPU |
| **Stock Market Presentation with Images** (`stock_market_presentation_with_images`) | Office / Multimodal | Deck creation combined with generated slide visuals | CPU, GPU |
| **Whitepaper to Presentation** (`whitepaper_to_presentation`) | Office / Document | Long-document ingestion, synthesis, and presentation generation | GPU |
| **Meeting Summary Speech** (`meeting_todos`) | Office / Speech (TTS) | Transcript summarization and audio synthesis with Kokoro TTS *(validated on Intel® Lunar Lake and Panther Lake; additional platforms coming soon)* | CPU, GPU |
| **Receipt Financial Analysis** (`receipt_financial_analysis`) | Document / OCR | Receipt OCR extraction, financial spreadsheet analysis, and report generation | GPU, NPU |
| **Concurrent Meeting & Coding** (`concurrent_meeting_coding`) | Multitasking / Coding | Coding workflow executed concurrently with a simulated live meeting load | CPU, GPU, NPU |
| **SWE-bench Lite** (`swebench_lite`) | Software Engineering | Offline repository navigation, bug fixing, patch generation, and unit-test verification | GPU |

---

## Supported Agent Frameworks & Inference Backends

### Agent Frameworks & Harnesses
- Microsoft Agent Framework (MAF)
- OpenAI Agents SDK
- LangChain Deep Agents
- Claude Agent SDK
- DeepSeek Harness

### Inference Backends
- **OpenVINO™ Model Server (OVMS)**
- **`llama.cpp`** (GGUF)

---

## System Requirements

- **Hardware:** Intel® AI PC based on Meteor Lake or newer platforms
- **Operating System:** Windows 11 or Linux (x86_64)
- **Privileges:** Administrator (Windows) or `root` (Linux) privileges maybe be required only when collecting hardware-level telemetry 
- **Network:** Internet access is required for initial automatic download of inference backends and models (offline execution is supported once cached)

---

## Getting Started

1. Download and extract the portable package for your platform (`Windows` `.zip` or `Linux` `.tar.gz`).
2. Launch **`AgentPnPAnalyzer.exe`** (Windows) or **`./AgentPnPAnalyzer`** (Linux) to open the GUI.
3. Select a workload card on the **Configure** tab, choose your model/framework/backend, and click **Run** (or add multiple configurations to a batch).
4. View quality, latency, and synchronized power/energy timelines in **Run History** or open the generated `dashboard.html` report.

For unattended lab runs, use the bundled **`batch-test.ps1`** (Windows) or **`batch-test.sh`** (Linux) script in the package root.

---

## Release Notes

See [Release Notes](./release/release-notes.md) for version highlights, included components, and known limitations.

---

## Disclaimer

- **Manifest Responsibility:** Users are responsible for reviewing and validating any custom or edited manifests before execution.
- **AI Output Limitations:** AI models can generate inaccurate, incomplete, or unexpected outputs; generated artifacts and scores should be reviewed accordingly.
- **Hardware Capability:** Benchmark quality, latency, and power/energy scores depend on platform compute, memory, thermal, and power capabilities. Systems with limited hardware resources may experience slower throughput, timeouts, or lower scores.
