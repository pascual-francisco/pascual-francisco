![Francisco Pascual Portfolio Overview](assets/portfolio-overview.png)

# Francisco Pascual

**Medical Device Quality & Validation (10+ yrs FDA/ISO) | Applied AI, RAG, Computer Vision & AI Evaluation | Python, PyTorch, PostgreSQL/pgvector | M.S. Candidate in Data Science & AI**

I bring 10+ years of manufacturing, MES/PLM, and process validation experience in FDA- and ISO-regulated medical device environments to building and validating Applied AI systems. My portfolio focuses on combining real AI engineering with regulated-industry discipline: projects are validated with formal IQ/OQ/PQ, pre-registered statistical tests and audit-ready evidence.

> All portfolio projects use **100% synthetic data** and contain zero proprietary or employer information. Source repositories remain private; technical walkthroughs are available on request.

---

## Selected Case Studies

### 1. CV-01 (Released `v1.0.0`): End-to-End Validated Computer Vision Study
Self-directed computer vision study on 600 synthetic syringe-barrel grayscale images (`360` train / `120` validation / `120` held-out test), validated with formal IQ/OQ/PQ, pre-registered statistical tests and audit-ready evidence (citing IEC 62304, GAMP 5, and FDA CSA strictly as educational guidance).

- **Formal IQ (`5/5 PASS`) & OQ Parts A & B (`101/101 PASS`):** Python `3.13.5`, zero data leakage checks, CPU & parameter budgets, and automated secret scans.
- **Formal PQ (`7/7 PASS`; test set held out and evaluated once):**
  - **Classical Baseline** (Sobel + LBP + Logistic Regression, `172` params): **98.9% defect recall (`89/90`)**, **0.0% false rejects (`0/30`)**, **86.7% 4-class accuracy**, `3.91 ms` median CPU latency.
  - **Small CPU CNN** (3 conv blocks, `24,036` params): **96.7% defect recall (`87/90`)**, **0.0% false rejects (`0/30`)**, **95.8% 4-class accuracy**, `3.37 ms` median CPU latency.
  - **Primary Comparison (exact McNemar, `alpha = 0.05`):** `b = 1, c = 3, p = 0.625` -> **"No difference demonstrated"** on binary defect detection, while the CNN clearly led 4-class defect classification (`5` total errors vs. `16`).
  - **Reproducibility & Governance:** `0/120` prediction diffs on repeat runs, `100%` error categorization, all 5 deviations closed, and 15 risk controls verified.

![CV-01 v1.0.0 Executive Overview](assets/cv-lab-v1-0-0-overview.png)

---

### 2. Bilingual SOP Assistant (ES/EN): Retrieval, Reranking, Formal Validation & Stage 5 CAPA
A bilingual manufacturing SOP retrieval system designed for regulated environments where citing an outdated revision or hallucinating an answer is unacceptable.

- **Architecture:** PostgreSQL + `pgvector`, with revision control and a full audit trail.
- **Stage 4 Formal Validation (Baseline):** Deterministic pipeline (multilingual embeddings + cross-encoder reranker + confidence gate, with code-side citation) evaluated on an independent 200-question held-out set + 12 superseded-revision tests: **99.2% `hit@1` (`119/120`)**, **100% citation precision (`111/111`)**, **0/12** superseded Rev. A citations, **100%** abstention on out-of-domain and same-domain traps (`52/52`), and a documented deviation for failed abstention on close-match but unanswerable questions (`16/28`), without post-hoc threshold tuning.
- **Stage 5 CAPA (Completed, `63/63` pytest PASS):** Final pipeline: multilingual embeddings + cross-encoder reranker + confidence gate + local NLI answerability verifier (no external API), with development-only bilingual score calibration (`64` questions), evaluated in a single paired run on a fresh leakage-checked 200-question held-out set:
  - **Paired Exact McNemar (`n = 200`):** overall accuracy improved from **`164/200` (82.0%) to `181/200` (90.5%)** (`+17`, **`p = 0.0033`**) and correct answerable citations from **`91/120` to `107/120`** (`+16`, **`p = 0.0025`**), with **0 significant regressions**.
  - **Key Stage 5 metrics:** **99.1% citation precision (`107/108`)**, **92.5% trap abstention (`74/80`, including `40/40 = 100%` in Spanish)**, false abstentions cut by more than half (`28/120 -> 12/120`), **0/12** obsolete Rev. A citations, and **12/12** exact determinism, while honestly documenting the residual 95% Wilson CI gap (`84.59%` vs. `85%` lower bound) in the original deviation.

| Retrieval Improvement (Embeddings vs Embeddings + Reranker) | Confidence Gate Confusion Matrix |
|---|---|
| ![hit@1 by language pair](assets/rerank_vs_embeddings_by_pair.png) | ![Gate confusion matrix](assets/gate_confusion.png) |

---

### 3. AI Validation Harness (Released `v0.1.0`): Reusable GxP/SaMD AI Validation & Drift Monitoring
A reusable Python toolkit for AI validation, subgroup metrics and drift monitoring in GxP/SaMD contexts, validated with formal IQ/OQ/PQ, pre-registered statistical tests and audit-ready evidence.

- **Status:** **Validated & Released `v0.1.0`**; deviations resolved and CAPA closed.
- **Runtime:** Python `3.13.5`, zero third-party runtime dependencies (`dependencies = []`).
- **Requirements & tests:** **21/21** requirements verified; **61/61** `pytest` tests passing.
- **Full validation lifecycle:**
  - **TMV:** `49/49 PASS`.
  - **IQ:** `29/29 PASS`.
  - **OQ:** first OQ failed (2 deviations); root cause fixed through CAPA; re-run passed `22/22` cases (`111/111` sub-checks), 0 deviations.
  - **PQ:** `4/4` cases (`42/42` sub-checks) `PASS`, 0 deviations.
  - **Release:** validation report approved; CAPA effectiveness confirmed by the repeated OQ and PQ, and the CAPA closed.
- **Data & guidance:** 100% synthetic/fictional data only. Regulatory standards (GAMP 5, FDA CSA, IEC 62304, ISO 14971, FDA GMLP/PCCP, NIST AI RMF) are cited strictly as educational/engineering guidance, never as formal compliance or certification.

---

### 4. AI Lab: Hypothesis-Driven RAG Experiments
Controlled R&D experiments run alongside my M.S. in Data Science & AI (2025-2027). Each experiment uses a written hypothesis, a pre-registered prediction, one variable changed at a time, and statistical significance testing.

- **Key finding:** Language-separated indexing outperformed a mixed bilingual index (`0.655` vs `0.525` `hit@1`, McNemar `p = 0.0001`).

---

## Core Toolkit

- **AI & Data:** Python, PyTorch, Computer Vision (CNNs, Classical CV), Information Retrieval, RAG, Cross-Encoder Rerankers & Local NLI Verifiers, PostgreSQL/`pgvector`, SQL, scikit-learn, Hugging Face, Git, GitHub Actions CI, `pytest`
- **Quality & Validation:** IQ/OQ/PQ, Test Method Validation (TMV), Statistical Hypothesis Testing (Exact McNemar, Wilson & Newcombe CIs), DOE, Root Cause Analysis, CAPA, FMEA, Requirements Traceability, Change Control, MES & PLM

---

## Connect

- **LinkedIn:** [linkedin.com/in/francisco-pascual-ai](https://www.linkedin.com/in/francisco-pascual-ai)
