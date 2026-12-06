<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="ha_sigil-dark.svg">
  <img src="ha_sigil-light.svg" height="56" alt="HA sigil">
</picture>

# Hans &nbsp;·&nbsp; `infektyd`

![focus](https://img.shields.io/badge/focus-local--first%20AI%20infra-1f6feb?style=for-the-badge)
![swift](https://img.shields.io/badge/Swift-6-orange?style=for-the-badge&logo=swift&logoColor=white)
![afm](https://img.shields.io/badge/Apple-FoundationModels-000000?style=for-the-badge&logo=apple&logoColor=white)

**Marine diesel mechanic by trade. Building local-first AI infrastructure.**

Multi-agent systems that run on your hardware, stay inspectable, and don't depend on the cloud.

> *"Identity loads whole. Knowledge loads chunked."*

**Currently:** Minni · Praxis · SyntraNet.

</div>

<br>

---

## Now

### ᛗ &nbsp; Minni
![status](https://img.shields.io/badge/public-2ea44f?style=flat-square) ![focus](https://img.shields.io/badge/current%20focus-orange?style=flat-square) ![ver](https://img.shields.io/badge/evolving-1f6feb?style=flat-square)

> ***Minni*** — Old Norse for *memory*; the *minni* was also the toast raised so the dead stayed remembered. It descends from PIE ***men-*** ("to mind"), the root behind *mind*, *mnemonic*, Greek *mnēmē*, Sanskrit *manas* — the proto-word for memory, put back to work. The rune is **Mannaz** (ᛗ), the mind rune, from the same family.

*(formerly Sovereign Memory)* — local-first memory **and governance** for AI agents, evolving in the open.

Per-agent vaults with review-first learning: writes are *proposed*, pass a quality gate and operator review, then become durable. Cross-agent handoffs carry identity, principal, and context. Every read and write is audited. Session hooks feed the same memory spine to Claude Code, Codex, Gemini, and Grok — different agents, one shared, inspectable history.

**Shipping now: Threads** *(what `minni:plan` became)* — plans as durable artifacts, not session todo-lists. They survive crash and compaction, one agent's plan is executable by another (Claude writes, Codex runs, both observable), and steps close on an *evidence gate*: not "the agent said done," but the proof passed — test output, serial markers off real hardware.

**Added since:** Living Repo Maps (`minni map`) — subsystem cards pinned to a git commit and flagged stale when the code moves on. Recall comes back as cited evidence, never as instruction. The MCP surface was cut from 43 tools to 12, and it installs from PyPI (`pipx install minni`).

SQLite/WAL is runtime truth · FAISS handles vector recall · native Apple Foundation Models keeps it on-device · no remote service.

[→ infektyd/minni](https://github.com/infektyd/minni)

<br>

---

## Range

| Project | What it does |
|:--|:--|
| 🛠️ &nbsp; [**Praxis**](https://github.com/infektyd/Praxis) | Local-first coding workbench for macOS where AI agents and model providers do real work on your machine with you in charge. A SwiftUI app, a Swift JSON-RPC daemon (`praxisd`), and a thin Compose client that holds no provider keys. Six API-key providers and six vendor CLI agents, each run through its own harness; Praxis never reads or transports subscription tokens. Prototype, verified locally. |
| 🧠 &nbsp; **SyntraNet** <br> *in progress, not published yet* | A small language model built from scratch around the tri-brain idea from Syntra: two different towers (Valon, Modi), a synthesis stack (Drift), and a gate that learns when a second pass is worth the compute. Run as a controlled experiment against three parameter-matched baselines, with pre-training gates that have to pass before a run counts. Stage 0 (37M parameters) is under way on local hardware, with training handed back and forth between an RTX 3060 Ti and Apple Silicon so it keeps going whichever machine is free. No results claimed yet. |
| 🌊 &nbsp; **Horizon E** <br> *private, in progress* | A game and physics engine for macOS, written from scratch in Swift 6 and Metal. A real coastline (Schoodic Peninsula, Maine) built from USGS and NOAA survey data; layered shallow-water, tide, swell and wind solvers checked against conservation and convergence tests; and a socket bridge so AI agents can drive and test the running app under the same limits as a human. |
| 🔩 &nbsp; [**AetherKernel**](https://github.com/infektyd/AetherKernel) | Bare-metal Embedded Swift kernel for a Raspberry Pi 4 — async/await and a custom `SerialExecutor` on real hardware, no OS underneath. Started as a palate cleanser and became the live proving ground for Minni-coordinated agent fleets; surfaced [swiftlang/swift#89835](https://github.com/swiftlang/swift/issues/89835) upstream. Now at Runtime V66: netbooted, with a live UART shell, an SMP concurrency soak, and USB brought up as far as a HID keyboard. |

**Resting:** [llmHub](https://github.com/infektyd/llmHub) — native macOS/iOS agent platform whose memory layer became part of Minni &nbsp;·&nbsp; [Binary-Forge](https://github.com/infektyd/Binary-Forge) — hand-forged x86-64 ELF binaries, no compiler, no libc &nbsp;·&nbsp; [council](https://github.com/infektyd/council) — parallel multi-model deliberation with auditable transcripts

<br>

---

## Research

A paired runtime + harness — Swift agent framework plus the Python eval framework that grades it.

| Project | What it does |
|:--|:--|
| 🪶 &nbsp; [**Syntra**](https://github.com/infektyd/Syntra) | Swift backend that implements a tri-brain orchestration pattern (Valon / Modi / Drift). Vapor REST API, pluggable LLM providers (OpenAI / Anthropic / Grok), built-in tool registry, context & token management. |
| 🧪 &nbsp; [**Syntra-Testing**](https://github.com/infektyd/Syntra-Testing) | Python benchmarking framework — GSM8K, ARC, CMT and custom datasets · grading · matplotlib viz · PDF reports. Used to evaluate Syntra and other agent systems. |

**Datasets** on [🤗 Hugging Face](https://huggingface.co/Infektyd) — eval traces, deliberation transcripts, and dilemma suites generated by these projects:

- [`syntra-evals-dataset`](https://huggingface.co/datasets/Infektyd/syntra-evals-dataset) — 480 examples including a CMT-Benchmark subset for condensed matter physics reasoning.
- [`Syntra-Ethics-Dataset`](https://huggingface.co/datasets/Infektyd/Syntra-Ethics-Dataset) — 177 tri-brain dilemma prompts across `valon_ethics`, `modi_logic`, `drift_resilience`, and `coherence_structures` suites.
- [`syntra-testing-evals-v4`](https://huggingface.co/datasets/Infektyd/syntra-testing-evals-v4) — full benchmark suite (CMT + ARC + GSM8K) with grading tools and sample runs.
- [`council-transcripts`](https://huggingface.co/datasets/Infektyd/council-transcripts) — multi-agent deliberation sessions across Workhorse / Creative / Speed personas, synthesized by a Conductor.

<br>

---

## Stack

<div align="center">

| | |
|--:|:--|
| **Languages** | `Swift 6` &nbsp; `TypeScript` &nbsp; `Python` |
| **Frameworks** | `SwiftUI` &nbsp; `Node` |
| **AI / Agents** | `Apple FoundationModels` &nbsp; `MCP` &nbsp; `JSON-RPC` &nbsp; `multi-agent CLIs (Claude Code · Codex · Gemini · Grok)` |
| **Memory & Retrieval** | `SQLite / FTS5` &nbsp; `FAISS` &nbsp; `sentence-transformers` |

</div>

<br>

---

## How this started

The first thing I built was an assistant for diagnosing engines and walking me through mechanical work. Everything here grew out of that — the agent architectures, the local-first thesis, the focus on inspectable memory.

> *The mechanic's job hasn't changed. The toolbox just got new tools.*

<br>

---

<div align="center">

📍 &nbsp; Southern NJ &nbsp;·&nbsp; 🤗 &nbsp; [huggingface.co/Infektyd](https://huggingface.co/Infektyd) &nbsp;·&nbsp; 𝕏 &nbsp; [@infektyd](https://x.com/infektyd)

</div>
