# AI Brain — JavaScript Visualized Platform

**Path**: `/Users/dabraham/CascadeProjects/js-viz-2`
**Purpose**: Interactive JavaScript learning platform with visual step-through concept explorers, modeled after Lydia Hallie's "JavaScript Visualized" series
**Last updated**: 2026-03-25
**Checkpoints consolidated**: 2 + session context

---

## What This Project Is For

- Interactive step-through visualizers for JavaScript concepts — each topic gets a page with code panel, state panel, explanation panel, and step controls
- 145 topics across 15 sections: JS Fundamentals (13), JS Advanced (4), and 13 Web API taxonomy categories (~128 APIs)
- 39 topics have live interactive visualizers; 106 are "Coming Soon" placeholders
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
| Main index page (39 topic cards, 3 sections, progress bar, theme picker) | 2026-03-21 | Done |
| Web API taxonomy expansion — 145 topics, 15 sections, 13 capability categories | 2026-03-25 | Done |
| Web API taxonomy reference (todo-js2.md) — ~120 APIs across 13 categories | 2026-03-25 | Done |
| UI playgrounds (dark, light, layout) | 2026-03-20 | Done |
| Theme picker bug fix (dark labels in light mode) | 2026-03-20 | Done |
| Web APIs Phase 1 — Essential Layer (setTimeout, Fetch, Geolocation, DOM Querying, Events, Web Storage) | 2026-03-21 | Done |
| Web APIs Phase 2 — Common Patterns (IntersectionObserver, History/URL, Web Workers, rAF, MutationObserver, AbortController) | 2026-03-21 | Done |
| Web APIs Phase 3 — Advanced (DOM Manipulation, Request/Response, Clipboard, Scheduling, ResizeObserver, Streaming, IndexedDB, Cache API, PerformanceObserver, BroadcastChannel) | 2026-03-21 | Done |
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
- **Decision**: `hoisting/index.html` is the canonical template for Sections 01/02 — **Reason**: built first, iteratively refined; all 15 other pages copy its structure
- **Decision**: `settimeout/index.html` is the canonical template for Section 03 (Web APIs) — **Reason**: first Web API visualizer built, defines the runtime panel pattern (Call Stack + Browser Environment + Event Loop + dual queues)
- **Decision**: Sub-agents for batch builds — **Reason**: 17 topics in 3 batches, then 22 Web API topics in 2 batches; significant time saving
- **Decision**: Theme picker uses hardcoded fg/bg per theme — **Reason**: CSS var inheritance caused dark theme labels to be invisible in light mode (bug fixed)
- **Decision**: GitHub repo named `peak-js-visualizer` under `peak-flow` org — **Reason**: user specified
- **Decision**: No build tools, no Tailwind, no Alpine.js in new pages — **Reason**: differs from original event-loop visualizer which used both; new pages are pure vanilla
- **Decision**: New runtime panel layout for Web APIs — **Reason**: the "Memory State" panel from Sections 01/02 doesn't apply; Web APIs need Call Stack + Browser Environment + Event Loop + Task Queue + Microtask Queue
- **Decision**: Color-coded queue routing (orange = Task Queue, cyan = Microtask Queue) — **Reason**: reinforces the core Event Loop lesson across all 22 Web API topics
- **Decision**: Web Workers uses dual call stack layout — **Reason**: only topic showing true parallelism; repurposed Browser Environment zone as Worker Thread
- **Decision**: DOM Querying and Web Storage keep queues empty — **Reason**: teaching that not all Web APIs are async; synchronous APIs block the Call Stack
- **Decision**: Reorganize index.html from 3 monolithic sections to 15 taxonomy-based categories — **Reason**: Web APIs section (22 topics) was a flat list; taxonomy groups by capability (Core Runtime, Rendering, Data, Realtime, Threading, System, Hardware, Observers, Media, Security, Engagement, Components, Detection) making it easier to find and build related APIs
- **Decision**: 106 "Coming Soon" placeholder cards for unbuilt APIs — **Reason**: shows the full scope of Web APIs as a roadmap; cards auto-upgrade to interactive when visualizers are built (just add `path` to SECTIONS data)

---

## Files & Locations

| File/Path | Purpose |
|-----------|---------|
| `index.html` | Main landing page — 145 topic cards, 15 sections, progress bar, theme picker |
| `ui-playground.html` | Dark theme exploration (5 presets) |
| `ui-playground-light.html` | Light theme exploration (5 presets) |
| `ui-playground-layout.html` | Layout options playground (step position, font size) |
| `01-javascript-fundamentals/hoisting/index.html` | **TEMPLATE** for Section 01/02 — canonical page structure, 7 steps |
| `01-javascript-fundamentals/*/index.html` | 13 fundamental topic visualizers |
| `02-javascript-advanced/*/index.html` | 4 advanced topic visualizers (Destructuring, Iterators, Modules, Symbols) |
| `03-web-apis/settimeout/index.html` | **TEMPLATE** for Section 03 — canonical Web API runtime panel structure |
| `03-web-apis/*/index.html` | 22 Web API visualizers (~21,700 lines total) |
| `01-javascript-fundamentals/*/README.md` | Documentation for each fundamental topic |
| `02-javascript-advanced/*/README.md` | Documentation for each advanced topic |
| `docs/{php,laravel,livewire,alpinejs,vue,react}/prd-syllabus.md` | PRDs for future platforms |
| `docs/web-apis/prd-syllabus.md` | Web APIs PRD (grounded in existing Lydia Hallie content) |
| `todo-js.md` | Web API composition planning — how APIs combine to build real apps (PDF, messaging, git) |
| `todo-js2.md` | Web API taxonomy reference — ~120 APIs across 13 categories with Alpine.js UI concept |
| `interactive-js-platform-todo.md` | Legacy progress tracker (superseded by checkpoints) |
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

### Page Structure — Sections 01/02 (Fundamentals & Advanced)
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

### Step Data Shape — Sections 01/02
```js
{ phase, phaseLabel, phaseDesc, activeLine, hoistLine, errorLine, scanAll,
  memPhase, memory: [{name, kind, value, cls, new, updated}],
  console: [{type: 'ok'|'warn'|'err', text}],
  title, desc (HTML string), tip, tipWarn }
```

### Runtime Panel — Section 03 (Web APIs)
```
┌── Call Stack ──┐  ┌── Browser Environment ──┐
│ [frame]        │  │ [API-specific content]   │
│ [frame]        │  │ (timer/network/DOM/etc)  │
│ [<global>]     │  │                          │
└────────────────┘  └──────────────────────────┘
┌── Event Loop ─────────────────────────────────┐
│ ↻ checks if Call Stack is empty               │
└───────────────────────────────────────────────┘
┌── Task Queue ──┐  ┌── Microtask Queue ────────┐
│ [orange items]  │  │ [cyan items]              │
└─────────────────┘  └─────────────────────────┘
```

### Step Data Shape — Section 03 (Web APIs)
```js
{ activeLines: [3,4,5],
  phaseClass: 'browser',
  phaseLabel: 'Browser Environment',
  phaseDesc: '— timer counting...',
  callStack: [{ label, cls }],
  browserEnv: [{ type, label, status, ... }],
  taskQueue: [{ label }],
  microQueue: [{ label }],
  eventLoop: true/false,
  console: [{ type, text }],
  title, desc, tip, tipType }
```

### Queue Routing by API Type
- **Task Queue (orange)**: setTimeout, setInterval, events, Geolocation, IntersectionObserver, IndexedDB, Web Workers postMessage, popstate, BroadcastChannel, PerformanceObserver
- **Microtask Queue (cyan)**: fetch .then(), MutationObserver, AbortController rejection, Clipboard API, Streaming reader.read()
- **Synchronous (no queue)**: DOM Querying, DOM Manipulation, Web Storage, URL constructor, history.pushState
- **Render cycle (special)**: requestAnimationFrame, ResizeObserver (after layout, before paint)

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

1. **Push to remote** — 3 commits ahead of origin/master
2. **Build visualizers for Coming Soon APIs** — 106 topics across 13 categories need visualizers; start with high-value categories (Rendering & UI, Media & Audio, Security)
3. **Review PRDs for next platform** — `docs/react/prd-syllabus.md` (45 topics), `docs/vue/prd-syllabus.md` (41 topics), `docs/alpinejs/prd-syllabus.md` (26 topics — recommended as next, smallest scope)
4. **Complete remaining JS topics** — Proxy & Reflect, WeakMap & WeakSet (Section 02 Advanced)
5. **Build Node.js section** — Event Loop (6 phases), Streams, Worker Threads, Cluster
6. **Update multi-platform root landing** — when other platform sections are built
7. **Choose next platform to build** — Alpine.js recommended (smallest: 26 topics, no build step, closest to JS pattern)

---

## Constraints & Gotchas

- No build tools — pure HTML, CSS custom properties, vanilla JS
- No Tailwind, no Alpine.js in new pages (differs from original event-loop visualizer)
- Port 8080 reserved by Laravel Herd — don't use for dev servers
- All pages are self-contained single HTML files
- Back link on each visualizer: `../../index.html` (works for all section depths)
- GitHub repo: `peak-flow/peak-js-visualizer` on master branch
- Theme picker bug (resolved): dark theme labels were invisible in light mode — fixed by hardcoding `fg`/`bg` per theme
- `interactive-js-platform-todo.md` is a legacy tracker; checkpoints/brain are authoritative
- Web Workers sub-agent timed out on first attempt — rebuilt with concise prompt, completed in ~4 min

---

## Session History

| Date | Checkpoint | Summary |
|------|-----------|---------|
| 2026-03-20 | `ai-checkpoint-2026-03-20-01-js-visualizer-complete-platform-prds.md` | Built all 17 JS visualizers (hoisting template + 15 copies in 3 batches), main index page, theme picker fix, and 7 platform PRDs (PHP, Laravel, Livewire, AlpineJS, Vue, React, Web APIs) |
| 2026-03-21 | `ai-checkpoint-2026-03-21-01-web-apis-22-visualizers-complete.md` | Built all 22 Web API visualizers in Section 03 with new runtime panel layout (Call Stack, Browser Environment, Event Loop, Task/Microtask Queues), completing 39/39 topics across 3 sections |
| 2026-03-25 | *(session — no checkpoint)* | Expanded index.html from 39 topics / 3 sections to 145 topics / 15 sections using Web API taxonomy. Built comprehensive API taxonomy in todo-js2.md (~120 APIs across 13 capability categories). Updated ai-brain.md. |
