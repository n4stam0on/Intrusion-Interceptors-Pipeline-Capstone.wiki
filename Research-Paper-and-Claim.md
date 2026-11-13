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
| 99.9411% | Team Random Forest implementation | Bi-flow | Reproduced result currently under review in PR #45 |

## Reproduction Target

The team is reproducing the Random Forest Bi-flow experiment and comparing the implementation with the paper's **99.99% Table 2 result**. The paper and team values must remain separate in the report and presentation.

## Evaluation

The team records accuracy, precision, recall, F1 score, a classification report, and a confusion matrix. SHAP provides global/feature-level model interpretation, while LIME provides local explanations for selected predictions.

## Fidelity Rule

If the paper does not state a preprocessing choice, seed, split implementation detail, or model hyperparameter, it must be documented as a team choice instead of being attributed to XMID-MQTT.

Related work: issues #3, #15, #20, and #29; PRs #45 and #47.
