<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# no. give it all recent discussion in long md message, writing all details, literature review and in-text citations with sources in bibliography AND roadmap plan

Here is the full document:

***

# AdaptiMAS: A Domain-Adaptive Multi-Agent Framework for Time-Series Anomaly Detection — Research Plan and Literature Review

## 1. Introduction and Motivation

Time-series anomaly detection (TSAD) is a foundational problem across critical domains including energy systems, industrial operations, cybersecurity, and cloud infrastructure monitoring. The central challenge in TSAD is not the absence of detection algorithms — the literature is rich with methods — but rather the difficulty of selecting the right algorithm, the right temporal window, and the right evaluation strategy given the specific characteristics of a target dataset. Recent comprehensive benchmarking studies have demonstrated conclusively that no single model achieves superior performance across all datasets and anomaly types (Hu et al., 2025; Paparrizos et al., 2024). The performance of any given detector is strongly conditioned on dataset properties such as seasonality, trend strength, dimensionality, sampling frequency, and anomaly density. This motivates the core premise of our research: instead of engineering a new detection algorithm, we propose building an intelligent framework that profiles incoming time-series data and routes it to the most suitable detection strategy — a Profiler and Router embedded within a multi-agent architecture.[^1][^2]

The emergence of Large Language Models (LLMs) and multi-agent system (MAS) architectures has opened an entirely new paradigm for automating complex analytical pipelines. Yang et al. (2025) introduced AD-AGENT, the most directly relevant prior work, which deploys a chain of specialized agents — Processor, Selector, Code Generator, Reviewer, Evaluator, and Optimizer — to translate natural language task descriptions into fully executable anomaly detection pipelines. While AD-AGENT represents a significant step forward, it delegates model selection entirely to LLM reasoning without any explicit representation of data characteristics. This creates a fundamental brittleness: the quality of the model choice depends on the quality of the language model's internal priors rather than on principled, reproducible analysis of the data itself. Our proposed framework, AdaptiMAS, directly addresses this gap by introducing a structured Profiler agent that converts raw time-series data into an explicit feature vector, and a Router agent that maps this vector to ranked model families through a transparent, verifiable function.[^3][^4]

The relevance of this research extends beyond the general TSAD setting. Network Intrusion Detection Systems (NIDS) represent a particularly critical downstream application domain. Recent surveys of LLMs in cybersecurity (Yang et al., 2025) have explicitly identified the absence of an adaptive multi-agent controller for NIDS pipelines as a major open problem, calling for the development of LLM-centered orchestration frameworks capable of coordinating traditional detection models, managing alert generation, and producing human-interpretable explanations. Our research positions AdaptiMAS as a direct response to this call, with the general TSAD framework serving as the first paper and a dedicated NIDS case study as the planned second contribution.[^5][^6]

## 2. Background: Time-Series Anomaly Detection

### 2.1 Taxonomy of Anomaly Types and Detection Paradigms

A foundational understanding of the anomaly detection landscape is necessary before designing any adaptive routing system. Boniol et al. (2024) provide a comprehensive decade-long review of TSAD, establishing a process-centric taxonomy that organizes methods along the pipeline stages of preprocessing, detection, scoring, and post-processing. Their review identifies three core anomaly types that any robust TSAD system must address: point anomalies, where individual observations deviate sharply from expected values; contextual anomalies, where values are normal globally but abnormal given local temporal context; and collective anomalies, where a sequence of observations is anomalous as a group but individual points may appear normal. This taxonomy is critical for our Profiler agent design, as identifying the likely anomaly type from data characteristics directly constrains the model families that are appropriate for routing.[^7]

Darban et al. (2024) provide a complementary taxonomy of deep learning methods for TSAD, distinguishing between forecasting-based models that flag anomalies as large deviations from predicted values, reconstruction-based models that identify anomalies through high reconstruction error, and representation-based methods that embed time-series into latent spaces and detect anomalies as outliers. Each paradigm carries distinct assumptions about the nature of normality in the data, and our Router agent must account for which assumption is most plausible given the Profiler's extracted characteristics. For instance, forecasting-based detection is highly effective when the series exhibits strong and stable seasonality, whereas reconstruction-based approaches are more robust when normality is harder to define through a simple periodic pattern.[^8][^9]

Liu et al. (2024) in their VLDB tutorial provide an overview of both classical and modern TSAD approaches, emphasizing the evolution from ARIMA-based statistical methods and isolation forest-style ensemble methods toward transformer-based deep learning architectures. Their analysis reinforces the conclusion that the choice between statistical, machine learning, and deep learning paradigms is not merely a question of model sophistication — it depends critically on series length, sampling rate, label availability, and domain-specific noise characteristics. This further validates the need for the explicit Profiler step in our architecture.[^10]

### 2.2 Evaluation Challenges

Beyond model selection, evaluation itself presents significant methodological complexity in TSAD. Müller et al. (2025) catalog the open challenges facing the TSAD community, identifying flawed benchmark datasets, inconsistent evaluation metrics, lack of standardized preprocessing protocols, and the conflation of point-level and range-level evaluation as persistent problems . Their analysis is directly relevant to our framework design because it implies that a robust TSAD pipeline must include not only adaptive model selection but also adaptive metric selection — a decision that our Router agent can additionally inform based on the label structure and anomaly type inferred by the Profiler.

Schmidl et al. (2022) earlier conducted a systematic large-scale evaluation of TSAD algorithms and metrics, highlighting how the choice of evaluation metric drastically changes the relative ranking of methods . Specifically, the commonly used point-adjusted F1 score was shown to inflate the apparent performance of many detectors by rewarding partial detection of anomalous ranges. These insights motivate our decision to adopt the VUS-PR metric introduced by the TSB-AD benchmark as our primary evaluation criterion for general TSAD experiments, as described in Section 5.

## 3. Benchmark Datasets and Evaluation Protocols

### 3.1 TAB: Unified Benchmarking

Hu et al. (2025) introduce the Time Series Anomaly Detection Benchmark (TAB), a large-scale evaluation suite covering 29 multivariate and 1,635 univariate series spanning industrial, medical, server, and environmental domains. TAB evaluates more than 30 TSAD methods under a unified pipeline with controlled preprocessing, enabling fair head-to-head comparison. The central finding is that no single method consistently dominates — rather, the winning method varies substantially across datasets, and dataset characteristics such as temporal regularity, noise level, and anomaly density are the primary predictors of which method performs best. This result is the empirical cornerstone of our research hypothesis: an adaptive profiling and routing system can achieve superior average performance compared to any fixed model choice.[^11][^1]

### 3.2 TSB-AD: Reliable Evaluation Infrastructure

Paparrizos et al. (2024) address deeper problems in TSAD benchmarking by introducing TSB-AD, a curated collection of 1,070 time series drawn from 40 heterogeneous public datasets, with careful attention to dataset integrity, label quality, and evaluation metric validity. TSB-AD introduces the Volume Under the Surface of Precision-Recall curves (VUS-PR) as a robust metric that accounts for the continuous threshold behavior of anomaly scores and is invariant to the specific threshold choice, addressing a known weakness of fixed-threshold F1 evaluation. We adopt TSB-AD as our primary benchmark source and VUS-PR as our primary metric for the general TSAD experiments in this work, following the recommendation of their authors. The TSB-AD codebase and all datasets are openly available on GitHub, enabling full reproducibility of our pipeline comparisons.[^12][^13]

### 3.3 TimeSeAD: Multivariate Deep TSAD Evaluation

Complementing TSB-AD, Wagner et al. (2023) introduce TimeSeAD, a benchmarking framework specifically designed for deep multivariate TSAD methods . TimeSeAD critiques the widely used SWaT, WADI, MSL, and SMAP datasets for containing severe label inconsistencies, and proposes a recall-consistent evaluation protocol that corrects for the systematic over-reporting of anomaly detection performance. While our primary experiments rely on TSB-AD, TimeSeAD provides the evaluation vocabulary for multivariate deep models that may appear in our Router's ranked candidate list, and we adopt their protocol conventions when evaluating reconstruction-based models on the PG\&E energy dataset.

## 4. Multi-Agent and LLM-Assisted Anomaly Detection

### 4.1 AD-AGENT: The Direct Predecessor

The work most directly related to our proposed framework is AD-AGENT, introduced by Yang et al. (2025). AD-AGENT is a multi-agent system in which a Processor agent standardizes raw data, an Info Miner agent gathers contextual knowledge from documentation, a Selector agent proposes a detection algorithm, a Code Generator agent writes executable detection code using PyOD and TSLib, a Reviewer agent validates and debugs the code, an Evaluator agent measures performance, and an Optimizer agent iterates over configurations to improve results. AD-AGENT demonstrates that LLM-orchestrated pipelines can automate the full anomaly detection workflow end-to-end without human intervention.[^4][^3]

However, AD-AGENT has a critical structural limitation that our work directly addresses: the Selector agent chooses a detection algorithm based on LLM reasoning over the natural language task description, without any explicit numeric representation of the dataset's statistical characteristics. This means that two datasets with entirely different temporal structures — one strongly seasonal, one highly irregular — would receive the same model recommendation if they were described in similar natural language terms. Our Profiler and Router agents replace this implicit, language-model-dependent selection step with an explicit, reproducible, data-driven profiling and mapping function. This architectural change is the central methodological contribution of AdaptiMAS.

### 4.2 LLM-Assisted Anomaly Detection at Industrial Scale

Jha et al. (2025) describe a deployed LLM-assisted anomaly detection service developed at IBM for site reliability engineers. Their system uses LLMs to model system components, propose relevant metrics, and select detection strategies from a curated library of methods including regression, mixture models, and semi-supervised detectors. The system has been deployed with over 500 users and has processed more than 200,000 API calls per year, demonstrating that LLM-assisted TSAD is not merely a research curiosity but a practically viable approach at enterprise scale. Their architecture is closer to a single-LLM advisory system than a true multi-agent pipeline, but it provides strong empirical evidence for the industrial relevance of the detection strategy our framework formalizes.[^14][^15]

### 4.3 Memory-Augmented and Edge-Deployed LLM Agents

Recent work has extended LLM-based anomaly detection to resource-constrained and distributed environments. An IEEE 2025 paper on Anomaly-Agent proposes a memory-augmented, edge-deployed autonomous LLM agent for IoT and industrial IoT anomaly detection that integrates local lightweight detectors with an LLM reasoning layer for explanation generation. The architecture separates low-latency detection from higher-latency explanation, a design pattern we incorporate into AdaptiMAS by assigning the Explainer agent as a downstream consumer of detection results rather than a participant in the detection loop itself.[^16]

## 5. Network Intrusion Detection: Domain-Specific Context

### 5.1 Foundations of LLM-Based NIDS

Yang et al. (2025) provide a comprehensive survey of large language model applications in network intrusion detection systems, covering foundational architectures, implementation strategies, and future research directions. They distinguish between intelligent NIDS, which apply deep learning for pattern recognition, and cognitive NIDS, which integrate LLMs for reasoning, explanation, and decision orchestration. Critically, they identify the LLM-centered controller — an agent that coordinates multiple detection sub-models, manages alert correlation, and produces natural language summaries — as the most important open research direction in this field. Our AdaptiMAS framework, when applied to NIDS, is precisely such a cognitive, LLM-orchestrated controller. This survey provides the strongest strategic justification for our planned NIDS case study as a second paper.[^6][^5]

### 5.2 LLMs as Detectors vs. Explainers in NIDS

Houssel et al. (2024) conduct an empirical evaluation of GPT-4 and LLaMA3 as NIDS classifiers on NetFlow data. Their results show that zero-shot LLMs achieve poor raw detection performance, frequently misclassifying benign flows as attacks and vice versa, particularly for subtle or low-volume attack patterns. However, when used in an explanation mode — given a flagged flow and asked to generate a natural language justification — the same models produce high-quality, contextually accurate explanations that security analysts find actionable. This finding has direct implications for our architecture: we do not use the LLM as a base detector in AdaptiMAS. Instead, the LLM serves as the Profiler's interpreter, the Router's policy, and the Explainer's generator — roles where its language understanding and reasoning capabilities are genuine strengths rather than liabilities.[^17]

### 5.3 Explainability Frameworks for NIDS

The eX-NIDS framework (2025) demonstrates how augmenting LLM prompts with structured cyber threat intelligence (CTI) knowledge enables significantly more accurate and actionable explanations of flagged network events. eX-NIDS wraps an existing NIDS backend with an LLM explanation layer, using retrieved CTI context to ground the LLM's output in known attack patterns and reduce hallucination. This is a useful architectural reference for our Explainer agent in the NIDS pilot study — specifically the insight that prompt augmentation with domain-specific structured knowledge substantially improves explanation quality without requiring model fine-tuning.[^18]

Transformers and LLMs for efficient intrusion detection systems are further surveyed by Ferrag et al. (2025), who provide a broad taxonomy of transformer-based IDS architectures spanning traditional networks, IoT, cloud, software-defined networking, and autonomous vehicles. Their taxonomy reveals that the majority of existing work applies transformers as static classifiers trained on fixed flow-level features, and that no existing system incorporates a multi-agent controller for dynamic model selection or adaptive preprocessing — another explicit gap that our NIDS case study will address.[^19]

### 5.4 NIDS Datasets: Engineering Considerations

The CICIDS2017 and CSE-CIC-IDS2018 datasets from the Canadian Institute for Cybersecurity are the most widely used public benchmarks in NIDS research . These datasets contain labeled network flow records for a range of attack types including DDoS, brute force, port scans, and web attacks. A critical engineering challenge for our framework is converting these flow records into time-series windows suitable for TSAD methods. Unlike natively temporal data such as sensor readings, flow records are event-driven and require deliberate aggregation decisions: window size, stride, aggregation function, and the granularity at which to group flows (per host, per subnet, or globally) all affect the resulting series properties. These choices are non-trivial and have been shown to affect detection performance substantially. In our NIDS pilot study, we will explicitly define one simple mapping (per-host, per-minute aggregation of flow count and byte volume) and assess AdaptiMAS performance under this mapping, treating the sensitivity to mapping choice as a future research question.

## 6. Research Gap and Positioning of AdaptiMAS

Drawing together the literature reviewed above, we identify the following key gaps that AdaptiMAS directly addresses:

First, existing TSAD benchmarks demonstrate that adaptive model selection is necessary but no existing framework provides a principled, data-driven mechanism for it. AD-AGENT automates pipelines but uses implicit LLM priors for selection rather than an explicit profile of the data (Yang et al., 2025; Hu et al., 2025; Paparrizos et al., 2024).[^2][^1][^3]

Second, existing multi-agent anomaly detection systems do not cross domain boundaries in a principled way. They are either designed for a specific domain (cloud ops, IoT, NIDS) or for generic tabular/time-series data, but none explicitly models domain crossing as a design objective or tests routing policies across heterogeneous temporal data regimes (Jha et al., 2025; Boniol et al., 2024).[^7][^14]

Third, the NIDS literature has explicitly identified LLM-centered controllers as an open problem but no concrete multi-agent system has been proposed and evaluated in this domain (Yang et al., 2025; Ferrag et al., 2025).[^5][^19]

AdaptiMAS addresses all three gaps through a single coherent architecture: a Profiler agent that converts raw time-series into a structured, domain-agnostic feature vector; a Router agent that maps this vector to ranked model families via a transparent, verifiable policy; a Windowing agent that sets temporal context; and an Explainer agent that generates natural language summaries of flagged anomalies. The system is built on top of the AD-AGENT backbone and extends it with deterministic, reproducible profiling and routing.

## 7. Proposed Roadmap

### Phase 1 — Foundation and Environment Setup (Weeks 1–2)

The first phase establishes the experimental infrastructure. This involves cloning the AD-AGENT repository and reproducing their published results on at least one standard TSAD dataset to confirm environment compatibility. Two datasets from the TSB-AD benchmark are selected: one with strong and regular seasonality (to represent the periodically structured regime) and one with irregular or bursty behavior (to represent the unstructured regime). The PG\&E energy dataset from Zenodo is downloaded, inspected, and profiled manually to confirm the presence of daily and weekly periodicities. All datasets are converted to a unified internal format with standardized timestamp, value, and label columns.

### Phase 2 — Profiler Agent (Weeks 3–5)

The Profiler agent is built as a deterministic statistical analysis module wrapped in a thin LLM interface. The core profiling function, `profile_dataset(df) -> ProfileDict`, computes the following features: series length, sampling frequency, missing value ratio, number of dimensions, dominant seasonal periods (via autocorrelation analysis and FFT-based spectral estimation), trend strength (via STL decomposition), burstiness coefficient (variance-to-mean ratio of inter-arrival intensities), anomaly label ratio if labels are available, and a domain tag (energy, generic, or network). The LLM wrapper interprets this feature vector and generates a concise natural language summary for logging and explainability purposes. Importantly, the LLM does not contribute to any downstream decision — it only translates the numeric profile into human-readable text for the experiment log.

### Phase 3 — Windowing and Router Agents (Weeks 6–8)

The Windowing agent takes the seasonality and length features from the Profiler output and returns a set of temporal context parameters: recommended window size, stride length, and whether sliding or tumbling windows should be used. The Router agent takes the full profile vector and maps it to a ranked list of model family candidates using an explicit, document-transparent routing policy. In version one of this policy, routing is rule-based: seasonal high-strength series are routed toward Prophet and SARIMA first, high-dimensional reconstruction problems toward Autoencoder and USAD, irregular low-dimensional series toward Isolation Forest and One-Class SVM. These rules are directly grounded in the TAB and TSB-AD benchmark findings (Hu et al., 2025; Paparrizos et al., 2024). The routing policy is written as a pure Python function with documented decision logic, making it fully auditable and reproducible without requiring any LLM call.[^1][^12]

### Phase 4 — Integration and Main Experiments (Weeks 9–12)

The Profiler, Windowing, and Router agents are integrated into the AD-AGENT pipeline. The modified flow becomes: Processor → Profiler → (Windowing + Router) → Selector → Code Generator → Reviewer → Evaluator. The Selector agent now receives the Router's ranked candidate list as a strong prior rather than beginning from an open-ended reasoning step. Main experiments compare three conditions across all datasets: (1) the best fixed single model identified by prior benchmarks as a strong baseline, (2) vanilla AD-AGENT without Profiler or Router, and (3) AdaptiMAS with the full Profiler and Router pipeline. An ablation study further isolates the contribution of each new agent by disabling them individually. Primary evaluation metric is VUS-PR for general TSAD datasets following Paparrizos et al. (2024), and macro-F1 alongside per-attack-type F1 for the NIDS pilot.[^12]

### Phase 5 — NIDS Pilot (Weeks 13–14, Strictly Bounded)

A single NIDS dataset — CICIDS2017 — is processed using the per-host, per-minute aggregation mapping described in Section 5.4 . AdaptiMAS is run on the resulting time series without any NIDS-specific modifications to the framework. Results are reported as a small subsection or appendix in the first paper, explicitly framed as preliminary evidence motivating the full NIDS case study in the second paper. No additional architectural changes are introduced in this phase to avoid scope creep.

### Phase 6 — Writing and Submission (Weeks 15–18)

The manuscript is structured around the narrative established by the literature review: benchmarks demonstrate that adaptive model selection is necessary (Hu et al., 2025; Paparrizos et al., 2024), current multi-agent frameworks delegate selection to non-deterministic LLM reasoning (Yang et al., 2025), and AdaptiMAS introduces explicit, reproducible profiling and routing to close this gap. The paper contributes a formal definition of the profile vector, a documented routing policy grounded in benchmark findings, an empirical comparison across heterogeneous TSAD domains, and an ablation study isolating the value of each proposed agent. Target venues include IJCAI, ECAI, or an IEEE Transactions journal on knowledge and data engineering or neural networks and learning systems.[^2][^3][^1]

## Bibliography

Boniol, P., et al. (2024). Dive into Time-Series Anomaly Detection: A Decade Review. arXiv:2412.20512.[^7]

Darban, Z. Z., et al. (2024). Deep Learning for Time Series Anomaly Detection: A Survey. ACM CSUR / arXiv:2211.05244.[^9][^8]

Hu, Y., et al. (2025). Unified Benchmarking of Time Series Anomaly Detection Methods. PVLDB Vol. 18 / arXiv:2506.18046.[^11][^1]

Paparrizos, J., et al. (2024). Towards A Reliable Time-Series Anomaly Detection Benchmark. NeurIPS 2024. PDF: paparrizos.org/papers/LiuNeurIPS24.pdf.[^13][^2][^12]

Wagner, D., et al. (2023). TimeSeAD: Benchmarking Deep Multivariate Time-Series Anomaly Detection. TMLR 2023.

Schmidl, S., et al. (2022). Anomaly Detection in Time Series: A Comprehensive Evaluation. PVLDB 2022.

Müller, M., et al. (2025). Open Challenges in Time Series Anomaly Detection. arXiv:2502.05392.

Liu, Q., et al. (2024). Time-Series Anomaly Detection: Overview and New Trends. PVLDB 2024 Tutorial.[^10]

Yang, Z., et al. (2025). AD-AGENT: A Multi-agent Framework for End-to-end Anomaly Detection. arXiv:2505.12594.[^3][^4]

Jha, S., et al. (2025). LLM Assisted Anomaly Detection Service for Site Reliability Engineers. arXiv:2501.16744.[^15][^14]

Anomaly-Agent Authors (2025). A Memory-Augmented, Edge-Deployed Autonomous LLM Agent. IEEE 2025.[^16]

Yang, T., et al. (2025). Large Language Models for Network Intrusion Detection Systems: Foundations, Implementations, and Future Directions. arXiv:2507.04752.[^6][^5]

Houssel, P., et al. (2024). Towards Explainable Network Intrusion Detection using Large Language Models. arXiv:2408.04342.[^17]

eX-NIDS Authors (2025). eX-NIDS: A Framework for Explainable Network Intrusion Detection Using LLMs. arXiv:2507.16241.[^18]

Ferrag, M. A., et al. (2025). Transformers and Large Language Models for Efficient Intrusion Detection Systems: A Comprehensive Survey. Information Fusion 2025.[^19]

CICIDS2017 / CSE-CIC-IDS2018 Datasets. Canadian Institute for Cybersecurity, University of New Brunswick.

PG\&E Energy Analytics Challenge Dataset. Zenodo 2024.

<div align="center">⁂</div>

[^1]: https://www.vldb.org/pvldb/vol18/p2775-hu.pdf

[^2]: https://neurips.cc/virtual/2024/poster/97690

[^3]: https://arxiv.org/pdf/2505.12594.pdf

[^4]: https://arxiv.org/abs/2505.12594

[^5]: https://arxiv.org/abs/2507.04752

[^6]: https://arxiv.org/html/2507.04752v1

[^7]: https://arxiv.org/abs/2412.20512

[^8]: https://arxiv.org/abs/2211.05244

[^9]: https://arxiv.org/html/2211.05244v3

[^10]: https://www.vldb.org/pvldb/vol17/p4229-liu.pdf</ee>

[^11]: https://arxiv.org/abs/2506.18046

[^12]: https://www.paparrizos.org/papers/LiuNeurIPS24.pdf

[^13]: https://proceedings.neurips.cc/paper_files/paper/2024/hash/c3f3c690b7a99fba16d0efd35cb83b2c-Abstract-Datasets_and_Benchmarks_Track.html

[^14]: https://arxiv.org/abs/2501.16744

[^15]: https://arxiv.org/html/2501.16744v1

[^16]: https://ieeexplore.ieee.org/iel8/6488907/6702522/11316132.pdf

[^17]: https://arxiv.org/html/2408.04342v1

[^18]: https://arxiv.org/pdf/2507.16241.pdf

[^19]: https://www.sciencedirect.com/science/article/abs/pii/S1566253525004208

