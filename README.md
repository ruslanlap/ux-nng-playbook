# UX NNG Playbook

**English** · [Українська](README.uk.md)

“Make this easier to use” doesn’t tell your team what to build, fix first, or test. This Agent Skill turns that feedback into a flow with acceptance checks, a prioritized fix list, or a usability-test plan your team can run.

## Live audit demo

![Real Hermes CLI audit: unlabeled date markers become a fix task; unknown booking behavior becomes a verification task.](assets/audit-demo.gif)

Real agent output on an illustrative clinic booking brief. [Read the prompt and full response](examples/live-audit.md).

## Install and activate

From your project directory, with Node.js 22.20+ and the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add ruslanlap/ux-nng-playbook --skill ux-nng-playbook
```

Select your agent if prompted. Then ask it to use `ux-nng-playbook` and share the user’s goal or the artifact you want reviewed. For example:

> Use `ux-nng-playbook` to audit this screenshot for first-time mobile users. Separate what you can see from what still needs testing.

For manual installation, copy the [skill folder](skills/ux-nng-playbook/) into your agent’s skill directory. The skill has no runtime dependencies.

## Choose a mode

![Three independent UX modes: design a flow, audit an interface, or plan a usability test.](assets/workflow.svg)

Start with who needs to do what and on which device. Pick the mode that fits the decision:

- **Design** when you’re building or revising a flow. Get the steps, key states (including errors and recovery), accessibility requirements, and acceptance checks.
- **Audit** when there’s already an interface to inspect. Get prioritized fixes and retest steps, with evidence labeled **Observed**, **Inferred**, or **Not checked**.
- **Usability-test plan** when you need to see what people actually do. Get recruitment criteria, neutral tasks, observable success criteria, and a rule for what to change based on the results.

For heuristic reviews, use the [10-question audit checklist](skills/ux-nng-playbook/references/audit-checklist.md). It also includes follow-up checks for navigation, visual hierarchy, accessibility, research method, and retesting.

Ask for a **Mermaid diagram** to visualize the proposed flow and recovery paths; a text fallback works without a renderer. Audits and test plans include **Markdown TODOs**. These do not create issues or change a tracker.

## Example: mobile clinic booking

The [worked example](examples/appointment-booking.md) uses all three modes. The screenshot description mentions unlabeled dots beside dates. It can’t tell you whether retrying after a timeout could create a duplicate booking. That risk needs a staging check, not a bug label. This is an example, not participant research.

## Sources and scope

The playbook draws on Jakob Nielsen’s usability heuristics and Nielsen Norman Group’s guidance on heuristic evaluation and usability testing. See the [original readings and author credits](skills/ux-nng-playbook/SKILL.md#sources).

This is an unofficial, non-exhaustive playbook, not affiliated with or endorsed by Nielsen Norman Group. It doesn’t replace participant research or establish accessibility conformance. The [MIT license](LICENSE) covers only this repository’s original material, not the linked NN/g resources.
