<div align="center">

# GPU-Hours Atlas · ICLR 2027

**Full-Text Precision A100-Equivalent Compute Map of All 10,876 Accepted ICLR 2027 Papers Across 33 Research Areas & 157 Sub-Areas**  
*1,103 Exact Papers (578 review-screened + 525 newly read from arXiv full text) · 4,632 arXiv full texts read · Uniform T0–T3 estimation*

[![Interactive Explorer](https://img.shields.io/badge/Live_Interactive_Explorer-Open_Dashboard-2563eb?style=for-the-badge)](https://x89zhang.github.io/GPU-hours-atlas/)
[![All Accepted ICLR 2027](https://img.shields.io/badge/ICLR_2027_Accepted-10%2C876_Papers-059669?style=for-the-badge)](#summary-table)
[![Exact Papers](https://img.shields.io/badge/Exact_Reported-1%2C103_Papers_(4%2C632_Full_Texts)-7c3aed?style=for-the-badge)](#summary-table)
[![Median Compute](https://img.shields.io/badge/Conference_Median-10h_1--Run_%7C_243h_Whole--Paper-d97706?style=for-the-badge)](#key-findings)

[Interactive Web Explorer (EN / 中文)](https://x89zhang.github.io/GPU-hours-atlas/) · [Visual Overview](#visual-overview) · [Summary Table](#summary-table) · [Blind Accuracy](#blind-validation-accuracy) · [Alternative Rankings](#alternative-rankings) · [Key Findings](#key-findings) · [Methodology](#methodology-highlights) · [Full Datasets](#full-datasets)

</div>

---

> **How much A100-equivalent GPU compute does an accepted ICLR 2027 paper actually require?**  
> This atlas covers **all 10,876 accepted ICLR 2027 papers** from the official OpenReview accept list (Dec 16, 2026), spanning **33 research areas** and **157 sub-areas**, all evaluated at the **same T0–T3 precision standard**:
> - **1,103 Exact Papers** (GPU-hours + GPU type reported, or no GPU): 578 from review screening + **525 newly read from arXiv full text** (Exact 1-run median **76 h**, mean **2,980 h**).
> - **9,773 Estimated Papers** (734 from review discussion + **4,632 arXiv full texts read** with T0–T3 derivation/analogy + 4,852 abstract-only T3 + 80 first-pass; Estimated 1-run median **10 h**, mean **877 h**).
> - Across all **10,876 papers**, the true **single-run median is 10 A100-eq GPU-hours** (mean **1,090 h**) and the **whole-paper median is 243 A100-eq GPU-hours** (mean **5,710 h**) — implying **~11.9M A100-eq h** for single runs and **~62.1M A100-eq h** across all experiments conference-wide.
>
> **中文简介**：本仓库完整覆盖 **ICLR 2027 官方录用名单全部 10,876 篇已录用论文**（33 个研究方向、157 个细分方向），全部按与首批 1,312 篇一致的 **T0–T3 精查标准**升级完成：对审稿未讨论算力的 9,564 篇论文匹配并精读了 **4,632 篇 arXiv 全文**，全量**精确报告论文翻倍至 1,103 篇**（审稿 578 + arXiv 全文新读 525），其余 9,773 篇按统一规则估算。全会真实中位数为 **单次运行 10 A100-eq 卡时、整篇论文 243 A100-eq 卡时**。点击上方 **[Live Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** 可打开支持全列排序、157 细分方向展开/平铺、1,312 篇审稿精查明细检索与中英文切换的在线看板。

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

All figures are in **A100-equivalent GPU-hours** across **all 10,876 accepted ICLR 2027 papers**, sorted by **Whole-Paper Total Median** (descending). Columns separately report **Exact Papers (1,103)**, **Estimated Papers (9,773)**, **Combined 1-Run (10,876)**, and **Whole-Paper Total (10,876)**. Open the **[Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** to sort any column, expand all 157 sub-areas, or search individual papers.

| Research Area | All | Exact n | Exact Mean | **Exact Med** | Est. n | Est. Mean | **Est. Med** | Comb. Range | Comb. Mean | **Comb. 1-Run Med** | Total Mean | **Total Med** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **All areas (ICLR 2027)** | **10,876** | **1,103** | **2,980** | **76** | **9,773** | **877** | **10** | **0–1,458,200** | **1,090** | **10** | **5,710** | **243** |
| Harness Learning and Harness–Model Co-Evolution | 46 | 12 | 3,023 | **1,810** | 34 | 1,076 | **700** | 5–9,720 | 1,584 | **700** | 86,091 | **8,137** |
| Agent Reinforcement Learning | 269 | 55 | 4,514 | **637** | 214 | 1,849 | **500** | 0–79,250 | 2,394 | **542** | 15,262 | **6,297** |
| Multi-Agent / Multi-Role Reinforcement Learning | 26 | 5 | 1,004 | **831** | 21 | 493 | **295** | 14–2,300 | 591 | **340** | 6,353 | **4,226** |
| Reinforcement Learning for Reasoning | 223 | 34 | 3,126 | **640** | 189 | 526 | **250** | <1–43,112 | 922 | **273** | 13,477 | **3,713** |
| Diffusion and Visual Generative Models | 836 | 129 | 3,199 | **466** | 707 | 3,697 | **250** | 0–1,368,000 | 3,620 | **295** | 16,051 | **3,514** |
| LLM Pretraining, Architecture and Scaling | 389 | 53 | 11,792 | **209** | 336 | 6,158 | **150** | 0–1,458,200 | 6,925 | **150** | 24,244 | **2,380** |
| Multimodal and Embodied Models | 732 | 114 | 8,504 | **467** | 618 | 1,901 | **150** | 0–201,057 | 2,929 | **180** | 14,883 | **2,379** |
| Audio, Speech and Music | 69 | 3 | 11,654 | **54** | 66 | 3,119 | **175** | 1–145,820 | 3,490 | **150** | 16,015 | **1,912** |
| On-Policy Distillation | 253 | 45 | 3,456 | **121** | 208 | 243 | **92** | <1–126,597 | 815 | **95** | 5,041 | **1,613** |
| Robot Learning and Autonomous Driving | 258 | 42 | 317 | **34** | 216 | 121 | **25** | 0–2,765 | 153 | **25** | 1,630 | **488** |
| Reasoning and Test-Time Methods (non-RL) | 162 | 7 | 413 | **35** | 155 | 110 | **20** | 0–2,304 | 123 | **20** | 2,064 | **412** |
| AI for Science and Medicine | 657 | 82 | 4,890 | **87** | 575 | 247 | **20** | 0–193,370 | 827 | **20** | 4,393 | **412** |
| Preference Optimization and Unlearning | 194 | 19 | 227 | **33** | 175 | 120 | **19** | 0–2,500 | 130 | **20** | 1,560 | **411** |
| LLM Fine-Tuning and Adaptation | 186 | 28 | 504 | **12** | 158 | 114 | **13** | 0–7,101 | 173 | **13** | 1,636 | **322** |
| Computer Vision and 3D | 543 | 54 | 481 | **23** | 489 | 239 | **15** | 0–25,920 | 263 | **15** | 2,265 | **284** |
| Multi-Agent Communication and Debate Analysis | 44 | 0 | — | **—** | 44 | 23 | **10** | 0–320 | 23 | **10** | 403 | **243** |
| Efficient Inference | 580 | 80 | 215 | **7** | 500 | 682 | **8** | 0–200,000 | 617 | **8** | 3,123 | **205** |
| Continual Learning and Knowledge Distillation | 121 | 15 | 403 | **10** | 106 | 77 | **8** | 0–4,422 | 118 | **8** | 1,256 | **176** |
| Representation and Self-Supervised Learning | 200 | 18 | 231 | **18** | 182 | 5,180 | **5** | 0–864,000 | 4,735 | **5** | 14,110 | **149** |
| Benchmarking and Evaluation Methodology | 1,026 | 47 | 1,322 | **37** | 979 | 142 | **5** | 0–36,518 | 196 | **5** | 1,480 | **143** |
| Interpretability: Probing, Steering and Intervention | 476 | 38 | 123 | **12** | 438 | 21 | **5** | 0–1,540 | 29 | **5** | 637 | **143** |
| Agent Failure Attribution and Repair | 28 | 1 | 70 | **70** | 27 | 75 | **5** | 0–500 | 75 | **5** | 1,307 | **143** |
| Multi-Agent System Design and Orchestration | 85 | 7 | 91 | **17** | 78 | 81 | **5** | 0–1,205 | 82 | **5** | 1,021 | **143** |
| Retrieval, RAG and LLM Applications | 228 | 15 | 1,110 | **102** | 213 | 189 | **5** | 0–7,304 | 250 | **5** | 2,598 | **143** |
| Safety, Security, Privacy and Fairness | 631 | 34 | 80 | **7** | 597 | 23 | **4** | 0–1,268 | 26 | **4** | 492 | **121** |
| Other Applications | 469 | 36 | 2,409 | **23** | 433 | 57 | **2** | 0–72,000 | 237 | **3** | 1,552 | **71** |
| Reinforcement Learning (non-LLM) | 440 | 36 | 71 | **5** | 404 | 13 | **3** | 0–2,251 | 18 | **3** | 271 | **68** |
| Time Series and Spatio-Temporal Learning | 207 | 16 | 76 | **11** | 191 | 41 | **1** | 0–1,478 | 44 | **2** | 479 | **49** |
| Agent Self-Evolution and Search (frozen LLMs) | 314 | 16 | 1,088 | **20** | 298 | 61 | **1** | 0–15,850 | 113 | **1** | 1,117 | **42** |
| Graph Learning and Geometric Deep Learning | 178 | 13 | 39 | **2** | 165 | 6 | **1** | 0–198 | 9 | **1** | 155 | **30** |
| Probabilistic Methods and Uncertainty | 311 | 24 | 353 | **5** | 287 | 20 | **<1** | 0–6,086 | 46 | **<1** | 632 | **30** |
| Causal Discovery and Dynamical Systems | 110 | 7 | 1 | **0** | 103 | 8 | **<1** | 0–212 | 8 | **<1** | 124 | **9** |
| Learning Theory and Optimization | 585 | 18 | 23 | **4** | 567 | 8 | **0** | 0–3,170 | 9 | **0** | 124 | **0** |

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
| 1 | Benchmarking and Evaluation Methodology | **1,026** | 9.4% | 47 (4.6%) | 5 | 143 |
| 2 | Diffusion and Visual Generative Models | **836** | 7.7% | 129 (15.4%) | 295 | 3,514 |
| 3 | Multimodal and Embodied Models | **732** | 6.7% | 114 (15.6%) | 180 | 2,379 |
| 4 | AI for Science and Medicine | **657** | 6.0% | 82 (12.5%) | 20 | 412 |
| 5 | Safety, Security, Privacy and Fairness | **631** | 5.8% | 34 (5.4%) | 4 | 121 |
| 6 | Learning Theory and Optimization | **585** | 5.4% | 18 (3.1%) | 0 | 0 |
| 7 | Efficient Inference | **580** | 5.3% | 80 (13.8%) | 8 | 205 |
| 8 | Computer Vision and 3D | **543** | 5.0% | 54 (9.9%) | 15 | 284 |
| 9 | Interpretability: Probing, Steering and Intervention | **476** | 4.4% | 38 (8.0%) | 5 | 143 |
| 10 | Other Applications | **469** | 4.3% | 36 (7.7%) | 3 | 71 |
| 11 | Reinforcement Learning (non-LLM) | **440** | 4.0% | 36 (8.2%) | 3 | 68 |
| 12 | LLM Pretraining, Architecture and Scaling | **389** | 3.6% | 53 (13.6%) | 150 | 2,380 |
| 13 | Agent Self-Evolution and Search (frozen LLMs) | **314** | 2.9% | 16 (5.1%) | 1 | 42 |
| 14 | Probabilistic Methods and Uncertainty | **311** | 2.9% | 24 (7.7%) | <1 | 30 |
| 15 | Agent Reinforcement Learning | **269** | 2.5% | 55 (20.4%) | 542 | 6,297 |
| 16 | Robot Learning and Autonomous Driving | **258** | 2.4% | 42 (16.3%) | 25 | 488 |
| 17 | On-Policy Distillation | **253** | 2.3% | 45 (17.8%) | 95 | 1,613 |
| 18 | Retrieval, RAG and LLM Applications | **228** | 2.1% | 15 (6.6%) | 5 | 143 |
| 19 | Reinforcement Learning for Reasoning | **223** | 2.1% | 34 (15.2%) | 273 | 3,713 |
| 20 | Time Series and Spatio-Temporal Learning | **207** | 1.9% | 16 (7.7%) | 2 | 49 |
| 21 | Representation and Self-Supervised Learning | **200** | 1.8% | 18 (9.0%) | 5 | 149 |
| 22 | Preference Optimization and Unlearning | **194** | 1.8% | 19 (9.8%) | 20 | 411 |
| 23 | LLM Fine-Tuning and Adaptation | **186** | 1.7% | 28 (15.1%) | 13 | 322 |
| 24 | Graph Learning and Geometric Deep Learning | **178** | 1.6% | 13 (7.3%) | 1 | 30 |
| 25 | Reasoning and Test-Time Methods (non-RL) | **162** | 1.5% | 7 (4.3%) | 20 | 412 |
| 26 | Continual Learning and Knowledge Distillation | **121** | 1.1% | 15 (12.4%) | 8 | 176 |
| 27 | Causal Discovery and Dynamical Systems | **110** | 1.0% | 7 (6.4%) | <1 | 9 |
| 28 | Multi-Agent System Design and Orchestration | **85** | 0.8% | 7 (8.2%) | 5 | 143 |
| 29 | Audio, Speech and Music | **69** | 0.6% | 3 (4.3%) | 150 | 1,912 |
| 30 | Harness Learning and Harness–Model Co-Evolution | **46** | 0.4% | 12 (26.1%) | 700 | 8,137 |
| 31 | Multi-Agent Communication and Debate Analysis | **44** | 0.4% | 0 (0.0%) | 10 | 243 |
| 32 | Agent Failure Attribution and Repair | **28** | 0.3% | 1 (3.6%) | 5 | 143 |
| 33 | Multi-Agent / Multi-Role Reinforcement Learning | **26** | 0.2% | 5 (19.2%) | 340 | 4,226 |

</details>

<details>
<summary><b>▶ Sort by Exact Compute Reporting Rate (1,103 Exact Papers Across 33 Areas)</b></summary>

<br/>

| # | Research Area | Exact Rate | Exact / All | Exact 1-Run Med (h) | Combined 1-Run Med (h) |
|---:|---|---:|---:|---:|---:|
| 1 | Harness Learning and Harness–Model Co-Evolution | **26.1%** | 12 / 46 | 1,810 | 700 |
| 2 | Agent Reinforcement Learning | **20.4%** | 55 / 269 | 637 | 542 |
| 3 | Multi-Agent / Multi-Role Reinforcement Learning | **19.2%** | 5 / 26 | 831 | 340 |
| 4 | On-Policy Distillation | **17.8%** | 45 / 253 | 121 | 95 |
| 5 | Robot Learning and Autonomous Driving | **16.3%** | 42 / 258 | 34 | 25 |
| 6 | Multimodal and Embodied Models | **15.6%** | 114 / 732 | 467 | 180 |
| 7 | Diffusion and Visual Generative Models | **15.4%** | 129 / 836 | 466 | 295 |
| 8 | Reinforcement Learning for Reasoning | **15.2%** | 34 / 223 | 640 | 273 |
| 9 | LLM Fine-Tuning and Adaptation | **15.1%** | 28 / 186 | 12 | 13 |
| 10 | Efficient Inference | **13.8%** | 80 / 580 | 7 | 8 |
| 11 | LLM Pretraining, Architecture and Scaling | **13.6%** | 53 / 389 | 209 | 150 |
| 12 | AI for Science and Medicine | **12.5%** | 82 / 657 | 87 | 20 |
| 13 | Continual Learning and Knowledge Distillation | **12.4%** | 15 / 121 | 10 | 8 |
| 14 | Computer Vision and 3D | **9.9%** | 54 / 543 | 23 | 15 |
| 15 | Preference Optimization and Unlearning | **9.8%** | 19 / 194 | 33 | 20 |
| 16 | Representation and Self-Supervised Learning | **9.0%** | 18 / 200 | 18 | 5 |
| 17 | Multi-Agent System Design and Orchestration | **8.2%** | 7 / 85 | 17 | 5 |
| 18 | Reinforcement Learning (non-LLM) | **8.2%** | 36 / 440 | 5 | 3 |
| 19 | Interpretability: Probing, Steering and Intervention | **8.0%** | 38 / 476 | 12 | 5 |
| 20 | Time Series and Spatio-Temporal Learning | **7.7%** | 16 / 207 | 11 | 2 |
| 21 | Probabilistic Methods and Uncertainty | **7.7%** | 24 / 311 | 5 | <1 |
| 22 | Other Applications | **7.7%** | 36 / 469 | 23 | 3 |
| 23 | Graph Learning and Geometric Deep Learning | **7.3%** | 13 / 178 | 2 | 1 |
| 24 | Retrieval, RAG and LLM Applications | **6.6%** | 15 / 228 | 102 | 5 |
| 25 | Causal Discovery and Dynamical Systems | **6.4%** | 7 / 110 | 0 | <1 |
| 26 | Safety, Security, Privacy and Fairness | **5.4%** | 34 / 631 | 7 | 4 |
| 27 | Agent Self-Evolution and Search (frozen LLMs) | **5.1%** | 16 / 314 | 20 | 1 |
| 28 | Benchmarking and Evaluation Methodology | **4.6%** | 47 / 1,026 | 37 | 5 |
| 29 | Reasoning and Test-Time Methods (non-RL) | **4.3%** | 7 / 162 | 35 | 20 |
| 30 | Audio, Speech and Music | **4.3%** | 3 / 69 | 54 | 150 |
| 31 | Agent Failure Attribution and Repair | **3.6%** | 1 / 28 | 70 | 5 |
| 32 | Learning Theory and Optimization | **3.1%** | 18 / 585 | 4 | 0 |
| 33 | Multi-Agent Communication and Debate Analysis | **0.0%** | 0 / 44 | — | 10 |

</details>

<details>
<summary><b>▶ Top 20 Highest-Compute Sub-Areas (of 157, ≥10 Accepted Papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Accepted | Exact n | 1-Run Median (h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|---:|
| 1 | Software engineering and coding agents | Agent Reinforcement Learning | 37 | 11 | 2,736 | **24,785** |
| 2 | Harness–model co-evolution | Harness Learning and Harness–Model Co-Evolution | 11 | 4 | 1,500 | **14,544** |
| 3 | Embodied world models | Multimodal and Embodied Models | 69 | 15 | 1,500 | **14,544** |
| 4 | GUI, web and computer-use agents | Agent Reinforcement Learning | 17 | 4 | 1,500 | **10,795** |
| 5 | Tokenizers and autoencoders | Diffusion and Visual Generative Models | 39 | 8 | 1,110 | **9,854** |
| 6 | Search and deep-research agents | Agent Reinforcement Learning | 34 | 6 | 900 | **9,854** |
| 7 | Video generation | Diffusion and Visual Generative Models | 162 | 25 | 900 | **9,854** |
| 8 | Video world models | Diffusion and Visual Generative Models | 65 | 6 | 800 | **9,009** |
| 9 | Learned harness and scaffold | Harness Learning and Harness–Model Co-Evolution | 10 | 5 | 720 | **8,192** |
| 10 | Skill learning with weight updates | Harness Learning and Harness–Model Co-Evolution | 25 | 3 | 602 | **7,256** |
| 11 | Agent memory and context management | Agent Reinforcement Learning | 38 | 7 | 600 | **6,966** |
| 12 | Co-training of multiple agents | Multi-Agent / Multi-Role Reinforcement Learning | 14 | 1 | 425 | **5,648** |
| 13 | Agentic RL algorithms (credit assignment, rollouts, async) | Agent Reinforcement Learning | 87 | 15 | 400 | **5,312** |
| 14 | Audio generation and codecs | Audio, Speech and Music | 25 | 0 | 400 | **5,312** |
| 15 | Tool-use and function-calling agents | Agent Reinforcement Learning | 35 | 8 | 350 | **5,312** |
| 16 | Data, curriculum and self-play | Reinforcement Learning for Reasoning | 29 | 7 | 400 | **4,798** |
| 17 | Exploration and entropy | Reinforcement Learning for Reasoning | 20 | 2 | 398 | **4,560** |
| 18 | Speech and omni-modal models | Multimodal and Embodied Models | 42 | 5 | 368 | **4,222** |
| 19 | Architectures (attention, SSM, MoE) | LLM Pretraining, Architecture and Scaling | 134 | 17 | 300 | **3,736** |
| 20 | RLVR algorithms (GRPO variants, advantages) | Reinforcement Learning for Reasoning | 82 | 14 | 250 | **3,713** |

</details>

<details>
<summary><b>▶ Top 20 Lowest-Compute Sub-Areas (of 157, ≥10 Accepted Papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Accepted | Exact n | 1-Run Median (h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|---:|
| 1 | LLM and agent benchmarks | Benchmarking and Evaluation Methodology | 394 | 11 | 0 | **0** |
| 2 | Causal discovery | Causal Discovery and Dynamical Systems | 32 | 3 | 0 | **0** |
| 3 | Failure attribution | Agent Failure Attribution and Repair | 15 | 0 | 0 | **0** |
| 4 | Harness and scaffold evolution | Agent Self-Evolution and Search (frozen LLMs) | 62 | 5 | 0 | **0** |
| 5 | LLM-driven program and algorithm search | Agent Self-Evolution and Search (frozen LLMs) | 62 | 4 | 0 | **0** |
| 6 | Code applications | Retrieval, RAG and LLM Applications | 34 | 3 | 0 | **0** |
| 7 | Bandits and exploration | Reinforcement Learning (non-LLM) | 82 | 4 | 0 | **0** |
| 8 | Generalization and learning theory | Learning Theory and Optimization | 283 | 8 | 0 | **0** |
| 9 | Optimization algorithms | Learning Theory and Optimization | 220 | 6 | <1 | **2** |
| 10 | Causal inference and effect estimation | Causal Discovery and Dynamical Systems | 49 | 2 | <1 | **9** |
| 11 | Training dynamics | Learning Theory and Optimization | 82 | 4 | <1 | **10** |
| 12 | Clustering (new) | Other Applications | 14 | 1 | <1 | **12** |
| 13 | Dynamical system identification | Causal Discovery and Dynamical Systems | 29 | 2 | <1 | **17** |
| 14 | Anomaly detection | Time Series and Spatio-Temporal Learning | 20 | 2 | <1 | **21** |
| 15 | Uncertainty, calibration and conformal prediction | Probabilistic Methods and Uncertainty | 138 | 8 | <1 | **22** |
| 16 | Forecasting | Time Series and Spatio-Temporal Learning | 100 | 6 | <1 | **24** |
| 17 | Graph neural networks | Graph Learning and Geometric Deep Learning | 134 | 7 | <1 | **24** |
| 18 | Geometric and equivariant learning | Graph Learning and Geometric Deep Learning | 32 | 6 | 1 | **35** |
| 19 | Federated learning | Safety, Security, Privacy and Fairness | 72 | 1 | 2 | **40** |
| 20 | Bayesian inference and sampling | Probabilistic Methods and Uncertainty | 103 | 9 | 1 | **42** |

</details>

<details>
<summary><b>▶ Review-Screened Subset Only (1,312 Papers: 578 Exact + 734 Review-Est)</b></summary>

<br/>

| Research Area | Screened | Exact (%) | 1-Run Median (A100-eq h) | 1-Run Mean (h) | **Whole-Paper Median (h)** |
|---|---:|---:|---:|---:|---:|
| Multi-Agent / Multi-Role Reinforcement Learning | 8 | 4 (50%) | 1,128 | 1,134 | **13,784** |
| Harness Learning and Harness–Model Co-Evolution | 15 | 10 (67%) | 983 | 2,489 | **10,524** |
| Agent Reinforcement Learning | 82 | 36 (44%) | 738 | 3,942 | **7,548** |
| Reinforcement Learning for Reasoning | 50 | 18 (36%) | 653 | 1,956 | **7,534** |
| Diffusion and Visual Generative Models | 163 | 82 (50%) | 642 | 2,959 | **7,072** |
| LLM Pretraining, Architecture and Scaling | 68 | 26 (38%) | 500 | 33,465 | **5,259** |
| Audio, Speech and Music | 10 | 3 (30%) | 676 | 5,353 | **3,947** |
| Agent Failure Attribution and Repair | 2 | 1 (50%) | 36 | 36 | **3,533** |
| On-Policy Distillation | 74 | 28 (38%) | 187 | 543 | **2,774** |
| Multimodal and Embodied Models | 117 | 61 (52%) | 220 | 6,014 | **2,644** |
| Reasoning and Test-Time Methods (non-RL) | 19 | 5 (26%) | 150 | 225 | **2,613** |
| Benchmarking and Evaluation Methodology | 44 | 10 (23%) | 160 | 2,056 | **2,107** |
| Retrieval, RAG and LLM Applications | 27 | 8 (30%) | 111 | 486 | **1,748** |
| Multi-Agent Communication and Debate Analysis | 2 | 0 (0%) | 60 | 60 | **1,131** |
| AI for Science and Medicine | 113 | 51 (45%) | 73 | 3,929 | **1,104** |
| Representation and Self-Supervised Learning | 16 | 6 (38%) | 61 | 115 | **1,005** |
| Preference Optimization and Unlearning | 31 | 7 (23%) | 57 | 260 | **914** |
| Agent Self-Evolution and Search (frozen LLMs) | 26 | 8 (31%) | 47 | 851 | **802** |
| Continual Learning and Knowledge Distillation | 16 | 9 (56%) | 42 | 401 | **774** |
| Robot Learning and Autonomous Driving | 31 | 18 (58%) | 56 | 333 | **752** |
| Computer Vision and 3D | 57 | 24 (42%) | 50 | 399 | **743** |
| Time Series and Spatio-Temporal Learning | 15 | 8 (53%) | 40 | 183 | **561** |
| LLM Fine-Tuning and Adaptation | 44 | 20 (46%) | 16 | 502 | **423** |
| Multi-Agent System Design and Orchestration | 10 | 4 (40%) | 17 | 95 | **420** |
| Interpretability: Probing, Steering and Intervention | 29 | 15 (52%) | 17 | 120 | **349** |
| Other Applications | 34 | 11 (32%) | 16 | 2,291 | **322** |
| Reinforcement Learning (non-LLM) | 27 | 12 (44%) | 16 | 92 | **299** |
| Efficient Inference | 114 | 62 (54%) | 10 | 351 | **228** |
| Graph Learning and Geometric Deep Learning | 11 | 3 (27%) | 11 | 34 | **226** |
| Safety, Security, Privacy and Fairness | 36 | 17 (47%) | 10 | 113 | **224** |
| Probabilistic Methods and Uncertainty | 10 | 3 (30%) | 10 | 18 | **218** |
| Learning Theory and Optimization | 8 | 6 (75%) | 6 | 14 | **156** |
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
- **Sub-areas:** each area is split into 2–7 sub-areas (145 in total); each paper was assigned to one sub-area from its title and abstract. Sub-area rows in section 1 use the same statistics as their area; small sub-areas have few papers and noisy statistics.
- **Accepted papers only:** only accepted ICLR 2027 papers are listed (final decisions of 16 December 2026, matched by OpenReview forum id against the accept list). Of the 3,057 ICLR submissions found by the screening, 1,312 were accepted.
- **Full coverage (section 1b):** accepted papers whose reviews never discuss compute were matched to arXiv by title and abstract; 4,632 full texts were read. Reported figures follow the same rules as the screening and carry a word-for-word quote. Missing figures use the same tiers as the screening: T0 (no GPU), T1 (partial figure scaled up), T2 (stated hardware × typical duration), T3 (comparison with the most similar papers that report compute). GPU factors and the total-compute power law are the same as in section 1. Areas and sub-areas were assigned from the title and abstract; proposed sub-areas were kept when they had at least 3 papers.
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
4. **Heavy-compute frontier sits at 3,500–8,100 whole-paper A100-eq h**: `Harness Learning and Harness–Model Co-Evolution` (8,137 h), `Agent Reinforcement Learning` (6,297 h), `Multi-Agent / Multi-Role RL` (4,226 h), `RL for Reasoning` (3,713 h), and `Diffusion & Visual Generative Models` (3,514 h).
5. **Low-compute & theory tracks make up a huge share of ICLR 2027**: `Learning Theory and Optimization` (585 papers, 0 h median), `Causal Discovery` (9 h), `Probabilistic Methods` (30 h), `Graph Learning` (30 h), and `Agent Self-Evolution (frozen LLMs)` (42 h).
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
| **[Interactive Web Dashboard](https://x89zhang.github.io/GPU-hours-atlas/)** (`index.html`) | Bilingual (`中文 / EN`) interactive ECharts explorer with Full Coverage (10,876), Screened Subset (1,312), 157 Sub-Areas, 1,312-paper search, and URL-hash Back/Forward history |
| [`AI-Compute-ICLR2027-accepted.md`](./AI-Compute-ICLR2027-accepted.md) | Complete English dataset (Full Coverage 10,876 with arXiv full-text precision + Screened 1,312 + 19 Counting Rules) |
| [`AI-Compute-ICLR2027-accepted-zh.md`](./AI-Compute-ICLR2027-accepted-zh.md) | Complete Chinese translation (keeping English area & sub-area names) |
| [`AI-Compute-2026-2027-methodology.md`](./AI-Compute-2026-2027-methodology.md) | Detailed counting, hardware normalization, and estimation methodology |
