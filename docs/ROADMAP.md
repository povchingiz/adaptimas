# AdaptiMAS — Roadmap

Six-phase, 18-week research plan. Story points follow a Fibonacci scale (1, 2, 3, 5, 8, 13).

Legend: `[ ]` todo · `[~]` in progress · `[x]` done

---

## Current status (as of 2026-05-02, end of session 5)

Phase 4 is **complete and fully executed locally**. All 81 notebook cells run
successfully with no errors. Benchmarks committed as `.npz` artifacts. 4 new baselines
added (LOF, KNN, COPOD, STL-resid). Core architecture improvements applied: Router now
wired to Anomaly Agent, rank-normalized ensemble, post-debate VUS-PR scoring, STUMPY
cap fixed. Folder restructured (`docs/`, `paper/`, `figures/` consolidated). Paper docx
updated with new numbers and revised narrative.

**Colab run numbers (session 5) differ from local — 3 bugs found (D.19–D.21):**
- Energy: ECOD 0.748, AdaptiMAS **0.564** (Router dead, QC retry corrupts scores), ablations 0.743
- Bursty: ETS 0.924, SARIMA 0.910, AdaptiMAS 0.268 (Router sends to IForest, debate zeroes all scores)
- Bugs D.19–D.21 explain the regression; local run numbers remain the reference until fixed.

**Local run numbers (session 4, pre-Colab):**
- Energy: STL-resid 0.804 (best), KNN 0.765, **AdaptiMAS 0.763** (3rd of 9), ECOD 0.748, SARIMA 0.727, ETS 0.722, IForest 0.718, COPOD 0.677, LOF 0.526
- Bursty: ETS 0.924 (best), SARIMA 0.910, LOF 0.363, KNN 0.340, COPOD 0.314, STL-resid 0.294, ECOD 0.288, AdaptiMAS 0.273, IForest 0.268
- Prophet and TimesFM skipped (Python version / GPU requirements)

**Key finding: AdaptiMAS now outperforms ECOD, ETS, SARIMA, IForest on energy (+0.015 over ECOD).**
Profiler+Router ablation confirms contribution: removing both drops VUS-PR from 0.763 to 0.732 (−0.031).
Bursty remains weak — ETS/SARIMA dominate because synthetic series is forecasting-friendly.
Debate grid search (300 evals) found dismissed=0 is always optimal → debate CI needs
per-regime adaptive width. Flagged for v2.

**Architecture improvements applied this session (session 4):**
- Router output now drives Anomaly Agent detector selection (was dead code before)
- Rank-normalization before ensemble (fixes distribution mismatch between detectors)
- Post-debate score vector for VUS-PR (debate contribution now visible in headline metric)
- STUMPY disabled on series > 3000 pts (eliminates 83% zero-scored front on energy)
- `no_router` ablation correctly patches `route()` (was patching wrong function)
- 4 new baselines: LOF, KNN, COPOD, STL-resid (notebook §23c–§23f)
- `_plot_baseline()` helper reduces baseline plotting boilerplate

---

## Phase 1 — Foundation and Environment Setup (Weeks 1–2)

**Goal:** reproducible experimental baseline.

- [ ] **P1.1** Clone AD-AGENT repository and set up environment (2)
- [ ] **P1.2** Reproduce AD-AGENT published results on ≥1 standard TSAD dataset to confirm env compatibility (5)
- [ ] **P1.3** Select one bursty/irregular TSB-AD series to contrast with the energy dataset (2)
- [x] **P1.4** Download and inspect energy dataset from Zenodo (17085273); confirmed hourly load with 5-site Temp+GHI covariates, 2-year train + 1-year test, no gaps, strong 24h/168h/336h periodicity (3)
- [x] **P1.5** Define unified internal format: `{timestamp, value(s), label}` schema (2)
- [x] **P1.6** Write dataset loader `load_energy()` converting Zenodo Excel to unified format (5)
- [~] **P1.7** Pin dependencies — `mas-venv` created with Python 3.9.6; `requirements.txt` exists but not formally frozen post-agent-grid installs (1)

**Exit criterion:** AD-AGENT runs end-to-end on a TSB-AD series and produces published-range VUS-PR.
**Status: NOT MET** — P1.1 and P1.2 are blocking.

---

## Phase 2 — Profiler Agent (Weeks 3–5)

**Goal:** deterministic `profile_dataset(df) -> ProfileDict`.

- [x] **P2.1** Implement length, sampling frequency, missing-ratio, n_dims extractors (2)
- [x] **P2.2** Implement dominant-period extraction via autocorrelation (ACF with peak prominence filter) (3)
- [x] **P2.3** Implement FFT-based spectral estimation cross-validated against ACF peaks — spurious ACF periods eliminated (5)
- [x] **P2.4** Implement trend-strength via STL decomposition (Hyndman definition) (3)
- [x] **P2.5** Implement burstiness coefficient (var/mean of |diff|) (3)
- [x] **P2.6** Implement label-ratio with graceful None handling for unlabeled data (1)
- [x] **P2.7** Implement domain-tag assignment (energy / generic / network) (1)
- [~] **P2.8** LLM-based nl_summary — template-based stub implemented; real LLM call not wired (3)
- [ ] **P2.9** Unit tests for every extractor on synthetic fixtures with known ground truth (5)
- [ ] **P2.10** Snapshot tests for `ProfileDict` on all Phase 1 datasets (3)

**Known calibration issue:** burstiness = 48.4 on the smooth energy dataset because sharp daily
load ramps have high |diff| variance. Metric conflates structured ramps with true bursts.
Needs either domain-aware normalisation or replacement with sample entropy / coefficient of variation.
This is a paper discussion point.

**Exit criterion:** Profiler runs on all Phase 1 datasets, produces stable ProfileDicts, unit tests pass.
**Status: PARTIAL** — all extractors implemented and validated on real data; tests missing.

---

## Phase 3 — Windowing and Router Agents (Weeks 6–8)

**Goal:** transparent, reproducible `ProfileDict → WindowSpec` and `ProfileDict → ranked families`.

- [x] **P3.1** Implement Windowing agent with MAX_WINDOW_FRACTION=0.1 hard cap (3)
- [x] **P3.2** Define routing policy v1 as documented pure Python — R1 (seasonal OR trend → prophet/sarima), R2 (high-dim → autoencoder/usad), R3 (bursty OR no period → iforest/ocsvm), R4 (fallback) (5)
- [x] **P3.3** Per-rule rationale trace attached to every RouterOutput (2)
- [ ] **P3.4** Unit tests covering every routing branch (3)
- [~] **P3.5** Dry-run on energy dataset — routing verified correct (prophet/sarima); TSB-AD bursty series not yet tested (2)
- [ ] **P3.6** Document routing policy in `docs/routing_policy.md` with benchmark citations (3)

**Exit criterion:** every Phase 1 dataset receives a ranked candidate list with a human-readable rationale.
**Status: PARTIAL** — routing works, tests and second dataset missing.

---

## Phase 3b — Agent Grid (EXPANDED SCOPE, completed ahead of schedule)

This phase was not in the original roadmap. It emerged from the decision to build a
genuine multi-agent system rather than a pipeline with instrument selection.

- [x] **P3b.1** Design and implement `SystemState` shared mutable state with `AgentMessage` conversation log
- [x] **P3b.2** Implement Analysis Agent — STL decomposition, ADF stationarity test, ruptures changepoint detection (l2 cost, jump=10), AutoARIMA short-horizon forecast (capped at last 2000pts, season_length≤24)
- [x] **P3b.3** Implement Anomaly Agent — instrument selection from ProfileDict: stl_resid, ECOD, HBOS, IForest, STUMPY (capped at 3000pts); ensemble of two detectors always
- [x] **P3b.4** Implement Debate — candidates challenged against STL forecast CI; CONFIRMED (score≥0.95), UNCERTAIN (0.80–0.95 inside CI), DISMISSED (<0.80 inside CI)
- [x] **P3b.5** Implement Quality Check reflection loop — retries Anomaly Agent if rate outside [0.01%, 10%], max 2 retries, ESCALATE on failure
- [x] **P3b.6** Implement Orchestrator — hierarchical decomposition, normalises target column once at entry, dispatches agents, owns consensus
- [x] **P3b.7** Implement Explainer — template-based plain-English summary; LLM hook stubbed
- [x] **P3b.8** Implement `print_consensus_report()` — structured output with agent conversation log
- [x] **P3b.9** Full pipeline run on energy dataset (17,544h) — 126 confirmed / 192 uncertain / 560 dismissed; 23 changepoints; 48h forecast; forecastability=0.84
- [x] **P3b.10** Full pipeline run on all 3 synthetic fixtures — each takes a different routing path
- [x] **P3b.11** Figures exported to `figures/` — one 5-panel figure per dataset

**Known issues from results:**
- Debate threshold too conservative — seasonal fixture's 5 injected anomalies were all dismissed (inside CI)
- highdim fixture: only 1 of 30 injected anomalies confirmed — CI dismissal too aggressive for contextual anomalies
- ARIMA numerical warnings on some fits (divide by zero in matmul) — non-fatal, falls back to last-value forecast

---

## Phase 4 — Integration and Main Experiments (Weeks 9–12)

**Goal:** AdaptiMAS vs. baselines on labeled datasets; numbers in a results table.

### 4a — Anomaly injection and scoring infrastructure
- [x] **P4.0a** Design and implement principled anomaly injection: point anomalies, contextual anomalies, level shifts — with configurable severity and density; implemented in notebook §18 with `_free_slot()` gap enforcement (3)
- [x] **P4.0b** Implement VUS-PR scoring harness — vectorised via `scipy.ndimage.maximum_filter1d`; applies symmetric dilation to BOTH labels and scores (naive label-only dilation was broken); notebook §17 (3)
- [x] **P4.0c** Freeze energy benchmark protocol — `lock_energy_benchmark()` in §19 saves to `data/benchmark_energy.npz`; executed on Colab (2)
- [x] **P4.0d** Select one bursty/irregular series — synthetic Brownian+Poisson-spike fallback implemented via `load_bursty_data()`; real TSB-AD series can be dropped in as `data/bursty.csv` (2)
- [x] **P4.0e** GPU-aware toggle system for optional baselines — `RUN_PROPHET`/`RUN_TIMESFM` auto-resolve from env var + `nvidia-smi` check; notebook §17b *(new task, not in original plan)* (2)
- [x] **P4.0f** Universal `load_benchmark(name)` loader so every baseline takes a `benchmark` parameter — enables dataset-agnostic reuse *(new task)* (2)

### 4b — Baseline detectors (unified contract: series → score per timestep → `score_anomalies()`)
- [x] **P4.1** SARIMA baseline — switched from `statsforecast.AutoARIMA` to `statsmodels.SARIMAX` because the latter exposes `.resid` directly; in-sample one-step-ahead residuals (NOT train/test split) per TSB-AD convention; notebook §20 (3)
- [x] **P4.2** ETS baseline — `statsmodels.ExponentialSmoothing`; notebook §21 (3)
- [x] **P4.2b** Prophet baseline — toggle-gated, in-sample residuals; notebook §21b *(new, was originally P4.2)* (3)
- [x] **P4.3** TimesFM zero-shot baseline — Google foundation model, toggle-gated, cache path `data/timesfm_scores_{benchmark}.npz`; refactored to `baseline_timesfm(benchmark)`; notebook §23b. Needs Python 3.10+ (5)
- [ ] **P4.4** Vanilla AD-AGENT — clone, run on same datasets, record selected model and VUS-PR (5) *(blocked on P1.1)*
- [x] **P4.4b** IForest baseline — PyOD, notebook §22 *(new)* (2)
- [x] **P4.4c** ECOD baseline — PyOD, notebook §23 *(new)* (2)

### 4c — AdaptiMAS scoring
- [x] **P4.5** Wire AdaptiMAS agent-grid anomaly scores into `score_anomalies()` — notebook §24, refactored to `baseline_adaptimas(benchmark, domain_tag)` (2)
- [x] **P4.6** Run full AdaptiMAS on both benchmark datasets; VUS-PR recorded: energy 0.763 (3rd of 9 baselines), bursty 0.273. Beats ECOD/ETS/SARIMA/IForest on energy after Router wiring fix (3)

### 4d — Ablations
- [x] **P4.7** Ablation: Profiler disabled — Router uses fallback IForest for everything; §27 (2)
- [x] **P4.8** Ablation: Router disabled — always runs same detector regardless of profile; §27 (2)
- [x] **P4.9** Ablation: Debate disabled — skip cross-agent challenge step; §27 (2)
- [x] **P4.10** Ablation: Quality Check disabled — no reflection loop; §27 (2)
- [ ] **P4.11** Ablation: Router replaced with LLM-based selection (3) *(requires API key, deferred)*

### 4e — Results
- [x] **P4.12** Aggregate results table — master two-dataset table in §28 with VUS-PR barcharts + ablation chart; saves to `results/master_results.csv` (3)
- [x] **P4.13** Per-dataset VUS-PR plots and anomaly visualisations — baseline figures generated on Colab, inserted into docx paper (3)

**Exit criterion:** results table with VUS-PR for all conditions committed; AdaptiMAS outperforms at least one fixed baseline on the bursty dataset.
**Status: PARTIALLY MET** — results table committed with local run numbers. AdaptiMAS outperforms ECOD/ETS/SARIMA/IForest on energy. Exit criterion on *bursty* not met — ETS/SARIMA dominate due to synthetic series structure. Debate tuning found no improvement (CI adaptive width needed for v2).

---

## Phase 5 — NIDS Pilot (Weeks 13–14, strictly bounded)

**Goal:** preliminary evidence for the second paper. No scope creep.

- [ ] **P5.1** Obtain CICIDS2017 (3)
- [ ] **P5.2** Implement per-host, per-minute aggregation of flow count and byte volume (5)
- [ ] **P5.3** Run AdaptiMAS unmodified on the resulting series (2)
- [ ] **P5.4** Report macro-F1 and per-attack-type F1 (2)
- [ ] **P5.5** Write the pilot as a subsection/appendix, framed as preliminary (3)

**Hard limit:** no architectural changes in this phase.
**Exit criterion:** single subsection of results; pilot framed as motivation for the second paper.

---

## Phase 6 — Writing and Submission (Weeks 15–18)

**Goal:** submitted manuscript.

- [ ] **P6.1** Draft Introduction and Motivation using the benchmark → gap → contribution arc (5)
- [ ] **P6.2** Integrate literature review from `first.md` (3)
- [ ] **P6.3** Formalise the profile vector definition and routing policy in the Methods section (5)
- [ ] **P6.4** Write Experiments section with main results, ablations, and NIDS pilot (5)
- [ ] **P6.5** Discussion: why rule-based routing before learned routing; burstiness calibration issue; threats to validity (3)
- [ ] **P6.6** Produce final figures and tables (3)
- [ ] **P6.7** Internal review and revision pass (3)
- [ ] **P6.8** Submit to target venue — IJCAI / ECAI / IEEE TKDE / IEEE TNNLS (2)

**Exit criterion:** manuscript submitted.

---

## Parallel Track — Paper 2: NIDS Case Study (post-submission)

Driven by Paper 1 acceptance and NIDS pilot findings. Scope: full LLM-centered NIDS
controller with eX-NIDS-style CTI-augmented explanation, addressing the open problem
identified by Yang et al. (2025) and Ferrag et al. (2025).

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| AD-AGENT reproduction fails | Fall back to re-implementing AD-AGENT's Selector behaviour as a simple LLM prompt baseline |
| TimesFM requires GPU not available locally | Toggle system auto-skips; also needs Python 3.10+ (lingvo dep). Deferred to GPU box with proper env |
| Debate threshold too conservative (**CONFIRMED**) | Grid search tuning (D.8/ADR-011) added in §27b; `fast_debate()` re-runs debate-only on cached SystemState |
| Burstiness metric misfires on smooth ramp series | Document as known limitation; add normalised alternative in Phase 4 |
| Router rules disagree with empirics | Phase 4 ablations expose this; policy v2 (learned) reserved for v2 |
| NIDS pilot expands into full case study | Hard 2-week cap; architectural freeze during Phase 5 |

---

## Discovered (added during execution)

Tasks that emerged during Phase 4a execution and weren't in the original plan:

- [x] **D.1** GPU-aware toggle system (`RUN_PROPHET`, `RUN_TIMESFM`) — env var override + `nvidia-smi` auto-detection; lets the notebook run end-to-end on a laptop by skipping heavy baselines, and auto-enables them on a GPU box. Notebook §17b. (2)
- [x] **D.2** Universal `load_benchmark(name)` loader + refactor of every baseline to take a `benchmark: str` parameter. Dataset-agnostic reuse across energy and bursty. (2)
- [x] **D.3** Refactor `baseline_timesfm(benchmark)` and `baseline_adaptimas(benchmark)` to match the unified contract. (2)
- [x] **D.4** Bursty dataset loader — `load_bursty_data()` tries `data/bursty.csv`, falls back to synthetic Brownian+spikes; `lock_bursty_benchmark()` freezes to .npz. §19b. (3)
- [x] **D.5** Ablation cells (§27) — single `run_ablation()` with monkey-patch context manager; runs 4 ablations x 2 datasets. (5)
- [x] **D.7** Master two-dataset results table (§28) — combines energy + bursty baselines + ablations; VUS-PR barcharts + ablation chart; saves to `results/master_results.csv`. (3)
- [x] **D.8** Debate threshold tuning grid search (§27b) — sweeps CONFIRM_THRESHOLD × UNCERTAIN_THRESHOLD × CI_BAND via `fast_debate()` on pre-computed SystemState. Tuned re-comparison cell (§27c) patches `run_debate` with best params and re-runs. (3)
- [x] **D.9** Research paper update — 7 figures inserted via python-docx, §7.3 Results rewritten with actual numbers, §9 Discussion updated with honest underperformance analysis, §10 Conclusion rewritten. (3)
- [x] **D.10** QOL: auto-download energy data from Zenodo, tqdm progress bars, `timer()` context manager, self-bootstrapping pip install cells. (2)
- [x] **D.11** Bug fixes: SARIMA `season_length=1` crash (use plain ARIMA), RouterOutput field names (`ranked_families`/`rationale` tuples not lists), `no_router` ablation patches `run_analysis_agent` not unused `route()`. (2)
- [x] **D.6** Execute full suite locally and commit `data/benchmark_*.npz` + `figures/*.png`. Completed session 4 — all artifacts committed. (3)
- [x] **D.12** Wire Router output into Anomaly Agent detector selection — `FAMILY_TO_DETECTORS` registry + `_select_detector()` replaces old hint-only logic. Router contribution now actually exercised. (3)
- [x] **D.13** Rank-normalize ensemble scores before averaging — `_rank_normalize()` via `scipy.stats.rankdata`; fixes distribution mismatch between STL-resid (clipped) and PyOD (max-scaled). (2)
- [x] **D.14** Post-debate VUS-PR scoring — `baseline_adaptimas()` now computes both pre-debate and post-debate score vectors; dismissed indices zeroed, confirmed/uncertain scores unchanged. Debate impact visible in headline metric. (2)
- [x] **D.15** Fix STUMPY on long series — `_det_stumpy` returns None when n > 3000; avoids 83% zero-padded front on energy dataset. Falls through to next Router-ranked detector. (1)
- [x] **D.16** Add 4 new baselines — LOF (§23c), KNN (§23d), COPOD (§23e), STL-resid (§23f); all use unified `_plot_baseline()` helper; wired into energy and bursty results tables. (3)
- [x] **D.17** Fix `no_router` ablation — now patches `route()` to return `("iforest",)` fallback; previously patched `run_analysis_agent` hint which was wrong after D.12. (1)
- [x] **D.18** Folder restructure — `docs/` (all .md files + daily logs), `paper/` (docx + presentations), `figures/` (merged figs_colab + figures), `results/` (CSVs), `notebooks/` (secondary notebooks). Notebook paths unchanged (data/, figures/, results/ remain at root). (2)

### Known bugs found in `notebooks/adaptimas_colab.ipynb` (session 5, unfixed — to address next session)

- [ ] **D.19** **Router not wired in Colab notebook** — `run_orchestrator()` in colab never calls `route()` and never sets `state.router`. The `FAMILY_TO_DETECTORS` registry and `_select_detector()` from the main notebook were not ported. Router output is dead code in the Colab version. Fix: add `state.router = route(state.profile)` in orchestrator and pass ranked families into `run_anomaly_agent`. (3)
- [ ] **D.20** **Quality Check retry corrupts pre-debate scores** — `baseline_adaptimas()` reads `state.anomalies.scores` *after* the full orchestrator (including debate + QC retry loop). If QC fires `retry_high`, `state.anomalies` is overwritten with a new run at a raised threshold. VUS-PR is then computed on the degraded retry scores, not the original. This explains energy full=0.564 vs ablations=0.743 in the Colab run. Fix: capture `scores = state.anomalies.scores` immediately after the first `run_anomaly_agent` call, before the debate/QC loop. (2)
- [ ] **D.21** **`no_router` ablation wrong in Colab notebook** — patches `run_analysis_agent` to force `hint="iforest"` instead of patching `route()`. Since router isn't wired (D.19), this tests "force bad detector" not "remove router". Fix: patch `route()` to return a fixed fallback `RouterOutput`. (1)
