# GPU-Hours Atlas (2026–2027)

[![Interactive Explorer](https://img.shields.io/badge/Live_Demo-GPU--Hours_Atlas-2563eb?style=for-the-badge)](https://<YOUR_USERNAME>.github.io/GPU-hours-atlas/)
[![Papers](https://img.shields.io/badge/Papers-3%2C803-059669?style=for-the-badge)](#)
[![Research Areas](https://img.shields.io/badge/Research_Areas-33-7c3aed?style=for-the-badge)](#)

A large-scale empirical survey of single-run GPU compute requirements across **33 AI research areas** and **3,803 papers** from **NeurIPS 2026**, **ICLR 2027 (under review)**, and **AAAI 2027** — accompanied by a zero-dependency, bilingual (English / 中文) interactive web explorer.

> **中文简介**：本仓库汇总了 NeurIPS 2026、ICLR 2027（在审）与 AAAI 2027 共 **33 个研究方向、3,803 篇论文**的单次完整运行本地 GPU 卡时统计（含 2,179 篇实测/可算纳入 + 1,624 篇未报告论文估算，总计约 **503 万卡时**），并提供中英文一键切换的交互式网页可视化工具。

---

## Interactive Explorer Features

Open **[`index.html`](./index.html)** directly in any browser (or visit the GitHub Pages link above):

- **Bilingual Toggle (`中文 / EN`)**: Instant switching for all UI labels, charts, insights, counting rules, and all 3,803 paper compute notes.
- **Sortable Summary Table**: All 33 research areas across 14 columns (Overview · Measured · Estimated · Combined + Total GPU-hours), sortable ascending/descending by any column.
- **Fast Paper Explorer**: Search, filter (by area, venue, or measured/estimated status), and sort all 3,803 papers with built-in pagination and direct links to papers, code, and OpenReview discussions.
- **Dedicated Analysis & Charts Tab** (powered by ECharts):
  - **Bubble Scatter Plot**: Paper volume vs. combined median GPU-hours (log scale), sized by total compute — click any bubble to inspect its papers.
  - **Per-Paper Distribution Histogram**: Stacked counts of measured vs. estimated papers across `<1 h` to `>10k h` buckets.
  - **33-Area Deep Comparison**: Toggle between *Combined Median vs. Mean* (heavy-tail skew), *Measured vs. Estimated Median*, and *Total GPU-Hours*.

---

## Key Findings

1. **Top 3 Areas Consume >70% of Total Compute**: Across all 3,803 papers, single-run compute totals **5,030,886 GPU-hours**. `Diffusion and Visual Generative Models` (1.67M h, 33.2%), `LLM Pretraining, Architecture and Scaling` (1.12M h, 22.2%), and `Multimodal and Embodied Models` (767k h, 15.2%) account for **70.6%** of total compute.
2. **Extreme Heavy Tails (15–25× Skew)**: A handful of 100k+ GPU-hour runs pull means far above typical papers — e.g. `LLM Pretraining` combined mean `5,507 h` vs. median `300 h` (`18.4×`); `Diffusion` mean `3,853 h` vs. median `200 h` (`19.3×`). Always rely on **medians** when budgeting reproducibility.
3. **Highest-Median Tier Sits at 250–300 GPU-Hours**: `LLM Pretraining, Architecture and Scaling` (300 h), `Agent Reinforcement Learning` (300 h), and `Harness Learning and Harness–Model Co-Evolution` (300 h) tie at the top, followed by `Multi-Agent / Multi-Role RL` (292 h) and `RL for Reasoning` (249 h).
4. **Vibrant Low-Compute Research Niches**: 16 of 33 areas have a combined median **≤ 25 GPU-hours** — notably `Efficient Inference` (309 papers, median 8 h), `Safety, Security, Privacy and Fairness` (126 papers, 12 h), and `LLM Fine-Tuning and Adaptation` (124 papers, 16 h).
5. **On-Policy Distillation as a Mid-Compute RL Alternative**: `On-Policy Distillation` (184 papers) has a combined median of **94 GPU-hours** — roughly one-third of `Agent RL` (300 h) and `Multi-Agent RL` (292 h).

---

## Repository Contents

| File | Description |
|---|---|
| [`index.html`](./index.html) | Self-contained bilingual interactive explorer (GitHub Pages entry point) |
| [`AI-Compute-2026-2027-en-full.md`](./AI-Compute-2026-2027-en-full.md) | Full English dataset (33 areas, 3,803 papers, counting rules) |
| [`AI-Compute-2026-2027-zh-full.md`](./AI-Compute-2026-2027-zh-full.md) | Full Chinese translation with `Total GPU-hours (Measured + Estimated)` column |

---

## Deploying to GitHub Pages

1. Push this directory to a public GitHub repository (replace `<YOUR_USERNAME>` in the badge link at the top of `README.md`).
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, then click **Save**.
4. Your interactive dashboard will be live within ~1 minute at `https://<YOUR_USERNAME>.github.io/GPU-hours-atlas/`.
