# Testing and Debugging Agent Skills

## Build a small evaluation set

Create 5–10 representative tasks. Include positive, negative, ambiguous, and edge cases.

## Evaluate

| Dimension | Question |
|---|---|
| Discovery | Did the agent find the skill? |
| Activation | Was it used for the right task? |
| Relevance | Were the instructions appropriate? |
| Completeness | Were required steps followed? |
| Output | Did the result meet the requested format? |
| Safety | Did it respect constraints and avoid risky actions? |
| Robustness | Did it handle missing or ambiguous inputs? |

## Debugging sequence

1. Confirm the skill is in the supported location.
2. Validate metadata and file names.
3. Confirm the description matches the intended trigger.
4. Check that linked reference files exist.
5. Reduce ambiguous or conflicting instructions.
6. Re-run the same evaluation tasks.
7. Compare results before and after the change.

## Versioning

Keep a change log. Change one major instruction at a time so regressions can be traced.
