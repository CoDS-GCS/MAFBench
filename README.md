# MAFBench: A Benchmark Suite for Multi-Agent LLM Frameworks

[![Python 3.12.3](https://img.shields.io/badge/python-3.12.3-blue.svg)](https://www.python.org/downloads/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Research](https://img.shields.io/badge/status-research-orange.svg)]()

MAFBench measures how the architecture of an LLM agent framework affects its performance. It fixes the LLM and changes only the design choices: orchestration, memory, planning, specialization and communication topology.

**Paper:** [Architectural Design, Not Only Model Intelligence, Governs Multi-Agent LLM Performance](https://dl.acm.org/doi/10.1145/3856318), Proc. ACM Manag. Data 4(6), 2026 (SIGMOD 2027). [arXiv](https://arxiv.org/abs/2602.03128)

**Main result:** Across nine frameworks, orchestration alone increases latency by over 60×. Schema-constrained planning interfaces reduce accuracy by up to 32 points. A mismatched communication topology drops coordination success from above 90% to below 30%.

[Benchmark modules](#benchmark-modules) | [Reproducibility](#reproducibility--artifacts) | [Citation](#citation)

![MAFBench](slogan.png)

## Why MAFBench?

Existing benchmarks primarily test isolated agent capabilities (reasoning, tool use, memory) without addressing how framework architecture governs performance and scalability. MAFBench fills this gap by:

- Providing controlled evaluation of architectural design decisions under fixed models and tasks
- Isolating framework-level effects from model capabilities and task complexity
- Enabling systematic comparison across orchestration patterns, memory architectures, and coordination mechanisms
- Supporting reproducible analysis of scalability and resource utilization characteristics

## How MAFBench Works

- **Unified execution pipeline**: Standardized interfaces normalize execution across diverse frameworks
- **Standardized configuration & logging**: Consistent measurement and artifact collection
- **Controlled architectural isolation**: Framework behavior evaluated independently of model and task variations
- **Cost-aware backend routing**: Abstracted LLM backends support efficient, framework-agnostic evaluation

## Architectural Taxonomy

MAFBench organizes frameworks along three primary paradigms:

- **Graph-based orchestration**: Workflows modeled as directed graphs with nodes representing computational steps and edges defining control flow
- **Role-based agent systems**: Agents structured around specialized roles with coordination mechanisms routing tasks based on role assignments
- **Environment/simulation-mediated systems**: Agents situated within shared environments where interaction occurs through state and action interfaces

The suite evaluates key architectural dimensions:

- **Orchestration & control flow**: How frameworks structure task execution and manage dependencies
- **Memory architecture**: Long-term retention, learning, and forgetting mechanisms
- **Planning interfaces**: Multi-step reasoning under framework constraints
- **Specialization mechanisms**: Role assignment, task routing, and capability distribution
- **Communication topology & coordination**: Information flow patterns, coordination mechanisms, and topology-induced interaction patterns in multi-agent settings

## Benchmark Modules

### Single-Agent Evaluation

- [Memory](single_agent/memory/readme.md) — Long-term retention, learning, forgetting
- [Planning](single_agent/reasoning/README.md) — Multi-step reasoning under interface constraints
- [Specialization](single_agent/specialization/readme.md) — Role assignment and capability distribution
- [Framework Overhead](single_agent/framework_overhead/README.md) — Orchestration and execution efficiency
- [Tool Use](single_agent/tool_use/README.md) — Architectural integration patterns

### Multi-Agent Evaluation

- [Coordination & Topology](multi_agent/topology/README.md) — Communication patterns and coordination outcomes

## Reproducibility & Artifacts

MAFBench enforces reproducibility through:

- Fixed Python version (3.12.3) and pinned dependencies (`requirements.lock`)
- Per-experiment framework version pins in [`artifacts/experiment_versions.json`](artifacts/experiment_versions.json) (paper footnote: versions are pinned in the artifact)
- Unified execution pipeline with standardized configuration and logging
- Backend abstraction supporting cost-aware, framework-agnostic evaluation
- Experimental results preserved in `results/` for transparency

**AutoGen line.** All AutoGen experiments (overhead, memory, tool use) use Microsoft's rewrite packages `autogen-agentchat` / `autogen-core` / `autogen-ext` **0.7.5** (see `requirements-autogen.lock`). 
<!-- Do **not** install AG2 (`ag2` / `pyautogen`, import name `autogen`); it is unused by MASBench and creates a false dual-stack ambiguity for reviewers. -->

Analysis and interpretation are documented within individual experiment directories and associated publications.

## Citation

If you use MAFBench in academic work, please cite:

```bibtex
@article{orogat2026mafbench,
  author  = {Abdelghny Orogat and Ana Rostam and Essam Mansour},
  title   = {Architectural Design, Not Only Model Intelligence, Governs Multi-Agent LLM Performance},
  journal = {Proc. ACM Manag. Data},
  volume  = {4},
  number  = {6},
  pages   = {1--26},
  year    = {2026},
  doi     = {10.1145/3856318},
  url     = {https://dl.acm.org/doi/10.1145/3856318}
}
```

## License

Copyright 2026 Concordia Data Systems (CoDS) Lab, Concordia University, and the authors. Licensed under the [Apache License 2.0](LICENSE).

Third-party code and datasets keep their original licenses, including `multi_agent/agentsNetOriginalCode`, `single_agent/tool_use/StableToolBench`, and `data/MATH`.
