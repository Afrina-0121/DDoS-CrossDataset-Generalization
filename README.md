# Beyond High Accuracy: Cross-Dataset Generalization and Domain Adaptation for Robust DDoS Attack Detection

**Authors:** Afrina M, Mamtha K, Rishi Kesav A  
**Affiliation:** Department of Information Technology, Perunthalaivar Kamarajar Institute of Engineering and Technology, Karaikal, Puducherry, India  
**Repository:** `DDoS-CrossDataset-Generalization`

---

## Overview

Tree-based machine learning models frequently achieve ~99% accuracy on in-distribution DDoS benchmarks, yet fail sharply when evaluated on independently collected network traffic datasets. Rather than proposing a novel classifier, this study investigates **why** that collapse occurs and evaluates how far unsupervised domain adaptation can recover performance.

The pipeline frames **binary intrusion detection** (`0` = Benign, `1` = DoS/DDoS) across three public Canadian Institute for Cybersecurity (CIC) datasets:
- **Training & Internal Validation:** `CIC-DDoS2019`
- **External Cross-Dataset Evaluation:** `CSE-CIC-IDS2018` and `CICIDS2017`

Using 20 flow-level features selected strictly on the training fold to prevent data leakage, we benchmark **Random Forest**, **XGBoost**, **LightGBM**, and a comparative **Hybrid (RF + XGBoost)** soft-voting ensemble baseline. We then diagnose cross-dataset distribution shift using two-sample **Kolmogorov-Smirnov (KS) tests**, **SHAP (`TreeExplainer`)**, **Unsupervised CORAL** domain adaptation (lambda = 1.0), and **probability threshold-calibration analysis**.

---

## Repository Contents

- `Team4_DDoS_CrossDataset_CORAL_SHAP_Final.ipynb` — Complete executed Google Colab notebook with all printed tables and figures preserved:
  - **Cell 1:** Data loading, common-feature alignment, leak-free feature selection, scaling, source-only model training, Table 2 metrics, McNemar's tests, KS drift tests, and Figure 3 plots.
  - **Cell 2:** SHAP `TreeExplainer` explainability analysis (Table 6, Figures 5-6) and Unsupervised CORAL domain adaptation (Table 5).
  - **Cell 3:** Source-only vs. CORAL ROC-AUC and PR-AUC comparison plots (Figure 4).
  - **Cell 4:** Top 20 Gini feature importance plot (Figure 2) and computational runtime / model-size benchmarks (Table 3).
  - **Cell 5:** Full reproducibility audit (library versions, exact CSV filenames, raw label mappings, full McNemar's tests / Cohen's Kappa, KS medians, negative-duration check) and CORAL probability calibration / threshold-sweep diagnostics (Tables 5b-5c, Figures 7-8).
- `requirements.txt` — Exact pinned Python dependencies (`Python 3.13.18`).
- `README.md` — Project documentation, methodology, summary results, and reproduction instructions.

*(Raw CSV datasets are not redistributed in this repository.)*

---

## Key Findings Summary

| Evaluation Setting | Model | Accuracy | Recall | ROC-AUC | MCC | Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **CIC-DDoS2019** (Internal Test) | Hybrid (RF+XGB) | 99.05% | — | 0.9904 | 0.9769 | No significant gain over RF/XGB (McNemar p_adj = 1.000) |
| **CSE-CIC-IDS2018** (Source-Only, `0.50`) | Hybrid (RF+XGB) | 52.01% | 0.0033 | 0.3680 | -0.2302 | Severe collapse under distribution shift |
| **CICIDS2017** (Source-Only, `0.50`) | Hybrid (RF+XGB) | 54.63% | 0.1059 | 0.5402 | -0.0202 | RF outperformed Hybrid (McNemar p_adj = 7.43e-08) |
| **CSE-CIC-IDS2018** (CORAL, `0.50`) | Hybrid (RF+XGB) | 59.59% | 0.0000 | **0.7239** | 0.0000 | Ranking improved; probabilities compressed to `0.0309-0.1451` |
| **CSE-CIC-IDS2018** (CORAL, Youden's J `0.0713`) | Hybrid (RF+XGB) | 70.64% | 0.5197 | **0.7239** | — | Balanced operating point (`16.70%` FPR) |
| **CICIDS2017** (CORAL, `0.50`) | Hybrid (RF+XGB) | — | — | **0.3504** | — | Negative transfer under linear covariance alignment |

### Diagnostic Highlights
1. **Distribution Shift (KS Test):** Timing features shifted drastically across datasets (e.g., `Flow IAT Mean`: KS `0.6862` on 2018, `0.6497` on 2017; median `Flow Duration` shifts from `2.0 us` in 2019 `DrDoS_MSSQL` bursts to `2.10M us` in 2018 and `756k us` in 2017).
2. **Explainability (SHAP):** On 2019, the XGBoost model learned to associate ultra-short inter-arrival times and flow durations with DDoS. When evaluated externally, those timing features pushed slower application-layer DoS flows heavily toward the **Benign** class (e.g., `Flow IAT Max` mean `|SHAP|` rose from `0.8561` on 2019 to `2.1120` on 2018 and `2.0491` on 2017).
3. **Threshold Calibration:** CORAL improved ranking on 2018 (`ROC-AUC: 0.3680 -> 0.7239`), but collapsed XGBoost probabilities near zero, keeping the Hybrid soft-vote average below the default `0.50` threshold. Adjusting the threshold recovers partial detection with clear recall-FPR trade-offs.

---

## Datasets

All three datasets are publicly available from the **Canadian Institute for Cybersecurity (CIC)** and are expected in Google Drive under:
- `/content/drive/MyDrive/Dataset_2019/` (**CIC-DDoS2019**)
- `/content/drive/MyDrive/Dataset_2018/` (**CSE-CIC-IDS2018**)
- `/content/drive/MyDrive/Dataset_2017/` (**CICIDS2017**)

Each dataset is sampled to **20,000 rows** (`random_state = 42`):
- **CIC-DDoS2019:** `80%` train (`16,000`) / `20%` internal test (`4,000`), ~29% benign / ~71% malicious.
- **CSE-CIC-IDS2018:** `20,000` external test flows (`DoS attacks-GoldenEye`, `DoS attacks-Slowloris`, and `BENIGN`), ~60% benign / ~40% malicious.
- **CICIDS2017:** `20,000` external test flows (`DoS Hulk`, `DoS slowloris`, `DoS Slowhttptest`, and `BENIGN`), ~57% benign / ~43% malicious.

### Important Reproducibility Note
`glob.glob()` is **intentionally kept unsorted** inside `load_and_clean()` to preserve the exact filesystem iteration order audited in **Table 1b** of the paper (where `DrDoS_MSSQL.csv` filled the malicious quota in CIC-DDoS2019). Changing `glob.glob()` to `sorted(glob.glob())` alters file loading order and will change the reported numerical results.

---

## Environment Setup & Reproduction

### 1. Clone the repository
```bash
git clone https://github.com/Afrina-0121/DDoS-CrossDataset-Generalization.git
cd DDoS-CrossDataset-Generalization
```

### 2. Install pinned dependencies
```bash
pip install -r requirements.txt
```

**Environment versions (`Python 3.13.18`):**
- `numpy==2.4.6`, `pandas==2.2.3`, `scipy==1.16.3`, `statsmodels==0.15.0`
- `scikit-learn==1.6.1`, `xgboost==3.4.1`, `lightgbm==4.6.0`
- `shap==0.54.1`, `joblib==1.6.0`, `matplotlib==3.10.0`, `seaborn==0.13.2`

### 3. Run the notebook
Open `Team4_DDoS_CrossDataset_CORAL_SHAP_Final.ipynb` in **Google Colab**, ensure the three CIC dataset folders are placed at the Drive paths listed above, and execute Cells 1-5 in order. All outputs from the reported run are already preserved in the archived notebook for inspection without downloading raw CSVs.

---

## License & Citation

This repository is released for academic and research reproducibility. If you use or reference this code or analysis, please cite:

> Afrina M, Mamtha K, and Rishi Kesav A. *"Beyond High Accuracy: Cross-Dataset Generalisation and Domain Adaptation for Robust DDoS Attack Detection."* Department of Information Technology, Perunthalaivar Kamarajar Institute of Engineering and Technology, Karaikal, Puducherry, India.
