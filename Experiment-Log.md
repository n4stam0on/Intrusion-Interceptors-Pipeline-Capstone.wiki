> **Current integrated checkpoint, December 1:** PRs #45–#54 are merged. [Canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md) and [clean recording](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/tree/main/results/kien-dec1-verification) supersede older pending-merge/missing-artifact notes below. Main c31d10d passed 12 tests. The clean Windows run at source 6bdf5cb took 97.969 seconds excluding installation. RF: 23,767/23,781 correct, 14 errors, 99.941129%; paper Table 2: 99.99%. Source/preparation differences remain documented. Independent teammate acceptance and human presentation gates remain pending. Earlier dated snapshots are historical.

> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

## December 1 run

Codex executed the final merged preprocessing/verifier, all ten tests, and RF retraining at main commit `a3202c1`. The RF result remained 23,767/23,781 correct. This is AI-run evidence, separate from a teammate attestation or live rehearsal.

## Historical November 17 snapshot

The material below preserves the earlier audit. References to open PRs, missing saved artifacts and unmerged code describe that snapshot, not current status. Use the December 1 update above and linked main-branch documents for current instructions.

# Experiment Log

This page records meaningful experiments for the XMID-MQTT reproduction. Detailed artifacts remain in the repository and the linked pull requests.

## Experiment Runs

| Run ID | Date | Owner | Experiment | Configuration | Result | Evidence |
|---|---|---|---|---|---|---|
| EXP-001 | Oct–Nov 2026 | Kien | Bi-flow preparation baseline | Five MQTT-IoT-IDS2020 scenario files; stratified 80/20; seed 42 | 95,120 train; 23,781 test; 27 features | PR #16 and PR #46 |
| EXP-002 | Nov 2026 | Yassin | Random Forest baseline | 100 trees; seed 42; 27 features | 99.941129%; 23,767 / 23,781 correct | PR #45 |
| EXP-003 | Nov 13, 2026 | Yassin | Clean-environment retraining | Fresh Python 3.11.9 environment; pinned lockfile | Reproduced all stored evaluation metrics | PR #45, REPRODUCIBILITY_TEST.md |
| EXP-004 | Nov 2026 | Yassin | Port-feature sensitivity | Same holdout; remove source/destination ports; 25 features | 99.945335%; 13 errors | PR #45, docs/port-ablation.md |
| EXP-005 | Nov 2026 | Yassin / Kien | Independent-traffic feasibility assessment | Inspect IP pairs and session/capture identifiers | Independent-session evaluation not supported by current identifiers | PR #45, docs/generalization-limitations.md |
| EXP-006 | Nov 2026 | Kien | Two-run data handoff verification | Rebuild twice; verify hashes, labels, finite values, CSV/NPZ equality, duplicate separation | PASS; six regression tests pass | PR #46 |
| EXP-007 | Nov 17, 2026 | Codex / Kien author-side check | Reviewer-notebook Python-cell execution | Current-at-execution #46 commit `76fe0b1`; Windows Python 3.12.10; recorded data constraints; public mirror hashes | Six tests pass; real-data verifier PASS; 95,120/23,781/27; six logical hashes match; no independent acceptance or actual Colab download-UI claim | PR #46, results/reviewer-notebook-author-check.md |

Mia's November 16 independent verification attempt was blocked before tests by Windows App Control during Pandas import. It is recorded as blocked, not as a failed experiment or a passing review. The coordinator's separate Linux AI unit-test check had no raw files and did not validate real-data counts/hashes. See the [Reproduction Report](Reproduction-Report) for the full evidence ledger and outstanding independent gate.

## Final Reproduction Candidate

**EXP-008 — November 17, 2026, Kien/Codex author-side:** retrospectively ran
training-only majority selection on #46's hash-verified prepared arrays. Result:
17,202/23,781 = **72.335057%**, macro F1 0.167894, zero recall for all attack
classes. Evidence: #48, `results/reference_baseline/metrics.json`, labeled CSVs
and `src/evaluate_reference_baseline.py`. This run occurred after the RF result
was known; it does not establish a before-method baseline or independent review.

EXP-002 is the current Random Forest reproduction candidate. It is still under review and must not be described as merged or final until PR #45 is approved.

### Configuration

- Paper: XMID-MQTT
- Dataset: MQTT-IoT-IDS2020
- Representation: Bi-flow
- Classes: normal, scan_A, scan_sU, sparta, mqtt_bruteforce
- Split: stratified 80/20
- Training rows: 95,120
- Testing rows: 23,781
- Features: 27
- Random Forest trees: 100
- Random seed: 42

### Result

- Team accuracy: 99.941129%
- Paper Random Forest Bi-flow comparison: 99.99%, Table 2
- Difference: -0.048871 percentage points

The 99.16% Bi-flow result in Table 3 is Linear SVM and is not the comparison for EXP-002.

## Interpretation Rules

- EXP-004 is exploratory because it compares alternatives on the same test set; it does not replace the baseline.
- Clean retraining demonstrates repeatability with the same prepared data, not external generalization.
- The random stratified split does not establish performance on independent networks, devices, or capture sessions.
- IP removal, no scaling, seed 42, stratification, deduplication, and training-only constant-feature selection are documented team decisions or deviations.

## Adding Future Runs

Record a new entry when the team changes preprocessing, model settings, evaluation data, or explanation method. Include the owner, exact configuration, result, commit or PR, and whether the run is exploratory or a final candidate.

Related issues: #15, #27, #28, #31, #32, #37, and #38.
