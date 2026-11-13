# Contribution Summary

The Intrusion Interceptors team uses individual commits. Credit follows the person who performs and pushes the work. Detailed dated entries belong in the repository's `CONTRIBUTIONS.md`; this page summarizes major work without replacing the commit history.

## Team Contribution Summary

| Team member | GitHub | Primary role | Recorded major contributions |
|---|---|---|---|
| Nastassja Monreal | n4stam0on | Project Coordinator and Documentation Lead | Repository/project organization; issue and milestone coordination; dataset/paper scope corrections; Wiki synchronization; dataset-access, environment, preprocessing-decision, methodology, and README documentation in PR #47 |
| Kien Nguyen | mvpmvpmvpmvpmvp | Dataset and Preprocessing Lead | Dataset inspection and verification; five-file Bi-flow validation; preprocessing pipeline; leakage controls; 80/20 split; regression tests; final handoff verification and training-only constant-feature correction in PRs #5, #16, and #46 |
| Mia Gonzalez | msgonza4 | Evaluation and Results Lead | Evaluation/results role assigned; detailed repository contribution entries have not yet been recorded in `CONTRIBUTIONS.md` |
| Yassin Khodir | YassinKhodir | Model Implementation Lead | Random Forest training/evaluation; 99.9411% reproduced result; clean-environment retraining; SHAP and LIME outputs; port ablation; generalization assessment in PR #45 |

## Current Documentation Work

PR #47 contains five documentation commits by Nastassja Monreal:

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

- Correct older `CONTRIBUTIONS.md` entries that still describe 99.16% as the Random Forest target.
- Add Mia's dated evaluation entries when evidence is available.
- Add final presentation, clean-checkout, review, and demonstration work after completion.
- Perform a final audit before submission.

Related issue: #13. Related pull requests: #45, #46, and #47.
