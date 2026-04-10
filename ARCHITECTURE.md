# AdaptiMAS — Architecture

A domain-adaptive multi-agent framework for time-series anomaly detection (TSAD). AdaptiMAS extends the AD-AGENT backbone (Yang et al., 2025) with an explicit, deterministic **Profiler → Router** stage that replaces implicit LLM-based model selection with a reproducible, data-driven mapping from dataset characteristics to ranked model families.

## 1. Design Premise

No single TSAD algorithm wins across all datasets (Hu et al., 2025; Paparrizos et al., 2024). Performance is conditioned on seasonality, trend strength, dimensionality, sampling rate, and anomaly density. AdaptiMAS therefore:

1. Profiles the data into an explicit numeric feature vector.
2. Routes that vector to a ranked list of candidate model families via a transparent rule-based policy grounded in benchmark findings.
3. Delegates code generation, review, and evaluation to the existing AD-AGENT agents.
4. Uses the LLM only where language reasoning is a strength: interpretation, logging, and explanation — never as the base detector (cf. Houssel et al., 2024).

## 2. Agent Topology

```
Raw series
   │
   ▼
┌───────────┐
│ Processor │  (AD-AGENT, unchanged) — standardize schema, timestamps, missing values
└─────┬─────┘
      ▼
┌───────────┐
│ Profiler  │  NEW — deterministic feature extraction + LLM-generated natural-language summary
└─────┬─────┘
      ▼
┌───────────┐        ┌───────────┐
│ Windowing │◄──────►│  Router   │  NEW — rule-based policy: ProfileDict → ranked model families
└─────┬─────┘        └─────┬─────┘
      └──────┬─────────────┘
             ▼
      ┌───────────┐
      │ Selector  │  (AD-AGENT) — now receives Router's ranked list as a strong prior
      └─────┬─────┘
            ▼
      ┌──────────────┐
      │ Code Generator│  (AD-AGENT) — PyOD / TSLib pipeline code
      └──────┬───────┘
             ▼
      ┌───────────┐
      │ Reviewer  │  (AD-AGENT) — static validation + debug loop
      └─────┬─────┘
            ▼
      ┌───────────┐
      │ Evaluator │  (AD-AGENT) — VUS-PR (primary), F1, per-range metrics
      └─────┬─────┘
            ▼
      ┌───────────┐
      │ Optimizer │  (AD-AGENT) — iterate configs
      └─────┬─────┘
            ▼
      ┌───────────┐
      │ Explainer │  NEW — natural-language summaries of flagged anomalies (downstream, not in detection loop)
      └───────────┘
```

## 3. New Agents (the contribution)

### 3.1 Profiler Agent
**Role:** convert raw series into a structured, reproducible `ProfileDict`.

**Core API:** `profile_dataset(df) -> ProfileDict`

**Features extracted:**
- `length` — number of observations
- `sampling_freq` — inferred sampling frequency
- `missing_ratio` — fraction of missing values
- `n_dims` — univariate vs. multivariate
- `dominant_periods` — via autocorrelation + FFT spectral estimation
- `trend_strength` — via STL decomposition
- `burstiness` — variance-to-mean ratio of inter-arrival intensities
- `label_ratio` — anomaly prevalence if labels available
- `domain_tag` — `{energy, generic, network}`

**LLM role:** *post hoc* only — translate the numeric profile into a human-readable summary for the experiment log. The LLM does **not** influence routing.

### 3.2 Windowing Agent
**Role:** set temporal context from Profiler output.
**Outputs:** `window_size`, `stride`, `window_type ∈ {sliding, tumbling}`.
**Inputs used:** dominant periods, length, sampling frequency.

### 3.3 Router Agent
**Role:** deterministic mapping `ProfileDict → ranked list of model families`.

**Policy v1 (rule-based, auditable pure Python):**
- Strong seasonality → Prophet, SARIMA (forecasting-based)
- High-dim reconstruction regime → Autoencoder, USAD (reconstruction-based)
- Irregular low-dim → Isolation Forest, One-Class SVM (representation/statistical)

Rules are grounded in TAB (Hu et al., 2025) and TSB-AD (Paparrizos et al., 2024) findings. The policy is a pure function: no LLM call, fully reproducible, fully auditable.

### 3.4 Explainer Agent
**Role:** generate natural-language justifications for flagged anomalies.
**Position:** *downstream consumer* of detection output — not in the detection loop (follows the latency-separation pattern from Anomaly-Agent, IEEE 2025).
**NIDS extension:** augments prompts with structured CTI context (eX-NIDS pattern).

## 4. Data Contracts

### ProfileDict (Profiler → Router/Windowing/Explainer)
```python
{
  "length": int,
  "sampling_freq": str,           # e.g., "1min", "1h"
  "missing_ratio": float,         # [0, 1]
  "n_dims": int,
  "dominant_periods": list[int],  # in samples
  "trend_strength": float,        # [0, 1], STL-based
  "burstiness": float,            # var/mean of inter-arrival intensity
  "label_ratio": float | None,
  "domain_tag": Literal["energy", "generic", "network"],
  "nl_summary": str               # LLM-generated, logging only
}
```

### WindowSpec (Windowing → Selector)
```python
{"window_size": int, "stride": int, "window_type": Literal["sliding", "tumbling"]}
```

### RouterOutput (Router → Selector)
```python
{
  "ranked_families": list[str],   # ordered candidate model families
  "rationale": list[str],         # one rule-trace entry per candidate
}
```

## 5. Datasets & Evaluation

**Primary benchmark:** TSB-AD (Paparrizos et al., 2024) — 1,070 series, 40 datasets.
**Primary metric:** VUS-PR (threshold-invariant, per TSB-AD recommendation).
**Complementary:** TimeSeAD recall-consistent protocol for multivariate deep models.
**Domain datasets:**
- PG&E energy (Zenodo) — seasonal regime
- One bursty/irregular TSB-AD series — unstructured regime
- CICIDS2017 — NIDS pilot (per-host, per-minute flow-count + byte-volume aggregation)

## 6. Experimental Conditions

For every dataset, three conditions are compared:
1. **Fixed baseline** — the single best model from prior benchmarks.
2. **Vanilla AD-AGENT** — unmodified pipeline (no Profiler/Router).
3. **AdaptiMAS** — full Profiler + Router pipeline.

**Ablations:** disable Profiler-only, disable Router-only, replace Router with LLM-based selection.

## 7. Research Gaps Addressed

1. **No principled data-driven selection** in existing multi-agent TSAD → explicit Profiler + rule-based Router.
2. **No cross-domain design objective** in existing MAS → domain-agnostic feature vector + domain tag.
3. **No LLM-centered NIDS controller** (called out as open problem by Yang et al., 2025; Ferrag et al., 2025) → NIDS pilot + planned full case study.

## 8. Out of Scope (v1)

- Novel base detection algorithms (we reuse PyOD/TSLib via AD-AGENT).
- LLM fine-tuning.
- Learned (non-rule-based) routing policies — reserved for v2.
- NIDS-specific architectural changes in the pilot phase (scope-creep guard).
- Sensitivity analysis of flow-to-series mapping choices — deferred to the second paper.
