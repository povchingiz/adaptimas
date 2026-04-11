# AdaptiMAS — Roadmap

Six-phase, 18-week research plan. Story points follow a Fibonacci scale (1, 2, 3, 5, 8, 13).

Legend: `[ ]` todo · `[~]` in progress · `[x]` done

---

## Current status (as of 2026-04-11)

Phase 1 infrastructure is partially done. Phase 2 and Phase 3 core implementations
are complete but exit criteria not formally met (no unit tests, AD-AGENT not cloned).
The agent grid (§8–16 in `adaptimas.ipynb`) is a significant architectural expansion
beyond the original Phase 3 scope — it implements a full multi-agent consensus loop
with Analysis Agent, Anomaly Agent, Debate, Quality Check, Orchestrator, and Explainer,
and runs end-to-end on the real energy dataset producing a structured Consensus Report.

**Zero benchmark numbers exist yet.** The critical next step is anomaly injection,
VUS-PR scoring, and the baseline comparison (SARIMA, Prophet, TimesFM, AD-AGENT).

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
- [ ] **P4.0a** Design and implement principled anomaly injection: point anomalies, contextual anomalies, level shifts — with configurable severity and density (3)
- [ ] **P4.0b** Implement VUS-PR scoring harness — compute VUS-PR and F1 for any (scores, labels) pair (3)
- [ ] **P4.0c** Run injection on energy train set; lock injected label set as the benchmark ground truth (2)
- [ ] **P4.0d** Select one bursty TSB-AD series with real labels as the second benchmark dataset (2)

### 4b — Baseline detectors
- [ ] **P4.1** SARIMA baseline — fit on train, flag residuals > 3σ on test; compute VUS-PR (3)
- [ ] **P4.2** Prophet baseline — same residual-thresholding protocol (3)
- [ ] **P4.3** TimesFM zero-shot baseline — Google foundation model (2024), no fine-tuning, residual-thresholding; requires GPU or Colab (5)
- [ ] **P4.4** Vanilla AD-AGENT — clone, run on same datasets, record selected model and VUS-PR (5)

### 4c — AdaptiMAS scoring
- [ ] **P4.5** Wire anomaly scores from agent grid into VUS-PR harness (2)
- [ ] **P4.6** Run full AdaptiMAS on both benchmark datasets; record VUS-PR and F1 (3)

### 4d — Ablations
- [ ] **P4.7** Ablation: Profiler disabled — Router uses fallback IForest for everything (2)
- [ ] **P4.8** Ablation: Router disabled — always runs same detector regardless of profile (2)
- [ ] **P4.9** Ablation: Debate disabled — skip cross-agent challenge step (2)
- [ ] **P4.10** Ablation: Quality Check disabled — no reflection loop (2)
- [ ] **P4.11** Ablation: Router replaced with LLM-based selection (3)

### 4e — Results
- [ ] **P4.12** Aggregate results table: 5 conditions + 5 ablations × 2 datasets (3)
- [ ] **P4.13** Per-dataset VUS-PR plots and anomaly visualisations (3)

**Exit criterion:** results table with VUS-PR for all conditions committed; AdaptiMAS outperforms at least one fixed baseline on the bursty dataset.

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
| TimesFM requires GPU not available locally | Run on Google Colab; results are reproducible from the same checkpoint |
| Debate threshold too conservative (observed) | Calibrate CONFIRM_THRESHOLD and CI band width against injected anomaly labels in Phase 4 |
| Burstiness metric misfires on smooth ramp series | Document as known limitation; add normalised alternative in Phase 4 |
| Router rules disagree with empirics | Phase 4 ablations expose this; policy v2 (learned) reserved for v2 |
| NIDS pilot expands into full case study | Hard 2-week cap; architectural freeze during Phase 5 |
