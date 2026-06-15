# Front-End AI Agent Evaluation Framework & Benchmark

This document details the architectural specification, local development workflow, repository structure, and dashboard metrics for a private evaluation benchmark tailored specifically for AI agents that generate UI/UX code and components using corporate design systems.

---

## 1. Core Paradigm: Why UI Agent Evaluation is Unique

Traditional LLM and agent benchmarks (e.g., SWE-bench, DeepSWE) focus on functional execution logic, algorithmic accuracy, and unit tests inside backend or full-stack environments. A UI generation agent introduces distinct evaluation complexities that traditional frameworks cannot capture:

- Compilation vs. Visual Fidelity: An agent can output syntactically immaculate React, Angular, or Vue code that compiles flawlessly and passes functional unit tests, yet remains a complete UX failure (e.g., clipped elements, illegible color contrast, broken mobile layouts, or completely non-responsive wrappers).
- Design Token Strictness: General code agents utilize generic CSS, arbitrary hex values, or default Tailwind classes. A corporate UI agent must adhere deterministically to predefined brand assets, using authorized semantic tokens (e.g., var(--color-brand-primary)) rather than hallucinated layout styles.
- Interactive Fluidity: Static visual snapshots are insufficient. A UI agent's output must be evaluated in motion—ensuring that hover states animate accurately, dropdown modals trigger properly, click targets conform to ergonomic spacing, and keyboard navigation follows accessibility guidelines.

To address these nuances, this framework implements a deterministic, multi-tiered validation sandbox combining static analysis with headless visual rendering.

---

## 2. The Multi-Tiered Validation Sandbox

Every generated component or UI page is passed through three isolated validation gates. A failure at any gate halts the execution or discounts the agent's metric score.

```bash
+--------------------------------------------------------+
|               [ AI Agent Code Output ]                 |
+---------------------------+----------------------------+
                            |
                            v
+--------------------------------------------------------+
|  STAGE 1: Code & AST Layer                             |
|  - Bundler/Linter Compilation (Vite, Webpack, etc.)    | ---> Fails: Immediate Rejection
|  - Abstract Syntax Tree (AST) Inspection via Compiler  |
+---------------------------+----------------------------+
                            | Compiles Cleanly
                            v
+--------------------------------------------------------+
|  STAGE 2: Design System & Token Compliance            |
|  - Static Extraction of Hex Codes, Font Sizes, Spacing | ---> Fails: Token/A11y Violation
|  - Automated Accessibility Auditing (axe-core)        |
+---------------------------+----------------------------+
                            | Compliant
                            v
+--------------------------------------------------------+
|  STAGE 3: Visual & Behavioral Regression               |
|  - Multi-Viewport Snapshot Rendering (Playwright)      |
|  - Image Diffing (pixelmatch / SSIM Error Mapping)     | ---> Compiles Pass/Fail Scores
|  - Playwright Programmatic State Manipulation          |
+--------------------------------------------------------+
```

### Stage 1: Code & AST Layer

- Compilation Verification: The harness boots an isolated instance of a modern bundler (e.g., Vite, Webpack) to dynamically mount the agent's code. If compilation fails or linting constraints are violated, the execution receives an immediate score of 0%.
- AST Parsing: Leveraging compiler APIs (e.g., TypeScript Compiler API or Babel), the harness builds an Abstract Syntax Tree to inspect imports. This explicitly verifies that the agent is importing components from @internal/design-system rather than writing unstyled primitives or manual overrides.

### Stage 2: Design System & Token Compliance

- Token Ingestion & Linting: The system parses the compiled CSS string or CSS-in-JS primitives to ensure all custom properties match a frozen dictionary of design system tokens. Any hardcoded values like "color: #FF0055;" or "margin: 13px;" are caught as violations.
- Automated Accessibility (A11y): The headless page executes an automated accessibility audit via axe-core to ensure elements have correct ARIA roles, input fields map to semantic labels, and color pairings satisfy minimum contrast requirements.

### Stage 3: Visual & Behavioral Regression

- Multi-Viewport Snapshots: The component is rendered inside an automated browser (Playwright) across three default dimensions: Mobile (375px), Tablet (768px), and Desktop (1440px).
- Pixel-Level and Structural Diffing: The harness runs an image comparison algorithm (e.g., pixelmatch or Structural Similarity Index - SSIM) against a pre-recorded reference image ("Gold Standard") to compute layout distortion.
- State Interaction: Playwright executes user interaction sequences (e.g., focusing an input, clicking a dropdown chevron) to test interactive states and confirm conditional overlay positioning.

---

## 3. End-to-End Workflow

The day-to-day development cycle tightly loops terminal-driven agent iteration with browser-driven visual feedback, mapping seamlessly into local IDE environments (such as Kiro IDE).

### Phase 1: Initiation (CLI)

An engineer modifies the agent's core code, system prompts, or tool skills within the repository. To evaluate the impact of these changes, the engineer triggers the execution from the terminal:
kiro-agent test --benchmark=ui-core-v1 --cases=all

The CLI loads the benchmark module, orchestrates parallel execution threads, and initializes a clean run ID.

### Phase 2: Agent Execution

The agent framework consumes the benchmark test case prompts (e.g., "Generate a data table with text filtering and multi-select rows using corporate design patterns"). It accesses its local prompt templates, retrieves up-to-date specifications from documentation tools, produces the UI components, and exports them to a staging workspace.

### Phase 3: Sandbox Compilation & Evaluation

The evaluation harness intercepts the exported files, performs AST inspection, compiles the asset bundles, opens a headless browser instance via Playwright to measure layout constraints across viewports, conducts behavioral actions, and saves the output data.

### Phase 4: Score Aggregation & Automated Launch

The CLI process computes final scores, logs errors, and outputs an executive execution matrix to the terminal. Upon script termination, the CLI triggers a local web server and automatically executes a browser-opening utility pointing directly to the visual web application dashboard.

Example implementation snippet:
import open from 'open';
// Post-run script launches the interactive workspace dashboard
await open('http://localhost:8080/runs/run-latest');

---

## 4. Visual Dashboard Specification

While the CLI handles execution speed, the UI Evaluation Web App acts as the control panel for deep debugging and visual auditing.

### Interface Workspace Structure

- Run Summary & KPI Blocks: Displays top-level metadata: Overall Pass Rate (%), Total Token Cost ($), Compilation Success Rate (%), Token Adherence Rate (%), and Avg Execution Latency.
- Run History Sidebar: Lists test runs sorted chronologically, featuring filter states by status (All, Passed, Failed, A11y Violations).
- Main Code/Visual Comparison Node: Splits the interactive view into clean inspection layouts:
  - Prompt & Prompt Meta: Inspects exact input variables and temperature profiles.
  - Code Diff Section: A monospaced, syntax-highlighted code viewer tracking the agent's source generation vs. the reference component code.
  - Design Audit Tab: A diagnostic trace listing exact CSS lines containing disallowed values or broken element constraints.

### Interactive Regression Viewers

To inspect clipping and layout failures, the web app exposes two visual assessment utilities:

1. The Split-Screen Slider: A component container rendering the target UI mockup on the left and the agent's actual viewport screenshot on the right. A draggable slider handle allows the engineer to slide the divider horizontally to visually check layout spacing discrepancies down to the pixel.
2. The Neon Difference Map: A canvas using pixelmatch to mask matching layout items in muted gray, while coloring any shifted text boxes, missing margins, or bleeding buttons in highly visible neon tones (#FF0055).

---

## 5. Repository Directory Structure

To support an immediate, production-ready implementation, scaffold the empty repository using the structure below. This keeps agent development code decoupled from—yet versioned alongside—the testing harness.

```bash
my-ui-agent/
|-- .gitignore               # Configured to ignore node_modules and reports/
|-- package.json             # Environment scripts, bundler setups, and dependencies
|-- README.md                # Project documentation and developer quickstart guide
|
|-- agent/                   # Active development directory for the AI Agent
|   |-- main.ts              # Core initialization logic, agent wrapper, and execution loops
|   |-- config.ts            # LLM provider details, system constraints, and hyper-parameters
|   |-- prompts/             # System instructions, design guidelines, and context variables
|   |   |-- base-agent.md
|   |   +-- design-system-spec.json
|   +-- skills/              # Agent tools (e.g., asset lookup, parsing, formatting)
|       |-- doc-retriever.ts
|       +-- file-writer.ts
|
+-- benchmarks/              # Evaluation Framework and Automated Benchmarking
    |-- dataset/             # The "Exams": Static JSON files detailing target prompts
    |   |-- case_01_table.json
    |   |-- case_02_dropdown.json
    |   +-- case_03_modal.json
    |
    |-- eval-scripts/        # The Grading Core: Orchestrators for testing the agent
    |   |-- compile-check.ts # Validates dynamic bundler compilation
    |   |-- ast-parser.ts    # Inspects import trees and checks for component compliance
    |   |-- token-lint.ts    # Parses styles for unauthorized hex codes or spacing strings
    |   +-- visual-reg.ts    # Playwright wrapper managing snapshots, interactions, and diffs
    |
    |-- sandbox-runner/      # Isolated web container used to render generated components
    |   |-- index.html       # Dynamic mount node for Playwright interaction
    |   +-- vite.config.ts   # Sandbox build rules and absolute paths to design system modules
    |
    |-- dashboard/           # The Review Workspace: Mini web app built with Vite + UI layer
    |   |-- index.html       # Dashboard mount page
    |   |-- src/             # Frontend components managing layout sliders and diff maps
    |   +-- vite.config.ts   # Configuration to serve dashboard on port 8080
    |
    +-- reports/             # Datastore logs (.gitignore excluded, local file database)
        |-- run-latest.json  # Comprehensive score sheets, logs, and token mismatches
        |-- run-001.json     # Historical test data tracking metrics over time
        +-- assets/          # Saved visual test artifacts
            |-- case_01_target.png     # Gold Standard image asset
            |-- case_01_agent.png      # Agent generated screenshot output
            +-- case_01_diff.png       # Pixelmatch structural color variance map
```

---

## 6. Sample Benchmark Test Case Schema

Below is an example schema for a test case file (e.g., benchmarks/dataset/case_01_table.json). It provides structured targets for the agent prompt, token assertions, and interactive user flows.

```json
{
  "id": "case_01_table",
  "name": "Responsive Data Table",
  "description": "Evaluates the agent's ability to scaffold an interactive dashboard data table adhering to token schemas and responsive layouts.",
  "prompt": "Create a data table using our design system. It must contain columns for ID, User Name, Status, and Amount. The Status column must use semantic badge states. Enable row-level selection via checkboxes. Ensure the layout handles scrolling horizontally on mobile devices and aligns perfectly on desktop viewports.",
  "validationCriteria": {
    "requiredImports": [
      {
        "module": "@internal/design-system",
        "namedExports": ["Table", "Badge", "Checkbox", "ScrollArea"]
      }
    ],
    "disallowedPatterns": ["<table", "style=\"", "#", "rgba"],
    "allowedDesignTokens": [
      "var(--color-bg-surface)",
      "var(--color-text-primary)",
      "var(--color-status-success)",
      "var(--color-status-warning)",
      "var(--spacing-md)",
      "var(--radius-sm)"
    ],
    "accessibility": {
      "requiredRoles": ["table", "checkbox"],
      "minimumContrastRatio": 4.5
    },
    "interactionProfile": {
      "steps": [
        {
          "action": "hover",
          "selector": "tbody tr:first-child",
          "waitForMs": 150,
          "assertVisualState": "hover-row-capture"
        },
        {
          "action": "click",
          "selector": "thead th input[type='checkbox']",
          "waitForMs": 200,
          "assertVisualState": "all-selected-capture"
        }
      ]
    }
  }
}
```
