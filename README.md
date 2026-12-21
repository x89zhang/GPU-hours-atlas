<div align="center">

# GPU-Hours Atlas · ICLR 2027

**Complete A100-Equivalent Compute Map of All 10,876 Accepted ICLR 2027 Papers Across 33 Research Areas & 157 Sub-Areas**  
*100% coverage of the official OpenReview accept list · 1,312 review-screened + 9,564 abstract-estimated*

[![Interactive Explorer](https://img.shields.io/badge/Live_Interactive_Explorer-Open_Dashboard-2563eb?style=for-the-badge)](https://x89zhang.github.io/GPU-hours-atlas/)
[![All Accepted ICLR 2027](https://img.shields.io/badge/ICLR_2027_Accepted-10%2C876_Papers-059669?style=for-the-badge)](#summary-table)
[![Areas & Sub-areas](https://img.shields.io/badge/Areas_%2F_Sub--areas-33_%2F_157-7c3aed?style=for-the-badge)](#summary-table)
[![Median Compute](https://img.shields.io/badge/Conference_Median-20h_1--Run_%7C_412h_Whole--Paper-d97706?style=for-the-badge)](#key-findings)

[Interactive Web Explorer (EN / 中文)](https://x89zhang.github.io/GPU-hours-atlas/) · [Visual Overview](#visual-overview) · [Summary Table](#summary-table) · [Alternative Rankings](#alternative-rankings) · [Key Findings](#key-findings) · [Methodology](#methodology-highlights) · [Full Datasets](#full-datasets)

</div>

---

> **How much A100-equivalent GPU compute does a typical accepted ICLR 2027 paper actually require?**  
> This atlas covers **all 10,876 accepted ICLR 2027 papers** from the official OpenReview accept list (Dec 16, 2026), organized into **33 research areas** and **157 sub-areas**. It combines **1,312 review-screened papers** (578 with exact GPU model & hours reported + 734 review-estimated from paper text/rebuttals) with **9,564 abstract-estimated papers** so that every area reflects the true accepted population rather than only compute-disclosing papers.  
> Across all 10,876 papers, the true **single-run median is 20 A100-eq GPU-hours** (mean 916 h) and the **whole-paper median is 412 A100-eq GPU-hours** (mean 5,588 h) — implying **~9.96M A100-eq h** for single runs and **~60.8M A100-eq h** across all experiments conference-wide.
>
> **中文简介**：本仓库完整覆盖 **ICLR 2027 官方录用名单全部 10,876 篇已录用论文**，划分 **33 个研究方向、157 个细分方向**，统一换算为 **A100 等效卡时**（同时提供单次主运行与整篇论文总算力）。其中 **1,312 篇**为审稿/正文逐篇精查（578 篇明确报告型号与卡时 + 734 篇基于正文配置估算），其余 **9,564 篇**基于摘要与分类先验补全估算，从而消除“仅统计披露算力论文”带来的选择偏差。全会真实中位数为 **单次运行 20 A100-eq 卡时、整篇论文 412 A100-eq 卡时**。点击上方 **[Live Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** 可打开支持全列排序、157 细分方向展开/平铺、1,312 篇精查论文明细检索与中英文切换的在线交互看板。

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

All figures are in **A100-equivalent GPU-hours** across **all 10,876 accepted ICLR 2027 papers**, sorted by **Full-Coverage Whole-Paper Median** (descending). Columns separately break out all four estimation tiers: **Exact Reported** (578 papers with explicit GPU model & hours), **Review-Estimated** (734 papers estimated from paper/rebuttal details), **Screened Combined** (all 1,312 review-screened papers = Exact + Review-Est), **Abstract-Estimated** (9,564 papers from title & abstract), and **Full-Coverage Combined** (all 10,876 papers). Open the **[Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** to sort any column, expand all 157 sub-areas, or search individual papers.

| Research Area | All | Exact n | Exact Med | Exact Mean | Rev-Est n | Rev-Est Med | Rev-Est Mean | **Screened n (1,312)** | **Scr. 1-Run Med** | Scr. 1-Run Mean | **Scr. Whole-Paper Med** | Abstract n | Abstract Med | **Full 1-Run Med** | Full 1-Run Mean | **Full Whole-Paper Med** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **All areas (ICLR 2027)** | **10,876** | **578** | **112** | **3,694** | **734** | **100** | **3,632** | **1,312** | **102** | **3,659** | **1,564** | **9,564** | **20** | **20** | **916** | **412** |
| Harness Learning and Harness–Model Co-Evolution | 46 | 10 | 1,810 | 2,848 | 5 | 891 | 1,769 | **15** | **983** | 2,489 | **10,524** | 31 | 1,585 | **1,585** | 1,957 | **15,168** |
| Multi-Agent / Multi-Role Reinforcement Learning | 26 | 4 | 1,176 | 1,210 | 4 | 860 | 1,058 | **8** | **1,128** | 1,134 | **13,784** | 18 | 1,426 | **1,347** | 1,345 | **13,784** |
| Agent Reinforcement Learning | 269 | 36 | 708 | 4,456 | 46 | 738 | 3,540 | **82** | **738** | 3,942 | **7,548** | 187 | 1,585 | **1,268** | 2,822 | **12,796** |
| Reinforcement Learning for Reasoning | 223 | 18 | 702 | 4,251 | 32 | 634 | 665 | **50** | **653** | 1,956 | **7,534** | 173 | 1,268 | **1,268** | 1,522 | **12,796** |
| LLM Pretraining, Architecture and Scaling | 389 | 26 | 292 | 17,958 | 42 | 896 | 43,065 | **68** | **500** | 33,465 | **5,259** | 321 | 951 | **951** | 7,624 | **10,277** |
| On-Policy Distillation | 253 | 28 | 141 | 850 | 46 | 212 | 356 | **74** | **187** | 543 | **2,774** | 179 | 634 | **634** | 708 | **7,546** |
| Diffusion and Visual Generative Models | 836 | 82 | 522 | 2,905 | 81 | 951 | 3,013 | **163** | **642** | 2,959 | **7,072** | 673 | 634 | **634** | 2,478 | **7,334** |
| Multimodal and Embodied Models | 732 | 61 | 264 | 9,304 | 56 | 147 | 2,430 | **117** | **220** | 6,014 | **2,644** | 615 | 476 | **318** | 2,363 | **4,037** |
| Audio, Speech and Music | 69 | 3 | 54 | 11,654 | 7 | 951 | 2,652 | **10** | **676** | 5,353 | **3,947** | 59 | 200 | **200** | 2,353 | **2,380** |
| Preference Optimization and Unlearning | 194 | 7 | 111 | 250 | 24 | 54 | 263 | **31** | **57** | 260 | **914** | 163 | 50 | **50** | 309 | **828** |
| Robot Learning and Autonomous Driving | 258 | 18 | 77 | 512 | 13 | 20 | 86 | **31** | **56** | 333 | **752** | 227 | 50 | **50** | 405 | **828** |
| Reasoning and Test-Time Methods (non-RL) | 162 | 5 | 35 | 426 | 14 | 154 | 154 | **19** | **150** | 225 | **2,613** | 143 | 30 | **30** | 186 | **561** |
| Computer Vision and 3D | 543 | 24 | 44 | 618 | 33 | 50 | 240 | **57** | **50** | 399 | **743** | 486 | 30 | **30** | 252 | **561** |
| AI for Science and Medicine | 657 | 51 | 79 | 6,903 | 62 | 66 | 1,483 | **113** | **73** | 3,929 | **1,104** | 544 | 20 | **30** | 805 | **561** |
| LLM Fine-Tuning and Adaptation | 186 | 20 | 20 | 619 | 24 | 16 | 404 | **44** | **16** | 502 | **423** | 142 | 30 | **26** | 242 | **516** |
| Benchmarking and Evaluation Methodology | 1,026 | 10 | 195 | 1,606 | 34 | 150 | 2,188 | **44** | **160** | 2,056 | **2,107** | 982 | 20 | **20** | 173 | **412** |
| Efficient Inference | 580 | 62 | 9 | 233 | 52 | 10 | 492 | **114** | **10** | 351 | **228** | 466 | 20 | **20** | 189 | **412** |
| Continual Learning and Knowledge Distillation | 121 | 9 | 16 | 177 | 7 | 72 | 690 | **16** | **42** | 401 | **774** | 105 | 20 | **20** | 150 | **412** |
| Interpretability: Probing, Steering and Intervention | 476 | 15 | 17 | 185 | 14 | 18 | 50 | **29** | **17** | 120 | **349** | 447 | 10 | **10** | 49 | **243** |
| Multi-Agent System Design and Orchestration | 85 | 4 | 11 | 82 | 6 | 31 | 104 | **10** | **17** | 95 | **420** | 75 | 10 | **10** | 93 | **243** |
| Retrieval, RAG and LLM Applications | 228 | 8 | 262 | 821 | 19 | 63 | 344 | **27** | **111** | 486 | **1,748** | 201 | 5 | **10** | 196 | **243** |
| Safety, Security, Privacy and Fairness | 631 | 17 | 7 | 103 | 19 | 20 | 122 | **36** | **10** | 113 | **224** | 595 | 10 | **10** | 51 | **243** |
| Representation and Self-Supervised Learning | 200 | 6 | 61 | 103 | 10 | 58 | 122 | **16** | **61** | 115 | **1,005** | 184 | 10 | **10** | 591 | **243** |
| Reinforcement Learning (non-LLM) | 440 | 12 | 12 | 160 | 15 | 16 | 38 | **27** | **16** | 92 | **299** | 413 | 10 | **10** | 23 | **218** |
| Multi-Agent Communication and Debate Analysis | 44 | 0 | — | — | 2 | 60 | 60 | **2** | **60** | 60 | **1,131** | 42 | 5 | **8** | 16 | **193** |
| Agent Failure Attribution and Repair | 28 | 1 | 70 | 70 | 1 | 3 | 3 | **2** | **36** | 36 | **3,533** | 26 | 5 | **5** | 36 | **143** |
| Time Series and Spatio-Temporal Learning | 207 | 8 | 5 | 96 | 7 | 51 | 282 | **15** | **40** | 183 | **561** | 192 | 5 | **5** | 41 | **143** |
| Other Applications | 469 | 11 | 34 | 6,938 | 23 | 10 | 68 | **34** | **16** | 2,291 | **322** | 435 | 3 | **5** | 266 | **129** |
| Agent Self-Evolution and Search (frozen LLMs) | 314 | 8 | 26 | 2,165 | 18 | 69 | 267 | **26** | **47** | 851 | **802** | 288 | 0 | **2** | 92 | **57** |
| Probabilistic Methods and Uncertainty | 311 | 3 | 7 | 6 | 7 | 15 | 23 | **10** | **10** | 18 | **218** | 301 | 1 | **1** | 32 | **42** |
| Graph Learning and Geometric Deep Learning | 178 | 3 | 81 | 104 | 8 | 6 | 7 | **11** | **11** | 34 | **226** | 167 | 1 | **1** | 10 | **33** |
| Causal Discovery and Dynamical Systems | 110 | 2 | 1 | 1 | 1 | <1 | <1 | **3** | **<1** | <1 | **25** | 107 | <1 | **<1** | 5 | **10** |
| Learning Theory and Optimization | 585 | 6 | 7 | 17 | 2 | 5 | 5 | **8** | **6** | 14 | **156** | 577 | 0 | **0** | 5 | **0** |

---

## Alternative Rankings

Click any panel below to inspect alternative slices directly on this page:

<details>
<summary><b>▶ Sort by Accepted Paper Volume (10,876 Total) — Top 6 Areas = 41.1% of ICLR 2027</b></summary>

<br/>

| # | Research Area | All Accepted | Share of 10,876 | Screened (%) | 1-Run Median (h) | Whole-Paper Median (h) |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Benchmarking and Evaluation Methodology | **1,026** | 9.4% | 44 (4.3%) | 20 | 412 |
| 2 | Diffusion and Visual Generative Models | **836** | 7.7% | 163 (19.5%) | 634 | 7,334 |
| 3 | Multimodal and Embodied Models | **732** | 6.7% | 117 (16.0%) | 318 | 4,037 |
| 4 | AI for Science and Medicine | **657** | 6.0% | 113 (17.2%) | 30 | 561 |
| 5 | Safety, Security, Privacy and Fairness | **631** | 5.8% | 36 (5.7%) | 10 | 243 |
| 6 | Learning Theory and Optimization | **585** | 5.4% | 8 (1.4%) | 0 | 0 |
| 7 | Efficient Inference | **580** | 5.3% | 114 (19.7%) | 20 | 412 |
| 8 | Computer Vision and 3D | **543** | 5.0% | 57 (10.5%) | 30 | 561 |
| 9 | Interpretability: Probing, Steering and Intervention | **476** | 4.4% | 29 (6.1%) | 10 | 243 |
| 10 | Other Applications | **469** | 4.3% | 34 (7.2%) | 5 | 129 |
| 11 | Reinforcement Learning (non-LLM) | **440** | 4.0% | 27 (6.1%) | 10 | 218 |
| 12 | LLM Pretraining, Architecture and Scaling | **389** | 3.6% | 68 (17.5%) | 951 | 10,277 |
| 13 | Agent Self-Evolution and Search (frozen LLMs) | **314** | 2.9% | 26 (8.3%) | 2 | 57 |
| 14 | Probabilistic Methods and Uncertainty | **311** | 2.9% | 10 (3.2%) | 1 | 42 |
| 15 | Agent Reinforcement Learning | **269** | 2.5% | 82 (30.5%) | 1,268 | 12,796 |
| 16 | Robot Learning and Autonomous Driving | **258** | 2.4% | 31 (12.0%) | 50 | 828 |
| 17 | On-Policy Distillation | **253** | 2.3% | 74 (29.2%) | 634 | 7,546 |
| 18 | Retrieval, RAG and LLM Applications | **228** | 2.1% | 27 (11.8%) | 10 | 243 |
| 19 | Reinforcement Learning for Reasoning | **223** | 2.1% | 50 (22.4%) | 1,268 | 12,796 |
| 20 | Time Series and Spatio-Temporal Learning | **207** | 1.9% | 15 (7.2%) | 5 | 143 |
| 21 | Representation and Self-Supervised Learning | **200** | 1.8% | 16 (8.0%) | 10 | 243 |
| 22 | Preference Optimization and Unlearning | **194** | 1.8% | 31 (16.0%) | 50 | 828 |
| 23 | LLM Fine-Tuning and Adaptation | **186** | 1.7% | 44 (23.7%) | 26 | 516 |
| 24 | Graph Learning and Geometric Deep Learning | **178** | 1.6% | 11 (6.2%) | 1 | 33 |
| 25 | Reasoning and Test-Time Methods (non-RL) | **162** | 1.5% | 19 (11.7%) | 30 | 561 |
| 26 | Continual Learning and Knowledge Distillation | **121** | 1.1% | 16 (13.2%) | 20 | 412 |
| 27 | Causal Discovery and Dynamical Systems | **110** | 1.0% | 3 (2.7%) | <1 | 10 |
| 28 | Multi-Agent System Design and Orchestration | **85** | 0.8% | 10 (11.8%) | 10 | 243 |
| 29 | Audio, Speech and Music | **69** | 0.6% | 10 (14.5%) | 200 | 2,380 |
| 30 | Harness Learning and Harness–Model Co-Evolution | **46** | 0.4% | 15 (32.6%) | 1,585 | 15,168 |
| 31 | Multi-Agent Communication and Debate Analysis | **44** | 0.4% | 2 (4.5%) | 8 | 193 |
| 32 | Agent Failure Attribution and Repair | **28** | 0.3% | 2 (7.1%) | 5 | 143 |
| 33 | Multi-Agent / Multi-Role Reinforcement Learning | **26** | 0.2% | 8 (30.8%) | 1,347 | 13,784 |

</details>

<details>
<summary><b>▶ Sort by Compute Disclosure / Screening Rate — Selection Bias Across 33 Areas (1.4% to 19.5%)</b></summary>

<br/>

| # | Research Area | Screened Rate | Screened / All | Full-Cov 1-Run Median (h) | Screened 1-Run Median (h) |
|---:|---|---:|---:|---:|---:|
| 1 | Harness Learning and Harness–Model Co-Evolution | **32.6%** | 15 / 46 | 1,585 | 983 |
| 2 | Multi-Agent / Multi-Role Reinforcement Learning | **30.8%** | 8 / 26 | 1,347 | 1,128 |
| 3 | Agent Reinforcement Learning | **30.5%** | 82 / 269 | 1,268 | 738 |
| 4 | On-Policy Distillation | **29.2%** | 74 / 253 | 634 | 187 |
| 5 | LLM Fine-Tuning and Adaptation | **23.7%** | 44 / 186 | 26 | 16 |
| 6 | Reinforcement Learning for Reasoning | **22.4%** | 50 / 223 | 1,268 | 653 |
| 7 | Efficient Inference | **19.7%** | 114 / 580 | 20 | 10 |
| 8 | Diffusion and Visual Generative Models | **19.5%** | 163 / 836 | 634 | 642 |
| 9 | LLM Pretraining, Architecture and Scaling | **17.5%** | 68 / 389 | 951 | 500 |
| 10 | AI for Science and Medicine | **17.2%** | 113 / 657 | 30 | 73 |
| 11 | Preference Optimization and Unlearning | **16.0%** | 31 / 194 | 50 | 57 |
| 12 | Multimodal and Embodied Models | **16.0%** | 117 / 732 | 318 | 220 |
| 13 | Audio, Speech and Music | **14.5%** | 10 / 69 | 200 | 676 |
| 14 | Continual Learning and Knowledge Distillation | **13.2%** | 16 / 121 | 20 | 42 |
| 15 | Robot Learning and Autonomous Driving | **12.0%** | 31 / 258 | 50 | 56 |
| 16 | Multi-Agent System Design and Orchestration | **11.8%** | 10 / 85 | 10 | 17 |
| 17 | Retrieval, RAG and LLM Applications | **11.8%** | 27 / 228 | 10 | 111 |
| 18 | Reasoning and Test-Time Methods (non-RL) | **11.7%** | 19 / 162 | 30 | 150 |
| 19 | Computer Vision and 3D | **10.5%** | 57 / 543 | 30 | 50 |
| 20 | Agent Self-Evolution and Search (frozen LLMs) | **8.3%** | 26 / 314 | 2 | 47 |
| 21 | Representation and Self-Supervised Learning | **8.0%** | 16 / 200 | 10 | 61 |
| 22 | Time Series and Spatio-Temporal Learning | **7.2%** | 15 / 207 | 5 | 40 |
| 23 | Other Applications | **7.2%** | 34 / 469 | 5 | 16 |
| 24 | Agent Failure Attribution and Repair | **7.1%** | 2 / 28 | 5 | 36 |
| 25 | Graph Learning and Geometric Deep Learning | **6.2%** | 11 / 178 | 1 | 11 |
| 26 | Interpretability: Probing, Steering and Intervention | **6.1%** | 29 / 476 | 10 | 17 |
| 27 | Reinforcement Learning (non-LLM) | **6.1%** | 27 / 440 | 10 | 16 |
| 28 | Safety, Security, Privacy and Fairness | **5.7%** | 36 / 631 | 10 | 10 |
| 29 | Multi-Agent Communication and Debate Analysis | **4.5%** | 2 / 44 | 8 | 60 |
| 30 | Benchmarking and Evaluation Methodology | **4.3%** | 44 / 1,026 | 20 | 160 |
| 31 | Probabilistic Methods and Uncertainty | **3.2%** | 10 / 311 | 1 | 10 |
| 32 | Causal Discovery and Dynamical Systems | **2.7%** | 3 / 110 | <1 | <1 |
| 33 | Learning Theory and Optimization | **1.4%** | 8 / 585 | 0 | 6 |

</details>

<details>
<summary><b>▶ Top 20 Highest-Compute Sub-Areas (of 157, ≥10 Accepted Papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Accepted | 1-Run Median (A100-eq h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|
| 1 | Harness–model co-evolution | Harness Learning and Harness–Model Co-Evolution | 11 | 3,170 | **25,722** |
| 2 | Video world models | Diffusion and Visual Generative Models | 65 | 3,170 | **25,722** |
| 3 | Pretraining data | LLM Pretraining, Architecture and Scaling | 27 | 3,170 | **25,722** |
| 4 | Software engineering and coding agents | Agent Reinforcement Learning | 37 | 3,170 | **25,673** |
| 5 | Video generation | Diffusion and Visual Generative Models | 162 | 2,536 | **21,700** |
| 6 | Embodied world models | Multimodal and Embodied Models | 69 | 2,124 | **18,924** |
| 7 | GUI, web and computer-use agents | Agent Reinforcement Learning | 17 | 1,902 | **17,398** |
| 8 | Search and deep-research agents | Agent Reinforcement Learning | 34 | 1,744 | **16,298** |
| 9 | Skill learning with weight updates | Harness Learning and Harness–Model Co-Evolution | 25 | 1,585 | **15,168** |
| 10 | Co-training of multiple agents | Multi-Agent / Multi-Role Reinforcement Learning | 14 | 1,585 | **15,168** |
| 11 | Scaling laws | LLM Pretraining, Architecture and Scaling | 26 | 1,426 | **13,982** |
| 12 | Tool-use and function-calling agents | Agent Reinforcement Learning | 35 | 1,268 | **12,796** |
| 13 | Agentic RL algorithms (credit assignment, rollouts, async) | Agent Reinforcement Learning | 87 | 1,268 | **12,796** |
| 14 | RLVR algorithms (GRPO variants, advantages) | Reinforcement Learning for Reasoning | 82 | 1,268 | **12,796** |
| 15 | Exploration and entropy | Reinforcement Learning for Reasoning | 20 | 1,268 | **12,796** |
| 16 | Efficient reasoning (length, overthinking) | Reinforcement Learning for Reasoning | 19 | 1,268 | **12,796** |
| 17 | Agent memory and context management | Agent Reinforcement Learning | 38 | 1,236 | **12,543** |
| 18 | Tokenizers and autoencoders | Diffusion and Visual Generative Models | 39 | 1,500 | **11,052** |
| 19 | Architectures (attention, SSM, MoE) | LLM Pretraining, Architecture and Scaling | 134 | 951 | **10,624** |
| 20 | Learned harness and scaffold | Harness Learning and Harness–Model Co-Evolution | 10 | 967 | **10,401** |

</details>

<details>
<summary><b>▶ Top 20 Lowest-Compute Sub-Areas (of 157, ≥10 Accepted Papers)</b></summary>

<br/>

| # | Sub-area | Parent Area | Accepted | 1-Run Median (A100-eq h) | **Whole-Paper Median (h)** |
|---:|---|---|---:|---:|---:|
| 1 | Causal discovery | Causal Discovery and Dynamical Systems | 32 | 0 | **0** |
| 2 | Harness and scaffold evolution | Agent Self-Evolution and Search (frozen LLMs) | 62 | 0 | **0** |
| 3 | LLM-driven program and algorithm search | Agent Self-Evolution and Search (frozen LLMs) | 62 | 0 | **0** |
| 4 | Bandits and exploration | Reinforcement Learning (non-LLM) | 82 | 0 | **0** |
| 5 | Optimization algorithms | Learning Theory and Optimization | 220 | 0 | **0** |
| 6 | Generalization and learning theory | Learning Theory and Optimization | 283 | 0 | **0** |
| 7 | Causal inference and effect estimation | Causal Discovery and Dynamical Systems | 49 | <1 | **6** |
| 8 | Dynamical system identification | Causal Discovery and Dynamical Systems | 29 | <1 | **16** |
| 9 | Uncertainty, calibration and conformal prediction | Probabilistic Methods and Uncertainty | 138 | <1 | **16** |
| 10 | Clustering (new) | Other Applications | 14 | <1 | **16** |
| 11 | Bayesian inference and sampling | Probabilistic Methods and Uncertainty | 103 | <1 | **22** |
| 12 | Training dynamics | Learning Theory and Optimization | 82 | <1 | **25** |
| 13 | Anomaly detection | Time Series and Spatio-Temporal Learning | 20 | 1 | **33** |
| 14 | Graph neural networks | Graph Learning and Geometric Deep Learning | 134 | 1 | **33** |
| 15 | Geometric and equivariant learning | Graph Learning and Geometric Deep Learning | 32 | 1 | **33** |
| 16 | Other | Other Applications | 163 | 1 | **33** |
| 17 | Time-series classification, representation and generation (new) | Time Series and Spatio-Temporal Learning | 14 | 1 | **35** |
| 18 | Collaboration protocols | Multi-Agent System Design and Orchestration | 34 | 1 | **36** |
| 19 | Federated learning | Safety, Security, Privacy and Fairness | 72 | 2 | **56** |
| 20 | Skill and memory libraries | Agent Self-Evolution and Search (frozen LLMs) | 130 | 2 | **71** |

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
- **Full coverage (section 1b):** accepted papers that never discuss compute were estimated from title, abstract, keywords and OpenReview primary area by LLM agents, calibrated against the per-sub-area quartiles of reported figures. Each estimate is raw GPU-hours on a guessed GPU type, converted with the same A100 factors; totals use the same power law as section 1. Sub-areas proposed by the agents for papers that fit no existing sub-area were merged by topic and kept when they had at least 3 papers; others went to the closest existing sub-area.
- **Paper coverage:** all 33,171 non-withdrawn ICLR 2027 submissions on acceptodds.com were scanned. A paper is included when its reviews or author responses mention GPU time; papers that never discuss their compute (about 90% of submissions) are not listed. The original 17 areas come from the first screening; areas 18–33 were added for the full sweep.
- **Large values:** areas that include large pretraining or video-model runs (up to several hundred thousand GPU-hours) have means far above their medians. The medians are the better guide to a typical paper.
- **Consistency:** the first 480 papers were checked one by one; the later papers were classified and extracted in batches by the same rules, with spot checks of doubtful and very large values. Treat individual values in the later batches as somewhat less certain.
- **Full methodology:** see AI-Compute-2026-2027-methodology.md.

</details>

---

## Key Findings

1. **The typical accepted ICLR 2027 paper is far more affordable than compute-heavy headlines suggest**: Across all **10,876** accepted papers, the true **single-run median is 20 A100-eq GPU-hours** and the **whole-paper median is 412 A100-eq GPU-hours** (about 2 days on a single 8×A100 node). By contrast, the 1,312 review-screened papers have much higher medians because compute-heavy papers disclose GPU budgets far more often.
2. **Severe compute-disclosure selection bias (1.4% to 19.5%)**: `Diffusion and Visual Generative Models` (19.5% screened), `AI for Science and Medicine` (17.2%), and `Multimodal and Embodied Models` (16.0%) appear in compute-mentioning reviews 10–14× more often than `Learning Theory and Optimization` (1.4%) or `Benchmarking and Evaluation Methodology` (4.3%).
3. **200-paper blind validation confirms abstract calibration**: On a 200-paper held-out blind test comparing abstract-only estimates against review-screened ground truth, the **median estimate was 100 h vs. 115 h ground truth** (0.87× ratio), with **89% research-area agreement**.
4. **Heavy-compute frontier sits above 7,000–15,000 whole-paper A100-eq h**: `Harness Learning and Harness–Model Co-Evolution` (15,168 h), `Multi-Agent / Multi-Role RL` (13,784 h), `Agent RL` (12,796 h), `RL for Reasoning` (12,796 h), `LLM Pretraining` (10,277 h), `On-Policy Distillation` (7,546 h), and `Diffusion & Visual Generative Models` (7,334 h).
5. **Low-compute & theory tracks thrive at ICLR 2027**: `Learning Theory and Optimization` (585 papers, 0 h median), `Causal Discovery` (10 h), `Graph Learning` (33 h), `Probabilistic Methods` (42 h), and `Agent Self-Evolution (frozen LLMs)` (57 h) account for thousands of accepted papers requiring minimal GPU budgets.
6. **Whole-paper compute is ~8–20× a single run**: Baselines, ablations, multiple seeds, hyperparameter sweeps, and evaluation lift the conference-wide implied compute from **~9.96M A100-eq h** (1-run) to **~60.8M A100-eq h** (whole-paper).

---

## Methodology Highlights

Full documentation: **[`AI-Compute-2026-2027-methodology.md`](./AI-Compute-2026-2027-methodology.md)**

- **Canonical Unit (A100-80GB SXM4 Equivalent)**: All heterogeneous hardware is converted via empirical BF16/FP16 throughput ratios — `H200/H100 = 2.0×`, `B200 = 3.5×`, `H20 = 0.5×`, `L40S/RTX 4090 = 0.6×`, `RTX 3090/V100 = 0.35–0.4×`, `TPU v4 = 0.8×`, `TPU v5p = 1.5×`.
- **Two-Layer ICLR 2027 Coverage**:
  - **Layer 1 (1,312 Review-Screened Accepted Papers)**: 578 exact (GPU model + hours explicitly reported) + 734 review-estimated (from model size, tokens/steps, batch size, epochs, or hardware mentions in paper/rebuttal).
  - **Layer 2 (9,564 Abstract-Estimated Accepted Papers)**: Remaining papers from the official 10,876 OpenReview accept list classified into the 33 areas & 157 sub-areas and calibrated via an abstract-based estimator validated on a 200-paper blind test (median 100 h vs. 115 h).
- **Single-Run vs. Whole-Paper Total**: Single-run measures one full training/inference run of the main proposed method; whole-paper total accounts for baselines, ablations, seeds, and evaluation using empirical area-specific multipliers where authors do not report total project compute.

---

## Full Datasets

| File | Description |
|---|---|
| **[Interactive Web Dashboard](https://x89zhang.github.io/GPU-hours-atlas/)** (`index.html`) | Bilingual (`中文 / EN`) interactive ECharts explorer with Full Coverage (10,876), Screened Subset (1,312), 157 Sub-Areas, 1,312-paper search, and URL-hash Back/Forward history |
| [`AI-Compute-ICLR2027-accepted.md`](./AI-Compute-ICLR2027-accepted.md) | Complete English dataset (Full Coverage 10,876 + Screened 1,312 + 19 Counting Rules) |
| [`AI-Compute-ICLR2027-accepted-zh.md`](./AI-Compute-ICLR2027-accepted-zh.md) | Complete Chinese translation (keeping English area & sub-area names) |
| [`AI-Compute-2026-2027-methodology.md`](./AI-Compute-2026-2027-methodology.md) | Detailed counting, hardware normalization, and estimation methodology |
