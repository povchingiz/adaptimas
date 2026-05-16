# AdaptiMAS

A domain-adaptive multi-agent framework for time-series anomaly detection (TSAD).

AdaptiMAS inserts a deterministic **Profiler → Router** stage into the [AD-AGENT](https://arxiv.org/abs/2505.12594) backbone. The Profiler extracts a structured numeric feature vector (ProfileDict) from raw time-series; the Router maps this vector to ranked candidate detectors via transparent, benchmark-grounded rules. Detection is performed by PyOD/TSLib algorithms — the LLM is restricted to interpretation and explanation.

## Key Features

- **Deterministic Profiling**: reproducible, bit-for-bit ProfileDict feature extraction
- **Rule-Based Routing**: pure Python function mapping profiles to model families (no LLM in detection loop)
- **Cross-Agent Debate**: anomaly candidates challenged against forecast confidence intervals
- **Quality Reflection**: self-correcting loop for implausible detection rates
- **Explainer Agent**: structured summaries outside the detection loop
- **Full Auditability**: every decision recorded in inspectable agent conversation log

## Results

| Model | Energy (VUS-PR) | Bursty (VUS-PR) |
|-------|:-:|:-:|
| STL-resid | **0.804** | 0.294 |
| KNN | 0.765 | 0.340 |
| **AdaptiMAS** | **0.763** | 0.273 |
| ECOD | 0.748 | 0.288 |
| SARIMA | 0.727 | 0.910 |
| ETS | 0.722 | **0.924** |
| IForest | 0.718 | 0.268 |

Ablation confirms Profiler+Router contributes +0.031 VUS-PR on energy data.

## Project Structure

```
├── adaptimas.ipynb              # Main notebook (full pipeline)
├── adaptimas-colab/             # Colab-ready version
├── notebooks/                   # EDA and secondary notebooks
├── data/                        # Datasets and frozen benchmarks (.npz)
├── figures/                     # Generated figures
├── results/                     # CSV result tables
├── paper/                       # Research paper (LaTeX + docx)
│   └── overleaf/                # Overleaf-ready LaTeX source
├── docs/                        # Architecture docs and roadmap
└── requirements.txt
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open `adaptimas.ipynb` in Jupyter or upload `adaptimas-colab/adaptimas.ipynb` to Google Colab.

## Datasets

- **PG&E Energy**: 17,544 hourly observations with daily/weekly periodicities. Available on [Zenodo](https://doi.org/10.5281/zenodo.17085273).
- **Bursty Synthetic**: 5,000 points of Brownian motion with Poisson-rate spikes (~0.5% density, 6σ severity).
- **CICIDS2017**: planned for future NIDS pilot extension. Available from the [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2017.html).

## Citation

If you use this work, please cite:

```bibtex
@article{pov2025adaptimas,
  title={AdaptiMAS: A Domain-Adaptive Multi-Agent Framework for Anomaly Detection in Time-Series},
  author={Pov, Chingiz},
  year={2025}
}
```

## License

This project is released for academic and research purposes.
