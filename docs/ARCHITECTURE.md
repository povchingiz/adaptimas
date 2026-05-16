# AdaptiMAS — Architecture

A domain-adaptive multi-agent framework for time-series anomaly detection, analysis,
and forecasting. Input: any DataFrame with a timestamp and target column.
Output: decomposition, forecast, confirmed anomalies, agent debate log, plain-English
consensus report.

AdaptiMAS extends the AD-AGENT backbone (Yang et al., 2025) with an explicit,
deterministic **Profiler → Router** stage and a full **agent consensus grid** that
replaces implicit LLM-based model selection with a reproducible, data-driven pipeline
where agents communicate, challenge each other, and reflect before issuing a verdict.

---

## 1. Design Premise

No single TSAD algorithm wins across all datasets (Hu et al., 2025; Paparrizos et al., 2024).
Performance is conditioned on seasonality, trend strength, dimensionality, sampling rate,
and anomaly density. AdaptiMAS therefore:

1. Profiles the data into an explicit numeric feature vector (deterministic, no LLM).
2. Routes that vector to ranked candidate detectors via a transparent rule-based policy.
3. Runs Analysis and Anomaly agents in parallel; agents debate over shared evidence.
4. Reflects on output quality and retries if the anomaly rate is unreasonable.
5. Uses the LLM only where language reasoning is a strength: interpretation and explanation
   — never as a base detector (cf. Houssel et al., 2024).

---

## 2. Agent Topology

```
Input: DataFrame + timestamp_col + target_col
              │
              ▼
      ┌───────────────┐
      │   PROFILER    │  deterministic — always runs first
      │               │  → ProfileDict: periods, trend, stationarity,
      │               │    burstiness, n_dims, freq, domain_tag
      └──────┬────────┘
             │  ProfileDict drives all routing below
      ┌──────┴──────────────────────────┐
      ▼                                 ▼
┌──────────────┐               ┌─────────────────┐
│  ANALYSIS    │               │  ANOMALY AGENT  │
│  AGENT       │               │                 │
│              │               │  selects from:  │
│  - STL decom │               │  stl_resid      │
│  - ADF test  │               │  ECOD (PyOD)    │
│  - Changepts │               │  HBOS (PyOD)    │
│  - AutoARIMA │               │  IForest (PyOD) │
│    forecast  │               │  STUMPY discord │
│  - detector  │               │  (always 2,     │
│    hint      │               │   ensembled)    │
└──────┬───────┘               └────────┬────────┘
       │                                │
       └──────────────┬─────────────────┘
                      ▼
              ┌───────────────┐
              │    DEBATE     │  cross-agent challenge
              │               │  Anomaly candidates checked against
              │               │  Analysis forecast CI:
              │               │  score≥0.95          → CONFIRMED
              │               │  0.80–0.95 inside CI → UNCERTAIN
              │               │  <0.80 inside CI     → DISMISSED
              └──────┬────────┘
                     ▼
              ┌───────────────┐
              │ QUALITY CHECK │  reflection loop
              │               │  rate > 10% → RETRY (raise threshold)
              │               │  rate < 0.01% → RETRY (lower threshold)
              │               │  max 2 retries, then ESCALATE
              └──────┬────────┘
                     ▼
              ┌───────────────┐
              │ ORCHESTRATOR  │  owns the run
              │               │  - normalises input once at entry
              │               │  - dispatches all agents
              │               │  - reads message log
              │               │  - publishes ConsensusResult
              └──────┬────────┘
                     ▼
              ┌───────────────┐
              │   EXPLAINER   │  runs last, reads full SystemState
              │               │  template-based summary (LLM hook ready)
              └───────────────┘
```

For paper comparison, AdaptiMAS is also wired into AD-AGENT's pipeline:

```
Raw series → Processor (AD-AGENT) → Profiler → Windowing + Router
→ Selector (AD-AGENT, receives Router ranked list as prior)
→ Code Generator → Reviewer → Evaluator → Optimizer
→ Explainer (downstream, not in detection loop)
```

---

## 3. Agents — Implementation Status

### 3.1 Profiler Agent
**Status: implemented** (`adaptimas.ipynb` §4)

**Core API:** `profile_dataset(df, domain_tag) -> ProfileDict`

**Features extracted:**
- `length` — number of observations
- `sampling_freq` — inferred pandas offset alias
- `missing_ratio` — fraction NaN [0,1]
- `n_dims` — univariate vs. multivariate (picks highest-variance dim as proxy)
- `dominant_periods` — ACF peak prominence, cross-validated against FFT power peaks
- `trend_strength` — Hyndman STL definition: `1 - Var(resid)/Var(resid+trend)` ∈ [0,1]
- `burstiness` — `Var(|diff|) / Mean(|diff|)`; known to misfire on smooth ramp series
- `label_ratio` — anomaly prevalence; None if unlabeled
- `domain_tag` — `{energy, generic, network}`
- `nl_summary` — LLM-generated logging string; never used for routing

**Known issue:** burstiness = 48.4 on the energy dataset due to sharp daily load ramps.
Metric conflates structured transitions with true bursts. To be addressed in Phase 4.

### 3.2 Windowing Agent
**Status: implemented** (`adaptimas.ipynb` §5)

**Core API:** `window_spec(profile) -> WindowSpec`

Rules:
- Dominant period P exists: `window_size = 2P`, `stride = P//4`
- No period: `window_size = min(128, length//20)`, `stride = ws//4`
- Hard cap: `window_size ≤ MAX_WINDOW_FRACTION × length` (0.10)
- `window_type`: sliding if `length ≥ 4×ws`, else tumbling

### 3.3 Router Agent
**Status: implemented** (`adaptimas.ipynb` §6)

**Core API:** `route(profile) -> RouterOutput`

Policy v1 rules (grounded in TAB / TSB-AD benchmark findings, ADR-003):

| Rule | Condition | Effect |
|---|---|---|
| R1 | dominant period present OR trend_strength ≥ 0.6 | prepend prophet, sarima |
| R2 | n_dims ≥ 5 | prepend autoencoder, usad |
| R3 | burstiness ≥ 2.0 OR no dominant period | append iforest, ocsvm |
| R4 | nothing ranked yet | append iforest (universal fallback) |

Every decision emits a rationale string. Rules fire in order; output is deduplicated.

### 3.4 Analysis Agent
**Status: implemented** (`adaptimas.ipynb` §10)

**Core API:** `run_analysis_agent(state) -> AnalysisResult`

Steps (always in order):
1. STL decomposition (period = dominant_periods[0])
2. ADF stationarity test
3. Ruptures PELT changepoint detection (l2 cost, jump=10, BIC-style penalty)
4. AutoARIMA forecast — last 2000 points, season_length capped at 24, horizon = min(2×period, 48)

Emits `detector_hint` to Orchestrator:
- forecastability > 0.6 and period exists → `stl_resid+ecod`
- stationary and no period → `iforest`
- n_dims ≥ 5 → `ecod`
- else → `hbos+iforest`

### 3.5 Anomaly Agent
**Status: implemented** (`adaptimas.ipynb` §11)

**Core API:** `run_anomaly_agent(state, retry_count, forced_threshold) -> AnomalyResult`

Always runs two detectors and ensembles their scores (mean):

Detector A (from hint):
- `stl_resid` — `|resid| / (IQR/2)`, normalised to [0,1]
- `HBOS` — histogram-based (PyOD)
- `ECOD` — empirical CDF (PyOD, parameter-free)

Detector B (from profile):
- `IForest` — if iforest in hint
- `STUMPY` — matrix profile discord, capped at last 3000 points
- `ECOD` — fallback

Threshold: 95th percentile of ensemble scores, raised by 2pp per retry.

### 3.6 Debate
**Status: implemented, calibration in progress** (`adaptimas.ipynb` §12, tuning §27b)

Cross-agent challenge using Analysis Agent's STL residual CI as evidence:
- CI = trend + seasonal + [2.5th, 97.5th percentile of residuals]
- Default: CONFIRM_THRESHOLD = 0.95; UNCERTAIN_THRESHOLD = 0.80
- Each dismissal logged as a CHALLENGE → RESPONSE message exchange

**Confirmed issue (Phase 4 results):** Default thresholds are too conservative. On both
energy and bursty benchmarks, AdaptiMAS underperforms all fixed baselines (energy: 0.564
vs ECOD 0.748; bursty: 0.268 vs ETS 0.924). The Debate loop dismisses genuine anomalies
because the STL forecast CI is wide enough to contain most injected anomalies. Ablation
evidence: disabling Profiler+Router *improves* VUS-PR to 0.743 on energy, confirming that
the detection stage is sound but Debate aggressively filters correct detections.

**Tuning approach (§27b):** Grid search over `CONFIRM_THRESHOLD × UNCERTAIN_THRESHOLD ×
CI_BAND` using `fast_debate()` — a pure function that re-runs only the debate logic on
pre-computed `SystemState`, avoiding full pipeline re-execution. Best parameters applied
in §27c via monkey-patch of `run_debate` for a tuned vs baseline comparison.

### 3.7 Quality Check
**Status: implemented** (`adaptimas.ipynb` §12)

Reflection loop: evaluates post-debate confirmed anomaly rate.
- rate > 10%: RETRY with threshold × 1.3
- rate < 0.01% (on series ≥ 500 pts): RETRY with threshold × 0.7
- max 2 retries; ESCALATE to Orchestrator after that

### 3.8 Orchestrator
**Status: implemented** (`adaptimas.ipynb` §13)

**Core API:** `run_orchestrator(df, timestamp_col, target_col, domain_tag) -> SystemState`

Normalises target column to "value" once at entry. Dispatches Analysis and Anomaly agents,
runs Debate, runs Quality Check loop, publishes ConsensusResult.
Full agent conversation accessible via `state.messages` and `state.print_conversation()`.

### 3.9 Explainer
**Status: partial** (`adaptimas.ipynb` §14)

Template-based plain-English summary. LLM API hook is stubbed — replace
`run_explainer()` body with an Anthropic/OpenAI call to wire a real LLM.
Consumes the full SystemState; never gates or re-ranks detections (ADR-006).

---

## 4. Data Contracts

### AgentMessage (inter-agent communication)
```python
@dataclass
class AgentMessage:
    sender:   str    # orchestrator | analysis | anomaly | quality | explainer
    receiver: str    # agent name or "all"
    type:     str    # TASK | RESULT | CHALLENGE | RESPONSE | RETRY | ESCALATE | CONSENSUS
    content:  dict   # structured payload
    ts:       float  # unix timestamp
```

### ProfileDict (Profiler → all agents)
```python
@dataclass(frozen=True)
class ProfileDict:
    length: int
    sampling_freq: str
    missing_ratio: float
    n_dims: int
    dominant_periods: tuple[int, ...]
    trend_strength: float
    burstiness: float
    label_ratio: Optional[float]
    domain_tag: Literal["energy", "generic", "network"]
    nl_summary: str   # logging only
```

### AnalysisResult (Analysis Agent → Debate)
```python
@dataclass
class AnalysisResult:
    stl_trend, stl_seasonal, stl_resid: np.ndarray
    changepoints: list[int]
    forecast_values, forecast_lo, forecast_hi: np.ndarray
    horizon: int
    adf_pvalue: float
    is_stationary: bool
    forecastability: float   # R² of STL on original series
    detector_hint: str
```

### AnomalyResult (Anomaly Agent → Debate)
```python
@dataclass
class AnomalyResult:
    detector_used: str
    scores: np.ndarray       # one score per observation [0,1]
    candidates: list[int]
    threshold: float
    retry_count: int
```

### ConsensusResult (Orchestrator → Explainer → output)
```python
@dataclass
class ConsensusResult:
    confirmed: list[int]     # debated and agreed anomalous
    uncertain: list[int]     # inside CI but score high — needs review
    dismissed: list[int]     # challenged and dropped
    anomaly_rate: float
    summary: str             # plain-English (filled by Explainer)
```

### SystemState (shared mutable state)
```python
@dataclass
class SystemState:
    run_id: str
    df: pd.DataFrame
    ts_col, val_col, domain_tag: str
    profile: ProfileDict | None
    analysis: AnalysisResult | None
    anomalies: AnomalyResult | None
    consensus: ConsensusResult | None
    messages: list[AgentMessage]
    status: str   # init | profiling | running | debating | consensus | failed
```

---

## 5. Datasets & Evaluation

**Real dataset (loaded):**
- Zenodo 17085273 — hourly electrical load with 5-site Temp+GHI covariates.
  Train: Years 1–2 (17,544h). Test: Year 3 (8,760h). No missing values.
  Confirmed periods: 336h (bi-weekly), 24h (daily), 168h (weekly).
  Unlabeled — anomalies will be injected synthetically for benchmark evaluation.

**Second dataset (synthetic bursty — D.4):**
- Synthetic Brownian motion with Poisson-rate spike bursts (~0.5% anomaly density, 6σ
  severity, n=5000). Falls back from `data/bursty.csv` (real TSB-AD series, if provided)
  to synthetic generation. Frozen to `data/benchmark_bursty.npz`. Router correctly selects
  different detectors (iforest/ocsvm) vs energy (prophet/sarima).

**Primary benchmark:** TSB-AD (Paparrizos et al., 2024) — 1,070 series, 40 datasets.
**Primary metric:** VUS-PR (threshold-invariant).
**Complementary:** TimeSeAD recall-consistent protocol for multivariate deep models.
**NIDS pilot:** CICIDS2017 — macro-F1 + per-attack-type F1.

---

## 6. Experimental Conditions

For every dataset, 6 conditions will be compared:

| # | Condition | Detector | Notes |
|---|---|---|---|
| 1 | SARIMA (fixed baseline) | SARIMA residuals > 3σ | classical forecasting |
| 2 | Prophet (fixed baseline) | Prophet residuals > 3σ | handles seasonality well |
| 3 | TimesFM zero-shot | TimesFM residuals | Google 2024 foundation model |
| 4 | Vanilla AD-AGENT | LLM-selected | no Profiler/Router |
| 5 | AdaptiMAS (no debate) | adaptive, no cross-agent challenge | ablation |
| 6 | AdaptiMAS (full) | adaptive + debate + quality check | full system |

**Ablations (additional):** Profiler disabled, Router disabled, Quality Check disabled,
Router replaced with LLM selection.

**Key hypothesis:** AdaptiMAS outperforms fixed baselines on the bursty dataset
(where Prophet/SARIMA collapse) while remaining competitive on the seasonal energy
dataset. This validates the routing contribution.

**Status (Colab run, default thresholds):** Hypothesis NOT yet confirmed. AdaptiMAS
underperforms all baselines on both datasets due to over-aggressive Debate dismissal.
Debate threshold tuning (D.8) is expected to close the gap. Ablations confirm the
detection stage itself is competitive (no_profiler_no_router ablation = 0.743 on energy).

---

## 7. Research Gaps Addressed

1. **No principled data-driven selection** in existing multi-agent TSAD → explicit
   Profiler + rule-based Router replacing LLM implicit priors (Yang et al., 2025).
2. **No cross-agent debate mechanism** in existing TSAD frameworks → Debate + Quality
   Check reflection loop producing a verified, rate-bounded consensus.
3. **No cross-domain design objective** in existing MAS → domain-agnostic ProfileDict
   + domain_tag enabling energy/network/generic routing from the same codebase.
4. **No LLM-centered NIDS controller** (open problem per Yang et al., 2025; Ferrag
   et al., 2025) → NIDS pilot + planned full case study in Paper 2.

---

## 8. Out of Scope (v1)

- Novel base detection algorithms (reuse PyOD/TSLib/statsforecast).
- LLM fine-tuning.
- Learned routing policies — reserved for v2 (RAMSeS/MSAD direction).
- NIDS-specific architectural changes in the pilot phase.
- Sensitivity analysis of flow-to-series mapping choices — deferred to Paper 2.
- Burstiness metric redesign — flagged as known issue, addressed in Phase 4 discussion.
