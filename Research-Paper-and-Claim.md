> **Current integrated checkpoint, December 1:** PRs #45–#54 are merged. [Canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md) and [current source review](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/paper-parameter-review.md) supersede older pending-merge notes below. Main c31d10d passed 12 tests. The clean Windows run at source 6bdf5cb took 97.969 seconds excluding installation. Independent teammate verification, final owner/member confirmations, deck export and human rehearsal remain pending. Earlier dated updates retain their original historical scope.

> **December 1 full-source audit:** Use the [current Reproduction Report](Reproduction-Report) and [full-paper citation review](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/mvpmvp/final-capstone-dec1/docs/paper-parameter-review.md). The supplied full PDF confirms RF Bi-flow **99.99%, Table 2 (PDF p.11)**; no numeric RF tree/depth/seed recipe was found. Figure 4 (p.7) reports different class proportions from our prepared data. Preserve that fidelity limitation alongside IP removal, omitted scaling and mirror provenance. The new code/documentation is in PR #54 for review.

> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

# Research Paper and Claim

**Status:** Selected and finalized in the submitted capstone proposal.

## Selected Research Paper

| Field | Value |
|---|---|
| Paper | XMID-MQTT |
| Publication Year | 2025 |
| Dataset | MQTT-IoT-IDS2020 |
| Representation | Bi-flow |
| Model | Random Forest |
| Classification | Multiclass |
| Paper comparison | 99.99% Random Forest Bi-flow accuracy, Table 2 |
| Explainability | SHAP and LIME |

## Correct Result Mapping

| Published value | Model | Representation | Role in this project |
|---:|---|---|---|
| 99.99% | Random Forest | Bi-flow | Primary paper comparison |
| 99.16% | Linear SVM | Bi-flow | Context only; not the Random Forest target |
| 99.9411% | Team Random Forest implementation | Bi-flow | Recorded result integrated through PR #45 |

## Reproduction Target

The team is reproducing the Random Forest Bi-flow experiment and comparing the implementation with the paper's **99.99% Table 2 result**. The paper and team values must remain separate in the report and presentation.

## Evaluation

The team records accuracy, precision, recall, F1 score, a classification report, and a confusion matrix. SHAP provides global/feature-level model interpretation, while LIME provides local explanations for selected predictions.

## Fidelity Rule

If the paper does not state a preprocessing choice, seed, split implementation detail, or model hyperparameter, it must be documented as a team choice instead of being attributed to XMID-MQTT.

Related work: issues #3, #15, #20, and #29; PRs #45 and #47.
