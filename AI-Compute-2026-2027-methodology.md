# Methodology: GPU Compute of NeurIPS 2026, ICLR 2027 and AAAI 2027 Papers

This document explains how the table in `AI-Compute-2026-2027-en.md` was built: what was counted, where the numbers come from, how missing numbers were estimated, how different GPUs were made comparable, and how far the results can be trusted.

Status as of 2026-12-19: 3,803 papers in 33 research areas. 1,550 have an exact figure (GPU-hours and GPU type both reported); 2,253 have an estimated figure.

---

## 1. What is measured

**Unit of measurement.** For each paper, the GPU-hours for **one full run of the paper's main proposed method**: the complete training pipeline (all stages, e.g. SFT → RL), plus any GPU inference the method itself needs (rollouts, data generation by a local model, a local judge). For papers that train nothing (analysis, probing, benchmarks), it is the full main experiment.

**What is not counted:**
- **API calls and dollar costs** (OpenAI, Anthropic, Gemini, etc.). A method that runs entirely through APIs counts as 0 GPU-hours; a CPU-only method also counts as 0.
- **Baselines and ablations.** Only the proposed method is counted.
- **Whole-study totals** (method + baselines + ablations + all seeds), unless the study itself is the paper's contribution (e.g. a benchmark whose construction is the work).

**Raw GPU-hours vs. A100-equivalent.**
- *Raw GPU-hours* = one accelerator of whatever type the paper used, running for one hour. These are shown per paper in section 2 of the table.
- *A100-equivalent GPU-hours* = raw GPU-hours × the GPU's dense BF16 peak throughput relative to an NVIDIA A100 (312 TFLOPS). Section 1 of the table reports only A100-equivalent statistics, because averaging raw hours across RTX 3090s and B200s is meaningless. See section 6.

---

## 2. Data sources

| Venue | Source | Coverage |
|---|---|---|
| ICLR 2027 (under review) | acceptodds.com API: listings, reviews and author responses | all 33,171 non-withdrawn submissions scanned |
| NeurIPS 2026 | acceptodds.com API (same) | all 9,085 listings scanned |
| AAAI 2027 | arXiv papers whose comment field says "AAAI 2027" (815 found); full text from arxiv.org/html | 724 topic-relevant papers scanned; the official AAAI list was not yet published |

- **acceptodds.com endpoints used:** `/api/v1/listings` (search and paging by venue), `/api/v1/listings/{id}/reviews` (public reviews and author responses). The full paper text on acceptodds requires a login and was not used.
- **Not used:** openreview.net blocks automated access with a browser challenge, so OpenReview PDFs were not read. The reviews mirrored on acceptodds include the author rebuttals, which are where most compute figures appear.
- **Withdrawn and desk-rejected submissions** (9,258) were excluded.

---

## 3. Pipeline

The table was built in five passes.

### Pass 1 — Verify and fill the original screening (94 papers)
The starting point was a hand screening of 94 papers in 26 areas, 46 of which had a GPU-hour figure. Six research agents (Claude subagents, each covering a group of areas) reread each paper's page, arXiv version, OpenReview discussion and GitHub repository. They recorded:
- the paper's topic
- its compute type: CPU-only, API-only, GPU inference or GPU training
- the GPU-hours for one main run, with a verbatim evidence quote and a confidence level

Outcome:
- **Figures:** 71 of the 94 papers ended up with a usable figure. About 15 existing figures were corrected, for example a whole-study total that had been recorded as a single run.
- **Areas:** the 26 areas were regrouped into 17 of more even size.

### Pass 2 — Topic search (ICLR 2027 / NeurIPS 2026 / AAAI 2027)
1. **Search.** For each of the 17 areas, 3–6 keyword queries were run against the acceptodds search, keeping the top 60 results per query. This gave 3,408 candidate papers, not counting those already in the table.
2. **Fetch and filter.** Each candidate's reviews and author responses were fetched, and passages mentioning GPU time were extracted with a regular-expression filter (see below). 367 papers had such passages.
3. **AAAI.** The arXiv API was queried for `co:"AAAI 2027"`. Papers matching a topic keyword had their full text scanned with the same filter, and 69 had GPU-time passages.
4. **Extraction.** Agents read the passages in batches of about 60 papers, assigned each paper to an area, and extracted the figure using the rules in section 4. They fetched the full discussion when a passage was cut off at the key number.

**Passage filter.** A passage was kept if it matched either:
- an explicit compute phrase: `GPU-hours`, `GPU hours`, `GPU-days`, `GPU-h`, `node-hours`, `TPU hours`
- a GPU model name (H100, A100, H200, H800, A800, B200, H20, L40S, A6000, RTX 4090, V100, TPU, …) within 200 characters of a duration such as "36 hours" or "3 days"

### Pass 3 — Estimates for papers without a usable figure
Every paper without a usable figure got an estimate of its raw GPU-hours, using the best available tier:

| Tier | Method | Example |
|---|---|---|
| T0 | API-only or CPU-only → 0 | harness search driven by a hosted LLM |
| T1 | Scale a partial figure to one full run | 12.4 GPU-h at update 95 of 150 → ~20; whole study ÷ number of runs; per-step cost × steps |
| T2 | Stated hardware × a typical duration for that kind of run | 8×A100, typical 7B GRPO run ~48 h → ~380 |
| T3 | Analogy to comparable papers in the same area (same method type and model size) that report a figure | an agentic GRPO paper on a 7B model → typical of similar reported runs |

Estimates are rounded to 2 significant figures. Most T3 estimates are low confidence.

### Pass 4 — Full sweep of ICLR 2027 and NeurIPS 2026
1. All 51,514 listings were downloaded; after removing withdrawn and desk-rejected papers, 42,256 remained.
2. The reviews of the 39,409 papers not already scanned were fetched (with a plain client name, 4 parallel requests) and run through the same passage filter. 3,331 had GPU-time passages (2,420 with an explicit GPU-hour phrase).
3. The areas were extended from 17 to 33 so that every paper fits one (section 5). The 50 papers previously dropped as out of scope were reclassified into the new areas.
4. **Agent pass.** 35 agents each handled one batch of up to 100 papers, doing classification, extraction and (for papers without a usable figure) estimation in a single pass, under the same rules.
5. **Merge and duplicates.**
   - The 58 papers that were already in the table were dropped from the sweep results.
   - For 5 of them, the sweep had found a reported figure where the table only had an estimate. On inspection, each of those was the same partial number that the careful first pass had excluded, so the table's version was kept.

### Pass 5 — GPU types and A100-equivalent conversion
See section 6.

---

## 4. Rules for a reported figure

- **N GPUs × time** given → multiply, marked "est." in the table.
- **Lower bound** ("at least 8 H100 for 18 h") covering the main training stage → included, marked ≥.
- **Upper bound** stated by the authors ("under 40 GPU-hours") → included, marked ≤.
- **Several settings or model sizes** of the main method → the mean is used and the range is noted.
- **Reviewer-quoted figures** count if the authors do not dispute them.
- **Excluded (moved to the estimate tiers):**
  - figures covering only part of the pipeline (final stage, screening step, inference only when the method trains)
  - per-step or per-sample timings with no total
  - baseline-only figures
  - whole-study totals
  - ambiguous wording, e.g. "64 GPUs for 680 hours" (wall-clock or GPU-hours?)
- **Never derived from model size alone.** The one exception is a T3 estimate, which is labelled as such.

**Manual corrections made by the coordinator:**
- **CM2:** excluded as ambiguous.
- **SAERL:** excluded, because its figure combines two model sizes and a one-time SAE stage.
- **CPI/CIF:** excluded; it is unclear whether the figures are per seed or summed.
- **BridgeAlign:** limited to its measured ≥2,400 data-synthesis figure.
- **ForeAct:** moved to On-Policy Distillation, since it fine-tunes on teacher outputs rather than doing RL.
- **SoftRBC:** excluded, because its figure is per checkpoint.
- **PROPEL:** promoted from an estimate to a reported figure (≈348, the authors' end-to-end figure for the full run).

---

## 5. Research areas

Each paper is assigned to exactly one area. The method's core technique decides the area over its application domain, except for AI for Science and Medicine, where the domain decides.

**Areas 1–17 (from the original screening, regrouped in Pass 1):**
1. Benchmarking and Evaluation Methodology: benchmarks, datasets, leaderboards, evaluation methods, LLM-as-judge
2. Causal Discovery and Dynamical Systems
3. Interpretability: Probing, Steering and Intervention: probes, steering vectors, SAEs, activation/neuron/head interventions
4. Efficient Inference: KV cache, speculative decoding, serving, quantization, pruning, sparsity
5. Agent Failure Attribution and Repair
6. Multi-Agent Communication and Debate Analysis
7. Agent Self-Evolution and Search (frozen LLMs): harness, prompt, skill or code evolution with model weights unchanged
8. Multi-Agent System Design and Orchestration
9. Harness Learning and Harness–Model Co-Evolution: training weights to write or improve harnesses
10. Agent Reinforcement Learning: RL of a single LLM agent in multi-turn, tool, web, search, SWE or embodied-text environments
11. Multi-Agent / Multi-Role Reinforcement Learning
12. Preference Optimization and Unlearning: DPO family, reward modelling/RLHF, alignment fine-tuning, unlearning
13. On-Policy Distillation: on-policy and self-distillation of LLMs, LLM knowledge distillation
14. Reinforcement Learning for Reasoning: RLVR/GRPO for math, code and logic (non-agentic)
15. Multimodal and Embodied Models: MLLMs/VLMs, speech LLMs, VLA and robot policies with language, embodied world models
16. Diffusion and Visual Generative Models: image/video diffusion and flow models, tokenizers, few-step distillation, diffusion RL
17. Continual Learning and Knowledge Distillation (non-LLM)

**Areas 18–33 (added for the full sweep):**
18. LLM Pretraining, Architecture and Scaling, including diffusion language models
19. LLM Fine-Tuning and Adaptation
20. Reasoning and Test-Time Methods (non-RL)
21. Retrieval, RAG and LLM Applications
22. Safety, Security, Privacy and Fairness, including federated learning
23. Computer Vision and 3D
24. Representation and Self-Supervised Learning
25. Reinforcement Learning (non-LLM)
26. Robot Learning and Autonomous Driving (no language conditioning)
27. AI for Science and Medicine
28. Time Series and Spatio-Temporal Learning
29. Graph Learning and Geometric Deep Learning
30. Learning Theory and Optimization
31. Probabilistic Methods and Uncertainty
32. Audio, Speech and Music (no LLM backbone)
33. Other Applications

---

## 6. GPU types and A100-equivalent conversion

### 6.1 Detecting the GPU type
Each paper's GPU type was detected by pattern-matching GPU model names. Sources were checked in priority order, and the first one that names a GPU wins:
1. the paper's display note in the table, e.g. "(24,576 est., 64×H100 × 16 days)"
2. the extraction note and estimate basis
3. the verbatim evidence quote
4. the GPU-type column of the Pass 1 research notes
5. the review passages; here the most frequently named GPU is taken, because passages can also mention other papers' hardware

A run on mixed hardware is labelled with all its types ("H100 + A100"), and its conversion factor is their average. The type was found for 2,310 papers; 36 use no GPU.

### 6.2 Estimating the GPU type when none is stated
For the 1,457 papers with no stated type, the type is estimated from comparable papers:
1. Take the papers in the **same area** that have a stated type and a raw GPU-hour count **within 3× either way**. If there are at least 3, use their most common GPU.
2. Otherwise use the area's most common GPU.

This is shown in the table as "GPU: not stated, est. H100". The estimate is a statistical stand-in meant to make the area statistics fair; it does not claim which GPU a particular paper used.

### 6.3 Conversion factors (dense BF16 peak, relative to A100 = 312 TFLOPS)

| GPU | Factor | GPU | Factor |
|---|---:|---|---:|
| RTX 3090 | 0.23 | A100 / A800 | 1.0 |
| L20 | 0.38 | Ascend 910B | 1.0 (approx.) |
| L4 | 0.39 | L40S | 1.16 |
| V100, A10 | 0.4 | MI250 | 1.23 |
| RTX 8000 | 0.42 | TPU v5p | 1.47 |
| H20 | 0.47 | RTX PRO 6000 (Blackwell) | 1.6 (approx.) |
| A40 | 0.48 | TPU v6e | 2.95 |
| A6000 | 0.5 | H100 / H800 / H200 / GH200 | 3.17 |
| RTX 4090, A30 | 0.53 | MI300X | 4.19 |
| L40, RTX 6000 Ada, MI210 | 0.58 | B200 / GB200 / B300 / GB300 | 7.2 |
| TPU v5e | 0.63 | | |
| RTX 5090 | 0.67 | | |
| TPU v4 | 0.88 | | |

### 6.4 Exact vs. estimated in the statistics
- **Exact (Included columns):** the paper reports its GPU-hours *and* its GPU type, or uses no GPU.
- **Estimated:** the GPU-hours are estimated (section 3, Pass 3), *or* the hours are reported but the GPU type is estimated. In that second case the reported raw hours are kept unchanged; only the conversion is uncertain.
- **Combined:** all papers in the area.

---

## 7. Quality control

- **Pass 1 papers (94):** each checked individually against the paper, the rebuttal or the code logs, with verbatim evidence quotes.
- **Batch papers (~3,700):** spot checks of every value the agents flagged as shaky, every value of 10,000 GPU-hours or more, and every figure the coordinator judged ambiguous. The checks reread the original review threads.
- **Parser checks:** every paper entry in the table parses to exactly one reported or estimated value, and the counts in section 1 match the paper list in section 2 (3,803 entries).
- **Duplicate checks:** papers found by more than one pass appear once. Arxiv version suffixes are ignored when matching.

---

## 8. Limitations

1. **Coverage is biased towards papers that discuss compute.** Only about 9% of submissions mention GPU time in their reviews or responses, and these lean towards papers whose compute a reviewer questioned, which tend to be heavier. Papers that never discuss compute are absent.
2. **Search scope.** Compute stated only in a PDF appendix and never discussed in the reviews is missed for ICLR and NeurIPS, because the acceptodds full text needs a login and OpenReview blocks automated access. For AAAI, only papers on arXiv marked "AAAI 2027" are covered.
3. **Agent extraction.** About 3,700 papers were classified and extracted by LLM agents in batches. The agents followed fixed rules but were somewhat more lenient about partial figures than the careful first pass. Individual values from the batches are less certain than the Pass 1 values.
4. **Ambiguous definitions of "one run".** Benchmark, model-zoo and scaling-law papers where the study itself is the contribution (e.g. ToolForm, LR-EPB, MultiSTEVE-1s) were counted at their study cost. A stricter reading would exclude them.
5. **Estimates are rough.** T3 estimates (analogy) can be off by a factor of 2–3 or more. Estimated GPU types are statistical guesses.
6. **Peak-throughput conversion.**
   - Real speedups are smaller than peak ratios: an H100 is typically 2–3× an A100 in practice, not the full 3.17×.
   - Memory-bound work (LLM inference, RL rollouts) runs closer to parity, so H20 in particular is undervalued.
   - A few accelerator-hour figures (TPU, Ascend) and figures converted from rental cost at the authors' stated price per GPU-hour are included.
7. **Heavy tails.** A handful of foundation-scale runs (100,000–390,000 GPU-hours) dominate the means in Diffusion, Multimodal, LLM Pretraining and Benchmarking. Use the medians for a typical paper.
8. **ICLR 2027 papers are still under review.** Some will be rejected, and author responses may change before the final version.
9. **GPU-type detection can pick up the wrong hardware.** A paper's note may mention hardware used for a different part of the work. For example, Auto-Dreamer's evaluation GPU (GH200) appears in its type even though evaluation is not counted.

---

## 9. Reproducing or updating the table

Repeating the process for a new snapshot:
1. Download the listings: `GET https://acceptodds.com/api/v1/listings?kind=<venue>&limit=200` and follow `nextCursor`. Drop papers whose `venueStatus` is withdrawn or desk_rejected.
2. For each paper, `GET /api/v1/listings/{slug}/reviews` and apply the passage filter from section 3, Pass 2.
3. For AAAI, query `https://export.arxiv.org/api/query?search_query=co:"AAAI 2027"`, then scan `https://arxiv.org/html/<id>`.
4. Classify papers, extract figures and estimate missing ones following sections 4 and 5 and the tiers in section 3, Pass 3.
5. Detect or estimate GPU types and convert them with the factors in section 6.
6. Compute the per-area statistics for exact, estimated and combined papers: range, mean and median.

Send requests with a plain client name, keep requests modest (a few in parallel), and do not include personal data. The site rejects the default Python user agent.
