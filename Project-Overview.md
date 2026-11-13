# Project Overview

## Goal

Reproduce and evaluate the Random Forest intrusion-detection experiment from XMID-MQTT using the MQTT-IoT-IDS2020 Bi-flow dataset. Compare the team result with the paper's **99.99% Random Forest Bi-flow accuracy in Table 2**, then use SHAP and LIME to explain the trained model.

The paper's **99.16% Bi-flow** value in Table 3 is a Linear SVM result and is not the Random Forest target.

## Team

| Member | GitHub | Primary role | Responsibilities |
|---|---|---|---|
| Nastassja Monreal | n4stam0on | Project Coordinator and Documentation Lead | Wiki, project documentation, contribution tracking, consistency audits |
| Kien Nguyen | mvpmvpmvpmvpmvp | Dataset and Preprocessing Lead | Dataset verification, preprocessing, feature preparation, train/test handoff |
| Mia Gonzalez | msgonza4 | Evaluation and Results Lead | Metrics, confusion matrix, result analysis, paper comparison |
| Yassin Khodir | YassinKhodir | Model Implementation Lead | Random Forest, training, evaluation artifacts, SHAP, LIME |

## Project Pipeline

1. Obtain and verify the five MQTT-IoT-IDS2020 Bi-flow files.
2. Prepare the five-class dataset: normal, scan_A, scan_sU, sparta, and mqtt_bruteforce.
3. Remove leakage-prone labels/identifiers, deduplicate, and make a stratified 80/20 split.
4. Train the Random Forest model on 95,120 records and evaluate on 23,781 records using 27 features.
5. Record accuracy, precision, recall, F1, classification report, and confusion matrix.
6. Compare the reproduced result with the paper's Table 2 Random Forest result.
7. Produce SHAP and LIME explanations.
8. Document deviations, assumptions, limitations, and contributions.

## Current Scope

- Paper: XMID-MQTT
- Dataset: MQTT-IoT-IDS2020
- Representation: Bi-flow only
- Task: five-class intrusion detection
- Split: 80/20
- Model: Random Forest
- Paper comparison: 99.99%, Table 2
- Current team result under review: 99.9411%
- Explainability: SHAP and LIME

## Definition of Success

The project succeeds when another team member can reproduce the prepared data and Random Forest evaluation from a clean checkout, the model result is compared with the correct paper result, SHAP/LIME outputs are documented, and all deliberate departures from the paper are labeled as team decisions.

Implementation work is currently under review in PRs [#45](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/45) and [#46](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/46). Documentation is under review in [PR #47](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/47).
