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
