# Feature Specification: Logic Gates Learning Tab

## 1. Overview & Goal

Add a new **Logic Gates** tab next to the existing **Graphs** tab in [`index.html`](index.html) to help users learn the fundamental digital logic gates.

The new tab will follow the same zero-dependency, single-file architecture and card-based educational design as the **Graphs** tab—featuring inline SVG gate diagrams, Boolean equations, compact truth tables, concise descriptions, and everyday real-world examples inside a responsive 2-column layout.

---

## 2. Navigation & Layout Integration

### 2.1 Mode Tab Bar
- Insert a 5th tab button immediately after `#tab-graphs` inside `.mode-tabs`:
  - **Element ID**: `#tab-logic-gates`
  - **Attributes**: `type="button"`, `class="mode-tab"`, `role="tab"`, `aria-selected="false"`, `aria-controls="logic-gates-panel"`, `data-mode="logic-gates"`
  - **Label**: `Logic Gates`
- Update `.mode-tabs` grid layout from `grid-template-columns: repeat(4, 1fr)` to `grid-template-columns: repeat(5, 1fr)` while keeping `min-height: 44px`, compact font sizing/padding (`font-size: 0.76rem; padding: 8px 4px;`), and clean multi-word wrapping on narrow mobile viewports (matching `Invoice Quote`).

### 2.2 Mode Switching Behavior (`setMode(mode)`)
Extend `setMode(mode)` in [`index.html`](index.html) to support `mode === "logic-gates"`:
- Update `aria-selected` across all `[data-mode]` buttons.
- Expand the container to wide mode by toggling `.app-shell.wide-mode` (`max-width: 720px`) when `isGraphs || isLogicGates` is true.
- Show `#logic-gates-panel` (`hidden = false`) and hide `#invoice-panel`, `#splitter-panel`, `#calculator-panel`, and `#graphs-panel`.
- Hide all three persistent history cards (`#quotes-card`, `#history-card`, `#calc-history-card`), matching the **Graphs** tab behavior.
- Set `#app-mode-title` text to `"Logic Gates"`.
- Ensure the calculator's global `keydown` listener remains inactive (`currentMode !== "calculator"`).

---

## 3. Card Design (Visual Parity with Graphs Tab)

The **Logic Gates** panel (`#logic-gates-panel`) will mirror `#graphs-panel`:
- **Intro Copy**: Short introductory paragraph styled like `.graphs-intro` explaining what basic logic gates are and how binary `0` (OFF / False) and `1` (ON / True) inputs produce outputs.
- **Responsive Grid**:
  - 1 column on mobile (`< 600px`).
  - 2 columns on wider screens (`>= 600px`), matching `.graphs-grid`.
- **Card Tokens**: Reuse `--card`, `--btn-bg`, `--border`, `--text`, `--muted`, `--op-bg`, and `--op-text` with `12px` border radius, `14px` padding, and `10px` internal vertical gap.

### 3.1 Gate Card Anatomy
Each `<article>` card contains five elements in top-to-bottom order:
1. **Header**: Gate name (e.g., `AND Gate`) on the left and a monospace Boolean expression badge on the right (styled like `.graph-equation`, e.g., `Y = A · B`).
2. **Inline SVG Symbol Box**: Centered inside a `.graph-svg-wrap`-style container (`viewBox="0 0 240 120"`), showing the standard ANSI/IEEE logic gate symbol, clearly labeled input lines (`A`, `B` or `A` for `NOT`) on the left, and output line (`Y`) on the right.
3. **Truth Table**: A compact, full-width `<table>` displaying all input combinations (`0`/`1`) and resulting output `Y`. Rows/cells where `Y = 1` are subtly highlighted to make the gate's rule scannable at a glance.
4. **Description**: One concise sentence explaining the gate's behavior (matching `.graph-desc`).
5. **Everyday Example**: One short practical analogy (matching `.graph-example`).

---

## 4. Included Logic Gates (6 Core Gates)

Six fundamental gates form a balanced 2 × 3 grid on desktop/tablet viewports:

### 4.1 AND Gate
- **Boolean Expression**: `Y = A · B`
- **Accent Stroke Color**: `#2563eb` (Blue)
- **Rule**: Outputs `1` **only when all inputs are `1`**.
- **Example**: *Example: Two-key safety switch — both keys must be turned to start.*
- **Truth Table**:

| A | B | Y |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | **1** |

### 4.2 OR Gate
- **Boolean Expression**: `Y = A + B`
- **Accent Stroke Color**: `#7c3aed` (Violet)
- **Rule**: Outputs `1` **if at least one input is `1`**.
- **Example**: *Example: Doorbell with front and back buttons — pressing either rings.*
- **Truth Table**:

| A | B | Y |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | **1** |
| 1 | 0 | **1** |
| 1 | 1 | **1** |

### 4.3 NOT Gate (Inverter)
- **Boolean Expression**: `Y = ¬A`
- **Accent Stroke Color**: `#059669` (Emerald)
- **Rule**: **Flips the single input** — outputs `1` when the input is `0`, and `0` when `1`.
- **Example**: *Example: Automatic night light — turns ON when daylight is `0`.*
- **Truth Table**:

| A | Y |
| :---: | :---: |
| 0 | **1** |
| 1 | 0 |

### 4.4 NAND Gate
- **Boolean Expression**: `Y = ¬(A · B)`
- **Accent Stroke Color**: `#d97706` (Amber)
- **Rule**: Opposite of AND — outputs `0` **only when all inputs are `1`**.
- **Example**: *Example: Low-battery warning stays OFF only when both main & backup power are OK.*
- **Truth Table**:

| A | B | Y |
| :---: | :---: | :---: |
| 0 | 0 | **1** |
| 0 | 1 | **1** |
| 1 | 0 | **1** |
| 1 | 1 | 0 |

### 4.5 NOR Gate
- **Boolean Expression**: `Y = ¬(A + B)`
- **Accent Stroke Color**: `#dc2626` (Red)
- **Rule**: Opposite of OR — outputs `1` **only when all inputs are `0`**.
- **Example**: *Example: Alarm stays armed (`1`) only when every window and door sensor is closed (`0`).*
- **Truth Table**:

| A | B | Y |
| :---: | :---: | :---: |
| 0 | 0 | **1** |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

### 4.6 XOR Gate (Exclusive OR)
- **Boolean Expression**: `Y = A ⊕ B`
- **Accent Stroke Color**: `#0891b2` (Cyan)
- **Rule**: Outputs `1` **when the two inputs are different** (`0` and `1`), and `0` when they match.
- **Example**: *Example: Two-way hallway light switches — flipping either switch changes the light.*
- **Truth Table**:

| A | B | Y |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | **1** |
| 1 | 0 | **1** |
| 1 | 1 | 0 |

---

## 5. Technical & Accessibility Specification

### 5.1 Markup & ARIA Semantics
- Panel `<section id="logic-gates-panel" class="tab-panel" role="tabpanel" aria-labelledby="tab-logic-gates" hidden>`.
- Each SVG uses `role="img"` and a descriptive `aria-label` (e.g., `"AND gate symbol with inputs A and B and output Y"`).
- Each truth table uses proper semantic `<thead>`, `<tbody>`, and `<th scope="col">` headers (`A`, `B`, `Y` or `A`, `Y`).
- Keep `aria-label` on `<main class="calculator">` updated to reflect all modes including Logic Gates.

### 5.2 Styling & Responsiveness
- Reuse `.graphs-intro`, `.graphs-grid`, `.graph-card`, `.graph-card-header`, `.graph-card-title`, `.graph-equation`, `.graph-svg-wrap`, `.graph-desc`, and `.graph-example` (or shared card utility classes) to avoid duplicating CSS rules.
- Add minimal, focused CSS for `.truth-table` (clean borders matching `--border`, compact padding, centered tabular digits, subtle green/blue highlight on `.is-high` `1` output cells).
- Verify no horizontal overflow on narrow mobile screens (e.g., `375px` width) with 5 tabs in `.mode-tabs`.

### 5.3 Scope Boundaries (Out of Scope)
- No interactive circuit-builder canvas or multi-gate wiring editor.
- No `localStorage` persistence (reference/learning tab only).
- No external libraries, icon fonts, or build tooling.

---

## 6. Acceptance Criteria & Verification Checklist

1. **Tab & Title**: Clicking **Logic Gates** next to **Graphs** highlights `#tab-logic-gates` (`aria-selected="true"`), displays `#logic-gates-panel`, hides all other panels and history cards, and updates `#app-mode-title` to `"Logic Gates"`.
2. **Wide Responsive Grid**: `.app-shell` receives `.wide-mode` (`max-width: 720px`) when **Logic Gates** is active; cards stack in 1 column below `600px` and render in a 2-column grid at `>= 600px`.
3. **Visual Parity**: Card styling, typography, spacing, and SVG framing visually match the **Graphs** tab.
4. **Content Accuracy**: All 6 gates (`AND`, `OR`, `NOT`, `NAND`, `NOR`, `XOR`) display accurate ANSI/IEEE SVG symbols (including inversion bubbles on `NOT`, `NAND`, `NOR`), Boolean expressions, truth tables, descriptions, and examples.
5. **No Regressions**: Existing **Invoice Quote**, **Bill Split**, **Calculator** (Simple & Scientific + keyboard shortcuts), and **Graphs** tabs continue to work identically.

---

## 7. Open Questions for Approval

Before implementing in [`index.html`](index.html), please confirm:
1. **Gate Set**: Does the 6-gate set (`AND`, `OR`, `NOT`, `NAND`, `NOR`, `XOR`) cover everything you want, or would you also like `XNOR` included?
2. **Interactivity**: Should the cards remain purely static visual references (exact parity with the **Graphs** tab), or would you like clickable `0` / `1` input toggle pills on each card so learners can test inputs and see the live output `Y` and matching truth-table row highlight?
