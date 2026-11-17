# Intrusion Interceptors Capstone Wiki

This Wiki is the technical record for the four-member CIS 3370 Intrusion Detection Systems capstone project.

> **Current project:** Reproduce the XMID-MQTT Random Forest experiment using the MQTT-IoT-IDS2020 **Bi-flow** dataset, evaluate the team implementation, compare it with the paper's **99.99% Random Forest Bi-flow result in Table 2**, and explain predictions with SHAP and LIME.

The **99.16% Bi-flow** value in Table 3 belongs to **Linear SVM**, not Random Forest.

## Project Status

- Capstone proposal and research selection completed
- MQTT-IoT-IDS2020 Bi-flow dataset selected and verified
- Baseline preprocessing produces 95,120 training rows, 23,781 testing rows, and 27 features
- Final data verification is under review in [PR #46](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/46)
- Random Forest, evaluation, SHAP, and LIME are under review in [PR #45](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/45)
- Dataset, environment, preprocessing-decision, and methodology documentation are under review in [PR #47](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/47)
- Current team Random Forest result under review: **99.9411%**
- Evaluation plan, baseline report and dashboard deliverables are under review in [PR #48](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/48)
- [Consolidated reproduction report](Reproduction-Report) updated November 17: author-side verification recorded; independent teammate full-data check and final integration remain pending

## Reproduction Scope

**XMID-MQTT → MQTT-IoT-IDS2020 → Bi-flow → preprocessing → 80/20 split → Random Forest → evaluation → paper comparison → SHAP/LIME**

UNSW-NB15, Packet, and Uni-flow are outside the approved experiment.

## Navigation

- [Reproduction Report — consolidated evidence and remaining acceptance gates](Reproduction-Report)
- [Project Overview](Project-Overview)
- [Research Paper and Claim](Research-Paper-and-Claim)
- [Dataset and Access](Dataset-and-Access)
- [Reproduction Method](Reproduction-Method)
- [Experiment Log](Experiment-Log)
- [Results and Comparison](Results-and-Comparison)
- [Sprint Plan and Milestones](Sprint-Plan-and-Milestones)
- [Risks and Instructor Questions](Risks-and-Instructor-Questions)
- [Contribution Summary](Contribution-Summary)

## Key Links

- [Repository](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone)
- [Issues](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/issues)
- [Milestones](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/milestones)
- [Capstone Project Board](https://github.com/users/mvpmvpmvpmvpmvp/projects/3)

## Documentation Rule

When the paper does not specify a choice, record it as a team decision with a reason. Keep paper results, team results, models, feature representations, and dataset names clearly separated.
