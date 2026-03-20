# Vue.js Visualizer — Product Requirements Document & Syllabus

**Project:** Vue 3 Visual Learning Platform
**Modeled After:** `js-viz-2` Interactive JavaScript Learning Platform
**Document Version:** 1.0
**Date:** 2026-03-19

---

## 1. Executive Summary

The **Vue.js Visualizer** is an interactive, visual learning platform for Vue 3 — built as a sister project to the existing `js-viz-2` JavaScript visualizer. Where `js-viz-2` demystifies JavaScript's runtime mechanics (event loop, closures, prototypes), the Vue.js Visualizer demystifies **how Vue thinks**: the reactive Proxy system, the virtual DOM reconciliation cycle, the component tree, directive evaluation, and the Composition API's composable model.

The platform targets JavaScript developers who already understand JS fundamentals and want to graduate to Vue 3. It is not a reference manual. It is a **mental model builder** — every topic is designed around a single "aha" moment visualized in a single-file interactive HTML page.

The platform ships as a collection of standalone HTML files (no build step, no framework irony) using the same **Terminal Neon design system**, Alpine.js interactivity, and Tailwind CSS as the existing `js-viz-2` project. Topics are organized in numbered sections with `README.md` documentation and `index.html` interactive visualizations, following the exact folder conventions already established.

**Scope at launch (MVP):** 12 topics fully built with both documentation and interactive visualizer.
**Full platform scope:** 40+ topics across 7 sections.

---

## 2. Target Audience

### Primary: JavaScript Developer Learning Vue 3

**Profile:**
- Solid understanding of JavaScript fundamentals (knows closures, promises, the event loop — ideally has used `js-viz-2`)
- Has tried or is starting Vue 3 via the official docs, a course, or a work project
- Comfortable with ES6+ syntax (destructuring, arrow functions, modules)
- May have Vue 2 or React experience, but is not required

**Pain Points:**
- "I get what `ref()` does, but I don't understand *why* I need to call `.value`"
- "I don't understand when to use `reactive()` vs `ref()`"
- "I can write components but I don't know what Vue is doing under the hood"
- "The reactivity system feels like magic — and not in a good way"
- "I've read the docs three times and I still don't get `provide/inject`"
- "Pinia vs Vuex vs composables — when does each one apply?"

**Learning Style:**
- Learn by seeing, not just reading
- Wants to step through things one action at a time
- Responds to concrete, familiar analogies (the JS Proxy analogy for reactivity is perfect)
- Wants to feel smart, not overwhelmed — difficulty should escalate gradually

### Secondary: Options API Developer Migrating to Composition API

**Profile:**
- Built Vue 2 or Vue 3 apps using Options API (`data()`, `methods`, `computed`, `watch`)
- Understands what reactivity does but not how Composition API expresses it differently
- Needs a clear mental model of why `setup()` and composables are better for large apps

### Tertiary: Technical Interviewers / Educators

- Needs clear, shareable, standalone pages that explain Vue internals
- No login, no accounts, no friction — just open the file

---

## 3. Learning Objectives

By completing the full platform, a learner will be able to:

### Conceptual Understanding
1. Explain how Vue 3's reactivity system uses JavaScript `Proxy` to track dependencies without any special syntax in templates
2. Describe the difference between `ref` and `reactive` at the implementation level, not just usage
3. Explain what the Virtual DOM is, why it exists, and how Vue's diffing algorithm decides what to re-render
4. Trace a component's lifecycle from `setup()` through mount, update, and unmount — identifying exactly when each hook fires
5. Explain the mental model difference between Options API and Composition API, and why composables replace mixins

### Practical Skills
6. Write reactive state using `ref`, `reactive`, `computed`, and `watch` with confidence about which to choose
7. Build reusable composables that encapsulate reactive logic
8. Use `defineProps`, `defineEmits`, slots, and `provide/inject` to design clean component APIs
9. Use all major directives correctly (`v-if` vs `v-show`, `v-for` with `:key`, `v-model`, template refs)
10. Set up Pinia stores and use `storeToRefs` to maintain reactivity when destructuring
11. Configure Vue Router with dynamic routes, navigation guards, and route params
12. Choose the right pattern for a given problem (composable vs store, `v-if` vs `v-show`, `ref` vs `reactive`)

### Metacognitive / "Vue Thinks" Goals
13. Read Vue source code or error messages and have a model for what Vue is doing
14. Debug reactivity loss — recognize when and why reactive state becomes non-reactive
15. Reason about performance: when does Vue re-render, and how to prevent unnecessary renders

---

## 4. Platform Design Notes

### Core Mental Models to Visualize

Vue 3 has five foundational mental models that are worth the most instructional investment. Every other topic builds on one of these.

#### 1. The Reactivity System — Proxy-Based Dependency Tracking
The single most important mental model in Vue 3. Vue wraps objects in JavaScript `Proxy`, intercepting `get` and `set` traps. When a computed property or template reads a reactive value (`get`), Vue records the dependency. When the value is written (`set`), Vue knows exactly which effects to re-run. This is not magic — it is observable JavaScript behavior. The visualizer should make the Proxy trap cycle explicit: **read → track → write → trigger → re-run**.

`ref()` is a reactive object with a single `.value` property. The wrapper is needed because JavaScript cannot proxy primitives directly. `reactive()` wraps plain objects. Understanding this distinction eliminates most `ref` vs `reactive` confusion forever.

#### 2. The Component Tree
Vue apps are trees of components. Each component manages its own reactive state and communicates via props (down) and emits (up). The visualizer should show a live tree that highlights which component re-renders when state changes, and trace prop flow visually.

#### 3. Virtual DOM Diffing
Vue maintains a virtual representation of the DOM. On state change, Vue produces a new virtual DOM tree and **diffs** it against the previous tree to find the minimal set of real DOM mutations. The visualizer should show old vDOM tree → new vDOM tree → diff result → DOM patches applied.

#### 4. Directive Evaluation
Directives (`v-if`, `v-for`, `v-bind`, `v-on`) are evaluated by Vue's compiler before the browser sees them. The visualizer should show the template expression → compiled render function → DOM output pipeline, making directives feel less like magic attributes.

#### 5. Lifecycle Hooks Timeline
A component's life has distinct phases. The visualizer should show a horizontal timeline from component creation through mount, update cycles, and unmount — with each lifecycle hook firing as a labeled event on the timeline.

### Two Tracks: Options API vs Composition API

The platform uses **Composition API as primary** in all new content. Every topic is taught with Composition API first. Where the Options API equivalent is meaningfully different (not just syntactically), a collapsible "Options API" section provides the comparison — useful for migration context and for secondary-audience learners.

The rationale: Vue 3 docs themselves recommend Composition API for new projects. The Options API is fully supported and not deprecated, but the platform's mission is to build modern mental models.

### Design System — Terminal Neon (Inherited from `js-viz-2`)

All visual assets follow the established Terminal Neon design system:

| Token | Color | Usage |
|---|---|---|
| `active` | `#06b6d4` (cyan) | Active / selected state |
| `external` | `#a855f7` (purple) | External / browser APIs |
| `priority` | `#ec4899` (pink) | High-priority / critical |
| `ready` | `#10b981` (green) | Ready / success state |
| `delayed` | `#f97316` (orange) | Delayed / pending |
| `system` | `#22d3ee` (bright cyan) | System / framework internals |

**Typography:** Fira Code (monospace) for all code and UI labels.
**Components:** Floating section titles with gradient borders, card glow effects, smooth CSS transitions, step-by-step progression controls.
**Layout:** Flexbox grid (4-column base, items spanning as needed), consistent tier heights.

### Tech Stack — No Irony Rule
The Vue.js Visualizer is built **without Vue**. Like `js-viz-2`, it uses:
- **Alpine.js** — for interactivity and reactive state in visualizer pages
- **Tailwind CSS** (CDN) — for styling
- **Vanilla JS** — for animation and DOM manipulation
- **Single HTML files** — no build tools, no bundler, no framework dependency

This is intentional and pedagogically sound: the visualizer should not require the thing it is teaching in order to run.

### Vue-Specific Visual Conventions

Beyond the inherited `js-viz-2` design conventions, the Vue visualizer introduces:

| Element | Visual Treatment |
|---|---|
| Reactive refs | Cyan pill badges with `.value` notation |
| Proxy traps | Purple `get →` / `set →` labeled arrows |
| Component instances | Green rounded rectangles in tree diagrams |
| Virtual DOM nodes | Wireframe boxes (dashed border) |
| Real DOM nodes | Solid boxes (filled border) |
| Lifecycle events | Timeline dots with hook name labels |
| Dependency links | Animated dashed lines from tracked value → effect |
| Composables | Teal grouped panels showing encapsulated logic |

---

## 5. Topic Catalogue

Each topic entry includes: icon, title, description, difficulty (Beginner / Intermediate / Advanced), approximate step count for the interactive visualizer, the core visualizer concept, and the primary "wow moment" the learner should experience.

---

### Section 01 — Reactivity Fundamentals

The heart of Vue. These topics build the foundational mental model that makes everything else click. Start here.

---

#### 01.1 — `ref` vs `reactive`
**Icon:** `⚡`
**Difficulty:** Beginner
**Steps:** 10

**Description:** Vue's two primitives for reactive state. `ref()` wraps any value (including primitives) in a reactive container. `reactive()` makes a plain object reactive in-place. The difference is not just stylistic — it reflects a real constraint of JavaScript's `Proxy` API: you cannot proxy a primitive directly.

**Visualizer Concept:**
A split-screen showing a `ref` on the left and a `reactive` object on the right. Both display their internal Proxy structure. When `.value` is assigned on the `ref`, the Proxy `set` trap fires and glows. When a property is mutated on `reactive`, the same trap fires on that property. A third panel shows the compiled template accessing `.value` automatically (template auto-unwrapping).

**Wow Moment:**
Seeing the `.value` wrapper explained not as a Vue quirk but as a necessary consequence of JavaScript's type system — you cannot observe a primitive re-assignment without a wrapper object for the Proxy to intercept. The box around the primitive is the answer to "why `.value`?"

---

#### 01.2 — Computed Properties
**Icon:** `🧮`
**Difficulty:** Beginner
**Steps:** 8

**Description:** `computed()` creates a reactive value derived from other reactive values. It is lazy (only re-evaluates when its dependencies change), cached (re-reading it before a dependency changes costs nothing), and tracked (anything that reads the computed property becomes its dependent).

**Visualizer Concept:**
A dependency graph animation. Three nodes: two `ref` inputs and one `computed` output. Arrows show the dependency links. When an input changes, the arrows animate (dependency invalidation), the computed node recalculates and glows, and then the downstream template node re-renders. A cache indicator shows "CACHED" when the computed is read without a change.

**Wow Moment:**
Seeing the caching behavior illustrated — the computed does not recalculate on every template re-render, only when its specific tracked inputs change. This is not how regular functions work, and visualizing it makes the performance advantage concrete.

---

#### 01.3 — `watch` and `watchEffect`
**Icon:** `👁`
**Difficulty:** Intermediate
**Steps:** 10

**Description:** Vue provides two watchers with different mental models. `watchEffect` immediately runs and automatically tracks what it reads (like computed, but for side effects). `watch` explicitly declares what to watch and gives you old/new value access. Choosing between them is a common point of confusion.

**Visualizer Concept:**
Side-by-side panels: `watchEffect` on the left auto-detects its dependencies during its first run (highlight which refs it reads). `watch` on the right shows the explicit source array. Both show the execution timeline — when does each fire relative to DOM updates? A toggle for `flush: 'post'` shows the timing difference.

**Wow Moment:**
Discovering that `watchEffect` is essentially a side-effect-producing `computed` — the tracking mechanism is identical. The difference is only in what you do with the re-run: compute a value (computed) vs trigger a side effect (watchEffect).

---

#### 01.4 — `readonly` and Defensive Reactivity
**Icon:** `🔒`
**Difficulty:** Beginner
**Steps:** 6

**Description:** `readonly()` wraps a reactive object in a Proxy that intercepts `set` and `deleteProperty` traps and throws a warning instead. It is the mechanism Vue uses to enforce that child components cannot mutate props. Understanding this makes the "props are read-only" rule feel like a natural consequence rather than an arbitrary restriction.

**Visualizer Concept:**
A parent component holding `reactive` state passes it to a child component via `readonly()`. The child attempts a mutation — the Proxy `set` trap fires, displays the Vue warning, and the attempt is blocked. A visual boundary shows "owner" vs "consumer" zones.

**Wow Moment:**
Props being read-only is not enforced by Vue convention or compiler magic — it is enforced by the same `Proxy` mechanism that powers all of reactivity. The rule is built into the data structure itself.

---

#### 01.5 — `toRefs` and Destructuring Reactive State
**Icon:** `🔗`
**Difficulty:** Intermediate
**Steps:** 8

**Description:** Destructuring a `reactive` object breaks reactivity — the destructured variable is just a primitive copy, not a Proxy-tracked reference. `toRefs()` converts each property of a reactive object into an individual `ref`, preserving the reactive link. This is why composables return `toRefs(state)`.

**Visualizer Concept:**
Three-column animation. Left: a `reactive` object with two properties. Middle: destructuring without `toRefs` — arrows from the object to the destructured variables are shown as broken (dashed red). Right: destructuring with `toRefs` — arrows remain live (solid cyan). Mutating the original object updates the live refs but not the broken variables.

**Wow Moment:**
Seeing the broken arrow — the moment it becomes visually obvious why destructuring kills reactivity. Then seeing `toRefs` "rebind" the connection. This resolves the most common "my reactive state stopped working" bug Vue beginners face.

---

#### 01.6 — Reactivity Pitfalls
**Icon:** `⚠️`
**Difficulty:** Intermediate
**Steps:** 10

**Description:** A practical catalogue of the most common ways developers accidentally break Vue reactivity: replacing a reactive object entirely, adding new properties without `reactive` (Vue 2 era — less relevant but contextually useful), using reactive state in a non-tracked context, losing reactivity when passing primitives to functions, and the `ref` in `reactive` auto-unwrapping behavior.

**Visualizer Concept:**
A "bug gallery" format — five scenarios, each showing the broken pattern and the fix. Each scenario has a "before" state (red glow indicating no reactivity) and an "after" state (cyan glow indicating live reactivity). The Proxy trap log panel shows what traps fire (or fail to fire) in each case.

**Wow Moment:**
Recognizing that every reactivity pitfall has the same root cause: the Proxy only intercepts operations on the object it wraps. Step outside the Proxy and you step outside reactivity. One mental model explains all the pitfalls at once.

---

#### 01.7 — Reactivity Under the Hood (Deep Dive)
**Icon:** `🔬`
**Difficulty:** Advanced
**Steps:** 12

**Description:** An optional deep-dive into how Vue 3's reactivity actually works: `track()`, `trigger()`, `ReactiveEffect`, the active effect stack, and the WeakMap-based dependency map. For developers who want to understand Vue's source rather than just use it.

**Visualizer Concept:**
A live dependency map visualization. A `WeakMap<target, Map<key, Set<effect>>>` data structure is shown as a nested diagram. As computed properties and watchers are created, their `ReactiveEffect` objects appear in the map. As refs are read and written, `track()` and `trigger()` calls animate on screen, showing exactly which effects are queued and flushed.

**Wow Moment:**
Vue's entire reactivity system is stored in a `WeakMap` that the developer never sees. Understanding this map — and why `WeakMap` was chosen (garbage-collection-friendly, no memory leaks when components unmount) — makes Vue's architecture feel elegant rather than mysterious.

---

### Section 02 — Component Basics

Building blocks of every Vue application. These topics cover how components are structured, how they communicate, and how they compose.

---

#### 02.1 — Single File Component (SFC) Structure
**Icon:** `📄`
**Difficulty:** Beginner
**Steps:** 7

**Description:** Vue's `.vue` file format (`<template>`, `<script setup>`, `<style>`) is a compile-time convention, not a runtime concept. The Vue compiler transforms the SFC into a plain JavaScript module before the browser sees it. Understanding what the compiler produces demystifies SFCs completely.

**Visualizer Concept:**
A three-panel animation. Left: the `.vue` source file with highlighted sections for template, script, and style. Right: the compiled JavaScript output — a `render` function, the `setup()` function, and the scoped CSS identifier. An animated "compile" step transforms left into right. Clicking a section in the source highlights the corresponding compiled output.

**Wow Moment:**
`<script setup>` is not a Vue runtime feature — it is syntactic sugar that the compiler transforms into a standard `setup()` function. The `.vue` file format itself does not exist at runtime. This reframes SFCs from "magic format" to "developer convenience."

---

#### 02.2 — Props and `defineProps`
**Icon:** `⬇️`
**Difficulty:** Beginner
**Steps:** 8

**Description:** Props are the mechanism for passing data from parent to child components. In `<script setup>`, `defineProps()` is a compiler macro (not a function call at runtime) that declares the component's accepted props. Props are read-only in the child — enforced by the `readonly` Proxy wrapper discussed in Section 01.

**Visualizer Concept:**
A parent-child tree diagram. The parent holds reactive state. A prop is shown as a labeled arrow flowing downward from parent to child. The child component's `defineProps` declaration is shown alongside the incoming prop value. Mutating the prop in the child triggers the readonly warning animation. Correct pattern: emit an event upward instead.

**Wow Moment:**
Props flow down as a reactive reference, not a copy. The child component "sees" the parent's reactive data through the prop — not a snapshot of it. Mutating a prop object's properties (not replacing the reference) does work but is an anti-pattern that the readonly wrapper warns about.

---

#### 02.3 — Emits and `defineEmits`
**Icon:** `⬆️`
**Difficulty:** Beginner
**Steps:** 7

**Description:** Components communicate upward by emitting events. `defineEmits()` declares what events a component can emit. The parent listens with `v-on` / `@`. This closes the data-flow loop: props down, emits up.

**Visualizer Concept:**
Continuing the parent-child tree from 02.2. A user interaction in the child triggers `emit('update:value', newVal)`. The event travels up the tree as an animated arrow. The parent's event listener catches it and updates its reactive state, which flows back down as a prop. The full props-down / emits-up cycle is visible in one diagram.

**Wow Moment:**
Seeing the full two-way data-flow cycle as a single closed loop. Props and emits are not two separate concepts — they are the two directions of a single communication channel between components.

---

#### 02.4 — Slots
**Icon:** `🔲`
**Difficulty:** Intermediate
**Steps:** 9

**Description:** Slots allow a parent component to inject content into a child component's template. Named slots allow multiple injection points. Scoped slots expose data from the child back to the parent's slot content — a powerful inversion-of-control pattern.

**Visualizer Concept:**
A "component shell" metaphor. The child component is shown as a box with labeled holes (default slot, named slots). The parent template is shown inserting content into each hole. Scoped slots are shown with a data arrow flowing from inside the child's box back up to the parent's slot content — visualizing the data flowing in the opposite direction of normal props.

**Wow Moment:**
Scoped slots reverse the data-flow direction. The child provides data to the parent's template fragment. This enables pattern like "renderless components" where the child provides all behavior/data but the parent controls all rendering.

---

#### 02.5 — Component Registration
**Icon:** `📋`
**Difficulty:** Beginner
**Steps:** 5

**Description:** Components must be registered before they can be used in templates. Global registration (via `app.component()`) makes a component available everywhere. Local registration (importing in `<script setup>`) is preferred — it enables tree-shaking and makes component dependencies explicit.

**Visualizer Concept:**
A side-by-side comparison of global vs local registration. The global path shows the component entering the app-wide registry (a shared pool). The local path shows the component imported directly into the parent's module graph. A bundle analysis visualization shows that locally-registered components only appear in the final bundle when they are actually used.

**Wow Moment:**
Global registration prevents tree-shaking. Every globally registered component is included in the bundle even if it is never used. Local registration is not just a style preference — it is a performance choice.

---

#### 02.6 — Template Refs
**Icon:** `🎯`
**Difficulty:** Intermediate
**Steps:** 7

**Description:** Template refs (`ref="myEl"` + `const myEl = ref(null)`) give direct access to DOM elements or child component instances after mounting. They are the Vue equivalent of `document.querySelector`, but properly integrated into the lifecycle — the ref is only populated after `onMounted`.

**Visualizer Concept:**
A timeline showing the component lifecycle. At creation time, the `ref` variable is `null` (shown grayed out). The DOM render phase runs. At `onMounted`, the ref "connects" to the DOM element — an animated wire connects the `ref` variable to the rendered element box. Accessing the ref before `onMounted` (a common mistake) shows it returning `null` with a warning.

**Wow Moment:**
The ref is null until the DOM exists — and the DOM does not exist until after `setup()` completes. This makes the lifecycle dependency concrete: you need `onMounted` not by convention, but because that is the earliest moment the DOM element physically exists.

---

#### 02.7 — `defineModel` (Vue 3.4+)
**Icon:** `🔄`
**Difficulty:** Intermediate
**Steps:** 7

**Description:** `defineModel()` is a newer compiler macro that simplifies the `v-model` pattern for custom components. It replaces the boilerplate of declaring a `modelValue` prop and an `update:modelValue` emit, making two-way binding in custom components ergonomic. Understanding it requires understanding props + emits first.

**Visualizer Concept:**
A before/after comparison. The "before" (Vue 3.3 and earlier) shows the full `defineProps` + `defineEmits` + computed boilerplate for a custom `v-model`. The "after" shows `defineModel()` compiling to the same thing. A "magic reveal" animation shows `defineModel` expanding into the boilerplate pattern, making it clear this is sugar, not a different mechanism.

**Wow Moment:**
`defineModel` produces identical runtime behavior to the manual pattern — the compiler generates exactly the same code. Understanding the manual pattern first means `defineModel` has no mystery.

---

### Section 03 — Template & Directives

Vue's template syntax bridges reactive state and the DOM. These topics cover every major directive and template feature.

---

#### 03.1 — `v-bind` — Dynamic Attributes
**Icon:** `🔗`
**Difficulty:** Beginner
**Steps:** 6

**Description:** `v-bind` (shorthand `:`) dynamically binds an attribute or prop to a reactive expression. The binding re-evaluates whenever its reactive dependencies change, updating the DOM attribute. `v-bind` with no argument (`v-bind="obj"`) binds all properties of an object as attributes.

**Visualizer Concept:**
A DOM node box with labeled attribute slots. A reactive `ref` is shown connected to one slot via an animated wire. When the ref changes, the wire "pulses" and the attribute updates in real time. The compiled output shows `v-bind:class="active"` becoming `{ class: active }` in the render function.

**Wow Moment:**
Every `v-bind` in a template becomes a reactive dependency. Vue does not poll attributes — the Proxy `get` trap records the dependency at render time, and the `set` trap schedules re-renders. The template is not re-evaluated line by line — only the specific bindings that read changed state are updated.

---

#### 03.2 — `v-on` — Event Handling
**Icon:** `🖱️`
**Difficulty:** Beginner
**Steps:** 6

**Description:** `v-on` (shorthand `@`) attaches event listeners to DOM elements or component emits. Event modifiers (`.stop`, `.prevent`, `.once`, `.self`) compose additional behavior declaratively. Inline handlers vs method handlers have different use cases.

**Visualizer Concept:**
A button element with event listener annotations. Clicking the button triggers an animated event bubble up the DOM tree. Modifiers are shown as filters on the event — `.stop` blocks propagation, `.prevent` cancels the default action. The compiled output maps `@click.stop="handler"` to `onClick: withModifiers(handler, ['stop'])`.

**Wow Moment:**
Event modifiers compile to HOF wrappers (`withModifiers`), not special DOM API calls. They are composable, stateless, and produce no side effects outside of modifying event behavior. The template syntax is shorthand for patterns you would write manually in vanilla JS.

---

#### 03.3 — `v-if`, `v-else-if`, `v-else`
**Icon:** `❓`
**Difficulty:** Beginner
**Steps:** 7

**Description:** Conditional rendering with `v-if` completely mounts and unmounts components or elements. The component goes through its full lifecycle (including `onMounted` and `onUnmounted`) each time. This is the critical distinction from `v-show`.

**Visualizer Concept:**
A lifecycle timeline visualization. A component with `v-if="show"` starts mounted. When `show` becomes `false`, `onBeforeUnmount` and `onUnmounted` fire — the component is destroyed and removed from the vDOM. When `show` becomes `true` again, `onBeforeMount` and `onMounted` fire — the component is created fresh. All internal reactive state is reset.

**Wow Moment:**
`v-if` is not a display toggle — it is a component lifecycle trigger. Every `v-if` transition destroys and recreates the component, wiping its internal state. This is not always what developers want, and seeing the lifecycle hooks fire on each toggle makes the behavior explicit.

---

#### 03.4 — `v-for` and the `:key` Attribute
**Icon:** `🔁`
**Difficulty:** Intermediate
**Steps:** 10

**Description:** `v-for` renders a list by iterating over an array or object. The `:key` attribute is not optional — it is how Vue's diffing algorithm identifies which items changed, added, or removed between renders. Using array index as key is a common mistake that causes subtle bugs.

**Visualizer Concept:**
A vDOM diffing animation. An array of 5 items renders as 5 vDOM nodes. The array is reordered. Without `:key` (or with index as key), the diff shows Vue patching every node (highlighted in orange). With stable string/number keys, the diff shows Vue recognizing which nodes moved and reusing their DOM instances (highlighted in green, with position-change animations). The DOM mutation count is shown for both scenarios.

**Wow Moment:**
Without `:key`, reordering a list causes Vue to patch every element in-place — destroying and recreating component state along the way. With a stable `:key`, Vue reuses existing DOM nodes and component instances. The key is not a hint — it is identity. The diff algorithm depends on it.

---

#### 03.5 — `v-model` — Two-Way Binding
**Icon:** `↔️`
**Difficulty:** Beginner
**Steps:** 8

**Description:** `v-model` is syntactic sugar for a `v-bind` + `v-on` pair. On native inputs, it binds to the appropriate property and event for the input type. On custom components, it binds to `modelValue` prop and `update:modelValue` emit. Modifiers (`.trim`, `.number`, `.lazy`) and multiple models (`v-model:title`) are also covered.

**Visualizer Concept:**
A two-panel visualization. Left: a text input with `v-model="name"`. Right: the equivalent `v-bind:value="name" @input="name = $event.target.value"`. An animated breakdown shows `v-model` "splitting" into its two halves. The reactive `name` ref sits in the center — updates from the input flow left-to-right, while the bound value flows right-to-left.

**Wow Moment:**
`v-model` has no special runtime mechanism. It is 100% compiler sugar that disappears at runtime, replaced by exactly the bind + event listener pair you see in the visualization. Knowing this makes `v-model` on custom components completely intuitive.

---

#### 03.6 — `v-show`
**Icon:** `👁️`
**Difficulty:** Beginner
**Steps:** 5

**Description:** `v-show` toggles an element's `display: none` CSS property without unmounting the component. Unlike `v-if`, the component stays mounted — its reactive state persists, its lifecycle hooks do not re-fire, and the DOM element always exists in the tree.

**Visualizer Concept:**
A side-by-side comparison with 03.3 (`v-if`). Both show a component being toggled. The `v-show` side shows the component staying mounted in the vDOM tree, with only `style.display` changing. No lifecycle hooks fire. Internal state (a counter) persists across toggles. The `v-if` side (for reference) shows the component unmounting and remounting with state reset.

**Wow Moment:**
The decision between `v-if` and `v-show` is about lifecycle cost vs initial render cost. `v-show` always renders — even when hidden. `v-if` tears down completely. Neither is "better" — the right choice depends on whether you need to preserve component state and how often the toggle happens.

---

#### 03.7 — Template Refs (Revisited: `useTemplateRef`)
**Icon:** `📌`
**Difficulty:** Intermediate
**Steps:** 6

**Description:** Vue 3.5 introduced `useTemplateRef()` as a more explicit, type-safe alternative to the `ref` + string-name pattern. This topic covers the newer API alongside the classic approach, and covers component refs (accessing child component's `expose`d API) vs element refs.

**Visualizer Concept:**
Builds directly on 02.6. Adds the `defineExpose()` pattern: a child component exposing a specific method or property. The parent holds a component ref and calls the exposed method. The visualization shows the "exposure boundary" — only what is in `defineExpose` is accessible to the parent. Everything else in `setup` is encapsulated.

**Wow Moment:**
`<script setup>` components are closed by default — no properties are accessible to parent refs unless explicitly `defineExpose`'d. This is the opposite of class-based components where everything is accessible. The encapsulation is intentional and strict.

---

### Section 04 — Composition API

The Composition API is Vue 3's defining feature. These topics cover the full mental model of `setup()`, composables, and dependency injection.

---

#### 04.1 — `setup()` and `<script setup>`
**Icon:** `⚙️`
**Difficulty:** Beginner
**Steps:** 8

**Description:** `setup()` is the entry point for the Composition API. It runs before the component instance is created, returns reactive state and methods that the template can access, and receives `props` and `ctx` (context) as arguments. `<script setup>` is the compiler-sugar form that makes everything declared at the top level automatically available to the template.

**Visualizer Concept:**
A component initialization timeline. `setup()` fires first — before `created`, before `beforeMount`. The return value of `setup()` is shown as the "template scope" — a labeled box of accessible names. `<script setup>` is shown "compiling" into the equivalent `setup()` function, with auto-exposure of top-level declarations.

**Wow Moment:**
`setup()` has no `this`. It is a plain function. The Composition API is fundamentally just function calls — no special context, no magic `this` binding. Every reactive primitive you use is a function you called, not a framework-managed property on `this`.

---

#### 04.2 — Composables
**Icon:** `🧩`
**Difficulty:** Intermediate
**Steps:** 10

**Description:** Composables are plain JavaScript functions that use Vue's reactivity APIs to encapsulate and reuse stateful logic. They are the Composition API's answer to mixins, but without the name collision and implicit-dependency problems. A composable's reactive state is scoped to the calling component instance.

**Visualizer Concept:**
A "composable unpacking" animation. A `useMouse()` composable is shown as a closed box. Inside: reactive refs, event listeners in `onMounted`, cleanup in `onUnmounted`. When a component calls `useMouse()`, the box "unpacks" into the component's reactive scope — refs link to the component's reactivity graph, lifecycle hooks register on the component's lifecycle. Two components calling the same composable get independent instances of the state.

**Wow Moment:**
A composable is not a shared singleton — it is a function that creates scoped reactive state. Each component that calls `useMouse()` gets its own `x` and `y` refs, its own event listeners, its own cleanup. This is the critical difference from mixins (which share state) and services (which are singletons).

---

#### 04.3 — `provide` and `inject`
**Icon:** `💉`
**Difficulty:** Intermediate
**Steps:** 9

**Description:** `provide` / `inject` enables a parent component to provide data to any descendant — skipping intermediate components entirely (prop drilling avoidance). The provider registers a key-value pair. Any descendant can inject by key. Providing a `readonly` ref is the recommended pattern to prevent descendants from mutating provided state.

**Visualizer Concept:**
A multi-level component tree. The root provides a value. Intermediate components are shown as "transparent" (they do not receive or pass the value). A deeply nested component injects the value — an animated connection jumps directly from root to descendant, bypassing all intermediaries. A second panel shows what happens when the injected value is a reactive ref — mutations in the descendant flow back up to the root (and why that is often bad, hence `readonly`).

**Wow Moment:**
`provide`/`inject` creates a dependency channel that ignores component tree depth. Any descendant, no matter how deeply nested, can access a provided value. The "injection" metaphor is precise — the data is injected into the descendant's scope from any ancestor, not passed through the tree.

---

#### 04.4 — Lifecycle Hooks in `setup()`
**Icon:** `⏱️`
**Difficulty:** Beginner
**Steps:** 10

**Description:** All lifecycle hooks available in Options API have Composition API equivalents registered via function calls in `setup()`. `onMounted`, `onUpdated`, `onUnmounted`, `onBeforeMount`, etc. Multiple hooks of the same type can be registered. Hooks registered in composables execute in registration order relative to hooks in the component.

**Visualizer Concept:**
A horizontal lifecycle timeline with labeled phases. As setup() code runs, hooks are "registered" — shown as pins being placed on the timeline at the appropriate phase markers. When the component mounts, the timeline animates forward — each phase fires its registered hooks in order. Multiple `onMounted` hooks from the component and a composable both fire, in registration order.

**Wow Moment:**
`setup()` itself is the replacement for `beforeCreate` and `created`. There are no `onBeforeCreate` or `onCreated` hooks in the Composition API — they would be redundant, since `setup()` already runs at that moment. Everything in `setup()` before the return is "created" phase code.

---

#### 04.5 — Async `setup()` and `<Suspense>`
**Icon:** `⏳`
**Difficulty:** Advanced
**Steps:** 8

**Description:** A `setup()` function can be `async`. An async component does not render until its `setup()` promise resolves. Vue's `<Suspense>` component catches these async setups and renders a fallback while they complete. This enables server-side data fetching patterns without callback-based workarounds.

**Visualizer Concept:**
A `<Suspense>` wrapper containing an async component. The component's `setup()` makes an async call. The visualization shows: (1) Suspense detects the pending promise, (2) fallback slot renders, (3) the async call resolves, (4) the component's actual slot renders, replacing the fallback. Error handling with the `<template #fallback>` and rejected promise scenario is also shown.

**Wow Moment:**
`async setup()` is not a trick — it is officially supported. Suspense is designed specifically to handle it. This pattern enables a completely different approach to data loading: fetch in setup, render when ready, no loading state flags in reactive state.

---

#### 04.6 — Composable Patterns (Advanced)
**Icon:** `🏗️`
**Difficulty:** Advanced
**Steps:** 8

**Description:** Advanced composable patterns: composables that accept refs as arguments (allowing reactive inputs), composables that return refs vs raw values (and when each is appropriate), composable composition (composables calling other composables), and the `unref` / `MaybeRef` pattern for building flexible composable APIs.

**Visualizer Concept:**
A composable "API contract" visualization. A `useScrollPosition(target)` composable is shown accepting either a raw element or a ref to an element. The `unref()` call is shown handling both cases. The resulting composable is shown working whether the target exists at call time or resolves later (e.g., a template ref populated after mount).

**Wow Moment:**
Using `unref()` makes a composable argument accept both plain values and refs transparently. This is the pattern Vue's own ecosystem (`@vueuse/core`) uses throughout. Writing composables this way makes them work in more contexts without branching code.

---

### Section 05 — Component Patterns

Advanced component design patterns for real-world Vue applications.

---

#### 05.1 — Async Components
**Icon:** `⏬`
**Difficulty:** Intermediate
**Steps:** 7

**Description:** `defineAsyncComponent()` wraps a dynamic import so Vue can lazy-load a component only when it is needed. The component is not included in the initial bundle. Loading state, error state, and timeout can be configured declaratively.

**Visualizer Concept:**
A bundle visualization. The app bundle is shown with a placeholder for the async component. When the component is first rendered, a network request appears (dynamic import). The loading state renders. The component code arrives and the bundle mentally "includes" it. Re-rendering the component uses the cached module — no second request.

**Wow Moment:**
Async components participate in the module system directly — they are a dynamic `import()` wrapped in Vue machinery. The lazy loading is not a Vue-specific abstraction; it is JavaScript module lazy loading that Vue makes ergonomic to use with loading/error states.

---

#### 05.2 — Dynamic Components (`<component :is>`)
**Icon:** `🔀`
**Difficulty:** Intermediate
**Steps:** 6

**Description:** `<component :is="ComponentRef">` renders a component dynamically based on a reactive variable. The rendered component changes when the variable changes. Combined with `<keep-alive>`, it powers tab-panel patterns with state preservation.

**Visualizer Concept:**
A tab-panel UI. Three tab buttons correspond to three components. Clicking a tab changes the `:is` binding. Without `<keep-alive>`: the active component is destroyed and recreated on each tab switch (lifecycle hooks animate). With `<keep-alive>`: the component is deactivated (`onDeactivated`) but kept in memory, and reactivated (`onActivated`) on return — state persists.

**Wow Moment:**
`<keep-alive>` adds two new lifecycle hooks (`onActivated`, `onDeactivated`) that fire in addition to the standard hooks. A kept-alive component is "paused," not destroyed. Its reactive state, DOM, and internal timers continue to exist — they just become invisible until reactivated.

---

#### 05.3 — `Teleport`
**Icon:** `🌀`
**Difficulty:** Intermediate
**Steps:** 7

**Description:** `<Teleport to="#target">` renders a component's template in a different DOM location while keeping it logically inside the component tree. Used for modals, toasts, tooltips — any UI that needs to escape its parent's CSS context (overflow, z-index, stacking context).

**Visualizer Concept:**
A split visualization: the logical component tree on the left, the rendered DOM tree on the right. A modal component is nested inside a deeply-styled container in the component tree. Without Teleport: the modal is constrained by the container's `overflow: hidden`. With Teleport: the component renders at `<body>` in the DOM tree, escaping the container — while remaining logically part of the component tree (props, events, inject still work).

**Wow Moment:**
Teleport separates logical position in the component tree from physical position in the DOM. The component still receives parent-provided data via `inject` and can still emit events to its parent — it is only the rendered HTML that moves. The component tree and the DOM tree are genuinely separate concepts in Vue.

---

#### 05.4 — `Suspense` (Deep Dive)
**Icon:** `🕰️`
**Difficulty:** Advanced
**Steps:** 8

**Description:** Revisiting `<Suspense>` in depth: nested Suspense boundaries, error boundaries with `onErrorCaptured`, combining Suspense with async components, and the experimental `suspensible` prop. Covers the full async rendering story in Vue 3.

**Visualizer Concept:**
A nested component tree with two `<Suspense>` boundaries. Inner and outer components resolve at different times. The visualization shows which fallback renders at each moment, how errors bubble to the nearest Suspense boundary, and how `onErrorCaptured` can intercept errors before they reach the boundary.

**Wow Moment:**
Suspense boundaries work like try/catch for the async component tree. Errors bubble up to the nearest Suspense or `onErrorCaptured` handler, creating a familiar error-boundary pattern. Async rendering in Vue is composable and hierarchical.

---

#### 05.5 — Renderless Components and the Headless Pattern
**Icon:** `🦾`
**Difficulty:** Advanced
**Steps:** 8

**Description:** A renderless component provides behavior and state via scoped slots while rendering no HTML of its own. This separates behavior from presentation — the consumer controls all rendering. The pattern enables maximum flexibility and is the foundation of headless UI libraries.

**Visualizer Concept:**
A `<MouseTracker>` renderless component. It provides `x` and `y` coordinates through a scoped slot. Multiple consumers use the same component with completely different rendered output (a coordinate display, a custom cursor, a heatmap). The same behavior powers different UIs — the behavior/presentation separation is visually explicit.

**Wow Moment:**
A component does not need to render anything to be useful. Behavior can be fully encapsulated in a component that delegates all rendering to its consumer via scoped slots. This is composable design at the component level.

---

### Section 06 — State Management

Patterns for managing state that lives outside and across components.

---

#### 06.1 — Pinia Store Fundamentals
**Icon:** `🍍`
**Difficulty:** Intermediate
**Steps:** 9

**Description:** Pinia is Vue 3's official state management library. A store is defined with `defineStore()` and contains `state`, `getters` (like computed), and `actions` (like methods). Unlike Vuex, Pinia has no mutations — state is directly mutable from actions. The store is a singleton accessible from any component.

**Visualizer Concept:**
A multi-component tree where three components all share a single Pinia store. The store is shown as a central node outside the tree. Reactive arrows connect the store's state to each component. When an action fires (from any component), the store's state updates and all connected components simultaneously re-render. The reactivity graph shows the store as a "super-ref" that any component can subscribe to.

**Wow Moment:**
A Pinia store is itself built on Vue's reactivity system — it is a `reactive()` object with computed getters and action methods, wrapped in a singleton accessor. Understanding this makes Pinia non-magical: it is the same Proxy-based reactivity you already understand, elevated to app-level scope.

---

#### 06.2 — `storeToRefs` and Reactive Destructuring
**Icon:** `🔓`
**Difficulty:** Intermediate
**Steps:** 7

**Description:** Destructuring a Pinia store loses reactivity for the same reason destructuring a `reactive()` object does. `storeToRefs()` converts each reactive state property and getter into an individual ref — exactly like `toRefs()` from Section 01. Actions must be destructured directly from the store (not via `storeToRefs`) because they are not reactive.

**Visualizer Concept:**
Extends the `toRefs` visualization from 01.5 to the store context. A Pinia store is shown as a reactive object. Destructuring without `storeToRefs` breaks the reactive links (dashed red arrows). With `storeToRefs`, the links remain live. A common mistake panel shows someone putting actions through `storeToRefs` — a warning notes that actions are functions, not reactive refs, and do not need wrapping.

**Wow Moment:**
`storeToRefs` works for the same reason `toRefs` works — because both produce refs that maintain a live link to the original reactive object. Pinia's store is just a reactive object with a special constructor. All the reactivity rules you learned in Section 01 apply here without modification.

---

#### 06.3 — Composable vs Store: Decision Framework
**Icon:** `⚖️`
**Difficulty:** Intermediate
**Steps:** 6

**Description:** Both composables and Pinia stores manage reactive state. The decision between them is about scope and sharing. A composable creates component-scoped state (each component calling it gets independent state). A store creates app-scoped state (all components share the same instance). A module-level composable (called outside a component) also creates a singleton — a poor man's store.

**Visualizer Concept:**
Three scenarios rendered side by side: (1) composable called inside component — each component gets its own state, (2) Pinia store — all components share one state, (3) composable called at module level — creates unintentional singleton with no cleanup. A decision tree guides the viewer: Is the state shared across components? → Store. Is the state per-component instance? → Composable. Should the state reset when the component unmounts? → Composable.

**Wow Moment:**
A composable called at the module level (outside `setup()`) becomes a singleton by JavaScript module rules — its reactive state persists for the app's lifetime, not the component's. This is not a Vue feature; it is JavaScript module scope. Understanding this explains why composables are powerful and why they must be called inside `setup()` for per-instance behavior.

---

#### 06.4 — Pinia Plugins and DevTools Integration
**Icon:** `🔌`
**Difficulty:** Advanced
**Steps:** 6

**Description:** Pinia's plugin system allows extending stores with additional properties or behaviors (logging, persistence, hydration). DevTools integration shows store state in Vue DevTools, enabling time-travel debugging. This topic covers the plugin API and how DevTools connects to Pinia's internal reactivity.

**Visualizer Concept:**
A Pinia store with a `localStorage` persistence plugin. The plugin intercepts state changes (via `$subscribe`), serializes them, and writes to `localStorage`. On app reload, the plugin reads from `localStorage` and hydrates the store. The DevTools connection is shown as a "mirror" of the store state that updates in real time.

**Wow Moment:**
Pinia plugins use `$subscribe` — which is itself built on Vue's `watch` API. The same dependency tracking that powers computed properties and watchers powers Pinia's plugin subscription system. There is one reactivity primitive, used everywhere.

---

### Section 07 — Vue Router

Client-side routing for single-page Vue applications.

---

#### 07.1 — Router Configuration and `<router-view>`
**Icon:** `🗺️`
**Difficulty:** Beginner
**Steps:** 7

**Description:** Vue Router maps URL paths to components. `createRouter()` accepts a route configuration array. `<router-view>` is the outlet where matched components render. Named routes, route metadata, and nested routes are all configured in the same route array.

**Visualizer Concept:**
A browser address bar paired with a component tree. As the URL changes, the visualizer shows the route-matching algorithm walking the route configuration array, finding the match, and rendering the component in the `<router-view>` outlet. Nested routes show child `<router-view>` outlets inside parent components.

**Wow Moment:**
Vue Router does not control the URL — the browser does. The router listens to the browser's `popstate` and `hashchange` events (or uses the History API for `history` mode). The router's job is purely mapping: URL → component. Framing it this way demystifies client-side routing completely.

---

#### 07.2 — Navigation Guards
**Icon:** `🛡️`
**Difficulty:** Intermediate
**Steps:** 9

**Description:** Navigation guards intercept route transitions and can redirect, abort, or modify the navigation. Global guards (`beforeEach`, `afterEach`), route-level guards (`beforeEnter`), and component-level guards (`onBeforeRouteLeave`, `onBeforeRouteUpdate`) are covered. The navigation lifecycle sequence is a key concept.

**Visualizer Concept:**
A navigation lifecycle timeline. A navigation event triggers a sequence of guard calls, shown as checkpoints on a pipeline. Each guard has a "pass" or "block" decision point. Failed guards redirect the pipeline. The full sequence — component leave guards → global before guards → route enter guards → component enter guards → navigation confirmed → global after hook — is shown step by step.

**Wow Moment:**
Navigation is not instant — it is a pipeline with multiple interception points. The component being navigated away from has a chance to cancel the navigation (unsaved changes guard). The component being navigated to can redirect before it mounts. Understanding the guard sequence makes auth flows, unsaved-changes prompts, and analytics hooks easy to place correctly.

---

#### 07.3 — Dynamic Routes and `useRoute`
**Icon:** `🔧`
**Difficulty:** Intermediate
**Steps:** 7

**Description:** Dynamic route segments (`:id`, `:slug`) capture variable parts of the URL. `useRoute()` returns the current reactive route object — params, query, hash, meta. Watching route params enables components to react to URL changes without unmounting (same component, different params).

**Visualizer Concept:**
A URL with a dynamic segment (`/users/:id`). Changing the `:id` segment shows the route object updating reactively — the `params.id` value changes. The component watches `route.params.id` and fetches new data. Without the watch, the component would not respond to param changes (because the component is not remounted — same route, different params).

**Wow Moment:**
When only route params change (e.g., navigating from `/users/1` to `/users/2`), the component is NOT remounted — it is reused. `onMounted` does not fire again. This is a performance optimization, but it means data fetching must use `watch` on `route.params`, not `onMounted`. Seeing the lifecycle not fire on param changes makes this requirement concrete.

---

#### 07.4 — `<RouterLink>` and Programmatic Navigation
**Icon:** `🔗`
**Difficulty:** Beginner
**Steps:** 6

**Description:** `<RouterLink>` renders an `<a>` tag that integrates with the router (no full page reload). `useRouter()` provides programmatic navigation (`router.push`, `router.replace`, `router.go`). Named routes, query params, and hash targets can all be expressed as route location objects.

**Visualizer Concept:**
A comparison of `<a href="/path">` vs `<RouterLink to="/path">`. The `<a>` click triggers a full browser navigation (page reload animation). The `<RouterLink>` click intercepts the click event, calls `router.push()`, the History API updates the URL without reload, and the `<router-view>` swaps components. Programmatic navigation via `useRouter()` follows the same path without the click.

**Wow Moment:**
`<RouterLink>` renders a real `<a>` tag — it is not a fake element. It attaches a click handler that calls `event.preventDefault()` and delegates to the router. Right-click → "Open in new tab" still works. Bookmarking still works. The router does not break HTML semantics.

---

#### 07.5 — Route Meta, Lazy Loading, and Advanced Patterns
**Icon:** `🚀`
**Difficulty:** Advanced
**Steps:** 8

**Description:** Route meta fields attach arbitrary data to routes (e.g., `requiresAuth: true`) accessible in navigation guards. Lazy-loaded routes use dynamic imports (identical to async components). Scroll behavior control, route transitions with `<Transition>`, and the `router.isReady()` SSR pattern are also covered.

**Visualizer Concept:**
An auth-protected route using `meta.requiresAuth`. The global `beforeEach` guard reads `to.meta.requiresAuth`, checks an auth store, and either allows or redirects to `/login`. The lazy loading animation shows the route component's chunk being fetched on first navigation — only routes that are visited are downloaded.

**Wow Moment:**
Route meta is not typed by default — but with TypeScript augmentation of the `RouteMeta` interface, it becomes fully typed across the entire app. Meta + navigation guards create a declarative access control system: define rules on the route, enforce them globally. The guard never inspects route paths — it reads data.

---

## 6. Ordered Syllabus

The following order is the **recommended learning path** for a JavaScript developer with no Vue experience. Topics build on each other; deviating significantly from this order risks encountering concepts before their prerequisites.

---

### Phase 1 — Foundation (Weeks 1–2)

**Goal:** Understand the reactivity system deeply before touching components.

| # | Section | Topic | Difficulty | Prerequisites |
|---|---|---|---|---|
| 1 | 01 | `ref` vs `reactive` | Beginner | JS Proxy knowledge helpful |
| 2 | 01 | Computed Properties | Beginner | Topic 1 |
| 3 | 01 | `watch` and `watchEffect` | Intermediate | Topics 1–2 |
| 4 | 01 | `readonly` and Defensive Reactivity | Beginner | Topic 1 |
| 5 | 01 | `toRefs` and Destructuring | Intermediate | Topics 1, 4 |
| 6 | 01 | Reactivity Pitfalls | Intermediate | Topics 1–5 |

**Phase 1 Exit Criteria:** Learner can explain how Vue tracks dependencies and why `.value` exists, without looking it up.

---

### Phase 2 — Components (Weeks 2–3)

**Goal:** Understand how Vue components are structured and communicate.

| # | Section | Topic | Difficulty | Prerequisites |
|---|---|---|---|---|
| 7 | 02 | SFC Structure | Beginner | Phase 1 |
| 8 | 02 | Props and `defineProps` | Beginner | Topics 4, 7 |
| 9 | 02 | Emits and `defineEmits` | Beginner | Topics 7–8 |
| 10 | 02 | Slots | Intermediate | Topics 7–9 |
| 11 | 02 | Component Registration | Beginner | Topic 7 |
| 12 | 02 | Template Refs | Intermediate | Topics 7, 4.4 |

**Phase 2 Exit Criteria:** Learner can build a multi-component feature with proper props, emits, and slot composition.

---

### Phase 3 — Templates (Week 3)

**Goal:** Master Vue's template syntax and directive semantics.

| # | Section | Topic | Difficulty | Prerequisites |
|---|---|---|---|---|
| 13 | 03 | `v-bind` | Beginner | Phase 1 |
| 14 | 03 | `v-on` | Beginner | Phase 2 |
| 15 | 03 | `v-if` / `v-else` | Beginner | Topics 13–14 |
| 16 | 03 | `v-for` and `:key` | Intermediate | Topics 13–15 |
| 17 | 03 | `v-model` | Beginner | Topics 8–9, 13–14 |
| 18 | 03 | `v-show` | Beginner | Topic 15 |

**Phase 3 Exit Criteria:** Learner can explain the difference between `v-if` and `v-show` in terms of lifecycle cost, and use `v-for` with proper `:key` values.

---

### Phase 4 — Composition API (Week 4)

**Goal:** Master `setup()`, composables, and dependency injection.

| # | Section | Topic | Difficulty | Prerequisites |
|---|---|---|---|---|
| 19 | 04 | `setup()` and `<script setup>` | Beginner | Phases 1–3 |
| 20 | 04 | Composables | Intermediate | Topics 1–6, 19 |
| 21 | 04 | `provide` and `inject` | Intermediate | Topics 8–9, 19 |
| 22 | 04 | Lifecycle Hooks in `setup()` | Beginner | Topic 19 |

**Phase 4 Exit Criteria:** Learner can extract reactive logic into a composable and use `provide/inject` to share state without prop drilling.

---

### Phase 5 — Advanced Patterns (Week 5)

**Goal:** Handle real-world component design challenges.

| # | Section | Topic | Difficulty | Prerequisites |
|---|---|---|---|---|
| 23 | 05 | Async Components | Intermediate | Phase 4 |
| 24 | 05 | Dynamic Components (`<component :is>`) | Intermediate | Phase 4 |
| 25 | 05 | Teleport | Intermediate | Phase 4 |
| 26 | 05 | Renderless Components | Advanced | Topics 10, 20 |

**Phase 5 Exit Criteria:** Learner can implement a modal using Teleport, a tab panel with `<keep-alive>`, and a headless input-validation component.

---

### Phase 6 — State and Routing (Week 6)

**Goal:** Architect app-level state and navigation.

| # | Section | Topic | Difficulty | Prerequisites |
|---|---|---|---|---|
| 27 | 06 | Pinia Store Fundamentals | Intermediate | Phase 4 |
| 28 | 06 | `storeToRefs` | Intermediate | Topics 5, 27 |
| 29 | 06 | Composable vs Store Decision | Intermediate | Topics 20, 27 |
| 30 | 07 | Router Configuration and `<router-view>` | Beginner | Phase 4 |
| 31 | 07 | Navigation Guards | Intermediate | Topics 27, 30 |
| 32 | 07 | Dynamic Routes and `useRoute` | Intermediate | Topics 3, 30 |
| 33 | 07 | `<RouterLink>` and Programmatic Navigation | Beginner | Topic 30 |

**Phase 6 Exit Criteria:** Learner can build a multi-page app with Pinia state, auth-protected routes, and proper reactive routing patterns.

---

### Phase 7 — Deep Dives (Optional, Week 7+)

**Goal:** Internals knowledge for debugging, performance, and advanced use cases.

| # | Section | Topic | Difficulty |
|---|---|---|---|
| 34 | 01 | Reactivity Under the Hood | Advanced |
| 35 | 02 | `defineModel` (Vue 3.4+) | Intermediate |
| 36 | 03 | `useTemplateRef` (Vue 3.5+) | Intermediate |
| 37 | 04 | Async `setup()` and `<Suspense>` | Advanced |
| 38 | 04 | Composable Patterns (Advanced) | Advanced |
| 39 | 05 | `Suspense` Deep Dive | Advanced |
| 40 | 06 | Pinia Plugins | Advanced |
| 41 | 07 | Route Meta and Advanced Patterns | Advanced |

---

## 7. Visualizer Design Notes Per Section

Design guidelines for implementing the interactive visualizer pages (`index.html`) for each section.

---

### Section 01 — Reactivity Fundamentals

**Primary Visual Metaphor:** The Proxy trap log

Every reactivity visualization should feature a **Proxy Trap Log** panel — a scrolling console showing `get(target, key)` and `set(target, key, value)` entries in real time as reactive state is accessed and mutated. This panel reinforces the core mental model: Vue reactivity is Proxy interception, not magic.

**Layout Pattern:** 3-column (50% state diagram, 25% trap log, 25% explanation)

**Animation Principles:**
- `get` traps → cyan pulse on the reading component
- `set` traps → pink pulse on the mutating assignment
- Dependency links → animated dashed cyan lines from ref → effect
- Reactivity loss → red dashed lines (broken link animation)

**Color Assignments:**
- Reactive refs → cyan (`#06b6d4`)
- Proxy / trap → purple (`#a855f7`)
- Computed effects → green (`#10b981`)
- Watchers → orange (`#f97316`)
- Broken reactivity → red (`#ef4444`)

**Key Interactive Elements:**
- "Mutate value" button that triggers the Proxy `set` trap
- "Read value" button that triggers the `get` trap and adds to the dependency map
- "Destroy ref" button (for pitfalls demo) that removes the Proxy

---

### Section 02 — Component Basics

**Primary Visual Metaphor:** The living component tree

The component tree should be a persistent element across all Section 02 visualizers — a vertical tree diagram with parent at top, children below. The tree reacts to changes: nodes glow when re-rendering, arrows pulse when data flows.

**Layout Pattern:** 2-column (60% tree diagram, 40% step explanation + code)

**Animation Principles:**
- Props flowing down → green arrows from parent to child
- Emits flowing up → pink arrows from child to parent
- Component re-render → brief glow on the component node
- Slot content → content "fills" a hole in the component node visualization

**Color Assignments:**
- Parent components → green (`#10b981`)
- Child components → cyan (`#06b6d4`)
- Props → green arrow with prop name label
- Emits → pink arrow with event name label
- Slots → purple dashed region within component node

**Key Interactive Elements:**
- Click a component node to inspect its reactive state
- "Fire event" button to trigger an emit and watch it propagate
- "Change prop" button to change parent state and watch it flow down

---

### Section 03 — Template & Directives

**Primary Visual Metaphor:** The compile pipeline

Every directive visualization should show three panels: **Template source** → **Compiled render function** → **DOM output**. This demystifies the "magic attribute" perception of directives.

**Layout Pattern:** 3-panel horizontal (33% each), or 2-panel with code + DOM output

**Animation Principles:**
- Template → render function → highlight corresponding code segments simultaneously
- DOM updates → animated highlight on changed nodes
- Directive evaluation → step-by-step annotation of the render function call
- vDOM diff → side-by-side old tree / new tree with diff highlighted in orange (patches) or green (unchanged)

**Color Assignments:**
- Template code → standard code colors
- Compiled render function → cyan for reactive expressions
- DOM elements → solid bordered boxes
- Virtual DOM nodes → dashed bordered boxes
- DOM patches (mutations) → orange (`#f97316`)
- Unchanged DOM nodes → gray

**Key Interactive Elements:**
- Edit reactive state → watch DOM update without page refresh
- "Show compiled output" toggle to reveal the render function
- For `v-for`: array manipulation buttons (add, remove, reorder) to trigger diff

---

### Section 04 — Composition API

**Primary Visual Metaphor:** The reactive scope graph

`setup()` creates a reactive scope. Visualize it as a bounded box containing refs, computed, watchers, and lifecycle hook registrations. Composables are sub-boxes that inject their reactive scope into the parent scope.

**Layout Pattern:** 2-column (50% scope graph, 50% code + timeline)

**Animation Principles:**
- Calling a composable → a new sub-box appears inside the setup scope
- Lifecycle hook registration → a pin appears on the timeline at the correct position
- `provide` → a value being placed in an "ancestor channel" that flows downward through the tree
- `inject` → a value being pulled from the ancestor channel into the child's scope

**Color Assignments:**
- `setup()` scope boundary → green border
- Composable scope → teal inner boxes
- Lifecycle hooks → timeline dots, colored by phase (cyan for mount, orange for update, red for unmount)
- `provide` channel → purple vertical arrow through tree
- `inject` target → purple dot in receiving component

**Key Interactive Elements:**
- Add lifecycle hooks in different orders and watch the timeline populate
- "Unmount component" button to trigger cleanup sequence
- For `provide/inject`: multi-level tree where clicking "inject" shows the value arriving from the ancestor

---

### Section 05 — Component Patterns

**Primary Visual Metaphor:** The component lifecycle diagram (extended)

Section 05 topics all involve components with non-standard lifecycle behavior. The lifecycle timeline from Section 04 is extended to include: `onActivated`, `onDeactivated` (keep-alive), the async resolution timeline (async components, Suspense), and the DOM vs. component tree split (Teleport).

**Layout Pattern:** Flexible — each topic warrants its own layout. Prefer 2-panel (visualization + explanation).

**Animation Principles:**
- `<keep-alive>`: component "freezes" (greyed but not removed) on deactivate, "thaws" on activate
- Async component: loading spinner in the Suspense fallback slot, then component "loads in"
- Teleport: two trees shown side by side — logical tree (component position) and DOM tree (rendered position) with an animated "warp" arrow connecting them
- Renderless: consumer and provider roles shown as separate colored zones

**Special Design Note — Teleport:**
Use a split-screen with a dashed boundary line down the center. Left: "Component Tree." Right: "DOM Tree." The Teleport'd component is in the left tree but rendered in the right tree. A curved arrow crosses the boundary. This visualization should make the component tree / DOM tree distinction permanently clear.

---

### Section 06 — State Management

**Primary Visual Metaphor:** The state graph (multi-component view)

The Pinia visualizer shows the store as a central hub with spokes connecting to multiple components. Mutations radiate outward from the hub to all connected components simultaneously.

**Layout Pattern:** Hub-and-spoke diagram (center: store, surrounding: components)

**Animation Principles:**
- Store mutation → ripple animation outward to all subscribed components
- `storeToRefs` → same broken/live link animation as Section 01.5
- Composable vs store: side-by-side scenarios showing independent vs shared state

**Color Assignments:**
- Pinia store → gold/yellow (`#eab308`) to match Pinia's brand color
- Store state properties → cyan refs
- Getters → green (computed analogy)
- Actions → orange (side effect analogy)

---

### Section 07 — Vue Router

**Primary Visual Metaphor:** The URL-to-component pipeline

Every routing visualization shows a browser address bar at the top, a route-matching pipeline in the middle, and a component tree at the bottom. Navigation events are traced through all three.

**Layout Pattern:** Vertical stack (address bar → pipeline → component output)

**Animation Principles:**
- URL change → highlighted active segment in the route config array
- Navigation guards → pipeline checkpoints with pass/block indicators
- Param change (no remount) → lifecycle timeline showing no `onMounted` re-fire, but `watch` callback firing
- `<RouterLink>` vs `<a>` → fork animation showing different outcomes (router navigation vs full reload)

**Color Assignments:**
- Current route → cyan highlight
- Matched route segment → green
- Blocked navigation → red
- Guard checkpoint → purple
- Route params → orange badges in the URL bar

**Special Design Note — Navigation Guards:**
Use a vertical pipeline metaphor (like a flowchart) rather than a timeline. Each guard is a checkpoint box. Pass = green arrow continues. Redirect = orange arrow curves to a different destination. Abort = red X. This makes the guard execution order a literal visual sequence.

---

## 8. MVP Scope (12 Topics)

The MVP delivers 12 fully built topics: `README.md` documentation + `index.html` interactive visualizer for each. The 12 were selected to cover the highest-value concepts for a learner with zero Vue experience, while delivering the most impactful "wow moments."

---

### MVP Selection Rationale

The 12 topics span the first 4 phases of the syllabus, ensuring a learner who completes the MVP has a working mental model of Vue's foundational concepts. Later sections (05–07) require the foundation these 12 provide.

---

### MVP Topic List

| Priority | Section | Topic | Wow Moment | Estimated Build Time |
|---|---|---|---|---|
| 1 | 01.1 | `ref` vs `reactive` | `.value` explained by JS Proxy constraints | 3 days |
| 2 | 01.2 | Computed Properties | Caching is not re-running on every read | 2 days |
| 3 | 01.3 | `watch` and `watchEffect` | `watchEffect` = side-effect computed | 2 days |
| 4 | 01.5 | `toRefs` and Destructuring | The broken arrow — why destructuring kills reactivity | 2 days |
| 5 | 01.6 | Reactivity Pitfalls | One root cause explains all pitfalls | 2 days |
| 6 | 02.1 | SFC Structure | The compiled output has no `.vue` files | 2 days |
| 7 | 02.2 | Props and `defineProps` | Props are reactive references, not copies | 2 days |
| 8 | 02.3 | Emits and `defineEmits` | Props down / emits up as a closed loop | 1 day |
| 9 | 03.4 | `v-for` and `:key` | Key = identity; without it, every node patches | 3 days |
| 10 | 03.3 | `v-if` vs `v-show` | `v-if` is a lifecycle event, not a display toggle | 2 days |
| 11 | 04.2 | Composables | Per-instance state vs singleton — the composable guarantee | 3 days |
| 12 | 06.1 | Pinia Store Fundamentals | A store is just a reactive singleton | 2 days |

**Total Estimated Build Time:** ~26 development days

---

### MVP Folder Structure

```
js-viz-2/
├── 03-vue-fundamentals/
│   ├── 01-reactivity/
│   │   ├── 01-ref-vs-reactive/
│   │   │   ├── index.html          ← Interactive visualizer
│   │   │   └── README.md           ← Documentation
│   │   ├── 02-computed/
│   │   │   ├── index.html
│   │   │   └── README.md
│   │   ├── 03-watch-watcheffect/
│   │   │   ├── index.html
│   │   │   └── README.md
│   │   ├── 05-torefs-destructuring/
│   │   │   ├── index.html
│   │   │   └── README.md
│   │   └── 06-reactivity-pitfalls/
│   │       ├── index.html
│   │       └── README.md
│   ├── 02-components/
│   │   ├── 01-sfc-structure/
│   │   │   ├── index.html
│   │   │   └── README.md
│   │   ├── 02-props-defineprops/
│   │   │   ├── index.html
│   │   │   └── README.md
│   │   └── 03-emits-defineemits/
│   │       ├── index.html
│   │       └── README.md
│   ├── 03-templates/
│   │   ├── 03-v-if-v-show/
│   │   │   ├── index.html
│   │   │   └── README.md
│   │   └── 04-v-for-key/
│   │       ├── index.html
│   │       └── README.md
│   ├── 04-composition-api/
│   │   └── 02-composables/
│   │       ├── index.html
│   │       └── README.md
│   └── 06-state/
│       └── 01-pinia-fundamentals/
│           ├── index.html
│           └── README.md
└── docs/
    └── vue/
        └── prd-syllabus.md         ← This document
```

---

### MVP Success Criteria

A learner who completes all 12 MVP topics should be able to:

1. Explain why `.value` is required on refs without consulting documentation
2. Write a reactive computed property and describe exactly when it will recalculate
3. Debug a "my reactive state stopped updating" bug using the reactivity pitfalls mental model
4. Read a Vue SFC and understand what the compiler produces
5. Build a parent-child component pair with props and emits
6. Explain the difference between `v-if` and `v-show` in terms of lifecycle, not just CSS
7. Use `v-for` with a stable `:key` and explain why index-as-key causes bugs
8. Extract component logic into a composable and explain why each component gets independent state
9. Set up a Pinia store and use `storeToRefs` to destructure state reactively

---

### Post-MVP Roadmap

**v1.1** (Next 8 topics)
- `watch` deep dive (flush timing, deep, immediate)
- `provide`/`inject`
- Lifecycle hooks timeline visualizer
- `v-model` and `v-bind`
- Slots and scoped slots
- Vue Router basics
- Navigation guards
- `v-for` with objects and ranges

**v1.2** (Advanced topics)
- Async components + Suspense
- Teleport
- `keep-alive`
- Renderless components
- Pinia advanced patterns
- Reactivity under the hood

**v2.0** (Platform features)
- Navigation index page (mirrors `js-viz-2` `index.html`)
- Search across topics
- Progress tracking (localStorage)
- Linked prerequisites ("You should understand X before this topic")
- Print-friendly documentation view

---

*Document prepared for Vue.js Visualizer platform — modeled after the `js-viz-2` Interactive JavaScript Learning Platform.*
*Last updated: 2026-03-19*
