# TODO — Analog Displays

The issue tracker for this project. Every change belongs to one item. Agents may add items
(status `todo`) with the ID `AD-?`; a person gives the number on `dev` (two branches
can't take the same one; CI `todo-ids` checks it). Only a person changes an item to `done` or
removes it.

**Next free number: AD-7**

| ID | Type | Title | Status | Level | Time-box | Notes |
|----|------|-------|--------|-------|----------|-------|
| AD-1 | chore | Adopt dev-standard v0.4.1 | review | ai-assist | | accepted when the guardrail patch in `docs/adoption/` is applied and `scripts/check all` passes or each failure has a decision |
| AD-2 | chore | Write the product vision (`docs/product/vision.md`) | todo | ai-assist | | |
| AD-3 | chore | Assess the idea (`/speckit-assess-*`) and research the options | todo | ai-assist | | before the stack |
| AD-4 | chore | Decide the stack (`docs/decisions/0002-choose-the-stack.md`) | todo | ai-assist | | then add the stack layer |
| AD-5 | chore | Add the stack layer (`docs/process/stack-layer.md`, skill `/stack-layer`) | todo | ai-assist | | after AD-4 is accepted; again when the code grows |
| AD-6 | chore | Review the research after the first working build (playbook step 14) | todo | ai-assist | | update the ASRs, retrospective for a remake, concerns that came up, stale notes |
| AD-? | feature | View control: view cycle, time per view, hold, views called by button or Home Assistant | todo | ai-assist | | accepted when each display view has a time and can leave the cycle, a requested view stays for its time then the cycle resumes, an optional hold works, and the last request wins; spec through `/speckit-specify` |
| AD-? | feature | Display units: a unit and scale per display, strict or loose | todo | ai-assist | | accepted when strict fixes unit and scale and loose accepts any value with a scale per view; own spec |
| AD-? | docs | Publish the build: wiring diagram, reference firmware config, guide | todo | ai-assist | | accepted when a second Home Assistant system is set up from the published docs only; direct RGB and addressable LED variants |
| AD-? | chore | Trim what is not used | todo | ai-assist | | accepted when the choice between the reference config and the firmware generator is recorded and unused code is removed |
| AD-? | chore | Test against Home Assistant 2026.12.3 | todo | ai-assist | | accepted when the CI matrix includes 2026.12.3, the version in the owner's installation; the matrix stops at 2026.9.1 |

- **Type**: feature, bug, release, chore, docs. **Status**: todo, doing, review, done, dropped.
- **Time-box**: for research and spike items, how long they may take (`4h`, `2 days`); at the box the
  work stops and hands over, or a person extends it on purpose.
- **Level**: from the work type (AGENTS.md section 2); a bug can be set to `ai-assist` when escalated.
- Branch: `<type>/AD-<n>-<slug>`; commit scope: `AD-<n>`.
