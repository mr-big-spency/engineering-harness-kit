# How the engineering harness works

Start with the [setup interview](setup-prompt.md) and [standards](standards-prompt.md). Answer one essential decision at a time. The Coordinator records the outcome, acceptance tests, budget, access limits, time zone, model policy and stopping condition. A new project inherits no permissions.

```mermaid
flowchart LR
    Owner[Owner] -->|Scope| C[Coordinator]
    C -->|Small assignments| S[Specialists]
    S -->|Code and evidence| P[Private PR]
    P -->|Automated checks| C
    C -->|Verified outcome| Owner
```

**Keep coordination small.** Generate a short brief from authoritative records. The Coordinator sets priorities, handles exceptions and verifies outcomes. Development owns implementation, Testing checks it independently. Activate other roles for relevant risks. Keep independent security and privacy review. Use the lowest sufficient approved effort. Bound summaries and keep full logs private.

**Deliver once.** Give each task a check, file scope, responsible role and named recipient. Save the branch and remote lease checkpoint together at meaningful boundaries and within ten minutes of active edits. Keep one PR for the change, docs and decisions. Let scripts wait for CI and verify the exact reviewed revision, merged tree and main checks. Record the receipt on the PR. Avoid a second PR for bookkeeping alone.

**Recover safely.** On [resume](run-prompt.md), verify current access, the claim, local edits and last tested revision. A distinct authorized user can take over after release or expiry. A saved checkpoint may still fail tests. Record any inaccessible edits. Honor the owner’s approval register and cost limits. Ask only for unresolved decisions through approved channels.

**Operate responsibly.** Follow the [UI specification](ui-specification.md) where applicable. Use fictional data and self-stopping local rehearsals. Verify cleanup, private staging closure and rollback. Keep narration separate from actual screen-reader evidence. Maintain one reviewed source for reusable prompts and verify any authorized public export.

**Measure and stop.** Separate read-only reporting, recovery checks and retrospectives. Confirm each interval and stop condition. Skip repeated investigation when evidence is unchanged. Report progress, risks and remaining time with external waits separate. Every 24 hours use the existing retrospective to check usage. Assign each material finding, apply safe fixes and measure the effect after three comparable deliveries. At the agreed finish line, verify release evidence and handoffs, send the owner a linked report, confirm delivery and stop delivery timers. Preserve operational monitoring and deletion duties. Reopen on regression.
