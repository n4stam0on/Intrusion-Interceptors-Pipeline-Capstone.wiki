# Reproduction Method

## Approved Pipeline

This describes the intended integrated baseline. Its implementation is distributed across open #45/#46; training-only selection is under review, not yet merged into main. See the [Reproduction Report](Reproduction-Report) for evidence boundaries and reproducibility steps.

**XMID-MQTT → MQTT-IoT-IDS2020 → Bi-flow → preprocessing → 80/20 split → Random Forest → evaluation → compare with Table 2 → SHAP/LIME**

1. Load the five MQTT-IoT-IDS2020 Bi-flow scenario files.
2. Keep normal rows from the normal file and attack rows from the four attack files.
3. Assign the five-class target: normal, scan_A, scan_sU, sparta, and mqtt_bruteforce.
4. Remove IP identifiers, protocol, and the binary `is_attack` selection label.
5. Remove exact duplicate feature vectors before splitting.
6. Create a stratified 80/20 train-test split with random seed 42.
7. Detect constant features from the training partition only and apply the same removal to both partitions.
8. Train a 100-tree Random Forest with random state 42.
9. Record accuracy, classification metrics, and confusion matrix.
10. Compare the team result with the paper's 99.99% Random Forest Bi-flow value in Table 2.
11. Produce SHAP global explanations and LIME local explanations.

## Method Mapping

| Stage | Paper target | Team implementation | Classification |
|---|---|---|---|
| Dataset | MQTT-IoT-IDS2020 | Five Bi-flow scenario files | Paper-aligned |
| Representation | Bi-flow | Bi-flow only | Paper-aligned |
| Split ratio | 80/20 | Stratified 80/20 | Ratio paper-aligned; stratification is a team choice |
| IP handling | Label encoding described in Section 4.2 | IP fields removed | Documented deviation |
| Scaling | Min-Max scaling described in Section 4.2 | No scaling for the RF baseline | Documented deviation |
| Deduplication | Not treated as paper-specified | Before split | Team leakage-prevention choice |
| Constant-feature removal | Not treated as paper-specified | Fit on training only | Team leakage-prevention choice |
| Seed | Not treated as paper-specified | 42 | Team reproducibility choice |
| Model | Random Forest | 100 trees, seed 42 | Model aligned; hyperparameters are implementation choices unless directly cited |

## Current Baseline

- 118,901 prepared records
- 95,120 training rows
- 23,781 testing rows
- 27 features
- Team Random Forest accuracy under review: 99.9411% (23,767 / 23,781 correct)
- Paper comparison: 99.99% Random Forest Bi-flow, Table 2

The 99.16% Bi-flow value in Table 3 belongs to Linear SVM and is not the target for the Random Forest run.

## Limitations

The current evaluation uses a random stratified split. It does not establish performance on independent devices, capture sessions, networks, or organizations. The dataset has only 38 distinct IP pairs and the Sparta class uses one pair, so a conventional IP-pair-disjoint five-class evaluation is not currently supported.

## Implementation Status

- Data verification and training-only constant selection: [PR #46](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/46)
- Random Forest, evaluation, SHAP, and LIME: [PR #45](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/45)
- Method and setup documentation: [PR #47](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/47)

Related issues: #7, #8, #14, #15, #20, #22, #23, #27, #28, and #29.
