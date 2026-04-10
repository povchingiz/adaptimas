# AdaptiMAS — Roadmap

Six-phase, 18-week research plan. Each phase lists concrete deliverables and the tasks behind them. Story points follow a Fibonacci scale (1, 2, 3, 5, 8, 13).

Legend: `[ ]` todo · `[~]` in progress · `[x]` done

---

## Phase 1 — Foundation and Environment Setup (Weeks 1–2)

**Goal:** reproducible experimental baseline.

- [ ] **P1.1** Clone AD-AGENT repository and set up environment (2)
- [ ] **P1.2** Reproduce AD-AGENT published results on ≥1 standard TSAD dataset to confirm env compatibility (5)
- [ ] **P1.3** Select two TSB-AD series: one strongly seasonal, one bursty/irregular (2)
- [ ] **P1.4** Download and inspect PG&E energy dataset from Zenodo; manually confirm daily + weekly periodicity (3)
- [ ] **P1.5** Define unified internal format: `{timestamp, value(s), label}` schema (2)
- [ ] **P1.6** Write dataset loaders that convert all chosen sources into the unified format (5)
- [ ] **P1.7** Pin dependencies and freeze baseline environment (1)

**Exit criterion:** AD-AGENT runs end-to-end on a TSB-AD series in our environment and produces published-range VUS-PR.

---

## Phase 2 — Profiler Agent (Weeks 3–5)

**Goal:** deterministic `profile_dataset(df) -> ProfileDict`.

- [ ] **P2.1** Implement length, sampling frequency, missing-ratio, n_dims extractors (2)
- [ ] **P2.2** Implement dominant-period extraction via autocorrelation (3)
- [ ] **P2.3** Implement FFT-based spectral estimation; reconcile with ACF result (5)
- [ ] **P2.4** Implement trend-strength computation via STL decomposition (3)
- [ ] **P2.5** Implement burstiness coefficient (var/mean of inter-arrival intensity) (3)
- [ ] **P2.6** Implement label-ratio extraction with graceful handling of unlabeled data (1)
- [ ] **P2.7** Implement domain-tag assignment (config-driven: energy/generic/network) (1)
- [ ] **P2.8** Wire LLM-based natural-language summary generator (logging only) (3)
- [ ] **P2.9** Unit tests for every extractor on synthetic fixtures with known ground truth (5)
- [ ] **P2.10** Snapshot tests for `ProfileDict` on all Phase 1 datasets (3)

**Exit criterion:** Profiler runs on all Phase 1 datasets, produces stable `ProfileDict`s, and unit tests pass.

---

## Phase 3 — Windowing and Router Agents (Weeks 6–8)

**Goal:** transparent, reproducible `ProfileDict → WindowSpec` and `ProfileDict → ranked families`.

- [ ] **P3.1** Implement Windowing agent: map dominant periods + length → window_size/stride (3)
- [ ] **P3.2** Define routing policy v1 as documented pure Python (5)
    - Seasonal-strong → Prophet, SARIMA
    - High-dim reconstruction → Autoencoder, USAD
    - Irregular low-dim → Isolation Forest, One-Class SVM
- [ ] **P3.3** Attach per-rule rationale trace (which rule fired, why) (2)
- [ ] **P3.4** Unit tests covering every routing branch (3)
- [ ] **P3.5** Dry-run Router on all Phase 1 datasets; manually verify rankings match intuition (2)
- [ ] **P3.6** Document the routing policy in `docs/routing_policy.md` with explicit benchmark citations (3)

**Exit criterion:** every Phase 1 dataset receives a ranked candidate list with a human-readable rationale.

---

## Phase 4 — Integration and Main Experiments (Weeks 9–12)

**Goal:** AdaptiMAS end-to-end vs. baselines on all datasets.

- [ ] **P4.1** Insert Profiler, Windowing, Router between Processor and Selector in AD-AGENT (5)
- [ ] **P4.2** Modify Selector prompt/logic to accept Router's ranked list as a strong prior (5)
- [ ] **P4.3** Implement experiment harness: 3 conditions × all datasets × seeds (5)
- [ ] **P4.4** Run Condition 1 — fixed best baseline per prior benchmarks (3)
- [ ] **P4.5** Run Condition 2 — vanilla AD-AGENT (3)
- [ ] **P4.6** Run Condition 3 — full AdaptiMAS (5)
- [ ] **P4.7** Primary metric: VUS-PR on general TSAD datasets (2)
- [ ] **P4.8** Ablation: Profiler disabled (2)
- [ ] **P4.9** Ablation: Router disabled (2)
- [ ] **P4.10** Ablation: Router replaced with LLM-based selection (3)
- [ ] **P4.11** Aggregate results, produce tables and per-dataset plots (3)

**Exit criterion:** main results table + ablation table + per-dataset VUS-PR plots committed.

---

## Phase 5 — NIDS Pilot (Weeks 13–14, strictly bounded)

**Goal:** preliminary evidence for the second paper. No scope creep.

- [ ] **P5.1** Obtain CICIDS2017 (3)
- [ ] **P5.2** Implement per-host, per-minute aggregation of flow count and byte volume (5)
- [ ] **P5.3** Run AdaptiMAS unmodified on the resulting series (2)
- [ ] **P5.4** Report macro-F1 and per-attack-type F1 (2)
- [ ] **P5.5** Write the pilot as a subsection/appendix, framed as preliminary (3)

**Hard limit:** **no architectural changes** introduced in this phase. Sensitivity to flow-mapping choice is explicitly deferred.

**Exit criterion:** single subsection of results; pilot framed as motivation for the second paper.

---

## Phase 6 — Writing and Submission (Weeks 15–18)

**Goal:** submitted manuscript.

- [ ] **P6.1** Draft Introduction and Motivation using the benchmark → gap → contribution arc (5)
- [ ] **P6.2** Integrate literature review from `first.md` (3)
- [ ] **P6.3** Formalize the profile vector definition and routing policy in the Methods section (5)
- [ ] **P6.4** Write Experiments section with main results, ablations, and NIDS pilot (5)
- [ ] **P6.5** Discussion: why rule-based routing before learned routing; threats to validity (3)
- [ ] **P6.6** Produce final figures and tables (3)
- [ ] **P6.7** Internal review and revision pass (3)
- [ ] **P6.8** Submit to target venue — IJCAI / ECAI / IEEE TKDE / IEEE TNNLS (2)

**Exit criterion:** manuscript submitted.

---

## Parallel Track — Paper 2: NIDS Case Study (post-submission)

Not scheduled here. Driven by Paper 1 acceptance and NIDS pilot findings. Scope: full LLM-centered NIDS controller addressing the open problem identified by Yang et al. (2025) and Ferrag et al. (2025).

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| AD-AGENT reproduction fails | Phase 1 exit criterion blocks further work until reproduction is confirmed |
| Router rules disagree with empirics | Phase 4 ablation will expose this; policy v2 (learned) reserved for follow-up |
| NIDS pilot expands into full case study | Hard 2-week cap; architectural freeze during Phase 5 |
| LLM non-determinism in Explainer affects results | LLM is excluded from detection loop by design |
| Dataset label quality issues | Use TSB-AD (curated) as primary; apply TimeSeAD protocol for multivariate |
