# Project Overview

## Goal

Reproduce the Random Forest intrusion detection experiment from the selected XMID-MQTT research paper using the MQTT-IoT-IDS2020 Bi-flow dataset.
The team will compare the reproduced results with the paper's reported **99.16% multiclass accuracy** and document any differences between the published and reproduced results.

## Team

The instructor has accepted a **four-member team**. Each team member has a primary role to help organize responsibilities throughout the project. Team members may still contribute to other areas of the project as needed.

| Member | GitHub | Primary role | Backup role |
|---|---|---|---|
| Nastassja Monreal | n4stam0on | Project Coordinator & Documentation Lead | GitHub Wiki documentation, project documentation, contribution tracking, and keeping project information organized and updated |
| Kien Nguyen | mvpmvpmvpmvpmvp | Dataset & Preprocessing Lead | Dataset verification, loading, cleaning, preprocessing, feature preparation, and training/testing data preparation |
| Mia Gonzalez | msgonza4 | Evaluation & Results Lead| Evaluation metrics, confusion matrix, analysis of results, and comparison with the XMID-MQTT reported results |
| Yassin Khodir | yassinkhodir | Model Implementation Lead | XMID-MQTT experiment setup, Random Forest implementation, model configuration, and training |

## Project Pipeline

1. Obtain and verify the MQTT-IoT-IDS2020 Bi-flow dataset.
2. Set up and document the Python environment.
3. Prepare and preprocess the dataset.
4. Reproduce the XMID-MQTT experiment setup.
5. Train and evaluate the Random Forest intrusion detection classifier.
6. Compare our results with the paper's reported 99.16% multiclass accuracy.
7. Document the project, results, and limitations in the GitHub Wiki.
8. Prepare and demonstrate the completed project.


## Scope

- XMID-MQTT research paper reproduction
- MQTT-IoT-IDS2020 Bi-flow dataset
- Dataset loading and verification
- Data preprocessing and training/testing split
- Random Forest intrusion detection classifier
- Multiclass classification
- Accuracy, precision, recall, F-score, and confusion matrix evaluation
- Comparison with the paper's reported results
- GitHub Wiki documentation
- Progress and final presentations
- Project demonstration

## Definition of success

The project is successful when the team can run the completed intrusion detection pipeline, produce evaluation results from the Random Forest classifier, and compare the reproduced multiclass accuracy with the **99.16% accuracy reported in XMID-MQTT**.

Any differences, assumptions, or limitations encountered during the reproduction will be documented in the GitHub Wiki.