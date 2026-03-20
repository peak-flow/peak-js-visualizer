# Alpine.js Visualizer — PRD & Syllabus

**Platform:** JavaScript Visualized (js-viz-2)
**Module:** Alpine.js Interactive Learning
**Created:** 2026-03-19
**Status:** Planning / Pre-Development

---

## 1. Executive Summary

This document specifies the design, content, and implementation plan for the **Alpine.js Visualizer** — a self-contained interactive learning module built inside the existing *JavaScript Visualized* platform (`js-viz-2`).

Alpine.js is a minimal JavaScript framework that lives entirely in the HTML. Its philosophy — "the power of Vue and React at the cost of a `<script>` tag" — makes it uniquely teachable through visualization. Unlike React's virtual DOM or Vue's compilation pipeline, Alpine's reactivity is explicit and observable: the `x-data` object is the single source of truth, directives are readable attributes, and state mutations happen synchronously in the DOM. There is nothing to compile, nothing to bundle, and no abstraction between the author and the browser.

This positions Alpine as the ideal next step after the existing JavaScript Fundamentals module. Learners who understand closures, the event loop, and the Proxy object are equipped to grasp exactly how Alpine works internally. The visualizer will capitalize on this by showing the `x-data` reactive proxy alongside the live DOM — something no other Alpine learning resource does.

**Target completion:** 10 interactive topics (MVP) covering the full Alpine core surface. Alpine is intentionally small; completeness within the framework boundaries is achievable in a focused sprint.

**Delivery format:** Single-file HTML pages (no build step), using Alpine.js + Tailwind CSS CDN, consistent with the existing platform design system.

---

## 2. Target Audience

The Alpine.js module serves two overlapping learner profiles. Both share a common need: adding meaningful interactivity to server-rendered HTML without adopting a full SPA framework.

### Profile A — HTML/CSS Developers Moving Into Interactivity

**Who they are:** Frontend developers or designers who are comfortable with semantic HTML and CSS but have limited JavaScript experience beyond vanilla DOM manipulation or jQuery. They want to add toggles, modals, tabs, form validation, and dynamic content without learning a build tool or a component framework.

**What they know:**
- HTML structure and semantic elements
- CSS layout, custom properties, transitions, and animations
- Basic JavaScript: selectors, event listeners, `fetch`, `localStorage`
- Possibly Tailwind CSS

**What they do not know:**
- Reactive programming or MVVM patterns
- Module bundlers (Webpack, Vite)
- Component lifecycle concepts
- JavaScript Proxies or getters/setters

**What they need from this visualizer:**
- Seeing Alpine directives as readable HTML — not code to "understand" but markup to recognize
- Understanding that `x-data` is simply a JavaScript object they already know how to write
- Confidence that they do not need a build step, `npm install`, or a framework mental model

**What will resonate:** The side-by-side "data object ↔ DOM binding" panel. Seeing that when they type `x-data="{ open: false }"`, they are defining the same kind of object they already write in plain JavaScript.

---

### Profile B — Laravel / Livewire Developers Adding Client-Side Polish

**Who they are:** PHP backend developers working in the Laravel ecosystem who already use Livewire for server-driven reactivity. They want lightweight client-side behavior — dropdowns, counters, character limits, clipboard helpers, focus traps — without converting their Blade templates to a JavaScript SPA.

**What they know:**
- PHP, Laravel Blade templates, Eloquent
- Livewire component lifecycle (`mount`, `updated`, wire directives)
- Basic Alpine from Livewire's default inclusion, but using it mostly by copy-pasting snippets
- Tailwind CSS (standard in the Laravel stack)

**What they do not know:**
- How Alpine's reactivity system works under the hood
- The full directive vocabulary beyond `x-show`, `x-on`, and `x-model`
- Alpine's plugin ecosystem ($persist, Mask, Focus, Intersect)
- When Alpine is the right tool vs. Livewire

**What they need from this visualizer:**
- Understanding how `$wire` and Alpine coexist without conflicts
- Seeing that Alpine can hold ephemeral UI state (dropdown open/closed) while Livewire owns server state
- Practical patterns: modals, character counters, clipboard buttons, infinite scroll triggers with Intersect
- Plugin knowledge — especially `$persist` (a Laravel devs's replacement for a simple Livewire round-trip to store preferences)

**What will resonate:** The plugin topics. `$persist` directly replaces a Livewire event + session store for simple UI preferences. The Focus plugin replaces jQuery UI's focus trap for accessible modals.

---

## 3. Learning Objectives

Upon completing the Alpine.js module, a learner will be able to:

### Foundational Understanding
1. Explain how Alpine's reactive proxy wraps the `x-data` object and triggers DOM updates when properties change.
2. Read and write all ten core Alpine directives from memory, understanding what each one does without consulting documentation.
3. Distinguish between Alpine's rendering directives (`x-show` vs `x-if`) and explain the performance trade-off between DOM visibility toggling and DOM removal/insertion.
4. Describe how `x-model` creates two-way binding between form elements and reactive state, and list the modifiers that alter its behavior (`.lazy`, `.number`, `.trim`, `.debounce`).

### Applied Competency
5. Build a reactive component from scratch: define state with `x-data`, bind it to the DOM with directives, and handle user events with `x-on`.
6. Use `x-for` to render dynamic lists from reactive arrays, including keyed rendering with `:key`.
7. Implement component communication using `$dispatch` and the `@custom-event.window` listener pattern.
8. Access and manipulate reactive state outside of Alpine components using `Alpine.store` and the `$store` magic.
9. Use `x-effect` to create reactive side effects that run automatically when dependencies change.
10. Apply `x-transition` with built-in and custom CSS class variants to produce smooth enter/leave animations.

### Plugin Literacy
11. Persist UI state across page loads using `$persist` without writing `localStorage` code manually.
12. Use the Focus plugin to implement accessible modal focus traps.
13. Use the Intersect plugin to trigger behaviors when elements enter or leave the viewport.
14. Apply the Mask plugin to format user input (phone numbers, dates, currency) declaratively.

### Mental Model
15. Articulate the difference between Alpine as a "sprinkling" tool and full SPA frameworks (React, Vue), and select the appropriate tool for a given use case.
16. Explain how Alpine coexists with server-rendered HTML and Livewire components, understanding the boundary between server and client state.

---

## 4. Platform Design Notes — Alpine-Specific Considerations

### Why Alpine is Exceptional for Visualization

Alpine's architecture has a property that makes it uniquely suited to a visualizer: **the framework and the visualization live in the same space**. In React, the interesting state is in a component tree abstracted from the DOM. In Vue, templates are compiled away. In Alpine, the data proxy, the directives, and the DOM elements are all present simultaneously in the HTML source.

This means the visualizer does not need to simulate Alpine's internals — it can **observe them directly**. An Alpine component that teaches `x-data` can instrument its own proxy with a `$watch` call, and the visualizer panel can reactively display the current data values. The student sees the same thing in two places at once: the live DOM (left) and the state tree (right).

### Core Mental Model to Convey

Every Alpine topic must build toward the same foundational mental model:

```
x-data = { key: value }
     |
     v
Alpine wraps this in a JavaScript Proxy
     |
     v
Directives (x-bind, x-text, x-show, etc.) subscribe to proxy properties
     |
     v
When a property changes, all subscribed directives re-evaluate
     |
     v
DOM updates synchronously (in the same microtask, before $nextTick)
```

The visualizer's right panel should always surface this chain. When the learner mutates state (by clicking a button or typing in a field), the panel should show:

1. **Which property changed** (highlighted in the state tree)
2. **Which directives are subscribed** to that property (connected via animated lines or color coding)
3. **What the DOM update was** (the element that changed, highlighted briefly)

### Proxy Observability Strategy

The visualizer should use `$watch` at the `x-init` level to observe all top-level keys in the `x-data` object. For each key, a watcher records the history of values over time. The right panel renders this history as a live log — similar to a Redux DevTools timeline, but for a single Alpine component.

For nested objects, watchers should use deep watching via `$watch('nestedKey', callback, { deep: true })`. The panel should collapse nested objects by default with expand controls.

### Layout Consistency with Existing Platform

All visualizer pages follow the existing js-viz-2 layout conventions:

- **Left panel (60%)** — Live demo: the Alpine component in action, with real HTML that uses the directives being taught. The learner can interact with it directly.
- **Right panel (40%)** — Split into two sub-panels:
  - **Top-right: Reactive State** — the `x-data` object as a live tree with current values and change history
  - **Bottom-right: Bindings Map** — which DOM elements are connected to which data keys (shown as a simple annotated list or connection diagram)

For topics with complex step-through behavior (analogous to the Event Loop visualizer), the left panel becomes the "stage" showing animated transitions between states, with a step counter and auto-play mode.

### Design System Alignment

The Alpine visualizer uses the existing Terminal Neon palette with Alpine-specific semantic color assignments:

| Role | Color | Alpine Meaning |
|------|-------|----------------|
| `active` | `#06b6d4` (cyan) | Currently executing directive / active binding |
| `external` | `#a855f7` (purple) | Proxy layer / reactivity system internals |
| `priority` | `#ec4899` (pink) | Event handlers (`x-on` / `@`) |
| `ready` | `#10b981` (green) | State values that are truthy / visible |
| `delayed` | `#f97316` (orange) | `$nextTick` deferred operations / transitions |
| `system` | `#22d3ee` (bright cyan) | Magic properties (`$el`, `$data`, `$store`, etc.) |
| `danger` | `#ef4444` (red) | `x-if` false / `x-show` false / hidden elements |

---

## 5. Topic Catalogue

---

### Section 01 — Core Directives

---

#### 01-01 · x-data — The Reactive Root

**Icon:** `{ }` (curly brace object)
**Difficulty:** Beginner
**Steps:** 5

**Description:**
`x-data` is where everything begins. It defines the reactive scope of an Alpine component by declaring a JavaScript object on any HTML element. Alpine wraps this object in a Proxy, turning ordinary property assignments into DOM updates. This topic establishes the foundational mental model that all subsequent topics build upon.

**Visualizer Concept:**
Split view. Left: a minimal Alpine component (`<div x-data="{ count: 0 }">`). Right: the Proxy Inspector panel showing the raw `x-data` object with its current property values. Step-through animation shows: (1) HTML parsed, (2) Alpine finds `x-data`, (3) Proxy wraps the object, (4) Alpine scans child elements for directives, (5) bindings established. Each step highlights the relevant HTML element or panel section.

**Wow Moment:**
The learner edits the `count` value directly in the Proxy Inspector panel (a small editable input), and watches the DOM update in real time — demonstrating that the data object and the DOM are the same thing in Alpine.

---

#### 01-02 · x-bind — Dynamic Attributes

**Icon:** `@attr` (attribute tag)
**Difficulty:** Beginner
**Steps:** 6

**Description:**
`x-bind` (shorthand `:`) binds HTML attributes to reactive data. Any attribute — `class`, `href`, `disabled`, `aria-*`, `style`, `data-*` — can be made reactive. This is the bridge between JavaScript state and HTML structure. The topic covers attribute binding, class object syntax (`:class="{ active: isActive }"`), style object syntax, and the shorthand colon prefix.

**Visualizer Concept:**
Left panel shows a button element with multiple bound attributes: `:class`, `:disabled`, `:aria-pressed`. Right panel shows the Bindings Map — a table listing each attribute and its reactive source key. When the learner toggles the underlying state, each row in the Bindings Map highlights and the corresponding DOM attribute visually updates with a brief flash animation.

**Wow Moment:**
The `:class` object syntax demo — the learner has three boolean flags and three CSS classes. Toggling each flag adds/removes the corresponding class in real time, with the class string shown live in the Bindings Map. The mechanics of conditional classes become immediately intuitive.

---

#### 01-03 · x-on — Event Handling

**Icon:** `⚡` (lightning)
**Difficulty:** Beginner
**Steps:** 5

**Description:**
`x-on` (shorthand `@`) attaches event listeners to DOM elements using reactive Alpine expressions. It covers native DOM events (click, input, keydown), event modifiers (`.prevent`, `.stop`, `.once`, `.window`, `.document`, `.debounce`, `.throttle`), and inline expressions vs. method calls. Keyboard modifiers (`@keydown.enter`, `@keydown.escape`) are demonstrated with a practical modal close pattern.

**Visualizer Concept:**
Left: a component with several interactive elements — a button (`@click`), an input (`@input`), and a document-level listener (`@keydown.escape.window`). Right: an Event Log panel showing each event as it fires, with its type, target element, modifier chain applied, and the resulting state change. The Event Loop visual from the parent platform is referenced in a callout: "Alpine handles DOM events — not the microtask queue."

**Wow Moment:**
The `.debounce.500ms` modifier demo. The learner types rapidly in a search input. The Event Log shows rapid "input" events firing but the state update only appears after a 500ms pause — the debounce delay visualized in real time without any JavaScript written by the learner.

---

#### 01-04 · x-text and x-html — Content Binding

**Icon:** `T↔` (text arrows)
**Difficulty:** Beginner
**Steps:** 4

**Description:**
`x-text` and `x-html` set an element's text or HTML content to a reactive expression. `x-text` is safe (escapes HTML), `x-html` is raw (renders markup). The topic covers the difference in XSS risk, practical use cases for each, and why `x-text` should be the default. Includes reactive string interpolation patterns and computed string expressions.

**Visualizer Concept:**
Left: three elements — one with `x-text`, one with `x-html` showing rendered markup, one intentionally showing the XSS risk of `x-html` with a harmless `<strong>` injection. Right: a side-by-side comparison of the raw expression value vs. what each directive does with it (escapes vs. renders). The Bindings Map highlights which element updates when the shared data key changes.

**Wow Moment:**
The safety demo. The learner types `<script>alert('xss')</script>` into an input bound to a state key. `x-text` renders it harmlessly as a string. `x-html` renders... nothing dangerous (browsers block inline scripts via innerHTML), but the structure of the tag appears — visually demonstrating why `x-html` must be used with trusted content only.

---

#### 01-05 · x-show — Conditional Visibility

**Icon:** `👁` (eye)
**Difficulty:** Beginner
**Steps:** 5

**Description:**
`x-show` toggles an element's visibility by setting `display: none` while keeping the element in the DOM. It is the correct directive for UI that toggles frequently (dropdowns, tooltips, accordions) because it avoids the cost of DOM removal and re-initialization. This topic covers the `x-show` expression, transition integration, and the performance rationale for choosing `x-show` over `x-if`.

**Visualizer Concept:**
Left: a dropdown component using `x-show`. Right: the DOM Inspector sub-panel showing the actual element in the DOM tree. When the dropdown is hidden, the element is visible in the inspector with a `style="display: none"` annotation — proving it exists. When shown, the style attribute disappears. A performance counter shows "DOM nodes: constant" across show/hide cycles to reinforce the concept.

**Wow Moment:**
A side-by-side comparison panel (inside the left demo) shows `x-show` vs `x-if` reacting to the same toggle. A node counter beneath each shows `x-show` keeping the count constant while `x-if` increments and decrements on each toggle — the performance difference made tactile.

---

#### 01-06 · x-if — Conditional Rendering

**Icon:** `if/else` (code branch)
**Difficulty:** Beginner–Intermediate
**Steps:** 5

**Description:**
`x-if` conditionally renders an element by inserting or removing it from the DOM entirely. Unlike `x-show`, `x-if` destroys component state when false and re-initializes it when true. This is the correct directive for content that is rarely shown, is expensive to keep in memory, or must be genuinely absent from the accessibility tree. `x-if` must wrap a `<template>` tag.

**Visualizer Concept:**
Left: a component with an `x-if` guarding a sub-form with its own `x-data`. Right: the DOM Inspector shows the live DOM tree. When `x-if` is false, a `<!-- [Alpine comment] -->` placeholder is visible in the inspector — exactly what Alpine inserts. When true, the full template renders. A second sub-panel shows the sub-component's own state being destroyed and re-created on each toggle.

**Wow Moment:**
The learner activates a sub-form (x-if = true), types values into fields, then hides it (x-if = false) and shows it again. The fields are empty — state was destroyed. The contrast with `x-show` (where field values persist across hide/show) makes the DOM lifecycle difference immediately concrete.

---

#### 01-07 · x-for — List Rendering

**Icon:** `[ ]→` (array to list)
**Difficulty:** Intermediate
**Steps:** 7

**Description:**
`x-for` iterates over an array and renders a template for each item. It covers the `(item, index) in items` syntax, the `:key` directive for stable identity, reactive array mutations (push, splice, sort), and nested `x-for` loops. The topic also addresses the `x-for` + `x-if` interaction pattern (use `x-if` inside the template, not on it).

**Visualizer Concept:**
Left: a todo list with `x-for` rendering items from a reactive array. A small control panel lets the learner add items, remove items by index, and reorder. Right: the Reactive State panel shows the `items` array with live indices. An animation illustrates each array mutation — when an item is added, a new entry flashes in the array tree; when removed, it fades out. The `:key` value is shown next to each rendered element.

**Wow Moment:**
The `:key` demo. The learner removes an item from the middle of the list. Without `:key`, Alpine re-renders all subsequent items (shown via a "renders" flash counter). With `:key`, only the removed item flashes — Alpine reuses the other DOM nodes. The difference in render count is the "aha" moment for keyed rendering.

---

#### 01-08 · x-model — Two-Way Binding

**Icon:** `⇆` (bidirectional arrows)
**Difficulty:** Intermediate
**Steps:** 6

**Description:**
`x-model` creates two-way data binding between form elements and reactive state. It works with inputs (text, number, email, password), textareas, checkboxes (boolean and array-mode), radio buttons, and selects (single and multiple). Modifiers covered: `.lazy` (bind on `change` not `input`), `.number` (auto-cast to Number), `.trim` (strip whitespace), `.debounce.Nms` (rate-limit updates).

**Visualizer Concept:**
Left: a form with five different input types, each bound with `x-model` to different state keys. Right: the Reactive State panel shows all keys updating in real time as the learner interacts with each input. A "raw value" vs. "coerced value" column in the panel demonstrates what `.number` and `.trim` do to the raw input value before storing it. A "binding direction" legend shows the two arrows of two-way binding animating independently — DOM-to-data when typing, data-to-DOM when state is reset programmatically.

**Wow Moment:**
The learner fills out the form, then clicks "Reset" (which sets all state keys back to defaults). Every input field on screen clears simultaneously — driven by data, not DOM manipulation. The realization that state is truth and the DOM follows is the central insight of reactive UI programming.

---

#### 01-09 · x-ref — DOM References

**Icon:** `#ref` (hash reference)
**Difficulty:** Intermediate
**Steps:** 4

**Description:**
`x-ref` gives named access to DOM elements from within Alpine expressions and methods, via the `$refs` magic property. It is the Alpine equivalent of `document.getElementById` — but scoped to the component. Use cases: focusing an input programmatically, reading scroll position, integrating a third-party library that needs a DOM node, and measuring element dimensions.

**Visualizer Concept:**
Left: a component with three elements marked with `x-ref` names. A set of buttons triggers actions that use `$refs` — focus, scroll into view, read `offsetHeight`. Right: the Refs Inspector sub-panel lists all registered refs by name with their element type and current computed dimensions. When a ref is accessed by an event handler, the corresponding row in the inspector briefly highlights with the cyan `active` color.

**Wow Moment:**
The autofocus pattern — a modal opens via `x-show`, and `x-init` / `$nextTick` focuses the first input using `$refs.modalInput.focus()`. The learner sees the cursor appear inside the modal field automatically on open. This is a practical pattern every Alpine developer will use, made visible.

---

#### 01-10 · x-cloak — Flash of Unstyled Content Prevention

**Icon:** `◐` (half circle / cloak)
**Difficulty:** Beginner
**Steps:** 3

**Description:**
`x-cloak` prevents the Flash of Unstyled Content (FOUC) that occurs when Alpine has not yet initialized but the HTML is already visible in the browser. It works with a single CSS rule: `[x-cloak] { display: none; }`. Alpine removes the `x-cloak` attribute once initialization is complete. This topic also covers the correct CDN loading pattern and why `defer` matters for Alpine's initialization order.

**Visualizer Concept:**
A split before/after simulation. Left "Before": shows the raw un-initialized HTML with `{{ mustache }}` template strings and visible structural scaffolding. Left "After": shows the same page post-initialization. A timeline bar at the top shows HTML parse → `defer` script load → Alpine init → `x-cloak` removed. The learner can scrub the timeline to see the page state at each phase.

**Wow Moment:**
The timeline scrubber lands between "HTML parsed" and "Alpine initialized" — the learner sees exactly what a slow-loading browser would show without `x-cloak`. The fix (one CSS line + one attribute) is immediately obvious.

---

### Section 02 — Reactivity & State

---

#### 02-01 · The Reactivity System — Proxy Under the Hood

**Icon:** `⚙` (gear / internals)
**Difficulty:** Intermediate
**Steps:** 8

**Description:**
Alpine's reactivity is powered by JavaScript's `Proxy` object. When `x-data` defines an object, Alpine wraps it in a Proxy with custom `get` and `set` traps. The `get` trap records which directive is currently evaluating (dependency tracking). The `set` trap triggers re-evaluation of all directives that accessed the property during their last evaluation. This topic builds the complete mental model — dependency collection, reactivity triggering, and the update cycle.

**Visualizer Concept:**
A step-through animation in six phases:
1. `x-data` object defined
2. Proxy wraps the object (show the trap functions)
3. Directive evaluation begins — `get` trap fires, dependency registered
4. Directive renders to DOM
5. User triggers state change — `set` trap fires
6. All dependents re-evaluate and DOM updates

The right panel maintains a "Dependency Graph" — a live node-link diagram showing data keys as nodes and directives as connected nodes, with edges lighting up when dependencies are established or triggered. This is the most technically deep topic in the module.

**Wow Moment:**
The computed property pattern — a `fullName` computed from `firstName + lastName`. The learner sees that `fullName` depends on two keys. Editing either name triggers the full re-render chain, and both dependency edges light up. The concept of "any expression that reads a reactive property becomes a dependency" clicks visually.

---

#### 02-02 · $data and $watch — Observing State

**Icon:** `👁‍🗨` (eye in speech bubble)
**Difficulty:** Intermediate
**Steps:** 5

**Description:**
`$data` gives programmatic access to the raw reactive data object from within Alpine methods. `$watch` registers a callback that fires whenever a reactive property changes, enabling side effects outside the declarative directive system. Covers `$watch` with primitive values, deep watching of objects and arrays, and cleanup / stopping watchers. Practical use case: syncing Alpine state to `localStorage` manually, or triggering a non-Alpine library update.

**Visualizer Concept:**
Left: a component with two `$watch` calls registered in `x-init`. Right: a Watch Log panel styled like a console — each time a watched value changes, a new entry appears with timestamp, property path, old value, and new value. The learner can add and remove watches from the UI to see the log populate. A `$data` inspector shows the raw object reference and allows direct property assignment to trigger watchers.

**Wow Moment:**
The learner modifies a nested array item. A plain `$watch('items')` does not fire (shallow watch). Switching to `$watch('items', cb, { deep: true })` fires on every nested mutation. The distinction between shallow and deep observation — a common source of bugs — becomes instantly comprehensible.

---

#### 02-03 · $nextTick — Post-Update DOM Access

**Icon:** `⏱` (timer)
**Difficulty:** Intermediate
**Steps:** 4

**Description:**
Alpine updates the DOM synchronously when state changes, but certain operations — reading updated dimensions, focusing elements, scrolling to a new position — must happen after the DOM has been painted. `$nextTick` returns a Promise that resolves after Alpine has flushed its pending DOM updates. This topic explains the microtask queue (connecting back to the Event Loop module), why synchronous DOM reads after state mutation can read stale values, and when `$nextTick` is required vs. optional.

**Visualizer Concept:**
A timeline visualization (consistent with the Event Loop parent module). A state mutation is triggered, then three "readers" attempt to read a DOM property: one immediately (wrong — stale), one with `setTimeout(fn, 0)` (works but wasteful), one with `await $nextTick()` (correct). The timeline shows when each reader executes relative to the DOM paint microtask. The microtask queue from the Event Loop topic is referenced visually.

**Wow Moment:**
The stale read demo. The learner adds an item to a list, then immediately reads `list.scrollHeight` (without `$nextTick`). The value is the old height — the new item has not been painted. After `$nextTick`, the correct height appears. Seeing a real number change in the inspector panel makes the timing concept concrete.

---

#### 02-04 · Nested Data — Objects, Arrays, and Depth

**Icon:** `{ { } }` (nested objects)
**Difficulty:** Intermediate
**Steps:** 5

**Description:**
Alpine's Proxy reactivity extends into nested objects and arrays, but with important nuances. Direct property mutation on nested objects is reactive (`this.user.name = 'x'`). However, replacing an entire nested object (`this.user = {...}`) may not trigger all expected updates. Array mutations via `push`, `splice`, `sort` are reactive; direct index assignment (`this.items[0] = x`) may require `this.items = [...this.items]`. This topic covers the rules, the edge cases, and the recommended patterns.

**Visualizer Concept:**
Left: a component with a two-level nested data object (`user: { profile: { name, avatar }, settings: { theme, notifications } }`). The Reactive State panel on the right renders the full nested tree with expandable nodes. Mutation buttons (set name, change theme, replace entire profile) trigger each case. A "Reactivity Map" shows which directives updated after each mutation, and a warning badge appears on mutations that bypass the Proxy (e.g., direct index assignment on arrays).

**Wow Moment:**
The direct array index assignment failure. The learner sets `items[0] = 'new value'` via a button. Nothing updates in the DOM. The Reactivity Map shows zero directives fired. Then the same mutation is done via `items.splice(0, 1, 'new value')` — all bindings update. The rule "mutate, don't replace" (or "use splice, not index assignment") becomes unforgettable.

---

#### 02-05 · Alpine.store — Global State

**Icon:** `🏪` (store)
**Difficulty:** Intermediate–Advanced
**Steps:** 5

**Description:**
`Alpine.store()` creates globally-accessible reactive state shared across multiple components on the page. Stores are defined before Alpine initializes (`document.addEventListener('alpine:init', ...)`), accessed via `$store.storeName` in any Alpine component, and are fully reactive — changes in one component propagate to all components accessing the same store key. Covers store definition, reading, writing, and the comparison with `x-data` for local vs. shared state.

**Visualizer Concept:**
Left: two entirely separate Alpine components on the page — a header with a cart icon and a product listing. Both access `$store.cart`. When the learner adds a product in the listing, the cart badge in the header updates instantly — no event bus, no props drilling, no Livewire emit. Right: the Global Store Inspector shows the store object separate from both components' `x-data`. When modified, both components' Bindings Maps light up simultaneously.

**Wow Moment:**
The realization that neither component "knows about" the other. They both just read from the store. The learner can add a third completely unrelated component on the fly (in the demo editor) and have it access the same store — the shared reactive state pattern clicks immediately.

---

### Section 03 — Lifecycle & Magic Properties

---

#### 03-01 · x-init and x-effect — Initialization and Side Effects

**Icon:** `▶◎` (play and effect)
**Difficulty:** Intermediate
**Steps:** 5

**Description:**
`x-init` runs an expression once when the component initializes — the correct place for data fetching, third-party library setup, or computed initial state. `x-effect` runs an expression immediately and re-runs it automatically whenever any reactive dependency within it changes. The key difference: `x-init` is a one-time hook; `x-effect` is a persistent reactive side-effect. Covers: async `x-init` with `await fetch()`, `x-effect` for syncing state to `document.title`, and the equivalence of `x-effect` to Alpine's `watchEffect`.

**Visualizer Concept:**
Left: a component that fetches mock data in `x-init` (simulated with a `setTimeout`) and uses `x-effect` to sync the page title to a reactive value. Right: a Lifecycle Timeline panel showing events in order — component created → `x-init` runs → fetch completes → state updates → `x-effect` first run → user changes data → `x-effect` re-runs. Each lifecycle event is a distinct entry on the timeline, color-coded by type.

**Wow Moment:**
`x-effect` auto-tracking. The learner writes an `x-effect` expression that accesses two different state keys. Both keys appear in the effect's dependency list in the right panel. Changing either one re-runs the effect. The learner then removes one key from the expression — it disappears from the dependency list without any registration call. Auto-dependency tracking is viscerally visible.

---

#### 03-02 · $el, $event, and $root — Element Magic Properties

**Icon:** `⬡` (element node)
**Difficulty:** Intermediate
**Steps:** 4

**Description:**
Magic properties provide contextual access within Alpine expressions. `$el` references the current DOM element. `$event` (inside `x-on`) references the native browser Event object. `$root` references the root element of the nearest `x-data` component. Covers: reading element attributes via `$el.dataset`, accessing `$event.target.value` as an alternative to `x-model`, and using `$root` to traverse to sibling elements.

**Visualizer Concept:**
Left: a component demonstrating each magic property in a distinct interactive example. Right: a Magic Inspector panel with three sections — one per property. When the learner interacts with each demo, the inspector highlights the active magic property and shows its current value. `$el` shows the element's tag, ID, and classes. `$event` shows the full event object in a collapsed tree. `$root` shows the component root's `x-data` scope.

**Wow Moment:**
The `$event.target.value` pattern. The learner types in an input bound with `@input="log($event.target.value)"` — they see that `x-model` is just a shorthand for `@input + :value` with `$event.target.value` in the middle. The abstraction is demystified: `x-model` is sugar, `$event` is the raw mechanism beneath it.

---

#### 03-03 · $dispatch — Component Communication

**Icon:** `📡` (antenna)
**Difficulty:** Intermediate–Advanced
**Steps:** 5

**Description:**
`$dispatch` dispatches a Custom DOM Event from within an Alpine component, optionally with a payload in `detail`. Other components — or the same component — can listen with `@custom-event.window`. This is Alpine's event bus pattern, enabling component-to-component communication without a shared store or prop drilling. Covers: dispatching with and without payload, `.window` modifier for cross-component listening, and the comparison with Livewire's `$dispatch` (which crosses the PHP/JS boundary).

**Visualizer Concept:**
Left: two sibling Alpine components — a notification banner and a trigger button in a form below. When the form submits, it dispatches a `notify` event with a message payload. The banner receives it and displays the message. Right: an Event Bus Monitor panel shows each dispatched event as it travels up the DOM tree — sender component → document → listener component — with the event name, payload, and timestamp. The DOM bubble path is shown as an animated line.

**Wow Moment:**
The `.window` modifier explanation. The learner sees the same `$dispatch` call fail to reach a sibling when using `@notify` (only catches on the dispatching element's descendants). Switching the listener to `@notify.window` catches it from anywhere on the page. The DOM bubbling model becomes immediately practical.

---

#### 03-04 · $store, $watch, and Reactive Patterns — Advanced State

**Icon:** `⟳` (cycle arrows)
**Difficulty:** Advanced
**Steps:** 6

**Description:**
A synthesis topic combining `$store`, `$watch`, and `$dispatch` into complete reactive patterns. Covers: the unidirectional data flow pattern (store as single source of truth, components read and dispatch but do not write directly), reactive computeds derived from store state, cross-tab state synchronization using `$watch` + `BroadcastChannel`, and the "Alpine as a state machine" pattern using a `status` string that drives all UI from a single reactive value.

**Visualizer Concept:**
Left: a multi-component application with a state machine driving a multi-step form — states: `idle`, `loading`, `success`, `error`. Each state is visually represented as a node in a state diagram above the form. The current state node is highlighted. Transitions are driven by Alpine events. Right: the State Inspector shows the current store value, transition history, and which components are subscribed. Illegal transitions (e.g., trying to go from `success` directly to `loading`) are blocked and shown as rejected arrows on the diagram.

**Wow Moment:**
The entire application changes personality based on one reactive string. The learner sets `$store.status = 'error'` and every component — the form buttons, the header, the submit CTA — simultaneously reflect the error state. One source of truth, one update, total coherence.

---

### Section 04 — Transitions & Animations

---

#### 04-01 · x-transition — Built-in Transitions

**Icon:** `↔✦` (arrows with sparkle)
**Difficulty:** Intermediate
**Steps:** 6

**Description:**
`x-transition` adds enter/leave transitions to elements controlled by `x-show` or `x-if`. The bare `x-transition` directive applies default fade+scale transitions. Granular modifiers provide precise control: `x-transition:enter`, `x-transition:enter-start`, `x-transition:enter-end`, and their leave counterparts. Duration and delay modifiers: `.duration.300ms`, `.delay.100ms`. Covers both utility-class-based and custom CSS class integration.

**Visualizer Concept:**
Left: a togglable element with `x-transition` applied. A control panel lets the learner switch between: no transition / bare `x-transition` / custom class transition / duration modified. Right: a Transition Timeline panel — similar to Chrome DevTools' animation inspector — showing the enter/leave phases as horizontal bars with their durations. CSS classes applied at each phase are listed below each bar. The learner can scrub the timeline to freeze the element mid-transition and inspect its classes.

**Wow Moment:**
The class scrubber. The learner freezes the element at 50% through the enter transition. The right panel shows exactly which classes are currently applied (`enter`, `enter-start`, `enter-end` being toggled in rapid sequence). The mystery of "why isn't my transition working" is solved — they can see Alpine applying and removing classes in a precise sequence.

---

#### 04-02 · Custom CSS Transitions and Tailwind Integration

**Icon:** `✦` (star sparkle)
**Difficulty:** Intermediate
**Steps:** 5

**Description:**
Alpine's `x-transition` works natively with Tailwind CSS utility classes, enabling rich transitions without writing custom CSS. Covers: the recommended Tailwind `transition` + `opacity` + `translate` pattern, `x-transition` as a Tailwind integration layer (rather than a CSS animation system), combining multiple Tailwind utilities for slide-in effects, and writing fallback transitions with plain CSS for non-Tailwind projects.

**Visualizer Concept:**
Left: a transition playground with four pre-built transition recipes — fade, slide-up, slide-right, scale — each using Tailwind classes in the `x-transition` directives. The learner can click to toggle each one and see it in action. A "Build Your Own" mode lets them assemble enter-start/end class combinations from a palette of Tailwind utilities. Right: a preview of the generated `x-transition:*` directives that they could copy into their project.

**Wow Moment:**
The "Build Your Own" mode. The learner drags opacity-0, -translate-y-4, and scale-95 into the enter-start slot, and opacity-100, translate-y-0, scale-100 into enter-end. They press play and see their custom animation. Then they look at the generated code — it is three attributes and six class strings. No CSS file. No keyframes. The power-to-lines-of-code ratio is the wow.

---

#### 04-03 · x-cloak and Loading States — Progressive Enhancement

**Icon:** `⌛→◎` (loading to ready)
**Difficulty:** Beginner–Intermediate
**Steps:** 4

**Description:**
Expands on `x-cloak` (covered briefly in 01-10) with a focus on progressive enhancement patterns. Covers: skeleton loading states with `x-cloak`, the `alpine:init` event for pre-initialization setup, conditional content patterns that show server-rendered content while Alpine loads and then replace it, and the `x-cloak` + CSS animation combination for loading spinners that disappear on init.

**Visualizer Concept:**
A page-load simulation timeline. The learner can throttle the simulated "network speed" and watch how `x-cloak` protects the UI at each speed. Three patterns are shown side-by-side: no protection (FOUC), `x-cloak` only (immediate hide then show), and skeleton + `x-cloak` (skeleton visible during load, real content replaces on init). The timeline shows the progression from server HTML render to Alpine initialization to final state.

**Wow Moment:**
The "throttle to 3G" setting. The learner sees exactly what their users experience on a slow connection — and the skeleton pattern makes it feel intentional rather than broken. A pattern that previously required a JavaScript framework becomes accessible with two CSS lines.

---

### Section 05 — Plugins

---

#### 05-01 · $persist — Persistent State Across Page Loads

**Icon:** `💾` (disk)
**Difficulty:** Intermediate
**Steps:** 4

**Description:**
The `$persist` plugin wraps `localStorage` to make state persistent across page loads with zero configuration. Any reactive property wrapped in `$persist(defaultValue)` is automatically saved and restored. Covers: installation via CDN, basic usage, customizing the storage key, using with objects and arrays, and the comparison with manually writing `localStorage.getItem/setItem` in `$watch` callbacks.

**Visualizer Concept:**
Left: a component with several persistent values — a theme toggle, a sidebar open/closed state, and a list of user preferences. A "Simulate Page Reload" button reloads the Alpine component state (resets `x-data` to defaults) and then restores from `$persist` — showing the values survive. Right: a localStorage Inspector panel showing the raw key-value pairs as they are written. Each `$persist` operation updates a row in the inspector with timestamp.

**Wow Moment:**
The "Simulate Page Reload" button. The learner sets a theme, opens a sidebar, checks preferences — then clicks Reload. Everything comes back exactly as they left it. Then they open the browser's real DevTools > Application > localStorage and see their values sitting there. The magic is fully transparent: just an object in localStorage, no hidden system.

---

#### 05-02 · Intersect Plugin — Viewport-Based Triggers

**Icon:** `⬡↕` (element + viewport arrows)
**Difficulty:** Intermediate
**Steps:** 4

**Description:**
The Intersect plugin provides a clean Alpine directive (`x-intersect`) that fires expressions when an element enters or leaves the viewport, built on the native `IntersectionObserver` API. Covers: `x-intersect` for one-time triggers (lazy loading images, animation on scroll), `x-intersect.full` for when the entire element is visible, `x-intersect:leave` for exit detection, and the practical pattern of infinite scroll ("load more" triggered by the last list item entering view).

**Visualizer Concept:**
Left: a scrollable content area with multiple elements — some with `x-intersect` for entrance animations, one at the bottom triggering "Load More". Right: an Intersection Monitor panel showing each observed element's current intersection ratio as a percentage, updated in real time as the learner scrolls. The `IntersectionObserver` threshold values are shown alongside the Alpine directive that generated them.

**Wow Moment:**
The infinite scroll pattern. The learner scrolls down. A sentinel element at the bottom of the list intersects the viewport. A "Loading..." state appears, a simulated fetch completes, new items append to the list, and the sentinel moves below them — ready to trigger again. Built with one directive and one array push. No manual scroll listener math.

---

#### 05-03 · Focus Plugin — Accessible Focus Management

**Icon:** `⌨` (keyboard / focus)
**Difficulty:** Intermediate
**Steps:** 4

**Description:**
The Focus plugin provides `x-trap` — a directive that traps keyboard focus within an element while it is active, and restores focus to the triggering element on deactivation. This is the standard pattern for accessible modals, drawers, and dialogs per WAI-ARIA. Covers: `x-trap` on a modal, `x-trap.noscroll` to prevent background scrolling, focus restoration on close, and the integration with `x-show` and `x-transition` for complete accessible modal implementation.

**Visualizer Concept:**
Left: a fully accessible modal — open button, modal overlay, modal content with multiple focusable elements, close button. A keyboard navigation indicator shows which element currently has focus as the learner tabs through. Right: a Focus Tree panel listing all focusable elements within the trap boundary in DOM order, with the currently focused element highlighted. When the modal closes, a "Focus restored to: [Open Modal button]" entry appears.

**Wow Moment:**
The tab-trap in action. With the modal open, the learner presses Tab repeatedly. Focus cycles through: close button → input → radio group → submit button → close button — never escaping to the background page. Without `x-trap`, Tab would immediately jump to the browser's address bar. The difference between accessible and inaccessible modals, controlled by one directive.

---

#### 05-04 · Mask Plugin — Input Formatting

**Icon:** `___-___` (masked input)
**Difficulty:** Beginner–Intermediate
**Steps:** 3

**Description:**
The Mask plugin provides `x-mask` — a directive that formats user input as they type using a mask pattern. Built-in support for phone numbers, dates, credit card numbers, and custom patterns. Covers: `x-mask` with static patterns (US phone `(###) ###-####`), `x-mask:dynamic` with function-based patterns (format changes based on input length), and the integration with `x-model` for storing the unmasked or masked value.

**Visualizer Concept:**
Left: four input fields — phone, date, currency, and a custom pattern builder. The learner types into each and sees the masking in real time. Right: a Mask Inspector showing for each input: the mask pattern, the current raw input characters, and the formatted result with mask characters overlaid. The "dynamic mask" example shows the pattern switching as the learner types (useful for detecting credit card type from first digits).

**Wow Moment:**
The dynamic mask. The learner types `4` — the pattern switches to Visa format (16 digits in 4-4-4-4 groups). They erase and type `3` — the pattern switches to Amex format (15 digits in 4-6-5 groups). A complete credit card type detection and formatting system, powered by a single directive and a ten-line function. No third-party library.

---

## 6. Ordered Syllabus

The following sequence is designed for progressive disclosure: each topic builds on the mental model established by the previous one. A learner following the sequence from top to bottom will encounter every concept exactly once, in the most natural order.

| Order | ID | Topic | Section | Difficulty | Est. Time |
|-------|----|-------|---------|------------|-----------|
| 1 | 01-01 | x-data: The Reactive Root | Core Directives | Beginner | 20 min |
| 2 | 01-05 | x-show: Conditional Visibility | Core Directives | Beginner | 15 min |
| 3 | 01-03 | x-on: Event Handling | Core Directives | Beginner | 20 min |
| 4 | 01-04 | x-text and x-html: Content Binding | Core Directives | Beginner | 15 min |
| 5 | 01-02 | x-bind: Dynamic Attributes | Core Directives | Beginner | 20 min |
| 6 | 01-08 | x-model: Two-Way Binding | Core Directives | Intermediate | 25 min |
| 7 | 01-06 | x-if: Conditional Rendering | Core Directives | Beginner–Int | 20 min |
| 8 | 01-07 | x-for: List Rendering | Core Directives | Intermediate | 30 min |
| 9 | 01-09 | x-ref: DOM References | Core Directives | Intermediate | 20 min |
| 10 | 01-10 | x-cloak: FOUC Prevention | Core Directives | Beginner | 10 min |
| 11 | 03-01 | x-init and x-effect | Lifecycle & Magic | Intermediate | 25 min |
| 12 | 02-01 | The Reactivity System | Reactivity & State | Intermediate | 35 min |
| 13 | 02-02 | $data and $watch | Reactivity & State | Intermediate | 20 min |
| 14 | 02-03 | $nextTick | Reactivity & State | Intermediate | 15 min |
| 15 | 02-04 | Nested Data | Reactivity & State | Intermediate | 25 min |
| 16 | 03-02 | $el, $event, and $root | Lifecycle & Magic | Intermediate | 20 min |
| 17 | 03-03 | $dispatch | Lifecycle & Magic | Int–Advanced | 25 min |
| 18 | 02-05 | Alpine.store: Global State | Reactivity & State | Int–Advanced | 30 min |
| 19 | 03-04 | Reactive Patterns (Advanced) | Lifecycle & Magic | Advanced | 35 min |
| 20 | 04-01 | x-transition: Built-in | Transitions | Intermediate | 25 min |
| 21 | 04-02 | Custom Transitions + Tailwind | Transitions | Intermediate | 20 min |
| 22 | 04-03 | x-cloak and Loading States | Transitions | Beginner–Int | 15 min |
| 23 | 05-01 | $persist: Persistent State | Plugins | Intermediate | 20 min |
| 24 | 05-02 | Intersect: Viewport Triggers | Plugins | Intermediate | 20 min |
| 25 | 05-03 | Focus: Accessible Modals | Plugins | Intermediate | 20 min |
| 26 | 05-04 | Mask: Input Formatting | Plugins | Beginner–Int | 15 min |

**Total estimated completion time:** ~8.5 hours for all 26 topics
**MVP (10 topics) estimated time:** ~3.5 hours

### Prerequisite Learning Path

Recommended prior knowledge (from the existing js-viz-2 JavaScript Fundamentals module):

- **Required:** Variables & Data Types, Operators, Closures (to understand Proxy scoping)
- **Strongly recommended:** The Event Loop (for `$nextTick` and async patterns)
- **Helpful:** Prototypes (for understanding how Alpine extends objects), Higher-Order Functions (for Alpine callbacks)

---

## 7. Visualizer Design Notes

### Right Panel: The Reactive State Inspector

The defining feature of the Alpine visualizer — the element that makes it unlike any existing Alpine tutorial — is the **Reactive State Inspector** in the right panel. It is always present, always live, and always shows the ground truth of what Alpine knows about the component.

#### Structure

```
┌─────────────────────────────────────────┐
│  REACTIVE STATE                    ↻    │
│  ─────────────────────────────────────  │
│  x-data scope: #component-root          │
│                                         │
│  ▾ { x-data }                           │
│    ├─ count: 3          ← [changed] ●   │
│    ├─ open: false                        │
│    └─ items: Array(3)                   │
│        ├─ [0]: "todo one"               │
│        ├─ [1]: "todo two"               │
│        └─ [2]: "todo three"             │
│                                         │
│  ─────────────────────────────────────  │
│  BINDINGS MAP                           │
│  ─────────────────────────────────────  │
│  count ──────────── x-text #display     │
│         ────────── :class #progress     │
│  open ─────────── x-show #dropdown     │
│        ─────────── :aria-expanded #btn  │
│  items ─────────── x-for #list          │
└─────────────────────────────────────────┘
```

#### Behavior Specifications

**State Tree:**
- Properties are rendered as an expandable tree
- Primitive values show inline: `count: 3`
- Objects and arrays show collapsed by default with a toggle: `user: { … }` / `items: Array(3)`
- When a property changes, its row flashes with the `active` cyan color (`#06b6d4`) and a "changed" indicator (filled circle) appears for 1.5 seconds
- Numeric values show a small sparkline of their last 10 values to visualize trends
- Boolean values show as a colored pill: green for `true`, muted for `false`

**Bindings Map:**
- Lists each reactive key that has at least one directive subscribed to it
- Each binding shows: `key ──── directive type ── element identifier`
- Element identifiers use ID if available, otherwise tag + short class summary
- When a directive re-evaluates (because its dependency changed), the corresponding binding row animates with a traveling dot along the connector line
- Directives that have been evaluated at least once are shown with a solid line; never-evaluated directives (e.g., inside `x-if false`) show with a dashed line

**History Log (optional expandable drawer at bottom):**
- A chronological log of all state mutations: `[timestamp] key: oldValue → newValue`
- Limited to last 50 entries
- Can be cleared via a button
- Time-travel mode (advanced): clicking a log entry restores the state to that snapshot

#### Implementation Strategy

The Inspector is itself an Alpine component, separate from the demonstration component it observes. The bridge between them:

```javascript
// Inside each demo component's x-init:
this.$watch('$data', (newData) => {
    Alpine.store('inspector').update(newData)
}, { deep: true })

// The Inspector component reads from:
Alpine.store('inspector')
```

This keeps the visualizer infrastructure completely decoupled from the demo component's code — the learner's demo is pure, unmodified Alpine. The Inspector attaches as an observer, not a modification.

### Left Panel: The Live Demo Stage

The left panel is a faithful, interactive Alpine component — the kind the learner would write in a real project. It should:

- Use realistic HTML structure (not contrived minimal examples)
- Be fully interactable with mouse and keyboard
- Show the actual directive syntax as comments or a code overlay toggle
- Include a "View Source" toggle that slides in the raw HTML for that component

For step-through topics (Reactivity System, x-transition timeline), the left panel becomes an animated stage with a step counter, prev/next controls, and auto-play. The step-by-step format mirrors the Event Loop visualizer exactly.

### Navigation and Layout

Each Alpine topic page follows the same layout as existing js-viz-2 topics:

```
┌─────────────────────────────────────────────────────┐
│  [← Prev Topic]   x-data: The Reactive Root   [→ Next Topic]  │
│  ●●●●○○○○○○  Step 3 of 10  [Auto-play ▶] [Reset ↺]  │
├──────────────────────────────┬──────────────────────┤
│                              │  Reactive State       │
│        LIVE DEMO             │  ─────────────────── │
│       (60% width)            │  { x-data }          │
│                              │  ─────────────────── │
│                              │  Bindings Map         │
│                              │  ─────────────────── │
│                              │  History Log (↕)      │
├──────────────────────────────┴──────────────────────┤
│  [Explanation text — 2-3 sentences per step]         │
│  [Code snippet for current step]                     │
└─────────────────────────────────────────────────────┘
```

---

## 8. MVP Scope — 10 Topics

Alpine.js is intentionally small. The full Alpine surface — core directives, reactivity, lifecycle, transitions, plugins — is covered in 26 topics. But a functional, releasable MVP that demonstrates the platform's value and teaches the essential 80% of Alpine usage can be delivered in **10 topics**.

### MVP Topic Selection Rationale

The 10 MVP topics are selected to satisfy three criteria:
1. A learner can build real, useful components after completing all 10
2. The reactive state visualizer is showcased in its most compelling form
3. Both target audience profiles (HTML/CSS devs and Laravel/Livewire devs) get immediate, practical value

### MVP Topic List

| Priority | ID | Topic | Why It's in MVP |
|----------|----|-------|-----------------|
| 1 | 01-01 | x-data: The Reactive Root | The foundation. Nothing else makes sense without this. |
| 2 | 01-03 | x-on: Event Handling | Events are the trigger for all interactivity. |
| 3 | 01-05 | x-show: Conditional Visibility | The most common Alpine use case (dropdowns, toggles). |
| 4 | 01-08 | x-model: Two-Way Binding | Forms are ubiquitous; x-model is the primary form directive. |
| 5 | 01-04 | x-text and x-html: Content Binding | Reading state into the DOM — needed for every real component. |
| 6 | 01-02 | x-bind: Dynamic Attributes | Dynamic classes and attributes appear in every Alpine component. |
| 7 | 01-07 | x-for: List Rendering | Dynamic lists are the second most common Alpine pattern after toggles. |
| 8 | 03-01 | x-init and x-effect | Data fetching and side effects are required for non-trivial components. |
| 9 | 04-01 | x-transition: Built-in | Transitions are the first "wow" polish feature; validates the platform's visual value. |
| 10 | 05-01 | $persist: Persistent State | Highest practical impact per line of code; compelling standalone demo; especially resonant for Laravel devs. |

### MVP Exclusions and Rationale

Topics deferred to v1.1:

- **x-if** — Deferred because `x-show` covers 90% of use cases; `x-if` is a nuance best taught after the learner has used `x-show` in practice
- **x-for** subtleties (`:key`, nested loops) — Covered at a basic level in MVP; advanced keyed rendering moves to v1.1
- **x-ref** — Practical but not essential for first exposure; deferred
- **x-cloak** — One CSS rule; can be a note inside x-data rather than a standalone topic
- **The Reactivity System (internals)** — Rich topic but overwhelming as an intro; best as a "how it works" deep-dive after learners use the API
- **$watch, $nextTick, Nested Data** — Intermediate/advanced; move to v1.1
- **$dispatch, Alpine.store** — Component communication patterns; post-MVP
- **Advanced Reactive Patterns** — Post-MVP
- **Custom Transitions** — Post-MVP; built-in transitions are sufficient for MVP
- **Intersect, Focus, Mask plugins** — Post-MVP; real value, but not critical for first release

### MVP Success Metrics

A learner completing all 10 MVP topics should be able to:

1. Build a functional dropdown menu with smooth transitions using only Alpine directives
2. Create a dynamic todo list with add/remove and real-time filtering
3. Build a multi-field form with validation feedback driven by reactive state
4. Persist a user preference (dark mode, sidebar state) across page reloads with `$persist`
5. Explain what happens inside Alpine when a state property changes (Proxy → directive re-evaluation → DOM update)

### MVP Implementation Timeline

| Week | Deliverable |
|------|-------------|
| 1 | Shared scaffolding: layout template, Reactive State Inspector component, design system tokens |
| 2 | Topics 01-01 (x-data) and 01-03 (x-on) — establishes the interactive step-through pattern |
| 3 | Topics 01-05 (x-show), 01-08 (x-model), 01-04 (x-text/x-html) |
| 4 | Topics 01-02 (x-bind), 01-07 (x-for) |
| 5 | Topics 03-01 (x-init/x-effect), 04-01 (x-transition) |
| 6 | Topic 05-01 ($persist) + index page + navigation between topics |
| 7 | QA, cross-browser testing, responsive layout pass, a11y review |

### File Structure for MVP

```
js-viz-2/
└── 03-alpinejs/
    ├── index.html                    ← Topic index / navigation hub
    ├── 01-core-directives/
    │   ├── 01-x-data/
    │   │   ├── index.html            ← Interactive visualizer
    │   │   └── README.md             ← Written reference doc
    │   ├── 02-x-bind/
    │   ├── 03-x-on/
    │   ├── 04-x-text-x-html/
    │   ├── 05-x-show/
    │   ├── 07-x-for/
    │   └── 08-x-model/
    ├── 03-lifecycle-magic/
    │   └── 01-x-init-x-effect/
    ├── 04-transitions/
    │   └── 01-x-transition/
    └── 05-plugins/
        └── 01-persist/
```

### Shared Component Architecture

Each topic's `index.html` uses a consistent three-component Alpine architecture:

```html
<!-- 1. The Inspector Store (global, invisible) -->
<script>
document.addEventListener('alpine:init', () => {
    Alpine.store('inspector', {
        data: {},
        bindings: [],
        history: [],
        update(key, oldVal, newVal) { /* ... */ }
    })
})
</script>

<!-- 2. The Demo Component (left panel) -->
<!-- Pure Alpine — no Inspector knowledge -->
<div x-data="demoComponent()" x-init="initInspector()">
    <!-- topic-specific demo -->
</div>

<!-- 3. The Inspector Component (right panel) -->
<!-- Reads from Alpine.store('inspector') -->
<div x-data="{ get state() { return $store.inspector.data } }">
    <!-- Reactive State tree -->
    <!-- Bindings Map -->
    <!-- History Log -->
</div>
```

This architecture ensures the demo component code is always pristine — exactly what the learner would write in a real project. The Inspector is transparent infrastructure.

---

## Appendix A — Alpine.js Version and CDN References

**Target version:** Alpine.js v3.x (current stable)

```html
<!-- Alpine Core -->
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>

<!-- Plugins (load before Alpine core) -->
<script defer src="https://cdn.jsdelivr.net/npm/@alpinejs/persist@3.x.x/dist/cdn.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/@alpinejs/intersect@3.x.x/dist/cdn.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/@alpinejs/focus@3.x.x/dist/cdn.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/@alpinejs/mask@3.x.x/dist/cdn.min.js"></script>

<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>
```

**Note:** Plugins must be loaded before the Alpine core script. With `defer`, load order is determined by script tag order in the HTML, not execution order.

---

## Appendix B — Key Differentiators From Existing Alpine Resources

| Resource | What it does well | What this visualizer adds |
|----------|------------------|--------------------------|
| Official Alpine docs | Complete API reference | Interactive demos, visual state inspection |
| Laracasts Alpine course | Video walkthroughs | Self-paced, visual, no video scrubbing |
| Alpine Toolbox | Component snippets | Explains the "why", not just the "what" |
| Kevin Batdorf's tutorials | Practical examples | Reactive state visualizer, step-through learning |
| This platform (js-viz-2 style) | Step-through visual learning | Alpine-specific: Proxy visualization, Bindings Map |

The core differentiator is the **Bindings Map + Reactive State Inspector** combo. No existing Alpine resource shows the connection between the data object and the DOM in real time. For learners who understand JavaScript but find Alpine "magical", making the proxy and its bindings visible removes the magic and replaces it with understanding.

---

*Document version: 1.0*
*Platform: js-viz-2 / JavaScript Visualized*
*Module: 03-alpinejs*
