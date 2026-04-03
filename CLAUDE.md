# CLAUDE.md

## Project Overview

A simple browser-based calculator built with vanilla HTML, CSS, and JavaScript. It supports addition, subtraction, multiplication, and division. No build tools, frameworks, or dependencies.

## Repository Structure

```
├── index.html    # Calculator UI layout (4x5 button grid + display)
├── script.js     # Calculator class and event listeners
├── styles.css    # Grid layout and styling
└── README.md     # Project description
```

## Architecture

- **`Calculator` class** (`script.js`): Core logic — manages state (`currentOperand`, `previousOperand`, `operation`) and provides methods: `clear()`, `delete()`, `appendNumber()`, `chooseOperation()`, `compute()`, `updateDisplay()`, `getDisplayNumber()`.
- **DOM wiring** (`script.js`, bottom): Selects elements via `data-*` attributes and attaches click handlers.
- **Layout** (`index.html`): CSS Grid with 4 columns. Buttons use `data-number`, `data-operation`, `data-equals`, `data-delete`, `data-all-clear` attributes for JS selection.
- **Styling** (`styles.css`): Dark background (`#28282B`), bisque/burlywood button theme, monospace font (`Chivo Mono`).

## Development

- **No build step** — open `index.html` directly in a browser.
- **No package manager or dependencies.**
- **No test framework** currently configured.

## Conventions

- No semicolons in JS.
- 2-space indentation in JS and HTML.
- DOM elements selected via `data-*` attributes (not classes or IDs).
- Division uses the `÷` character in the UI, mapped to `/` in `compute()`.
- `getDisplayNumber()` formats numbers with locale-aware comma separators.

## Known Issues

- `styles.css:21` has a typo: `100[x]` should be `100px` in the grid row definition.
- No division-by-zero handling in `compute()`.
