> **Current integrated checkpoint, December 1:** PRs #45–#54 are merged. [Canonical report](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/final-reproduction-report.md) and [current source review](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/paper-parameter-review.md) supersede older pending-merge notes below. Main c31d10d passed 12 tests. The clean Windows run at source 6bdf5cb took 97.969 seconds excluding installation. Independent teammate verification, final owner/member confirmations, deck export and human rehearsal remain pending. Earlier dated updates retain their original historical scope.

> **December 1 integration update:** PRs #46, #49/#45, #48 and #47 are merged. Main commit `a3202c1ef57096ba539d870f68247d457b71059f` passed ten AI-run unit tests, the full-data verifier (95,120 train / 23,781 test / 27 features), and an RF retraining at 99.941129% with 14 errors. Saved predictions, a labeled matrix and SHAP/LIME provenance are in the repository. The coordinator reports teammate verification complete, but its dated evidence still needs linking. Human rehearsal and final contribution confirmations remain open.

[Current repository evidence](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/model-completion.md) and [remaining checklist](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/blob/main/docs/submission-readiness.md).

# Dataset and Access

**Status:** MQTT-IoT-IDS2020 Bi-flow files have been selected, loaded, and verified for the team baseline. Final leakage-safe verification merged in PR #46.

## Dataset Record

| Field | Value |
|---|---|
| Dataset | MQTT-IoT-IDS2020 |
| Representation | Bi-flow |
| Used by | XMID-MQTT |
| Task | Five-class intrusion detection |
| Official record | [University of Strathclyde](https://pureportal.strath.ac.uk/en/datasets/mqtt-iot-ids2020-mqtt-internet-of-things-intrusion-detection-data/) |
| IEEE DataPort DOI | [10.21227/bhxy-ep04](https://doi.org/10.21227/bhxy-ep04) |
| License | CC BY 4.0 |
| Companion code | [AbertayMachineLearningGroup/MQTT_ML](https://github.com/AbertayMachineLearningGroup/MQTT_ML) |
| Verified team mirror | [Kaggle mirror](https://www.kaggle.com/datasets/ogunyemioluwapelumi/mqtt-iot-ids2020-private) |

The official record is authoritative for provenance and licensing. A mirror is only an alternate host and must be checked against the verified inventory and hashes.

## Required Bi-flow Files

| File | Row selection | Assigned class |
|---|---|---|
| `biflow_normal.csv` | `is_attack == 0` | normal |
| `biflow_scan_A.csv` | `is_attack == 1` | scan_A |
| `biflow_scan_sU.csv` | `is_attack == 1` | scan_sU |
| `biflow_sparta.csv` | `is_attack == 1` | sparta |
| `biflow_mqtt_bruteforce.csv` | `is_attack == 1` | mqtt_bruteforce |

## Verified Inventory

| File | Raw rows | Selected rows |
|---|---:|---:|
| biflow_normal.csv | 86,008 | 86,008 |
| biflow_scan_A.csv | 25,693 | 19,907 |
| biflow_scan_sU.csv | 39,664 | 22,434 |
| biflow_sparta.csv | 91,318 | 14,116 |
| biflow_mqtt_bruteforce.csv | 16,696 | 14,544 |

- Raw total: 259,379 rows; 32 columns per file
- Rows selected for the five scenarios: 157,009
- Records after identifier removal and within-class feature deduplication: 118,901
- Final split: 95,120 training and 23,781 testing records
- Final baseline: 27 features

The binary `is_attack` field is used only to select scenario rows and is then removed from model inputs to prevent direct target leakage.

## Local Storage

Place the five CSVs in `data/raw/kaggle-replication/`. Raw CSVs and generated files under `data/processed/` must not be committed.

Detailed hashes and verification evidence are in `docs/dataset-verification.md` on the repository. Expanded access documentation merged in [PR #47](https://github.com/n4stam0on/Intrusion-Interceptors-Pipeline-Capstone/pull/47).

## Related Work

- PR #46 — final data handoff verification
- PR #47 — dataset access and methodology documentation
- Issues #1, #18, #21, #31, and #37
