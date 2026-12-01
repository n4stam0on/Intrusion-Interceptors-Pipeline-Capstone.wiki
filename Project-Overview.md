> **Current integrated checkpoint, December 1:** PRs #45–#54 are merged. [Canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md) and [current source review](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/paper-parameter-review.md) supersede older pending-merge notes below. Main c31d10d passed 12 tests. The clean Windows run at source 6bdf5cb took 97.969 seconds excluding installation. Independent teammate verification, final owner/member confirmations, deck export and human rehearsal remain pending. Earlier dated updates retain their original historical scope.

> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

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
- Recorded team result: 99.9411%
- Explainability: SHAP and LIME

## Definition of Success

The project succeeds when another team member can reproduce the prepared data and Random Forest evaluation from a clean checkout, the model result is compared with the correct paper result, SHAP/LIME outputs are documented, and all deliberate departures from the paper are labeled as team decisions.

Implementation work merged in PRs [#45](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/45) and [#46](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/46). Documentation merged in [PR #47](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/47).
