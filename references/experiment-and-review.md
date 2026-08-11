# Experiment and review

## Baseline

Prefer observed data. If none exists, collect 3–5 working days of lightweight records:

- number of cases;
- active time and waiting time;
- rework and correction time;
- error or omission count;
- recipient acceptance or adoption;
- exceptional cases.

Label remembered estimates as estimates. Do not compare precise experiment data with an unqualified memory claim.

## Minimum experiment card

```yaml
experiment_id:
task:
owner:
status: designed | running | reviewed | paused | stopped
baseline_window:
sample:
ai_role:
human_checkpoints:
success_criteria:
failure_criteria:
stop_conditions:
privacy_controls:
expected_setup_cost:
expected_review_cost:
review_date:
```

Keep the sample representative but small enough to review completely. Fix the prompt, model, inputs, and acceptance criteria during a comparison unless the experiment explicitly tests one of them.

## Review questions

1. What actually happened, case by case?
2. Which baseline metric changed, and by how much?
3. How much setup, review, correction, and maintenance time was required?
4. Which outputs were rejected or materially edited?
5. What new errors appeared?
6. Did the recipient accept or use the output?
7. What contextual factors could explain the result?
8. Would the result survive a second use?
9. Continue, modify, pause, stop, or revalidate?

## Decision rules

- **Continue** when benefit exceeds total burden and errors remain controllable.
- **Modify** when the task is valuable but inputs, role allocation, or checks are weak.
- **Pause** when evidence or authority is missing.
- **Stop** when review cost, risk, or maintenance erases the benefit.
- **Revalidate** when the environment changed materially.

Do not average away serious failures. Preserve rejected cases and counterexamples.
