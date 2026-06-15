# Evaluation & Scoring Strategy: UI/UX Generation Agent Benchmark

This strategy shifts our evaluation framework away from generic AI metric tracking toward a strict, design-system-centric auditing model. It prioritizes observable visual compliance and structural integrity over rigid mathematical code matching.

---

## 1. Input Dataset & Scenario Strategy

To prevent dataset contamination and ensure our agent develops deep problem-solving behaviors, we structure our evaluation dataset around the following principles:

- Action-Oriented Test Scenarios: We use bespoke, synthetic, or scrubbed internal feature tickets written with brief, action-focused prompts. We avoid public UI templates that models may have memorized during training.
- Architectural Exploration: Prompts deliberately omit interface definitions or step-by-step assembly guides. The agent must autonomously invoke its tools to search our internal design system directories, map dependencies, and coordinate imports across multiple files.
- Isolated & Replayable Sandboxes: Every test runs inside a fresh, hermetic sandbox container. External asset fetching and documentation API lookups are intercepted or replayed locally to guarantee fast, deterministic test runs unaffected by flaky network endpoints.

---

## 2. Multi-Tier Evaluation Data Payloads

Our evaluation harness collects structured telemetry at multiple distinct layers during execution to provide clear debugging paths for both engineers and designers:

- Tier 1: Run-Level (Step Execution Trace)
  - Tracks the exact sequence of thoughts, tool calls, and directory scans.
  - Verifies that component library search tools are called accurately with correctly typed arguments.
  - Tracks resource overhead, including wall-clock time, input/output token counts, and API financial costs per run.

- Tier 2: File-Level (Static Structure & Design Tokens)
  - AST Parsing: Uses compiler APIs to explicitly verify that components are imported from the official library namespace rather than written as raw HTML elements.
  - Token Linting: Performs a programmatic style audit to catch hardcoded layout values (like 'px', 'em', '#hex', 'rgba') and flag them as brand violations.
  - Automated A11y: Runs headless accessibility checks (via tools like axe-core) to ensure proper ARIA roles and contrast compliance.

- Tier 3: Browser-Level (Visual & Interactive Layout)
  - Multi-Viewport Rendering: Playwright compiles and mounts the generated component across Mobile (375px), Tablet (768px), and Desktop (1440px) viewports.
  - Behavior Verification: Triggers programmatic user actions (e.g., hovering lists, opening dropdown menus) to ensure interactive layouts and z-index layers stay structurally stable.
  - Layout Drift Detection: Compares rendered screenshots against verified mockups using a pixel-matching diff tool to map visual variance.

---

## 3. Human-Aligned Scoring Model (The Design Rubric)

To earn the trust of our in-house design team, we replace arbitrary numeric percentages (e.g., an abstract "82% layout score") with an operational, constraint-based status rubric:

- Status: UNRENDERABLE (🔴 System Breaking)
  - Meaning: The agent's output failed to lint, bundle, or compile, completely fracturing the build pipeline.
- Status: TOKEN DRIFT (🟡 Brand Violation)
  - Meaning: The component successfully rendered, but the agent hallucinated custom styling properties, hardcoded spacing, or rogue box-shadow strings instead of relying on the design system dictionary.
- Status: LAYOUT COLLISION (🟠 Layout Regression)
  - Meaning: The component passes token audits but displays visual clipping, text overflowing its containers, overlapping padding, or broken responsive columns inside the headless browser viewports.
- Status: SYSTEM COMPLIANT (🟢 System Compliant)
  - Meaning: The agent's output renders perfectly without breaking boundaries, relies strictly on authorized design tokens, and demonstrates correct interactive behavior.
