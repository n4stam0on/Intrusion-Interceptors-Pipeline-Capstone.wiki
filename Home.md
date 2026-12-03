> **December 3 final status:** The final 13-slide deck is in the repository ([presentation folder](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/tree/main/presentation), merged #61 and #62). Kien re-ran the full current pipeline from a fresh clone on December 2 (merged #60): 16 tests, 95,120 train / 23,781 test / 27 features, Random Forest **99.9411%** (14 errors), SHAP and LIME. Mia's independent Colab verification (December 2) is linked in #19. The result measures performance within this dataset's random 80/20 split, not on new networks ([generalization limitations](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/generalization-limitations.md)). Presentation: December 3, 3:20 PM, G014. The notes below are earlier checkpoints kept for the record.

> **Latest integrated checkpoint:** PRs #45–#54 are merged. Main c31d10d passed 12 tests; the clean Windows recording at source 6bdf5cb took 97.969 seconds excluding installation. [Canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md). Historical ten-test snapshots below retain their original source/date. Current human review, export and rehearsal gates remain open.

> **December 1:** [Current reproduction report](Reproduction-Report), [merged PR #54](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/54), and [remaining work](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md). Final slot: **December 3, 3:20 PM, G014; 20 minutes including setup/Q&A/disconnect.**

> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

# Intrusion Interceptors Capstone Wiki

This Wiki is the technical record for the four-member CIS 3370 Intrusion Detection Systems capstone project.

> **Current project:** Reproduce the XMID-MQTT Random Forest experiment using the MQTT-IoT-IDS2020 **Bi-flow** dataset, evaluate the team implementation, compare it with the paper's **99.99% Random Forest Bi-flow result in Table 2**, and explain predictions with SHAP and LIME.

The **99.16% Bi-flow** value in Table 3 belongs to **Linear SVM**, not Random Forest.

## Project Status

- Capstone proposal and research selection completed
- MQTT-IoT-IDS2020 Bi-flow dataset selected and verified
- Baseline preprocessing produces 95,120 training rows, 23,781 testing rows, and 27 features
- Final data verification is merged in [PR #46](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/46)
- Random Forest, evaluation, SHAP, and LIME are merged in [PR #45](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/45)
- Dataset, environment, preprocessing-decision, and methodology documentation are merged in [PR #47](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/47)
- Recorded team Random Forest result: **99.9411%**
- Evaluation plan, baseline report and dashboard deliverables are merged in [PR #48](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/48)
- [Consolidated reproduction report](Reproduction-Report) updated December 1: PRs #53/#54 merged, clean Windows backup saved
- Independent teammate verification (Mia, Colab, December 2) and a fresh-clone re-run of the full pipeline (Kien, December 2, #60) completed
- Final 13-slide deck added to the repository on December 3 (#61, #62); contribution confirmations are tracked in #38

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
