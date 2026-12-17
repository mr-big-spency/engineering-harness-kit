# How the engineering harness works

Paste the setup prompt as-is in an authorized checkout. The Coordinator reads the chat and repository, then asks for essential missing details about the project, its users, what success looks like, and what is approved. Resume later with the run prompt and your authorized GitHub access. [Setup prompt](setup-prompt.md) · [Run prompt](run-prompt.md)

```mermaid
flowchart LR
    Owner[Project owner] -->|Scope and approvals| Coord[Coordinator]
    Coord -->|Ready work| Roles[Named specialists]
    Roles -->|Checkpoints and checks| GitHub[Private GitHub ledger and PRs]
    GitHub -->|Evidence and open gates| Coord
    GitHub -->|Delivery history| Retro[Independent Retrospective]
    Retro -->|Improvements and follow-up| Coord
```

| Who owns the work | What to look for in GitHub |
| --- | --- |
| The Coordinator owns assignment, priorities, repository workflow, required check baselines, and acceptance. Specialists can delegate bounded tasks and validate returned evidence. The stage owner retains the lease. Approvals and role independence remain intact. The Coordinator independently verifies required Git/CI, gate, and artifact evidence and owns status, blockers, and owner communication. Architecture defines boundaries. Development and Database implement approved behavior. Development owns local build configuration. | The work packet and ledger show scope, dependencies, one assignee, `workType` (`routine` or `specialized`), the required model, effort, owner gates, and the next named owner. Confirm and follow the project owner’s model policy for all work, including delegated tasks and scheduled reviews. Choose reasoning effort independently for each unit. If a required model is unavailable, record the blocker and pause affected AI work without substituting another model. Preserve spend, access, runtime and release gates. Reuse a running session when it fits. Record approval requests, decisions, and claims as separate timestamps. Reuse matching verification evidence and preserve independent gates. |
| Testing verifies independently through normal entry points. Support owns runbooks. Deployment owns approved environment and release configuration. Monitoring checks service health and failure signals. Independent Security and Privacy reviews the release candidate. | Check results and role reports identify the exact reviewed revision, observed results, and remaining gates. For form changes, record visible submission feedback and focus in an approved browser run. Record actual screen-reader feedback where required. Verify required checks before merge. [Engineering standards companion](standards-prompt.md) |

**Short work and recovery.** Give each unit one verifiable outcome, scoped files, a bounded check, and an exact next action. Use a distinct alias, isolated checkout, and one remote stage lease. Make coherent commits on a feature branch and open a private draft PR early. Save working or failing changes atomically with the lease checkpoint at material changes and within 10 minutes of unsaved edits. Record the exact saved and latest passing revisions separately. After release or expiry, either authorized session can obtain a new lease, verify ancestry and exact-revision evidence, preserve local files, and report inaccessible edits. Save the last verified external action and safe state before a browser or owner wait that could outlast the lease.

**Approvals.** Apply only the current owner’s documented delegation. If zero-cost project approvals are delegated, verify no added third-party cost, record each grant in the register with scope, evidence, the project time zone and outcome. Use the register alone unless the owner requests chat updates. Ask about paid or uncertain commitments. Keep explicit limits, identity requirements, platform controls and independent reviews intact.

**Continuity and improvement.** The approved watchdog checks remote claims and resumes eligible work when access and capacity permit. Manual recovery starts from the last confirmed publication when the platform cannot run. When authorized, agents split useful work from blocked dependencies and run independent checks in parallel. They respect quiet hours and skip unchanged notices unless requested. The owner chooses when the watchdog reports a verified empty queue, and the report names the next prerequisite. Blocker updates identify the affected stage and whether the owner needs to act. The independent Retrospective reviews delivery at approved intervals and milestones, assigns evidence-backed findings to the Coordinator, and measures the results after existing specialists implement approved improvements.

**Keep the kit current.** Update setup and run prompts with material harness changes. Update the standards companion when standards or sources change and this overview when the way the harness works changes. [Starter kit guide](README.md)

**Owner questions.** A verified inbox can receive actionable questions with exact reply instructions. The watchdog checks pending replies at the next eligible run. Consequential approvals use the existing chat workflow.

**Web UI.** Confirm the target journeys and accessibility evidence. Use the [reusable UI specification](ui-specification.md) for semantic browser interactions, interoperable theme tokens, responsive layout, and complete status and recovery states.

**Local browser rehearsals.** Start an approved runtime only when it has a verified self-stopping deadline within the lease. Record readiness before interacting and verify listener shutdown after the run or on recovery.

**Temporary staging access.** Before opening, test the manual close command with both configurations present. Explicitly select the original closed configuration, disable the hostname and confirm the automatic guard uses the same settings. On completion, failure or recovery, verify the deployed version, hostname and previews off, and zero active routes before cancelling the guard.

**Walkthroughs and usage.** Record the approved application revision with fictional data. Verify playback, captions, privacy and shutdown. Narration provides no screen-reader acceptance evidence. Review aggregate token use by session and disclose gaps in coverage.

**Knowing when to stop.** Ask one decision at a time. Track each requirement to a verified outcome and revision. Keep reporting separate from work retries and retrospectives. At the agreed cadence report remaining work, estimates adjusted for parallel tasks and external waits separately. An empty queue alone cannot prove completion. At acceptance, send the owner a linked report with access, evidence, costs, risks and support. Verify delivery timers stopped and retain operational obligations. Reopen affected checks after a regression.
