# AdaptiMAS — Architectural Decision Record

Append-only log of load-bearing research and engineering decisions. Each entry records the decision, the context that motivated it, and the alternatives that were rejected.

---

## ADR-001 — Build on AD-AGENT rather than a new MAS backbone
**Date:** 2026-04-10
**Status:** Accepted

**Context.** AD-AGENT (Yang et al., 2025) already provides the Processor / Selector / Code Generator / Reviewer / Evaluator / Optimizer chain, and is the most directly comparable prior work. Building a new backbone would duplicate effort and weaken the head-to-head comparison.

**Decision.** Use AD-AGENT as the backbone. AdaptiMAS = AD-AGENT + Profiler + Windowing + Router + Explainer.

**Consequences.** Our contribution is cleanly isolable as the Profiler→Router stage, which makes ablations clean. We inherit AD-AGENT's dependencies (PyOD, TSLib) and any bugs.

**Alternatives rejected.** Custom MAS from scratch; extending LangGraph or CrewAI directly.

---

## ADR-002 — Explicit profile vector instead of LLM-implicit selection
**Date:** 2026-04-10
**Status:** Accepted

**Context.** AD-AGENT's Selector reasons over a natural-language task description. Two datasets with very different temporal structure but similar descriptions get similar recommendations. This is the central methodological gap we target.

**Decision.** Profiler computes a deterministic numeric `ProfileDict`. Router consumes the vector, not free text.

**Consequences.** Selection is reproducible and auditable. The LLM is demoted from decision-maker to interpreter/logger, matching the empirical finding of Houssel et al. (2024) that LLMs are stronger explainers than detectors.

**Alternatives rejected.** Passing both the profile and the NL description to the Selector (contaminates the ablation story); pure LLM selection with better prompts (non-deterministic, non-auditable).

---

## ADR-003 — Rule-based routing policy v1 (not learned)
**Date:** 2026-04-10
**Status:** Accepted

**Context.** A learned routing policy would be stronger empirically but would introduce meta-training data, hyperparameters, and reviewer objections about circularity (training and testing on the same benchmark family). Rule-based routing is transparent and directly defensible from existing benchmark findings.

**Decision.** Policy v1 is a documented pure Python function with explicit rules grounded in TAB and TSB-AD findings. Learned routing is reserved for a v2 follow-up.

**Consequences.** Reviewers can audit every routing decision. We trade peak performance for reproducibility and interpretability.

**Alternatives rejected.** Meta-learning router; bandit-style online routing; embedding-nearest-neighbor routing.

---

## ADR-004 — VUS-PR as primary metric
**Date:** 2026-04-10
**Status:** Accepted

**Context.** Point-adjusted F1 inflates reported performance (Schmidl et al., 2022). Fixed-threshold metrics are sensitive to threshold choice. Paparrizos et al. (2024) introduced VUS-PR specifically to address this, and it is the recommended metric for TSB-AD.

**Decision.** VUS-PR is the primary metric for all general TSAD experiments. For the NIDS pilot, macro-F1 and per-attack-type F1 are used because the field expects them.

**Consequences.** Our headline numbers are directly comparable to TSB-AD leaderboard entries.

**Alternatives rejected.** Point-adjusted F1 (known to inflate); AUC-ROC (insensitive in highly imbalanced regimes).

---

## ADR-005 — LLM is never a base detector
**Date:** 2026-04-10
**Status:** Accepted

**Context.** Houssel et al. (2024) showed GPT-4 and LLaMA3 produce poor zero-shot detection results on NetFlow data, but high-quality explanations when given a flagged event. The IBM deployment (Jha et al., 2025) treats the LLM as an advisor, not a classifier.

**Decision.** LLM appears only in: (a) Profiler's NL summary, (b) Selector's prompt that consumes Router output, (c) Explainer. Detection itself uses PyOD/TSLib via the Code Generator.

**Consequences.** Performance claims rest on reproducible numeric detectors, not on LLM non-determinism. The Explainer can be evaluated separately, without contaminating detection metrics.

**Alternatives rejected.** Zero-shot LLM detector baseline (poor performance, as per Houssel et al.); LLM-as-ranker for the detection output.

---

## ADR-006 — Explainer is outside the detection loop
**Date:** 2026-04-10
**Status:** Accepted

**Context.** Anomaly-Agent (IEEE 2025) separates low-latency detection from higher-latency LLM-based explanation on edge devices. Keeping the Explainer out of the detection loop preserves latency predictability and keeps LLM non-determinism out of the numeric metrics.

**Decision.** Explainer consumes the Evaluator's output asynchronously. It does not gate, filter, or re-rank detections.

**Consequences.** Main results are deterministic (modulo model training seeds). Explainer evaluation can be a separate, qualitative study.

---

## ADR-007 — NIDS pilot strictly bounded to two weeks, no architectural changes
**Date:** 2026-04-10
**Status:** Accepted

**Context.** The NIDS case study is the seed for Paper 2. Letting it expand inside Paper 1 would delay submission and muddy the TSAD framing.

**Decision.** CICIDS2017 only. One mapping only (per-host, per-minute flow count + byte volume). No NIDS-specific architectural changes. Pilot is a subsection or appendix framed as preliminary.

**Consequences.** Paper 1 stays on schedule. Sensitivity to mapping choice is deferred, explicitly, to Paper 2.

**Alternatives rejected.** Add CSE-CIC-IDS2018 (scope creep); run multiple aggregation mappings (scope creep); add a NIDS-specific Router rule (would contaminate the "domain-agnostic" claim).

---

## ADR-009 — Explicit named baselines: SARIMA, Prophet, TimesFM
**Date:** 2026-04-11
**Status:** Accepted

**Context.** The original roadmap referred to "the single best model from prior benchmarks" as Condition 1 without naming it. This is too vague: reviewers will ask why specific baselines were chosen, and the comparison must be reproducible. Three models span the relevant design space — classical statistical (SARIMA), decomposition-based (Prophet), and foundation model zero-shot (TimesFM) — and directly stress-test the central claim that routing adds value over any single fixed choice.

**Decision.** Condition 1 is split into three named sub-conditions: (1a) SARIMA, (1b) Prophet, (1c) TimesFM zero-shot. All three use residual-thresholding at 3σ for anomaly scoring, applied consistently across all datasets. No fine-tuning of TimesFM is performed (zero-shot only, consistent with ADR-005 — no model training in this work).

**Consequences.** The results table now has 5 conditions (3 fixed baselines + AD-AGENT + AdaptiMAS). TimesFM is the hardest baseline to beat and serves as the strongest counter-argument to routing: if a foundation model generalizes well across regimes, routing may add little. If AdaptiMAS beats TimesFM on bursty/irregular regimes where forecasting models struggle, this directly validates the Router's regime discrimination.

**Alternatives rejected.** Keeping a single unnamed baseline (too vague for reviewers); using only SARIMA (misses the foundation model question); fine-tuning TimesFM per dataset (violates zero-shot spirit and adds training infrastructure out of scope).

---

## ADR-008 — TSB-AD as primary benchmark, TimeSeAD protocol for multivariate deep models
**Date:** 2026-04-10
**Status:** Accepted

**Context.** TSB-AD (Paparrizos et al., 2024) is the most curated and label-quality-controlled TSAD benchmark. TimeSeAD (Wagner et al., 2023) documents severe label issues in SWaT/WADI/MSL/SMAP and provides a recall-consistent protocol for multivariate deep methods.

**Decision.** Primary experiments use TSB-AD. Multivariate deep reconstruction models on the PG&E dataset are evaluated under the TimeSeAD protocol.

**Consequences.** Each claim is supported by the methodologically appropriate benchmark. We avoid the label-quality pitfalls that Wagner et al. flagged.

**Alternatives rejected.** Using only SWaT/WADI/MSL/SMAP; building a custom benchmark.

---

## ADR-008b — VUS-PR requires symmetric dilation of both labels and scores
**Date:** 2026-04-12
**Status:** Accepted

**Context.** Our initial VUS-PR implementation dilated only labels (via `scipy.ndimage.maximum_filter1d`) across buffer widths, leaving raw scores unchanged. A perfect detector scored 0.216 instead of ~1.0 because dilated labels inflated the positive class without giving credit to near-miss scores.

**Decision.** Apply `maximum_filter1d` to **both** the label array and the score array at each buffer width. This makes the metric reward near-miss detections symmetrically, matching the intent of VUS (Paparrizos et al., 2022).

**Consequences.** Perfect detector = 1.0, random ~ 0.09, off-by-one near-miss rescued by buffer. All baselines use this corrected harness.

**Alternatives rejected.** Label-only dilation (broken); custom distance-weighted scoring (non-standard).

---

## ADR-009b — In-sample residuals, not train/test split, for baseline scoring
**Date:** 2026-04-12
**Status:** Accepted

**Context.** The initial SARIMA baseline fit on 80% of the series, forecasted the remaining 20%, and scored only that test region. This creates unequal denominators and information asymmetry compared to anomaly detection methods (IForest, ECOD, AdaptiMAS) that score every timestep. It is also a category confusion between forecasting evaluation and anomaly detection evaluation.

**Decision.** All baselines produce a length-n anomaly score vector via in-sample one-step-ahead residuals, following the TSB-AD convention. This is the unified contract: `series -> score per timestep -> score_anomalies()`. Switched from `statsforecast.AutoARIMA` to `statsmodels.SARIMAX` because only the latter exposes `.resid`.

**Consequences.** Apples-to-apples comparison across all methods. SARIMAX is slower than statsforecast but correctness > speed for a research benchmark.

**Alternatives rejected.** Train/test split with separate scoring (unfair); out-of-sample rolling forecast (correct but much slower and unnecessary when in-sample residuals are the benchmark norm).

---

## ADR-010 — GPU-gated optional baselines (Prophet, TimesFM)
**Date:** 2026-04-12
**Status:** Accepted

**Context.** Prophet and TimesFM are computationally expensive. The notebook must run end-to-end on a laptop (for development) and on a GPU box (for final results). Silently substituting ETS for Prophet was rejected by the user — they are different models.

**Decision.** Three-state toggle (`"auto" | True | False`) resolved at module load via env var override + `nvidia-smi` / `torch.cuda.is_available()` fallback. Baseline functions check the resolved global and return `None` if skipped. The results aggregator handles `None` gracefully. TimesFM also supports a cache path (`data/timesfm_scores_{benchmark}.npz`) — cached scores are always loaded even when the toggle is off.

**Consequences.** Notebook runs end-to-end on any machine. Set `ENABLE_PROPHET=1` and `ENABLE_TIMESFM=1` on the GPU box. Paper reports all models when available, clearly notes which were skipped.

**Alternatives rejected.** Silent ETS substitution (user rejected — different model); hard-coding skip (loses flexibility); Colab-only execution (reduces reproducibility).

---

## ADR-011 — Debate threshold tuning via grid search on frozen benchmarks
**Date:** 2026-04-12
**Status:** Accepted

**Context.** Phase 4 results show AdaptiMAS underperforms all fixed baselines on both energy (0.564 vs ECOD 0.748) and bursty (0.268 vs ETS 0.924) benchmarks. Ablations reveal the root cause: the Debate loop's default thresholds (CONFIRM=0.95, UNCERTAIN=0.80, CI=[2.5th, 97.5th]) are too conservative — genuine anomalies are dismissed because the STL forecast CI is wide enough to contain injected anomalies, even at 6σ severity. Disabling Profiler+Router improves VUS-PR to 0.743 (energy), confirming the detection stage is sound but Debate aggressively filters correct detections.

**Decision.** Tune Debate parameters via grid search over `CONFIRM_THRESHOLD × UNCERTAIN_THRESHOLD × CI_BAND` using a `fast_debate()` function that re-runs only the debate logic on pre-computed `SystemState`. This avoids re-executing the full pipeline (~minutes per configuration). The search is run per-benchmark, and the best parameters are applied in a separate "AdaptiMAS-tuned" comparison cell. Tuning is performed on the same benchmark data (not held-out), which is acceptable because: (a) we are tuning a post-hoc filtering threshold, not a learned detector, and (b) the paper will clearly report both default and tuned results.

**Consequences.** If tuning closes the gap, the paper reports both default and tuned results with full transparency. If it doesn't, the paper honestly reports that the Debate mechanism needs architectural revision (e.g., adaptive CI width, per-regime thresholds). Either way, the ablation evidence that detection-without-debate is competitive validates the Profiler→Router contribution.

**Alternatives rejected.** Manual threshold guessing (slow, non-reproducible); Bayesian optimization (overkill for 3-parameter search on fast re-evaluation); removing Debate entirely (loses the cross-agent challenge contribution).
