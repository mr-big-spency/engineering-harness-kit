# Reusable web UI specification

Use this spec with the [setup prompt](setup-prompt.md), [continuation prompt](run-prompt.md), and [standards prompt](standards-prompt.md). The Coordinator records the selected stack, supported surfaces, themes, approval owners, and evidence before implementation.

## Questions to ask at kickoff

Ask the owner which users, surfaces and critical journeys the first release must support. Ask which brand assets, accessibility requirements beyond WCAG 2.2 AA, density, themes, or layout constraints matter. Confirm the browsers, devices and assistive technology available for acceptance. Ask whether AI is in scope and who decides disclosure, data use and confirmation for consequential actions. Document the answers, default ordinary reversible implementation choices, and wait for any missing owner decision that prevents ready work.

## Requirements

| Area | Requirement | Evidence |
| --- | --- | --- |
| Accessibility | Meet applicable WCAG 2.2 AA criteria. Use semantic HTML and native inputs first. Follow the matching APG pattern when implementing a custom widget. | Record headings and landmarks, labels, error association, keyboard behavior, visible and unobscured focus, status output, and screen-reader observations. |
| Contrast and target size | At least 4.5:1 for normal text, 3:1 for large text, and 3:1 for applicable non-text indicators. Meet the 24×24 CSS px rule or document an applicable WCAG 2.5.8 exception. Prefer larger primary controls where practical. | Verify actual foreground and background pairs, both themes and forced colors, plus representative interactive target dimensions and spacing. |
| Authentication and destructive actions | Meet applicable accessible authentication criteria, including a supported alternative or assistance for cognitive tests. Give users a review, reversal, or correction mechanism for in-scope changes to stored user data. | Exercise email-code entry and paste when applicable. Check delete confirmation and cancellation. Preserve authorization and tenant isolation at the API and server. |
| Tokens | Keep versioned DTCG 2025.10 JSON. Map primitives for color, typography, spacing and motion to semantic roles, then reuse component aliases where they stabilize a contract. Resolve aliases deterministically. | Validate types, references and theme coverage. Verify emitted CSS resolves from the canonical source. Document the mapping for imports or exports to design tools when used. |
| Layout and color | Build with intrinsic sizes, wrapping Grid or Flexbox, logical properties, and safe minimum sizes. Use container queries or Subgrid where a component needs them. Preserve reading and keyboard order. Use 60–30–10 as a directional balance of neutral background, structure, and interactive accents. | Check narrow containers, long labels, 320 CSS px reflow, 200% text resize, 400% zoom and text spacing as applicable. Note rationale for layout exceptions. |
| System states | Make pending, success, empty, validation, disabled and unavailable states clear without relying on color alone. Give the user timely feedback and a safe retry. Use a skeleton for a meaningful wait or optimistic updates for a reversible interaction with rollback. | Exercise slow, duplicate, failed and retried submissions. For native forms verify visible feedback, focus on errors, announcements, and the next Tab after submit. |
| Dynamic or AI-assisted UI | When present, distinguish generated content with a clear label and provenance. Offer dismissal, a manual path, and review or confirmation for changes. Keep waiting, error and blocked states legible. Honor approved data handling. | Verify keyboard access, focus restoration, delayed or partial output, dismissal, and that consequential operations require their intended human confirmation. Record when the project has no such surface. |

Accessibility references include the [WCAG 2.2 recommendation](https://www.w3.org/TR/WCAG22/), [ISO/IEC 40500:2025](https://www.iso.org/standard/91029.html), [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/), and the [DTCG 2025.10 Community Group specification](https://www.designtokens.org/TR/2025.10/format/).

## Design references and adoption

| Reference | Apply when it fits the product |
| --- | --- |
| [Material Design 3](https://m3.material.io/) | Use semantic color roles, tonal surfaces, deliberate shapes, typography and adaptive composition as a coherent baseline. |
| [Fluent 2](https://fluent2.microsoft.design/) | Benchmark readable typography, state treatments, depth and density. Use transparent surfaces only where contrast and readability hold. |
| [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) | Benchmark hierarchy, whitespace, useful transitions and reduced-motion alternatives. Reserve platform-specific effects for suitable surfaces. |
| [Shopify Polaris](https://polaris.shopify.com/) | Benchmark compact yet legible management forms, action placement and 4 px spacing increments. |
| [GitHub Primer](https://primer.style/) | Benchmark functional colors, compact lists, neutral borders and dark-theme contrast. |

Select one coherent design language. Explain how each adopted reference affects the product and which guidance applies conditionally. A design-system component still requires testing in the actual composition. Document exceptions to accessibility criteria by criterion and context.

## Handoff and release evidence

Architecture records the rendering and state boundaries, supported themes, approved authentication, and why a platform or framework change is needed. Development delivers the canonical tokens, component states and native or APG-aligned controls. Testing verifies two distinct users wherever isolation applies, tests the actual browser and assistive technology, and lists any approval, tooling or conformance gap. Support keeps this spec current. The Coordinator verifies the source revision, exact checks and previous evidence reuse before acceptance.

## Demonstration evidence

For an authorized recording, show critical journeys with fictional accounts and identify fixtures, edits and external links. Verify readable text, synchronized captions and a transcript. Preserve independent keyboard and screen-reader checks. Narration alone cannot verify announcements.
