# Network Anomaly Detection

A machine learning capstone that detects cyber attacks in network traffic using XGBoost, with explainability and fairness checks.

**Author:** Junel Ablan (AIML Capstone)

## Problem

Attacks are rare, and analysts cannot check every connection by hand. This project predicts whether a connection is **benign (0)** or an **attack (1)**.

- **Task:** supervised binary classification on imbalanced data
- **Main metric:** PR-AUC
- **Targets:** at least 60% attack recall, at most 5% false positive rate

## Dataset

[Cybersecurity Threat Detection Dataset](https://www.kaggle.com/datasets/dhrubangtalukdar/cybersecurity-threat-detection-dataset) from Kaggle

- 10,000 connections and 13 columns
- 400 attacks (4%)
- Missing values only in `url` (3,232); no duplicate rows

The data appears to be simulated, so results may not carry over to a real network.

## Method

1. Data checks and exploratory analysis
2. Feature engineering (log byte counts, port groups, client name, time features)
3. Stratified 80/20 train-test split, with scaling and encoding inside the pipeline
4. Feature selection (10 of 16 features kept); PCA and t-SNE for visualisation
5. Model tuning with 5-fold cross-validation, repeated twice
6. Cut-off chosen on training data, then applied to the test set
7. SHAP, PDP and ICE explanations, plus a fairness audit

## Results

| Model | CV PR-AUC | Test PR-AUC | Test recall | False positive rate |
|---|---|---|---|---|
| **XGBoost (selected)** | **0.651** | 0.589 | 78% | 5.2% |
| Random Forest | 0.635 | 0.637 | 74% | 4.1% |
| Hist. Gradient Boosting | 0.607 | 0.580 | 82% | 4.5% |
| Decision Tree | 0.406 | 0.395 | 64% | 6.2% |
| Logistic Regression | 0.388 | 0.366 | 39% | 5.2% |
| SVM | 0.363 | 0.315 | 54% | 5.5% |
| Isolation Forest (unsupervised) | n/a | 0.061 | 11% | 6.1% |

XGBoost was selected on cross-validation PR-AUC. The top three models are within one standard deviation of each other. On the test set, XGBoost caught 62 of 80 attacks with 99 false alerts. Its false positive rate is slightly above the 5% target.

## Fairness

The dataset has no gender, race, age or income fields, so the audit compares network location, protocol and device type.

- Automated tools were wrongly flagged more often than mobile browsers (8.3% vs 1.7%).
- Recall was lower for internal attacks (4 of 8) than external ones (58 of 72).
- Reweighting narrowed the network location and protocol gaps, but not the device gap.

These groups contain few attacks, so treat the gaps as indicative.

## Limitations

- The model relies heavily on the client program name, which can be faked. Without it, CV PR-AUC falls from 0.651 to 0.392.
- All command-and-control and exploit attempts in the test set were missed (0 of 7).
- Training PR-AUC (0.95) is much higher than cross-validation (0.65), which shows some overfitting.
- The model has not been tested on real traffic. Use it to support analysts, not to block users automatically.

## Repository structure

```
network-anomaly-detection/
├── notebooks/       # Capstone_Network_Anomaly_Detection.ipynb
├── data/            # dataset (download from Kaggle)
├── models/          # saved models and config.json
├── reports/         # metrics, data dictionary, fairness results, figures
├── presentations/   # technical and business slide decks
├── requirements.txt
└── README.md
```

## How to run

### Google Colab

1. Upload the notebook from `notebooks/` to Google Colab.
2. Click **Runtime → Run all** and allow Google Drive access.

Outputs are saved to the Drive folder set in `PROJECT_DIR`. Change that path to suit your Drive.

### Local

```bash
git clone https://github.com/<your-username>/network-anomaly-detection.git
cd network-anomaly-detection
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/Capstone_Network_Anomaly_Detection.ipynb
```

The notebook downloads the dataset if it has no local copy. If the download fails, save the CSV as `notebooks/cybersecurity.csv`. A local run writes its outputs under `notebooks/`.
