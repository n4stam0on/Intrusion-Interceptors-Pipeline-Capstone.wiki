> **Current integrated checkpoint, December 1:** PRs #45–#54 are merged. Use the [canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md), [current speaking plan](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/team-presentation-handoff.md), [contribution log](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/CONTRIBUTIONS.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md). Configuration #28 and results documentation #41 are closed. Proposed talk/demo is 13 minutes including a three-minute demo, awaiting agreement/rehearsal. Individual confirmations, independent verification, export and final submission remain open. Earlier dated planning/audits below are history, not current merge blockers or personal attestations.

# Risks and Instructor Questions

This page tracks potential issues that could affect the completion of the capstone project and questions that may need clarification from the instructor.

## Project Risks

| Risk | Possible Impact | Response / Mitigation | Status |
| --- | --- | --- | --- |
| Missing or unclear XMID-MQTT implementation details | Some parts of the experiment may not be reproduced exactly | Follow the information provided by the paper as closely as possible and document any assumptions or differences | Active |
| Dataset loading or preprocessing problems | Could delay implementation of the Random Forest classifier | Verify the MQTT-IoT-IDS2020 Bi-flow dataset before beginning model implementation | Active |
| Reproduced accuracy differs from 99.99% Random Forest Bi-flow (Table 2) | Our results may not exactly match the published result | Record the reproduced result and investigate possible differences in preprocessing, configuration, or experiment setup | Active |
| Limited project time | Implementation or documentation could fall behind schedule | Use GitHub issues and milestones to divide work and monitor progress | Active |
| Uneven team contributions | Some members may complete substantially more work than others | Track individual work through GitHub issues, commits, and `CONTRIBUTIONS.md` | Active |

## Resolved Decisions

| Decision | Resolution |
| --- | --- |
| Dataset selection | MQTT-IoT-IDS2020 Bi-flow |
| Research paper | XMID-MQTT |
| Model | Random Forest |
| Reproduction target | 99.99% Random Forest Bi-flow accuracy, Table 2 |
| Capstone proposal | Completed and submitted |

## Instructor Questions

Questions should be added here when the team encounters something that requires instructor clarification.

Current questions that may need clarification include:

1. What are the requirements and expected duration for the progress presentation?
2. What are the requirements and expected duration for the final presentation and demonstration?
3. Are there any additional deliverables required beyond the GitHub repository, Wiki, presentation, and demonstration?

When an instructor question is answered, the answer and resulting project decision should be documented on this page.