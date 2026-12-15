# UX audit checklist

**English** · [Українська](audit-checklist.uk.md)

Original audit prompts adapted from [Jakob Nielsen’s ten usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/). Apply them to a defined task and audience, not as a compliance score. For each relevant check, record the evidence or name the next test. Skip irrelevant checks; do not turn untested behavior into a finding.

1. **System feedback:** After an action, can users tell promptly whether the system is waiting, succeeded, or needs attention?
2. **Real-world fit:** Do labels and the order of steps match how the audience talks about and performs the task?
3. **Control and recovery:** Can users cancel, go back, or undo where appropriate without losing work unexpectedly?
4. **Consistency:** Do equivalent controls use the same labels and behavior across the flow and follow applicable platform conventions?
5. **Error prevention:** Can users spot and correct invalid or risky choices before committing, and is repeat submission handled safely?
6. **Recognition:** Are relevant choices, constraints, and earlier selections visible where users need them, rather than left to memory?
7. **Efficiency:** Can returning users repeat common tasks faster without making the first-time path harder to find or use?
8. **Focus:** Do scale, contrast, and grouping bring the essential information and action forward, without unrelated elements competing for attention?
9. **Error recovery:** Does the error explain what went wrong in plain language and offer a next step that preserves usable input?
10. **Help:** Can users find concise, task-specific help at the point where they get stuck?

## Targeted follow-ups

- **Navigation:** When categories are still unknown, use [card sorting](https://www.nngroup.com/articles/card-sorting-definition/) to learn how people group content. When a hierarchy already exists, use [tree testing](https://www.nngroup.com/articles/tree-testing/) to check whether people can find key destinations from labels and structure alone.
- **Visual hierarchy:** Inspect the task at its actual viewport size. Identify which element draws attention first and whether it matches the next meaningful decision. Verify the proposed change on the same task. See [visual hierarchy](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/).
- **Accessibility:** On a runnable interface, check keyboard operation and focus, screen-reader names and status updates, contrast, and non-color cues. Record each result separately from what a screenshot cannot verify. For a web conformance claim, evaluate the applicable [WCAG 2.2](https://www.w3.org/TR/WCAG22/) criteria and scope separately; these spot checks are not enough.
- **Research method:** Use interviews or field observation to learn about goals and context, a usability test to see where a flow breaks, and available analytics to estimate how often a measured event happens. State what the chosen method cannot answer. See [NN/g’s method guide](https://www.nngroup.com/articles/which-ux-research-methods/).
- **Iteration:** Record the issue and the change, then rerun the same task and success criteria on the revised version. Check that the fix did not break a nearby task; retain the result and decide whether to keep or revise the change. See [iterative interface design](https://www.nngroup.com/articles/iterative-design/).

For a formal heuristic evaluation, have reviewers inspect the same scope independently before comparing and deduplicating findings. See [NN/g’s evaluation guidance](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/).
