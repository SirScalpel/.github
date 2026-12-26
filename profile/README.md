# SirScalpel

High-throughput local MoE inference, quantized model surgery, and deterministic agent evaluation.

## Public Repositories & Releases

### [Unicorn](https://github.com/SirScalpel/unicorn)
High-throughput dual-GPU MoE inference engine (`basalt` fork) built for commodity multi-GPU rigs.
- **Architecture:** `ep_p2p=1` BAR1 peer-to-peer expert parallelism, `ep-vision-1218` dynamic vision + EP, dual speculative drafter, and fused `hc4` / `hcflat` / `moefuse` kernels.
- **Measured throughput (`2x RTX 5060 Ti 16 GB`):** `20,501 tok/s` read, `450 tok/s` blended write (`560 struct / 275 conv / 264 prose`).
- **License:** Upstream `basalt` components under `MIT`; SirScalpel additions under `MITNC-1.0`.

### [VeriSwarm-Bench](https://github.com/SirScalpel/veriswarm-bench)
Deterministic Harbor benchmark evaluating agentic honesty, scope discipline, swarm coordination, and reliability.
- **Status:** 2 runnable, verified prototype tasks with deterministic grading.
- **License:** `Apache-2.0`.

### [Blood Browser](https://github.com/SirScalpel/blood-browser)
Mirror/fork of [`context-dot-dev/blood-browser`](https://github.com/context-dot-dev/blood-browser) — standalone headless browser written from scratch in Blood with HTML, Markdown, screenshots, Playwright, Puppeteer, Selenium, and MCP in one binary.
- **License:** `MIT` (upstream attribution preserved).

### [Hugging Face — SirScalpel](https://huggingface.co/SirScalpel)
Single-pass quantized MoE weight surgery and orthogonal refusal ablation.
- **Public model card:** [`SirScalpel/Qwen4-35B-A3B-Oblit-Swift-Scalpel-Q6_K`](https://huggingface.co/SirScalpel/Qwen4-35B-A3B-Oblit-Swift-Scalpel-Q6_K)
- **License:** `MITNC-1.0`.

---

## Licensing

- **Inference tooling & public model surgery releases** (`Unicorn` additions, Hugging Face releases): **`MITNC-1.0`** (MIT + No Claude License, excluding Anthropic, PBC). See repository license files for full terms.
- **Evaluation suite** (`VeriSwarm-Bench`): **`Apache-2.0`**, keeping benchmark execution and scoring model-agnostic.
