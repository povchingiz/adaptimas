# AdaptiMAS — Working Notes for Claude

This project builds **AdaptiMAS**, a domain-adaptive multi-agent framework for time-series anomaly detection (TSAD). The core contribution is a deterministic **Profiler → Router** stage inserted into the AD-AGENT backbone (Yang et al., 2025).

## Project map
- `first.md` — the source research plan with full literature review and bibliography. Treat as the canonical reference for motivation, related work, and citations.
- `ARCHITECTURE.md` — agent topology, data contracts, design premises, out-of-scope list.
- `ROADMAP.md` — six-phase plan (18 weeks) with story-pointed tasks and exit criteria per phase.
- `DECISIONS.md` — append-only ADR log of load-bearing research and engineering decisions.

## Core design invariants (do not violate without a new ADR)
1. **The LLM is never a base detector.** It is used only as Profiler interpreter (logging), Selector prompt consumer, and Explainer. Detection code is always PyOD / TSLib (ADR-005).
2. **The Router is a pure Python function.** No LLM calls inside routing. Every decision has a written rationale (ADR-003).
3. **Profiler output is deterministic.** The `ProfileDict` must be reproducible bit-for-bit on the same input; only the `nl_summary` field is LLM-generated and is strictly for logging (ADR-002).
4. **Explainer is outside the detection loop.** It consumes Evaluator output asynchronously; it never gates or re-ranks detections (ADR-006).
5. **NIDS pilot is strictly bounded.** No NIDS-specific architectural changes in Phase 5. Scope-creep guard (ADR-007).

## Evaluation defaults
- Primary metric: **VUS-PR** on general TSAD datasets (ADR-004).
- Primary benchmark: **TSB-AD** (Paparrizos et al., 2024).
- Multivariate deep models on PG&E: **TimeSeAD recall-consistent protocol** (Wagner et al., 2023).
- NIDS pilot: macro-F1 + per-attack-type F1.

## Experimental conditions (always these three)
1. Fixed best baseline from prior benchmarks.
2. Vanilla AD-AGENT (no Profiler/Router).
3. AdaptiMAS (full pipeline).

Plus ablations: Profiler-disabled, Router-disabled, Router-replaced-with-LLM.

## What we are not building
- New base detection algorithms.
- Learned routing policies (reserved for v2).
- LLM fine-tuning.
- A full NIDS case study (that is Paper 2).
