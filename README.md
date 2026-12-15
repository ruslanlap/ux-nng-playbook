# UX NNG Playbook

Turn “make this easier to use” into a user flow, a prioritized fix list, or a usability test your team can actually run.

| Mode | Ask your agent | What you get |
| --- | --- | --- |
| Design | “Design mobile appointment booking for a first-time visitor.” | User flow, key UI states, accessibility requirements, and acceptance checks |
| Audit | “Audit this screenshot. Separate visible problems from behavior we haven't tested.” | Findings with evidence, impact, priority, fixes, and retest steps |
| Usability test | “Plan a moderated test for booking and recovering from an unavailable slot.” | Recruitment criteria, neutral tasks, observable success, and iteration decisions |

## Install

From the project directory, with Node.js 22.20+ and the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add ruslanlap/ux-nng-playbook --skill ux-nng-playbook
```

Select your agent, then ask it to use `ux-nng-playbook` and attach the artifact or describe your goal. For manual installation, copy the [skill folder](skills/ux-nng-playbook/) into your agent's skill directory. The skill itself has no runtime dependencies.

## Example

[See all three modes on one clinic booking flow](examples/appointment-booking.md). A screenshot can show that a date marker is unlabeled; it cannot tell you whether retries create duplicate bookings. The playbook keeps those statements separate and gives you a check for each.

## Attribution

This is an independent, unofficial project. It is not affiliated with or endorsed by Nielsen Norman Group. Credits and links to Jakob Nielsen's heuristics and the NN/g methods are in [the skill](skills/ux-nng-playbook/SKILL.md#sources). No NN/g articles, templates, illustrations or branding assets are redistributed. The [MIT license](LICENSE) covers only this repository's original material.
