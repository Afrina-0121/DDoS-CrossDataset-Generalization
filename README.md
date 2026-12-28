# DDoS-CrossDataset-Generalization

[![Repository](https://img.shields.io/badge/GitHub-DDoS--CrossDataset--Generalization-blue)](https://github.com/Afrina-0121/DDoS-CrossDataset-Generalization)
[![Environment](https://img.shields.io/badge/Runtime-Google%20Colab%20%7C%20Python%203.13-informational)](https://colab.research.google.com/)
[![Scope](https://img.shields.io/badge/Scope-Cross--Dataset%20%7C%20CORAL%20%7C%20TreeSHAP-success)](#overview)

Reproducible Google Colab pipeline, statistical diagnostics, and publication-ready figure exports accompanying the research paper:

> **Beyond High Accuracy: Cross-Dataset Generalization and Domain Adaptation for Robust DDoS Attack Detection**  
> Afrina M, Mamtha K, and Rishi Kesav A  
> Department of Information Technology, Perunthalaivar Kamarajar Institute of Engineering and Technology (PKIET), Karaikal, Puducherry, India

```bash
git clone https://github.com/Afrina-0121/DDoS-CrossDataset-Generalization.git
```

---

## Overview

This repository implements an empirical and diagnostic evaluation framework for binary DDoS detection across three flow-based intrusion datasets (**CIC-DDoS2019**, **CSE-CIC-IDS2018**, and **CICIDS2017**). Using **27 common statistical flow features** (excluding payload/DPI attributes) and leak-free preprocessing fitted strictly on the source training fold, the pipeline evaluates:

1. **Five Classifiers:** Random Forest (RF), XGBoost, LightGBM, an unweighted soft-voting **Hybrid (RF+XGB)** ensemble, and a non-tree **Multi-Layer Perceptron (MLP)** baseline.
2. **Multi-Attack Generalisation & Subcategory Breakdown:** Stratified multi-attack sampling across 13 CSV files paired with per-attack recall/TNR diagnostics.
3. **3×3 Bidirectional & Forward-Time Transfer:** Full ordered train–test evaluation across all nine dataset pairs to distinguish cross-dataset domain shift from temporal concept drift.
4. **Effect-Size-Aware Statistical Testing:** Holm-Bonferroni-corrected McNemar tests paired with accuracy deltas (ΔAcc), Cohen's g, odds ratios (b/c), recall, FPR, and MCC.
5. **Unsupervised CORAL & Three-Tier Threshold Audit:** Covariance alignment benchmarked across Tier 1 (Label-Free, including a 2-component Gaussian Mixture Model midpoint), Tier 2 (Source-Domain-Only), and Tier 3 (Post-Hoc Target-Label Upper Bounds).
6. **Feature-Shift & Sensitivity Diagnostics:** Pre-cleaning data-quality audits, raw/cleaned/99.9%-clipped outlier sensitivity, two-sample Kolmogorov-Smirnov (KS) shift with medians, XGBoost `TreeExplainer` SHAP shift, timing-feature ablation, and controlled quantile perturbation.

> **Scope Note:** All findings are scoped to the evaluated splits, covered CIC CSV files, and 27-feature intersection. Reported inference timings reflect offline Google Colab CPU measurements and do not establish live SDN or line-rate deployment suitability.

---

## Datasets & Stratified Sampling

Non-DoS/DDoS attack classes are excluded prior to sampling so that binary class `0` strictly denotes benign traffic and class `1` strictly denotes DoS/DDoS traffic:

| Dataset | CSV Files Covered | Clean Total | Benign (`0`) | Attack (`1`) | Attack Families Covered |
| :--- | :---: | ---: | ---: | ---: | :--- |
| **CIC-DDoS2019** | 7 | 19,811 | 9,811 | 10,000 | 7 (`DrDoS_DNS`, `DrDoS_LDAP`, `DrDoS_MSSQL`, `DrDoS_NTP`, `DrDoS_NetBIOS`, `DrDoS_UDP`, `Syn`) |
| **CSE-CIC-IDS2018** | 4 | 20,000 | 10,000 | 10,000 | 7 (`DDOS attack-HOIC`, `DoS attacks-Hulk`, `DoS attacks-SlowHTTPTest`, `DDoS attacks-LOIC-HTTP`, `DoS attacks-GoldenEye`, `DoS attacks-Slowloris`, `DDOS attack-LOIC-UDP`) |
| **CICIDS2017** | 2 | 14,000 | 6,000 | 8,000 | 5 (`DoS GoldenEye`, `DoS Hulk`, `DoS Slowhttptest`, `DDoS`, `DoS slowloris`) |

### Pre-Cleaning Data-Quality Audit

A uniform feature-validity policy removes rows containing `NaN`, `Inf`, negative `Flow Duration`, or negative inter-arrival time (IAT) values:

| Dataset | Scanned Valid-Label Rows | NaN Rows | Inf Rows | Neg. Flow Duration | Neg. IAT Rows | Total Invalid | Invalid % |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **CIC-DDoS2019** | 11,799,688 | 0 | 0 | 0 | 0 | 0 | 0.0000% |
| **CSE-CIC-IDS2018** | 4,945,724 | 0 | 0 | 0 | 0 | 0 | 0.0000% |
| **CICIDS2017** | 918,437 | 0 | 0 | 23 | 853 | 853 | 0.0929% |

---

## Repository Structure

```text
DDoS-CrossDataset-Generalization/
├── README.md
├── .gitignore
├── requirements.txt
├── LICENSE
├── DDoS_CrossDataset_Generalization.ipynb    # Complete reproducible Google Colab notebook
└── figures/                                  # Publication-ready 300-DPI PNG figures
    ├── Fig2_Top20_Gini.png
    ├── Fig3_CM_ROC_PR_Hybrid.png
    ├── Fig4_Bidirectional_Transfer.png
    ├── Fig5_Source_vs_CORAL_AUC.png
    ├── Fig6_CORAL_Reliability.png
    ├── Fig7_CORAL_Threshold_Sweep.png
    ├── Fig8_SHAP_Beeswarm_2019.png
    └── Fig9_SHAP_Shift.png
```

*Raw CIC CSV datasets and large intermediate `.joblib` cache files are excluded via `.gitignore` and stored in Google Drive during Colab execution.*

---

## Notebook Pipeline

1. **Drive Mount & Dataset Inventory:** Mounts Google Drive and verifies CSV presence across `Dataset_2019`, `Dataset_2018`, and `Dataset_2017`.
2. **Stratified Sampling & Data-Quality Audit:** Computes the 27-feature intersection, logs invalid/negative timing counts, generates stratified multi-attack pools (`random_state = 42`), and caches cleaned splits.
3. **Source-Only Benchmarks & Transfer Diagnostics:** Trains RF, XGBoost, LightGBM, Hybrid (RF+XGB), and MLP on `CIC-DDoS2019` (80:20 stratified split: 15,848 train / 3,963 test); computes McNemar tests with effect sizes, per-attack subcategory breakdowns, raw/cleaned/99.9%-clipped sensitivity, offline CPU runtime, and the 3×3 bidirectional/forward-time transfer matrix.
4. **Unsupervised CORAL & Three-Tier Threshold Audit:** Performs covariance alignment (λ = 1.0) with 99.9%-clipped covariance checks, computes calibration metrics (Brier, Log-Loss, 10-bin ECE), evaluates Tier 1 (Label-Free, including 2-GMM), Tier 2 (Source-Only), and Tier 3 (Post-Hoc Upper Bounds) operating points, and logs per-attack CORAL recovery.
5. **KS Shift, TreeSHAP, Ablation, Perturbation & Figures:** Computes two-sample KS statistics (means and medians), XGBoost TreeSHAP attributions (N = 1,000/dataset, base log-odds 0.0189), timing-feature ablation, controlled quantile perturbation, and exports all 300-DPI figures.

---

## Summary of Key Findings

- **In-Distribution vs. External Shift:** Hybrid (RF+XGB) achieves 97.15% accuracy (0.9845 ROC-AUC, 0.9437 MCC) internally on `CIC-DDoS2019`, but degrades externally to 58.51% accuracy (0.2858 recall, 0.6563 ROC-AUC, 0.2125 MCC) on `CSE-CIC-IDS2018` and 43.72% accuracy (0.0858 recall, 0.5242 ROC-AUC, -0.0146 MCC) on `CICIDS2017`. Standalone RF outperforms Hybrid on `CSE-CIC-IDS2018` by +7.39 pp (Cohen's g = -0.4404, Holm p = 4.35e-284), while MLP leads external ROC-AUC on 2018 (0.6787) but degrades on 2017 (0.3086).
- **Forward-Time Asymmetry:** In the 3×3 transfer matrix, forward-time `CICIDS2017 → CIC-DDoS2019` reaches 80.59% accuracy (0.7766 recall, 0.6132 MCC), whereas `CSE-CIC-IDS2018 → CIC-DDoS2019` collapses to 41.20% accuracy (0.0051 recall, -0.2961 MCC).
- **CORAL as a Mixed-Result Baseline:** Unsupervised CORAL improves `CICIDS2017` ranking (Hybrid ROC-AUC 0.5242 → 0.7105; PR-AUC 0.5631 → 0.7911), where the label-free 2-GMM threshold (0.1312) recovers 0.3635 recall at 0.0470 FPR (0.9116 precision, 0.3734 MCC). On `CSE-CIC-IDS2018`, CORAL induces negative transfer across all five models (Hybrid ROC-AUC 0.6563 → 0.5077).
- **Timing-Feature Sensitivity:** `Flow IAT Mean` shows the largest KS divergence (0.4400 vs. 2018; 0.5573 vs. 2017) and largest external TreeSHAP increase (+0.6236 and +0.9204). Controlled quantile perturbation confirms partial sensitivity (-0.0720 and -0.2574 recall drops), while ablation shows timing shift acts alongside attack-family and infrastructure mismatch rather than as a sole cause.

---

## Reproduction

1. Download the official CIC datasets (**CIC-DDoS2019**, **CSE-CIC-IDS2018**, and **CICIDS2017**) from the Canadian Institute for Cybersecurity and place the CSV folders in Google Drive under `Dataset_2019/`, `Dataset_2018/`, and `Dataset_2017/`.
2. Open `DDoS_CrossDataset_Generalization.ipynb` in Google Colab (CPU runtime, Python 3.13; core packages: `numpy`, `pandas`, `scipy`, `scikit-learn`, `xgboost`, `lightgbm`, `shap`, `joblib`, `matplotlib`, `seaborn`).
3. Run all cells sequentially to reproduce all tables, statistical tests, and 300-DPI figures.
