# Reproduction Method

## Pipeline

1. Acquire and verify the approved dataset.
2. Create the documented train/validation/test split.
3. Fit preprocessing on training data only.
4. Run the baseline using frozen seeds and configuration.
5. Run the selected paper method under matched conditions.
6. Save raw outputs and calculate the exact target metric.
7. Compare reproduced and published values.
8. Repeat from a clean checkout.

## Required controls

- Fixed and recorded random seeds
- Pinned dependency versions
- No train/test leakage
- Identical metric definitions
- Versioned configurations
- One documented command per experiment
- Logs linked from the Experiment Log

## Method mapping

| Paper step | Repository module/command | Assumption or deviation |
|---|---|---|
| TBD | TBD | TBD |

## Reproduction command

Add the final command here only after it works from a clean checkout.