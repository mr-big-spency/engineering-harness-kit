# How the engineering harness works

Below 4% remaining, checkpoint immediately.

Start with the [setup interview](setup-prompt.md) and [standards](standards-prompt.md). Ask one question at a time. Register owner requirements and agent assumptions separately with origins, tests, status and evidence. A new project inherits no permissions.

```mermaid
flowchart LR
    Owner[Owner] -->|Scope| C[Coordinator]
    C -->|Small assignments| S[Specialists]
    S -->|Code and evidence| P[Private PR]
    P -->|Automated checks| C
    C -->|Verified outcome| Owner
```

**Choose the highest applicable tier.** Lightweight covers one low-risk component. Standard applies to 2–4 components or sensitive data. Enterprise applies to 5+ components, regulated work or multiple teams. Start with one concise record, add handoffs across components at standard, and review dependencies across teams at enterprise.

**Keep coordination small.** Run the planner at assignment and handoff. Default to isolated briefs without inherited history. Testing independently checks Development’s work. Select relevant roles and rule sections only. Preserve mandatory gates and independent security and privacy review. Use the lowest sufficient approved effort. Bound summaries and keep full logs private.

**Deliver frequent betas.** Follow the Agile Manifesto (https://agilemanifesto.org/). Choose small vertical slices with customers. After each usable change passes checks and gates, provide an approved link or build, access and trial steps, changes and limitations. Use feedback to reprioritize the backlog.

**Verify each task.** Assign a check, files, owner and recipient. Save the branch and remote lease checkpoint together at meaningful boundaries and within ten minutes of active edits. Reuse passing local suites only for verified administrative-only diffs in matching environments. Validate current docs and exact-revision CI, including merge and main checks. One command validates closure and refreshes the ledger with rollback. Record the receipt on the PR.

**Recover safely.** On [resume](run-prompt.md), verify current access, the claim, local edits and last tested revision. Authorized successors take over after release or expiry. A saved checkpoint may still fail tests. Record any inaccessible edits. Honor the owner’s approval register and cost limits. Ask only for unresolved decisions through approved channels.

**Operate responsibly.** Follow the [UI specification](ui-specification.md) where applicable. On harness changes and weekly during the active retrospective, simulate interruption, incorrect evidence and overload offline with fictional data. Honor pauses and add no timer. Verify cleanup, private staging closure and rollback. Keep narration separate from actual screen-reader evidence. Maintain one reviewed source for reusable prompts and verify any authorized public export.

**Measure and stop.** Separate read-only reporting, recovery checks and retrospectives. Confirm each interval and stop condition. Skip repeated investigation when evidence is unchanged. Report progress, risks and remaining time with external waits separate. Every 24 hours use the existing retrospective to check usage. Compare uncached input plus output tokens per deliverable with soft ranges (routine 1–4k, involved 4–12k, critical 12–30k). Automatically capture scoped token counter deltas per unit when available. Mark gaps unknown. Exclude transcripts. Investigate overruns and recalibrate after three comparable deliveries. Assign findings and verify fixes. At completion, verify release and handoffs, confirm owner receipt of the linked report and stop delivery timers. Preserve operational monitoring and deletion duties. Reopen on regression.
