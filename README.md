<div align="center">

# GPU-Hours Atlas (2026–2027)

**A100-Equivalent Compute Map of 2,058 Accepted AI Papers Across 33 Research Areas & 144 Sub-Areas**  
*Accepted papers only · NeurIPS 2026 (669) · ICLR 2027 (1,312) · AAAI 2027 (77)*

[![Interactive Explorer](https://img.shields.io/badge/Live_Interactive_Explorer-Open_Dashboard-2563eb?style=for-the-badge)](https://x89zhang.github.io/GPU-hours-atlas/)
[![Accepted Papers](https://img.shields.io/badge/Accepted_Papers-2%2C058-059669?style=for-the-badge)](#summary-table)
[![Areas & Sub-areas](https://img.shields.io/badge/Areas_%2F_Sub--areas-33_%2F_144-7c3aed?style=for-the-badge)](#summary-table)
[![Total A100-eq Compute](https://img.shields.io/badge/Total_1--Run_Compute-7.42M_A100--eq_h-d97706?style=for-the-badge)](#alternative-rankings)

[Interactive Web Explorer (EN / 中文)](https://x89zhang.github.io/GPU-hours-atlas/) · [Visual Overview](#visual-overview) · [Summary Table](#summary-table) · [Alternative Rankings](#alternative-rankings) · [Key Findings](#key-findings) · [Methodology](#methodology-highlights) · [Full Datasets](#full-datasets)

</div>

---

> **How much A100-equivalent GPU compute does a single full run (and whole paper) of an accepted top-venue AI paper actually require?**  
> All **2,058 papers** in this atlas are **accepted papers** from **NeurIPS 2026** (669), **ICLR 2027** (1,312, filtered against the official Dec 16, 2026 OpenReview accept list of 10,876 papers), and **AAAI 2027** (77), spanning **33 areas** and **144 sub-areas** (**909 exact** with both hours and GPU model reported + **1,149 estimated**, totaling **7,423,852 A100-eq 1-run GPU-hours**).
>
> **中文简介**：本仓库汇总了 **NeurIPS 2026（669 篇）、ICLR 2027（1,312 篇，已按 12 月 16 日 OpenReview 官方录用名单剔除全部未录用投稿）与 AAAI 2027（77 篇）** 共 **2,058 篇已录用论文**，覆盖 **33 个大方向、144 个细分方向**。总表统一采用 **A100 等效卡时**（同时提供单次主运行与整篇论文总算力），单篇明细保留原始卡时与 GPU 型号。点击上方 **[Live Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** 可打开支持全列排序、144 细分方向展开/平铺排行、2,058 篇论文检索与中英文一键切换的在线网页版。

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
| Harness Learning and Harness–Model Co-Evolution | 17 | 11 (65%) | **1,280** | 2,558 | **10,932** | 20,400 |
| Agent Reinforcement Learning | 102 | 43 (42%) | **785** | 3,369 | **8,462** | 18,534 |
| Reinforcement Learning for Reasoning | 74 | 26 (35%) | **653** | 1,741 | **7,534** | 28,916 |
| Diffusion and Visual Generative Models | 269 | 133 (49%) | **583** | 4,308 | **6,306** | 20,073 |
| Multi-Agent / Multi-Role Reinforcement Learning | 13 | 6 (46%) | **507** | 865 | **9,260** | 9,309 |
| LLM Pretraining, Architecture and Scaling | 93 | 37 (40%) | **500** | 25,472 | **5,184** | 67,475 |
| Multimodal and Embodied Models | 196 | 102 (52%) | **210** | 9,955 | **2,507** | 33,953 |
| Audio, Speech and Music | 16 | 6 (38%) | **196** | 5,347 | **2,336** | 26,692 |
| On-Policy Distillation | 98 | 40 (41%) | **192** | 811 | **2,912** | 6,958 |
| Reasoning and Test-Time Methods (non-RL) | 35 | 9 (26%) | **144** | 182 | **1,998** | 4,609 |
| Benchmarking and Evaluation Methodology | 56 | 16 (29%) | **130** | 1,679 | **1,502** | 10,642 |
| Representation and Self-Supervised Learning | 25 | 11 (44%) | **100** | 175 | **1,370** | 2,093 |
| AI for Science and Medicine | 171 | 77 (45%) | **73** | 4,580 | **1,103** | 19,500 |
| Agent Self-Evolution and Search (frozen LLMs) | 46 | 15 (33%) | **70** | 770 | **1,249** | 6,176 |
| Retrieval, RAG and LLM Applications | 42 | 13 (31%) | **60** | 332 | **1,030** | 3,209 |
| Agent Failure Attribution and Repair | 4 | 1 (25%) | **60** | 70 | **1,657** | 2,595 |
| Robot Learning and Autonomous Driving | 41 | 23 (56%) | **56** | 508 | **752** | 4,039 |
| Time Series and Spatio-Temporal Learning | 19 | 8 (42%) | **40** | 951 | **561** | 9,064 |
| Preference Optimization and Unlearning | 53 | 18 (34%) | **40** | 308 | **698** | 2,729 |
| Computer Vision and 3D | 127 | 58 (46%) | **38** | 462 | **588** | 3,630 |
| Continual Learning and Knowledge Distillation | 24 | 11 (46%) | **27** | 272 | **518** | 2,656 |
| Multi-Agent Communication and Debate Analysis | 5 | 1 (20%) | **25** | 88 | **488** | 1,182 |
| Interpretability: Probing, Steering and Intervention | 49 | 23 (47%) | **19** | 478 | **411** | 3,619 |
| Reinforcement Learning (non-LLM) | 47 | 21 (45%) | **17** | 70 | **411** | 9,732 |
| LLM Fine-Tuning and Adaptation | 61 | 27 (44%) | **16** | 399 | **388** | 3,197 |
| Learning Theory and Optimization | 19 | 8 (42%) | **16** | 109 | **347** | 1,286 |
| Multi-Agent System Design and Orchestration | 20 | 10 (50%) | **13** | 60 | **312** | 842 |
| Graph Learning and Geometric Deep Learning | 18 | 4 (22%) | **12** | 32 | **245** | 551 |
| Efficient Inference | 164 | 87 (53%) | **11** | 325 | **243** | 2,928 |
| Other Applications | 54 | 20 (37%) | **10** | 1,462 | **242** | 7,407 |
| Safety, Security, Privacy and Fairness | 70 | 30 (43%) | **10** | 93 | **224** | 1,288 |
| Probabilistic Methods and Uncertainty | 22 | 8 (36%) | **8** | 20 | **176** | 346 |
| Causal Discovery and Dynamical Systems | 8 | 6 (75%) | **<1** | 32 | **32** | 330 |

---

## Alternative Rankings

Click any panel below to switch views directly on this page:

<details>
<summary><b>▶ Sort by Total 1-Run A100-eq GPU-Hours — Top 3 = 73.8% of 7.42M h</b></summary>

<br/>

| # | Research Area | Total 1-Run A100-eq GPU-h | Share of 7.42M h | Accepted | Combined Median (A100-eq h) |
|---:|---|---:|---:|---:|---:|
| 1 | LLM Pretraining, Architecture and Scaling | **2,368,899** | 31.9% | 93 | 500 |
| 2 | Multimodal and Embodied Models | **1,951,110** | 26.3% | 196 | 210 |
| 3 | Diffusion and Visual Generative Models | **1,158,775** | 15.6% | 269 | 583 |
| 4 | AI for Science and Medicine | **783,168** | 10.5% | 171 | 73 |
| 5 | Agent Reinforcement Learning | **343,667** | 4.6% | 102 | 785 |
| 6 | Reinforcement Learning for Reasoning | **128,838** | 1.7% | 74 | 653 |
| 7 | Benchmarking and Evaluation Methodology | **94,046** | 1.3% | 56 | 130 |
| 8 | Audio, Speech and Music | **85,547** | 1.2% | 16 | 196 |
| 9 | On-Policy Distillation | **79,444** | 1.1% | 98 | 192 |
| 10 | Other Applications | **78,962** | 1.1% | 54 | 10 |
| 11 | Computer Vision and 3D | **58,656** | 0.8% | 127 | 38 |
| 12 | Efficient Inference | **53,366** | 0.7% | 164 | 11 |
| 13 | Harness Learning and Harness–Model Co-Evolution | **43,480** | 0.6% | 17 | 1,280 |
| 14 | Agent Self-Evolution and Search (frozen LLMs) | **35,442** | 0.5% | 46 | 70 |
| 15 | LLM Fine-Tuning and Adaptation | **24,322** | 0.3% | 61 | 16 |
| 16 | Interpretability: Probing, Steering and Intervention | **23,404** | 0.3% | 49 | 19 |
| 17 | Robot Learning and Autonomous Driving | **20,814** | 0.3% | 41 | 56 |
| 18 | Time Series and Spatio-Temporal Learning | **18,064** | 0.2% | 19 | 40 |
| 19 | Preference Optimization and Unlearning | **16,311** | 0.2% | 53 | 40 |
| 20 | Retrieval, RAG and LLM Applications | **13,930** | 0.2% | 42 | 60 |
| 21 | Multi-Agent / Multi-Role Reinforcement Learning | **11,251** | 0.2% | 13 | 507 |
| 22 | Safety, Security, Privacy and Fairness | **6,532** | 0.1% | 70 | 10 |
| 23 | Continual Learning and Knowledge Distillation | **6,521** | 0.1% | 24 | 27 |
| 24 | Reasoning and Test-Time Methods (non-RL) | **6,362** | 0.1% | 35 | 144 |
| 25 | Representation and Self-Supervised Learning | **4,386** | 0.1% | 25 | 100 |
| 26 | Reinforcement Learning (non-LLM) | **3,298** | 0.0% | 47 | 17 |
| 27 | Learning Theory and Optimization | **2,070** | 0.0% | 19 | 16 |
| 28 | Multi-Agent System Design and Orchestration | **1,208** | 0.0% | 20 | 13 |
| 29 | Graph Learning and Geometric Deep Learning | **568** | 0.0% | 18 | 12 |
| 30 | Multi-Agent Communication and Debate Analysis | **440** | 0.0% | 5 | 25 |
| 31 | Probabilistic Methods and Uncertainty | **432** | 0.0% | 22 | 8 |
| 32 | Agent Failure Attribution and Repair | **281** | 0.0% | 4 | 60 |
| 33 | Causal Discovery and Dynamical Systems | **258** | 0.0% | 8 | <1 |

</details>

<details>
<summary><b>▶ Sort by Accepted Paper Volume (2,058 papers across 33 areas)</b></summary>

<br/>

| # | Research Area | Surveyed Papers | Exact | Exact % | Combined Median (A100-eq h) | Total A100-eq GPU-h |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Diffusion and Visual Generative Models | **269** | 133 | 49.4% | 583 | 1,158,775 |
| 2 | Multimodal and Embodied Models | **196** | 102 | 52.0% | 210 | 1,951,110 |
| 3 | AI for Science and Medicine | **171** | 77 | 45.0% | 73 | 783,168 |
| 4 | Efficient Inference | **164** | 87 | 53.0% | 11 | 53,366 |
| 5 | Computer Vision and 3D | **127** | 58 | 45.7% | 38 | 58,656 |
| 6 | Agent Reinforcement Learning | **102** | 43 | 42.2% | 785 | 343,667 |
| 7 | On-Policy Distillation | **98** | 40 | 40.8% | 192 | 79,444 |
| 8 | LLM Pretraining, Architecture and Scaling | **93** | 37 | 39.8% | 500 | 2,368,899 |
| 9 | Reinforcement Learning for Reasoning | **74** | 26 | 35.1% | 653 | 128,838 |
| 10 | Safety, Security, Privacy and Fairness | **70** | 30 | 42.9% | 10 | 6,532 |
| 11 | LLM Fine-Tuning and Adaptation | **61** | 27 | 44.3% | 16 | 24,322 |
| 12 | Benchmarking and Evaluation Methodology | **56** | 16 | 28.6% | 130 | 94,046 |
| 13 | Other Applications | **54** | 20 | 37.0% | 10 | 78,962 |
| 14 | Preference Optimization and Unlearning | **53** | 18 | 34.0% | 40 | 16,311 |
| 15 | Interpretability: Probing, Steering and Intervention | **49** | 23 | 46.9% | 19 | 23,404 |
| 16 | Reinforcement Learning (non-LLM) | **47** | 21 | 44.7% | 17 | 3,298 |
| 17 | Agent Self-Evolution and Search (frozen LLMs) | **46** | 15 | 32.6% | 70 | 35,442 |
| 18 | Retrieval, RAG and LLM Applications | **42** | 13 | 31.0% | 60 | 13,930 |
| 19 | Robot Learning and Autonomous Driving | **41** | 23 | 56.1% | 56 | 20,814 |
| 20 | Reasoning and Test-Time Methods (non-RL) | **35** | 9 | 25.7% | 144 | 6,362 |
| 21 | Representation and Self-Supervised Learning | **25** | 11 | 44.0% | 100 | 4,386 |
| 22 | Continual Learning and Knowledge Distillation | **24** | 11 | 45.8% | 27 | 6,521 |
| 23 | Probabilistic Methods and Uncertainty | **22** | 8 | 36.4% | 8 | 432 |
| 24 | Multi-Agent System Design and Orchestration | **20** | 10 | 50.0% | 13 | 1,208 |
| 25 | Time Series and Spatio-Temporal Learning | **19** | 8 | 42.1% | 40 | 18,064 |
| 26 | Learning Theory and Optimization | **19** | 8 | 42.1% | 16 | 2,070 |
| 27 | Graph Learning and Geometric Deep Learning | **18** | 4 | 22.2% | 12 | 568 |
| 28 | Harness Learning and Harness–Model Co-Evolution | **17** | 11 | 64.7% | 1,280 | 43,480 |
| 29 | Audio, Speech and Music | **16** | 6 | 37.5% | 196 | 85,547 |
| 30 | Multi-Agent / Multi-Role Reinforcement Learning | **13** | 6 | 46.2% | 507 | 11,251 |
| 31 | Causal Discovery and Dynamical Systems | **8** | 6 | 75.0% | <1 | 258 |
| 32 | Multi-Agent Communication and Debate Analysis | **5** | 1 | 20.0% | 25 | 440 |
| 33 | Agent Failure Attribution and Repair | **4** | 1 | 25.0% | 60 | 281 |

</details>

<details>
<summary><b>▶ Filter: Low-Compute Friendly Areas (1-Run Median ≤ 25 A100-eq h · 12 Areas)</b></summary>

<br/>

| Research Area | Surveyed | Exact | **1-Run Median (A100-eq h)** | 1-Run Mean (h) | **Whole-Paper Median (h)** | Whole-Paper Mean (h) |
|---|---:|---:|---:|---:|---:|---:|
| Causal Discovery and Dynamical Systems | 8 | 6 (75%) | **<1** | 32 | **32** | 330 |
| Probabilistic Methods and Uncertainty | 22 | 8 (36%) | **8** | 20 | **176** | 346 |
| Safety, Security, Privacy and Fairness | 70 | 30 (43%) | **10** | 93 | **224** | 1,288 |
| Other Applications | 54 | 20 (37%) | **10** | 1,462 | **242** | 7,407 |
| Efficient Inference | 164 | 87 (53%) | **11** | 325 | **243** | 2,928 |
| Graph Learning and Geometric Deep Learning | 18 | 4 (22%) | **12** | 32 | **245** | 551 |
| Multi-Agent System Design and Orchestration | 20 | 10 (50%) | **13** | 60 | **312** | 842 |
| LLM Fine-Tuning and Adaptation | 61 | 27 (44%) | **16** | 399 | **388** | 3,197 |
| Learning Theory and Optimization | 19 | 8 (42%) | **16** | 109 | **347** | 1,286 |
| Reinforcement Learning (non-LLM) | 47 | 21 (45%) | **17** | 70 | **411** | 9,732 |
| Interpretability: Probing, Steering and Intervention | 49 | 23 (47%) | **19** | 478 | **411** | 3,619 |
| Multi-Agent Communication and Debate Analysis | 5 | 1 (20%) | **25** | 88 | **488** | 1,182 |

</details>

<details>
<summary><b>▶ Sub-Area Spotlight: Top 20 Highest-Compute Sub-Areas (of 144, ≥ 5 papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Surveyed | 1-Run Median (A100-eq h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|
| 1 | Pretraining data | LLM Pretraining, Architecture and Scaling | 12 | 5,946 | **37,660** |
| 2 | Skill learning with weight updates | Harness Learning and Harness–Model Co-Evolution | 8 | 2,701 | **25,221** |
| 3 | Software engineering and coding agents | Agent Reinforcement Learning | 16 | 2,858 | **20,992** |
| 4 | Video world models | Diffusion and Visual Generative Models | 8 | 1,522 | **14,675** |
| 5 | Co-training of multiple agents | Multi-Agent / Multi-Role Reinforcement Learning | 7 | 412 | **13,600** |
| 6 | Exploration and entropy | Reinforcement Learning for Reasoning | 7 | 951 | **12,651** |
| 7 | Video generation | Diffusion and Visual Generative Models | 49 | 1,205 | **12,289** |
| 8 | Search and deep-research agents | Agent Reinforcement Learning | 8 | 1,118 | **11,402** |
| 9 | Harness–model co-evolution | Harness Learning and Harness–Model Co-Evolution | 5 | 1,280 | **10,932** |
| 10 | Tool-use and function-calling agents | Agent Reinforcement Learning | 14 | 951 | **10,261** |
| 11 | Agent memory and context management | Agent Reinforcement Learning | 15 | 951 | **10,261** |
| 12 | Tokenizers and autoencoders | Diffusion and Visual Generative Models | 15 | 1,152 | **9,360** |
| 13 | Reward design and verifiers | Reinforcement Learning for Reasoning | 17 | 792 | **8,925** |
| 14 | LLM and agent benchmarks | Benchmarking and Evaluation Methodology | 16 | 792 | **8,898** |
| 15 | Long context | LLM Pretraining, Architecture and Scaling | 6 | 1,017 | **8,512** |
| 16 | RL analysis and scaling | Reinforcement Learning for Reasoning | 10 | 744 | **8,511** |
| 17 | Self-play and adversarial training | Multi-Agent / Multi-Role Reinforcement Learning | 6 | 669 | **7,807** |
| 18 | Scientific and domain benchmarks | Benchmarking and Evaluation Methodology | 10 | 775 | **7,492** |
| 19 | Data, curriculum and self-play | Reinforcement Learning for Reasoning | 17 | 634 | **6,702** |
| 20 | 3D and other generation | Diffusion and Visual Generative Models | 25 | 634 | **6,624** |

</details>

<details>
<summary><b>▶ Sub-Area Spotlight: Top 20 Lowest-Compute Sub-Areas (of 144, ≥ 5 papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Surveyed | 1-Run Median (A100-eq h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|
| 1 | Causal discovery | Causal Discovery and Dynamical Systems | 5 | <1 | **25** |
| 2 | KV cache | Efficient Inference | 28 | <1 | **41** |
| 3 | Workflow and topology generation | Multi-Agent System Design and Orchestration | 5 | 1 | **53** |
| 4 | Uncertainty, calibration and conformal prediction | Probabilistic Methods and Uncertainty | 11 | 3 | **86** |
| 5 | Unlearning | Preference Optimization and Unlearning | 11 | 4 | **102** |
| 6 | Evaluation methodology (leaderboards, LLM-as-judge, efficient evaluation) | Benchmarking and Evaluation Methodology | 19 | 10 | **150** |
| 7 | Quantization | Efficient Inference | 39 | 5 | **160** |
| 8 | Tabular data | Other Applications | 7 | 6 | **164** |
| 9 | Privacy | Safety, Security, Privacy and Fairness | 16 | 5 | **166** |
| 10 | Pruning and sparsity | Efficient Inference | 35 | 5 | **174** |
| 11 | Neuroscience and cognition | Other Applications | 16 | 7 | **180** |
| 12 | Defenses and guardrails | Safety, Security, Privacy and Fairness | 14 | 6 | **184** |
| 13 | Bayesian inference and sampling | Probabilistic Methods and Uncertainty | 9 | 9 | **194** |
| 14 | Transfer and meta-learning | Representation and Self-Supervised Learning | 9 | 10 | **206** |
| 15 | Graph neural networks | Graph Learning and Geometric Deep Learning | 13 | 10 | **234** |
| 16 | Model merging | LLM Fine-Tuning and Adaptation | 10 | 7 | **241** |
| 17 | Serving and systems | Efficient Inference | 14 | 10 | **242** |
| 18 | Jailbreaks and attacks | Safety, Security, Privacy and Fairness | 15 | 10 | **243** |
| 19 | Online RL and policy optimization | Reinforcement Learning (non-LLM) | 18 | 10 | **243** |
| 20 | Optimization algorithms | Learning Theory and Optimization | 11 | 10 | **243** |

</details>

---

## Key Findings

1. **Top 3 Areas Consume 73.8% of Total A100-eq Compute**: Single-run compute across all 2,058 accepted papers sums to **7,423,852 A100-eq GPU-hours**. `LLM Pretraining, Architecture and Scaling` (2.37M h, 31.9%), `Multimodal and Embodied Models` (1.95M h, 26.3%), and `Diffusion and Visual Generative Models` (1.16M h, 15.6%) account for **73.8%**; the top 5 reach **88.9%**.
2. **Accepted-Only Medians Rise Sharply in Frontier Areas**: Removing rejected ICLR 2027 submissions lifts typical compute in frontier tracks — `Harness Learning and Harness–Model Co-Evolution` reaches **1,280 h** 1-run / **10,932 h** whole-paper; `Agent RL` reaches **785 h** / **8,462 h**; `Diffusion` reaches **583 h** / **6,306 h**.
3. **Whole-Paper Compute Runs 8–14× Above a Single Run**: Accounting for baselines, ablations, seeds, sweeps, and evaluation via the empirical power law (`total ≈ 42 × (single-run)^0.76`) lifts top whole-paper medians to **10,932 A100-eq h** (`Harness Co-Evolution`), **9,260 h** (`Multi-Agent RL`), **8,462 h** (`Agent RL`), and **7,534 h** (`RL for Reasoning`).
4. **Extreme Heavy Tails**: A handful of 100k–1M A100-eq hour foundation/video/science runs dominate area means. Always use **medians** for reproducibility budgeting.
5. **Vibrant Single-A100-Day Research Niches**: 12 of 33 areas still have a 1-run median **≤ 25 A100-eq GPU-hours** (and 12 have whole-paper median **≤ 500 h**), notably `Efficient Inference` (164 papers, 11 h), `Safety, Security, Privacy and Fairness` (12 h), and `LLM Fine-Tuning` (16 h).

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
- **Accepted papers only:** ICLR 2027 papers are limited to the 10,876 accepted papers (final decisions of 16 December 2026, from the OpenReview accept list). Of the 3,057 ICLR submissions found by the screening, 1,312 were accepted and kept; the other 1,745 were removed. NeurIPS 2026 and AAAI 2027 papers are all accepted papers. The table now holds 2,058 papers (669 NeurIPS 2026, 1,312 ICLR 2027, 77 AAAI 2027).
- **Paper coverage:** every non-withdrawn ICLR 2027 (33,171) and NeurIPS 2026 (9,085) listing on acceptodds.com was scanned. A paper is included when its reviews or author responses mention GPU time; papers that never discuss their compute (about 90% of submissions) are not listed. AAAI 2027 papers come from arXiv papers marked "AAAI 2027" whose full text states GPU time; the official AAAI list was not yet available. The original 17 areas come from the first screening; areas 18–33 were added for the full sweep.
- **Large values:** areas that include large pretraining or video-model runs (up to several hundred thousand GPU-hours) have means far above their medians. The medians are the better guide to a typical paper.
- **Consistency:** the first 480 papers were checked one by one; the later papers were classified and extracted in batches by the same rules, with spot checks of doubtful and very large values. Treat individual values in the later batches as somewhat less certain.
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
