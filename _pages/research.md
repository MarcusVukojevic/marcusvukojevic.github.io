---
layout: plain
title: "Research"
permalink: /research/
excerpt: "Research on trustworthy language models, model efficiency, one-step graph generation, and graph machine learning."
---

I study how intelligent systems can become more reliable, efficient, and better at handling structured data.

## Research areas

- **Trustworthy and grounded LLMs.** My PhD work at the University of Trento looks at how to detect when language models produce unreliable answers and intervene selectively. This includes hallucination detection, grounding, and probabilistic circuits.
- **Efficient language models.** I work on post-training compression and pruning. With SubFit, we replace selected attention and feed-forward submodules with lightweight alternatives and measure what capabilities are preserved.
- **One-step graph generation.** I explore models that produce complete graphs in one neural evaluation, with an emphasis on useful and valid outputs for structured data.
- **Graph machine learning.** RelSC provides homogeneous and multi-relational program graphs for studying how the choice of graph representation affects regression.

<h2 id="research-now">Selected papers</h2>

- [Evolutionary One-Step Generators: Fast and Diverse Sampling for Discrete Design](https://arxiv.org/abs/2610.08367) (2026). EGO trains generators that produce an entire graph in a single neural-network evaluation.
- [From Layers to Submodules: Rethinking Granularity in Replacement-Based LLM Compression](https://arxiv.org/abs/2606.02559) (2026). SubFit compresses LLMs by replacing selected attention and feed-forward submodules with fitted residual bypasses.
- [Hallucination as an Anomaly: Dynamic Intervention via Probabilistic Circuits](https://arxiv.org/abs/2605.05953) (2026). PCNET detects anomalous hidden states and gates corrective decoding only when needed.
- [A Benchmark Dataset for Graph Regression with Homogeneous and Multi-Relational Variants](https://arxiv.org/abs/2505.23875) (2025-26). RelSC provides program-graph benchmarks for homogeneous and heterogeneous graph regression. The paper appeared on arXiv in 2025 and was published in DMLR in 2026.

[All publications]({{ '/publications/' | relative_url }})

<h2 id="collaboration-title">Collaboration</h2>

I am interested in collaborating on factuality, efficient LLMs, one-step graph generation, and applied AI systems. [Get in touch](mailto:{{ site.author.email }}).
