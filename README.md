# Multi-Mode Calculator Suite

A zero-dependency, single-file HTML/CSS/JavaScript web application ([`index.html`](index.html)) that combines a **Simple & Scientific Calculator** with practical everyday tools: a **Freelance Invoice & Tax Quote** calculator, a **Team Lunch Bill & Tip Splitter**, and a **Mathematical Graphs** visual reference.

## Screenshots

| Simple Calculator | Scientific Calculator |
| :---: | :---: |
| ![Simple Calculator](screenshots/calculator-simple.png) | ![Scientific Calculator](screenshots/calculator-scientific.png) |

## Features

The application is organized into four top-level tabs: **Invoice Quote**, **Bill Split**, **Calculator**, and **Graphs**.

### 1. Invoice & Tax Quote (`Invoice Quote` — Default Tab)
Calculate project quotes with discounts, sales tax, clipboard export, and quote history:
- **Client / Project Name**: Optional label (up to 80 characters).
- **Billing Modes**: Switch between **Hourly** (`Hours × Hourly Rate`) and **Fixed Fee** project pricing.
- **Discounts & Tax**: Configure **Discount %** (`0%–100%`, default `0%`) and **Tax Rate %** (`0%–50%`, default `8.5%`, applied to the discounted subtotal).
- **Live Summary Breakdown**: Displays formatted USD values for **Subtotal**, **Discount**, **Tax**, and **Final Invoice Total** with inline validation.
- **Copy Summary**: Copies a formatted plain-text quote summary to the clipboard with `"Copied!"` confirmation feedback.
- **Recent Quotes History**: Saves up to 20 quotes locally in `localStorage` (`freelance-quotes-v1`) with a **Clear Quotes** action.

### 2. Team Lunch Bill & Tip Splitter (`Bill Split`)
Quickly calculate tips and split bills evenly across a group:
- **Bill Subtotal**: Dollar amount input with live validation requiring a value greater than `$0`.
- **Tip Presets & Custom Input**: Quick-select buttons for **10%**, **15%** (default), **18%**, and **20%**, plus a custom tip percentage input (`0%` or more).
- **People Counter**: Adjust group size (minimum `1`) using the `−` / `+` stepper buttons or direct numeric input.
- **Live Split Summary**: Calculates **Amount Per Person**, **Tip Amount**, and **Total Bill** in USD.
- **Recent Splits History**: Saves up to 20 splits locally in `localStorage` (`team-lunch-splits-v1`) with a **Clear History** action.

### 3. Standard & Scientific Calculator (`Calculator`)
A responsive calculator with sub-tabs to toggle between **Simple** and **Scientific** views:
- **Standard Operations**: Addition (`+`), subtraction (`−`), multiplication (`×`), division (`÷`), decimal input, chained operations, **AC** (clear all), **⌫** (backspace), and `=`.
- **Scientific Mode**:
  - **Trigonometry**: `sin`, `cos`, `tan` with a **DEG / RAD** angle-mode toggle button and active badge in the display.
  - **Logarithms & Powers**: `log` (base 10), `ln` (natural log), `10ˣ`, `xʸ`, `√x`, and `x²`.
  - **Utilities & Constants**: `1/x` (reciprocal), `%` (percentage), `±` (sign toggle), `|x|` (absolute value), `π`, and `e`.
- **Precision & Error Handling**: Rounds floating-point results up to 10 decimal places and safely displays `Error` on invalid operations (division by zero, negative square root, non-positive logarithms, undefined `tan` at `90° ± 180°k`, or non-finite results).
- **Recent Calculations History**: Stores up to 20 calculations locally in `localStorage` (`day6-calculator-history-v1`). Clicking any saved entry loads its result back onto the calculator display, and **Clear History** clears saved entries.

### 4. Mathematical Graphs (`Graphs`)
Expands into a wider 2-column responsive layout (on viewports `600px` and wider) showcasing SVG plots, equations, descriptions, and examples for four core function types:
- **Linear Graph** — `y = mx + b` (Example: `y = 2x + 1`)
- **Quadratic Graph** — `y = ax² + bx + c` (Example: `y = x² − 2`)
- **Exponential Graph** — `y = a · bˣ` (Example: `y = 2ˣ`)
- **Trigonometric Graph** — `y = sin(x)`

## Keyboard Shortcuts (Calculator Mode)

When the **Calculator** tab is active (and focus is not inside an input field):

| Key | Action |
| :--- | :--- |
| `0`–`9`, `.` | Enter digits and decimal point |
| `+`, `-`, `*`, `/`, `^` | Choose arithmetic or power operator |
| `Enter` or `=` | Compute result |
| `Backspace` | Delete last digit |
| `Escape` | Clear all (`AC`) |

## Getting Started

No build tools, package managers, or server setup are required.

1. Clone or download this repository.
2. Open [`index.html`](index.html) directly in any modern web browser.

## Project Structure & Data Persistence

```text
.
├── index.html                        # Complete UI, styles, SVG graphs, and application logic
├── README.md                         # Project documentation
└── screenshots/
    ├── calculator-simple.png         # Simple Calculator view
    └── calculator-scientific.png     # Scientific Calculator view
```

- **Local Storage**: Saved entries remain strictly in your browser using `localStorage` keys `freelance-quotes-v1`, `team-lunch-splits-v1`, and `day6-calculator-history-v1` (up to 20 entries per tool).
- **Accessibility**: Built with semantic HTML landmarks, `tablist`/`tabpanel` ARIA roles, `aria-live="polite"` result regions, and `role="alert"` validation messages.
