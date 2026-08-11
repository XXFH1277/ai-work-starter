# Task selection and role allocation

## Score candidates

Rate each factor from 1 to 5. Record the reason, not only the number.

| Factor | 1 | 5 | Direction |
|---|---|---|---|
| Frequency | rare | frequent | higher is better |
| Outcome value | marginal | important | higher is better |
| Input readiness | missing/unstructured | available/usable | higher is better |
| Verifiability | subjective/delayed | clear/fast | higher is better |
| Workflow stability | changes constantly | stable | higher is better |
| Time-saving potential | small | large | higher is better |
| Human review cost | high | low | higher is better |
| Error cost | severe | low/reversible | higher is better |
| Privacy compatibility | incompatible | safe within controls | higher is better |

Do not reduce selection to a total score. Treat these as veto checks:

- missing authority or required access;
- unacceptable privacy exposure;
- severe, hard-to-detect errors;
- no feasible human review;
- no representative sample or baseline.

Recommend the task with the strongest combination of value, testability, reversibility, and context readiness—not necessarily the most exciting task.

## Allocate human and AI roles

AI is better suited to:

- transforming well-defined inputs;
- generating alternatives;
- extracting, classifying, comparing, or formatting;
- applying explicit checklists at scale;
- drafting reversible outputs.

Humans must retain:

- responsibility for objectives and acceptance;
- ambiguous trade-offs and relationship context;
- authorization and irreversible actions;
- high-impact professional judgment;
- review of factual, legal, ethical, safety, or reputational risk.

Use four roles when helpful:

1. **AI drafts, human approves** — default for externally used output.
2. **AI analyzes, human decides** — default for decisions.
3. **Human acts, AI checks** — useful when execution is sensitive.
4. **AI acts within a sandbox, human audits** — only for reversible, bounded work.

## Selection output

For each candidate show: value, testability, main risk, required human checkpoint, and reason to choose or defer. Finish with one recommended first experiment.
