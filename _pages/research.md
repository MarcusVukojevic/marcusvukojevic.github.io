---
layout: plain
title: "Research"
permalink: /research/
excerpt: "One-step graph generation and evolutionary algorithms for building diverse candidate libraries within a fixed compute budget."
---

My current research is on one-step graph generation and evolutionary algorithms for discrete design. I want to generate many different candidates that meet a task’s constraints, with enough time and compute left to evaluate them.

## Evolutionary One-Step Generators
{: #ego}

In my first-author paper, [Evolutionary One-Step Generators: Fast and Diverse Sampling for Discrete Design](https://arxiv.org/abs/2610.08367), we use evolution strategies to train a compact generator on scores computed from fully decoded graphs. This lets us account for structural constraints and reward diversity during training. Once trained, the model proposes a complete graph in one neural-network pass. The extra evaluations during training are an investment in keeping repeated sampling cheap.

On NAS-Bench-101, EGO produced about 54% more distinct held-out architectures that met the study’s accuracy cutoff than the continuous-relaxation baseline, with the same budget of 10,000 proposals per model. The baseline achieved higher mean test accuracy across its valid proposals.

## Other research areas

- **Graph machine learning.** RelSC provides homogeneous and multi-relational program graphs for studying how the choice of graph representation affects regression.
- **Trustworthy and grounded LLMs.** I’ve worked on detecting when language models produce unreliable answers and intervening selectively, using probabilistic circuits.
- **Efficient language models.** With SubFit, we study post-training compression by replacing selected attention and feed-forward submodules with lightweight alternatives and measuring what capabilities are preserved.

<h2 id="research-now">Selected papers</h2>

- [Evolutionary One-Step Generators: Fast and Diverse Sampling for Discrete Design](https://arxiv.org/abs/2610.08367) (2026). First-author preprint on low-cost generation of diverse candidate libraries.
- [From Layers to Submodules: Rethinking Granularity in Replacement-Based LLM Compression](https://arxiv.org/abs/2606.02559) (2026). SubFit compresses LLMs by replacing selected attention and feed-forward submodules with fitted residual bypasses.
- [Hallucination as an Anomaly: Dynamic Intervention via Probabilistic Circuits](https://arxiv.org/abs/2605.05953) (2026). PCNET detects anomalous hidden states and gates corrective decoding only when needed.
- [A Benchmark Dataset for Graph Regression with Homogeneous and Multi-Relational Variants](https://arxiv.org/abs/2505.23875) (2025-26). RelSC provides program-graph benchmarks for homogeneous and heterogeneous graph regression. The paper appeared on arXiv in 2025 and was published in DMLR in 2026.

[All publications]({{ '/publications/' | relative_url }})

<h2 id="collaboration-title">Collaboration</h2>

I’m interested in collaborating on graph generation, evolutionary computation, and applications where a diverse set of feasible candidates matters. [Get in touch](mailto:{{ site.author.email }}).
