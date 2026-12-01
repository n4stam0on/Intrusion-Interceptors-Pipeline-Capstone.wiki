> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

## Historical November 17 snapshot

The material below preserves the earlier audit. References to open PRs, missing saved artifacts and unmerged code describe that snapshot, not current status. Use the December 1 update above and linked main-branch documents for current instructions.

# XMID-MQTT Random Forest Bi-flow Reproduction Report

**Evidence cutoff: November 17, 2026. Status: verified-progress report; final integration and independent teammate acceptance pending.**

## Summary

Intrusion Interceptors is reproducing the Random Forest Bi-flow experiment from *XMID-MQTT: explaining machine learning-based intrusion detection system for MQTT protocol in IoT environment* (2025). The task is to classify MQTT-IoT-IDS2020 traffic as normal or one of four attack scenarios and examine predictions with SHAP and LIME. The selected comparison is **99.99% Random Forest Bi-flow accuracy in Table 2**. Table 3's 99.16% Bi-flow value is Linear SVM, not the RF target.

The team records **99.941129% accuracy (23,767 correct out of 23,781)**. A stored author-side handoff rerun connects that score to verified prepared arrays. This demonstrates repeatability within the selected data/configuration, not exact paper reproduction or performance on new networks. The team removes IP fields and does not apply the paper-described encoding/scaling; these and other choices are disclosed below.

Dataset loading and baseline preparation were merged through #5/#16. **PRs #45–#48 remain open** at this cutoff. Independent teammate full-data verification of #46 and a clean-checkout run of the final integrated implementation remain outstanding. This report grants no approval and implies no instructor acceptance.

## 1. Research question and scope

Can the team rebuild the selected RF classifier, obtain a repeatable held-out score, explain selected predictions, and account for differences from the paper? The approved scope is **MQTT-IoT-IDS2020 → Bi-flow → five-class preparation → 80/20 split → Random Forest → evaluation → comparison → SHAP/LIME**. Packet, Uni-flow, UNSW-NB15, the paper's other classifiers and production deployment are outside this reproduction.

Paper: [Springer article, DOI 10.1007/s10207-025-01036-w](https://link.springer.com/article/10.1007/s10207-025-01036-w). See [Research Paper and Claim](Research-Paper-and-Claim) for claim mapping.

## 2. Data provenance and class construction

The authoritative record is [University of Strathclyde](https://pureportal.strath.ac.uk/en/datasets/mqtt-iot-ids2020-mqtt-internet-of-things-intrusion-detection-data/), with [IEEE DataPort DOI 10.21227/bhxy-ep04](https://doi.org/10.21227/bhxy-ep04). Working files came from the [team-selected Kaggle replication](https://www.kaggle.com/datasets/ogunyemioluwapelumi/mqtt-iot-ids2020-private). Five SHA-256 values, schemas and counts are recorded in [data verification JSON](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/6f1f40fb335182ef122ceca578c2d11e07a6e1e9/results/data-verification.json). Matching these hashes identifies the tested mirror contents; it **does not establish equivalence to an independently obtained official IEEE archive**. No mirror version identifier is asserted beyond the file hashes.

Each CSV has 32 columns. Keep `is_attack == 0` from the normal file and `is_attack == 1` from each attack file, then assign a separate scenario target. Background normal rows from attack files are excluded, not assigned attack labels.

| Class ID / scenario | File | Raw rows | Selected | Unique prepared | Train | Test |
|---|---|---:|---:|---:|---:|---:|
| 0 / normal | `biflow_normal.csv` | 86,008 | 86,008 | 86,008 | 68,806 | 17,202 |
| 1 / scan_A | `biflow_scan_A.csv` | 25,693 | 19,907 | 2,001 | 1,601 | 400 |
| 2 / scan_sU | `biflow_scan_sU.csv` | 39,664 | 22,434 | 2,232 | 1,785 | 447 |
| 3 / sparta | `biflow_sparta.csv` | 91,318 | 14,116 | 14,116 | 11,293 | 2,823 |
| 4 / mqtt_bruteforce | `biflow_mqtt_bruteforce.csv` | 16,696 | 14,544 | 14,544 | 11,635 | 2,909 |
| **Total** | Five files | **259,379** | **157,009** | **118,901** | **95,120** | **23,781** |

Normal traffic is the majority; scan classes have substantially fewer unique examples. Per-class and macro metrics therefore supplement accuracy. Raw files and generated data remain outside Git history.

## 3. Preparation and experimental choices

The pipeline validates schema and selection labels, constructs the scenario target, removes identifier/selection columns, and deduplicates feature vectors within each class before splitting. Recorded observations: **38,108 duplicates removed**, **zero cross-class feature collisions**, **zero missing retained-feature cells**, and **zero infinite retained-feature cells**. These observations do not imply arbitrary input is automatically repaired or imputed.

Split: stratified 80/20, seed 42. In #46, constant-feature selection uses **training rows only**; the same mask is applied to test rows. The removed constant is `bwd_num_urg_flags`. A regression test covers a feature constant in training but variable in test.

| Choice | Implementation | Relationship to paper / reason |
|---|---|---|
| Representation/model | Bi-flow, Random Forest | Selected paper experiment |
| Split | 80/20, stratified, seed 42 | Ratio aligned; stratification and seed are team choices |
| `ip_src`, `ip_dst` | Removed | Deviation from Section 4.2's IP label encoding; reduces direct identifier inputs |
| `proto` | Removed | Dataset-companion baseline choice; not established as paper-required |
| `is_attack` | Selection only, then removed | Prevents binary answer entering features |
| Duplicates | Removed before split within class | Team leakage control; not asserted paper-identical |
| Constant feature | Detected on training only | Team leakage control under review in #46 |
| Text/categories | None retained; all final features numeric | No categorical encoder fitted in this baseline |
| Scaling | None | Deviation from paper-described Min-Max scaling |
| RF configuration | 100 trees, `random_state=42`, `n_jobs=-1`; remaining defaults version-dependent | Team settings unless supported by precise paper citation |

The **27 features** cover forward/backward packet counts, inter-arrival times, packet lengths, byte counts, TCP flag counts and source/destination ports. Ordered names/dtypes are in the verification JSON. Ports remain identifier-like numeric inputs. Removing IPs and duplicates addresses specific risks; it does not prove all capture-specific shortcuts are absent.

The RF is called the team's baseline. On November 17 a separate training-majority reference was implemented and executed **retrospectively, after the RF result was known**. It does not establish a before-method experiment. See [reference evidence in #48](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/5f480fd6c9aae0544ce340d138724259fc8feeb2/results/reference_baseline/README.md).

## 4. Verification and environments

| Evidence | Established | Boundary |
|---|---|---|
| Six unit tests in #46 | Training-only selection; default split; deterministic round-trip; invalid-label rejection; leakage/deduplication/stratification; missing-column rejection | Author/AI passes are not teammate acceptance |
| Repeated real-data builds | Matching logical arrays, finite values, five classes, CSV/NPZ round-trip, five source checksums, no duplicate feature vectors across partitions | Same mirror/configuration, not official archive equivalence |
| Fresh constrained data run | All six logical array/name hashes matched baseline | Data constraints are not a full model/XAI lockfile |
| #45 November 13 retraining record | Author reports matching stored metrics on same prepared data in fresh Python 3.11.9 environment | Not a complete raw-data integrated run or byte-identical model claim |
| #46 November 5 handoff rerun | Verified arrays reproduce 23,767/23,781 correct | Author-side; model commit `9e7e515`, preparation commit `7eae17c` |
| November 17 notebook author check | Six tests, real-data verifier, five file hashes and six logical hashes passed | Python cells run as ordinary Python; Colab download UI and independent teammate execution not verified |

Data baseline: Windows, Python **3.12.10**, NumPy **2.5.2**, pandas **3.0.5**, scikit-learn **1.9.0**, recorded in #46's JSON and `requirements-data-verification.txt`. An unpinned fresh install changed tiny floating-point values (up to about 9.09e-13), despite matching labels and partition membership. The constrained fresh run restored all six logical hashes. **Matching shapes alone is not identical-array evidence**; compare logical arrays rather than archive bytes containing metadata.

The model branch separately tests Python **3.11.9** and `requirements-lock.txt`. Do not describe the two environments as one tested end-to-end setup. Final integration needs its own recorded versions and data/model evidence.

Mia's November 16 attempt failed during Pandas initialization, and direct import reproduced the Windows App Control DLL block before project tests ran. It is a **blocked attempt**, not a project-test failure or independent success. The coordinator's Linux AI check passed six tests but lacked raw files, so did not establish counts/hashes.

Sources: [#46 data reports and demo guide](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/46), [notebook author execution record](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/6f1f40fb335182ef122ceca578c2d11e07a6e1e9/results/reviewer-notebook-author-check.md), [model retraining record](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/371aff13431f58a675824a8d713f8056411a27de/REPRODUCIBILITY_TEST.md).

## 5. Results and paper comparison

| Metric | Paper RF Bi-flow | Team recorded run | Interpretation |
|---|---:|---:|---|
| Accuracy | 99.99% (Table 2) | 99.941129% | About **0.048871 percentage points lower** |
| Correct / test rows | Not inferred | 23,767 / 23,781 | 14 errors |
| Macro precision / recall / F1 | Not asserted here | 0.999551 / 0.999323 / 0.999437 | Equal class weighting |
| Weighted precision / recall / F1 | Not asserted here | 0.999411 / 0.999411 / 0.999411 | Weighted by test support |

### Simple reference, added retrospectively November 17

`DummyClassifier(strategy="most_frequent")` chose normal from training labels
only (68,806 of 95,120). On the same hash-verified holdout it scored **72.335057%
(17,202/23,781)**, macro F1 **0.167894**, weighted F1 **0.607231**, and **zero
recall for each attack class**. Thus a moderately high accuracy can coexist with
no attack detection. All six logical array/name hashes matched #46's recorded
source report. JSON and labeled CSVs are saved in #48. Wrong class order and
mismatched hashes were rejected before writing outputs. This is Kien/Codex
author-side evidence, not Mia's independent acceptance or new RF training.
The raw-file normal ratio of 72.63% is a different population and must not be
reported as held-out reference accuracy.

Per-class values agree with Mia's [evaluation document in #48](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/6c884a068badc57ebe3ab02197a688f8188e818e/results/random_forest/baseline_evaluation.md). Precision/recall/F1/support were cross-checked against the stored handoff matrix during this update; no new training is claimed.

| Class | Precision | Recall (sensitivity) | F1 | Test support |
|---|---:|---:|---:|---:|
| normal | 0.999477 | 0.999709 | 0.999593 | 17,202 |
| scan_A | 1.000000 | 1.000000 | 1.000000 | 400 |
| scan_sU | 1.000000 | 1.000000 | 1.000000 | 447 |
| sparta | 1.000000 | 1.000000 | 1.000000 | 2,823 |
| mqtt_bruteforce | 0.998279 | 0.996906 | 0.997592 | 2,909 |

### Supplementary author-side confusion matrix

Transcribed from [the November 5 handoff JSON in #46](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/6f1f40fb335182ef122ceca578c2d11e07a6e1e9/results/model-handoff-verification.json). **Not a newly generated final artifact or independent result.** Rows are true classes; columns are predictions.

| True / predicted | normal | scan_A | scan_sU | sparta | mqtt_bruteforce |
|---|---:|---:|---:|---:|---:|
| normal | 17,197 | 0 | 0 | 0 | 5 |
| scan_A | 0 | 400 | 0 | 0 | 0 |
| scan_sU | 0 | 0 | 447 | 0 | 0 |
| sparta | 0 | 0 | 0 | 2,823 | 0 |
| mqtt_bruteforce | 9 | 0 | 0 | 0 | 2,900 |

Total: 23,781; diagonal: 23,767. All 14 errors are between normal and MQTT brute-force. Perfect scan/Sparta scores apply only to this holdout.

**Class-order issue fixed in #48 on November 17:** [commit 5f480fd](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/commit/5f480fd6c9aae0544ce340d138724259fc8feeb2) replaces the alternate order with **`0 normal, 1 scan_A, 2 scan_sU, 3 sparta, 4 mqtt_bruteforce`**, matching preprocessing, LIME and the stored handoff matrix. Read names from data/model or explicitly reorder both axes together; never apply alternate labels to unchanged values. The fix is under review, not merged. #45 prints the RF matrix but does not save a labeled final artifact. Save final RF matrix, predictions and per-class report together; specificity is one-vs-rest. The newly saved reference-classifier CSV is not a substitute for final RF outputs.

## 6. Explainability and exploratory work

[SHAP in #45](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/371aff13431f58a675824a8d713f8056411a27de/results/shap/README.md) uses TreeExplainer on 10 randomly selected test records per class (50 total), seed 42, averaging absolute SHAP values over selected records and classes. Top recorded features: `bwd_num_bytes` (0.055184), `fwd_num_bytes` (0.036965), `bwd_max_pkt_len` (0.032152). The small balanced sample differs from natural class prevalence; these explain model behavior, not causes of attacks.

LIME already exists in #45. Its [configuration](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/371aff13431f58a675824a8d713f8056411a27de/results/lime/run_config.json) records seed 42, 1,000 perturbation samples, 10 features and test indices `[0, 25, 5, 3, 31, 4864]`. Final review must link those cases to the exact final arrays/model, interpret them and confirm regenerated outputs. No unverified local explanation is interpreted here.

[Port ablation](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/371aff13431f58a675824a8d713f8056411a27de/docs/port-ablation.md) records **99.945335%** without source/destination ports versus **99.941129%** with them: a one-error improvement on the same test set. This is exploratory sensitivity evidence, not grounds for choosing a replacement baseline using test feedback or a statistically established improvement.

## 7. Limits and next experiments

- **Fidelity:** preprocessing/settings differ from the paper. Close accuracy does not establish identical implementation or explain the gap. The rounded paper score supplies neither matched predictions nor an uncertainty analysis.
- **Generalization:** random stratification does not test unseen devices/networks/sessions. The [feasibility review](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/371aff13431f58a675824a8d713f8056411a27de/docs/generalization-limitations.md) found only 38 IP pairs, with Sparta restricted to one pair; a conventional IP-pair-disjoint five-class test is unsupported by these identifiers.
- **Next fidelity experiment (not run):** freeze raw hashes/partition membership and compare the baseline to a separately specified paper-style encoding/scaling configuration, fitting learned transforms on training data. Hypothesis: scaling alone may have little effect on the tree model; encoded IPs may change results or expose shortcuts. This tests candidate causes, not a guaranteed route to the published score.
- **Next generalization experiment (not run):** obtain independent labeled MQTT traffic or reliable session identifiers covering all classes, then evaluate a frozen model. Expected diagnostic: whether performance changes when capture-specific cues change. Required independent data is not verified; no numerical outcome is claimed.
- **Acceptance:** author-side repeatability and a blocked teammate attempt are not independent success. Refresh evidence against merged final code before calling the report final.

## 8. Reproducing the current verification

Another teammate can use the [Colab reviewer notebook](https://colab.research.google.com/github/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/mvpmvp/final-data-verification/notebooks/verify_pr46_colab.ipynb), enter their own name and run all cells in an authorized runtime. It obtains the current #46 head, runs tests, downloads/checks the selected mirror, rebuilds twice and records versions/counts/hashes. Attach the evidence ZIP to #46. Expected: **six tests pass; 95,120 train; 23,781 test; 27 features**. Download/import failure is not a pass. No Windows protection needs disabling.

The [dataset demo guide](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/6f1f40fb335182ef122ceca578c2d11e07a6e1e9/docs/dataset-demo.md) supplies checkout, constrained-install and local verification commands. Model/XAI commands are in #45. These are **separate review branches, not a verified single-command pipeline on main**. After #46 merges, update #45, preserve training-only selection, and run preparation/model/explanations in one recorded environment; then reconcile #47/#48.

## 9. Remaining acceptance checklist

- [ ] Independent teammate completes #46 with source commit, versions, six-test log, raw checksums, counts and logical hashes; reviewer records approval.
- [ ] Merge #46 first; update/review #45 and rerun with final arrays; review/integrate #47/#48, preserving authorship/leakage controls.
- [x] Correct #48's class mapping and add explicit labeling/reordering rules (under review).
- [x] Implement/score the separate simple reference and save hash-linked evidence, explicitly retrospective (under review).
- [ ] Save final RF labeled confusion matrix, prediction/per-class outputs, environment and model/data identifiers after integration.
- [ ] Review SHAP/LIME cases and regenerate against the final integrated model.
- [ ] Compare official-source contents or retain an explicit provenance limitation accepted by team/instructor.
- [ ] Record the final clean-checkout run and synchronize all Wiki results to its commit.
- [ ] Finish slides, README contribution table, individual confirmations and rehearsal; verify Canvas links, presentation slot and deadlines.

The [course hub](https://uiwcyber.github.io/cis3370-public/course-hub.html#capstone) and [presentation rubric](https://uiwcyber.github.io/cis3370-public/capstone/capstone-presentation-rubric.html) govern delivery: recording of the clean-checkout pipeline in the repository, 10–15 minutes plus Q&A, and each member presents their own stories. This report cannot attest to unseen Canvas submissions or offline materials.

## 10. Contributions and snapshot

| Member | Evidenced work | Status |
|---|---|---|
| Kien Nguyen | Dataset inspection/preparation, hashes, leakage tests, handoff check, reviewer route, Wiki report synthesis | #5/#16 merged; #46 under review; author-side verification |
| Nastassja Monreal | Coordination, claim corrections, Wiki, access/environment/method documentation, presentation outline | #47 under review; coordination ongoing |
| Yassin Khodir | RF, retraining record, SHAP/LIME, port ablation, generalization review | #45 under review |
| Mia Gonzalez | Evaluation plan, baseline metrics, dashboard, blocked independent-review evidence | #48 under review; #24/#25/#26 closed but deliverables unmerged; independent pass pending |

This is an evidence summary, not agreed point credit or final member sign-off. See [Contribution Summary](Contribution-Summary) and `CONTRIBUTIONS.md`.

Reviewed heads: **#45 `371aff13431f58a675824a8d713f8056411a27de`**, **#46 `6f1f40fb335182ef122ceca578c2d11e07a6e1e9`**, **#47 `c9f3fffd55724a42e905bd04c1267fa28d4394f0`**, **#48 `5f480fd6c9aae0544ce340d138724259fc8feeb2`**. The original #48 RF evaluation document is pinned at its earlier `6c884a0` snapshot; the class-order/reference update is pinned separately. [Live PRs](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pulls) show subsequent status.
