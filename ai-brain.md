# AI Brain — JavaScript Visualized Platform

**Path**: `/Users/dabraham/CascadeProjects/js-viz-2`
**Purpose**: Interactive JavaScript learning platform with visual step-through concept explorers, modeled after Lydia Hallie's "JavaScript Visualized" series
**Last updated**: 2026-03-20
**Checkpoints consolidated**: 1

---

## What This Project Is For

- Interactive step-through visualizers for JavaScript concepts — each topic gets a page with code panel, state panel, explanation panel, and step controls
- Design system: Terminal Neon (dark default) + 6 additional themes (obsidian, synth, slate, github, paper, lavender) via CSS custom properties
- No build tools — pure HTML, CSS custom properties, vanilla JS, Google Fonts CDN (Fira Code)
- Each visualizer is a self-contained single HTML file
- PRDs created for 7 additional technology platforms (PHP, Laravel, Livewire, AlpineJS, Vue, React, Web APIs)

---

## Key Things Built / Done

| What | When | Status |
|------|------|--------|
| Event Loop visualizer (original) | 2025-10 | Done |
| README documentation for 17 JS topics | 2025-10 | Done |
| Hoisting visualizer (canonical template) | 2026-03-20 | Done |
| Batch 1 visualizers (Arrow Functions, Scope, Closures, Execution Context, Promises) | 2026-03-20 | Done |
| Batch 2 visualizers (Variables, Operators, Callbacks, Higher-Order Functions, This Keyword) | 2026-03-20 | Done |
| Batch 3 visualizers (Prototypes, Destructuring, Iterators, Modules, Symbols) | 2026-03-20 | Done |
| Main index page (17 topic cards, progress bar, theme picker) | 2026-03-20 | Done |
| UI playgrounds (dark, light, layout) | 2026-03-20 | Done |
| Theme picker bug fix (dark labels in light mode) | 2026-03-20 | Done |
| PRD: PHP (27 topics, 3 sections) | 2026-03-20 | Done |
| PRD: Laravel (43 topics, 7 sections) | 2026-03-20 | Done |
| PRD: Livewire (27 topics, 5 sections) | 2026-03-20 | Done |
| PRD: AlpineJS (26 topics, 5 sections) | 2026-03-20 | Done |
| PRD: Vue (41 topics, 7 sections) | 2026-03-20 | Done |
| PRD: React (45 topics, 7 sections) | 2026-03-20 | Done |
| PRD: Web APIs (grounded in existing content) | 2026-03-20 | Done |
| Proxy & Reflect visualizer/docs | — | Not Started |
| WeakMap & WeakSet visualizer/docs | — | Not Started |
| Node.js Event Loop (6 phases) | — | Not Started |
| Node.js Streams | — | Not Started |
| Node.js Worker Threads | — | Not Started |
| Node.js Cluster Module | — | Not Started |
| Visualizers for other platforms (PHP, Laravel, etc.) | — | Not Started |

---

## Architecture & Key Decisions

- **Decision**: Pure CSS custom properties (no Tailwind) — **Reason**: theme switching is trivial, just swap variable values; 7 themes cost ~10 lines each
- **Decision**: Steps at TOP, 2-col panels (code + state), full-width explain row BELOW — **Reason**: user iterated via playgrounds and chose this layout
- **Decision**: 16px base font — **Reason**: user chose via layout playground
- **Decision**: `hoisting/index.html` is the canonical template — **Reason**: built first, iteratively refined; all 15 other pages copy its structure exactly
- **Decision**: Sub-agents for batch builds — **Reason**: 15 topics built in 3 parallel batches of 5; significant time saving
- **Decision**: Theme picker uses hardcoded fg/bg per theme — **Reason**: CSS var inheritance caused dark theme labels to be invisible in light mode (bug fixed)
- **Decision**: GitHub repo named `peak-js-visualizer` under `peak-flow` org — **Reason**: user specified
- **Decision**: No build tools, no Tailwind, no Alpine.js in new pages — **Reason**: differs from original event-loop visualizer which used both; new pages are pure vanilla

---

## Files & Locations

| File/Path | Purpose |
|-----------|---------|
| `index.html` | Main landing page — 17 topic cards, 2 sections, progress bar, theme picker |
| `ui-playground.html` | Dark theme exploration (5 presets) |
| `ui-playground-light.html` | Light theme exploration (5 presets) |
| `ui-playground-layout.html` | Layout options playground (step position, font size) |
| `01-javascript-fundamentals/hoisting/index.html` | **TEMPLATE** — canonical page structure, 7 steps |
| `01-javascript-fundamentals/*/index.html` | 13 fundamental topic visualizers |
| `02-javascript-advanced/*/index.html` | 4 advanced topic visualizers |
| `01-javascript-fundamentals/*/README.md` | Documentation for each fundamental topic |
| `02-javascript-advanced/*/README.md` | Documentation for each advanced topic |
| `docs/{php,laravel,livewire,alpinejs,vue,react}/prd-syllabus.md` | PRDs for future platforms |
| `docs/web-apis/prd-syllabus.md` | Web APIs PRD (grounded in existing Lydia Hallie content) |
| `interactive-js-platform-todo.md` | Legacy progress tracker |
| `PROMPT-nodejs-event-loop.md` | Spec for future Node.js event loop visualizer |

---

## Tech Stack

- **HTML/CSS/JS** — pure vanilla, no frameworks, no build tools
- **CSS Custom Properties** — all theming via `[data-theme="X"]` attribute selectors
- **Google Fonts CDN** — Fira Code (monospace)
- **CSS Variables**: `--bg`, `--surface`, `--card`, `--border`, `--text`, `--muted`, `--subtle`, `--a1` (primary), `--a2` (secondary), `--a3` (tertiary), `--ok`, `--warn`, `--err`, `--r`, `--code-bg`, `--btn-text`, `--sh`
- **`color-mix(in srgb, ...)`** — tinted backgrounds pattern

---

## Implementation Details

### Page Structure (every visualizer)
```
<nav> sticky navbar + theme picker button
<div.page-header> icon + title + subtitle + tags
<div.phase-banner> compilation/execution phase indicator
<div.main>
  <div.steps> ← step controls at TOP
  <div.cols> ← 2-col: code panel (5fr) + state panel (4fr)
  <div.panel.panel-explain> ← full-width explain row
    <div.explain-body> flex: explain-main (left) + explain-aside (right/tip)
  <div.console> ← console output
```

### Step Data Shape
```js
{ phase, phaseLabel, phaseDesc, activeLine, hoistLine, errorLine, scanAll,
  memPhase, memory: [{name, kind, value, cls, new, updated}],
  console: [{type: 'ok'|'warn'|'err', text}],
  title, desc (HTML string), tip, tipWarn }
```

### Theme System
- Dark themes: neon, obsidian, synth
- Light themes: slate, github, paper, lavender
- Theme picker JS: `THEMES = { dark: { neon: { label, fg, bg, s:[swatches] } }, light: { ... } }`

### Keyboard Navigation (all pages)
- ArrowRight/Down → next step
- ArrowLeft/Up → prev step
- Space → toggle auto-play (1800ms interval)

---

## Connected Projects

| Project | Relationship |
|---------|-------------|
| `/Users/dabraham/CascadeProjects/javascript-visualized` | Source material — Lydia Hallie transcripts and Web APIs reference used to ground PRDs |
| `peak-flow/peak-js-visualizer` (GitHub) | Remote repository for this project |

---

## Open Next Steps

1. **Review PRDs** — open `docs/react/prd-syllabus.md`, `docs/vue/prd-syllabus.md` etc. and confirm topic lists before building
2. **Choose next platform to build** — Alpine.js recommended (smallest: 26 topics, no build step, closest to JS pattern)
3. **Or: Build Web APIs section** — highest content readiness (existing Lydia transcript = pre-written step narrations)
4. **Update multi-platform index** — `index.html` currently only covers JS; needs root landing page for all platforms
5. **Create platform-specific index pages** — each platform needs its own `{platform}/index.html`
6. **Complete Proxy & Reflect** — JS advanced topic, not yet started
7. **Complete WeakMap & WeakSet** — JS advanced topic, not yet started
8. **Build Node.js section** — Event Loop (6 phases), Streams, Worker Threads, Cluster (all not started)

---

## Constraints & Gotchas

- No build tools — pure HTML, CSS custom properties, vanilla JS
- No Tailwind, no Alpine.js in new pages (differs from original event-loop visualizer)
- Port 8080 reserved by Laravel Herd — don't use for dev servers
- All pages are self-contained single HTML files
- Back link on each visualizer: `../../index.html` (works for `01-*/topic/index.html` and `02-*/topic/index.html` depth)
- Theme picker bug: dark theme labels were invisible in light mode — fixed by hardcoding `fg`/`bg` per theme in THEMES object
- The `interactive-js-platform-todo.md` is a legacy tracker from before visualizers were built; checkpoint is more current

---

## Session History

| Date | Checkpoint | Summary |
|------|-----------|---------|
| 2026-03-20 | `ai-checkpoint-2026-03-20-01-js-visualizer-complete-platform-prds.md` | Built all 17 JS visualizers (hoisting template + 15 copies in 3 batches), main index page, theme picker fix, and 7 platform PRDs (PHP, Laravel, Livewire, AlpineJS, Vue, React, Web APIs) |
