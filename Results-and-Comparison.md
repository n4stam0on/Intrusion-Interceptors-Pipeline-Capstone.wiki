# Results and Comparison

**Status:** The Random Forest reproduction and explainability implementation are under review in PR #45. The values below describe that reviewed branch and are not yet merged into main.

See the [consolidated reproduction report](Reproduction-Report) for the November 17 evidence snapshot, per-class metrics, supplementary handoff matrix, corrected class order and remaining acceptance gates. Mia's evaluation deliverables and Kien's follow-up corrections/reference are under review in #48.

## Primary Comparison

| Metric | XMID-MQTT paper | Team reproduction | Difference |
|---|---:|---:|---:|
| Random Forest Bi-flow accuracy | 99.99% (Table 2) | 99.941129% | -0.048871 percentage points |
| Correct predictions | Not used for comparison | 23,767 / 23,781 | 14 errors |

The 99.16% Bi-flow value in Table 3 belongs to Linear SVM. It must not be labeled as the paper's Random Forest result.

## Team Configuration

| Item | Value |
|---|---|
| Dataset | MQTT-IoT-IDS2020 |
| Representation | Bi-flow |
| Classes | normal, scan_A, scan_sU, sparta, mqtt_bruteforce |
| Training rows | 95,120 |
| Testing rows | 23,781 |
| Features | 27 |
| Split | Stratified 80/20 |
| Split/model seed | 42 |
| Random Forest trees | 100 |

## Reproducibility

The model author's November 13 record reports that a clean Python 3.11.9 environment reproduced the stored model metrics using the same prepared arrays and fixed settings. A separate author-side data handoff rerun records the same accuracy. This supports repeatability of the within-dataset experiment; it is not independent teammate acceptance, byte-for-byte model identity, an integrated final clean-checkout run, or independent-network generalization.

## Additional Evaluation

- The retrospective training-majority reference in #48 scores **72.335057%**, macro F1 **0.167894** and zero attack recall on the same hash-verified holdout. It was run after RF, not before. JSON/labeled CSVs and provenance are saved in `results/reference_baseline/`.

- PR #45 prints classification metrics and a confusion matrix; its saved metrics JSON contains accuracy/configuration, not a saved labeled matrix. PR #48 adds per-class tables and acknowledges the missing final matrix artifact. PR #46 contains a supplementary author-side handoff matrix, reproduced with explicit provenance in the consolidated report; final integrated outputs still need saving.
- SHAP outputs describe global/feature-level behavior.
- LIME outputs explain selected individual predictions.
- Removing source and destination port features produced 99.945335% versus the 99.941129% baseline. The one-error difference is exploratory and does not justify changing the baseline based on the same holdout set.

## Interpretation

The team result is very close to the paper's reported Random Forest Bi-flow accuracy. However, the preprocessing is not an exact copy of Section 4.2: the team baseline removes IP fields and does not apply Min-Max scaling. These differences, along with seed 42, stratification, deduplication, and training-only constant-feature selection, must be reported as team decisions.

## Limitation

The current test split is random and stratified. It does not establish generalization to independent devices, capture sessions, or networks. Additional independent traffic or reliable session identifiers would be required for that claim.

Evidence: [PR #45](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/45), [PR #46](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/46), and [PR #47](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/47). Related issue: #15.
