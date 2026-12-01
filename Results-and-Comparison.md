> **Current integrated checkpoint, December 1:** PRs #45–#54 are merged. [Canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md) and [clean recording](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/tree/main/results/kien-dec1-verification) supersede older pending-merge/missing-artifact notes below. Main c31d10d passed 12 tests. The clean Windows run at source 6bdf5cb took 97.969 seconds excluding installation. RF: 23,767/23,781 correct, 14 errors, 99.941129%; paper Table 2: 99.99%. Source/preparation differences remain documented. Independent teammate acceptance and human presentation gates remain pending. Earlier dated snapshots are historical.

> **December 1 full-source audit:** Use the [current Reproduction Report](Reproduction-Report) and [full-paper citation review](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/mvpmvp/final-capstone-dec1/docs/paper-parameter-review.md). The supplied full PDF confirms RF Bi-flow **99.99%, Table 2 (PDF p.11)**; no numeric RF tree/depth/seed recipe was found. Figure 4 (p.7) reports different class proportions from our prepared data. Preserve that fidelity limitation alongside IP removal, omitted scaling and mirror provenance. The new code/documentation is in PR #54 for review.

> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

## Earlier evidence snapshot

The following text records the pre-integration review. Its pending merge and missing-artifact findings are historical; the update above and current repository exports supersede them.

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
