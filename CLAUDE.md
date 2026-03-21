# CLAUDE.md

## Project Overview

**Walmart Aisle Sorter** — A single-page web app that sorts a shopping list by Walmart aisle number to optimize in-store routes. Users enter items (one per line), click "Sort by aisle," and get an ordered list with aisle labels.

## Tech Stack

- Pure HTML5, CSS3, vanilla JavaScript — no frameworks, no dependencies
- Single file: `index.html` (190 lines)
- No build system, bundler, or package manager
- Browser localStorage for persistence
- Minimal PWA install prompt support

## Architecture

Everything lives in `index.html`:

```
index.html
├── <style>        CSS with custom properties (dark theme)
├── <body>         Semantic HTML layout
│   ├── Header     Title + PWA install button
│   ├── Grid       Two-column responsive layout
│   │   ├── Left   Item input (textarea)
│   │   └── Right  Sorted output list
│   └── Reference  Aisle reference cards
└── <script>       All application logic
    ├── LAYOUT     Aisle-to-items mapping (6 aisles, ~20 items)
    ├── Functions   parseLines(), orderList(), render(), loadSample()
    ├── Events     Sort, clear, sample, copy, share listeners
    └── PWA        beforeinstallprompt handler
```

## Key Data Structure

```js
const LAYOUT = {
  1: ["apples", "bananas", "carrots", "lettuce"],
  2: ["milk", "cheese", "yogurt", "eggs"],
  3: ["bread", "bagels", "muffins"],
  4: ["beans", "soup", "canned corn"],
  5: ["detergent", "paper towels", "toilet paper"],
  6: ["shampoo", "soap", "toothpaste"],
};
```

`ITEM_TO_AISLE` is derived from `LAYOUT` as a reverse lookup (item → aisle number). Unknown items get aisle `"?"` and appear at the end of sorted output.

## Code Conventions

- **CSS variables** defined on `:root`: `--bg`, `--card`, `--muted`, `--accent`, `--text`
- **CSS class naming**: kebab-case (`.pill`, `.li`, `.muted`, `.ghost`)
- **JS DOM IDs**: camelCase (`#sortBtn`, `#itemsEl`, `#copyBtn`)
- **DOM selector shorthand**: `const $ = sel => document.querySelector(sel);`
- **Comments**: Section markers like `// --- Data ---`, `// --- DOM helpers ---`
- **No semicolons rule**: Not enforced — code uses semicolons
- **Arrow functions** for callbacks and inline handlers

## Development

### Running locally

Open `index.html` in a browser. No server required (though `file://` may block some PWA features).

```sh
# Simple local server if needed:
python3 -m http.server 8000
# Then visit http://localhost:8000
```

### No build/test/lint

There is no build step, test suite, or linter configured. Changes are made directly to `index.html`.

## Modifying the App

### Adding new items/aisles

Edit the `LAYOUT` object in `<script>`. The reverse lookup `ITEM_TO_AISLE` and the aisle reference section are generated automatically from `LAYOUT`.

### Styling

Modify CSS custom properties in `:root` for theme changes. Component styles use the `.card`, `.pill`, `.li`, `.tag` classes.

### Adding features

All logic is in the single `<script>` block. Key functions:
- `parseLines()` — splits textarea input into an array of item strings
- `orderList(items)` — sorts items by aisle number (unknown items last)
- `render(items)` — builds the sorted output DOM and pill chips
- `loadSample()` — populates textarea with example items

## Browser APIs Used

- `localStorage` — persists the shopping list between sessions
- `navigator.clipboard.writeText()` — copy sorted list
- `navigator.share()` — native share dialog (mobile)
- `beforeinstallprompt` — PWA install prompt
