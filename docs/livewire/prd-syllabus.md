# Livewire Visualizer — PRD & Syllabus

**Project:** Interactive Visual Learning Platform for Laravel Livewire
**Modeled After:** js-viz-2 (JavaScript Visualized)
**Document Version:** 1.0
**Date:** 2026-03-19
**Status:** Planning

---

## 1. Executive Summary

Livewire Visualizer is an interactive, browser-based learning platform that teaches Laravel Livewire through animated, step-by-step visualizations. It is a direct sibling to the JavaScript Visualized platform (js-viz-2), reusing its Terminal Neon design system, single-file HTML architecture, and step-through animation model — but applied to the PHP/server world of Livewire.

The platform's central premise is that Livewire's core magic — an invisible HTTP round-trip that syncs a PHP class with a browser DOM — is completely hidden from the developer during normal work. Making that round-trip visible, animated, and interactive is the platform's primary differentiator and its single most powerful teaching moment.

Every topic on the platform is delivered as a self-contained HTML file: no build tools, no framework, no login. Open in a browser, click Next, watch the concept come alive.

**Platform name:** Livewire Visualized
**Tagline:** *See the wire. Understand the magic.*

**Scope of this document:** Full product requirements, learning objectives, topic catalogue with visualizer concepts, ordered syllabus, design guidance, and an 8-topic MVP definition.

---

## 2. Target Audience

### Primary Persona: The Laravel Developer Learning Livewire

**Who they are:**
- Mid-level PHP/Laravel developer (1–4 years experience)
- Comfortable with Blade templates, Eloquent, controllers, and routes
- Has heard of Livewire, may have copy-pasted a tutorial, but does not yet have a mental model of *why* it works
- Finds the official Livewire docs comprehensive but abstract — lots of API surface, not enough "what is actually happening"
- May be intimidated by Vue/React and is hoping Livewire means they do not have to learn JavaScript deeply

**What they struggle with:**
- Understanding that a Livewire component is *two* things simultaneously: a PHP class and a Blade view
- Predicting when an HTTP request fires and what it costs
- Debugging why `wire:model` is not updating when they expect
- Understanding the lifecycle hooks and when to use them
- Knowing the boundary between PHP-side state and JavaScript-side state (Alpine.js `entangle`)
- Understanding events: when to emit, when to listen, how parent/child communicate

**What they want:**
- A clear mental model they can carry in their head
- Visual confirmation that their intuition is right (or wrong) before they write code
- Short, focused lessons — they do not want to read a book
- Something they can return to as a reference when debugging

### Secondary Persona: The Senior Laravel Developer Evaluating Livewire

- Evaluating Livewire for a team adoption decision
- Wants to understand the performance characteristics (round-trip cost, polling, lazy loading)
- Interested in the Alpine.js integration story
- Will use sections 04 and 05 most heavily

### Out of Scope

- Beginners to PHP or Laravel — this platform assumes Laravel fluency
- Livewire v2 (this platform targets **Livewire v3**)
- Backend developers with no HTML/CSS experience

---

## 3. Learning Objectives

By completing the full Livewire Visualized curriculum, a learner will be able to:

### Conceptual Understanding

1. **Explain the Livewire mental model** in plain language: a PHP class whose public properties are the source of truth, rendered into a Blade view, with every user interaction triggering an AJAX call that re-renders only the changed parts.

2. **Predict when HTTP requests fire** given a set of `wire:` directives — understanding that `wire:model` defers by default, `wire:model.live` fires on every keystroke, and `wire:click` fires immediately.

3. **Trace the full request lifecycle** from user gesture through browser → HTTP → Laravel router → Livewire kernel → component mount/hydrate → action execution → re-render → diff → DOM patch → browser update.

4. **Distinguish lifecycle hooks** — `mount()`, `hydrate()`, `dehydrate()`, `updating()`, `updated()` — and know when each fires and what data is available at each point.

5. **Explain component state persistence** across requests via the Livewire snapshot (JSON state embedded in the response) and understand what "hydration" means technically.

### Practical Skills

6. **Build a complete Livewire component** from scratch: class, Blade view, public properties, `wire:model`, `wire:click`, and a form with validation.

7. **Use computed properties** correctly — understanding they are cached per-request and not transmitted in the snapshot.

8. **Implement lazy loading** using `#[Lazy]` and understand its effect on initial page load.

9. **Configure polling** (`wire:poll`) with awareness of the network cost trade-offs.

10. **Handle file uploads** using Livewire's upload API and understand the temporary file lifecycle.

11. **Emit and listen to component events** to wire up parent/child communication without tight coupling.

12. **Integrate Alpine.js** with Livewire using `$wire` and `@entangle`, knowing which state lives on the PHP side vs the JavaScript side.

### Debugging & Mental Model

13. **Use the Livewire DevTools** extension and the browser Network tab to inspect round-trips.

14. **Debug wire:model issues** by checking snapshot state in the Livewire response payload.

15. **Identify when to use Livewire vs. a pure Alpine.js component** for a given UI interaction.

---

## 4. Platform Design Notes

### Livewire's Core Mental Model

Understanding Livewire requires holding a two-world model in mind simultaneously:

**The PHP World (Server):**
- A Livewire component is a PHP class that `extends Component`
- Public properties are the component's state — they are serialized to JSON and sent to the browser on every response
- Methods are actions — they are called by the browser via AJAX when triggered by `wire:` directives
- The component renders a Blade view and returns HTML

**The Browser World (Client):**
- Livewire's JavaScript runtime embeds a JSON "snapshot" of the component state in the DOM
- `wire:model` creates two-way binding: user input → snapshot update → next request payload
- `wire:click`, `wire:submit`, and other directives attach JavaScript listeners that fire AJAX requests
- When a response arrives, Livewire's morphing algorithm patches the DOM — it does not replace it wholesale

**The Invisible Bridge:**
Every interaction triggers this pipeline, completely silently in production:

```
Browser gesture (click / input / submit)
    → Livewire JS intercepts
    → Serializes current component state (snapshot) + action/payload
    → POST to /livewire/update
    → Laravel router → Livewire HTTP kernel
    → Component is "hydrated" from snapshot (PHP object reconstructed)
    → Action method is called with parameters
    → Component re-renders Blade view
    → New snapshot embedded in response
    → Response sent as JSON: { html, snapshot, effects }
    → Livewire JS receives response
    → Morphs the DOM (only changed nodes updated)
    → Updates component snapshot in DOM
    → Browser reflects new state
```

This entire pipeline completes in 50–300ms on a local network, making it feel instantaneous. The learner has never seen it. **Showing it is the platform's #1 wow moment.**

### What Makes Livewire Uniquely Visualizable

| Concept | Why It's Hard Normally | Visualization Opportunity |
|---|---|---|
| HTTP round-trip | Completely invisible — felt only as a UI update | Animate the full pipeline as a packet traveling browser → server → browser |
| State snapshot | Hidden in a `wire:snapshot` DOM attribute | Show the JSON snapshot updating in real-time next to the component |
| Hydration | A PHP object being reconstructed from JSON — never visible | Show the PHP class "coming alive" from the JSON blob |
| wire:model debounce | Input fires requests invisibly on a delay | Show a countdown timer before the request fires |
| DOM morphing | DOM updates happen, but you can't see the diff | Highlight only the changed DOM nodes in green/red |
| Lifecycle hooks | Called in sequence but no logging by default | Show a timeline of hook calls with the active hook highlighted |
| Component events | Cross-component — hard to trace | Show events as signals traveling between component boxes |

### Design Principles (Inherited from js-viz-2)

1. **Single HTML files** — each topic is one self-contained file, no build step, open in browser and go
2. **Terminal Neon design system** — dark background (`#0d1117`), monospace font (Fira Code), semantic neon colors
3. **Step-through model** — learner controls the pace with Next/Prev buttons; Auto-play available
4. **Show the code alongside the visualization** — the code panel and the animation panel are always co-visible
5. **Explain every step** — each step has a text explanation below the visualization, never just a moving graphic
6. **Alpine.js for interactivity** — no Vue, no React, no build tools; Tailwind CSS via CDN
7. **Infinite loop** where the concept is cyclical — component lifecycle topics loop back to the beginning

### Color Semantic Extension for Livewire

The js-viz-2 platform uses execution-semantic colors. For Livewire, we extend this with a server/client axis:

| Color | Hex | Semantic | Livewire Usage |
|---|---|---|---|
| `active` cyan | `#06b6d4` | Currently executing | PHP method executing, active hook |
| `external` purple | `#a855f7` | External / browser | Browser-side events, Alpine.js, DOM |
| `priority` pink | `#ec4899` | High priority / PHP | PHP class, server-side render, validation |
| `ready` green | `#10b981` | Ready / success | Successful response, DOM patched, state synced |
| `delayed` orange | `#f97316` | Delayed / in-flight | HTTP request in-flight, polling timer |
| `system` cyan-bright | `#22d3ee` | System mechanism | Livewire runtime, morphing algorithm |
| `danger` red | `#ef4444` | Errors / failed | Validation errors, failed requests |

---

## 5. Topic Catalogue

Topics are grouped into five sections. Each entry includes: icon, title, description, difficulty (Beginner / Intermediate / Advanced), step count, visualizer concept, and the wow moment.

---

### Section 01 — Component Basics

> The foundation. Every other concept builds on understanding what a Livewire component actually is.

---

#### 01-01 Component Anatomy

**Icon:** 🧬
**Title:** Component Anatomy
**Description:** A Livewire component is two files that behave as one: a PHP class defining state and actions, and a Blade view rendering that state. This topic dissects both files side by side and maps every piece of one to its counterpart in the other.
**Difficulty:** Beginner
**Steps:** 7

**Visualizer Concept:**
Split-screen layout. Left panel: the PHP class with public properties and methods. Right panel: the Blade view with `wire:` directives. As the learner steps through, lines on each side illuminate and an animated connector arrow shows the relationship between them. Example: `$name` in the PHP class lights up, a line connects to `wire:model="name"` in the Blade view.

Below the split screen, a third panel shows the rendered DOM output, updating as the learner advances through the component's structure.

**Wow Moment:**
The moment the learner sees that `public $name = ''` in PHP directly controls the HTML input value — no JavaScript written, no controller, no route. The arrow connecting the property to the directive makes it viscerally clear.

---

#### 01-02 The mount() Lifecycle Method

**Icon:** 🚀
**Title:** The mount() Method
**Description:** `mount()` is called once when a Livewire component is first loaded — never again. It is the place to initialize state from route parameters, database queries, or parent-passed attributes. This topic covers when mount() fires vs. when it doesn't, and what happens to data passed into it.
**Difficulty:** Beginner
**Steps:** 6

**Visualizer Concept:**
A timeline bar at the top of the panel. The learner sees a page load event trigger, then watches an animated "call" travel into the PHP class box, hitting `mount($userId)` which lights up. The public properties panel on the right shows values going from `null → initialized` as mount() runs. A "snapshot" JSON box appears below showing the serialized state that will be sent to the browser.

On a second interaction (a button click), the timeline replays from a different point — showing that `mount()` is NOT called again, only `hydrate()` is. This is a crucial distinction that the visualizer makes concrete.

**Wow Moment:**
Seeing the same timeline play twice — once with `mount()` firing, once without — makes the "only once" rule unforgettable.

---

#### 01-03 The Render Cycle

**Icon:** 🔄
**Title:** The Render Cycle
**Description:** Every action causes the component to re-render its Blade view and return a fresh HTML string. But Livewire doesn't replace the entire DOM — it morphs only the changed nodes. This topic shows what re-render means and what DOM morphing looks like.
**Difficulty:** Beginner
**Steps:** 8

**Visualizer Concept:**
Three-panel layout:
1. **Code panel** — the component class and Blade view
2. **Render panel** — shows the PHP `render()` method calling `view()`, the Blade compiling to HTML, the HTML string passing back
3. **DOM panel** — shows the live DOM; when a re-render arrives, changed nodes flash green (added/modified) or red (removed), unchanged nodes remain dim

The learner clicks a button to trigger an action, then watches the entire cycle animate: action fires → PHP runs → Blade renders → HTML diff computed → DOM patches applied.

**Wow Moment:**
The DOM morphing step, where 95% of the DOM stays unchanged and only the single `<span>` with the counter value flashes green. This destroys the misconception that Livewire "refreshes the page."

---

#### 01-04 Public Properties

**Icon:** 📦
**Title:** Public Properties — Component State
**Description:** Public properties in a Livewire class are the single source of truth for component state. They are serialized into JSON, sent to the browser, and reconstructed on every request. This topic covers property types, initial values, and critically — what can and cannot be a public property.
**Difficulty:** Beginner
**Steps:** 7

**Visualizer Concept:**
A PHP class panel with several public properties of different types (string, int, array, bool, Model). Next to each property, an animated "encode" arrow shows the property being serialized into a JSON snapshot box. When a request fires, the reverse animation shows JSON being decoded back into the PHP property — "hydration."

A second demo shows an Eloquent Model as a property — the visualizer shows that Livewire doesn't serialize the whole model, it serializes the class name + ID, then queries the database on hydration. The database icon lights up during the hydration step.

**Wow Moment:**
Seeing the Eloquent Model hydration step hit the database on EVERY request. This teaches the performance implication: keep models out of public properties if you don't want per-request queries, or use computed properties instead.

---

#### 01-05 wire:model — Two-Way Binding

**Icon:** 🔗
**Title:** wire:model — Two-Way Binding
**description:** `wire:model` is the core directive that binds an HTML input to a Livewire public property. Changes flow both ways: user input updates the property, property changes update the input. This topic covers the default debounced behavior, `wire:model.live`, `wire:model.blur`, and `wire:model.lazy`.
**Difficulty:** Beginner
**Steps:** 9

**Visualizer Concept:**
An animated bi-directional data flow diagram. Left side: HTML `<input>` with `wire:model="search"`. Right side: PHP class with `public $search = ''`.

**Down-path animation** (user types): keystroke → debounce countdown timer visualization → request fires → PHP property updated → re-render → response → DOM updated.

**Up-path animation** (programmatic update): `$this->search = 'hello'` in PHP → response → DOM input value updated.

Three mode buttons let the learner switch between `wire:model` (debounced), `wire:model.live` (immediate), and `wire:model.blur` (on focus loss) and watch the debounce timer change behavior accordingly.

**Wow Moment:**
The debounce timer visualization. Typing quickly shows the timer resetting with each keystroke, and the request only fires when the user pauses. This explains why fast typers sometimes see their input "snap back" — the requests were still in-flight.

---

#### 01-06 The Snapshot — What Lives in the DOM

**Icon:** 📸
**Title:** The Snapshot — Livewire's Memory
**Description:** Livewire is stateless on the server. Between requests, the component's state lives in the browser — encoded as JSON in a `wire:snapshot` attribute in the DOM. This topic pulls back the curtain on that mechanism.
**Difficulty:** Intermediate
**Steps:** 6

**Visualizer Concept:**
A DOM inspector panel showing a Livewire component's HTML. The learner clicks "Inspect Snapshot" and the `wire:snapshot` attribute expands to show the JSON payload. The JSON is annotated:
- `data` — the public properties
- `memo` — component class name, ID, children
- `checksum` — tamper detection

The learner can edit a public property value in the "live JSON" panel and click "Send Request" to watch the modified snapshot become the new state. This shows how Livewire reconstructs state from the browser's copy.

**Wow Moment:**
Editing the JSON directly and watching the UI update confirms a mental model that few developers ever form: the browser holds the state, not the server.

---

### Section 02 — User Interactions

> How the browser communicates user intent to PHP, and how PHP responds.

---

#### 02-01 wire:click — Calling Actions

**Icon:** 👆
**Title:** wire:click — Calling PHP Methods
**Description:** `wire:click` attaches a JavaScript listener to an element. When clicked, Livewire serializes the current state, packages the method name and any arguments, and fires an AJAX request. The method runs on the server, the component re-renders, and the response patches the DOM.
**Difficulty:** Beginner
**Steps:** 8

**Visualizer Concept:**
The hero visualization for this topic is the full round-trip pipeline — the same diagram that anchors the entire platform's Section 03. Here it is introduced in simplified form:

```
[Button Click]
    → Livewire JS captures event
    → Packages: { snapshot, action: "increment", params: [] }
    → POST /livewire/update ─────────► [Laravel]
                                            → Route → Kernel
                                            → Hydrate component
                                            → Call increment()
                                            → Re-render view
                                            ◄── JSON response ──
    → Livewire JS receives response
    → Morphs DOM
    → Updates snapshot
```

Each step lights up in sequence as the learner advances. The request payload and response payload are shown in side panels as real JSON.

**Wow Moment:**
Seeing the full round-trip complete for a simple counter increment. The learner realizes "I just made a network request by clicking a button — and I never wrote any JavaScript."

---

#### 02-02 wire:submit — Form Handling

**Icon:** 📝
**Title:** wire:submit — Form Handling
**Description:** `wire:submit` intercepts HTML form submission, preventing the default browser behavior and instead routing the form action through Livewire's AJAX pipeline. This topic covers wiring up a form, reading `$this->form` data in the action method, and the prevent modifier.
**Difficulty:** Beginner
**Steps:** 7

**Visualizer Concept:**
A form panel on the left with multiple inputs and a submit button, all annotated with `wire:model` and `wire:submit`. The learner fills in the form fields and watches the snapshot JSON on the right update in real-time as they type (using `wire:model.live` in the demo).

When Submit is clicked, the animation shows all form field values packaged into the request payload, the PHP action receiving `$this->all()` data, and a success state rendering.

**Wow Moment:**
Watching all the form field values appear in the JSON payload simultaneously at submit time — a clear picture of how Livewire batches the entire form state in one request.

---

#### 02-03 Actions with Parameters

**Icon:** 🎯
**Title:** Actions with Parameters
**Description:** Livewire action methods can receive parameters passed directly from the template: `wire:click="deleteItem({{ $item->id }})"`. Parameters are serialized as part of the request. This topic covers parameter passing, type hinting, and how Livewire resolves model parameters via route-model-style binding.
**Difficulty:** Intermediate
**Steps:** 6

**Visualizer Concept:**
A list of items, each with a "Delete" button using `wire:click="delete({{ $item->id }})"`. The learner clicks a delete button and watches the animated pipeline show the specific item ID captured from the template, serialized into the request payload `{ action: "delete", params: [42] }`, and received by the PHP method `public function delete(int $id)`.

A second demo shows model binding: `wire:click="edit($todo)"` where `$todo` is an Eloquent model — showing how Livewire only sends the model's class and key, not the full model.

**Wow Moment:**
The model binding visualization — seeing that clicking Edit on a Todo only sends `{ class: "App\\Models\\Todo", key: 5 }` in the payload, not the entire model row. Clean and efficient.

---

#### 02-04 Validation

**Icon:** ✅
**Title:** Validation — Rules, Messages, Real-Time
**Description:** Livewire integrates with Laravel's validation system. Define `$rules` or use `#[Validate]` attributes on properties, call `$this->validate()` in an action, and validation errors are automatically available in the Blade view via `@error`. This topic covers batch validation, per-field real-time validation, and `wire:model.blur` for UX-friendly validation timing.
**Difficulty:** Intermediate
**Steps:** 8

**Visualizer Concept:**
A registration form with multiple fields. Three modes, selectable by the learner:

1. **Batch validate on submit** — errors appear only after the form is submitted
2. **Real-time validate with wire:model.live** — errors appear on every keystroke
3. **Blur validate with wire:model.blur** — errors appear when focus leaves a field

For each mode, the animation shows exactly when the HTTP request fires, what the validation error payload looks like in the response, and how Livewire makes errors available to `@error('field')` in the Blade template.

**Wow Moment:**
Watching the validation error object in the response payload and then seeing Livewire automatically route each error to the correct `@error` directive in the template — without writing any JavaScript error-display logic.

---

#### 02-05 Flash Messages

**Icon:** ⚡
**Title:** Flash Messages & Session
**Description:** After a successful action (save, delete, etc.), Livewire components commonly use Laravel's session flash to show a temporary success or error message. Because Livewire operates via AJAX, standard redirect-and-flash patterns need slight adaptation.
**Difficulty:** Intermediate
**Steps:** 5

**Visualizer Concept:**
Two panels side by side: PHP action panel and Browser DOM panel. The learner watches `session()->flash('message', 'Saved!')` set in the PHP action, the re-render including the flash variable in the Blade view, the DOM update showing the alert component appear, and a CSS transition fading it out after 3 seconds.

A comparison animation shows the traditional redirect-flash pattern (which doesn't work with Livewire AJAX) vs. the Livewire-friendly inline flash approach.

**Wow Moment:**
The side-by-side comparison: traditional flash requires a page redirect (which breaks AJAX), but Livewire flash just re-renders the component with the session data available. One mental model correction, clearly visualized.

---

#### 02-06 wire:loading — UI Feedback During Requests

**Icon:** ⏳
**Title:** wire:loading — In-Flight UI
**Description:** `wire:loading` and `wire:loading.remove` allow the developer to show or hide elements while a Livewire request is in-flight. This creates native-feeling loading states without writing custom JavaScript. This topic covers the loading directive, targeting specific actions, and disabling inputs during load.
**Difficulty:** Beginner
**Steps:** 6

**Visualizer Concept:**
A form with a submit button. The learner can set a simulated server delay (0ms, 500ms, 1500ms) with a slider. When the form is submitted, the animation shows:
- `wire:loading` spinner appearing on the button
- `wire:loading.attr="disabled"` disabling the form inputs
- The in-flight request packet traveling to the server (at the set delay speed)
- The response arriving and the loading states disappearing

The animation makes the timing of loading state onset and teardown explicit.

**Wow Moment:**
Dragging the delay slider to 1500ms and watching the UI remain frozen/disabled and the spinner spin for the full 1.5 seconds — making the user experience implication of server latency immediately tangible.

---

### Section 03 — The Livewire Lifecycle

> The complete lifecycle is the framework's skeleton. Understanding it unlocks debugging, optimization, and advanced patterns.

---

#### 03-01 The Full Request Lifecycle

**Icon:** 🔁
**Title:** The Full Request Lifecycle
**Description:** Every Livewire interaction follows the same pipeline, from the moment the user clicks to the moment the DOM is updated. This is the master diagram for the entire platform — the most important visualization in the curriculum.
**Difficulty:** Intermediate
**Steps:** 12

**Visualizer Concept:**
The **Hero Panel** of the platform. Full-width layout with an animated pipeline diagram:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           BROWSER                                           │
│  ┌──────────────────┐                          ┌──────────────────────────┐ │
│  │   User Gesture   │                          │     DOM Morphing         │ │
│  │  (click/input)   │                          │  (only changed nodes)    │ │
│  └────────┬─────────┘                          └──────────────────────────┘ │
│           │  Livewire JS intercepts                         ▲               │
│           ▼                                                 │               │
│  ┌──────────────────────────────┐              ┌────────────┴─────────────┐ │
│  │  Serialize: snapshot + action│              │  Livewire JS parses      │ │
│  │  { data, memo, fingerprint } │              │  response: effects, html  │ │
│  └────────────────┬─────────────┘              └────────────▲─────────────┘ │
└───────────────────┼─────────────────────────────────────────┼───────────────┘
                    │ POST /livewire/update                    │ JSON response
                    ▼                                         │
┌─────────────────────────────────────────────────────────────┼───────────────┐
│                           SERVER (PHP)                       │               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌┴─────────────┐ │
│  │  Router  │→ │ Livewire │→ │ Hydrate  │→ │  Action  │→ │  Re-render   │ │
│  │          │  │  Kernel  │  │Component │  │  Method  │  │  Blade View  │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

Each box in the pipeline lights up in sequence as the learner steps through. Real JSON payload values are shown in side panels — the request body and the response body.

An "X-Ray Mode" toggle shows the full HTTP headers (including `X-Livewire: true`, content type, CSRF token) for developers who want the network-level detail.

**Wow Moment:**
The moment of seeing a complete, annotated HTTP round-trip for a simple button click — with real JSON payloads — for the first time. This is the visualization that will be shared and screenshot most often.

---

#### 03-02 Hydrate & Dehydrate

**Icon:** 💧
**Title:** Hydrate & Dehydrate — State Across Requests
**Description:** Because the server is stateless, Livewire must reconstruct ("hydrate") the PHP component object from the JSON snapshot on every request, and serialize ("dehydrate") it back to JSON on every response. Understanding this cycle explains public property constraints, performance characteristics, and the `hydrate()`/`dehydrate()` lifecycle hooks.
**Difficulty:** Intermediate
**Steps:** 8

**Visualizer Concept:**
Two animated sequences shown side by side, triggered by the learner:

**Dehydrate sequence** (end of request):
- PHP Component object (with property values) → "squeeze" animation → JSON snapshot object
- JSON fields annotated: `data` (public props), `memo` (class, id), `checksum`

**Hydrate sequence** (start of next request):
- JSON snapshot → "expand" animation → PHP Component object
- Property values restored
- `hydrate()` hook fires (with timing marker on a timeline bar)
- Database query fires if an Eloquent model property needs re-fetching

**Wow Moment:**
The dehydrate→hydrate cycle playing as a continuous loop — the animation communicates that this happens on EVERY single interaction, making the stateless nature of Livewire's server side viscerally clear.

---

#### 03-03 Lifecycle Hooks — Updating & Updated

**Icon:** ⚙️
**Title:** Lifecycle Hooks — Updating & Updated
**Description:** The `updating($property, $value)` and `updated($property, $value)` hooks fire before and after a public property changes. They enable reactive side effects: recomputing derived state, triggering validation, resetting pagination, or any other property-change side effect. Named variants (`updatingSearch()`, `updatedSearch()`) scope to specific properties.
**Difficulty:** Intermediate
**Steps:** 7

**Visualizer Concept:**
A timeline visualization at the top showing the full hook firing sequence for a single `wire:model.live` interaction:

```
[Input event] → [Request arrives] → updating($name) → [Property set] → updated($name) → [Re-render]
```

Each hook fires in sequence on the timeline. The learner can click any hook to see:
- What `$this->name` equals at that moment (before vs. after)
- What `$value` contains
- What side effects the learner can trigger safely at that point

A code editor panel lets the learner write a `updatedSearch()` hook and watch it execute in the visualizer, resetting a `$page` property to 1 whenever search changes.

**Wow Moment:**
Seeing `updating()` fire before the property is set (showing the old value) and `updated()` fire after (showing the new value) — a concrete demonstration of "before" vs. "after" that resolves a common source of confusion.

---

#### 03-04 The Full Lifecycle Diagram

**Icon:** 🗺️
**Title:** Complete Lifecycle Reference
**Description:** A consolidated, interactive reference showing every lifecycle hook in order: `mount()` → `hydrate()` → `boot()` → `updating()` → `updated()` → `rendering()` → `rendered()` → `dehydrate()`. When each fires, what data is available, and common use cases for each.
**Difficulty:** Intermediate
**Steps:** 10

**Visualizer Concept:**
A vertical timeline spanning the full page height. Each hook is a node on the timeline, color-coded by phase:
- Blue nodes: Initial load hooks (mount, boot)
- Purple nodes: Hydration hooks (hydrate)
- Cyan nodes: Property update hooks (updating, updated)
- Green nodes: Render hooks (rendering, rendered)
- Pink nodes: Dehydration hooks (dehydrate)

The learner can click "Initial Load" or "Subsequent Request" to see which nodes are skipped or included for each scenario. Clicking any node expands a detail card with: when it fires, parameters available, return value (if any), common use case, code example.

**Wow Moment:**
Clicking "Initial Load" and seeing `mount()` and `hydrate()` both fire — then switching to "Subsequent Request" and watching `mount()` grey out while `hydrate()` lights up alone. This single interaction disambiguates the most common Livewire lifecycle confusion.

---

#### 03-05 Component Nesting — Parent/Child Requests

**Icon:** 🌲
**Title:** Nested Components — Independent Lifecycles
**Description:** Livewire components can be nested. Each child is an independent component with its own lifecycle, snapshot, and request cycle. This topic covers how parent and child components render independently, how passing data from parent to child works, and what happens when a parent re-renders.
**Difficulty:** Advanced
**Steps:** 7

**Visualizer Concept:**
A DOM tree panel showing a parent component containing two child components. Each component has a colored border and a separate "snapshot badge" showing its state.

When the learner triggers an action on the parent, the animation shows only the parent's request firing — the children maintain their own snapshots. When the parent passes a new prop to a child via `:user="$user"`, the child's `hydrate()` hook fires with the new data.

A "Full Page Re-render" button shows the contrast: if the entire Livewire layout re-renders, all components hydrate in sequence.

**Wow Moment:**
Triggering a parent action and watching the child components' DOM sections stay completely un-morphed — their state is isolated. This corrects the assumption that a parent action "refreshes" the children.

---

### Section 04 — Advanced Patterns

> Patterns that scale Livewire components beyond simple CRUD.

---

#### 04-01 Computed Properties

**Icon:** 🧮
**Title:** Computed Properties — Cached Per Request
**Description:** Computed properties (`#[Computed]`) are PHP attributes that turn a method into a lazily-evaluated, per-request-cached property. Unlike public properties, computed values are not stored in the snapshot — they are recalculated fresh each request. This makes them ideal for database queries derived from public properties.
**Difficulty:** Intermediate
**Steps:** 7

**Visualizer Concept:**
A side-by-side comparison: "Public Property approach" vs. "Computed Property approach."

**Public Property:**
- Property value serialized into snapshot → sent in every response
- On next request: value comes from snapshot (stale, or expensive to keep fresh)

**Computed Property:**
- Method annotated with `#[Computed]`
- NOT in snapshot (snapshot panel shows it absent)
- First access in a request: method runs (database icon lights up)
- Second access in same request: cached (no database icon, instant)
- Next request: cache cleared, runs fresh

The learner can toggle a "Call twice in same request" option and watch the cache kick in on the second call.

**Wow Moment:**
Seeing the computed property absent from the JSON snapshot while a public property of similar data is present — the performance implication is immediate: no serialization overhead, no stale data risk.

---

#### 04-02 Lazy Loading

**Icon:** 🦥
**Title:** Lazy Loading — Deferred Component Boot
**Description:** The `#[Lazy]` attribute defers a component's full render until after the page has loaded, showing a placeholder first. This dramatically improves initial page load time for heavy components. This topic covers the two-request pattern that lazy loading creates and how to customize the placeholder.
**Difficulty:** Intermediate
**Steps:** 6

**Visualizer Concept:**
A simulated browser with a page loading. On initial load:
- The lazy component renders its placeholder immediately (shown as a grey skeleton)
- Page load completes
- A second HTTP request fires automatically for the lazy component
- The full component renders and replaces the skeleton

A "Without Lazy" comparison shows the initial page load blocking on the heavy component.

A "Network Speed" slider lets the learner simulate slow connections and see the placeholder holding steady while the real content loads.

**Wow Moment:**
Setting the network speed to "Slow 3G" and watching the placeholder give the user something to look at while the heavy component loads in the background — the UX benefit is immediately visible.

---

#### 04-03 Polling

**Icon:** 🔃
**Title:** wire:poll — Automatic Refresh
**Description:** `wire:poll` causes a component to automatically re-render on a timer — every 2 seconds by default, customizable with `wire:poll.5s`. Each poll fires a full Livewire request cycle. This topic covers polling configuration, starting/stopping polling conditionally, and the performance cost.
**Difficulty:** Intermediate
**Steps:** 6

**Visualizer Concept:**
A live "server status" dashboard component with `wire:poll.3s`. The animation shows:
- A countdown timer in the corner ticking down 3...2...1
- At zero: a request fires (the animated round-trip pipeline, abbreviated)
- The component re-renders with fresh data
- Timer resets

A "Network Cost Counter" panel shows the accumulated number of requests and bytes transferred over 30 seconds, making the cost of polling concrete.

Toggle buttons let the learner switch between `wire:poll.1s`, `wire:poll.5s`, and `wire:poll.30s` and watch the cost counter change.

**Wow Moment:**
The network cost counter climbing visibly as polling runs. Watching 60 requests accumulate over a minute for a 1-second poll interval — a clear argument for choosing poll intervals deliberately.

---

#### 04-04 File Uploads

**Icon:** 📁
**Title:** File Uploads — The Temporary File Lifecycle
**Description:** Livewire has built-in file upload handling via `WithFileUploads`. Files are uploaded to a temporary directory immediately when selected, before form submission. The `$file` public property holds a `TemporaryUploadedFile` object. On form save, the developer moves the file to permanent storage. This topic covers the full lifecycle.
**Difficulty:** Intermediate
**Steps:** 8

**Visualizer Concept:**
A multi-stage pipeline, visually distinct from the standard round-trip because file upload uses a separate upload endpoint:

**Stage 1 — File Selected (immediate upload):**
```
User selects file → Livewire JS → POST /livewire/upload-file → Server saves to /tmp → Returns temp path
```

**Stage 2 — Form Submit (permanent storage):**
```
User clicks Save → Standard round-trip → PHP action → $file->store('uploads') → File moves to permanent storage
```

The learner can see both stages animated. The temporary file is shown as a yellow dot in `/storage/livewire-tmp/`, and the permanent file is shown as a green dot in `/storage/uploads/` after the save action.

**Wow Moment:**
Discovering that the file uploads BEFORE the form is submitted — it's already on the server the moment the user picks it. Form submission just triggers the "move to permanent storage" step. This explains why uploads can feel instant even for large files.

---

#### 04-05 Component Events (Dispatch & Listen)

**Icon:** 📡
**Title:** Component Events — Dispatch & Listen
**Description:** Livewire components communicate through events. A component dispatches an event with `$this->dispatch('eventName', payload)`. Other components listen with `#[On('eventName')]` on a method. This enables decoupled parent/child and sibling communication without tight coupling.
**Difficulty:** Advanced
**Steps:** 8

**Visualizer Concept:**
A DOM tree showing three components: a parent `OrdersTable`, and two siblings `FilterBar` and `OrderStatusBadge`. The learner clicks a filter in `FilterBar`, which dispatches `filter-changed`. Animated "signal" particles travel from `FilterBar` outward. `OrdersTable` (which listens) lights up as its listener method fires. `OrderStatusBadge` (which does not listen) remains unchanged.

A second demo shows dispatching to a parent specifically with `$this->dispatch('saved')->to(ParentComponent::class)` — the signal particle travels upward in the tree only.

A "Timeline" panel at the bottom shows all dispatch and listen events in chronological order.

**Wow Moment:**
The "signal particle" traveling through the component tree and only triggering the matching listener. The visual makes event targeting and scoping intuitive in a way that prose never achieves.

---

#### 04-06 JavaScript Interop — $wire

**Icon:** 🔌
**Title:** $wire — JavaScript ↔ PHP Bridge
**Description:** Livewire exposes a `$wire` object to JavaScript that represents the PHP component. From JavaScript, `$wire.propertyName` reads and writes public properties, and `$wire.methodName()` calls PHP methods. This is Livewire's escape hatch for custom JavaScript that needs to interact with component state.
**Difficulty:** Advanced
**Steps:** 7

**Visualizer Concept:**
A two-column layout: "JavaScript World" (browser, dark purple) and "PHP World" (server, dark pink). The `$wire` object is shown as a bridge connecting them.

The learner can trigger different operations from the JavaScript side:
- `$wire.name` (read a property) → animated read from the snapshot
- `$wire.name = 'updated'` (write a property) → animated write to snapshot → triggers request
- `$wire.save()` (call a method) → animated request to server → PHP method runs → response

A "No Round-Trip" callout for property reads from JavaScript — they read from the local snapshot without a network request. A "Round-Trip Required" callout for method calls.

**Wow Moment:**
Discovering that reading a Livewire property from JavaScript is instant (no network call) — it reads from the in-DOM snapshot. Only method calls and explicit property sets trigger network requests.

---

### Section 05 — Livewire + Alpine.js

> Alpine.js and Livewire are designed to work together. Alpine handles ephemeral UI state; Livewire handles durable server state.

---

#### 05-01 The Division of Responsibility

**Icon:** ⚖️
**Title:** Alpine vs. Livewire — Who Owns What?
**Description:** Livewire and Alpine.js serve complementary roles. Livewire manages durable state that must be persisted, validated, or touch the database. Alpine.js manages ephemeral UI state: dropdowns open/closed, tab selection, tooltip visibility — things that don't need to go to the server. This topic draws the boundary clearly.
**Difficulty:** Intermediate
**Steps:** 6

**Visualizer Concept:**
A Venn diagram / two-world layout. Left side: "Alpine World" (purple) with examples — modal open/closed, accordion expanded, tooltip visible, animation in progress. Right side: "Livewire World" (pink) — form data, database records, validation state, user preferences.

The overlap zone shows `@entangle` — state that starts in one world and is synchronized to the other.

A "Decision Tree" animation: the learner is presented with a UI requirement and clicks through a decision tree that routes the requirement to Alpine or Livewire based on: Does it need to survive a page refresh? Does it need database access? Does it need server-side validation?

**Wow Moment:**
The Decision Tree arriving at "Alpine" for "modal open/closed" — making it concrete that adding a modal trigger does NOT need a Livewire round-trip if you're already using Alpine.

---

#### 05-02 @entangle — Shared State

**Icon:** 🔮
**Title:** @entangle — Bridging PHP and Alpine State
**Description:** `@entangle('property')` creates a live two-way sync between an Alpine.js `x-data` variable and a Livewire public property. When the Alpine variable changes, the Livewire property updates (and a request fires). When the Livewire property changes from the server, the Alpine variable updates. `.live` vs. the default deferred mode follows the same pattern as `wire:model`.
**Difficulty:** Advanced
**Steps:** 8

**Visualizer Concept:**
Three panels: "Alpine State" | "Entangle Bridge" | "Livewire Snapshot."

The learner can trigger changes from either side:
- Click a button in Alpine that changes an `x-data` variable → watch the bridge light up → watch the snapshot update → watch the request fire (if `.live`) or queue for the next interaction (if deferred)
- Trigger a Livewire action that changes the PHP property → watch the response arrive → bridge lights up → Alpine variable updates

The difference between `@entangle('property')` (deferred) and `@entangle('property').live` (immediate) is shown with two side-by-side timelines.

**Wow Moment:**
Seeing a single variable simultaneously represented in the Alpine `x-data` object, the `@entangle` bridge, AND the Livewire JSON snapshot — and watching all three update in sync when any one of them changes. The "one source of truth" principle made visible.

---

#### 05-03 Hybrid Interaction Patterns

**Icon:** 🎭
**Title:** Hybrid Patterns — Best of Both Worlds
**Description:** Real-world Livewire + Alpine applications use both tools for what each does best. This topic covers three patterns: (1) Alpine-powered optimistic UI that updates instantly while a Livewire request is in-flight, (2) Alpine-driven animations triggered on Livewire events, and (3) Alpine modals that submit via Livewire forms.
**Difficulty:** Advanced
**Steps:** 9

**Visualizer Concept:**
Three mini-demos, each selectable:

**Demo 1 — Optimistic UI:**
User clicks Like. Alpine immediately shows the liked state (no wait). In the background, a Livewire request persists the like to the database. If the request fails, Alpine rolls back. The animation shows the Alpine state, the in-flight request, and the reconciliation step.

**Demo 2 — Livewire Event → Alpine Animation:**
A Livewire component dispatches a `notificationReceived` event. Alpine listens via `$wire.on('notificationReceived', ...)` and triggers a slide-in animation. The event dispatch and animation trigger are shown as a pipeline.

**Demo 3 — Alpine Modal + Livewire Form:**
An Alpine-controlled modal (`x-show`) contains a Livewire form. The user opens the modal (purely Alpine, no network call), fills the form (Livewire `wire:model`), submits (Livewire action fires), success response closes the modal (Livewire dispatches event, Alpine listens).

**Wow Moment:**
Demo 1 — the optimistic UI showing the liked state instantly with no loading spinner, while the network request happens silently. The contrast with a standard Livewire approach (spinner while waiting) is side-by-side in the animation.

---

#### 05-04 $wire.on — Listening to Livewire Events from Alpine

**Icon:** 📻
**Title:** $wire.on — Alpine Listening to PHP
**Description:** Alpine.js can listen to Livewire events dispatched from PHP using `$wire.on('eventName', callback)`. This creates a clean one-way channel: PHP decides when something meaningful happens, Alpine reacts with pure UI behavior. Common use cases: clearing a form after save, triggering a confetti animation on completion, closing a modal on success.
**Difficulty:** Advanced
**Steps:** 6

**Visualizer Concept:**
A PHP component panel on the left dispatching `$this->dispatch('formSaved')` after a successful save. The event travels as an animated signal to the browser. An Alpine component on the right has `$wire.on('formSaved', () => { this.showConfetti = true })` — the callback fires and a confetti animation triggers.

A "No Livewire Round-Trip for the Reaction" callout: the Alpine callback fires client-side only — no additional server round-trip to trigger the UI reaction.

**Wow Moment:**
The entire sequence: PHP action → dispatch event → browser receives event in response payload → Alpine callback fires → UI animation plays — all from writing one line of PHP (`$this->dispatch(...)`) and one line of Alpine JavaScript (`$wire.on(...)`).

---

## 6. Ordered Syllabus

The recommended learning path for a developer new to Livewire. Prerequisites and rationale for ordering are noted.

### Module 1 — Foundation (Week 1)

These four topics build the core mental model. They must be completed in order.

| Order | Topic | Prerequisite | Why First |
|---|---|---|---|
| 1 | 01-01 Component Anatomy | Laravel Blade fluency | Establishes the two-world model — everything else refers to it |
| 2 | 01-04 Public Properties | 01-01 | Properties are the mechanism behind all data binding |
| 3 | 01-05 wire:model | 01-04 | Two-way binding is the most-used Livewire feature |
| 4 | 02-01 wire:click | 01-05 | Actions are the second most-used feature; teaches the round-trip |

**Capstone exercise:** Build a counter component (increment/decrement/reset) with a live-updating display.

### Module 2 — Forms (Week 1-2)

| Order | Topic | Prerequisite | Why Here |
|---|---|---|---|
| 5 | 02-02 wire:submit | 02-01 | Natural progression from clicks to forms |
| 6 | 02-04 Validation | 02-02 | Validation is required for any real form |
| 7 | 02-03 Actions with Parameters | 02-01 | Needed for item-level actions (edit, delete) in lists |
| 8 | 02-06 wire:loading | 02-01 | UX polish — learners will want this immediately |

**Capstone exercise:** Build a contact form with validation, error display, and a loading state on the submit button.

### Module 3 — Lifecycle (Week 2)

| Order | Topic | Prerequisite | Why Here |
|---|---|---|---|
| 9 | 01-02 mount() | 01-01 | Initialization is needed for data-driven components |
| 10 | 03-01 Full Request Lifecycle | All Module 1+2 | The master diagram — now the learner can appreciate it |
| 11 | 03-02 Hydrate & Dehydrate | 03-01 | Explains the statelessness implied by 03-01 |
| 12 | 03-03 Updating & Updated Hooks | 03-02 | Reactive side effects — builds on hydration model |
| 13 | 03-04 Full Lifecycle Reference | 03-03 | Consolidates and maps all hooks |

**Capstone exercise:** Build a search component with `updatedSearch()` resetting pagination, `mount()` reading a URL parameter, and a loading state.

### Module 4 — Advanced Patterns (Week 3)

| Order | Topic | Prerequisite | Why Here |
|---|---|---|---|
| 14 | 04-01 Computed Properties | 03-02 | Requires snapshot understanding to appreciate |
| 15 | 01-06 The Snapshot | 03-02 | Deepens the hydration model with raw JSON inspection |
| 16 | 01-03 Render Cycle | 03-01 | DOM morphing — best understood after the full lifecycle |
| 17 | 04-02 Lazy Loading | 04-01 | Performance pattern — builds on computed props concept |
| 18 | 04-03 Polling | 03-01 | Network cost is meaningful after understanding round-trips |
| 19 | 04-05 Events | 03-05 | Events require nested component understanding |
| 20 | 03-05 Nested Components | 03-04 | Prerequisite for events |

**Capstone exercise:** Build a paginated data table with search, lazy-loaded stats sidebar, and a delete action that emits an event to a toast notification component.

### Module 5 — File Uploads & JavaScript (Week 3-4)

| Order | Topic | Prerequisite | Why Here |
|---|---|---|---|
| 21 | 04-04 File Uploads | 02-02 | Requires form fluency |
| 22 | 04-06 $wire | All Module 1-4 | JS interop requires full Livewire mental model |
| 23 | 02-05 Flash Messages | 02-02 | Polish pattern, usable after forms are mastered |

### Module 6 — Livewire + Alpine (Week 4)

| Order | Topic | Prerequisite | Why Last |
|---|---|---|---|
| 24 | 05-01 Division of Responsibility | All Module 1-5 | Requires knowing both tools to draw the boundary |
| 25 | 05-02 @entangle | 05-01 | The bridge between two mental models |
| 26 | 05-04 $wire.on | 04-05, 05-01 | Combines events + Alpine |
| 27 | 05-03 Hybrid Patterns | All Module 5-6 | Capstone integration pattern |

**Final Capstone:** Build a full CRUD dashboard: list view (lazy loaded), inline edit with validation, file upload in a modal (Alpine-controlled, Livewire-powered), real-time search with debounce, toast notifications via events, and an Alpine-animated success state.

---

## 7. Visualizer Design Notes

### The Round-Trip Panel — Platform Hero

The animated round-trip pipeline is the most important visualization on the platform. It appears in simplified form in Section 01 (wire:click) and in full detail in Section 03 (Full Request Lifecycle). All other visualizations reference it as the shared mental model.

**Layout:** Full-width, two-row diagram. Top row: Browser world (dark purple background). Bottom row: Server world (dark pink/red background). A connection line in the middle is the HTTP channel.

**Animation model:** Each stage in the pipeline is a box. When the learner clicks Next, one box at a time activates (glows, animates), with the connecting arrow between boxes animating as a traveling packet.

**Payload sidebars:** When the HTTP request stage activates, a sidebar shows the real JSON request body. When the response stage activates, the sidebar shows the real JSON response body (HTML snippet, new snapshot, effects array). These are real Livewire payloads from a working application, not mock data.

**Stages to animate:**

```
REQUEST PATH (left to right, browser → server):
  [User Gesture] → [Livewire JS Intercepts] → [Serialize Snapshot + Action]
      → [HTTP POST /livewire/update] → [Laravel Router]
      → [Livewire Kernel] → [Hydrate Component from Snapshot]
      → [Run Action Method] → [Re-render Blade View]

RESPONSE PATH (right to left, server → browser):
  [Build Response: html + snapshot + effects]
      → [HTTP 200 JSON Response] → [Livewire JS Receives]
      → [Parse Effects] → [Morph DOM] → [Update In-DOM Snapshot]
      → [UI Reflects New State]
```

### Visualizer Architecture (Inherited from js-viz-2)

Each topic is a single HTML file with:
- **Alpine.js** (CDN) for all interactivity
- **Tailwind CSS** (CDN) for styling
- **Fira Code** (Google Fonts) for monospace text
- **No build step** — open in browser directly
- **No external data** — all demo state is local

**File structure:**
```
livewire-visualized/
├── index.html                    (topic catalog / navigation)
├── 01-component-basics/
│   ├── 01-component-anatomy.html
│   ├── 02-mount.html
│   ├── 03-render-cycle.html
│   ├── 04-public-properties.html
│   ├── 05-wire-model.html
│   └── 06-snapshot.html
├── 02-user-interactions/
│   ├── 01-wire-click.html
│   ├── 02-wire-submit.html
│   ├── 03-action-parameters.html
│   ├── 04-validation.html
│   ├── 05-flash-messages.html
│   └── 06-wire-loading.html
├── 03-lifecycle/
│   ├── 01-full-request-lifecycle.html
│   ├── 02-hydrate-dehydrate.html
│   ├── 03-updating-updated.html
│   ├── 04-lifecycle-reference.html
│   └── 05-nested-components.html
├── 04-advanced-patterns/
│   ├── 01-computed-properties.html
│   ├── 02-lazy-loading.html
│   ├── 03-polling.html
│   ├── 04-file-uploads.html
│   ├── 05-component-events.html
│   └── 06-wire-js-interop.html
└── 05-livewire-alpine/
    ├── 01-division-of-responsibility.html
    ├── 02-entangle.html
    ├── 03-hybrid-patterns.html
    └── 04-wire-on.html
```

### Layout System

The js-viz-2 Tier system applies here:

| Tier | Height | Use Case |
|---|---|---|
| `h-tier-1` | `280px` | Code panel, explanation panel |
| `h-tier-2` | `360px` | Standard visualization panels |
| `h-tier-3` | `480px` | Complex multi-stage diagrams |
| `h-full-viz` | Full viewport minus header | Hero visualizations (round-trip panel) |

**Standard layout for most topics:**
```
┌─────────────────────────────────────────────────────────────────┐
│                     Topic Header                                │
│                  (title + step counter)                         │
├─────────────────┬───────────────────────────────────────────────┤
│   Code Panel    │         Visualization Panel                   │
│  (PHP + Blade)  │     (animated concept diagram)               │
│    col-span-2   │           col-span-3                         │
├─────────────────┴───────────────────────────────────────────────┤
│                     Explanation Panel                           │
│              (text description of current step)                │
├─────────────────────────────────────────────────────────────────┤
│              Next → | ← Prev | Auto Play | Reset               │
└─────────────────────────────────────────────────────────────────┘
```

**Hero layout for 03-01 Full Request Lifecycle:**
```
┌─────────────────────────────────────────────────────────────────┐
│              Full-Width Pipeline Diagram                        │
│         [Browser Row] ←───────────────→ [Server Row]           │
│              (spans full viewport width)                        │
├──────────────────────────────┬──────────────────────────────────┤
│      Request Payload JSON    │      Response Payload JSON       │
│         (side panel)         │          (side panel)            │
├─────────────────────────────────────────────────────────────────┤
│                     Explanation Panel                           │
├─────────────────────────────────────────────────────────────────┤
│              Next → | ← Prev | Auto Play | Reset               │
└─────────────────────────────────────────────────────────────────┘
```

### Color Application in Livewire Context

| Element | Color | Rationale |
|---|---|---|
| Browser / client-side | `external` purple | "External" from PHP's perspective |
| PHP class / server | `priority` pink | Server is the authoritative source |
| HTTP request (in-flight) | `delayed` orange | In transit, not yet resolved |
| HTTP response (arrived) | `ready` green | Ready for DOM application |
| DOM / Blade output | `active` cyan | Currently executing in the browser |
| Livewire runtime / morphing | `system` bright-cyan | System mechanism, not user code |
| Validation errors | `danger` red | Errors always red |
| Snapshot JSON | `active` cyan with dim background | It's "active" component state |
| Alpine.js elements | `external` purple-dim | Alpine is client-world, similar to Web APIs in JS viz |

---

## 8. MVP Scope — 8 Topics

The MVP delivers the core mental model and proves the platform concept. It is selected to give a learner the minimum viable understanding to build real Livewire components and understand what they are building.

### MVP Topic Selection Rationale

The MVP covers the "invariant core" — the topics that every Livewire developer needs and that together form a complete, self-consistent mental model. Each topic in the MVP is a prerequisite for multiple other topics.

### MVP Topics (in build order)

| # | Topic | Section | Why MVP |
|---|---|---|---|
| 1 | **01-01 Component Anatomy** | Component Basics | The foundational mental model. Required for every other topic. |
| 2 | **01-04 Public Properties** | Component Basics | Properties are the state mechanism. Required for wire:model, validation, computed props. |
| 3 | **01-05 wire:model** | Component Basics | The most-used Livewire feature. Demonstrates the round-trip implicitly. |
| 4 | **02-01 wire:click** | User Interactions | Actions are the second pillar of Livewire. First explicit round-trip visualization. |
| 5 | **03-01 Full Request Lifecycle** | Lifecycle | The hero visualization. Unlocks understanding of everything advanced. |
| 6 | **03-02 Hydrate & Dehydrate** | Lifecycle | Explains statelessness. Required to understand why properties behave as they do. |
| 7 | **02-04 Validation** | User Interactions | Required for any real-world form — and the most common "why isn't this working" topic. |
| 8 | **04-01 Computed Properties** | Advanced Patterns | The most important performance pattern. Demonstrates snapshot absence = no serialization. |

### MVP Success Criteria

A learner who completes all 8 MVP topics can:
- [x] Explain what a Livewire component is and draw its two-world structure
- [x] Build a working form with wire:model, wire:click, and validation
- [x] Trace a full round-trip for a button click, naming every stage
- [x] Explain why public properties have serialization constraints
- [x] Choose computed properties over public properties for derived data
- [x] Debug a wire:model issue by inspecting the snapshot in DevTools

### MVP Build Order and Estimated Effort

| # | Topic | Estimated Dev Time | Dependencies |
|---|---|---|---|
| 1 | Component Anatomy | 3 days | None — build design system here |
| 2 | Public Properties | 2 days | Design system from #1 |
| 3 | wire:model | 3 days | Public properties, debounce timer animation |
| 4 | wire:click | 3 days | Introduces round-trip pipeline (simplified) |
| 5 | Full Request Lifecycle | 4 days | Full round-trip pipeline — hero animation |
| 6 | Hydrate & Dehydrate | 2 days | Round-trip pipeline component reuse |
| 7 | Validation | 2 days | Form + error payload animation |
| 8 | Computed Properties | 2 days | Snapshot comparison animation |

**Total MVP estimated effort:** ~21 developer days (approximately 4 weeks solo, 2 weeks with a partner)

### MVP Definition of Done

- [ ] All 8 HTML files open in Chrome/Firefox/Safari with no build step
- [ ] Each topic has a minimum of 6 steps with text explanations
- [ ] Auto-play mode works on all 8 topics
- [ ] The round-trip pipeline animation is reusable (Alpine component or HTML partial)
- [ ] All 8 topics use the Terminal Neon design system consistently
- [ ] A navigation index page (`index.html`) links to all 8 topics
- [ ] Each topic is self-contained — no shared JS files required to run it

### Post-MVP Priority Order

After MVP, topics are prioritized by: learner demand, prerequisite unlock value, and uniqueness of the visualization.

1. 04-05 Component Events (high demand, great animation potential)
2. 01-03 Render Cycle (DOM morphing demo is compelling)
3. 03-03 Updating/Updated Hooks (high debugging value)
4. 04-02 Lazy Loading (visible UX impact, skeleton demo is satisfying)
5. 02-06 wire:loading (quick win, high everyday value)
6. 05-01 Division of Responsibility (the Alpine bridge is the growth horizon)
7. 05-02 @entangle (the payoff of the Alpine integration)
8. 03-04 Full Lifecycle Reference (reference diagram, lower urgency)
9. All remaining Section 04 and 05 topics

---

*Document end.*

**Total topics planned:** 27
**MVP topics:** 8 (29%)
**Sections:** 5
**Estimated full platform build:** 12–16 weeks (solo developer)
