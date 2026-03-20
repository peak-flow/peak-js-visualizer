# PRD + Syllabus: JavaScript Web APIs Visualizer Section

**Project:** JS Visualized — Section 03 Web APIs
**Date:** 2026-03-19
**Status:** Draft v1.0

---

## 1. Executive Summary

The Event Loop visualizer already built in Section 01 (Fundamentals) shows *how* JS manages async work: a single-threaded call stack, task queue, microtask queue, and the loop that coordinates them. But that visualizer deliberately treats the "Web APIs" box as a black box — a labeled region things disappear into and come back from. That gap is the entire motivation for Section 03.

Web APIs are the external half of the runtime. Every async operation that doesn't stall the call stack works because the browser is running it — outside JS, in C++/Rust, managed by OS-level subsystems: network stacks, timer schedulers, rendering pipelines, device drivers. The JS thread just initiates the work and provides a callback or a Promise chain to receive the result.

This section completes the picture the Event Loop started. It takes the learner from "I know the queues exist" to "I understand exactly what's happening in browser-land while JS continues running." It also covers the everyday APIs — DOM querying, `fetch`, `localStorage`, Observers, `setTimeout` — that every JS developer uses but rarely understands at the runtime level.

Positioning on the platform: Section 03 Web APIs sits naturally after Section 01 Fundamentals and before any framework section. The persistent right-panel metaphor across all Web API topics is a "Browser Environment" box — the same visual real estate that was blank in the Event Loop visualizer — now populated and animated.

---

## 2. Existing Content Audit

### 2.1 `web apis.md` — Reference Sheet / Teaching Notes

**What it covers:**

- The "Big 20" Web APIs enumerated twice: once as a labelled list with one-liner descriptions, once as executable code snippets for all 20.
- A full categorical taxonomy: DOM Manipulation (~15 APIs), Network & Communication (~10), Storage & Data (~10), Device & Hardware (~20), Graphics & Media (~15), Performance & Optimization (~10), Workers & Threading (~5), Security & Authentication (~5), UI & Interaction (~10).
- An extended supplementary list of 11 additional categories (Internationalization, CSS/Houdini, PWA, Notifications, XR, Scheduling, etc.).
- An Alpine.js-specific filter: "Core APIs (Use Constantly)" vs "Occasionally Useful" vs "Alpine Handles Internally" — a practical teaching frame already articulated.
- Browser support tiers: Universally Supported (~30), Partially Supported (~40), Experimental (~30), Deprecated (~10).
- A real multi-API Alpine dashboard component using 10 APIs together (Performance, Storage/JSON, Fetch, IntersectionObserver, Console, Notifications, Page Visibility).
- A crisp "Backend API vs Web API" conceptual distinction: "Backend API: Call a server, await response. Web API: Ask the browser to do something, it calls you back."
- A "hooks" taxonomy: Events (classic `addEventListener`), Observers (efficient change watchers: `IntersectionObserver`, `ResizeObserver`, `MutationObserver`), Schedulers (`setTimeout`, `setInterval`, `queueMicrotask`, `requestAnimationFrame`).
- "How DOM updates actually flow" — JS mutates state → browser marks layout dirty → style → layout → paint → composite → `rAF` syncs to pre-paint.
- A capability → hook quick-map: user input → events, network → `fetch`/WebSocket.`onmessage`, viewport → `IntersectionObserver`, etc.
- Network & Communication vs URL/Data Utilities distinction: "transport layer" (Fetch, WebSocket, WebRTC) vs "data/representation layer" (URL, Blob, FormData, TextEncoder). Includes a layered data-flow diagram in code-comment form and a "litmus test" (does it open a connection vs parse/encode?).
- A learning path structured as Week 1 → Week 2-3 → Month 2+, originally written for PHP/Laravel developers learning Alpine.
- Code snippets covering all 20 APIs that are directly portable to visualizer step explanations.

**Teaching angles already established:**
- "You don't need to learn all 100+ APIs — focus on the core ones." Practical scope management.
- Alpine.js as a practical anchor: Alpine internally uses `Proxy`, `MutationObserver`, and `queueMicrotask` — this is a recurring "wow, the framework uses the same API" thread.
- The browser as a "capability surface" with a permission/security layer.

**Directly adaptable:** All 20 code snippets, the hooks taxonomy (Events/Observers/Schedulers), the Backend vs Web API mental model table, the capability → hook map, the data utilities vs transport distinction.

**Needs fresh creation:** Interactive step sequences (who says what at each tick), animated state transitions showing items moving from JS Engine into Browser Environment and back, the actual HTML visualizer files.

---

### 2.2 `JavaScript Visualized - Event Loop, Web APIs.md` — Video Transcript (Lydia Hallie)

**Source:** YouTube transcript of "JavaScript Visualized - Event Loop, Web APIs, (Micro)task Queue"

**What it covers (directly usable teaching script material):**

- The full JavaScript runtime architecture narrated: JS Engine (call stack + memory heap) + Web APIs + Task Queue + Microtask Queue + Event Loop — "all these components together allow us to use asynchronous tasks in a non-blocking way."
- The "Web APIs as offload mechanism" explanation: "some of these Web APIs allow us to offload long-running tasks to the browser. When we invoke such an API we're kind of just initiating that offloading."
- Callback-based vs Promise-based API split, with the concrete consequence: callbacks land in the Task Queue, Promise handlers land in the Microtask Queue.
- **Geolocation as a worked callback-based example:** `getCurrentPosition` added to call stack → registers callbacks and initiates async task → popped off immediately → browser shows permission popup in background → user clicks allow → success callback pushed to Task Queue → Event Loop moves it to call stack. Key teaching line: "it doesn't wait for any data."
- **`setTimeout` as the canonical timer example:** registers callback + delay with the Timers API → browser manages the timer → at expiry, callback pushed to Task Queue → Event Loop moves to call stack when stack is empty. Critical clarification already scripted: "the delay is not the delay until it gets moved onto the call stack — it's the delay until it gets moved to the Task Queue."
- **`fetch` as a Promise-based example:** call stack creates a pending Promise + initiates background network request → `.then` registers a reaction record → synchronous `console.log` runs → server responds → Promise fulfilled → reaction pushed to Microtask Queue → Event Loop drains microtask queue before touching Task Queue.
- **Microtask starvation warning** already explained: "a microtask can also schedule another microtask — the Event Loop is just constantly handling the microtask and can never get to the Task Queue. We're creating an infinite microtask loop, freezing our entire program."
- **Quiz/execution order puzzle** (fully worked): `Promise.resolve().then(1)`, `setTimeout(2, 10)`, `queueMicrotask(() => queueMicrotask(4))`, `console.log(5)` → output: `5 1 3 4 2`. Step-by-step narration included.
- Explicit definition of what goes into the Microtask Queue: "then/catch/finally callbacks, function body execution after await, the queueMicrotask callback, and the new MutationObserver callback."

**Teaching angles from the transcript:**
- "JavaScript is single-threaded — only one task at a time" repeated as the foundational constraint.
- The runtime diagram is described visually throughout: left panel = JS Engine, right area = Web APIs / queues.
- The narrator (Lydia Hallie) uses present-tense action language ("gets added to," "gets popped off," "moves onto") — exactly the step narration format the visualizer already uses.

**Directly adaptable:** The setTimeout visualizer sequence (steps 1-6) can be ported almost verbatim. The fetch Promise sequence maps directly to a step-by-step visualizer. The quiz problem is an ideal interactive challenge card.

**Needs fresh creation:** Web APIs section visuals for DOM, Fetch details, Storage, Observers, etc. — the transcript covers only timers and fetch at depth.

---

### 2.3 `tutorial/03-web-apis/README.md` — Tutorial Structure Document

**What it covers:**

- Full "Essential 20" list with descriptions and code snippets (structured version of `web apis.md`).
- API Categories table (DOM, Network, Storage, Device, Graphics, Performance, Workers, Security).
- Backend API vs Web API comparison table — formatted as a Markdown table with five dimensions: Location, Access method, Example, Purpose, Network requirement.
- Alpine.js integration context: Core / Occasionally Useful / Alpine Handles Internally three-tier filter.
- Learning path: Week 1 (DOM, Events, Fetch, Console), Week 2-3 (Storage, FormData, URL), Month 2+ (IntersectionObserver, Web Workers, WebSocket).
- Related Topics links to JS Fundamentals, Event Loop, and Alpine.js.

**What this file is:** A clean, structured markdown reference that is essentially the "curriculum backbone" for the section — already organized in a teaching sequence.

**Directly adaptable:** The entire file is a content scaffold. Section headings map to individual topic cards. The code snippets are step-content-ready. The three-tier API filter (Core / Occasionally Useful / Internally handled) is a strong framing device for topic cards.

---

### 2.4 `web_platform_runtime_placemat.html` — Visual Reference Diagram

A three-panel SVG diagram in the Terminal Neon design system showing the full Web Platform runtime:

- **Left panel: JavaScript Engine** — Call Stack, Microtask Queue, Language Runtime (Parser/JIT/GC), Low-Level/Concurrency (WASM, SharedArrayBuffer).
- **Middle panel: Event Loop & Scheduling** — Task Queue (macrotasks: setTimeout, DOM events, postMessage, fetch handlers), Event Loop Cycle (4-step cycle: pick task → drain microtasks → rAF/paint → next task), Schedulers (rAF before paint, requestIdleCallback idle, postTask priority).
- **Right panel: Rendering Pipeline** — (partially read, contains layout/paint pipeline).

**Design language:** Terminal Neon (`#0d1117` background, `#06b6d4` cyan glow, `#22c55e` green, `#a78bfa` purple). Matches the js-viz-2 platform's "neon" theme exactly.

**Usage in the PRD:** This diagram is the persistent right-panel metaphor. For every Web API topic, the right panel should show a simplified version of this placemat focused on where that API lives in the runtime.

---

## 3. Target Audience

**Primary:** Intermediate JavaScript developers (6 months to 3 years experience) who write `fetch()` and `setTimeout()` every day but have never seen the runtime diagram that explains *why* they work the way they do.

**Secondary:** Visual learners who found the Event Loop visualizer useful and want to continue in the same platform.

**Tertiary:** Alpine.js, Vue, or React developers who want to understand what their framework is doing under the hood (Alpine uses `Proxy`, `MutationObserver`, and `queueMicrotask` internally — a thread the existing content already establishes).

**Prior knowledge assumed:**
- Has completed or is familiar with Section 01 Fundamentals (especially the Event Loop visualizer).
- Comfortable with basic JS syntax, async/await, and `fetch`.
- No prior knowledge of browser internals required.

**What they are NOT:** Browser engine engineers. Performance specialists. The content should demystify the browser, not recreate the spec.

---

## 4. Learning Objectives

By the end of Section 03 Web APIs, a learner will be able to:

1. **Articulate the runtime boundary** — explain the difference between JS-engine code (synchronous, in the call stack) and browser-managed work (async, in the Browser Environment box), using the placemat mental model.
2. **Trace any async Web API call** through the full runtime path: initiation on the call stack → handoff to Browser Environment → completion → Task or Microtask Queue → Event Loop pickup → call stack execution.
3. **Distinguish callback-based from Promise-based Web APIs** and predict which queue their completions land in (Task Queue vs Microtask Queue).
4. **Use the DOM API confidently** — `querySelector`, `classList`, `insertAdjacentHTML`, `addEventListener`, event delegation, `CustomEvent`, `MutationObserver`.
5. **Use `fetch` and understand the full response lifecycle** — `Request`/`Response`/`Headers` objects, streaming response bodies, `AbortController`, error handling patterns.
6. **Choose the right storage mechanism** — `localStorage`/`sessionStorage` for sync key-value, `IndexedDB` for structured async storage, `Cache API` for service-worker caching, cookies for server-readable state.
7. **Leverage the Observer APIs efficiently** — understand why `IntersectionObserver` exists (as a replacement for scroll event listeners), how `ResizeObserver` differs from window resize events, and what `MutationObserver` watches.
8. **Understand scheduling precisely** — know the difference between `setTimeout(fn, 0)`, `queueMicrotask(fn)`, `requestAnimationFrame(fn)`, and `scheduler.postTask(fn)`, and predict their execution order relative to each other.
9. **Use `history.pushState` and `URL`/`URLSearchParams`** for SPA-style navigation without a framework.
10. **Know the permission model** — understand which APIs require HTTPS (Clipboard, Service Workers, getUserMedia), which require a user gesture, and how `navigator.permissions.query` works.

---

## 5. Platform Design Notes

### The Core Visual Metaphor: Two Boxes, One Bridge

Every Web API topic on this platform should use a **two-panel right-panel design**:

- **Left box: JS Engine** — shows the call stack (matching the Event Loop visualizer's existing visual language). Keeps the learner anchored to the familiar runtime context.
- **Right box: Browser Environment** — this is the new element. It is the region that was an unlabelled black box in the Event Loop visualizer. Now it gets populated per-topic with what is actually happening inside browser-land: a timer counting down, a network request in flight, a DOM element changing, a storage key being written, an intersection threshold being crossed.
- **The bridge:** Arrows show items moving from the JS Engine (call stack) into the Browser Environment (handoff), and items moving back from Browser Environment into the Task Queue or Microtask Queue (completion callback / Promise resolution).

This is directly derived from the `web_platform_runtime_placemat.html` diagram, which shows the identical three-column architecture (JS Engine | Event Loop | Rendering Pipeline). The Web API visualizer simplifies this to a two-zone view (JS Engine | Browser Environment) with the Event Loop mechanism embedded as arrows.

### Design System Continuity

- Maintain the existing CSS custom property token system from `index.html` and `hoisting/index.html`: `--bg`, `--surface`, `--card`, `--border`, `--text`, `--muted`, `--a1`/`--a2`/`--a3`, `--ok`/`--warn`/`--err`.
- The Terminal Neon theme (`#0d1117`, `#06b6d4` cyan, `#ec4899` pink) is the reference default — matching `web_platform_runtime_placemat.html` exactly.
- Fira Code for code and monospace labels; system-ui stack for prose.
- Sticky navbar with breadcrumb back to `index.html`, matching the hoisting visualizer's nav pattern.

### Step Narration Style

The Event Loop README describes the step format: "Step through concepts with live memory state, execution flow, and console output." The Web APIs visualizers should follow this same 6-8 step cadence:

- Each step has a **highlighted code line** (left panel).
- Each step has a **state mutation** in the Browser Environment box (right panel) — something changes visually.
- Each step has a **one-sentence explanation** in the narration bar beneath the panels.
- The "wow moment" step should be explicitly designed — the one step where the learner's mental model shifts.

### Topic Card Format

Following `index.html`'s `SECTIONS` data structure pattern, Web APIs topics will be rendered as `topic-card` elements with:
- `icon` (emoji)
- `title`
- `desc` (13px muted text)
- `difficulty` badge (beginner / intermediate / advanced)
- `badge-live` vs `badge-soon` status
- `path` to the visualizer HTML file

The new section entry for `index.html` will be:
```javascript
{
  badge: '03 Web APIs',
  title: 'JavaScript Web APIs',
  desc: 'Browser-provided capabilities — the external half of the async runtime',
  id: 'webapis',
  topics: [ /* see Section 6 below */ ]
}
```

---

## 6. Topic Catalogue

Topics are organized into six sub-sections matching the planned directory structure. Each entry includes: icon, title, description, difficulty, step count, visualizer concept (right panel), wow moment, and existing content status.

---

### Sub-section 01 — DOM

#### 1.1 DOM Querying & Traversal
- **Icon:** 🔍
- **Title:** DOM Querying
- **Desc:** querySelector, getElementById, querySelectorAll — how the browser searches the element tree
- **Difficulty:** Beginner
- **Steps (7):**
  1. Parse HTML → browser builds the DOM tree (right panel: tree forms)
  2. `document.querySelector('#box')` — call stack frame added
  3. Browser Environment: engine walks the DOM tree, finds match
  4. Returns `Element` reference — object appears in call stack frame
  5. `querySelectorAll('.item')` — returns a live `NodeList`
  6. `closest()` — traverses upward through ancestor chain
  7. `getElementById` vs `querySelector` — performance note (indexed vs full walk)
- **Visualizer concept (right panel):** An animated DOM tree with nodes highlighting as the selector engine traverses them
- **Wow moment:** Step 3 — the browser environment box shows the selector engine walking the tree, making it viscerally clear that `querySelector` is *work* happening outside the JS thread
- **Existing content available:** Partial — code snippet #1 in `web apis.md`, teaching angle in `tutorial/03-web-apis/README.md` §DOM API

#### 1.2 DOM Manipulation
- **Icon:** ✏️
- **Title:** DOM Manipulation
- **Desc:** classList, insertAdjacentHTML, append, remove — mutating the live document
- **Difficulty:** Beginner
- **Steps (7):**
  1. Select element with `querySelector`
  2. `classList.add('highlight')` — call stack frame
  3. Browser marks element's style as dirty
  4. `insertAdjacentHTML('beforeend', '<b>Hi</b>')` — browser parses HTML, inserts node
  5. DOM tree in right panel updates
  6. `element.remove()` — node detached from tree
  7. Browser schedules style recalc → layout → paint on next frame
- **Visualizer concept:** DOM tree showing nodes adding/removing/changing classes, with a "dirty" marker that leads to the render pipeline
- **Wow moment:** Step 7 — the render pipeline arrow from DOM mutation to paint, showing that `classList.add` doesn't paint immediately — it queues a style recalc
- **Existing content available:** Partial — `web apis.md` snippet, `web_platform_runtime_placemat.html` rendering pipeline column

#### 1.3 Events & Event Delegation
- **Icon:** 👆
- **Title:** Events & Event Delegation
- **Desc:** addEventListener, event bubbling, delegation patterns — why you attach listeners to the parent
- **Difficulty:** Beginner
- **Steps (8):**
  1. `button.addEventListener('click', handler)` — call stack frame; browser registers listener in internal table
  2. User clicks — browser creates `MouseEvent` object in Browser Environment
  3. Event dispatched: capture phase (window → document → button)
  4. Target phase: handler fires on button
  5. Bubble phase: event bubbles up the DOM tree
  6. `e.stopPropagation()` — bubble stops
  7. Event delegation: listener on parent, `e.target.closest('[data-action]')` pattern
  8. `CustomEvent('ping', { detail: 42 })` — custom events, `dispatchEvent`
- **Visualizer concept:** DOM tree with highlighted capture/bubble path; the browser event table showing registered listeners
- **Wow moment:** Step 3-5 — watching the event travel the entire capture+bubble path when clicking one button makes event delegation click (pun intentional)
- **Existing content available:** Yes — `web apis.md` has `addEventListener` and `CustomEvent` snippets; Event API is #2 in the Big 20; bubble/capture model is a teaching angle in the existing content

#### 1.4 MutationObserver
- **Icon:** 👁️
- **Title:** MutationObserver
- **Desc:** Watch the DOM for structural changes — the efficient alternative to polling
- **Difficulty:** Intermediate
- **Steps (7):**
  1. `new MutationObserver(callback)` — observer created
  2. `observer.observe(target, { childList: true, subtree: true })` — registered in browser
  3. Some JS mutates the DOM (`append`, `remove`)
  4. Browser Environment: mutation records queue up
  5. After current microtask checkpoint: callback added to **Microtask Queue** (this is the only Web API that does this — explicitly called out in Lydia's transcript)
  6. Event Loop drains Microtask Queue — callback fires with `MutationRecord[]`
  7. `observer.disconnect()` — unregistered
- **Visualizer concept:** DOM tree + mutation record accumulator in Browser Environment; a highlighted arrow to the Microtask Queue (not Task Queue) on callback delivery
- **Wow moment:** Step 5 — MutationObserver is the only "observing" Web API that goes to the Microtask Queue instead of the Task Queue; the transcript explicitly names this and it's a common source of confusion
- **Existing content available:** Yes — Lydia's transcript explicitly mentions MutationObserver in the Microtask Queue definition; `web apis.md` lists it in Observers and "Alpine handles internally"; `tutorial/README.md` §Observer APIs

---

### Sub-section 02 — Fetch & Network

#### 2.1 Fetch API Fundamentals
- **Icon:** 🌐
- **Title:** Fetch API
- **Desc:** HTTP requests, the Request/Response model, and how fetch integrates with the Promise microtask queue
- **Difficulty:** Intermediate
- **Steps (8):**
  1. `fetch('/api/todos')` — call stack: creates pending Promise, initiates network request
  2. Browser Environment: network request flies out (request in flight animation)
  3. `.then(res => res.json())` — registers Promise reaction; still nothing from server
  4. `console.log('end of script')` — synchronous code runs while network is pending
  5. Server responds — response arrives in Browser Environment
  6. Promise state changes: pending → fulfilled; `res` = Response object
  7. Promise reaction pushed to **Microtask Queue**
  8. Event Loop picks it up; `res.json()` returns another Promise → another microtask
- **Visualizer concept:** Network cable animation in Browser Environment; Promise state machine (pending/fulfilled/rejected) visible alongside call stack; arrow to Microtask Queue on resolution
- **Wow moment:** Step 4 — "end of script" logs while the network request is still flying. The learner physically sees the call stack continue while the Browser Environment is busy. This is the Event Loop payoff.
- **Existing content available:** Yes — fully narrated in Lydia's transcript with the exact step sequence. `tutorial/README.md` §Fetch API code snippet.

#### 2.2 Request, Response & Headers
- **Icon:** 📬
- **Title:** Request / Response / Headers
- **Desc:** The objects behind fetch — structuring requests, reading responses, working with headers
- **Difficulty:** Intermediate
- **Steps (6):**
  1. `new Request(url, { method: 'POST', headers: {...}, body: JSON.stringify(data) })` — Request object anatomy
  2. `new Headers()` — Headers object construction and `Content-Type` negotiation
  3. `fetch(request)` — Browser Environment sends constructed request
  4. Response arrives — `Response` object properties: `status`, `ok`, `headers`, `body`
  5. `response.json()` vs `response.text()` vs `response.blob()` — body consumption (once!)
  6. Error handling: `!response.ok` check vs network failure (rejected Promise)
- **Visualizer concept:** Anatomy diagram of a Request and Response object in the Browser Environment; streaming arrow from body
- **Wow moment:** Step 5 — "body can only be read once." The `body` is a `ReadableStream`; calling `.json()` consumes it. Second call throws. This surprises almost every developer.
- **Existing content available:** Partial — `web apis.md` has POST fetch snippet; `tutorial/README.md` has Fetch snippet. No dedicated Request/Response/Headers treatment yet; needs fresh creation.

#### 2.3 AbortController
- **Icon:** 🛑
- **Title:** AbortController
- **Desc:** Cancel in-flight requests — the pattern behind every search-as-you-type debounce
- **Difficulty:** Intermediate
- **Steps (6):**
  1. `new AbortController()` — controller + `signal` object
  2. `fetch(url, { signal })` — request registered with abort signal in Browser Environment
  3. User types another character — `controller.abort()` called
  4. Browser Environment: request cancelled; `AbortError` DOMException
  5. Promise rejects with `AbortError` — lands in Microtask Queue
  6. `.catch(e => { if (e.name === 'AbortError') return; throw e; })` — pattern for ignoring intentional aborts
- **Visualizer concept:** In-flight request in Browser Environment with a red "abort" button; when pressed, the request line disappears and a rejection flows back through the microtask queue
- **Wow moment:** Step 3-4 — clicking abort and watching the in-flight request instantly vanish from the Browser Environment is viscerally satisfying and explains why AbortController exists
- **Existing content available:** No — mentioned in `web apis.md` category list (Network & Communication). Needs fresh creation.

#### 2.4 Streaming Responses
- **Icon:** 🌊
- **Title:** Streaming Responses
- **Desc:** ReadableStream, response.body.getReader() — consume data as it arrives without waiting for the full payload
- **Difficulty:** Advanced
- **Steps (7):**
  1. `fetch(url)` — request initiated
  2. Response headers arrive first — `Response` object available, `body` is a `ReadableStream`
  3. `const reader = response.body.getReader()` — lock the stream
  4. `reader.read()` returns `{ value: Uint8Array, done: false }` — first chunk
  5. Right panel shows chunks arriving progressively; each `read()` call yields next chunk
  6. `done: true` — stream closed
  7. Contrast with `response.json()` — waits for full body before resolving
- **Visualizer concept:** Animated stream of data chunks arriving in the Browser Environment box; each `read()` call consuming one chunk from the buffer
- **Wow moment:** Step 4-5 — watching the chunked buffer in real-time and seeing that `.json()` is just a convenience wrapper that buffers the entire stream before parsing
- **Existing content available:** Partial — `web apis.md` has a full streaming example in the Network vs Data Utilities section with `res.body.getReader()` used in a for loop. Directly portable.

---

### Sub-section 03 — Storage

#### 3.1 localStorage & sessionStorage
- **Icon:** 💾
- **Title:** Web Storage
- **Desc:** localStorage vs sessionStorage — synchronous key-value storage and what "synchronous" costs you
- **Difficulty:** Beginner
- **Steps (6):**
  1. `localStorage.setItem('prefs', JSON.stringify({ theme: 'dark' }))` — **synchronous** write; blocks call stack while browser persists
  2. Browser Environment: key-value pair appears in storage area
  3. `localStorage.getItem('prefs')` — synchronous read; returns null if key absent
  4. `JSON.parse(...)` — deserialize; show the `?? '{}'` null-coalescing pattern
  5. `sessionStorage` — same API, but scoped to tab lifetime; show side-by-side
  6. `storage` event — fires in *other* tabs when localStorage changes; cross-tab communication pattern
- **Visualizer concept:** A key-value table in the Browser Environment box; localStorage table persists across "browser restart" animation; sessionStorage table clears on tab close animation
- **Wow moment:** Step 1 — "synchronous" label on `setItem`. Every call to localStorage *blocks* the call stack. No animation during the write — the stack is frozen. This surprises developers who think it's like `fetch`.
- **Existing content available:** Yes — `web apis.md` snippet #5 (Storage API), `tutorial/README.md` §Storage API. Both have `setItem`/`getItem`/`JSON.stringify`/`?? '{}'` pattern.

#### 3.2 IndexedDB
- **Icon:** 🗄️
- **Title:** IndexedDB
- **Desc:** Async structured storage for large datasets — transactions, object stores, and indexes
- **Difficulty:** Advanced
- **Steps (7):**
  1. `indexedDB.open('mydb', 1)` — async! Returns a request, not a Promise; `onsuccess` callback
  2. Browser Environment: database opens; `onupgradeneeded` fires on first open
  3. `db.createObjectStore('todos', { keyPath: 'id' })` — define schema in upgrade handler
  4. `db.transaction('todos', 'readwrite').objectStore('todos').add(item)` — start transaction
  5. Transaction auto-commits when all requests complete — Browser Environment shows commit
  6. `store.index('by-date').openCursor(range)` — cursor-based iteration
  7. Wrap in a Promise helper — the practical pattern since the native API is callback-based
- **Visualizer concept:** A database diagram in Browser Environment with tables, transactions (highlighted as atomic blocks), and a cursor moving through records
- **Wow moment:** Step 4-5 — the transaction auto-commit mechanic. Most developers accidentally let transactions expire by awaiting in the wrong place. Seeing the transaction window close in the animation explains the bug pattern.
- **Existing content available:** Partial — `web apis.md` lists IndexedDB in Storage category; `tutorial/README.md` mentions `indexedDB.open, transactions, object stores`. No step-level treatment. Needs significant fresh creation.

#### 3.3 Cache API & Service Workers (intro)
- **Icon:** 📦
- **Title:** Cache API
- **Desc:** The Cache API and its relationship to Service Workers — how PWAs work offline
- **Difficulty:** Advanced
- **Steps (6):**
  1. Service Worker registration — `navigator.serviceWorker.register('/sw.js')`
  2. `install` event — `caches.open('v1').then(cache => cache.addAll([...]))`
  3. Browser Environment: Cache storage table fills up
  4. `fetch` event intercepted by Service Worker — `event.respondWith()`
  5. Cache-first strategy: `caches.match(request)` → if hit, return cached; if miss, fetch network
  6. Cache eviction — version bump triggers old cache cleanup in `activate` event
- **Visualizer concept:** Service Worker scope shown as a proxy layer between the page and network; Cache storage table visible; request/response flow routed through SW
- **Wow moment:** Step 4 — the Service Worker intercepts the `fetch` — the arrow from "Page makes fetch call" doesn't go to the network; it goes to the Service Worker first. The proxy pattern made visible.
- **Existing content available:** Partial — `web apis.md` lists Cache API and Service Worker in Storage and Workers categories. Needs fresh creation for step sequence.

---

### Sub-section 04 — Observers

#### 4.1 IntersectionObserver
- **Icon:** 👁️‍🗨️
- **Title:** IntersectionObserver
- **Desc:** Detect when elements enter the viewport — the efficient replacement for scroll event listeners
- **Difficulty:** Intermediate
- **Steps (7):**
  1. `new IntersectionObserver(callback, { threshold: 0.5 })` — observer created
  2. `observer.observe(document.querySelector('#sentinel'))` — element registered in Browser Environment
  3. User scrolls — browser recomputes intersection ratios during layout
  4. Element crosses 50% threshold — browser queues intersection entry
  5. Callback pushed to **Task Queue** (it's a macrotask, not a microtask)
  6. `entries[0].isIntersecting` — true; `entries[0].intersectionRatio` — 0.5+
  7. Lazy-load image: `entry.target.src = entry.target.dataset.src`
- **Visualizer concept:** Scrollable page mockup in Browser Environment; visible viewport highlighted; element crossing the threshold triggers the queue entry animation
- **Wow moment:** Step 3 — IntersectionObserver is computed by the browser during layout, not by polling in a scroll handler. The browser Environment box shows the intersection math happening *outside* the JS thread — this is the entire reason the API exists.
- **Existing content available:** Yes — `web apis.md` has IntersectionObserver snippet (#15 in Big 20), Alpine dashboard example uses it for lazy loading, `tutorial/README.md` §Observer APIs. The "vs scroll event" motivation is already written.

#### 4.2 ResizeObserver
- **Icon:** 📐
- **Title:** ResizeObserver
- **Desc:** React to element size changes — CSS container queries in JavaScript
- **Difficulty:** Intermediate
- **Steps (6):**
  1. `new ResizeObserver(callback)` — observer created
  2. `observer.observe(element)` — registered; first callback fires immediately with initial size
  3. Element resizes (CSS change, window resize, content change)
  4. Browser computes new `contentBoxSize` and `borderBoxSize`
  5. Callback queued — fires after layout, before paint
  6. Update dependent UI in callback — avoid causing resize loop
- **Visualizer concept:** Element in Browser Environment with bounding box dimensions updating in real-time; an infinite-loop warning animation for the "don't mutate size in the callback" anti-pattern
- **Wow moment:** Step 5 — ResizeObserver fires after layout, before paint, which means you can read the new size and update the DOM and it'll all be batched into the same paint — no flash of wrong size
- **Existing content available:** Partial — `web apis.md` lists ResizeObserver in Observers category. Needs fresh creation for step sequence.

#### 4.3 PerformanceObserver
- **Icon:** ⏱️
- **Title:** PerformanceObserver
- **Desc:** Observe timing entries — measure real user performance without polling
- **Difficulty:** Advanced
- **Steps (6):**
  1. `new PerformanceObserver(callback).observe({ type: 'largest-contentful-paint', buffered: true })`
  2. Browser Environment: performance timeline with LCP entry appearing
  3. Callback fires with `PerformanceObserverEntryList`
  4. `performance.mark('work-start')` / `performance.measure()` — user timing marks
  5. `performance.getEntriesByType('navigation')` — navigation timing
  6. Practical use: send LCP to analytics without blocking render
- **Visualizer concept:** Performance timeline in Browser Environment; entries appearing as browser processes page lifecycle events
- **Wow moment:** Step 1 — `buffered: true` means you can register an observer *after* LCP already happened and still get the entry. The browser was collecting entries before your code ran.
- **Existing content available:** Partial — `web apis.md` §Performance & Optimization lists it; Alpine dashboard example uses `performance.mark`. Needs fresh creation.

---

### Sub-section 05 — Timers & Scheduling

#### 5.1 setTimeout & setInterval
- **Icon:** ⏰
- **Title:** setTimeout & setInterval
- **Desc:** The canonical timer APIs — and why the delay is a minimum, not a guarantee
- **Difficulty:** Beginner
- **Steps (7):**
  1. `setTimeout(callback, 100)` — call stack: registers with browser's Timers API; immediately popped
  2. Browser Environment: timer starts counting down
  3. Synchronous code continues running
  4. 100ms elapses — timer fires; callback pushed to **Task Queue**
  5. If call stack still busy — callback waits in Task Queue
  6. Call stack empties — Event Loop moves callback to call stack
  7. `setInterval` — recurring: after each interval, new callback pushed to Task Queue
- **Visualizer concept:** Browser Environment shows a countdown timer (visually accurate); call stack shown running other work while timer ticks; Task Queue entry appearing after expiry
- **Wow moment:** Step 4-6 — the "minimum delay" revelation. The learner can set a 100ms timer, then see synchronous code running for 500ms, and watch the callback wait in the Task Queue until the stack empties. The narration from Lydia's transcript is nearly step-perfect here.
- **Existing content available:** Yes — Lydia's transcript has the full narration. `web apis.md` snippet #6 (Timer API). This is the richest existing content of any topic.

#### 5.2 requestAnimationFrame
- **Icon:** 🎞️
- **Title:** requestAnimationFrame
- **Desc:** Sync your animations to the browser's paint cycle — the right way to animate
- **Difficulty:** Intermediate
- **Steps (7):**
  1. `requestAnimationFrame(tick)` — registers callback for next frame
  2. Browser Environment: render cycle shows — JS Task → Microtasks → rAF → Paint → Composite
  3. On next render opportunity (typically 60fps / ~16.7ms), rAF callback fires
  4. Inside `tick`: read layout values, update state
  5. Call `requestAnimationFrame(tick)` again — recursive loop for continuous animation
  6. Tab hidden — rAF callbacks stop firing (browser optimization)
  7. Compare: `setInterval(tick, 16)` — misaligned with display refresh; dropped frames
- **Visualizer concept:** The rendering pipeline from `web_platform_runtime_placemat.html` animated — rAF fires in the exact slot before paint; `setInterval` shown misaligning with paint cadence causing frame drops
- **Wow moment:** Step 6-7 — the `setInterval` vs `rAF` comparison. Watching `setInterval` fire at wrong times relative to the repaint cycle explains *exactly* why `rAF` exists.
- **Existing content available:** Yes — `web apis.md` §Schedulers has `requestAnimationFrame(tick)` examples. The placemat HTML shows rAF in the scheduler panel. `web apis.md` hooks section: "Frame hook: animate with the render loop — `function tick(t) { update(t); requestAnimationFrame(tick); }`"

#### 5.3 queueMicrotask & scheduler.postTask
- **Icon:** 🔬
- **Title:** Scheduling Primitives
- **Desc:** queueMicrotask, scheduler.postTask — precise control over execution priority
- **Difficulty:** Advanced
- **Steps (7):**
  1. `queueMicrotask(fn)` — adds fn to Microtask Queue directly (no Promise needed)
  2. Microtask Queue drains before any Task Queue item — show execution order
  3. Microtask scheduling another microtask — starvation risk (from Lydia's quiz)
  4. `scheduler.postTask(fn, { priority: 'user-blocking' })` — scheduler API
  5. Three priority levels: `user-blocking` > `user-visible` > `background`
  6. Practical use: break up heavy work into background tasks
  7. `requestIdleCallback` — fires in idle periods; contrast with postTask
- **Visualizer concept:** All four queues visible simultaneously — Microtask Queue, Task Queue, rAF queue, Idle queue — with a dropping task showing which queue it lands in based on the scheduling call used
- **Wow moment:** Step 3 — the microtask starvation demonstration from Lydia's transcript brought to life visually. Queue an endless chain of microtasks and watch the Task Queue items starve.
- **Existing content available:** Yes — `queueMicrotask` is in Lydia's transcript (quiz question and execution order worked example). `web apis.md` §Scheduling & Concurrency lists all three. The starvation warning is explicitly scripted.

---

### Sub-section 06 — Browser APIs

#### 6.1 History API & URL
- **Icon:** 🧭
- **Title:** History & URL APIs
- **Desc:** history.pushState, popstate, URL, URLSearchParams — building SPAs without a router library
- **Difficulty:** Intermediate
- **Steps (7):**
  1. `new URL('https://example.com/?q=js')` — URL object anatomy (origin, pathname, searchParams)
  2. `url.searchParams.set('page', '2')` — mutate search params → `?q=js&page=2`
  3. `history.pushState({ tab: 'inbox' }, '', '?tab=inbox')` — URL changes, no page load
  4. Browser Environment: history stack gains a new entry; address bar updates
  5. User clicks Back — browser pops history entry
  6. `window.addEventListener('popstate', e => ...)` — `e.state` is the state object
  7. `location.assign('/login')` — hard navigation; full page load vs pushState
- **Visualizer concept:** Browser history stack in Browser Environment (visualized as a stack of pages); address bar live-updating; Back button triggering popstate
- **Wow moment:** Step 3-4 — `pushState` changes the URL without navigating. Seeing the address bar change with no page reload in the animation is the moment SPA routing "clicks" conceptually.
- **Existing content available:** Yes — `web apis.md` snippets #7 (URL/SearchParams) and #8 (History & Location); `tutorial/README.md` §URL & SearchParams and §History & Location.

#### 6.2 Clipboard API
- **Icon:** 📋
- **Title:** Clipboard API
- **Desc:** navigator.clipboard — async read/write with permission gates
- **Difficulty:** Beginner
- **Steps (6):**
  1. `navigator.clipboard.writeText('copied!')` — requires secure context (HTTPS/localhost)
  2. Browser Environment: permission check — is there a user gesture? Is origin secure?
  3. Write completes — clipboard contents updated
  4. `navigator.clipboard.readText()` — requires explicit clipboard-read permission
  5. Permission prompt fires — `navigator.permissions.query({ name: 'clipboard-read' })`
  6. Promise resolves with clipboard text
- **Visualizer concept:** Browser Environment shows permission gate (a padlock icon before clipboard access is granted); clipboard contents visible as state that updates
- **Wow moment:** Step 1-2 — the secure-context gate. Most developers discover this by getting a cryptic error. Seeing the Browser Environment reject the call when HTTPS isn't detected makes the rule memorable.
- **Existing content available:** Yes — `web apis.md` snippet #11 (Clipboard API); Permissions discussion in the "security & permission gates" section.

#### 6.3 Web Workers
- **Icon:** 👷
- **Title:** Web Workers
- **Desc:** Off-main-thread computation — postMessage, the structured clone algorithm, no DOM access
- **Difficulty:** Intermediate
- **Steps (7):**
  1. `new Worker('worker.js')` — Browser Environment spawns a new JS runtime with its own call stack
  2. Right panel splits: Main Thread (left) and Worker Thread (right) — two separate call stacks
  3. `worker.postMessage({ n: 100000 })` — data serialized via structured clone and sent
  4. Worker's `self.onmessage` fires — heavy computation runs in worker call stack
  5. Main thread stays responsive — rAF, events, UI all continue
  6. Worker calls `postMessage(result)` — serialized back to main thread
  7. Main thread `worker.onmessage` fires — result arrives as Task Queue callback
- **Visualizer concept:** Two-column call stack showing parallelism; main thread UI animation continuing while worker call stack is computing; message channel arrows between the two
- **Wow moment:** Step 4-5 — two call stacks running simultaneously, side by side. This is the only place in JavaScript where true parallelism is visible. The learner sees the main thread UI stay green while the worker is computing.
- **Existing content available:** Yes — `web apis.md` snippet #13 (Web Workers), main.js + worker.js split. `tutorial/README.md` §Web Workers. The "off-main-thread" framing is in the Big 20 description.

#### 6.4 Broadcast Channel
- **Icon:** 📡
- **Title:** Broadcast Channel
- **Desc:** Cross-tab communication — same origin tabs talking to each other
- **Difficulty:** Advanced
- **Steps (6):**
  1. `new BroadcastChannel('app-state')` — creates channel in Browser Environment (shared across tabs)
  2. Tab 1: `channel.postMessage({ user: 'logged-out' })`
  3. Browser Environment: message broadcast to all same-origin tabs on this channel
  4. Tab 2: `channel.onmessage` fires — Task Queue callback
  5. Tab 2 receives logout event and redirects
  6. `channel.close()` — unsubscribe
- **Visualizer concept:** Multiple tab icons in Browser Environment; message broadcast visible flowing between them simultaneously
- **Wow moment:** Step 2-4 — watching a message in Tab 1 instantly appear in Tab 2 without a server. Cross-tab communication that most developers don't know is possible.
- **Existing content available:** Partial — `web apis.md` mentions it in §Scheduling & Concurrency niceties list. Needs fresh creation.

#### 6.5 Geolocation API
- **Icon:** 📍
- **Title:** Geolocation API
- **Desc:** navigator.geolocation.getCurrentPosition — the classic async callback example from the Event Loop visualizer
- **Difficulty:** Beginner
- **Steps (6):**
  1. `navigator.geolocation.getCurrentPosition(success, error)` — call stack: registers callbacks, pops off
  2. Browser Environment: permission prompt shown to user (async — no JS running)
  3. User clicks Allow
  4. OS/GPS provides location data to browser
  5. Success callback pushed to **Task Queue**
  6. Event Loop moves callback to call stack — location logged
- **Visualizer concept:** Permission dialog in Browser Environment; GPS/network location lookup animation; Task Queue receiving the callback
- **Wow moment:** Step 2 — the permission dialog shown in the Browser Environment while the call stack is completely empty, JS doing nothing. This is the clearest possible demonstration of "the browser is doing async work outside JS."
- **Existing content available:** Yes — Lydia's transcript uses `getCurrentPosition` as the primary callback-based API example, narrating the exact step sequence. This is the most fully-scripted topic in the existing content.

---

## 7. Ordered Syllabus

Recommended learning sequence. Asterisk (*) = substantial existing content ready to adapt.

```
FOUNDATION (complete Event Loop first if not done)
  └─ Section 01: Event Loop visualizer [prerequisite / existing]

SECTION 03: WEB APIS

Phase 1 — The Essential Layer (Weeks 1-2)
  01. ⏰  setTimeout & setInterval *             [05-01]  (Beginner)    ← BEST first topic; most existing content
  02. 🌐  Fetch API *                             [02-01]  (Intermediate) ← second; Lydia's transcript fully scripts it
  03. 🔍  DOM Querying                            [01-01]  (Beginner)
  04. ✏️  DOM Manipulation                        [01-02]  (Beginner)
  05. 👆  Events & Event Delegation *             [01-03]  (Beginner)
  06. 💾  Web Storage (localStorage) *            [03-01]  (Beginner)

Phase 2 — Common Patterns (Weeks 3-4)
  07. 🧭  History & URL APIs *                    [06-01]  (Intermediate)
  08. 👁️‍🗨️  IntersectionObserver *                 [04-01]  (Intermediate)
  09. 📬  Request / Response / Headers            [02-02]  (Intermediate)
  10. 👷  Web Workers *                           [06-03]  (Intermediate)
  11. 🛑  AbortController                         [02-03]  (Intermediate)
  12. 👁️   MutationObserver *                      [01-04]  (Intermediate)

Phase 3 — Advanced & Specialized (Month 2+)
  13. 🎞️  requestAnimationFrame *                 [05-02]  (Intermediate)
  14. 🔬  Scheduling Primitives *                 [05-03]  (Advanced)
  15. 📐  ResizeObserver                          [04-02]  (Intermediate)
  16. 🗄️  IndexedDB                               [03-02]  (Advanced)
  17. 🌊  Streaming Responses                     [02-04]  (Advanced)
  18. 📦  Cache API & Service Workers             [03-03]  (Advanced)
  19. ⏱️  PerformanceObserver                     [04-03]  (Advanced)
  20. 📋  Clipboard API *                         [06-02]  (Beginner)
  21. 📡  Broadcast Channel                       [06-04]  (Advanced)
  22. 📍  Geolocation *                           [06-05]  (Beginner)
```

**Rationale for ordering:**
- setTimeout first — most familiar API; fully scripted; cleanest demonstration of the Browser Environment handoff.
- Fetch second — direct continuation of the Event Loop story; Promise-vs-callback Queue contrast immediately applicable.
- DOM before Observers — learners need to know what they're observing.
- Workers before BroadcastChannel — Workers introduce the parallel-thread concept that BroadcastChannel extends.
- Streaming and IndexedDB last in their categories — they require comfort with the simpler APIs first.

---

## 8. Visualizer Design Notes

### The Persistent Right-Panel Architecture

Every Web API topic page should use the same two-panel layout:

```
┌──────────────────────────────────────────────────────────────────────┐
│  NAVBAR: ⚡ JavaScript Visualized  ›  03 Web APIs  ›  [Topic Name]   │
└──────────────────────────────────────────────────────────────────────┘
┌─────────────────────────┐  ┌────────────────────────────────────────┐
│  CODE PANEL             │  │  RUNTIME PANEL                         │
│  ─────────────────────  │  │  ─────────────────────────────────────  │
│  Line-highlighted       │  │  ┌──────────────────┐  ┌────────────┐  │
│  source code            │  │  │  JS ENGINE       │  │  BROWSER   │  │
│                         │  │  │                  │  │  ENV       │  │
│  (left panel)           │  │  │  Call Stack      │  │            │  │
│                         │  │  │  [ frame       ] │  │  [API-     │  │
│                         │  │  │  [ frame       ] │  │   specific │  │
│                         │  │  │                  │  │   content] │  │
│                         │  │  └──────────────────┘  └────────────┘  │
│                         │  │                                         │
│                         │  │  ┌───────────────────────────────────┐  │
│                         │  │  │  QUEUES                           │  │
│                         │  │  │  Microtask: [ ][ ]                │  │
│                         │  │  │  Task:      [ ][ ]                │  │
│                         │  │  └───────────────────────────────────┘  │
└─────────────────────────┘  └────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│  STEP NARRATION:  "Step 3 of 7 — The callback is registered with     │
│  the Timers API and the call stack frame is immediately popped."      │
│  [← Prev]  [Step 3 / 7]  [Next →]  [▶ Auto]  [↺ Reset]              │
└──────────────────────────────────────────────────────────────────────┘
```

### The Browser Environment Box Content, Per Sub-section

The right "Browser Environment" box changes its internal content based on the topic:

| Sub-section | Browser Environment Contents |
|---|---|
| DOM | Live DOM tree with traversal/mutation animations |
| Fetch | Network request in flight; Response object; Promise state machine |
| Storage | Key-value table (localStorage) or database diagram (IndexedDB) |
| Observers | Scrollable viewport / element bounding box / DOM mutation accumulator |
| Timers | Countdown timer; rAF render cycle timeline |
| History | Browser history stack; address bar |
| Workers | Dual call stack (main + worker thread) |
| Geolocation | Permission dialog; GPS icon |

### Animating the Browser-to-Queue Handoff

The most important animation on every page is the handoff arrow. It should be a distinct, visually memorable step:

- **Callback-based APIs** (setTimeout, Geolocation, Events, IntersectionObserver): arrow from Browser Environment → Task Queue. Color: `var(--warn)` (orange).
- **Promise-based APIs** (fetch, Clipboard, getUserMedia): arrow from Browser Environment → Microtask Queue. Color: `var(--a1)` (cyan).
- **MutationObserver special case**: arrow from Browser Environment → Microtask Queue (highlighted in a different color — `var(--a3)` purple — to distinguish it as "the Observer that uses microtasks").

This visual distinction reinforces the core Task Queue vs Microtask Queue lesson from the Event Loop section.

### Alignment with web_platform_runtime_placemat.html

The placemat at `/Users/dabraham/CascadeProjects/javascript-visualized/web_platform_runtime_placemat.html` is the architectural reference. Key design decisions to carry forward:

- Three-panel architecture in the placemat (JS Engine | Event Loop | Rendering) collapses to two panels in individual topic pages (JS Engine + Queues on left, Browser Environment on right) for focus.
- The placemat's four-step Event Loop cycle annotation (`1) Pick next Task → run to completion`, `2) Drain all Microtasks`, `3) rAF → Paint/Composite`, `4) Next Task`) should appear as a small persistent legend on every page — reminding the learner where the current API step fits in the cycle.
- The placemat uses `#0d1117` background, `#06b6d4` cyan, `#22c55e` green, `#a78bfa` purple — these map exactly to `--bg`, `--a1`, `--ok`, `--a3` in the neon theme.

---

## 9. Content Reuse Plan

### From `web apis.md`

| Existing Content | Maps To | Usage |
|---|---|---|
| Big 20 snippet #1 (DOM querySelector/classList) | 1.1 DOM Querying step 2, 1.2 DOM Manipulation step 1-2 | Direct code panel content |
| Big 20 snippet #2 (addEventListener / CustomEvent) | 1.3 Events step 1, step 8 | Direct code panel content |
| Big 20 snippet #3 (fetch POST) | 2.1 Fetch step 1-2, 2.2 Request/Response | Direct code panel content |
| Big 20 snippet #5 (localStorage setItem/getItem) | 3.1 Web Storage steps 1-4 | Direct code panel content |
| Big 20 snippet #6 (setTimeout / setInterval) | 5.1 Timers steps 1, 7 | Direct code panel content |
| Big 20 snippet #7 (URL / searchParams) | 6.1 History & URL steps 1-2 | Direct code panel content |
| Big 20 snippet #8 (history.pushState / popstate) | 6.1 History & URL steps 3-6 | Direct code panel content |
| Big 20 snippet #11 (Clipboard) | 6.2 Clipboard steps 1, 4 | Direct code panel content |
| Big 20 snippet #13 (Web Workers main.js) | 6.3 Web Workers steps 1, 3, 7 | Direct code panel content |
| Big 20 snippet #15 (IntersectionObserver) | 4.1 IntersectionObserver steps 1-2, 7 | Direct code panel content |
| "Hooks" taxonomy (Events / Observers / Schedulers) | Section intro card + each sub-section header | Framing/orientation text |
| "Backend API vs Web API" explanation | Section 03 intro page / overview card | Direct adaptation as intro copy |
| Capability → hook quick-map | Learning paths and "related topics" footers | Navigation aid |
| Network vs Data Utilities streaming example | 2.4 Streaming Responses steps 3-6 | Direct code panel content |
| Alpine dashboard multi-API example | "Putting It Together" capstone page | As-is with annotation overlay |
| "DOM updates actually flow" explanation | 1.2 DOM Manipulation step 7 narration | Step narration text |
| Security & permission gates section | 6.2 Clipboard, Geolocation intro notes | Narration text |

### From Lydia Hallie's Video Transcript

| Transcript Section | Maps To | Usage |
|---|---|---|
| "Web APIs provide a set of interfaces that allow us to interact with the browser's features" | Section 03 intro / overview card headline | Direct quote / adaptation |
| "When we invoke such an API we're kind of just initiating that offloading" | Every topic's step 1-2 narration | Core mental model phrasing |
| Geolocation `getCurrentPosition` full walkthrough | 6.5 Geolocation all 6 steps | Near-verbatim step script |
| setTimeout narration (register → timer starts → Task Queue → call stack) | 5.1 setTimeout steps 1-6 | Near-verbatim step script |
| "The delay is not the delay until it gets moved onto the call stack — it's the delay until it gets moved to the Task Queue" | 5.1 setTimeout step 6 narration | Quote directly in step |
| fetch + .then walkthrough (pending Promise → network → fulfilled → Microtask Queue) | 2.1 Fetch all 8 steps | Near-verbatim step script |
| Microtask Queue definition (then/catch/finally, after await, queueMicrotask, MutationObserver) | 5.3 Scheduling Primitives step 2, 1.4 MutationObserver step 5 | Direct attribution and adaptation |
| Microtask starvation warning | 5.3 Scheduling Primitives step 3 wow moment | Direct adaptation |
| 51342 quiz execution order | Bonus challenge card for 5.3 Scheduling Primitives | Interactive quiz format |

### From `tutorial/03-web-apis/README.md`

| Existing Content | Maps To | Usage |
|---|---|---|
| Structured "Essential 20" list | Topic catalogue titles/descriptions | Section 6 card copy |
| Backend API vs Web API comparison table | Section intro card | Adapted as visualizer comparison panel |
| Three-tier Alpine filter (Core / Occasionally / Internally) | Topic difficulty guidance, learning path framing | Background framing |
| Learning path (Week 1/2-3/Month 2+) | Section 7 syllabus ordering | Direct influence |
| Related Topics links | Topic footer "next steps" | Navigation |

### From `web_platform_runtime_placemat.html`

| Existing Content | Maps To | Usage |
|---|---|---|
| Three-panel SVG architecture | Right panel "runtime panel" design for all topics | Design reference |
| Four-step Event Loop Cycle annotation | Persistent legend on every topic page | Direct text adaptation |
| Task Queue items (setTimeout, DOM events, postMessage, fetch handlers) | Topic 5.1, 1.3, 2.1 Browser Environment content | Visual element labels |
| Scheduler annotations (rAF before paint, requestIdleCallback idle, postTask priority) | 5.2 rAF and 5.3 Scheduling Primitives | Right panel content |
| Terminal Neon color system | All visualizer pages | CSS custom property mapping |
| JS Engine column layout (Call Stack + Microtask Queue + Language Runtime) | Left "JS Engine" panel structure for all topics | Direct layout reference |

### PNG Diagrams

None found in the source files (all visuals are inline SVG in `web_platform_runtime_placemat.html` or described textually). The placemat SVG can be referenced/embedded directly or used as a design reference for building interactive SVG components.

### Existing Visualizer HTML Files to Port Concepts From

- `/Users/dabraham/CascadeProjects/javascript-visualized/alpine_js_event_loop_visualizer_single_file_html.html` — Event loop visualizer with the call stack / Web APIs / queue panels. The structural HTML for the three-panel layout, step navigation controls (Prev/Next/Auto/Reset), and the CSS animation system can be ported directly to Web API topic pages. The existing js-viz-2 Event Loop visualizer at `01-javascript-fundamentals/event-loop/index.html` is the immediate reference.
- `/Users/dabraham/CascadeProjects/javascript-visualized/web_platform_runtime_placemat.html` — Full runtime placemat SVG; Browser Environment internal state diagram reference.

---

## 10. MVP Scope

Build these 10 topics first, in this order, based on existing content availability and learning impact:

| Priority | Topic | ID | Existing Content | Why First |
|---|---|---|---|---|
| 1 | setTimeout & setInterval | 05-01 | High (transcript, snippet) | Most familiar API; validates platform template; fullest step script available |
| 2 | Fetch API | 02-01 | High (transcript, snippet) | Immediate payoff for Event Loop section; Promise queue contrast |
| 3 | Events & Event Delegation | 01-03 | High (snippet, Big 20) | Every developer uses it; capture/bubble is genuinely surprising visually |
| 4 | Web Storage | 03-01 | High (snippet, README) | Beginner-accessible; "synchronous" surprise is the wow moment |
| 5 | IntersectionObserver | 04-01 | High (snippet, Alpine example) | Widely used; "vs scroll listener" motivation is perfectly pre-written |
| 6 | Geolocation | 06-05 | High (transcript is a complete script) | Transcript provides a near-complete step-by-step narration |
| 7 | History & URL APIs | 06-01 | High (two snippets, README) | SPA routing is universally wanted; pushState surprise is the wow |
| 8 | Web Workers | 06-03 | High (snippet, README) | Dual call stack is the most visually dramatic topic on the platform |
| 9 | MutationObserver | 01-04 | Medium (transcript, Big 20) | Microtask Queue placement is the critical concept; transcript names it |
| 10 | requestAnimationFrame | 05-02 | Medium (placemat, snippet, hooks) | Completes the timers sub-section; rAF vs setInterval comparison is a strong wow moment |

**Topics deferred to post-MVP** (insufficient existing content or higher complexity): AbortController, Request/Response/Headers, Streaming Responses, IndexedDB, Cache API, ResizeObserver, PerformanceObserver, Clipboard, Broadcast Channel.

**MVP success criteria:**
- All 10 topics have live visualizer pages at `03-web-apis/[topic]/index.html`.
- All 10 are linked as `badge-live` cards in `index.html` under a new `03 Web APIs` section.
- The right-panel Browser Environment box has topic-specific animated content (not a generic placeholder) for all 10.
- The Task Queue vs Microtask Queue routing arrow is visually distinct (orange vs cyan) on all applicable topics.
- The step narration for setTimeout and Geolocation can be read directly alongside Lydia Hallie's transcript and they should tell the same story.

---

*Document grounded in: `web apis.md`, `JavaScript Visualized - Event Loop, Web APIs.md` (Lydia Hallie transcript), `tutorial/03-web-apis/README.md`, `js-viz-2/index.html`, `js-viz-2/01-javascript-fundamentals/hoisting/index.html`, and `web_platform_runtime_placemat.html`.*
