# Engineering standards companion

Copy this block with the [setup prompt](setup-prompt.md) when starting a project. Copy it with the [run prompt](run-prompt.md) when resuming without the project's standards catalog or when reviewing changes to that catalog. For an established project, use its approved catalog and retain the full source inventory.

```text
Apply the standards below to the project's approved scope, stack, and delivery targets. Maintain a human-readable catalog, a compact JSON applicability index with stable IDs, and the exact source URLs, including references for technologies the project may adopt later. Record each rule's scope, level, responsible role, and verification. Map equivalent existing rule IDs when adopting this kit. Load only relevant rule details for the affected design, code review, or incident gate.

Use RFC-style levels. MUST means required when the rule's scope applies. SHOULD is the default with a documented reason for deviation. Conditional guidance applies only when its technology or situation is present. Standards specify how to perform approved work. Apply only the target owner’s direct or delegated authority to changes to scope, tooling, runtime, access, data, spend, communications, and release.

## Required practices

For delegated no-cost approvals, verify operation-specific limits, overages and renewals. Log each grant with scope, grantor, timestamp, evidence and outcome, and link the work record. Use the register alone unless the project owner requests chat updates. Refer paid or uncertain costs to the owner. Preserve explicit exclusions and independent checks.

Before execution, pair each workUnits entry with a modelPlan record containing unit, workType, model, effort, rationale, checkpoint, verification and resumeAt. Record effective settings only when observable. Give each check one primary owner. For usage reviews, report the time window, coverage and gaps from authorized aggregate counters. Deduplicate cumulative samples by session. Cached input and reasoning output are subsets when already included in totals. Keep raw conversations private and distinguish token counts from billed cost.

For an approved walkthrough, use an isolated profile, disposable fictional data and the actual application. Keep recording, narration and screen-reader permissions separate. Identify captured steps, edits and simulated content. Check playback, duration, chapters, caption timing, transcript and redaction. Verify shutdown, artifact checksum and private delivery. Record the exact source revision, tools and limitations.

HE-01 and HE-03 — Work and model planning. The Coordinator and assignee record one verifiable outcome per unit, file scope, predecessors, authorized owner, gates, checkpoint, bounded verification, and exact resume action. Use the private repository for work evidence. Classify each new or revised unit as `routine` or `specialized`. Confirm and follow the project owner’s model policy for all work, including delegated tasks and scheduled reviews. Choose reasoning effort independently for each unit. If a required model is unavailable, record the blocker and pause affected AI work without substituting another model. Record the rationale, distinguish observed settings from the plan and mark hidden settings unavailable. Reuse compatible sessions and use deterministic tools for checks. Preserve spend, access, runtime and release gates. Require an `escalation` reason for new or changed high, xhigh, max, or ultra effort selections. Use small commits and preserve authorized handoffs and redacted evidence.

HE-01 continued — Bounded delegation and accountable acceptance. A specialist may delegate a bounded child task when platform support and capacity permit. Record the helper’s chosen model and effort, objective, expected output, exact file/access scope, exact checks, parent and recipient, and required evidence including failure and limitations. The parent stage owner retains the lease and its private token. A separate stage has its own packet and lease. Preserve owner approvals, authority boundaries, and role independence. The delegating specialist validates returned artifacts and evidence before handoff. The primary Coordinator independently checks required Git/CI, gate, and artifact evidence and remains accountable for accurate status, blockers, acceptance, and owner communication. Record platform limits and avoid unnecessary helpers.

CR-01 — Review. The reviewer examines design fit, behavior, complexity, naming, tests, documentation, security, and applicable accessibility and performance. Use exact-revision evidence from the normal entry points. Explain mandatory findings with evidence and identify optional improvements. The Coordinator accepts work after required checks and handoffs are verified.
- Google Engineering Practices — https://github.com/google/eng-practices
- Standard of Code Review — https://google.github.io/eng-practices/review/reviewer/standard.html
- Google Cloud Gemini Code Review Style Guide — https://docs.cloud.google.com/gemini/docs/code-review/style-guide

SEC-01 and SEC-02 — Application security and privacy. Use OWASP Top 10 for risks and applicable ASVS controls as verifiable requirements. Record the ASVS version and control IDs. Development and Testing cover server-side authentication and authorization, tenant boundaries, sessions, input validation, parameterized data access, secrets, and redacted logging as applicable. Use two synthetic tenants and denied-access checks where relevant. An independent Security and Privacy reviewer records the release candidate SHA, controls, findings, evidence, and verdict, and rechecks material changes before release. Obtain separate launch authorization.
- OWASP Top 10 — https://owasp.org/www-project-top-ten/
- OWASP ASVS — https://owasp.org/www-project-application-security-verification-standard/

REL-01, MON-01, and OPS-01 — Release, monitoring, and incidents. Deployment records the exact revision, environment, tests, operator, migration and smoke sequence, rollback or recovery criteria, and approvals. Finish practical checks locally with isolated state, synthetic data and identities, and provider fixtures. Document which checks require approved live infrastructure and why. Monitoring records synthetic health, availability, errors, latency, dependency failures, and release regressions, with thresholds, destinations, retention and volume, owner, escalation, and stop conditions. Use aggregated and redacted evidence. For incidents, Support and Monitoring keep a redacted timeline, affected scope, facts, open hypotheses, verified recovery, and owned corrections. Request explicit approval for applicable installations, runtime setup, application startup, assistive technology, live or destructive actions, external messages, spend, and customer-data recovery.

## Recommended practices

HE-02 — Reproducible feedback. Start with the smallest useful repeatable check. Record the command, fixture or environment, source revision, result, and limits. Reuse matching evidence, retain CI and mandated independent checks, and explain reruns. Use platform permissions and narrowly scoped tools. Add hooks, skills, evaluations, or automation when evidence shows they solve a concrete problem.
- Awesome Harness Engineering — https://github.com/walkinglabs/awesome-harness-engineering
- Harness Engineering Cheat Sheet — https://www.devtutorials.ai/learn/harness-engineering/reference/cheat-sheet
- Harness Engineering Guide — https://harness-guide.com/
- Cloudflare engineering standards across the software lifecycle — https://blog.cloudflare.com/engineering-standards-enforcement/

AR-01 — Architecture. Architecture roles record the problem, options, tradeoffs, failure and recovery behavior, privacy, and cost. Keep interfaces and responsibility boundaries understandable and verifiable. Choose patterns such as bounded retry or asynchronous processing when the workload calls for them. Cost and Performance records measured baselines or plans, assumptions, and cost or latency effects.
- Azure Cloud Design Patterns — https://learn.microsoft.com/en-us/azure/architecture/patterns/
- .NET architecture guides and reference applications — https://dotnet.microsoft.com/en-us/learn/dotnet/architecture-guides

DOC-01 — User-facing content. Support and the owning specialist check accurate titles and labels, useful errors, named code-block languages, examples with synthetic values, and links. Document CLI usage and expected output. Describe API methods, parameters, responses, errors, and examples where applicable.
- Cloudflare Style Guide — https://developers.cloudflare.com/style-guide/
- Cloudflare code conventions — https://developers.cloudflare.com/style-guide/style-and-grammar/formatting/code-conventions-and-format/
- Cloudflare code-block guidelines — https://developers.cloudflare.com/style-guide/style-and-grammar/formatting/code-block-guidelines/

## Requirements and guidance by applicable surface

Owner review gate (MUST). Before sharing a customer-facing build for review, verify the exact revision and configuration. Walk the signed-in journey using an authorized test identity, representative real content where permitted, and a clean profile. Inspect rendered desktop and narrow mobile screens in supported themes. Check initial, populated, empty, expired, error and recovery states, labels, contrast, navigation, primary actions, persistence after reload and actual launch data availability. Explicitly compare expected and observed counts and outcomes against each affected requirement. Add regression checks for escaped defects. Record revision, environment, evidence, limitations and remaining blockers without private data. A passing suite, sign-in response or isolated fixture alone is insufficient. Block owner review on any failed or unverified required path. Fix and retest before inviting review. Report progress and blockers separately. Never use a customer's session to satisfy this gate.

UI-01 and UI-03 MUST, UI-02 and UI-04 SHOULD — Accessible user interfaces. For applicable web UIs, target WCAG 2.2 AA and preserve WCAG 2.1 mappings where relevant. Testing records tested journeys, browser and assistive-technology versions, theme, automated and manual results, and gaps. Check keyboard, focus, labels, errors, announcements, contrast, zoom and reflow, pointer targets, and accessible authentication as applicable. Test native writes and error focus. Check every supported theme. Use Material Design 3 for accessible design tokens, components and interaction states when it fits the design system.
- W3C WCAG overview — https://www.w3.org/WAI/standards-guidelines/wcag/
- WCAG 2.1 — https://www.w3.org/TR/WCAG21/
- WCAG 2.2 — https://www.w3.org/TR/WCAG22/
- Material Design 3 — https://m3.material.io/
- ISO/IEC 40500:2025 — https://www.iso.org/standard/91029.html
- WAI-ARIA Authoring Practices Guide — https://www.w3.org/WAI/ARIA/apg/
- Design Tokens Community Group 2025.10 — https://www.designtokens.org/TR/2025.10/format/
- Fluent 2 — https://fluent2.microsoft.design/
- Apple Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/
- Shopify Polaris — https://polaris.shopify.com/
- GitHub Primer — https://primer.style/
Use canonical DTCG JSON with primitive, semantic and applicable component aliases. Prefer intrinsic layouts, container queries where needed, and a readable neutral-to-accent hierarchy. Account for focus, errors, pending states and recoverable outcomes. Where AI is in scope, label generated content and allow review, dismissal and a manual path.
- Cloudflare Accessibility Guidelines — https://developers.cloudflare.com/style-guide/style-and-grammar/accessibility/
- Cloudflare dashboard accessibility case study — https://blog.cloudflare.com/project-a11y/

API-01 MUST for REST — Development versions OpenAPI with implemented routes, schemas, authorization, status codes, errors and pagination where applicable. Choose a validator-compatible specification version. Testing validates the contract in CI and verifies representative success and failure behavior against the implementation.
- OpenAPI Specification — https://spec.openapis.org/oas/latest.html

CF-01 MUST and CF-02 SHOULD for Cloudflare Workers — Isolate request, identity, and tenant state. Await or return request-critical work. Use bounded waitUntil only for eligible background tasks and handle failures. Use Web Crypto and enforce access on the Worker. Prefer native bindings, Workers Static Assets for compatible files, and approved service bindings where appropriate. Stream eligible large bodies. Measure CPU, memory, and subrequests where material. Test Worker semantics with real local bindings and verified compatibility flags where authorized. Use the approved @cloudflare/vitest-plugin when tests need native Worker bindings or runtime behavior. For hosted-only behavior, record the platform dependency and approval.
- Workers reference — https://developers.cloudflare.com/workers/reference/
- Workers Best Practices — https://developers.cloudflare.com/workers/best-practices/
- Workers demos and reference architectures — https://developers.cloudflare.com/workers/demos/
- Workers documentation, focused index, and full index — https://developers.cloudflare.com/workers/ https://developers.cloudflare.com/workers/llms.txt and https://developers.cloudflare.com/workers/llms-full.txt

DB-01 MUST and DB-02 SHOULD for Cloudflare D1 — Database and Testing record versioned migrations, tenant-scoped parameterized queries, constraints, isolation checks, fresh and upgrade paths, and rollback evidence for atomic batches. Treat D1 as managed SQLite and verify its supported behavior. Prefer readable SQL, compatible STRICT types, and indexes backed by actual query plans where material.
- Cloudflare D1 — https://developers.cloudflare.com/d1/
- SQLite Quirks — https://www.sqlite.org/quirks.html
- SQL Style Guide — https://www.sqlstyle.guide/

TS-01 SHOULD for TypeScript — Prefer strict TypeScript, runtime validation at external boundaries, named types, consistent ES modules, and explicit async error handling. Development records the repository's type check and relevant boundary tests.
- Google TypeScript Style Guide — https://google.github.io/styleguide/tsguide.html

## Guidance for other approved technologies

TECH-01 SHOULD. Select the relevant standard only for a technology in the approved scope. Record the repository's actual formatter, checker or contract validator, and representative behavior in the first relevant work report.
- Python — Use consistent formatting, public types and focused exceptions. PEP 8 https://peps.python.org/pep-0008/ and Google Python Style Guide https://google.github.io/styleguide/pyguide.html
- Go — Review package boundaries, small interfaces, contextual errors and goroutine lifetimes. Effective Go https://go.dev/doc/effective_go and Uber Go Style Guide https://github.com/uber-go/guide/blob/master/style.md
- Rust — Review ownership, typed errors, idiomatic traits and public APIs. Rust API Guidelines https://rust-lang.github.io/api-guidelines/
- Java — Apply consistent naming, formatting and public API docs. Review concurrency and immutability where relevant. Google Java Style Guide https://google.github.io/styleguide/javaguide.html
- C# and .NET — Apply C# conventions, async and nullable patterns, and readable LINQ. Microsoft C# coding conventions https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions
- React — Check pure rendering, Hook rules, immutable state and effects for external synchronization. React Rules https://react.dev/reference/rules
- GraphQL — Verify schema, authorization, query validation and bounded pagination. GraphQL Specification https://spec.graphql.org/
- PostgreSQL — Check constraints, isolation, migrations and workload-driven indexes. PostgreSQL documentation https://www.postgresql.org/docs/current/
- Self-managed SQLite — Consider WAL only when the environment's journal and connection controls are known and verified. For managed D1, follow D1's supported controls. SQLite Quirks https://www.sqlite.org/quirks.html
- MySQL — Check InnoDB query plans and indexes, character set and collation. MySQL optimization https://dev.mysql.com/doc/refman/8.4/en/optimization.html
- MongoDB — Validate schema and model using access patterns, deliberate embedding or references, and reviewed indexes. MongoDB data modeling https://www.mongodb.com/docs/manual/data-modeling/
- Redis or Cloudflare KV — Record key design, value formats, TTL, eviction or consistency assumptions, and stale-read behavior. Use an authoritative data source where access decisions require immediate consistency. Redis patterns https://redis.io/docs/latest/develop/use/patterns/ and Cloudflare KV https://developers.cloudflare.com/kv/

## Supplementary context

Retain these references as commentary and examples. Use applicable project decisions, standards, and official platform documentation for requirements and verification.
- Coverage of Cloudflare's use of AI in engineering standards — https://techgig.com/news/ai/cloudflare-ai-enforces-engineering-standards-across-sdlc/133416026
- Cloudflare Community announcement for the Workers Best Practices guide — https://community.cloudflare.com/t/workers-new-best-practices-guide-for-workers/893896
- Third-party discussion of Workers and Pages choices — https://howardcreativeco.com/insights/cloudflare-workers-vs-pages-new-builds/

## Evidence and acceptance

For every applicable rule, record its ID, reviewed revision, check or artifact, and observed result. Include environment and fixtures as appropriate. Record out-of-scope rules with a reason when selected by tooling and justify applicable SHOULD deviations. Mark failed and unrun checks with the blocker, next action and owner. Keep mandatory findings open until resolved, follow the project's owner decision rules for exceptions, and apply the same evidence requirements to local, CI, and independently reviewed results. Keep credentials and private customer records out of published evidence.
```
