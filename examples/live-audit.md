# Live audit demo: Hermes CLI

This is one real Hermes CLI response, not a usability study or a benchmark. The clinic scenario is illustrative. The run supplied the published [`SKILL.md`](../skills/ux-nng-playbook/SKILL.md) and its [audit checklist](../skills/ux-nng-playbook/references/audit-checklist.md) verbatim in the prompt. It did not use native skill discovery. The GIF displays the user brief and the response in separate frames without rewriting them.

## User brief

```text
Audit this mobile clinic booking prototype. The only evidence is a screenshot description: a date picker, three unlabeled gray dots beside dates, and a Next button. Nothing after Next is shown. Use the supplied ux-nng-playbook and return the audit and TODOs in English. Keep the answer under 150 words. Do not use tools or make changes. This is a demo fixture, not real patient data.
```

## Captured response

Scope: Assuming patients are choosing an appointment date on a phone. Evidence is limited to the demo screenshot description; nothing after Next is shown.

A · Medium · Observed: Three unlabeled gray dots beside dates leave patients guessing what they mean. Heuristic: recognition rather than recall. Fix: label meaningful dots in plain language without relying on color; remove them if decorative. Retest date choice without prompting. Exposure unknown.

B · High-priority verification · Not checked: Next’s behavior is unknown. Heuristics: system feedback and error prevention. Verify what Next does with and without a valid date, and whether users can tell when a booking is confirmed.

TODOs
- [ ] Medium · Fix A: Clarify or remove dots. Done when users can choose a date without guessing.
- [ ] High · Verify B: Exercise Next in the demo. Done when validation, the destination, and booking status are documented.
