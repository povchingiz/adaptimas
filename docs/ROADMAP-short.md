# AdaptiMAS — Roadmap (compact)

Status as of 2026-05-02 (session 5). Legend: `[ ]` todo `[~]` wip `[x]` done

---

## Status snapshot

Phase 4 done locally (81 cells, no errors). Colab run exposed 3 bugs (D.19–D.21).

| Dataset | AdaptiMAS | Best baseline | Note |
|---------|-----------|---------------|------|
| Energy (local) | **0.763** (3rd/9) | STL-resid 0.804 | Beats ECOD/ETS/SARIMA/IForest |
| Energy (Colab) | 0.564 | ECOD 0.748 | Buggy — D.19–D.21 |
| Bursty (both) | 0.268–0.273 | ETS 0.924 | Forecasting-friendly series; ETS/SARIMA dominate |

Ablation delta: Profiler+Router removal drops energy VUS-PR 0.763→0.732 (−0.031).
Debate: dismissed=0 always optimal (300-eval grid search). Adaptive CI needed for v2.

Prophet/TimesFM: skipped (Python 3.12 / GPU).

---

## Phase 1 — Foundation (Wk 1–2) — PARTIAL

- [ ] P1.1–P1.3: AD-AGENT clone + reproduce + bursty series selection (blocked)
- [x] P1.4–P1.6: Energy dataset loaded, unified format defined
- [~] P1.7: deps pinned but not frozen post-agent-grid

Exit: AD-AGENT reproduction. **NOT MET** (P1.1–P1.2 blocking).

## Phase 2 — Profiler (Wk 3–5) — PARTIAL

- [x] P2.1–P2.7: All extractors implemented (length, freq, missing, dims, periods, trend, burst, labels, domain)
- [~] P2.8: nl_summary stub only, no LLM
- [ ] P2.9–P2.10: Unit + snapshot tests missing

Known: burstiness=48.4 on smooth energy (daily ramps inflate |diff| variance). Paper discussion point.

## Phase 3 — Windowing + Router (Wk 6–8) — PARTIAL

- [x] P3.1–P3.3: Windowing (MAX_WINDOW_FRACTION=0.1), routing policy v1 (R1–R4), rationale trace
- [ ] P3.4, P3.6: Tests + routing docs missing
- [~] P3.5: Energy routing verified; bursty not tested

## Phase 3b — Agent Grid (unplanned, done)

All done: SystemState, Analysis Agent (STL/ADF/ruptures/AutoARIMA), Anomaly Agent (stl_resid/ECOD/HBOS/IForest/STUMPY ensemble), Debate (CI challenge), Quality Check (rate bounds + retry), Orchestrator, Explainer, consensus report. Pipeline runs on energy + 3 synthetics.

Known: debate too conservative (seasonal: 0/5 confirmed; highdim: 1/30). ARIMA warnings non-fatal.

## Phase 4 — Experiments (Wk 9–12) — MOSTLY DONE

**Infra (all done):** anomaly injection, VUS-PR harness, benchmark freeze (.npz), bursty loader, GPU toggles, universal `load_benchmark()`.

**Baselines (9 total, all done):** SARIMA, ETS, Prophet (toggle), TimesFM (toggle), IForest, ECOD, LOF, KNN, COPOD, STL-resid.

- [ ] P4.4: Vanilla AD-AGENT (blocked on P1.1)
- [ ] P4.11: LLM-based router ablation (needs API key)

**Ablations done:** no_profiler, no_router, no_debate, no_quality_check (monkey-patch, 4x2 datasets).

**Results:** master table + barcharts committed. Energy exit met. Bursty exit not met.

## Phase 5 — NIDS Pilot (Wk 13–14) — NOT STARTED

- [ ] P5.1–P5.5: CICIDS2017, aggregation, unmodified run, macro-F1, write-up

Hard limit: no architectural changes.

## Phase 6 — Writing (Wk 15–18) — NOT STARTED

- [ ] P6.1–P6.8: Intro, lit review, methods, experiments, discussion, figures, review, submit

Target: IJCAI / ECAI / IEEE TKDE / IEEE TNNLS.

---

## Risks

| Risk | Mitigation |
|---|---|
| AD-AGENT repro fails | Re-implement Selector as LLM prompt baseline |
| TimesFM needs GPU + Python 3.10 | Toggle auto-skips; deferred to GPU box |
| Debate too conservative (confirmed) | Grid search done; adaptive CI for v2 |
| Burstiness misfires on ramps | Known limitation for paper |
| Router rules vs empirics | Ablations expose; learned policy v2 |

---

## Discovered tasks

Done (D.1–D.18): GPU toggles, universal loader, bursty loader, ablation framework, master results table, debate grid search, paper update, QOL (auto-download/tqdm/timer), bug fixes (SARIMA/RouterOutput/ablation), Router→Anomaly wiring, rank-normalization, post-debate VUS-PR, STUMPY cap, 4 new baselines, folder restructure.

### Open bugs in Colab notebook (next session)

- [ ] **D.19** Router dead code — `run_orchestrator()` never calls `route()`, `FAMILY_TO_DETECTORS` not ported
- [ ] **D.20** QC retry corrupts scores — `baseline_adaptimas()` reads post-retry `state.anomalies.scores`; energy 0.564 vs expected 0.743
- [ ] **D.21** `no_router` ablation patches wrong function — patches `run_analysis_agent` hint, not `route()`
