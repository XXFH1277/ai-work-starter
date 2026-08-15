# Personal knowledge lifecycle

The knowledge base is work memory and evidence, not a chat archive.

## Minimum structure

```text
我的AI工作库/
├── 00-主页.md
├── 00-公共依据/
├── 01-工作与约束/
├── 02-任务地图/
├── 03-AI实验记录/
├── 04-判断与决策/
├── 05-失败与反例/
└── 06-已验证资产/
```

## Object types

- **work-profile** — responsibilities, recipients, outcomes, resources, constraints.
- **concept** — the user's own definition or working belief, with examples, counterexamples, and revision history.
- **task** — one observable result-responsibility unit.
- **experiment** — baseline, intervention, evidence, and review decision.
- **decision** — a human judgment with reasons and alternatives.
- **failure** — an error, rejected output, boundary case, or counterexample.
- **asset** — a method reused successfully within a stated scope.

## Shared metadata

```yaml
type: concept | work-profile | task | experiment | decision | failure | asset
created:
updated:
source_type: first-hand | human-judgment | ai-suggestion | external-source
status: observed | testing | reused | repeatedly-supported | validated | needs-revalidation | questioned | deprecated
sensitivity: public | internal | private | restricted
related_task:
outcome:
boundary:
counterexample:
falsification_condition:
review_date:
```

## Promotion gates

Use this lifecycle:

`observed -> testing -> reused -> repeatedly-supported -> validated`

- Never promote raw AI output.
- Require user confirmation before writing or promotion.
- Require at least two real uses before creating an asset; more evidence may be necessary for high-risk or variable tasks.
- Record the environment, model or tool, maintenance cost, boundaries, and failures.
- Treat “validated” as scoped and revisable, not universal proof.

## Downgrade triggers

Set `needs-revalidation`, `questioned`, or `deprecated` when:

- the task, data, model, policy, organization, or acceptance criteria change;
- a serious counterexample appears;
- maintenance or review cost rises materially;
- the method cannot be reproduced;
- the underlying source expires or is corrected.

## Do not store

- secrets, credentials, or unnecessary personal data;
- complete chat logs by default;
- untested prompt collections presented as assets;
- public claims without source and retrieval date;
- generic personality labels;
- duplicate summaries without new evidence.

Use friction as a quality filter: propose a compact record and ask the user to confirm what deserves permanence.

## Public and personal layers

- The public evidence layer supplies sourced starting points and counterexamples. It must not contain claims about the user's actual work.
- The personal layer records first-hand work facts, private constraints, user judgments, experiments, and failures. It is private by default.
- When a personal observation conflicts with public research, preserve the conflict and turn it into a testable question. Do not let either source silently overwrite the other.
- A concept record should include the user's definition, why it matters, one concrete example, one counterexample, unresolved disagreement, and the condition that would cause revision.
