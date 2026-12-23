<div align="center">

# GPU-Hours Atlas · ICLR 2027

**Full-Text Precision A100-Equivalent Compute Map of All 10,876 Accepted ICLR 2027 Papers Across 33 Research Areas & 163 Sub-Areas**  
*1,103 Exact Papers (578 review-screened + 525 newly read from arXiv full text) · 4,632 arXiv full texts read · Uniform T0–T3 estimation*

[![Interactive Explorer](https://img.shields.io/badge/Live_Interactive_Explorer-Open_Dashboard-2563eb?style=for-the-badge)](https://x89zhang.github.io/GPU-hours-atlas/)
[![All Accepted ICLR 2027](https://img.shields.io/badge/ICLR_2027_Accepted-10%2C876_Papers-059669?style=for-the-badge)](#summary-table)
[![Exact Papers](https://img.shields.io/badge/Exact_Reported-1%2C103_Papers_(4%2C632_Full_Texts)-7c3aed?style=for-the-badge)](#summary-table)
[![Median Compute](https://img.shields.io/badge/Conference_Median-10h_1--Run_%7C_243h_Whole--Paper-d97706?style=for-the-badge)](#key-findings)

[Interactive Web Explorer (EN / 中文)](https://x89zhang.github.io/GPU-hours-atlas/) · [Visual Overview](#visual-overview) · [Summary Table](#summary-table) · [Blind Accuracy](#blind-validation-accuracy) · [Alternative Rankings](#alternative-rankings) · [Key Findings](#key-findings) · [Methodology](#methodology-highlights) · [Full Datasets](#full-datasets)

</div>

---

> **How much A100-equivalent GPU compute does an accepted ICLR 2027 paper actually require?**  
> This atlas covers **all 10,876 accepted ICLR 2027 papers** from the official OpenReview accept list (Dec 16, 2026), spanning **33 research areas** and **163 sub-areas**, all evaluated at the **same T0–T3 precision standard**:
> - **1,103 Exact Papers** (GPU-hours + GPU type reported, or no GPU): 578 from review screening + **525 newly read from arXiv full text** (Exact 1-run median **76 h**, mean **2,980 h**).
> - **9,773 Estimated Papers** (734 from review discussion + **4,632 arXiv full texts read** with T0–T3 derivation/analogy + 4,852 abstract-only T3 + 80 first-pass; Estimated 1-run median **10 h**, mean **877 h**).
> - Across all **10,876 papers**, the true **single-run median is 10 A100-eq GPU-hours** (mean **1,090 h**) and the **whole-paper median is 243 A100-eq GPU-hours** (mean **5,710 h**) — implying **~11.9M A100-eq h** for single runs and **~62.1M A100-eq h** across all experiments conference-wide.
>
> **中文简介**：本仓库完整覆盖 **ICLR 2027 官方录用名单全部 10,876 篇已录用论文**（33 个研究方向、163 个细分方向），全部按与首批 1,312 篇一致的 **T0–T3 精查标准**升级完成：对审稿未讨论算力的 9,564 篇论文匹配并精读了 **4,632 篇 arXiv 全文**，全量**精确报告论文翻倍至 1,103 篇**（审稿 578 + arXiv 全文新读 525），其余 9,773 篇按统一规则估算。全会真实中位数为 **单次运行 10 A100-eq 卡时、整篇论文 243 A100-eq 卡时**。点击上方 **[Live Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** 可打开支持全列排序、163 细分方向展开/平铺、1,312 篇审稿精查明细检索与中英文切换的在线看板。

---

## Visual Overview

*Click any chart below to launch the [Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/) with interactive tooltips, sub-area drill-down, 1,312-paper search, and bilingual (`中文 / EN`) toggle.*

[![ICLR 2027 Compute Landscape](./assets/compute-landscape.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

[![Screened Per-Paper Compute Distribution](./assets/compute-distribution.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

<details>
<summary><b>▶ Click to view 33-Area Full-Coverage 1-Run vs. Whole-Paper Median Chart (10,876 Papers)</b></summary>

<br/>

[![Single-Run vs Whole-Paper](./assets/compute-skew.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

</details>

---

## Summary Table

All figures are in **A100-equivalent GPU-hours** across **all 10,876 accepted ICLR 2027 papers**, sorted by **Whole-Paper Total Median** (descending). Columns separately report **Exact Papers (1,103)**, **Estimated Papers (9,773)**, **Combined 1-Run (10,876)**, and **Whole-Paper Total (10,876)**. Open the **[Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** to sort any column, expand all 163 sub-areas, or search individual papers.

| Research Area | All | Exact n | Exact Mean | **Exact Med** | Est. n | Est. Mean | **Est. Med** | Comb. Range | Comb. Mean | **Comb. 1-Run Med** | Total Mean | **Total Med** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **All areas (ICLR 2027)** | **10,876** | **1,103** | **2,980** | **76** | **9,773** | **877** | **10** | **0–1,458,200** | **1,090** | **10** | **5,710** | **243** |
| Harness Learning and Harness–Model Co-Evolution | 45 | 11 | 2,789 | **983** | 34 | 1,076 | **700** | 5–9,720 | 1,495 | **700** | 87,123 | **8,137** |
| Agent Reinforcement Learning | 264 | 55 | 4,514 | **637** | 209 | 1,887 | **500** | 0–79,250 | 2,434 | **564** | 15,481 | **6,331** |
| Multi-Agent / Multi-Role Reinforcement Learning | 25 | 5 | 1,004 | **831** | 20 | 497 | **272** | 14–2,300 | 599 | **300** | 6,446 | **4,416** |
| Diffusion and Visual Generative Models | 801 | 128 | 3,224 | **472** | 673 | 3,863 | **300** | 0–1,368,000 | 3,761 | **300** | 16,647 | **3,713** |
| Reinforcement Learning for Reasoning | 219 | 32 | 2,845 | **569** | 187 | 521 | **250** | <1–43,112 | 861 | **270** | 13,237 | **3,713** |
| LLM Pretraining, Architecture and Scaling | 394 | 52 | 12,017 | **228** | 342 | 6,050 | **150** | 0–1,458,200 | 6,837 | **150** | 23,942 | **2,365** |
| Multimodal and Embodied Models | 725 | 113 | 8,577 | **482** | 612 | 1,913 | **150** | 0–201,057 | 2,952 | **180** | 14,971 | **2,286** |
| Audio, Speech and Music | 69 | 3 | 11,654 | **54** | 66 | 3,119 | **175** | 1–145,820 | 3,490 | **150** | 16,015 | **1,912** |
| On-Policy Distillation | 250 | 44 | 3,535 | **122** | 206 | 246 | **94** | 1–126,597 | 824 | **98** | 5,098 | **1,630** |
| Robot Learning and Autonomous Driving | 257 | 42 | 317 | **34** | 215 | 122 | **25** | 0–2,765 | 154 | **25** | 1,636 | **488** |
| Reasoning and Test-Time Methods (non-RL) | 179 | 11 | 2,044 | **35** | 168 | 126 | **20** | 0–13,980 | 244 | **20** | 2,735 | **412** |
| AI for Science and Medicine | 645 | 82 | 4,890 | **87** | 563 | 252 | **20** | 0–193,370 | 841 | **20** | 4,465 | **412** |
| Preference Optimization and Unlearning | 181 | 18 | 206 | **23** | 163 | 117 | **19** | 0–2,500 | 126 | **19** | 1,450 | **411** |
| Computer Vision and 3D | 581 | 58 | 453 | **23** | 523 | 255 | **16** | 0–25,920 | 275 | **20** | 2,317 | **344** |
| LLM Fine-Tuning and Adaptation | 186 | 27 | 234 | **12** | 159 | 99 | **11** | 0–6,400 | 118 | **12** | 1,245 | **273** |
| Multi-Agent Communication and Debate Analysis | 40 | 0 | — | **—** | 40 | 25 | **10** | 0–320 | 25 | **10** | 428 | **261** |
| Continual Learning and Knowledge Distillation | 116 | 14 | 431 | **13** | 102 | 80 | **8** | 0–4,422 | 123 | **9** | 1,305 | **205** |
| Efficient Inference | 572 | 79 | 218 | **7** | 493 | 691 | **8** | 0–200,000 | 626 | **8** | 3,165 | **205** |
| Representation and Self-Supervised Learning | 192 | 18 | 231 | **18** | 174 | 5,418 | **5** | 0–864,000 | 4,932 | **6** | 14,696 | **165** |
| Benchmarking and Evaluation Methodology | 1,028 | 48 | 1,306 | **39** | 980 | 144 | **5** | 0–36,518 | 198 | **5** | 1,484 | **143** |
| Interpretability: Probing, Steering and Intervention | 472 | 38 | 123 | **12** | 434 | 20 | **5** | 0–1,540 | 29 | **5** | 633 | **143** |
| Agent Failure Attribution and Repair | 27 | 0 | — | **—** | 27 | 75 | **5** | 0–500 | 75 | **5** | 1,099 | **143** |
| Multi-Agent System Design and Orchestration | 84 | 7 | 91 | **17** | 77 | 83 | **5** | 0–1,205 | 83 | **5** | 1,033 | **143** |
| Retrieval, RAG and LLM Applications | 246 | 17 | 1,432 | **125** | 229 | 182 | **5** | 0–7,304 | 268 | **5** | 2,735 | **143** |
| Safety, Security, Privacy and Fairness | 643 | 34 | 80 | **7** | 609 | 27 | **4** | 0–1,268 | 30 | **4** | 531 | **121** |
| Reinforcement Learning (non-LLM) | 411 | 34 | 66 | **5** | 377 | 14 | **3** | 0–2,251 | 18 | **3** | 259 | **68** |
| Other Applications | 641 | 44 | 2,017 | **20** | 597 | 49 | **2** | 0–72,000 | 184 | **2** | 1,273 | **49** |
| Time Series and Spatio-Temporal Learning | 204 | 16 | 76 | **11** | 188 | 24 | **1** | 0–960 | 29 | **1** | 377 | **49** |
| Agent Self-Evolution and Search (frozen LLMs) | 300 | 16 | 1,088 | **20** | 284 | 60 | **1** | 0–15,850 | 115 | **1** | 1,129 | **42** |
| Probabilistic Methods and Uncertainty | 287 | 21 | 401 | **7** | 266 | 22 | **1** | 0–6,086 | 49 | **1** | 672 | **36** |
| Graph Learning and Geometric Deep Learning | 167 | 13 | 39 | **2** | 154 | 7 | **1** | 0–198 | 9 | **1** | 164 | **30** |
| Causal Discovery and Dynamical Systems | 104 | 7 | 1 | **0** | 97 | 8 | **<1** | 0–212 | 8 | **<1** | 130 | **9** |
| Learning Theory and Optimization | 521 | 16 | 26 | **4** | 505 | 9 | **0** | 0–3,170 | 10 | **0** | 137 | **0** |

---

## Blind Validation Accuracy

Tested blind on accepted papers with known compute (review figures for the first three rows, full-text figures for the last two):

| How the figure was obtained | Test papers | Typical bias | Within 3× | Within 10× |
|---|---:|---:|---:|---:|
| Reported in the paper's text | 43 | 1.0× | 84% | 98% |
| Partial figure scaled to one run (T1) | 15 | 0.95× | 73% | 93% |
| Stated hardware × typical run length (T2) | 41 | 1.0× | 56% | 80% |
| Similar papers, with training details from the full text (T3) | 99 | 1.0× | 52% | 85% |
| Similar papers, abstract only (T3) | 99 | 0.97× | 44% | 76% |

---

## Alternative Rankings

Click any panel below to inspect alternative slices directly on this page:

<details>
<summary><b>▶ Sort by Accepted Paper Volume (10,876 Total) — Top 6 Areas = 41.1% of ICLR 2027</b></summary>

<br/>

| # | Research Area | All Accepted | Share of 10,876 | Exact (%) | 1-Run Median (h) | Whole-Paper Median (h) |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Benchmarking and Evaluation Methodology | **1,028** | 9.5% | 48 (4.7%) | 5 | 143 |
| 2 | Diffusion and Visual Generative Models | **801** | 7.4% | 128 (16.0%) | 300 | 3,713 |
| 3 | Multimodal and Embodied Models | **725** | 6.7% | 113 (15.6%) | 180 | 2,286 |
| 4 | AI for Science and Medicine | **645** | 5.9% | 82 (12.7%) | 20 | 412 |
| 5 | Safety, Security, Privacy and Fairness | **643** | 5.9% | 34 (5.3%) | 4 | 121 |
| 6 | Other Applications | **641** | 5.9% | 44 (6.9%) | 2 | 49 |
| 7 | Computer Vision and 3D | **581** | 5.3% | 58 (10.0%) | 20 | 344 |
| 8 | Efficient Inference | **572** | 5.3% | 79 (13.8%) | 8 | 205 |
| 9 | Learning Theory and Optimization | **521** | 4.8% | 16 (3.1%) | 0 | 0 |
| 10 | Interpretability: Probing, Steering and Intervention | **472** | 4.3% | 38 (8.1%) | 5 | 143 |
| 11 | Reinforcement Learning (non-LLM) | **411** | 3.8% | 34 (8.3%) | 3 | 68 |
| 12 | LLM Pretraining, Architecture and Scaling | **394** | 3.6% | 52 (13.2%) | 150 | 2,365 |
| 13 | Agent Self-Evolution and Search (frozen LLMs) | **300** | 2.8% | 16 (5.3%) | 1 | 42 |
| 14 | Probabilistic Methods and Uncertainty | **287** | 2.6% | 21 (7.3%) | 1 | 36 |
| 15 | Agent Reinforcement Learning | **264** | 2.4% | 55 (20.8%) | 564 | 6,331 |
| 16 | Robot Learning and Autonomous Driving | **257** | 2.4% | 42 (16.3%) | 25 | 488 |
| 17 | On-Policy Distillation | **250** | 2.3% | 44 (17.6%) | 98 | 1,630 |
| 18 | Retrieval, RAG and LLM Applications | **246** | 2.3% | 17 (6.9%) | 5 | 143 |
| 19 | Reinforcement Learning for Reasoning | **219** | 2.0% | 32 (14.6%) | 270 | 3,713 |
| 20 | Time Series and Spatio-Temporal Learning | **204** | 1.9% | 16 (7.8%) | 1 | 49 |
| 21 | Representation and Self-Supervised Learning | **192** | 1.8% | 18 (9.4%) | 6 | 165 |
| 22 | LLM Fine-Tuning and Adaptation | **186** | 1.7% | 27 (14.5%) | 12 | 273 |
| 23 | Preference Optimization and Unlearning | **181** | 1.7% | 18 (9.9%) | 19 | 411 |
| 24 | Reasoning and Test-Time Methods (non-RL) | **179** | 1.6% | 11 (6.1%) | 20 | 412 |
| 25 | Graph Learning and Geometric Deep Learning | **167** | 1.5% | 13 (7.8%) | 1 | 30 |
| 26 | Continual Learning and Knowledge Distillation | **116** | 1.1% | 14 (12.1%) | 9 | 205 |
| 27 | Causal Discovery and Dynamical Systems | **104** | 1.0% | 7 (6.7%) | <1 | 9 |
| 28 | Multi-Agent System Design and Orchestration | **84** | 0.8% | 7 (8.3%) | 5 | 143 |
| 29 | Audio, Speech and Music | **69** | 0.6% | 3 (4.3%) | 150 | 1,912 |
| 30 | Harness Learning and Harness–Model Co-Evolution | **45** | 0.4% | 11 (24.4%) | 700 | 8,137 |
| 31 | Multi-Agent Communication and Debate Analysis | **40** | 0.4% | 0 (0.0%) | 10 | 261 |
| 32 | Agent Failure Attribution and Repair | **27** | 0.2% | 0 (0.0%) | 5 | 143 |
| 33 | Multi-Agent / Multi-Role Reinforcement Learning | **25** | 0.2% | 5 (20.0%) | 300 | 4,416 |

</details>

<details>
<summary><b>▶ Sort by Exact Compute Reporting Rate (1,103 Exact Papers Across 33 Areas)</b></summary>

<br/>

| # | Research Area | Exact Rate | Exact / All | Exact 1-Run Med (h) | Combined 1-Run Med (h) |
|---:|---|---:|---:|---:|---:|
| 1 | Harness Learning and Harness–Model Co-Evolution | **24.4%** | 11 / 45 | 983 | 700 |
| 2 | Agent Reinforcement Learning | **20.8%** | 55 / 264 | 637 | 564 |
| 3 | Multi-Agent / Multi-Role Reinforcement Learning | **20.0%** | 5 / 25 | 831 | 300 |
| 4 | On-Policy Distillation | **17.6%** | 44 / 250 | 122 | 98 |
| 5 | Robot Learning and Autonomous Driving | **16.3%** | 42 / 257 | 34 | 25 |
| 6 | Diffusion and Visual Generative Models | **16.0%** | 128 / 801 | 472 | 300 |
| 7 | Multimodal and Embodied Models | **15.6%** | 113 / 725 | 482 | 180 |
| 8 | Reinforcement Learning for Reasoning | **14.6%** | 32 / 219 | 569 | 270 |
| 9 | LLM Fine-Tuning and Adaptation | **14.5%** | 27 / 186 | 12 | 12 |
| 10 | Efficient Inference | **13.8%** | 79 / 572 | 7 | 8 |
| 11 | LLM Pretraining, Architecture and Scaling | **13.2%** | 52 / 394 | 228 | 150 |
| 12 | AI for Science and Medicine | **12.7%** | 82 / 645 | 87 | 20 |
| 13 | Continual Learning and Knowledge Distillation | **12.1%** | 14 / 116 | 13 | 9 |
| 14 | Computer Vision and 3D | **10.0%** | 58 / 581 | 23 | 20 |
| 15 | Preference Optimization and Unlearning | **9.9%** | 18 / 181 | 23 | 19 |
| 16 | Representation and Self-Supervised Learning | **9.4%** | 18 / 192 | 18 | 6 |
| 17 | Multi-Agent System Design and Orchestration | **8.3%** | 7 / 84 | 17 | 5 |
| 18 | Reinforcement Learning (non-LLM) | **8.3%** | 34 / 411 | 5 | 3 |
| 19 | Interpretability: Probing, Steering and Intervention | **8.1%** | 38 / 472 | 12 | 5 |
| 20 | Time Series and Spatio-Temporal Learning | **7.8%** | 16 / 204 | 11 | 1 |
| 21 | Graph Learning and Geometric Deep Learning | **7.8%** | 13 / 167 | 2 | 1 |
| 22 | Probabilistic Methods and Uncertainty | **7.3%** | 21 / 287 | 7 | 1 |
| 23 | Retrieval, RAG and LLM Applications | **6.9%** | 17 / 246 | 125 | 5 |
| 24 | Other Applications | **6.9%** | 44 / 641 | 20 | 2 |
| 25 | Causal Discovery and Dynamical Systems | **6.7%** | 7 / 104 | 0 | <1 |
| 26 | Reasoning and Test-Time Methods (non-RL) | **6.1%** | 11 / 179 | 35 | 20 |
| 27 | Agent Self-Evolution and Search (frozen LLMs) | **5.3%** | 16 / 300 | 20 | 1 |
| 28 | Safety, Security, Privacy and Fairness | **5.3%** | 34 / 643 | 7 | 4 |
| 29 | Benchmarking and Evaluation Methodology | **4.7%** | 48 / 1,028 | 39 | 5 |
| 30 | Audio, Speech and Music | **4.3%** | 3 / 69 | 54 | 150 |
| 31 | Learning Theory and Optimization | **3.1%** | 16 / 521 | 4 | 0 |
| 32 | Agent Failure Attribution and Repair | **0.0%** | 0 / 27 | — | 5 |
| 33 | Multi-Agent Communication and Debate Analysis | **0.0%** | 0 / 40 | — | 10 |

</details>

<details>
<summary><b>▶ Top 20 Highest-Compute Sub-Areas (of 163, ≥10 Accepted Papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Accepted | Exact n | 1-Run Median (h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|---:|
| 1 | Software engineering and coding agents | Agent Reinforcement Learning | 37 | 11 | 2,736 | **24,785** |
| 2 | Embodied world models | Multimodal and Embodied Models | 67 | 15 | 1,712 | **16,084** |
| 3 | Harness–model co-evolution | Harness Learning and Harness–Model Co-Evolution | 11 | 4 | 1,500 | **14,544** |
| 4 | GUI, web and computer-use agents | Agent Reinforcement Learning | 16 | 4 | 1,700 | **12,000** |
| 5 | Tokenizers and autoencoders | Diffusion and Visual Generative Models | 39 | 8 | 1,110 | **9,854** |
| 6 | Search and deep-research agents | Agent Reinforcement Learning | 34 | 6 | 900 | **9,854** |
| 7 | Video generation | Diffusion and Visual Generative Models | 161 | 25 | 900 | **9,854** |
| 8 | Video world models | Diffusion and Visual Generative Models | 65 | 6 | 800 | **9,009** |
| 9 | Skill learning with weight updates | Harness Learning and Harness–Model Co-Evolution | 25 | 3 | 602 | **7,256** |
| 10 | Agent memory and context management | Agent Reinforcement Learning | 38 | 7 | 600 | **6,966** |
| 11 | Co-training of multiple agents | Multi-Agent / Multi-Role Reinforcement Learning | 13 | 1 | 450 | **6,183** |
| 12 | Agentic RL algorithms (credit assignment, rollouts, async) | Agent Reinforcement Learning | 85 | 15 | 400 | **5,312** |
| 13 | Audio generation and codecs | Audio, Speech and Music | 25 | 0 | 400 | **5,312** |
| 14 | Tool-use and function-calling agents | Agent Reinforcement Learning | 33 | 8 | 350 | **5,312** |
| 15 | Speech and omni-modal models | Multimodal and Embodied Models | 41 | 4 | 385 | **4,798** |
| 16 | Data, curriculum and self-play | Reinforcement Learning for Reasoning | 28 | 7 | 375 | **4,693** |
| 17 | Exploration and entropy | Reinforcement Learning for Reasoning | 19 | 1 | 320 | **4,482** |
| 18 | Architectures (attention, SSM, MoE) | LLM Pretraining, Architecture and Scaling | 127 | 16 | 300 | **3,754** |
| 19 | RLVR algorithms (GRPO variants, advantages) | Reinforcement Learning for Reasoning | 82 | 14 | 250 | **3,713** |
| 20 | Reward design and verifiers | Reinforcement Learning for Reasoning | 42 | 4 | 250 | **3,713** |

</details>

<details>
<summary><b>▶ Top 20 Lowest-Compute Sub-Areas (of 163, ≥10 Accepted Papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Accepted | Exact n | 1-Run Median (h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|---:|
| 1 | LLM and agent benchmarks | Benchmarking and Evaluation Methodology | 396 | 11 | 0 | **0** |
| 2 | Causal discovery | Causal Discovery and Dynamical Systems | 30 | 3 | 0 | **0** |
| 3 | Failure attribution | Agent Failure Attribution and Repair | 15 | 0 | 0 | **0** |
| 4 | Harness and scaffold evolution | Agent Self-Evolution and Search (frozen LLMs) | 60 | 5 | 0 | **0** |
| 5 | LLM-driven program and algorithm search | Agent Self-Evolution and Search (frozen LLMs) | 56 | 4 | 0 | **0** |
| 6 | Code applications | Retrieval, RAG and LLM Applications | 34 | 3 | 0 | **0** |
| 7 | Bandits and exploration | Reinforcement Learning (non-LLM) | 75 | 4 | 0 | **0** |
| 8 | Generalization and learning theory | Learning Theory and Optimization | 259 | 6 | 0 | **0** |
| 9 | Game theory and mechanism design (new) | Other Applications | 50 | 0 | 0 | **0** |
| 10 | Quantum machine learning (new) | Other Applications | 17 | 2 | 0 | **0** |
| 11 | Optimization algorithms | Learning Theory and Optimization | 181 | 6 | <1 | **3** |
| 12 | Causal inference and effect estimation | Causal Discovery and Dynamical Systems | 48 | 2 | <1 | **9** |
| 13 | Training dynamics | Learning Theory and Optimization | 81 | 4 | <1 | **12** |
| 14 | Clustering (new) | Other Applications | 50 | 2 | <1 | **15** |
| 15 | Dynamical system identification | Causal Discovery and Dynamical Systems | 26 | 2 | <1 | **19** |
| 16 | Anomaly detection | Time Series and Spatio-Temporal Learning | 18 | 1 | <1 | **21** |
| 17 | Uncertainty, calibration and conformal prediction | Probabilistic Methods and Uncertainty | 138 | 8 | <1 | **22** |
| 18 | Forecasting | Time Series and Spatio-Temporal Learning | 92 | 5 | <1 | **24** |
| 19 | Graph neural networks | Graph Learning and Geometric Deep Learning | 124 | 7 | <1 | **25** |
| 20 | Other | Other Applications | 58 | 3 | 1 | **30** |

</details>

<details>
<summary><b>▶ Review-Screened Subset Only (1,312 Papers: 578 Exact + 734 Review-Est)</b></summary>

<br/>

| Research Area | Screened | Exact (%) | 1-Run Median (A100-eq h) | 1-Run Mean (h) | **Whole-Paper Median (h)** |
|---|---:|---:|---:|---:|---:|
| Multi-Agent / Multi-Role Reinforcement Learning | 8 | 4 (50%) | 1,128 | 1,134 | **13,784** |
| Harness Learning and Harness–Model Co-Evolution | 14 | 9 (64%) | 937 | 2,266 | **10,144** |
| Agent Reinforcement Learning | 81 | 36 (44%) | 754 | 3,983 | **7,561** |
| Reinforcement Learning for Reasoning | 48 | 16 (33%) | 634 | 1,720 | **7,534** |
| Diffusion and Visual Generative Models | 163 | 82 (50%) | 642 | 2,959 | **7,072** |
| LLM Pretraining, Architecture and Scaling | 67 | 25 (37%) | 500 | 33,963 | **5,334** |
| Audio, Speech and Music | 10 | 3 (30%) | 676 | 5,353 | **3,947** |
| On-Policy Distillation | 74 | 28 (38%) | 187 | 543 | **2,774** |
| Reasoning and Test-Time Methods (non-RL) | 21 | 7 (33%) | 158 | 1,137 | **2,613** |
| Multimodal and Embodied Models | 116 | 60 (52%) | 214 | 6,063 | **2,610** |
| Benchmarking and Evaluation Methodology | 45 | 11 (24%) | 230 | 2,054 | **2,209** |
| Retrieval, RAG and LLM Applications | 30 | 9 (30%) | 106 | 677 | **1,873** |
| Representation and Self-Supervised Learning | 15 | 6 (40%) | 97 | 122 | **1,370** |
| Multi-Agent Communication and Debate Analysis | 2 | 0 (0%) | 60 | 60 | **1,131** |
| AI for Science and Medicine | 110 | 50 (46%) | 68 | 4,034 | **1,104** |
| Preference Optimization and Unlearning | 30 | 7 (23%) | 54 | 265 | **876** |
| Agent Self-Evolution and Search (frozen LLMs) | 27 | 8 (30%) | 50 | 823 | **827** |
| Continual Learning and Knowledge Distillation | 15 | 8 (53%) | 50 | 428 | **827** |
| Computer Vision and 3D | 58 | 26 (45%) | 50 | 396 | **760** |
| Robot Learning and Autonomous Driving | 31 | 18 (58%) | 56 | 333 | **752** |
| LLM Fine-Tuning and Adaptation | 45 | 20 (44%) | 17 | 337 | **458** |
| Multi-Agent System Design and Orchestration | 10 | 4 (40%) | 17 | 95 | **420** |
| Other Applications | 43 | 16 (37%) | 17 | 1,844 | **411** |
| Interpretability: Probing, Steering and Intervention | 28 | 15 (54%) | 16 | 120 | **340** |
| Reinforcement Learning (non-LLM) | 24 | 10 (42%) | 13 | 89 | **271** |
| Safety, Security, Privacy and Fairness | 37 | 17 (46%) | 10 | 127 | **243** |
| Time Series and Spatio-Temporal Learning | 15 | 8 (53%) | 10 | 85 | **243** |
| Probabilistic Methods and Uncertainty | 9 | 3 (33%) | 10 | 20 | **243** |
| Graph Learning and Geometric Deep Learning | 12 | 3 (25%) | 12 | 32 | **241** |
| Efficient Inference | 112 | 61 (54%) | 10 | 357 | **228** |
| Learning Theory and Optimization | 8 | 6 (75%) | 6 | 14 | **156** |
| Agent Failure Attribution and Repair | 1 | 0 (0%) | 3 | 3 | **126** |
| Causal Discovery and Dynamical Systems | 3 | 2 (67%) | <1 | <1 | **25** |

</details>

<details>
<summary><b>▶ Counting Rules &amp; Normalization Details (19 Rules)</b></summary>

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
- **Sub-areas:** the 33 areas are split into 163 sub-areas; each paper was assigned to one sub-area from its title and abstract. 18 sub-areas, marked (new), were added after the first sorting; `AI-Compute-2026-2027-en.md` does not have them, so its areas can differ slightly for the same paper. Sub-area rows in section 1 use the same statistics as their area; small sub-areas have few papers and noisy statistics.
- **Accepted papers only:** only accepted ICLR 2027 papers are listed (final decisions of 16 December 2026, matched by OpenReview forum id against the accept list). Of the 3,057 ICLR submissions found by the screening, 1,312 were accepted.
- **Full coverage (section 1b):** accepted papers whose reviews never discuss compute were matched to arXiv by title and abstract; 4,632 full texts were read. Reported figures follow the same rules as the screening and carry a word-for-word quote. Missing figures use the same tiers as the screening: T0 (no GPU), T1 (partial figure scaled up), T2 (stated hardware × typical duration), T3 (comparison with the most similar papers that report compute). GPU factors and the total-compute power law are the same as in section 1. Areas and sub-areas were assigned from the title and abstract; 18 sub-areas were added later and the affected papers re-sorted. GPU-hour figures were not changed by the re-sorting.
- **Paper coverage:** all 33,171 non-withdrawn ICLR 2027 submissions on acceptodds.com were scanned. A paper is included when its reviews or author responses mention GPU time; papers that never discuss their compute (about 90% of submissions) are not listed. The original 17 areas come from the first screening; areas 18–33 were added for the full sweep.
- **Large values:** areas that include large pretraining or video-model runs (up to several hundred thousand GPU-hours) have means far above their medians. The medians are the better guide to a typical paper.
- **Consistency:** the first 480 papers were checked one by one; the later papers were classified and extracted in batches by the same rules, with spot checks of doubtful and very large values. Treat individual values in the later batches as somewhat less certain.
- **Full methodology:** see AI-Compute-2026-2027-methodology.md.

</details>

---

## Key Findings

1. **After reading 4,632 arXiv full texts, the true ICLR 2027 median is just 10 A100-eq h (243 h whole-paper)**: Across all **10,876** accepted papers, the single-run median is **10 A100-eq GPU-hours** (mean **1,090 h**) and the whole-paper median is **243 A100-eq GPU-hours** (mean **5,710 h** — roughly 1.3 days on a single 8×A100 node).
2. **Exact-reported papers nearly doubled to 1,103 (578 review-screened + 525 arXiv full-text)**: Exact papers have a 1-run median of **76 h** (mean **2,980 h**), compared to **10 h** (mean **877 h**) for the 9,773 estimated papers — confirming that papers explicitly disclosing GPU-hours lean substantially heavier.
3. **Zero systematic bias across every estimation tier**: Blind tests show typical bias of **0.95×–1.0×** across all five tiers, with **84% within 3× (98% within 10×)** for text-reported figures and **52%–73% within 3×** for full-text T1–T3 estimates.
4. **Heavy-compute frontier sits at 3,700–8,100 whole-paper A100-eq h**: `Harness Learning and Harness–Model Co-Evolution` (8,137 h), `Agent Reinforcement Learning` (6,331 h), `Multi-Agent / Multi-Role RL` (4,416 h), `Diffusion & Visual Generative Models` (3,713 h), and `RL for Reasoning` (3,713 h).
5. **Low-compute & theory tracks make up a huge share of ICLR 2027**: `Learning Theory and Optimization` (521 papers, 0 h median), `Causal Discovery` (9 h), `Graph Learning` (30 h), `Probabilistic Methods` (36 h), and `Agent Self-Evolution (frozen LLMs)` (42 h).
6. **Whole-paper compute multiplies single-run cost to ~62.1M A100-eq h conference-wide**: Baselines, ablations, multiple seeds, and evaluation lift implied conference-wide compute from **~11.9M A100-eq h** (1-run) to **~62.1M A100-eq h** (whole-paper).

---

## Methodology Highlights

Full documentation: **[`AI-Compute-2026-2027-methodology.md`](./AI-Compute-2026-2027-methodology.md)**

- **Canonical Unit (A100-80GB SXM4 Equivalent)**: Heterogeneous hardware is normalized via FP16/BF16 throughput factors (see Rule 10 in Counting Rules for the complete table from RTX 3090 `0.23×` to B200/GB300 `7.2×`).
- **Uniform Full-Coverage Precision (10,876 Papers)**:
  - **1,312 Review-Screened Accepted Papers**: 578 exact + 734 review-estimated from OpenReview discussions.
  - **9,564 Remaining Accepted Papers**: Matched to arXiv by title & abstract (**4,632 full texts read**): 2,535 with stated or derivable compute (525 exact, 41 estimated GPU type, 375 T1 partial-scaled, 1,471 T2 hardware×duration, 123 T0 no GPU), 2,097 arXiv full-text T3 analogy, 4,852 abstract-only T3 analogy, and 80 first-pass kept.
- **Single-Run vs. Whole-Paper Total**: Single-run measures one full training/inference run of the proposed method; whole-paper total accounts for baselines, ablations, seeds, and evaluation using the same empirical power law across Section 1 and Section 1b.

---

## Full Datasets

| File | Description |
|---|---|
| **[Interactive Web Dashboard](https://x89zhang.github.io/GPU-hours-atlas/)** (`index.html`) | Bilingual (`中文 / EN`) interactive ECharts explorer with Full Coverage (10,876), Screened Subset (1,312), 163 Sub-Areas, Agent Safety Collection (209), 1,312-paper search, and URL-hash Back/Forward history |
| [`iclr2027_agent_safety.md`](./iclr2027_agent_safety.md) / [`.csv`](./iclr2027_agent_safety.csv) | Curated 209 accepted ICLR 2027 Agent Safety, Privacy & Control papers across 11 categories (also browsable in the [Agent Safety tab](https://x89zhang.github.io/GPU-hours-atlas/#tab=agentsafety)) |
| [`AI-Compute-ICLR2027-accepted.md`](./AI-Compute-ICLR2027-accepted.md) | Complete English dataset (Full Coverage 10,876 with arXiv full-text precision + Screened 1,312 + 19 Counting Rules) |
| [`AI-Compute-ICLR2027-accepted-zh.md`](./AI-Compute-ICLR2027-accepted-zh.md) | Complete Chinese translation (keeping English area & sub-area names) |
| [`AI-Compute-2026-2027-methodology.md`](./AI-Compute-2026-2027-methodology.md) | Detailed counting, hardware normalization, and estimation methodology |
