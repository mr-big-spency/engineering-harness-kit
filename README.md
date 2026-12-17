# Engineering harness prompt kit

Use this kit to turn a project idea into small, testable tasks that another session can pick up. The assistant interviews you about your goals, records decisions and keeps the work ledger in your own repository.

**[Open the all-in-one setup prompt](mega-prompt.md)** · [How it works](one-page-overview.md) · [Resume work](run-prompt.md)

## Short start for a checkout with kit access

> Act as my project coordinator. Start read-only and honor any pause. Use the kit in this checkout. If the kit is missing, ask me for it. For a new project read setup-prompt.md and ask one essential question at a time. For existing work read run-prompt.md and the latest verified handoff. Load only applicable sections of standards-prompt.md and ui-specification.md. Follow the project’s own approval, privacy, model and cost limits. Give me the first verifiable outcome, its acceptance check and the next action. Continue authorized work through verified delivery or a specific blocker. Report evidence, risks and what still needs my decision.

## Start without file access

1. Open your project folder in a coding assistant with repository access. Keep private work in a private repository.
2. Open the [mega prompt](mega-prompt.md), copy the entire code block and paste it into your session. It includes the setup interview, engineering standards, optional web UI requirements, resumption and completion reporting.
3. Answer the questions. Confirm the desired model, time zone, budget, permissions and success criteria. Review the first task and its acceptance checks before expanding scope.

For example, try “I want a private reading list for my book club. Start locally, spend nothing and ask before publishing.” The first checkpoint should explain what works, what was tested and who takes the next step.

## Use individual parts

- [Setup interview](setup-prompt.md) and [engineering standards](standards-prompt.md) for a new project
- [Web UI specification](ui-specification.md) for accessible, responsive interfaces
- [Continuation prompt](run-prompt.md) for a fresh session or teammate

The prompts cannot grant account access, install integrations or guarantee background execution. Confirm the tools available in your session. Keep secrets, logs and owner decisions out of this public repository.

## Maintain the kit

Use the low-usage agreement in the setup prompt. Keep short work briefs, bounded diagnostics, automated delivery receipts and per-unit usage comparisons in the continuation process. Treat the one-page overview as a quick reference.

The all-in-one prompt includes setup, standards, web UI, continuation and completion reporting. Choose the applicable path. Ask one decision at a time. Compare the owner instruction register to the exported guidance before sharing. Keep private answers in the project.


The Coordinator updates the setup and run prompts in the same repository change as every material change to project setup or harness workflow, including approved internal improvements and reusable owner instructions. Update the standards companion with material standards or source changes, and the overview whenever the way the harness works changes. Verify that each full block can be copied and that it works with the project’s catalog or the companion where needed. Record project-specific decisions, schedules, and approval scopes in their scoped records, and store secrets in approved secret storage.

The owner can choose email for actionable operational questions. Verify the mailbox and connector first and document exactly how replies enter the existing approval and recovery workflow.

For a web application, bring the [reusable UI specification](ui-specification.md) into the kickoff interview and verification plan. It covers accessibility, tokens, layout, state and optional AI-assisted interactions.

Keep approved local browser rehearsals within the active lease and verify runtime shutdown.

For routine resumes, use the run block with the existing catalog. Email, browser, staging and walkthrough instructions are inside both copy blocks and apply only within verified scope. Report missing measurements explicitly.
