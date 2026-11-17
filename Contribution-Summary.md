# Contribution Summary

The Intrusion Interceptors team uses individual commits. Credit follows the person who performs and pushes the work. Detailed dated entries belong in the repository's `CONTRIBUTIONS.md`; this page summarizes major work without replacing the commit history.

## Team Contribution Summary

| Team member | GitHub | Primary role | Recorded major contributions |
|---|---|---|---|
| Nastassja Monreal | n4stam0on | Project Coordinator and Documentation Lead | Repository/project organization; issue and milestone coordination; dataset/paper scope corrections; Wiki synchronization; dataset-access, environment, preprocessing-decision, methodology, and README documentation in PR #47 |
| Kien Nguyen | mvpmvpmvpmvpmvp | Dataset and Preprocessing Lead | Dataset inspection and verification; five-file Bi-flow validation; preprocessing pipeline; leakage controls; 80/20 split; regression tests; final handoff verification and training-only constant-feature correction in PRs #5, #16, and #46 |
| Mia Gonzalez | msgonza4 | Evaluation and Results Lead | Evaluation plan, baseline/per-class results and dashboard deliverables in open PR #48; documented Windows App Control-blocked independent review attempt on #46, not a successful verification |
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

- Updated four-member contribution records are present in open PR #47; review and integrate those records rather than treating them as already merged.
- Mia's #48 evaluation deliverables and blocked #46 attempt are now recorded in this Wiki; final individual confirmation remains outstanding.
- Add final presentation, clean-checkout, review, and demonstration work after completion.
- Perform a final audit before submission.

## November 17 report update

Kien's Wiki update consolidates the [Reproduction Report](Reproduction-Report), pins supporting artifacts, cross-checks the stored matrix totals/per-class metrics, distinguishes author-side checks from independent acceptance, and records the evaluation-plan class-order inconsistency. It adds no new model run or teammate verification claim.

Related issue: #13. Related pull requests: #45, #46, #47, and #48.
