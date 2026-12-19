<div align="center">

# GPU-Hours Atlas (2026–2027)

**Empirical Compute Map of 3,803 AI Papers Across 33 Research Areas (Raw & A100-Equivalent GPU-Hours)**  
*NeurIPS 2026 (669) · ICLR 2027 under review (3,057) · AAAI 2027 (77)*

[![Interactive Explorer](https://img.shields.io/badge/Live_Interactive_Explorer-Open_Dashboard-2563eb?style=for-the-badge)](https://x89zhang.github.io/GPU-hours-atlas/)
[![Papers](https://img.shields.io/badge/Papers-3%2C803-059669?style=for-the-badge)](#summary-table)
[![Areas](https://img.shields.io/badge/Areas-33-7c3aed?style=for-the-badge)](#summary-table)
[![Total Compute](https://img.shields.io/badge/Total_Single--Run_Compute-5.03M_GPU--h-d97706?style=for-the-badge)](#alternative-rankings)

[Interactive Web Explorer (EN / 中文)](https://x89zhang.github.io/GPU-hours-atlas/) · [Visual Overview](#visual-overview) · [Summary Table](#summary-table) · [Alternative Rankings](#alternative-rankings) · [Key Findings](#key-findings) · [Full Datasets](#full-datasets)

</div>

---

> **How much local GPU compute does a single full run of a modern AI paper actually require?**  
> We scanned every non-withdrawn listing for **ICLR 2027** (33,171) and **NeurIPS 2026** (9,085) on acceptodds.com plus **AAAI 2027** arXiv papers, extracting **3,803 papers** across **33 areas** (2,179 measured/computable + 1,624 estimated, totaling **5,030,890 GPU-hours**).
>
> **中文简介**：本仓库统计了 NeurIPS 2026、ICLR 2027（在审）与 AAAI 2027 共 **33 个方向、3,803 篇论文**的单次完整运行本地 GPU 卡时（含原始卡时与 **A100 等效归一化卡时**，共 2,346 篇明确 GPU 型号，总计约 **503 万原始卡时**）。点击上方 **[Live Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)** 可打开支持**全列排序、3,803 篇论文检索分页、ECharts 交互图表与中英文一键切换**的在线网页版。

---

## Visual Overview

*Click any chart below to launch the [Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/) with zoomable tooltips, per-paper search, and bilingual (`中文 / EN`) toggle.*

[![Compute Landscape](./assets/compute-landscape.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

[![Per-Paper Compute Distribution](./assets/compute-distribution.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

<details>
<summary><b>▶ Click to view 33-Area Hardware Normalization Chart (Raw Median vs. A100-eq Median)</b></summary>

<br/>

[![Hardware Normalization](./assets/compute-skew.svg)](https://x89zhang.github.io/GPU-hours-atlas/)

</details>

---

## Summary Table

Default ranking by **A100-Equivalent Combined Median GPU-hours** (descending). For interactive multi-column sorting across all 17 columns and 3,803 individual papers, open the **[Interactive Explorer](https://x89zhang.github.io/GPU-hours-atlas/)**.

| Research Area | Surveyed | GPU Known | Raw Median (h) | **A100-eq Median (h)** | A100-eq Mean (h) | Total Raw GPU-h |
|---|---:|---:|---:|---:|---:|---:|
| Harness Learning and Harness–Model Co-Evolution | 29 | 18 | 300 | **951** | 2,010 | 15,767 |
| LLM Pretraining, Architecture and Scaling | 203 | 122 | 300 | **900** | 15,581 | 1,117,989 |
| Multi-Agent / Multi-Role Reinforcement Learning | 30 | 19 | 292 | **808** | 1,311 | 14,369 |
| Agent Reinforcement Learning | 187 | 102 | 300 | **634** | 2,936 | 235,080 |
| Reinforcement Learning for Reasoning | 168 | 88 | 249 | **634** | 1,732 | 96,794 |
| Diffusion and Visual Generative Models | 433 | 287 | 200 | **241** | 6,175 | 1,668,133 |
| Audio, Speech and Music | 26 | 19 | 200 | **196** | 4,977 | 47,915 |
| On-Policy Distillation | 184 | 89 | 94 | **184** | 683 | 49,017 |
| Multimodal and Embodied Models | 357 | 247 | 150 | **177** | 6,433 | 767,200 |
| Reasoning and Test-Time Methods (non-RL) | 54 | 27 | 34 | **103** | 397 | 7,704 |
| Benchmarking and Evaluation Methodology | 109 | 65 | 100 | **95** | 2,109 | 194,746 |
| Agent Failure Attribution and Repair | 7 | 5 | 50 | **70** | 87 | 311 |
| Robot Learning and Autonomous Driving | 73 | 53 | 89 | **67** | 514 | 30,423 |
| AI for Science and Medicine | 334 | 221 | 51 | **64** | 2,987 | 418,772 |
| Retrieval, RAG and LLM Applications | 78 | 47 | 50 | **50** | 432 | 26,229 |
| Representation and Self-Supervised Learning | 49 | 30 | 44 | **50** | 2,065 | 35,187 |
| Agent Self-Evolution and Search (frozen LLMs) | 101 | 46 | 43 | **44** | 708 | 46,791 |
| Computer Vision and 3D | 187 | 133 | 42 | **38** | 432 | 62,333 |
| Preference Optimization and Unlearning | 90 | 49 | 21 | **34** | 218 | 13,237 |
| Time Series and Spatio-Temporal Learning | 44 | 30 | 18 | **26** | 494 | 11,108 |
| Multi-Agent Communication and Debate Analysis | 7 | 5 | 25 | **25** | 89 | 555 |
| Continual Learning and Knowledge Distillation | 49 | 28 | 20 | **23** | 534 | 9,287 |
| LLM Fine-Tuning and Adaptation | 124 | 74 | 16 | **16** | 428 | 30,827 |
| Learning Theory and Optimization | 49 | 24 | 15 | **16** | 151 | 6,599 |
| Interpretability: Probing, Steering and Intervention | 79 | 52 | 10 | **16** | 313 | 21,654 |
| Reinforcement Learning (non-LLM) | 100 | 60 | 15 | **13** | 100 | 9,758 |
| Other Applications | 102 | 55 | 14 | **13** | 818 | 22,098 |
| Multi-Agent System Design and Orchestration | 36 | 24 | 10 | **13** | 589 | 17,090 |
| Safety, Security, Privacy and Fairness | 126 | 77 | 12 | **12** | 115 | 9,329 |
| Graph Learning and Geometric Deep Learning | 34 | 21 | 13 | **9** | 29 | 1,144 |
| Probabilistic Methods and Uncertainty | 33 | 19 | 10 | **9** | 34 | 3,450 |
| Efficient Inference | 309 | 201 | 8 | **9** | 223 | 39,453 |
| Causal Discovery and Dynamical Systems | 12 | 9 | 2 | **1** | 26 | 537 |

---

## Alternative Rankings

Click any panel below to switch views directly on this page:

<details>
<summary><b>▶ Sort by Total GPU-Hours (Measured + Estimated) — Top 3 = 70.6% of 5.03M h</b></summary>

<br/>

| # | Research Area | Total GPU-h (Meas.+Est.) | Share of 5.03M h | Surveyed | Combined Median (h) |
|---:|---|---:|---:|---:|---:|
| 1 | Diffusion and Visual Generative Models | **1,668,133** | 33.2% | 433 | 200 |
| 2 | LLM Pretraining, Architecture and Scaling | **1,117,989** | 22.2% | 203 | 300 |
| 3 | Multimodal and Embodied Models | **767,200** | 15.2% | 357 | 150 |
| 4 | AI for Science and Medicine | **418,772** | 8.3% | 334 | 51 |
| 5 | Agent Reinforcement Learning | **235,080** | 4.7% | 187 | 300 |
| 6 | Benchmarking and Evaluation Methodology | **194,746** | 3.9% | 109 | 100 |
| 7 | Reinforcement Learning for Reasoning | **96,794** | 1.9% | 168 | 249 |
| 8 | Computer Vision and 3D | **62,333** | 1.2% | 187 | 42 |
| 9 | On-Policy Distillation | **49,017** | 1.0% | 184 | 94 |
| 10 | Audio, Speech and Music | **47,915** | 1.0% | 26 | 200 |
| 11 | Agent Self-Evolution and Search (frozen LLMs) | **46,791** | 0.9% | 101 | 43 |
| 12 | Efficient Inference | **39,453** | 0.8% | 309 | 8 |
| 13 | Representation and Self-Supervised Learning | **35,187** | 0.7% | 49 | 44 |
| 14 | LLM Fine-Tuning and Adaptation | **30,827** | 0.6% | 124 | 16 |
| 15 | Robot Learning and Autonomous Driving | **30,423** | 0.6% | 73 | 89 |
| 16 | Retrieval, RAG and LLM Applications | **26,229** | 0.5% | 78 | 50 |
| 17 | Other Applications | **22,098** | 0.4% | 102 | 14 |
| 18 | Interpretability: Probing, Steering and Intervention | **21,654** | 0.4% | 79 | 10 |
| 19 | Multi-Agent System Design and Orchestration | **17,090** | 0.3% | 36 | 10 |
| 20 | Harness Learning and Harness–Model Co-Evolution | **15,767** | 0.3% | 29 | 300 |
| 21 | Multi-Agent / Multi-Role Reinforcement Learning | **14,369** | 0.3% | 30 | 292 |
| 22 | Preference Optimization and Unlearning | **13,237** | 0.3% | 90 | 21 |
| 23 | Time Series and Spatio-Temporal Learning | **11,108** | 0.2% | 44 | 18 |
| 24 | Reinforcement Learning (non-LLM) | **9,758** | 0.2% | 100 | 15 |
| 25 | Safety, Security, Privacy and Fairness | **9,329** | 0.2% | 126 | 12 |
| 26 | Continual Learning and Knowledge Distillation | **9,287** | 0.2% | 49 | 20 |
| 27 | Reasoning and Test-Time Methods (non-RL) | **7,704** | 0.2% | 54 | 34 |
| 28 | Learning Theory and Optimization | **6,599** | 0.1% | 49 | 15 |
| 29 | Probabilistic Methods and Uncertainty | **3,450** | 0.1% | 33 | 10 |
| 30 | Graph Learning and Geometric Deep Learning | **1,144** | 0.0% | 34 | 13 |
| 31 | Multi-Agent Communication and Debate Analysis | **555** | 0.0% | 7 | 25 |
| 32 | Causal Discovery and Dynamical Systems | **537** | 0.0% | 12 | 2 |
| 33 | Agent Failure Attribution and Repair | **311** | 0.0% | 7 | 50 |

</details>

<details>
<summary><b>▶ Sort by Surveyed Paper Volume (3,803 papers across 33 areas)</b></summary>

<br/>

| # | Research Area | Surveyed Papers | Included | Disclosure Rate | Combined Median (h) | Total GPU-h |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Diffusion and Visual Generative Models | **433** | 276 | 63.7% | 200 | 1,668,133 |
| 2 | Multimodal and Embodied Models | **357** | 218 | 61.1% | 150 | 767,200 |
| 3 | AI for Science and Medicine | **334** | 186 | 55.7% | 51 | 418,772 |
| 4 | Efficient Inference | **309** | 206 | 66.7% | 8 | 39,453 |
| 5 | LLM Pretraining, Architecture and Scaling | **203** | 90 | 44.3% | 300 | 1,117,989 |
| 6 | Agent Reinforcement Learning | **187** | 113 | 60.4% | 300 | 235,080 |
| 7 | Computer Vision and 3D | **187** | 102 | 54.5% | 42 | 62,333 |
| 8 | On-Policy Distillation | **184** | 113 | 61.4% | 94 | 49,017 |
| 9 | Reinforcement Learning for Reasoning | **168** | 90 | 53.6% | 249 | 96,794 |
| 10 | Safety, Security, Privacy and Fairness | **126** | 65 | 51.6% | 12 | 9,329 |
| 11 | LLM Fine-Tuning and Adaptation | **124** | 73 | 58.9% | 16 | 30,827 |
| 12 | Benchmarking and Evaluation Methodology | **109** | 50 | 45.9% | 100 | 194,746 |
| 13 | Other Applications | **102** | 61 | 59.8% | 14 | 22,098 |
| 14 | Agent Self-Evolution and Search (frozen LLMs) | **101** | 47 | 46.5% | 43 | 46,791 |
| 15 | Reinforcement Learning (non-LLM) | **100** | 51 | 51.0% | 15 | 9,758 |
| 16 | Preference Optimization and Unlearning | **90** | 51 | 56.7% | 21 | 13,237 |
| 17 | Interpretability: Probing, Steering and Intervention | **79** | 43 | 54.4% | 10 | 21,654 |
| 18 | Retrieval, RAG and LLM Applications | **78** | 37 | 47.4% | 50 | 26,229 |
| 19 | Robot Learning and Autonomous Driving | **73** | 48 | 65.8% | 89 | 30,423 |
| 20 | Reasoning and Test-Time Methods (non-RL) | **54** | 23 | 42.6% | 34 | 7,704 |
| 21 | Continual Learning and Knowledge Distillation | **49** | 28 | 57.1% | 20 | 9,287 |
| 22 | Representation and Self-Supervised Learning | **49** | 32 | 65.3% | 44 | 35,187 |
| 23 | Learning Theory and Optimization | **49** | 21 | 42.9% | 15 | 6,599 |
| 24 | Time Series and Spatio-Temporal Learning | **44** | 26 | 59.1% | 18 | 11,108 |
| 25 | Multi-Agent System Design and Orchestration | **36** | 21 | 58.3% | 10 | 17,090 |
| 26 | Graph Learning and Geometric Deep Learning | **34** | 14 | 41.2% | 13 | 1,144 |
| 27 | Probabilistic Methods and Uncertainty | **33** | 18 | 54.5% | 10 | 3,450 |
| 28 | Multi-Agent / Multi-Role Reinforcement Learning | **30** | 22 | 73.3% | 292 | 14,369 |
| 29 | Harness Learning and Harness–Model Co-Evolution | **29** | 21 | 72.4% | 300 | 15,767 |
| 30 | Audio, Speech and Music | **26** | 17 | 65.4% | 200 | 47,915 |
| 31 | Causal Discovery and Dynamical Systems | **12** | 10 | 83.3% | 2 | 537 |
| 32 | Agent Failure Attribution and Repair | **7** | 3 | 42.9% | 50 | 311 |
| 33 | Multi-Agent Communication and Debate Analysis | **7** | 3 | 42.9% | 25 | 555 |

</details>

<details>
<summary><b>▶ Filter: Low-Compute Friendly Areas (Combined Median ≤ 25 GPU-hours · 16 Areas)</b></summary>

<br/>

| Research Area | Surveyed | GPU Known | Raw Median (h) | **A100-eq Median (h)** | A100-eq Mean (h) | Total Raw GPU-h |
|---|---:|---:|---:|---:|---:|---:|
| Causal Discovery and Dynamical Systems | 12 | 9 | 2 | **1** | 26 | 537 |
| Efficient Inference | 309 | 201 | 8 | **9** | 223 | 39,453 |
| Interpretability: Probing, Steering and Intervention | 79 | 52 | 10 | **16** | 313 | 21,654 |
| Multi-Agent System Design and Orchestration | 36 | 24 | 10 | **13** | 589 | 17,090 |
| Probabilistic Methods and Uncertainty | 33 | 19 | 10 | **9** | 34 | 3,450 |
| Safety, Security, Privacy and Fairness | 126 | 77 | 12 | **12** | 115 | 9,329 |
| Graph Learning and Geometric Deep Learning | 34 | 21 | 13 | **9** | 29 | 1,144 |
| Other Applications | 102 | 55 | 14 | **13** | 818 | 22,098 |
| Reinforcement Learning (non-LLM) | 100 | 60 | 15 | **13** | 100 | 9,758 |
| Learning Theory and Optimization | 49 | 24 | 15 | **16** | 151 | 6,599 |
| LLM Fine-Tuning and Adaptation | 124 | 74 | 16 | **16** | 428 | 30,827 |
| Time Series and Spatio-Temporal Learning | 44 | 30 | 18 | **26** | 494 | 11,108 |
| Continual Learning and Knowledge Distillation | 49 | 28 | 20 | **23** | 534 | 9,287 |
| Preference Optimization and Unlearning | 90 | 49 | 21 | **34** | 218 | 13,237 |
| Multi-Agent Communication and Debate Analysis | 7 | 5 | 25 | **25** | 89 | 555 |

</details>

---

## Key Findings

1. **Top 3 Areas Consume >70% of Total Compute**: Across all 3,803 papers, single-run compute sums to **5,030,890 GPU-hours**. `Diffusion and Visual Generative Models` (1.67M h, 33.2%), `LLM Pretraining, Architecture and Scaling` (1.12M h, 22.2%), and `Multimodal and Embodied Models` (767k h, 15.2%) account for **70.6%** of the total; the top 5 reach **83.6%**.
2. **Extreme Heavy Tails (15–25× Skew)**: A handful of 100k+ GPU-hour runs push means far above typical papers (`LLM Pretraining` mean 5,507 h vs. median 300 h = **18.4×**; `Diffusion` mean 3,853 h vs. median 200 h = **19.3×**; `AI for Science` mean 1,254 h vs. median 51 h = **24.6×**). Use **medians** for realistic reproducibility budgets.
3. **Highest-Median Tier Sits at 250–300 GPU-Hours**: `LLM Pretraining, Architecture and Scaling` (300 h), `Agent Reinforcement Learning` (300 h), and `Harness Learning and Harness–Model Co-Evolution` (300 h) tie at the top, followed by `Multi-Agent / Multi-Role RL` (292 h) and `RL for Reasoning` (249 h).
4. **High-Volume, Low-Compute Niches Remain Vibrant**: 16 of 33 areas have a combined median **≤ 25 GPU-hours** — notably `Efficient Inference` (309 papers, 8 h), `Safety, Security, Privacy and Fairness` (126 papers, 12 h), and `LLM Fine-Tuning and Adaptation` (124 papers, 16 h).
5. **On-Policy Distillation as a Mid-Compute RL Alternative**: `On-Policy Distillation` (184 papers) sits at a combined median of **94 raw h (170 A100-eq h)** — well below `Agent RL` (634 A100-eq h), `Multi-Agent RL` (808 A100-eq h), and `RL for Reasoning` (634 A100-eq h).
6. **A100-Equivalent Normalization Exposes a 2.5–3.2× Hardware Gap**: 2,346 of 3,803 papers (61.7%) state their GPU model. Normalizing by dense BF16 peak throughput relative to A100 (312 TFLOPS) shows H100/H200/B200-heavy areas jumping sharply: `Harness Co-Evolution` (`300 → 951` A100-eq h, `3.17×`), `LLM Pretraining` (`300 → 900` h, `3.0×`), and `Multi-Agent RL` (`292 → 808` h, `2.77×`).

---

## Counting Rules & Coverage

<details>
<summary><b>▶ Click to expand full counting rules and methodology</b></summary>

<br/>

- **Metric:** GPU-hours for one full run of the paper's main method, on local GPUs (training plus any inference the method needs). API calls and dollar costs are never counted.
- **CPU-only / API-only** papers use no GPU and count as 0.
- **est.** means derived from reported hardware × wall-clock (or step time × steps), not stated directly by the authors.
- **≥** means a lower bound covering the main training stage, and **≤** an upper bound stated by the authors. Both are included at their stated value.
- When the main method is run at several scales or settings, the mean is used and the range is noted.
- **[ … ]** means not included in the statistics: nothing reported, only a partial stage (e.g. final stage only, screening only), only a whole-study total, or not confirmed to be API-only.
- **Estimates:** papers without a usable figure get an estimate, shown as "estimate ≈N" in their bracket note and counted only in the Estimated and Combined columns. In order of preference, an estimate scales a partial or whole-study figure to one run, multiplies the stated hardware by a typical duration for that kind of run, or uses comparable papers in the same area that report a figure. API-only or CPU-only methods are estimated as 0. Treat single estimates as rough (often within a factor of 2–3); the Combined columns use all surveyed papers.
- **GPU-hour:** one accelerator of the type the paper used, running for one hour. The raw columns mix hardware types as reported.
- **A100-equivalent (A100-eq):** each value is multiplied by the GPU's dense BF16 peak throughput relative to an A100 (312 TFLOPS). The GPU type comes from the paper's own figures where stated. For papers with no stated type (about 38%, mostly estimates), the area's median conversion factor is used. "GPU Type Known" counts the papers with a stated type (or a value of 0). Mixed-hardware runs use the average factor.
- **Conversion factors (× A100):** RTX 3090 0.23 · L20 0.38 · L4 0.39 · V100 / A10 0.4 · RTX 8000 0.42 · H20 0.47 · A40 0.48 · A6000 0.5 · RTX 4090 / A30 0.53 · L40 / RTX 6000 Ada / MI210 0.58 · RTX 5090 0.67 · TPU v5e 0.63 · TPU v4 0.88 · A100 / A800 / Ascend 910B 1.0 · L40S 1.16 · MI250 1.23 · TPU v5p 1.47 · RTX PRO 6000 1.6 · TPU v6e 2.95 · H100 / H800 / H200 / GH200 3.17 · MI300X 4.19 · B200 / GB200 / B300 / GB300 7.2. Real speedups are usually smaller than peak ratios (H100 ≈ 2–3× A100 in practice), and memory-bound work such as LLM inference and RL rollouts runs closer to parity, so H20 in particular is undervalued for rollout-heavy runs. Treat A100-eq figures as approximate.
- **Paper coverage:** every non-withdrawn ICLR 2027 (33,171) and NeurIPS 2026 (9,085) listing on acceptodds.com was scanned. A paper is included when its reviews or author responses mention GPU time; papers that never discuss their compute (about 90% of submissions) are not listed. AAAI 2027 papers come from arXiv papers marked "AAAI 2027" whose full text states GPU time; the official AAAI list was not yet available. The original 17 areas come from the first screening; areas 18–33 were added for the full sweep.
- **Large values:** areas that include large pretraining or video-model runs (up to several hundred thousand GPU-hours) have means far above their medians. The medians are the better guide to a typical paper.
- **Consistency:** the first 480 papers were checked one by one; the later ~3,300 were classified and extracted in batches by the same rules, with spot checks of doubtful and very large values. Treat individual values in the later batches as somewhat less certain.

</details>

---

## Full Datasets

| File | Description |
|---|---|
| [`index.html`](./index.html) | Bilingual (`中文 / EN`) interactive explorer hosted on [GitHub Pages](https://x89zhang.github.io/GPU-hours-atlas/) |
| [`AI-Compute-2026-2027-en-full.md`](./AI-Compute-2026-2027-en-full.md) | Complete English dataset (33 areas, 3,803 papers, 3,824 links) |
| [`AI-Compute-2026-2027-zh-full.md`](./AI-Compute-2026-2027-zh-full.md) | Complete Chinese translation with `总卡时（实测+估算）` column |
