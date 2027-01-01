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
4. Feature selection (8 of 16 features kept); PCA and t-SNE for visualisation
5. Model tuning with 5-fold cross-validation, repeated twice
6. Cut-off (0.068) chosen on training data, then applied to the test set
7. SHAP, PDP and ICE explanations, plus a fairness audit

## Results

| Model | CV PR-AUC | Test PR-AUC | Test recall | False positive rate |
|---|---|---|---|---|
| **XGBoost (selected)** | **0.645** | 0.588 | 75.0% | 4.7% |
| Random Forest | 0.644 | 0.620 | 75.0% | 4.4% |
| Hist. Gradient Boosting | 0.615 | 0.549 | 83.8% | 4.8% |
| Decision Tree | 0.398 | 0.403 | 65.0% | 6.4% |
| Logistic Regression | 0.390 | 0.363 | 40.0% | 5.1% |
| SVM | 0.378 | 0.296 | 62.5% | 5.9% |
| Isolation Forest (unsupervised) | n/a | 0.067 | 7.5% | 5.4% |

XGBoost was selected because it had the highest cross-validation PR-AUC, although it is practically tied with Random Forest, which scored higher on the test set. The top three models are within one standard deviation of each other, and all three meet both targets on the test set.

On the test set, XGBoost caught 60 of 80 attacks with 91 false alerts. A time-based split, training on older traffic and testing on the newest 20%, gave a PR-AUC of 0.620.

## Fairness

The dataset has no gender, race, age or income fields, so the audit compares network location, protocol and device type.

- Automated tools were wrongly flagged more often than mobile browsers (7.8% vs 2.2%).
- Recall was lower for internal attacks (5 of 8) than external ones (55 of 72).
- Disparate impact was below 0.80 for device type (0.40) and protocol (0.67).

I tested group thresholds and reweighting, and kept the original model:

| Group | Effect of the fixes |
|---|---|
| Network location | Equalised odds gap did not improve (0.14 before, 0.14 and 0.15 after) |
| Protocol | Disparate impact rose from 0.67 to 0.78, still below 0.80 |
| Device type | Group thresholds raised disparate impact from 0.40 to 0.85, but recall fell from 75% to 68% and the equalised odds gap grew from 0.14 to 0.24 |

These groups contain few attacks, so treat the gaps as indicative. Next steps are to monitor false alarms by device type and collect more attack examples.

## Limitations

- The model relies heavily on the client program name, which can be faked. Without it, CV PR-AUC falls from 0.645 to 0.402.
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
pip install -r requirements.txt jupyter kagglehub
jupyter notebook notebooks/Capstone_Network_Anomaly_Detection.ipynb
```

The notebook downloads the dataset if it has no local copy. If the download fails, save the CSV as `notebooks/cybersecurity.csv`. A local run writes its outputs under `notebooks/`.

The results above are from a Google Colab run. Other library versions can give different scores and selected features, so use the Python version recorded in `models/config.json` and the package versions in `requirements.txt`.
