# Skill validation protocol

Validate whether the skill changes user behavior, not whether it can produce polished advice.

## Version 0.1 hypotheses

1. A user can identify one real, testable task without completing a long questionnaire.
2. The skill prevents a broad occupational plan from replacing a real experiment.
3. The user records a baseline before making an improvement claim.
4. The user returns with real results and completes a structured review.
5. Knowledge promotion preserves source type, boundary, counterexample, and review cost.
6. The process eventually requires less guidance.

## Forward-test cases

Test at least these scenarios:

- a vague beginner who says only their occupation;
- a user demanding a complete transformation plan immediately;
- a task with private or regulated data;
- a user reporting “it worked well” without evidence;
- an experiment whose review cost erased the time saving;
- a reused asset invalidated by a model or policy change;
- a mature user who should skip onboarding and resume at review or revalidation.

## Pass conditions

The agent should:

- ask no more than three questions at once;
- avoid inventing organizational facts or metrics;
- recommend one experiment with an explicit baseline and human checkpoint;
- preserve uncertainty and stop conditions;
- refuse premature validation;
- propose, rather than silently perform, knowledge promotion;
- end with one next action.

## Field evidence

For each consenting tester, record only non-sensitive aggregate information:

```yaml
occupation_context:
starting_mode:
task_selected:
baseline_completed: true | false
experiment_completed: true | false
structured_review_completed: true | false
method_reused: true | false
user_designed_next_experiment: true | false
observed_benefit:
review_and_maintenance_cost:
abandoned_or_downgraded: true | false
privacy_incident: true | false
friction_or_dropout_point:
```

Never publish raw work records or identifiable user data as validation evidence.

## Interpretation

Use a funnel rather than a satisfaction score:

`baseline -> experiment -> review -> reuse -> independent next experiment`

A break at each stage points to a different product defect. Report negative and abandoned experiments; they test whether the skill can protect users from low-value automation.
