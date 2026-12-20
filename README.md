<div align="center">

# GPU-Hours Atlas (2026–2027)

**A100-Equivalent Compute Map of 3,803 AI Papers Across 33 Research Areas & 145 Sub-Areas**  
*NeurIPS 2026 (669) · ICLR 2027 under review (3,057) · AAAI 2027 (77)*

[![Interactive Explorer](https://img.shields.io/badge/Live_Interactive_Explorer-Open_Dashboard-2563eb?style=for-the-badge)](https://x89zhang.github.io/GPU-hours-atlas/)
[![Papers](https://img.shields.io/badge/Papers-3%2C803-059669?style=for-the-badge)](#summary-table)
[![Areas & Sub-areas](https://img.shields.io/badge/Areas_%2F_Sub--areas-33_%2F_145-7c3aed?style=for-the-badge)](#summary-table)
[![Total A100-eq Compute](https://img.shields.io/badge/Total_Single--Run_Compute-11.77M_A100--eq_h-d97706?style=for-the-badge)](#alternative-rankings)

[Interactive Web Explorer (EN / 中文)](https://x89zhang.github.io/GPU-hours-atlas/) · [Visual Overview](#visual-overview) · [Summary Table](#summary-table) · [Alternative Rankings](#alternative-rankings) · [Key Findings](#key-findings) · [Methodology](#methodology-highlights) · [Full Datasets](#full-datasets)

</div>

---

> **How much A100-equivalent GPU compute does a single full run of a modern AI paper actually require?**  
> We scanned every non-withdrawn listing for **ICLR 2027** (33,171) and **NeurIPS 2026** (9,085) on acceptodds.com plus **AAAI 2027** arXiv papers, extracting **3,803 papers** across **33 areas** (**1,550 exact** with both hours and GPU model reported + **2,253 estimated**, totaling **11,772,470 A100-eq GPU-hours**). All summary statistics are unified in **A100-equivalent GPU-hours**, while individual paper entries preserve raw GPU-hours and exact hardware models.
>
> **中文简介**：本仓库统计了 NeurIPS 2026、ICLR 2027（在审）与 AAAI 2027 共 **33 个方向、3,803 篇论文**的单次完整运行算力。总表全部统一归一化为 **A100 等效卡时**（精确纳入 1,550 篇 + 估算补全 2,253 篇，总计约 **1,177 万 A100 等效卡时**），单篇明细仍完整保留原始卡时与 GPU 型号。点击上方 **[Live Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** 可体验全列排序、3,803 篇论文检索分页、ECharts 交互图表与中英文一键切换。

---

## Visual Overview

*Click any chart below to launch the [Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/) with interactive tooltips, per-paper GPU/raw-hour search, and bilingual (`中文 / EN`) toggle.*

[![Compute Landscape](./assets/compute-landscape.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

[![Per-Paper Compute Distribution](./assets/compute-distribution.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

<details>
<summary><b>▶ Click to view 33-Area Single-Run vs. Whole-Paper Compute Chart (A100-eq Median)</b></summary>

<br/>

[![Single-Run vs Whole-Paper](./assets/compute-skew.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

</details>

---

## Summary Table

All figures are in **A100-equivalent GPU-hours**, showing both **Single-Run** and **Whole-Paper Total** (method + baselines + ablations + seeds + eval) medians & means, sorted by **1-Run Combined Median** (descending). For interactive sorting across all 18 columns and 3,803 individual papers, open the **[Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)**.

| Research Area | Surveyed | Exact | **1-Run Median (A100-eq h)** | 1-Run Mean (h) | **Whole-Paper Median (h)** | Whole-Paper Mean (h) |
|---|---:|---:|---:|---:|---:|---:|
| Harness Learning and Harness–Model Co-Evolution | 29 | 14 (48%) | **951** | 2,013 | **10,261** | 16,700 |
| Agent Reinforcement Learning | 187 | 81 (43%) | **634** | 2,542 | **7,534** | 15,422 |
| Reinforcement Learning for Reasoning | 168 | 61 (36%) | **634** | 1,725 | **7,534** | 19,762 |
| LLM Pretraining, Architecture and Scaling | 203 | 70 (34%) | **500** | 14,412 | **4,777** | 45,017 |
| Diffusion and Visual Generative Models | 433 | 202 (47%) | **381** | 6,584 | **4,444** | 23,261 |
| Multi-Agent / Multi-Role Reinforcement Learning | 30 | 15 (50%) | **356** | 1,016 | **4,920** | 9,108 |
| On-Policy Distillation | 184 | 66 (36%) | **245** | 762 | **3,439** | 6,862 |
| Audio, Speech and Music | 26 | 13 (50%) | **196** | 5,364 | **2,336** | 26,844 |
| Multimodal and Embodied Models | 357 | 166 (46%) | **177** | 6,861 | **2,169** | 25,211 |
| Reasoning and Test-Time Methods (non-RL) | 54 | 14 (26%) | **144** | 267 | **2,613** | 4,504 |
| Benchmarking and Evaluation Methodology | 109 | 30 (28%) | **100** | 2,423 | **1,402** | 12,299 |
| Retrieval, RAG and LLM Applications | 78 | 23 (30%) | **92** | 484 | **1,374** | 3,784 |
| Robot Learning and Autonomous Driving | 73 | 40 (55%) | **75** | 725 | **1,010** | 5,153 |
| Agent Self-Evolution and Search (frozen LLMs) | 101 | 25 (25%) | **70** | 1,277 | **1,296** | 7,255 |
| Agent Failure Attribution and Repair | 7 | 1 (14%) | **70** | 87 | **2,118** | 2,277 |
| AI for Science and Medicine | 334 | 135 (40%) | **64** | 3,961 | **1,109** | 17,650 |
| Representation and Self-Supervised Learning | 49 | 22 (45%) | **50** | 2,110 | **827** | 9,732 |
| Computer Vision and 3D | 187 | 78 (42%) | **38** | 458 | **644** | 3,402 |
| Continual Learning and Knowledge Distillation | 49 | 17 (35%) | **38** | 609 | **722** | 6,761 |
| Preference Optimization and Unlearning | 90 | 36 (40%) | **34** | 218 | **662** | 2,056 |
| Time Series and Spatio-Temporal Learning | 44 | 19 (43%) | **30** | 501 | **486** | 4,925 |
| Multi-Agent Communication and Debate Analysis | 7 | 3 (43%) | **25** | 89 | **488** | 1,158 |
| Interpretability: Probing, Steering and Intervention | 79 | 32 (40%) | **19** | 315 | **411** | 2,537 |
| LLM Fine-Tuning and Adaptation | 124 | 48 (39%) | **16** | 555 | **411** | 4,040 |
| Learning Theory and Optimization | 49 | 13 (26%) | **16** | 167 | **411** | 4,249 |
| Other Applications | 102 | 37 (36%) | **14** | 840 | **295** | 4,892 |
| Multi-Agent System Design and Orchestration | 36 | 16 (44%) | **14** | 589 | **312** | 3,622 |
| Reinforcement Learning (non-LLM) | 100 | 41 (41%) | **13** | 101 | **318** | 5,614 |
| Safety, Security, Privacy and Fairness | 126 | 44 (35%) | **12** | 120 | **279** | 1,440 |
| Graph Learning and Geometric Deep Learning | 34 | 10 (29%) | **10** | 59 | **230** | 844 |
| Probabilistic Methods and Uncertainty | 33 | 13 (39%) | **10** | 35 | **243** | 430 |
| Efficient Inference | 309 | 156 (50%) | **9** | 299 | **219** | 2,598 |
| Causal Discovery and Dynamical Systems | 12 | 9 (75%) | **2** | 25 | **50** | 300 |

---

## Alternative Rankings

Click any panel below to switch views directly on this page:

<details>
<summary><b>▶ Sort by Total A100-eq GPU-Hours — Top 3 = 69.9% of 11.77M h</b></summary>

<br/>

| # | Research Area | Total A100-eq GPU-h | Share of 11.77M h | Surveyed | Combined Median (A100-eq h) |
|---:|---|---:|---:|---:|---:|
| 1 | LLM Pretraining, Architecture and Scaling | **2,925,710** | 24.9% | 203 | 500 |
| 2 | Diffusion and Visual Generative Models | **2,851,023** | 24.2% | 433 | 381 |
| 3 | Multimodal and Embodied Models | **2,449,507** | 20.8% | 357 | 177 |
| 4 | AI for Science and Medicine | **1,322,820** | 11.2% | 334 | 64 |
| 5 | Agent Reinforcement Learning | **475,386** | 4.0% | 187 | 634 |
| 6 | Reinforcement Learning for Reasoning | **289,836** | 2.5% | 168 | 634 |
| 7 | Benchmarking and Evaluation Methodology | **264,074** | 2.2% | 109 | 100 |
| 8 | On-Policy Distillation | **140,116** | 1.2% | 184 | 245 |
| 9 | Audio, Speech and Music | **139,477** | 1.2% | 26 | 196 |
| 10 | Agent Self-Evolution and Search (frozen LLMs) | **128,962** | 1.1% | 101 | 70 |
| 11 | Representation and Self-Supervised Learning | **103,386** | 0.9% | 49 | 50 |
| 12 | Efficient Inference | **92,376** | 0.8% | 309 | 9 |
| 13 | Other Applications | **85,706** | 0.7% | 102 | 14 |
| 14 | Computer Vision and 3D | **85,669** | 0.7% | 187 | 38 |
| 15 | LLM Fine-Tuning and Adaptation | **68,763** | 0.6% | 124 | 16 |
| 16 | Harness Learning and Harness–Model Co-Evolution | **58,365** | 0.5% | 29 | 951 |
| 17 | Robot Learning and Autonomous Driving | **52,889** | 0.4% | 73 | 75 |
| 18 | Retrieval, RAG and LLM Applications | **37,780** | 0.3% | 78 | 92 |
| 19 | Multi-Agent / Multi-Role Reinforcement Learning | **30,473** | 0.3% | 30 | 356 |
| 20 | Continual Learning and Knowledge Distillation | **29,860** | 0.3% | 49 | 38 |
| 21 | Interpretability: Probing, Steering and Intervention | **24,897** | 0.2% | 79 | 19 |
| 22 | Time Series and Spatio-Temporal Learning | **22,030** | 0.2% | 44 | 30 |
| 23 | Multi-Agent System Design and Orchestration | **21,214** | 0.2% | 36 | 14 |
| 24 | Preference Optimization and Unlearning | **19,634** | 0.2% | 90 | 34 |
| 25 | Safety, Security, Privacy and Fairness | **15,143** | 0.1% | 126 | 12 |
| 26 | Reasoning and Test-Time Methods (non-RL) | **14,414** | 0.1% | 54 | 144 |
| 27 | Reinforcement Learning (non-LLM) | **10,086** | 0.1% | 100 | 13 |
| 28 | Learning Theory and Optimization | **8,162** | 0.1% | 49 | 16 |
| 29 | Graph Learning and Geometric Deep Learning | **2,010** | 0.0% | 34 | 10 |
| 30 | Probabilistic Methods and Uncertainty | **1,168** | 0.0% | 33 | 10 |
| 31 | Multi-Agent Communication and Debate Analysis | **620** | 0.0% | 7 | 25 |
| 32 | Agent Failure Attribution and Repair | **609** | 0.0% | 7 | 70 |
| 33 | Causal Discovery and Dynamical Systems | **304** | 0.0% | 12 | 2 |

</details>

<details>
<summary><b>▶ Sort by Surveyed Paper Volume (3,803 papers across 33 areas)</b></summary>

<br/>

| # | Research Area | Surveyed Papers | Exact | Exact % | Combined Median (A100-eq h) | Total A100-eq GPU-h |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Diffusion and Visual Generative Models | **433** | 202 | 46.7% | 381 | 2,851,023 |
| 2 | Multimodal and Embodied Models | **357** | 166 | 46.5% | 177 | 2,449,507 |
| 3 | AI for Science and Medicine | **334** | 135 | 40.4% | 64 | 1,322,820 |
| 4 | Efficient Inference | **309** | 156 | 50.5% | 9 | 92,376 |
| 5 | LLM Pretraining, Architecture and Scaling | **203** | 70 | 34.5% | 500 | 2,925,710 |
| 6 | Agent Reinforcement Learning | **187** | 81 | 43.3% | 634 | 475,386 |
| 7 | Computer Vision and 3D | **187** | 78 | 41.7% | 38 | 85,669 |
| 8 | On-Policy Distillation | **184** | 66 | 35.9% | 245 | 140,116 |
| 9 | Reinforcement Learning for Reasoning | **168** | 61 | 36.3% | 634 | 289,836 |
| 10 | Safety, Security, Privacy and Fairness | **126** | 44 | 34.9% | 12 | 15,143 |
| 11 | LLM Fine-Tuning and Adaptation | **124** | 48 | 38.7% | 16 | 68,763 |
| 12 | Benchmarking and Evaluation Methodology | **109** | 30 | 27.5% | 100 | 264,074 |
| 13 | Other Applications | **102** | 37 | 36.3% | 14 | 85,706 |
| 14 | Agent Self-Evolution and Search (frozen LLMs) | **101** | 25 | 24.8% | 70 | 128,962 |
| 15 | Reinforcement Learning (non-LLM) | **100** | 41 | 41.0% | 13 | 10,086 |
| 16 | Preference Optimization and Unlearning | **90** | 36 | 40.0% | 34 | 19,634 |
| 17 | Interpretability: Probing, Steering and Intervention | **79** | 32 | 40.5% | 19 | 24,897 |
| 18 | Retrieval, RAG and LLM Applications | **78** | 23 | 29.5% | 92 | 37,780 |
| 19 | Robot Learning and Autonomous Driving | **73** | 40 | 54.8% | 75 | 52,889 |
| 20 | Reasoning and Test-Time Methods (non-RL) | **54** | 14 | 25.9% | 144 | 14,414 |
| 21 | Continual Learning and Knowledge Distillation | **49** | 17 | 34.7% | 38 | 29,860 |
| 22 | Representation and Self-Supervised Learning | **49** | 22 | 44.9% | 50 | 103,386 |
| 23 | Learning Theory and Optimization | **49** | 13 | 26.5% | 16 | 8,162 |
| 24 | Time Series and Spatio-Temporal Learning | **44** | 19 | 43.2% | 30 | 22,030 |
| 25 | Multi-Agent System Design and Orchestration | **36** | 16 | 44.4% | 14 | 21,214 |
| 26 | Graph Learning and Geometric Deep Learning | **34** | 10 | 29.4% | 10 | 2,010 |
| 27 | Probabilistic Methods and Uncertainty | **33** | 13 | 39.4% | 10 | 1,168 |
| 28 | Multi-Agent / Multi-Role Reinforcement Learning | **30** | 15 | 50.0% | 356 | 30,473 |
| 29 | Harness Learning and Harness–Model Co-Evolution | **29** | 14 | 48.3% | 951 | 58,365 |
| 30 | Audio, Speech and Music | **26** | 13 | 50.0% | 196 | 139,477 |
| 31 | Causal Discovery and Dynamical Systems | **12** | 9 | 75.0% | 2 | 304 |
| 32 | Agent Failure Attribution and Repair | **7** | 1 | 14.3% | 70 | 609 |
| 33 | Multi-Agent Communication and Debate Analysis | **7** | 3 | 42.9% | 25 | 620 |

</details>

<details>
<summary><b>▶ Filter: Low-Compute Friendly Areas (Combined Median ≤ 25 A100-eq h · 12 Areas)</b></summary>

<br/>

| Research Area | Surveyed | Exact | **1-Run Median (A100-eq h)** | 1-Run Mean (h) | **Whole-Paper Median (h)** | Whole-Paper Mean (h) |
|---|---:|---:|---:|---:|---:|---:|
| Causal Discovery and Dynamical Systems | 12 | 9 (75%) | **2** | 25 | **50** | 300 |
| Efficient Inference | 309 | 156 (50%) | **9** | 299 | **219** | 2,598 |
| Graph Learning and Geometric Deep Learning | 34 | 10 (29%) | **10** | 59 | **230** | 844 |
| Probabilistic Methods and Uncertainty | 33 | 13 (39%) | **10** | 35 | **243** | 430 |
| Safety, Security, Privacy and Fairness | 126 | 44 (35%) | **12** | 120 | **279** | 1,440 |
| Reinforcement Learning (non-LLM) | 100 | 41 (41%) | **13** | 101 | **318** | 5,614 |
| Multi-Agent System Design and Orchestration | 36 | 16 (44%) | **14** | 589 | **312** | 3,622 |
| Other Applications | 102 | 37 (36%) | **14** | 840 | **295** | 4,892 |
| LLM Fine-Tuning and Adaptation | 124 | 48 (39%) | **16** | 555 | **411** | 4,040 |
| Learning Theory and Optimization | 49 | 13 (26%) | **16** | 167 | **411** | 4,249 |
| Interpretability: Probing, Steering and Intervention | 79 | 32 (40%) | **19** | 315 | **411** | 2,537 |
| Multi-Agent Communication and Debate Analysis | 7 | 3 (43%) | **25** | 89 | **488** | 1,158 |

</details>

<details>
<summary><b>▶ Sub-Area Spotlight: Top 20 Highest-Compute Sub-Areas (of 145, ≥ 5 papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Surveyed | 1-Run Median (A100-eq h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|
| 1 | Pretraining data | LLM Pretraining, Architecture and Scaling | 22 | 3,533 | **30,600** |
| 2 | Software engineering and coding agents | Agent Reinforcement Learning | 26 | 1,856 | **15,600** |
| 3 | Tokenizers and autoencoders | Diffusion and Visual Generative Models | 19 | 1,173 | **11,545** |
| 4 | Learned harness and scaffold | Harness Learning and Harness–Model Co-Evolution | 6 | 967 | **10,392** |
| 5 | Tool-use and function-calling agents | Agent Reinforcement Learning | 21 | 951 | **10,261** |
| 6 | Agent memory and context management | Agent Reinforcement Learning | 24 | 951 | **10,261** |
| 7 | Video generation | Diffusion and Visual Generative Models | 75 | 951 | **10,261** |
| 8 | Skill learning with weight updates | Harness Learning and Harness–Model Co-Evolution | 11 | 891 | **9,765** |
| 9 | Harness–model co-evolution | Harness Learning and Harness–Model Co-Evolution | 12 | 975 | **9,726** |
| 10 | Exploration and entropy | Reinforcement Learning for Reasoning | 19 | 792 | **8,925** |
| 11 | GUI, web and computer-use agents | Agent Reinforcement Learning | 6 | 792 | **8,898** |
| 12 | Search and deep-research agents | Agent Reinforcement Learning | 21 | 778 | **8,272** |
| 13 | Reward design and verifiers | Reinforcement Learning for Reasoning | 35 | 634 | **7,534** |
| 14 | Optimizers and training dynamics | LLM Pretraining, Architecture and Scaling | 31 | 500 | **7,515** |
| 15 | RLVR algorithms (GRPO variants, advantages) | Reinforcement Learning for Reasoning | 46 | 618 | **7,388** |
| 16 | Data, curriculum and self-play | Reinforcement Learning for Reasoning | 37 | 634 | **6,958** |
| 17 | Long context | LLM Pretraining, Architecture and Scaling | 17 | 792 | **6,940** |
| 18 | Audio generation and codecs | Audio, Speech and Music | 10 | 750 | **6,370** |
| 19 | RL analysis and scaling | Reinforcement Learning for Reasoning | 24 | 622 | **6,287** |
| 20 | Agentic RL algorithms (credit assignment, rollouts, async) | Agent Reinforcement Learning | 81 | 476 | **6,058** |

</details>

<details>
<summary><b>▶ Sub-Area Spotlight: Top 20 Lowest-Compute Sub-Areas (of 145, ≥ 5 papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Surveyed | 1-Run Median (A100-eq h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|
| 1 | Causal discovery | Causal Discovery and Dynamical Systems | 6 | <1 | **32** |
| 2 | Federated learning | Safety, Security, Privacy and Fairness | 9 | 2 | **57** |
| 3 | Probabilistic generative models | Probabilistic Methods and Uncertainty | 5 | 2 | **59** |
| 4 | Workflow and topology generation | Multi-Agent System Design and Orchestration | 8 | 3 | **87** |
| 5 | KV cache | Efficient Inference | 47 | 2 | **99** |
| 6 | Unlearning | Preference Optimization and Unlearning | 20 | 4 | **100** |
| 7 | Offline RL | Reinforcement Learning (non-LLM) | 11 | 2 | **143** |
| 8 | Quantization | Efficient Inference | 80 | 5 | **143** |
| 9 | Pruning and sparsity | Efficient Inference | 69 | 5 | **143** |
| 10 | Model merging | LLM Fine-Tuning and Adaptation | 16 | 6 | **200** |
| 11 | Privacy | Safety, Security, Privacy and Fairness | 28 | 10 | **224** |
| 12 | Graph neural networks | Graph Learning and Geometric Deep Learning | 25 | 10 | **226** |
| 13 | Graph generation | Graph Learning and Geometric Deep Learning | 5 | 11 | **226** |
| 14 | Evaluation methodology (leaderboards, LLM-as-judge, efficient evaluation) | Benchmarking and Evaluation Methodology | 34 | 12 | **228** |
| 15 | Generalization and learning theory | Learning Theory and Optimization | 7 | 200 | **240** |
| 16 | Serving and systems | Efficient Inference | 26 | 10 | **243** |
| 17 | Jailbreaks and attacks | Safety, Security, Privacy and Fairness | 29 | 10 | **243** |
| 18 | Online RL and policy optimization | Reinforcement Learning (non-LLM) | 33 | 10 | **243** |
| 19 | Forecasting | Time Series and Spatio-Temporal Learning | 17 | 10 | **243** |
| 20 | Other | Other Applications | 47 | 10 | **243** |

</details>

---

## Key Findings

1. **Top 3 Areas Consume ~70% of Total A100-eq Compute**: Single-run compute across all 3,803 papers sums to **11,772,470 A100-eq GPU-hours**. `LLM Pretraining, Architecture and Scaling` (2.93M h, 24.9%), `Diffusion and Visual Generative Models` (2.85M h, 24.2%), and `Multimodal and Embodied Models` (2.45M h, 20.8%) account for **69.9%**; the top 5 reach **85.1%**.
2. **Highest-Median Tier Reaches 500–951 A100-eq GPU-Hours**: `Harness Learning and Harness–Model Co-Evolution` (951 h) leads by A100-eq combined median, followed by `Agent RL` (634 h), `RL for Reasoning` (634 h), `LLM Pretraining` (500 h), and `Diffusion` (381 h) — reflecting heavy reliance on H100/H200/B200 clusters.
3. **Extreme Heavy Tails (20–60× Skew)**: A handful of 100k–1M A100-eq hour runs dominate area means (`AI for Science` mean 3,961 vs. median 64 = **62×**; `Multimodal` mean 6,861 vs. median 177 = **39×**; `LLM Pretraining` mean 14,412 vs. median 500 = **29×**). Always use **medians** for reproducibility budgeting.
4. **Vibrant Single-A100-Day Research Niches**: 12 of 33 areas have a combined median **≤ 25 A100-eq GPU-hours** — notably `Efficient Inference` (309 papers, 9 h), `Safety, Security, Privacy and Fairness` (126 papers, 12 h), and `LLM Fine-Tuning and Adaptation` (124 papers, 16 h).
5. **On-Policy Distillation as a Mid-Compute RL Alternative**: `On-Policy Distillation` (184 papers) sits at a combined median of **245 A100-eq h** (whole-paper median **3,081 h**) — well below `Agent RL` (634 h / 7,534 h) and `RL for Reasoning` (634 h / 7,534 h).
6. **Whole-Paper Compute Runs 8–14× Above a Single Run**: Accounting for baselines, ablations, seeds, sweeps, and evaluation via the empirical power law (`total ≈ 42 × (single-run)^0.76`) lifts typical per-paper compute to **10,261 A100-eq h** for `Harness Co-Evolution` (`10.8×`), **7,534 h** for `Agent RL` & `RL for Reasoning` (`11.9×`), and a mean of **45,017 h** for `LLM Pretraining`.

---

## Methodology Highlights

Full documentation: **[`AI-Compute-2026-2027-methodology.md`](./AI-Compute-2026-2027-methodology.md)**

- **What Is Measured**: Local GPU-hours for **one full run of the paper's main proposed method** (full training pipeline + any local GPU inference required by the method). External API calls/dollar costs, baselines, ablations, and whole-study multi-seed totals are excluded (CPU-only and API-only methods count as `0`).
- **Five-Pass Data Pipeline**:
  1. *Pass 1 (94 papers)*: Hand-verified baseline screening across paper PDFs, OpenReview threads, and code logs with verbatim quotes.
  2. *Pass 2 (Topic Search)*: Keyword search across acceptodds.com (ICLR 2027 / NeurIPS 2026) and arXiv `co:"AAAI 2027"` full text using regex passage filters for GPU models and durations.
  3. *Pass 3 (Tiered Estimates)*: Papers without a usable single-run figure receive rough raw-hour estimates across 4 tiers: **T0** (CPU/API-only → `0`), **T1** (scaling partial/step/whole-study figures), **T2** (stated hardware × typical duration), and **T3** (analogy to comparable papers in the same area; low confidence, within ~2–3×).
  4. *Pass 4 (Full Sweep)*: All **42,256** non-withdrawn ICLR 2027 (33,171) and NeurIPS 2026 (9,085) listings scanned; 3,331 contained GPU-time passages (~9% of submissions), expanding coverage from 17 to 33 areas.
  5. *Pass 5 (Hardware Normalization)*: GPU models detected for 2,310 papers (+ 36 GPU-free); remaining 1,457 estimated from comparable papers in the same area (within 3× raw hours).
- **A100-Equivalent Conversion**: Raw GPU-hours are multiplied by dense BF16 peak TFLOPS relative to NVIDIA A100 (312 TFLOPS) — e.g., `RTX 3090 0.23×`, `H20 0.47×`, `RTX 4090 0.53×`, `A100/A800 1.0×`, `L40S 1.16×`, `H100/H200/GH200 3.17×`, `MI300X 4.19×`, `B200/GB200/B300 7.2×`. Only papers reporting **both** GPU-hours and GPU type (or `0` GPU) count in the **Exact (Included)** columns (`1,550`); all others count in **Estimated** (`2,253`).
- **Key Caveats**: Only ~9% of submissions mention compute in reviews/rebuttals (selection bias toward heavier or reviewer-questioned runs); peak BF16 ratios slightly overstate practical speedups (H100 is typically ~2–3× A100 in practice) and undervalue memory-bound accelerators like H20 for LLM inference/RL rollouts; ICLR 2027 papers remain under review.

<details>
<summary><b>▶ Click to expand full counting rules and conversion factor list</b></summary>

<br/>

- **Metric:** GPU-hours for one full run of the paper's main method, on local GPUs (training plus any inference the method needs). API calls and dollar costs are never counted.
- **CPU-only / API-only** papers use no GPU and count as 0.
- **est.** means derived from reported hardware × wall-clock (or step time × steps), not stated directly by the authors.
- **≥** means a lower bound covering the main training stage, and **≤** an upper bound stated by the authors. Both are included at their stated value.
- When the main method is run at several scales or settings, the mean is used and the range is noted.
- **[ … ]** means no usable reported figure, so the paper counts only in the Estimated columns: nothing reported, only a partial stage (e.g. final stage only, screening only), only a whole-study total, or not confirmed to be API-only.
- **Estimates:** papers without a usable GPU-hour figure get an estimate, shown as "estimate ≈N" (raw GPU-hours) in their bracket note. In order of preference, an estimate scales a partial or whole-study figure to one run, multiplies the stated hardware by a typical duration for that kind of run, or uses comparable papers in the same area that report a figure. API-only or CPU-only methods are estimated as 0. Treat single estimates as rough (often within a factor of 2–3); the Combined columns use all surveyed papers.
- **Units:** section 1 reports A100-equivalent GPU-hours only, so papers on different hardware are comparable. Section 2 lists each paper's raw GPU-hours (one accelerator of the type the paper used, running for one hour), its GPU type and its A100-equivalent value.
- **A100-equivalent (A100-eq):** raw GPU-hours × the GPU's dense BF16 peak throughput relative to an A100 (312 TFLOPS); mixed-hardware runs use the average factor.
- **Included vs. estimated:** a paper counts in the Included (reported) columns only when it reports both its GPU-hours and its GPU type, or uses no GPU. Papers that report GPU-hours without a GPU type keep their reported raw hours, but their type is estimated ("GPU: not stated, est. H100"): it is the most common GPU among papers in the same area with a stated type and a raw-hour count within 3× either way, or else the area's most common GPU. Their A100-eq value is therefore an estimate and counts in the Estimated columns, as do all papers whose hours are estimated.
- **Total (whole-paper) compute:** besides one run of the main method, each paper gets a total for all of its experiments (method, baselines, ablations, seeds, sweeps and evaluation), in A100-eq GPU-hours. It is the authors' stated whole-study figure where one exists (high or medium confidence; marked "total ≈N"), 0 for papers that use no GPU, and otherwise an estimate ("total estimate ≈N"). The estimate comes from a power law fitted on the 28 papers that report both a single-run and a whole-study figure: total ≈ 42 × (single-run raw GPU-hours)^0.76, never below the single run, then converted with the paper's GPU factor. The implied multiplier falls with run size (about 14× at 100 GPU-hours, 8× at 1,000, 2.7× at 100,000), since large runs are repeated less often. Whole-study figures are rarely reported and vary widely (1× to over 100× the single run), so total estimates are rough; reported lower bounds ("over 100,000") are used at their stated value.
- **Conversion factors (× A100):** RTX 3090 0.23 · L20 0.38 · L4 0.39 · V100 / A10 0.4 · RTX 8000 0.42 · H20 0.47 · A40 0.48 · A6000 0.5 · RTX 4090 / A30 0.53 · L40 / RTX 6000 Ada / MI210 0.58 · RTX 5090 0.67 · TPU v5e 0.63 · TPU v4 0.88 · A100 / A800 / Ascend 910B 1.0 · L40S 1.16 · MI250 1.23 · TPU v5p 1.47 · RTX PRO 6000 1.6 · TPU v6e 2.95 · H100 / H800 / H200 / GH200 3.17 · MI300X 4.19 · B200 / GB200 / B300 / GB300 7.2. Real speedups are usually smaller than peak ratios (H100 ≈ 2–3× A100 in practice), and memory-bound work such as LLM inference and RL rollouts runs closer to parity, so H20 in particular is undervalued for rollout-heavy runs. Treat A100-eq figures as approximate.
- **Sub-areas:** each area is split into 2–7 sub-areas (145 in total); each paper was assigned to one sub-area from its title and abstract. Sub-area rows in section 1 use the same statistics as their area; small sub-areas have few papers and noisy statistics.
- **Paper coverage:** every non-withdrawn ICLR 2027 (33,171) and NeurIPS 2026 (9,085) listing on acceptodds.com was scanned. A paper is included when its reviews or author responses mention GPU time; papers that never discuss their compute (about 90% of submissions) are not listed. AAAI 2027 papers come from arXiv papers marked "AAAI 2027" whose full text states GPU time; the official AAAI list was not yet available. The original 17 areas come from the first screening; areas 18–33 were added for the full sweep.
- **Large values:** areas that include large pretraining or video-model runs (up to several hundred thousand GPU-hours) have means far above their medians. The medians are the better guide to a typical paper.
- **Consistency:** the first 480 papers were checked one by one; the later ~3,300 were classified and extracted in batches by the same rules, with spot checks of doubtful and very large values. Treat individual values in the later batches as somewhat less certain.
- **Full methodology:** see AI-Compute-2026-2027-methodology.md.

</details>

---

## Full Datasets

| File | Description |
|---|---|
| [`index.html`](./index.html) | Bilingual (`中文 / EN`) interactive explorer hosted on [GitHub Pages](https://x89zhang.github.io/GPU-hours-atlas/) |
| [`AI-Compute-2026-2027-en-full.md`](./AI-Compute-2026-2027-en-full.md) | Complete English dataset (33 areas in A100-eq, 3,803 papers with raw hours, GPU types & A100-eq) |
| [`AI-Compute-2026-2027-zh-full.md`](./AI-Compute-2026-2027-zh-full.md) | Complete Chinese translation with `总卡时（A100 等效）` column |
| [`AI-Compute-2026-2027-methodology.md`](./AI-Compute-2026-2027-methodology.md) | Full methodology: data sources, 5-pass pipeline, estimation tiers, GPU conversion & limitations |
