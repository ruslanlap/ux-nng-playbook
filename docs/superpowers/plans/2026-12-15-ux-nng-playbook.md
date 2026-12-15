# UX NNG Playbook Implementation Plan

**Goal:** Publish an unofficial, portable Agent Skill for design, UX audit, and usability-test planning.

**Architecture:** One Markdown skill with mode-specific outputs and a shared evidence contract. README and a worked example are the only user-facing companion material.

**Tech Stack:** Agent Skills Markdown/YAML, Git, GitHub.

**Spec:** [Design](../specs/2026-12-15-ux-nng-playbook-design.md).

- [ ] Run an agent on a realistic brief without the skill; retain its actual output for comparison.
- [ ] Write `skills/ux-nng-playbook/SKILL.md`, `README.md`, and `examples/appointment-booking.md`. Keep the skill dependency-free and credit NN/g without copying its articles.
- [ ] Repeat the original brief with the skill. Check evidence boundaries, failure-state coverage, and the neutrality of test tasks. Validate frontmatter, skill discovery and links.
- [ ] Commit, publish `ruslanlap/ux-nng-playbook` as public, and read back the default branch and commit.
