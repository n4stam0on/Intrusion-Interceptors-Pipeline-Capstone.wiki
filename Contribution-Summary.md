> **Current integrated checkpoint, December 1:** PRs #45–#54 are merged. Use the [canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md), [current speaking plan](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/team-presentation-handoff.md), [contribution log](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/CONTRIBUTIONS.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md). Configuration #28 and results documentation #41 are closed. Proposed talk/demo is 13 minutes including a three-minute demo, awaiting agreement/rehearsal. Individual confirmations, independent verification, export and final submission remain open. Earlier dated planning/audits below are history, not current merge blockers or personal attestations.

> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

# Contribution Summary

The Intrusion Interceptors team uses individual commits. Credit follows the person who performs and pushes the work. Detailed dated entries belong in the repository's `CONTRIBUTIONS.md`; this page summarizes major work without replacing the commit history.

## Team Contribution Summary

| Team member | GitHub | Primary role | Recorded major contributions |
|---|---|---|---|
| Nastassja Monreal | n4stam0on | Project Coordinator and Documentation Lead | Repository/project organization; issue and milestone coordination; dataset/paper scope corrections; Wiki synchronization; dataset-access, environment, preprocessing-decision, methodology, and README documentation in PR #47 |
| Kien Nguyen | mvpmvpmvpmvpmvp | Dataset and Preprocessing Lead | Dataset inspection and verification; five-file Bi-flow validation; preprocessing pipeline; leakage controls; 80/20 split; regression tests; final handoff verification and training-only constant-feature correction in PRs #5, #16, and #46 |
| Mia Gonzalez | msgonza4 | Evaluation and Results Lead | Evaluation plan, baseline/per-class results and dashboard deliverables in merged PR #48; documented Windows App Control-blocked independent review attempt on #46, not a successful verification |
| Yassin Khodir | YassinKhodir | Model Implementation Lead | Random Forest training/evaluation; 99.9411% reproduced result; clean-environment retraining; SHAP and LIME outputs; port ablation; generalization assessment in PR #45 |

## Current Documentation Work

PR #47 merged the documentation work coordinated by Nastassja Monreal:

- verified dataset access and inventory;
- clean Python environment/setup guide;
- preprocessing decision and deviation record;
- paper-to-repository methodology map;
- README scope/status update.

Seven Wiki pages were synchronized on November 13, 2026 to correct the Random Forest/Linear SVM result mapping and record the current data, method, results, and experiments.

## Tracking Rules

- Each member pushes their own work so GitHub attributes the commit correctly.
- Link commits or pull requests to the related issue.
- Closing an issue does not create a commit; code or documentation changes must be committed separately.
- Do not claim unrecorded work. Add a dated entry to `CONTRIBUTIONS.md` with the issue, commit, or PR evidence.
- Work that is still in an open PR must be labeled “under review,” not merged or final.

## Remaining Contribution Records

- Four-member contribution records merged in PR #47. Codex-assisted completion work is separately disclosed in CONTRIBUTIONS.md; each member must still verify their own entry.
- Mia's #48 evaluation deliverables and blocked #46 attempt are now recorded in this Wiki; final individual confirmation remains outstanding.
- Add final presentation, clean-checkout, review, and demonstration work after completion.
- Perform a final audit before submission.

## November 17 report update

Kien's Wiki update consolidates the [Reproduction Report](Reproduction-Report), pins supporting artifacts, cross-checks the stored matrix totals/per-class metrics, distinguishes author-side checks from independent acceptance, and records the evaluation-plan class-order inconsistency. It adds no new model run or teammate verification claim.

Related issue: #13. Related pull requests: #45, #46, #47, and #48.
