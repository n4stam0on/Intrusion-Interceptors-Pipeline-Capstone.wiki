# Reproduction Method

## Pipeline

The team will reproduce the XMID-MQTT Random Forest intrusion detection experiment using the MQTT-IoT-IDS2020 Bi-flow dataset.

The planned pipeline is:

1. Acquire and verify the MQTT-IoT-IDS2020 Bi-flow dataset.
2. Set up the Python environment and required dependencies.
3. Load and preprocess the required Bi-flow data.
4. Select the features and multiclass labels required for the experiment.
5. Split the prepared data into training and testing sets.
6. Reproduce the XMID-MQTT experiment setup as closely as possible.
7. Train the Random Forest intrusion detection classifier.
8. Evaluate the classifier using multiclass accuracy, precision, recall, F-score, and a confusion matrix.
9. Compare the reproduced multiclass accuracy with the paper's reported **99.16%**.
10. Document differences, assumptions, and limitations.

## Experiment Setup

The team will follow the XMID-MQTT methodology as closely as possible based on the information provided by the paper.

Where the paper provides specific preprocessing steps, features, class labels, or Random Forest settings, those settings will be followed during the reproduction.

If an important setting or implementation detail is not clearly provided by the paper, the team will document the assumption or decision made during implementation.

## Method Mapping

This table will be updated as the XMID-MQTT experiment is implemented.

| XMID-MQTT Step | Our Implementation | Assumption or Difference |
| --- | --- | --- |
| Dataset | MQTT-IoT-IDS2020 Bi-flow | Final dataset selected |
| Preprocessing | To be documented | Pending implementation |
| Feature Selection | To be documented | Pending verification |
| Train/Test Split | To be documented | Pending implementation |
| Model | Random Forest | Matches selected reproduction target |
| Evaluation | Accuracy, precision, recall, F-score, confusion matrix | Used to evaluate reproduced results |
| Target Comparison | 99.16% multiclass accuracy | Published result selected for reproduction |

## Related Issues

- [Issue #8 – Reproduce the XMID-MQTT experiment setup](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/issues/8)
- [Issue #14 – Preprocess and split the MQTT-IoT-IDS2020 dataset](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/issues/14)
- [Issue #7 – Implement and evaluate the Random Forest IDS classifier](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/issues/7)
- [Issue #15 – Compare our Random Forest results with XMID-MQTT](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/issues/15)

## Implementation Status

The detailed preprocessing steps, model settings, and experiment commands will be added to this page as they are implemented and verified by the team.