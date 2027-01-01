### Bias & Fairness Analysis

**Scope.** The data has no gender, race, age or income fields. I audited network location, protocol and device type using the XGBoost model on 2,000 unseen connections (80 attacks).

**Findings**
- *Network location:* wrongly flagged 5.8% of internal vs 4.5% of external connections. Recall 76% for external vs 62% for internal. Disparate impact ratio 0.94 (at or above 0.80), while actual attack rates range from 2.5% to 4.3%.
- *Protocol:* wrongly flagged 6.1% of ICMP vs 3.5% of UDP connections. Recall 76% for UDP vs 75% for TCP. Disparate impact ratio 0.67 (below 0.80), while actual attack rates range from 3.8% to 5.7%.
- *Device type:* wrongly flagged 7.8% of automated tool or bot vs 2.2% of mobile browser connections. Recall 81% for desktop browser vs 67% for mobile browser. Disparate impact ratio 0.40 (below 0.80), while actual attack rates range from 2.1% to 8.4%.

**Largest equalised odds gap:** device type (0.14).

**Mitigation results (equalised odds difference, lower is better)**
- *Network location:* before: 0.14 (recall 75%, false positive rate 4.7%); group thresholds: 0.14 (recall 75%, false positive rate 4.7%); reweighting: 0.15 (recall 76%, false positive rate 4.5%).
- *Protocol:* before: 0.03 (recall 75%, false positive rate 4.7%); group thresholds: 0.02 (recall 76%, false positive rate 4.8%); reweighting: 0.01 (recall 76%, false positive rate 4.4%).
- *Device type:* before: 0.14 (recall 75%, false positive rate 4.7%); group thresholds: 0.24 (recall 68%, false positive rate 4.5%); reweighting: 0.19 (recall 70%, false positive rate 4.8%).

**Recommendation.** Use alerts to support analysts, not to block users automatically. Apply a fix only if it still helps on new data. Check false positive rates by group every month, and give users a way to appeal a blocked connection.

**Caution.** The smallest group I compared for recall has only 8 attacks, so one attack more or less moves its recall by about 12 points. These gaps need to be checked with more data.