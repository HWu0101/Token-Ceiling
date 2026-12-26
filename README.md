---
title: Token Ceiling
emoji: 🖥️
colorFrom: indigo
colorTo: gray
sdk: static
app_file: index.html
pinned: false
license: mit
short_description: How fast local LLMs could run on your hardware
---

# Token Ceiling

How fast local LLMs could run on your hardware, and how fast they run today.

What fits on your machine, the fastest it could possibly go, what is achieved today, and how much room is left,
for open-weight models at 4-bit.

New inference engines (speculative decoding, hot-expert caching, NVFP4 kernels) keep moving the speed anyone
can get, so a single "expected tok/s" goes stale quickly. This page shows three layers for every model on every
machine instead:

- **Theoretical max**: the memory-bandwidth ceiling, stretched by speculative decoding where the model has a
  drafter. It ranks and filters everything.
- **Out of the box**: a calibrated llama.cpp-class estimate.
- **Measured**: the best published run we know of, dated, with its engine.

Three ways in: *I have a machine*, *I want a model*, *I have a budget*. Build your own machine from parts (cards,
platform, RAM, or a unified-memory computer); it is saved on your device only.

Context choices are 128k, 256k, 512k and 1M (1,000,000 tokens). Extended windows may require model-specific
settings. At 512k and 1M, only runs recorded at the selected context count as measurements.

Quality ranks models on available results for each use case. Benchmarks share a common scale and related
versions share weight. Missing tests do not pull a model toward the median. The band indicates approximate
uncertainty. Maker results carry less weight. Their standings are calibrated against independent tests
when at least eight models overlap and leave-one-out error improves. Raw results stay unchanged.

Additional evaluations include Cognition, Terminal-Bench, Vals AI, Datacurve, Bug Hunt Bench and Mercor.
Results from hosted models may differ from local quantized builds.

Data: LMArena (CC BY 4.0), Epoch AI Benchmarking Hub (CC BY 4.0), model makers' cards, engine release notes
(Basalt, NInfer, Strata). Prices in AUD (USD switchable), December 2026.

A single self-contained HTML file; no tracking, no network requests.
