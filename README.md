# Differentially Private Skin Cancer Classification

**Course:** DSA440 / CS540 — Data and AI Ethics, Spring 2026, Sabancı University  
**Group 13 · Individual contribution by Ayesha Nizam**  
**Ethical principle:** Privacy & Data Protection

This repository contains a proof-of-concept implementation of a two-stage 
privacy pipeline for melanoma vs. benign-nevus classification:

1. **Data-level anonymization** — EXIF stripping, identifier pseudonymization 
   via salted SHA-256 hashing, perimeter masking of border artifacts (rulers, 
   scale markers), and light Gaussian noise injection.
2. **Model-level privacy** — DP-SGD training with [Opacus](https://opacus.ai/) 
   at three privacy budgets (ε = 1, 5, 10) compared against a non-private 
   baseline.

The system is trained and evaluated on a balanced binary subset of the 
[HAM10000 dataset](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000) 
(Tschandl et al., 2018), a curated component of the ISIC 2019 challenge data.

## Key Results

| Run             | Privacy (ε)  | Test Accuracy | Test AUC |
|-----------------|--------------|---------------|----------|
| Baseline (no DP)| ∞            | 76.12%        | 0.8426   |
| DP ε=10         | 9.997        | 74.33%        | 0.8244   |
| DP ε=5          | 4.995        | 75.22%        | 0.8237   |
| DP ε=1          | 0.996        | 65.97%        | 0.7843   |

See `figures/privacy_tradeoff.png` for the full trade-off visualization.

## Repository Structure

.
├── notebook/             Jupyter notebook with the full pipeline
├── figures/              Generated figures (anonymization demo, trade-off plot)
├── results/              Results summary CSV and sample anonymized metadata
├── models/               Trained model weights (~4 MB)
├── requirements.txt      Python dependencies
├── LICENSE               MIT License
└── README.md             This file


## Reproducing the Results

The notebook was developed on Kaggle with a Tesla T4 GPU. To reproduce:

1. Open `notebook/group13_privacy_dp.ipynb` in Kaggle or a local Jupyter 
   environment with GPU access.
2. Attach the HAM10000 dataset (`kmader/skin-cancer-mnist-ham10000`) on 
   Kaggle, or update `DATA_ROOT` in Cell 2 to a local path.
3. Run all cells in order. End-to-end runtime is ~10 minutes on a T4 GPU.

## Dependencies

See `requirements.txt`. Core libraries: PyTorch ≥ 2.0, Opacus 1.6.0 
(differential privacy), torchvision, scikit-learn, pandas, matplotlib.

## AI Use Disclosure

Per course policy: code in this notebook was developed with assistance from 
an AI tool (Anthropic Claude) for boilerplate, debugging, and structural 
suggestions. All design decisions — choice of privacy techniques, 
hyperparameter selection, ethical framing, and analysis — are the author's 
own. The accompanying individual report discusses each design choice with 
literature support.

## License

MIT License — see `LICENSE`.

## Citation

Tschandl, P., Rosendahl, C., & Kittler, H. (2018). *The HAM10000 dataset: a 
large collection of multi-source dermatoscopic images of common pigmented 
skin lesions.* Scientific Data, 5, 180161.
EOF