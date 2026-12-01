> **Current integrated checkpoint, December 1:** PRs #45–#54 are merged. Use the [canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md), [current speaking plan](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/team-presentation-handoff.md), [contribution log](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/CONTRIBUTIONS.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md). Configuration #28 and results documentation #41 are closed. Proposed talk/demo is 13 minutes including a three-minute demo, awaiting agreement/rehearsal. Individual confirmations, independent verification, export and final submission remain open. Earlier dated planning/audits below are history, not current merge blockers or personal attestations.

> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

# Sprint Plan and Milestones

The project is divided into four major milestones that follow the development of the intrusion detection pipeline from research selection through final presentation.

## M1 — Proposal & Research Selection

**Due September 17, 2026 — Completed**

- Resolved the previous dataset mismatch
- Selected the XMID-MQTT research paper
- Selected the MQTT-IoT-IDS2020 Bi-flow dataset
- Confirmed the 99.99% Random Forest Bi-flow accuracy reproduction target (Table 2)
- Completed and submitted the capstone proposal

**Related Issues:** #2, #3, #4

## M2 — Dataset Preparation & Model Implementation

**Due October 21, 2026**

- Verify and inspect the MQTT-IoT-IDS2020 Bi-flow dataset
- Set up and document the Python environment
- Preprocess and split the dataset
- Implement and evaluate the Random Forest intrusion detection classifier

**Related Issues:** #1, #6, #7, #14

## M3 — Experiment Reproduction & Progress Presentation

**Due October 27, 2026**

- Reproduce the XMID-MQTT experiment setup
- Run the Random Forest reproduction experiment
- Compare our results with the paper's reported 99.99% Random Forest Bi-flow accuracy (Table 2)
- Prepare the progress presentation and demonstration

**Related Issues:** #8, #9, #15

## M4 — Final Documentation & Presentation

**Due December 3, 2026**

- Complete and review the GitHub Wiki
- Finalize the team contribution record
- Prepare the final presentation
- Prepare and demonstrate the completed intrusion detection pipeline

**Related Issues:** #10, #12, #13

## Project Tracking

The team will use [GitHub Milestones](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/milestones) to track progress toward major deadlines.

The [GitHub Project Board](https://github.com/users/mvpmvpmvpmvpmvp/projects/3) will be used to track individual issues as they move through **Todo**, **In Progress**, and **Done**.