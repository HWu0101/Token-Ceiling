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

Quality is a composite per use case of independent benchmarks (Epoch AI, LMArena) with model makers' own
numbers weighted lower.

Data: LMArena (CC BY 4.0), Epoch AI Benchmarking Hub (CC BY 4.0), model makers' cards, engine release notes
(Basalt, NInfer, Strata). Prices in AUD (USD switchable), November 2026.

A single self-contained HTML file; no tracking, no network requests.
