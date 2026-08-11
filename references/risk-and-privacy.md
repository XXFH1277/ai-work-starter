# Risk and privacy

## Classify information

- **Public** — intentionally public and safe to redistribute.
- **Internal** — organizational information not intended for the public.
- **Private** — personal, customer, employee, contractual, or commercially sensitive information.
- **Restricted** — credentials, regulated records, protected health or financial data, state or trade secrets, or data whose handling is controlled by law or contract.

Never treat an AI provider, local model, VPN, or enterprise account as automatically compliant. Verify the actual policy, contract, retention, network, and access controls when they matter.

## Choose the deployment boundary

Use the least expansive environment that can perform the task:

1. public external tool for public or properly anonymized data;
2. approved domestic or enterprise service for permitted internal data;
3. private cloud, isolated network, or local deployment when required;
4. no AI processing when controls are insufficient.

Local deployment reduces some transmission risks but does not remove access control, logging, model leakage, backup, maintenance, or operator risks.

## Classify actions

| Action | Default control |
|---|---|
| Draft or private analysis | human review before use |
| Modify internal records | preview, audit log, rollback |
| Send messages or publish | explicit user approval |
| Spend money or sign commitments | authorized human execution |
| Medical, legal, financial, safety decision | qualified professional judgment |
| Delete or overwrite material data | exact target verification and recoverable method |

## Privacy-minimizing alternatives

- use synthetic or redacted samples;
- replace names and identifiers with stable aliases;
- retrieve only the minimum relevant records;
- keep sensitive raw material outside the knowledge base;
- store pointers and classifications instead of secrets;
- document what was excluded from the experiment.

## Stop gate

Stop when the task requires data, access, or an action that is not authorized. Explain the conflict and propose a smaller safe test rather than silently weakening controls.
