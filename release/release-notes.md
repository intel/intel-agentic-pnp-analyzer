# Intel® Agentic Power and Performance Analyzer v1.0.0 — Release Notes

**Intel® Agentic Power and Performance Analyzer** (`Intel® Agentic PnP Analyzer`, formerly `AgentPnPAnalyzer`) is a plug-and-play benchmarking tool for measuring quality, latency, power, and energy of agentic AI workloads on Intel platforms.

## Release Highlights

- **Windows 11 & Linux Support:** Native portable packages for Windows 11 and Linux, with bundled Python runtime, MCP servers, and skills.
- **Synchronized Hardware Telemetry:** Integrated Intel® SoCWatch and Intel® Power and Thermal Analysis Tool (PTAT) support, with interactive energy timeline charts aligned to model and agent activity phases.
- **Ready-to-Run Workloads & Harnesses:** Built-in agentic workloads including SWE-bench (Offline / Lite), plus a dedicated DeepSeek harness.
- **Claude Agent SDK Support:** Full support across both OpenVINO Model Server (OVMS) and `llama.cpp` inference backends.
- **Streamlined Results View & Lab Automation:** Side-by-side PnP and timeline visualization in the GUI, plus CLI batch scripts (`batch-test.ps1` / `batch-test.sh`) for unattended lab sweeps and comparative reporting.

## Overview

Intel® Agentic PnP Analyzer unifies workload execution, hardware telemetry collection, quality scoring, and reporting into a single workflow. Its plug-and-play architecture allows comparing models, agent frameworks, inference backends, and tool configurations without modifying application code.

## What's Included

- Portable Windows and Linux executables (`Intel-Agentic-PnP-Analyzer-1.0.0-win.zip` / `Intel-Agentic-PnP-Analyzer-1.0.0-linux.tar.gz`)
- Batch automation scripts for lab testing, bundled MCP servers, and skills
- Workload definitions (including SWE-bench Offline/Lite), configuration templates, and PTAT / SoCWatch telemetry profiles
- In-app user documentation, extension guidance, and plug-in integration references

## Supported Agent Frameworks & Backends

### Agent Frameworks & Harnesses

- Microsoft Agent Framework (MAF)
- OpenAI Agents SDK
- LangChain Deep Agents
- Claude Agent SDK (OVMS and `llama.cpp`)
- DeepSeek Harness

### Inference Backends

- OVMS (OpenVINO Model Server)
- `llama.cpp` (GGUF)

## Requirements and Known Limitations

### System Requirements

- **Hardware:** Intel AI PC based on Meteor Lake (MTL) or newer platforms
- **Operating Systems:** Windows 11 or Linux
- **Network:** Internet access for initial automatic download and configuration of OVMS, `llama.cpp` binaries, and workload models (offline execution is supported for SWE-bench Lite once cached; proxy environments require proxy configuration during initial setup)

### Known Limitations

- Hardware-level power and telemetry collection via SoCWatch and PTAT requires Administrator (Windows) or root (Linux) privileges.
- PTAT and SoCWatch power telemetry readings are inaccurate when Secure Boot is enabled.
- Psys power readings may be inaccurate due to underlying telemetry tool limitations.
- ModelScope is not currently supported in the PRC; a VPN is required for initial downloads.

## Disclaimer

- **Manifest Responsibility:** Users are responsible for reviewing and validating any custom or edited manifests (including prompts, model settings, and granted MCP/tool capabilities) before execution.
- **AI Output Limitations:** AI models can produce inaccurate, incomplete, or unexpected outputs; generated artifacts and benchmark results should be reviewed accordingly.
- **Hardware Capability & Scoring:** Benchmark quality, latency, and power/energy scores depend on platform compute, memory, thermal, and power capabilities. Systems with limited hardware resources or heavy background load may experience slower throughput, timeouts, or lower scores.

## Documentation & Support

- **Documentation:** In-app user and benchmark guides (Help menu)
- **Support & Feedback:** Contact [fred@intel.com](mailto:fred@intel.com)
