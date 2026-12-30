# Zilu Tian

I work on AI inference, compilers, and databases. PhD (EPFL).

```text
┌─[ zilu@baseline:~ ]────────────────────────┐
│ $ ./day.sh                                 │
│   coding   12/12 kernels pass             ✓│
│   tennis   cross-court drop shot          ✓│
│   aikido   strike absorbed, ukemi         ✓│
│ █                                          │
└────────────────────────────────────────────┘
```

**On this page:** [What's new](#whats-new) · [Bits & Bytes](https://zilutian.github.io/BitsAndBytes/) · [Books](#books) · [Projects](#projects) · [Research](#selected-publications)

---

## What's new

> **Dec 10, 2026 · New book**
>
> I just published **Matrix**. Start with an 8-bit counter, follow it from Verilog to layout, then run Pico-LLM’s matrix multiplies on a simulated 4×4 tensor tile.
>
> [Read the book](https://zilutian.github.io/Matrix/matrix-book.html) · [Run the labs](https://github.com/ZiluTian/Matrix#1-run-a-matrix-multiply)

## Books

<img src="assets/bookshelf.svg" width="720" alt="Seven books on a wooden shelf, newest first, with Matrix on the left. Book links are listed below.">

- **[Matrix](https://zilutian.github.io/Matrix/matrix-book.html)** · A hands-on guide to chip design, from a counter and GPU warps to running Pico-LLM on a simulated tensor tile. [Source and labs](https://github.com/ZiluTian/Matrix).
- **[Concepts in C++](https://ZiluTian.github.io/concepts-in-cpp/)** · Study modern C++20/23/26 through a primer and nine runnable, self-checking chapters. [Source](https://github.com/ZiluTian/concepts-in-cpp).
- **[Pipeline Bubbles](https://zilutian.github.io/live-pipeline-bubbles/)** · Watch a live inference engine handle prefill, decode, and batching. [Source](https://github.com/ZiluTian/live-pipeline-bubbles).
- **[Build your own OS](https://zilutian.github.io/mini-os/)** · Build a C++20 operating system, from the first context switch to HTTP. [Source](https://github.com/ZiluTian/mini-os).
- **[From BEV to Tokens](https://zilutian.github.io/vlm-book/)** · Follow the tensor shapes from image features to language tokens. [Source](https://github.com/ZiluTian/vlm-book).
- **[大模型推理部署与加速](https://zilutian.github.io/ai-infra-prep/)** · Chinese · Explore LLM inference from KV caching to distributed serving in runnable labs.
- **[MiniShield](https://zilutian.github.io/minishield/)** · Build LLVM passes in C++, from foundations to hardening. [Source](https://github.com/ZiluTian/minishield).

## Projects

- **[watup-llm](https://github.com/ZiluTian/watup-llm)** — Follow the transformer decode hot path through a 12-kernel CUDA GEMV ladder, with cache-cold measurements on an RTX 5090.
- **[it-assistant](https://github.com/ZiluTian/it-assistant)** — Serving Qwen3.8-27B on two GTX 1080 Ti cards: **26.1 vs. 15.4 tok/s** with the model's own MTP head. A separate 4B draft model was slower in that setup. [Benchmark methodology](https://github.com/ZiluTian/it-assistant/blob/main/BENCHMARKS.md).
- **[RegularPathQuery](https://github.com/ZiluTian/RegularPathQuery)** — An output-sensitive C++ graph query engine with parallel execution (ICDT 2026).
- **[mini-os](https://github.com/ZiluTian/mini-os)** — A working OS in C++20: coroutines as processes, a paged address space, 47 syscalls. 23 chapters, a 42-test suite; the cumulative tree builds on Windows and Linux.
- **[live-pipeline-bubbles](https://github.com/ZiluTian/live-pipeline-bubbles)** — A live monitor for a running LLM inference engine: follows real in-flight requests through queue → prefill → decode and detects six bubble conditions from engine metrics.
- **[minishield](https://github.com/ZiluTian/minishield)** — An LLVM New Pass Manager plugin. Stats, CFG analysis, and eligibility checks are implemented; the flattening rewrite is still stubbed in the plugin, with the design covered in the book.
- **[torch-hostdev-lint](https://github.com/ZiluTian/torch-hostdev-lint)** — A static PyTorch linter for CPU↔GPU syncs hidden in hot loops.
- **[gitlab-mr-tracker](https://github.com/ZiluTian/gitlab-mr-tracker)** — A terminal dashboard that follows GitLab CI and discussion as a merge request's head changes.

**Tools I use:** CUDA · Triton · LLVM / MLIR · TVM · PyTorch · llama.cpp · C++ · Scala

---

## Selected publications

- **Z. Tian**, L. Liu. *[Provenance Tracking in AI Compilers through the Lens of Coalgebra](https://arxiv.org/abs/2606.10937).* **arXiv 2026**.
- M. Abo Khamis, A.-M. Hurjui, A. Kara, D. Olteanu, D. Suciu, **Z. Tian**. *Output-sensitive evaluation of acyclic conjunctive regular path queries.* **ICDT 2026**.
- **Z. Tian**, D. Olteanu, C. Koch. *Using process calculus for optimizing data and computation sharing in complex stateful parallel computations.* **SIGMOD 2025**.
- **Z. Tian**, P. Lindner, M. Nissl, C. Koch, V. Tannen. *Generalizing bulk-synchronous parallel processing for data science: From data to threads and agent-based simulations.* **SIGMOD 2023**.
- **Z. Tian**. *Multi-stage vertex-centric programming for agent-based simulations.* **GPCE 2023**.
- A. Pourhabibi Zarandi, S. Gupta, H. Kassir, M. Sutherland, **Z. Tian**, M. P. Drumond, B. Falsafi, C. Koch. *Optimus Prime: accelerating data transformation in servers.* **ASPLOS 2020**.
- **Z. Tian**, H. Ajallooiean. *CloudSuite tutorial.* **ISPASS 2019**.

Patent: hardware acceleration of data transformation (WO2021037341 / US11748254).

## More projects

- [BSPModel](https://github.com/ZiluTian/BSPModel): typed model and staged compiler for parallel stateful computation (SIGMOD 2025)
- [SIGMOD23Experiments](https://github.com/ZiluTian/SIGMOD23Experiments): simulation workloads on Spark, GraphX, Giraph, Flink, and a custom runtime (SIGMOD 2023, GPCE 2023)
- [DifferentiableABS](https://github.com/ZiluTian/DifferentiableABS): differentiable, staged agent-based simulation in Scala
- [DesignConceptsInPL](https://github.com/ZiluTian/DesignConceptsInPL): mini-languages implemented in Scala 3
- [latex-tutorial-chinese](https://github.com/ZiluTian/latex-tutorial-chinese): a systematic Chinese-language LaTeX tutorial (★ 18)
- [scheduleForMe](https://github.com/ZiluTian/scheduleForMe): a personal scheduling app in Scala
