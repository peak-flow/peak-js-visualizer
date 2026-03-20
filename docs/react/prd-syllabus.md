# React Visualizer — Product Requirements Document & Syllabus

**Platform:** js-viz-2 (extended)
**Module prefix:** `03-react/`
**Version:** 1.0 — MVP planning document
**Date:** 2026-03-19

---

## 1. Executive Summary

React Visualizer is a new module within the existing **JavaScript Visualized** platform (`js-viz-2`). It extends the proven pattern of single-file, no-build interactive visualizations — built with Alpine.js and Tailwind CSS — into the React learning domain.

Where the JavaScript Fundamentals module made invisible runtime mechanisms (the call stack, the event loop, closure scope chains) visible and interactive, the React Visualizer makes invisible React mechanisms visible: the render cycle, fiber reconciliation, hook call order, the virtual DOM diff, and effect cleanup.

The platform is **not a React tutorial in text**. It is a **visual debugger for mental models** — the kind of insight you normally only get after months of production debugging, delivered in animated, step-through form in a browser tab.

### Core thesis

React's hardest concepts are hard because they are invisible. A developer who has read every blog post about `useState` will still write stale-closure bugs until they can *see* the closure snapshot that gets captured on each render. A developer who "knows" the dependency array rules will still write infinite `useEffect` loops until they can see the re-render cycle animated in real time.

This platform makes those invisible mechanics tangible.

### Platform relationship

| Dimension | JS Fundamentals (existing) | React Visualizer (new) |
|---|---|---|
| Module directory | `01-javascript-fundamentals/` | `03-react/` |
| Tech stack | Alpine.js + Tailwind (CDN), single HTML files | Same — no build tools, no npm |
| Design system | Terminal Neon + 6 selectable themes | Same design tokens, same theme switcher |
| Audience | JavaScript learners, backend devs | JS devs learning React, class-component devs |
| Hero viz | Event Loop animated queue system | Component tree re-render panel |

---

## 2. Target Audience

### Primary: JavaScript developers learning React for the first time

Characteristics:
- Comfortable with modern JavaScript (ES6+, closures, promises)
- Has read the React docs or a tutorial but still feels confused
- Writes `useEffect` and is not certain when it runs or when it doesn't
- Has encountered a stale closure bug with `useState` and didn't understand why
- Understands *what* React does (re-renders on state change) but not *how*

Pain points this audience has explicitly:
- "I don't understand when useEffect runs vs when it doesn't"
- "Why doesn't my state update inside setTimeout?"
- "What does the dependency array actually check?"
- "When does a child re-render? How do I stop it?"
- "What even is the Virtual DOM — I know the phrase but not the mechanism"

### Secondary: Class-component developers moving to hooks

Characteristics:
- Built React apps with `componentDidMount`, `componentDidUpdate`, `shouldComponentUpdate`
- Migrating existing codebases or onboarding to hooks-first teams
- Knows lifecycle *names* but needs to remap them to `useEffect` patterns
- Confused by the mental model shift from imperative lifecycle to declarative dependencies

Specific confusions for this group:
- "Where is `componentDidMount` in hooks?"
- "How do I replicate `shouldComponentUpdate` with hooks?"
- "Why does my cleanup run more than I expect in development?"
- "`useReducer` vs Redux — what changed?"

### Out of scope (for MVP)

- Complete beginners to JavaScript (prerequisite: JS Fundamentals module)
- React Native developers (though concepts are transferable)
- Next.js / server components (advanced — post-MVP roadmap)
- Testing React components

---

## 3. Learning Objectives

By the end of the full curriculum, a learner will be able to:

### Foundation
1. Explain what JSX compiles to and why `React.createElement` matters for understanding rendering
2. Articulate the difference between a render (calling the function) and a commit (updating the DOM)
3. Describe what triggers a re-render and what does not
4. Predict which components re-render when state changes at a given level of the tree

### Hooks
5. Explain the closure snapshot model: why `useState` captures the value at render time, not a live reference
6. Identify stale closure bugs in `useEffect` before running code
7. Write a correct `useEffect` dependency array by reasoning about what values the effect reads
8. Distinguish between `useRef` (mutable, does not re-render) and `useState` (immutable snapshot, triggers re-render)
9. Explain when `useMemo` and `useCallback` help performance and when they are premature optimization
10. Implement `useReducer` for state that has multiple sub-values or complex update logic
11. Thread context through a component tree without prop-drilling using `useContext`

### Lifecycle
12. Map the three `useEffect` patterns (no array, empty array, dependency array) to specific trigger conditions
13. Write cleanup functions that correctly cancel subscriptions, timers, and event listeners
14. Explain why React 18 Strict Mode double-invokes effects in development and what this validates

### Patterns
15. Extract reusable stateful logic into custom hooks
16. Explain when to use compound components, render props, and HOCs — and when not to
17. Distinguish controlled from uncontrolled inputs and choose the appropriate pattern

### Performance
18. Use `React.memo` with referential equality awareness (why it fails with inline objects/callbacks)
19. Apply `lazy` and `Suspense` for code splitting
20. Read the React Profiler to identify wasted renders

---

## 4. Platform Design Notes

### Core mental models to visualize

These are the mechanisms that distinguish expert React developers from beginners. Each has a corresponding visualization concept.

#### 4.1 The render cycle

Every state change calls the component function again — the whole function body re-executes. This is not patching; it is a fresh call. The component is a *description* of UI returned as JSX. React diffed the output against the previous output.

**Visualization concept:** A component function card that "flashes" or pulses on each render, with a counter showing render count. Code lines inside the function are highlighted as they execute. Local variables are shown being re-created on each call.

#### 4.2 Fiber reconciliation

React Fiber is the engine that schedules and processes renders. It builds a work-in-progress fiber tree, compares it to the current tree, computes the minimal set of DOM mutations, then commits. The reconciler can pause, abort, or resume work.

**Visualization concept:** Two parallel trees — "current" (what's in the DOM) and "work in progress" — with a diff animation showing which nodes change, which are reused, and which are removed. Arrows connecting the commit phase to actual DOM nodes.

#### 4.3 Hook call order (Rules of Hooks)

React stores hook state in a linked list indexed by call order. If hooks are called conditionally, the order changes between renders and the state assignments misalign. This is why the Rules of Hooks exist — not as an arbitrary rule, but as a necessity of the data structure.

**Visualization concept:** A slot-by-slot linked list that persists across renders. Each hook call is a slot. The visualization shows what happens when a conditional hook skips a slot — every subsequent hook reads from the wrong slot. This is the moment of "oh, NOW I understand the rule."

#### 4.4 The Virtual DOM diff

React creates a new element tree on each render, compares it to the previous tree (reconciliation), and produces a list of mutations. It only updates the parts of the real DOM that changed.

**Visualization concept:** Side-by-side before/after element trees with colored edges: green for new nodes, gray for unchanged, yellow for updated props, red for removed. Then a "commit" animation where only the changed nodes light up in the real DOM representation.

#### 4.5 useState closure trap (the #1 confusing concept)

When you call `useState`, the state value is captured in the closure of that render call. If you reference the state inside a `setTimeout` or `useEffect` without listing it as a dependency, you get the value from the render when the closure was created — not the current value.

**Visualization concept (the hero animation for useState):** Show two timelines — "render timeline" and "real time". Each render creates a labeled snapshot bubble containing the value of `count` at that moment. A `setTimeout` callback is shown attached to its originating render's snapshot, not the latest one. When it fires, it reads from the old bubble. The learner sees *why* the stale value appears — the closure is physically connected to the old render's snapshot.

#### 4.6 useEffect dependency array (the #2 confusing concept)

The dependency array tells React: "re-run this effect when any of these values change." React uses `Object.is` comparison. The three modes — no array (run every render), empty array (run once), filled array (run when deps change) — are often misunderstood as "timers" rather than as "reactive subscriptions."

**Visualization concept:** A dependency comparison panel showing the previous render's values next to the current render's values, with checkmarks or X marks for each dep. The effect is shown as a function attached by a wire to its dependencies. Changing a dep "breaks" the old wire and fires the effect. A cleanup function animation shows the old effect being torn down before the new one runs.

#### 4.7 Component tree re-render highlighting (the hero panel concept)

This is the **defining visualization** of the entire React Visualizer module — the concept that makes everything else click.

The panel displays a component tree (e.g., `<App> → <Header>, <Main> → <List> → <Item x5>`). When state changes in one component, the visualization shows:
- Which components re-render (flash/pulse in cyan)
- Which components are skipped (gray, stable)
- Which components re-render unnecessarily (pulse in orange/warn) and why
- How `React.memo` changes the propagation pattern

This panel should appear in nearly every topic's visualization. It is the common visual language of the entire module.

### Design system continuity

The React Visualizer inherits the entire design system from `index.html`:
- Same CSS custom property token set (7 themes: neon, obsidian, synth, slate, github, paper, lavender)
- Same sticky navbar, theme switcher, section/card grid layout
- Same `badge-beginner / badge-intermediate / badge-advanced` difficulty labels
- Same `topic-card.live` hover effects (glow border, gradient top bar, `card-action` reveal)
- Same `Fira Code` monospace font for all code elements

React-specific additions to the design language:
- **React blue accent:** `#61dafb` (the React logo color) as an optional accent for React-specific UI elements — not replacing the existing `--a1` cyan but used as a secondary identifier in component tree diagrams
- **Re-render flash animation:** A `@keyframes rerender-flash` animation: `box-shadow: 0 0 0 2px #06b6d4; background briefly highlights then fades` — applied to component tree nodes when they re-render
- **Hook slot visualization:** A compact vertical list of labeled boxes (Slot 0, Slot 1, ...) rendered in `Fira Code` with their current values, similar to a watch panel in a debugger

### Interaction model

Every topic visualization follows the same interaction model established by the Event Loop visualizer:

1. **Code panel** (left): Syntax-highlighted code with the current active line highlighted in cyan
2. **Visualization panel** (right or center): The animated state diagram
3. **Explanation panel** (bottom or right rail): Step description in plain English
4. **Controls:** "Next →", "Prev ←", "Auto Play", "Reset" — same button styles as existing event loop
5. **Step counter:** `Step 3 / 9` in `Fira Code` monospace

Speed control (play speed slider) is recommended for all auto-play sequences given the added complexity of React visualizations.

---

## 5. Topic Catalogue

Each topic entry includes: icon, title, description, difficulty, estimated step count, visualizer concept, and the "wow moment" — the single insight that makes the visualization worth building.

---

### Section 01: JSX & Rendering

**Section premise:** Before understanding hooks, a developer must understand what React *does* with the code they write. JSX is not HTML. Rendering is not painting. The Virtual DOM is a data structure, not a metaphor.

---

**01-01 — JSX Transform**
- Icon: `<>`
- Title: JSX is Not HTML
- Description: JSX syntax is compiled by Babel or the new automatic JSX transform into `React.createElement()` calls. Understanding this makes props, children, and expressions feel inevitable rather than magical.
- Difficulty: Beginner
- Steps: 8
- Visualizer concept: Split-screen "write / compile" panel. Left side shows JSX. Right side shows the equivalent `createElement` call tree, generated node by node as the left side is highlighted. Attributes become the props object. Children become the third argument. Nesting becomes nesting.
- Wow moment: "Oh — JSX is just a function call. `<div className='box'>Hello</div>` is literally `createElement('div', {className: 'box'}, 'Hello')`. It's JavaScript all the way down."

---

**01-02 — createElement & the React Element**
- Icon: `{}`
- Title: Elements Are Plain Objects
- Description: `React.createElement` returns a plain JavaScript object — a React element. It is not a DOM node. It is a description. Understanding this object structure reveals why React is fast (comparing objects is cheap) and why mutations are wrong.
- Difficulty: Beginner
- Steps: 7
- Visualizer concept: An animated object inspector showing the shape of a React element: `{ type, props, key, ref, $$typeof }`. Each field is revealed with a tooltip explaining its role. Then a "render" button replaces the object with an actual DOM node, illustrating the two-step create → commit process.
- Wow moment: "A React element is just a `{ type: 'div', props: { children: 'Hello' } }` object. When I write JSX I'm building a data structure, not touching the DOM."

---

**01-03 — Rendering to the DOM (Render & Commit)**
- Icon: `⚡`
- Title: Render Phase vs Commit Phase
- Description: React separates its work into two distinct phases. The render phase is pure — it calls component functions and builds the new element tree. The commit phase is where side effects happen and the DOM is actually mutated. This distinction is fundamental to understanding concurrent features.
- Difficulty: Beginner
- Steps: 10
- Visualizer concept: Two-column timeline. Left column: Render Phase — component functions firing, new element tree being assembled, diff algorithm comparing old and new trees. Right column (grayed out during render): Commit Phase — the list of DOM mutations queued, then committed in order. A clear visual boundary between the two phases.
- Wow moment: "React calls my component *before* touching the DOM. My function just returns a description. React decides when and how to update the DOM separately."

---

**01-04 — Keys in Lists**
- Icon: `🔑`
- Title: Keys Are Identity, Not Index
- Description: When React reconciles a list, it uses keys to track which element is which across renders. Using array index as a key causes bugs when items reorder — React thinks it's the same element with changed props, not a different element. Unique, stable keys tell React "this is the same item moved, not a new item replacing an old one."
- Difficulty: Beginner
- Steps: 9
- Visualizer concept: An animated list of items with both "index key" and "stable key" modes. In index-key mode: drag an item to reorder, and watch React perform unnecessary full-re-renders (all items flash orange). In stable-key mode: drag the same item, and watch React correctly identify the moved item and update only the container (one green flash). The DOM mutations are shown as a list: `[remove, insert]` vs `[move]`.
- Wow moment: "Without a stable key, React doesn't know which item is which. It assumes position == identity, destroys and recreates elements unnecessarily, and loses local state inside list items."

---

**01-05 — Conditional Rendering**
- Icon: `?:`
- Title: Conditional Rendering & Mounting
- Description: Conditional rendering in React is not show/hide — it is mount/unmount. When a component disappears from the JSX tree, it is unmounted: its state is destroyed. When it reappears, it is a fresh mount with fresh state. This is frequently misunderstood by developers coming from Vue's `v-show` or CSS `display:none`.
- Difficulty: Beginner
- Steps: 8
- Visualizer concept: Component tree panel with a toggle button. When the condition is false, the target component node is removed from the tree (fade out + collapse). Its local state counter resets. When the condition is true again, a new node appears (fade in) with state initialized to zero. Compare to a CSS `display:none` approach shown alongside — the state persists in the CSS version. The contrast makes the mental model clear.
- Wow moment: "Conditional rendering doesn't hide my component — it destroys it. All its state is gone. If I want to preserve state, I need to keep the component mounted."

---

**01-06 — React.StrictMode & Double Rendering (Dev Behavior)**
- Icon: `🔍`
- Title: Why Does My Component Render Twice?
- Description: In development, React.StrictMode intentionally renders components twice to help detect side effects in the render phase. This catches bugs early but confuses developers who see their console.log fire twice or their component appear to initialize twice.
- Difficulty: Beginner
- Steps: 7
- Visualizer concept: A component function card showing the "first render" (shown in faded/ghost styling — this is the probe render, discarded) followed by the "real render" (full opacity). The component's initial state value is shown being established from the real render only. A toggle switches between StrictMode ON and OFF to show the behavior difference.
- Wow moment: "React intentionally runs my component twice in development — the first time is a probe to catch mutations, and the result is thrown away. Only the second render is real. This explains my doubled logs."

---

### Section 02: Components & Props

**Section premise:** React's component model — the tree, props as input, lifting state as the communication pattern — is the foundation for everything else. Getting this section right establishes the component tree visualization as the visual language for the rest of the curriculum.

---

**02-01 — Function Components**
- Icon: `ƒ`
- Title: Components Are Functions
- Description: A React function component is a pure function: it takes props as input and returns JSX (a React element tree) as output. It should have no side effects in the function body. Every render is a fresh call.
- Difficulty: Beginner
- Steps: 7
- Visualizer concept: A function card that animates the props object flowing in from the top, the function body executing (local variables appearing), and JSX flowing out at the bottom into the element tree below. The function card flashes and re-executes when props change.
- Wow moment: "My component is just a function. React calls it, gets back a description of what to render, and does the rest. I don't control *when* it runs — React does."

---

**02-02 — Props (Inputs to Components)**
- Icon: `→`
- Title: Props Flow Down the Tree
- Description: Props are the primary mechanism for passing data from parent to child. They are read-only inside the receiving component — mutating props is a violation of the React model. Understanding one-way data flow is prerequisite to understanding lifting state.
- Difficulty: Beginner
- Steps: 8
- Visualizer concept: Component tree panel (the hero panel) with a "props waterfall" animation. A value is shown at the parent level, then animated flowing down through the tree along the edges to child components. Each child receives a colored prop label. Mutating a prop inside a child triggers a warning flash (red border) with the message "props are read-only."
- Wow moment: "Data only flows down in React. If a child needs to change something in the parent, it must call a function that the parent passed down. This one-way constraint is what makes React apps predictable."

---

**02-03 — PropTypes & Type Safety**
- Icon: `✔`
- Title: Validating Props with PropTypes
- Description: PropTypes provide runtime type checking for component props in development. They catch bugs at the source (wrong data passed to a component) rather than at the symptom (unexpected rendering behavior further down the tree).
- Difficulty: Beginner
- Steps: 6
- Visualizer concept: A prop validation gate animation — props enter the component through a gate, and the PropTypes schema is shown as a filter with rules. Valid props pass through (green). Invalid props (wrong type, missing required) trigger a warning panel with the exact warning React would log. A TypeScript comparison annotation is shown alongside noting that TS moves this to compile time.
- Wow moment: "PropTypes check my component's inputs and tell me exactly which prop is wrong and why, before the bug ripples through the UI."

---

**02-04 — The children Prop**
- Icon: `[·]`
- Title: children Is Just Another Prop
- Description: `props.children` is whatever JSX was placed between the opening and closing tags of a component. It can be a string, a single element, an array of elements, or a function (render prop pattern). Understanding children unlocks composition patterns.
- Difficulty: Beginner
- Steps: 8
- Visualizer concept: A "component wrapper" animation. A `<Card>` component is shown with different content placed between its tags — text, a list, another component. Each case shows the resulting `props.children` value in an object inspector panel. A React.Children API example shows how to iterate, map, and count children.
- Wow moment: "children is not special syntax — it's just the `children` key in the props object. Any component can accept children. This is how layout wrappers, modals, and tabs work."

---

**02-05 — Component Composition**
- Icon: `⬡`
- Title: Composing Components (Slots Pattern)
- Description: Rather than configuring complex components with many props, the composition pattern passes components as props (or children), allowing the parent to control structure while the child controls layout. This is React's primary alternative to inheritance.
- Difficulty: Intermediate
- Steps: 9
- Visualizer concept: A side-by-side comparison: "props-heavy" approach (a `<Dialog>` with `headerText`, `bodyText`, `footerText` props) vs "composition" approach (`<Dialog>` accepting `header={}`, `body={}`, `footer={}` slot props). The composition version shows different components being slotted in at each position, with the tree updating to reflect what was passed.
- Wow moment: "Instead of making components accept every possible configuration via props, I can make them accept other components as props. The parent decides what goes where, not the component itself."

---

**02-06 — Lifting State**
- Icon: `↑`
- Title: Lifting State to the Lowest Common Ancestor
- Description: When two sibling components need to share state, the state must be moved to their nearest common ancestor, which then passes it down via props and passes update callbacks down to the children. This is the fundamental React data flow pattern.
- Difficulty: Intermediate
- Steps: 11
- Visualizer concept: The hero panel in a three-phase animation. Phase 1: State is local to each sibling (they are out of sync). Phase 2: State is moved to the parent (the parent component flashes, gains a state badge). Phase 3: Props flow down to both siblings (now in sync), and a callback arrow flows up from the child to the parent on user interaction. The re-render cascade from parent to both children is shown with the re-render flash.
- Wow moment: "Sibling components can't talk to each other directly. They must both talk to their parent. The parent holds the truth; siblings receive it as props."

---

### Section 03: Core Hooks

**Section premise:** This is the heart of the curriculum. Hooks are the mechanism. The closure trap and the dependency array are the two most commonly misunderstood behaviors in modern React. This section is the deepest and most visually ambitious.

---

**03-01 — useState: The Basics**
- Icon: `S`
- Title: useState — State That Persists Across Renders
- Description: `useState` declares a state variable that persists between function calls. Unlike a local variable (which is recreated on each render and lost), state survives renders. Calling the setter triggers a re-render with the new value.
- Difficulty: Beginner
- Steps: 9
- Visualizer concept: Two side-by-side panels. Left: a "regular variable" approach — the variable resets to 0 on each render call, no persistence. Right: a `useState` approach — the value slot persists between renders (shown as a labeled box outside the function, connected back in by a wire). Clicking the counter triggers a re-render animation: the function card flashes, the state slot value updates, and the new value flows into the new render.
- Wow moment: "useState stores the value *outside* my component function. When React calls my function again, it retrieves the stored value rather than creating a new variable. The function re-runs; the state persists."

---

**03-02 — useState: The Closure Trap (Stale State)**
- Icon: `⚠`
- Title: useState — The Stale Closure Trap
- Description: State captured in a closure reflects the value at the time the closure was created, not the current value. This is the #1 source of bugs for developers learning React. It affects `setTimeout`, `setInterval`, event handlers registered without cleanup, and `useEffect` with missing dependencies.
- Difficulty: Intermediate
- Steps: 12
- Visualizer concept: **The signature animation of the React Visualizer module.** A vertical timeline of render snapshots — each render is a labeled "snapshot bubble" containing the value of `count` at that render (e.g., Render #1: count=0, Render #2: count=1, Render #3: count=2). A `setTimeout` is shown as a thread attached to its originating snapshot bubble. When the timeout fires (after renders #2 and #3 have happened), the thread is shown going back to its original bubble (count=0) to read the value. The output is "stale." The fix (functional updater `setCount(prev => prev + 1)`) is shown with the thread reading from a "live feed" instead of a snapshot.
- Wow moment: "The setTimeout callback is a photograph of state at render #1. It doesn't know about renders #2 or #3. Using the functional updater form bypasses the snapshot — it receives the latest state from React directly."

---

**03-03 — useState: Batched Updates**
- Icon: `⟳`
- Title: useState — React Batches State Updates
- Description: React 18 batches all state updates within event handlers (and most async contexts) into a single re-render. Multiple `setState` calls in one function do not cause multiple re-renders. Understanding batching prevents over-optimization and explains why state doesn't update "immediately."
- Difficulty: Intermediate
- Steps: 8
- Visualizer concept: A "state update queue" panel. Three `setState` calls fire in sequence inside one event handler. Instead of three re-render flashes, the updates are shown queuing up in a buffer. After the event handler returns, React processes the queue and performs a single re-render. The single flash makes the batching visible.
- Wow moment: "React doesn't re-render after every setState call. It batches all the updates from an event handler, merges them, and renders once. This is why `console.log(state)` right after `setState` shows the old value."

---

**03-04 — useEffect: The Three Modes**
- Icon: `~`
- Title: useEffect — Synchronizing with the Outside World
- Description: `useEffect` runs after renders to synchronize React with external systems: subscriptions, timers, DOM APIs, server calls. The three dependency array modes (no array, empty array, specific deps) control when the synchronization runs.
- Difficulty: Beginner
- Steps: 10
- Visualizer concept: A three-panel comparison of the three modes, each with a render timeline showing when the effect fires. No array: fires after every render (effect icon lights up on every render arrow). Empty array: fires only after mount (effect icon lights up once, then stays gray). Specific dep: fires only when the dep changes (effect icon lights up on renders where the dep value changed, stays gray otherwise). A "dep comparison table" shows the `Object.is` check on each render.
- Wow moment: "The dependency array is not a filter on *when* to run — it's a declaration of *what this effect depends on*. React uses it to know when the effect needs to re-synchronize."

---

**03-05 — useEffect: Cleanup Functions**
- Icon: `✕`
- Title: useEffect — Cleanup and Teardown
- Description: Effects that subscribe to external sources must return a cleanup function. The cleanup runs before the effect fires again (on dep change) and when the component unmounts. Without cleanup, subscriptions and event listeners accumulate.
- Difficulty: Intermediate
- Steps: 11
- Visualizer concept: A "subscription lifecycle" animation. An effect fires and creates a subscription (shown as a wire between the component and an external source). On the next render (with dep change), the cleanup runs first — the old wire is cut with a visual snip animation. Then the new effect fires and creates a new wire. On unmount, the final cleanup cuts the last wire. A "without cleanup" bad path shows wires accumulating and overlapping (memory leak visual).
- Wow moment: "Cleanup is not optional — it's how React keeps effects synchronized. The cleanup from render N runs *before* the effect from render N+1. It's not just about unmount."

---

**03-06 — useEffect: Dependency Array Deep Dive**
- Icon: `[]`
- Title: useEffect — The Dependency Array Is a Contract
- Description: Every value used inside a `useEffect` that comes from props, state, or outer scope must be in the dependency array. This is not a performance hint — it's a correctness contract. The ESLint `exhaustive-deps` rule enforces it. Understanding why (stale closures again) makes the rule feel necessary, not arbitrary.
- Difficulty: Intermediate
- Steps: 12
- Visualizer concept: An effect with multiple dependencies. A "deps inspector" panel shows each dependency's previous value and current value side by side. `Object.is` comparison results are shown (equal = gray, changed = yellow). The effect fires only when at least one dep changed. An "object dep trap" sub-animation shows an inline object `{}` as a dep — it fails Object.is every render (new reference), causing the effect to run on every render despite looking stable.
- Wow moment: "An empty dependency array doesn't mean 'run once' — it means 'this effect has no dependencies.' If the effect *does* use state or props but the array is empty, the effect has stale closures forever."

---

**03-07 — useRef**
- Icon: `↗`
- Title: useRef — Mutable Values Without Re-renders
- Description: `useRef` returns a mutable container (`{ current: value }`) that persists across renders but does NOT trigger a re-render when `.current` changes. This makes it the right tool for: storing previous values, holding DOM references, storing timer IDs, and escaping stale closure traps.
- Difficulty: Intermediate
- Steps: 9
- Visualizer concept: A side-by-side comparison: `useState` vs `useRef` for a timer ID. The `useState` version shows a re-render triggered every time the timer ID "state" is set. The `useRef` version shows the `current` value updating silently, with zero re-renders. A "DOM ref" sub-animation shows a ref being attached to a DOM node via the `ref` prop, and `ref.current` pointing directly to the element.
- Wow moment: "useRef is a box that persists but doesn't notify React when you change it. useState is a box that persists AND notifies React. Use useRef when you need to remember something but don't want to trigger a render."

---

**03-08 — useMemo**
- Icon: `⚡`
- Title: useMemo — Memoizing Expensive Computations
- Description: `useMemo` caches the result of a computation and only recomputes it when its dependencies change. It is an optimization — memoizing cheap computations has overhead that can exceed the savings. The visualization clarifies when useMemo helps and when it is premature.
- Difficulty: Intermediate
- Steps: 10
- Visualizer concept: A component that computes an expensive sorted/filtered list from a prop array. Two panels: "without useMemo" shows the computation running on every render (even when the array prop didn't change — e.g., other state changed). "With useMemo" shows the computation returning the cached value on renders where the dep didn't change (cache hit, shown in green) and recomputing on renders where the dep did change (cache miss, shown in yellow). A cost counter shows cycles "saved."
- Wow moment: "useMemo doesn't skip renders — it skips work *inside* renders. If the expensive computation's inputs haven't changed, return the cached result instead of recomputing."

---

**03-09 — useCallback**
- Icon: `ƒ→`
- Title: useCallback — Stable Function References
- Description: `useCallback` returns a memoized version of a callback function. It is primarily useful when passing callbacks to child components wrapped in `React.memo` — without it, a new function reference is created on every render, defeating memoization. The relationship between useCallback and React.memo is the key insight.
- Difficulty: Intermediate
- Steps: 10
- Visualizer concept: A parent-child pair where the parent passes an `onClick` handler to a `React.memo` child. Without `useCallback`: parent re-renders, new function reference created (shown as a new box with a new memory address label), `React.memo` comparison fails (reference check fails), child re-renders unnecessarily. With `useCallback`: parent re-renders, same function reference returned (same box, same address label), `React.memo` comparison passes, child stays gray (no re-render).
- Wow moment: "Every render creates new function instances. useCallback makes React reuse the same function instance across renders. Without it, `React.memo` on a child is useless if you pass it a callback defined inline."

---

**03-10 — useContext**
- Icon: `◈`
- Title: useContext — Reading From the Context Tree
- Description: Context provides a way to pass data through the component tree without manually passing props at every level. Any component in the tree can read from a context value. Context changes cause all consumers to re-render — this is a common performance footgun.
- Difficulty: Intermediate
- Steps: 10
- Visualizer concept: A component tree panel with a context "broadcast" animation. The Provider is shown at the top of the tree with a value. When the context value changes, a "broadcast wave" animation propagates down the tree, lighting up all Consumer/useContext components. Non-consumer components stay dark. A "context split" sub-animation shows how splitting context into smaller pieces reduces the re-render surface area.
- Wow moment: "Context doesn't just pass data down — it creates a subscription. Every component that reads a context value re-renders whenever that context changes, even if the specific value it reads didn't change."

---

**03-11 — useReducer**
- Icon: `Δ`
- Title: useReducer — Complex State with Actions
- Description: `useReducer` is an alternative to `useState` for managing complex state with multiple sub-values or state transitions that follow defined patterns. It takes a reducer function and initial state, returns current state and a dispatch function. The pattern is analogous to Redux at the component level.
- Difficulty: Intermediate
- Steps: 11
- Visualizer concept: A shopping cart state machine. The current state object is shown in a panel. Dispatch actions (ADD_ITEM, REMOVE_ITEM, UPDATE_QTY, CLEAR) are shown as labeled buttons. Clicking a button animates: action object flows into the reducer function, reducer applies logic and returns next state, state panel updates with a diff highlight on changed fields. The "reducer is pure" constraint is shown — a side-effect attempt inside the reducer triggers a warning animation.
- Wow moment: "useReducer moves state update logic out of event handlers and into a pure function. All state transitions are explicit, named, and testable. I can see every possible state change in one place."

---

**03-12 — useId**
- Icon: `#`
- Title: useId — Stable IDs for Accessibility
- Description: `useId` generates a unique, stable ID that is consistent between server and client renders. It solves the problem of needing unique IDs for form labels and ARIA attributes without generating them manually (which causes hydration mismatches in SSR contexts).
- Difficulty: Beginner
- Steps: 6
- Visualizer concept: A form with a label-input pair. The `useId` value is shown being generated and used as both the `htmlFor` of the label and the `id` of the input. A "multiple instances" animation shows the same component rendered three times — each gets a unique ID (`:r0:`, `:r1:`, `:r2:`). The accessibility connection (clicking label focuses input) is shown working correctly because the IDs match.
- Wow moment: "useId generates unique IDs that survive SSR hydration. I never need `Math.random()` or a counter for accessibility IDs again."

---

**03-13 — useTransition**
- Icon: `»`
- Title: useTransition — Non-Blocking UI Updates
- Description: `useTransition` marks a state update as non-urgent, allowing React to interrupt it if more urgent work (like user input) arrives. This enables keeping the UI responsive during heavy re-renders. The `isPending` flag lets you show a loading indicator while the transition is in progress.
- Difficulty: Advanced
- Steps: 10
- Visualizer concept: A large list that re-renders slowly on filter input. "Without useTransition": typing a character blocks the input field until the list finishes rendering (input freezes). "With useTransition": the state update for the list is deferred; the input remains responsive (no freeze). The `isPending` state is shown toggling, triggering a "loading" overlay on the list. React's scheduling priority lanes are shown as a metaphor for urgent vs non-urgent work.
- Wow moment: "useTransition tells React 'this update is not urgent.' React can pause it, work on the urgent input update, then come back and finish the list. The browser never freezes."

---

### Section 04: Component Lifecycle

**Section premise:** Class component lifecycle was a sequence of named callbacks. Hooks-based lifecycle is a consequence of the render cycle and effect system — not named callbacks, but emergent behaviors. This section bridges the gap for developers from both backgrounds.

---

**04-01 — Mount, Update, Unmount**
- Icon: `↕`
- Title: The Three Phases of a Component's Life
- Description: Every React component goes through three phases: mounting (first render, DOM insertion), updating (subsequent renders triggered by state or prop changes), and unmounting (removal from the tree and DOM). `useEffect` covers all three phases depending on its dependency array configuration.
- Difficulty: Beginner
- Steps: 10
- Visualizer concept: A component lifecycle timeline — a horizontal bar representing the component's existence. Three phases are color-coded. Mount: the component node fades in and the useEffect with empty array fires. Update: multiple re-render flashes on the component node, useEffect with dep fires on the ones where deps changed. Unmount: the component node fades out, cleanup functions run. A class component comparison table appears as an overlay: `componentDidMount` → `useEffect(fn, [])`, `componentDidUpdate` → `useEffect(fn, [deps])`, `componentWillUnmount` → cleanup function.
- Wow moment: "There's no 'lifecycle method' in hooks — there are just effects. Mount, update, and unmount are described by which effect deps change (or don't). One pattern, three behaviors."

---

**04-02 — Cleanup Functions in Depth**
- Icon: `↩`
- Title: Cleanup — Preventing Memory Leaks
- Description: A deep dive into writing and debugging cleanup functions: canceling fetch requests with AbortController, clearing timeouts/intervals, removing event listeners, and unsubscribing from observables. Without cleanup, these accumulate as ghost listeners and cause subtle bugs.
- Difficulty: Intermediate
- Steps: 11
- Visualizer concept: Four scenarios shown sequentially — each with a "leak" panel and a "fixed" panel. Timer: without cleanup, multiple overlapping intervals fire after component re-mounts. With cleanup: interval is cleared, only one timer active. Fetch: without cleanup, stale responses update state after the component unmounts (simulated error). With AbortController: the fetch is cancelled on unmount. Event listener: without cleanup, listeners stack up. With cleanup: one listener at a time.
- Wow moment: "Every effect that creates a subscription must destroy it. Return a cleanup function. React runs it before the next effect fires and when the component unmounts. It's not optional for async effects."

---

**04-03 — Strict Mode Double-Invocation of Effects**
- Icon: `×2`
- Title: Strict Mode — React Mounts Twice on Purpose
- Description: In React 18 development mode, Strict Mode mounts components, unmounts them, then mounts them again. This validates that effects properly clean up after themselves — if cleanup is missing or broken, the double-mount reveals it. Production behavior is a single mount.
- Difficulty: Intermediate
- Steps: 9
- Visualizer concept: A component mount sequence showing the Strict Mode pattern: mount → effect fires → cleanup runs → mount again → effect fires again. In the "broken cleanup" version, the second effect creates a duplicate subscription (shown as overlapping wires). In the "correct cleanup" version, the cleanup from the first mount tears down properly, and the second mount has only one clean subscription.
- Wow moment: "Strict Mode's double-mount is a bug detector, not a bug. If my effect looks wrong when mounted twice, it means my cleanup is broken. Strict Mode found the bug before production did."

---

**04-04 — Race Conditions in useEffect**
- Icon: `⚔`
- Title: Async Effects and Race Conditions
- Description: When a `useEffect` performs an async fetch and its dependency changes before the fetch completes, the responses can arrive out of order — the stale response overwrites the fresh one. This is a race condition. The fix requires either AbortController or a "stale flag" pattern.
- Difficulty: Advanced
- Steps: 12
- Visualizer concept: A search input with an async "API call" animation. Two rapid searches fire: Search A and Search B. Search B's request completes first (faster). Search A completes second and overwrites the result with the wrong data. The timeline shows the out-of-order response arrival. The fixed version shows AbortController cancelling Search A before Search B fires, ensuring only the most recent response updates state.
- Wow moment: "Network responses don't arrive in the order requests were made. If I start a new fetch before the old one completes, I must cancel the old one. AbortController is the standard tool."

---

**04-05 — The Dependency Array Linting Rules**
- Icon: `🔎`
- Title: exhaustive-deps — The Linting Rule That Teaches You React
- Description: The `react-hooks/exhaustive-deps` ESLint rule enforces that every value used in a `useEffect` (or similar hook) is listed in the dependency array. Rather than viewing the rule as an annoyance, understanding it as a stale closure detector makes it invaluable. This topic explains every common warning and its correct fix.
- Difficulty: Intermediate
- Steps: 10
- Visualizer concept: A series of linting scenarios — each showing an effect with a dependency warning. The visualizer shows *why* each warning exists: what stale value would be read if the dep were omitted. The correct fixes are shown alongside: add the dep, move the value inside the effect, use useCallback to stabilize a function dep, or use a ref to escape the subscription.
- Wow moment: "The linter isn't complaining about formatting — it's telling me my effect will read stale data. Every exhaustive-deps warning is a potential bug. I should listen to it."

---

### Section 05: Patterns

**Section premise:** Patterns are reusable solutions to recurring React architecture problems. Some are idiomatic React today; others (HOCs, render props) are legacy patterns developers will encounter in existing codebases.

---

**05-01 — Custom Hooks**
- Icon: `⚙`
- Title: Custom Hooks — Extracting Stateful Logic
- Description: A custom hook is any function that starts with `use` and calls other hooks internally. It allows extracting stateful logic (fetching, form state, media queries, subscriptions) into reusable functions without sharing component state between components — each component gets its own instance.
- Difficulty: Intermediate
- Steps: 10
- Visualizer concept: An animation showing the same `useEffect` + `useState` fetch pattern duplicated across three components. Then the extraction: the logic moves into a `useFetch` function. Each component calls `useFetch` and gets its own independent state instance (three separate state boxes appear, one per component). The visual confirms that custom hooks share logic, not state.
- Wow moment: "A custom hook is not a shared state container — it's a shared state *pattern*. Each component that calls it gets its own private copy of the state. The logic is shared; the state is not."

---

**05-02 — Render Props**
- Icon: `ƒ()`
- Title: Render Props — Functions as Children
- Description: The render prop pattern passes a function as a prop (often `children`) that the component calls to produce its output. This allows the component to share its behavior and state with whatever rendering logic the consumer provides. It predates hooks and is still found in many libraries.
- Difficulty: Intermediate
- Steps: 9
- Visualizer concept: A `<Mouse>` component that tracks cursor position and calls `props.children(mousePosition)`. The animation shows: Mouse component has state (x, y). Consumer provides a render function via children. Mouse calls `children({x, y})`. The rendering outcome changes based on what the consumer renders with the coordinates. Compared to the equivalent custom hook `useMouse()` to show how hooks replace the pattern.
- Wow moment: "Render props let a component share its state with the consumer's rendering logic. Hooks achieve the same goal more cleanly — but I'll see render props in every pre-hooks library."

---

**05-03 — Higher-Order Components (HOC Pattern)**
- Icon: `⬡⬡`
- Title: Higher-Order Components — The Legacy Wrapper Pattern
- Description: A Higher-Order Component is a function that takes a component and returns a new, enhanced component. HOCs were the primary code reuse mechanism before hooks. They are still found in libraries like React Router v5, Redux's `connect()`, and many class-component codebases.
- Difficulty: Intermediate
- Steps: 9
- Visualizer concept: A `withAuth` HOC wrapping a `<Dashboard>` component. The animation shows the wrapper component appearing around Dashboard in the component tree. The HOC checks auth state, conditionally rendering the wrapped component or a redirect. The component tree shows the extra wrapper layer HOCs introduce (HOC hell visualization). The equivalent custom hook approach is shown without the extra tree layer.
- Wow moment: "HOCs solve the same problem as custom hooks but add an extra component to the tree for every HOC applied. With hooks, I get the same behavior without wrapping my component tree in layers."

---

**05-04 — Compound Components**
- Icon: `⊞`
- Title: Compound Components — Flexible API Design
- Description: The compound component pattern creates a group of components that share implicit state through context. Like HTML's `<select>/<option>`, the components are designed to work together. This pattern creates highly flexible, readable APIs for complex UI components like tabs, accordions, and dropdowns.
- Difficulty: Advanced
- Steps: 11
- Visualizer concept: A `<Tabs>` component implementation. The outer `<Tabs>` holds state (activeTab). Inner `<Tabs.List>`, `<Tabs.Tab>`, and `<Tabs.Panel>` components are connected through a private context. Clicking a `<Tabs.Tab>` dispatches through context to update state in `<Tabs>`. The component tree shows the context boundary and the state flowing through it without prop-drilling through every level.
- Wow moment: "Compound components give API consumers the flexibility to arrange sub-components however they want, while the parent manages all the shared state invisibly through context."

---

**05-05 — Controlled vs Uncontrolled Inputs**
- Icon: `⌨`
- Title: Controlled vs Uncontrolled Forms
- Description: Controlled inputs store their value in React state — React is the single source of truth. Uncontrolled inputs store their value in the DOM — a ref is used to read it when needed. Both are valid; choosing incorrectly creates unnecessary re-renders (over-controlling) or impossible validations (under-controlling).
- Difficulty: Beginner
- Steps: 8
- Visualizer concept: Side-by-side comparison. Left: uncontrolled input — the DOM holds the value (shown as a value label on the DOM input node), React only reads it via ref on submit. Right: controlled input — every keystroke updates state (re-render flash on every character typed), React's state and the DOM's value are always synchronized. A re-render counter shows the difference in render frequency.
- Wow moment: "Controlled inputs re-render on every keystroke. Uncontrolled inputs never re-render on input. For simple forms, uncontrolled is often faster. For complex validations or interdependent fields, controlled is necessary."

---

**05-06 — Portals**
- Icon: `⬔`
- Title: React Portals — Rendering Outside the Component Tree
- Description: React Portals allow rendering children into a DOM node that is outside the React component tree's DOM hierarchy. This is the solution for modals, tooltips, and dropdowns that need to escape `overflow: hidden` parent containers while remaining logically inside the component tree.
- Difficulty: Intermediate
- Steps: 8
- Visualizer concept: A split view: left shows the React component tree (Modal is a child of `<App>/<Dialog>`); right shows the actual DOM tree. Without portals: the Modal's DOM node is nested inside Dialog's DOM node (z-index and overflow issues shown). With portals: the React tree is unchanged (Modal is still logically a child), but the DOM shows the Modal's DOM node attached directly to `document.body`. Events still bubble through the React tree normally.
- Wow moment: "Portals let me keep a component in the React tree (for context, events, and logic) while rendering its DOM somewhere else entirely. The component is logically inside the tree; its HTML is physically at the top of the document."

---

### Section 06: State Management

**Section premise:** State management is a spectrum — not every app needs Zustand or Redux. This section teaches developers to reason about where state belongs and when to reach for external tools.

---

**06-01 — Local State vs Shared State**
- Icon: `◎`
- Title: Where Does State Belong?
- Description: The guiding principle for state placement: state belongs as close to where it is used as possible. Lifting to global state prematurely creates unnecessary re-renders, tight coupling, and harder testing. This topic provides a decision framework for state placement.
- Difficulty: Beginner
- Steps: 8
- Visualizer concept: A component tree with a state value. A slider control moves the state from local (co-located with the only component that uses it) up through the tree to global. As state moves higher, more components are shown entering the re-render zone (orange flash on each render). The visualization makes the performance cost of over-lifting state tangible.
- Wow moment: "Every time I lift state, I add re-renders to every component between the state owner and the consumer. Lift only as high as necessary — not higher."

---

**06-02 — Context API for Global State**
- Icon: `◈`
- Title: Context API — Built-In Global State
- Description: React's Context API provides global state without an external library. It is well-suited for infrequently-changing data (theme, locale, user auth) but poorly suited for frequently-changing data (search query, list filters) because all consumers re-render on every change.
- Difficulty: Intermediate
- Steps: 10
- Visualizer concept: A theme context switching between light and dark. The full component tree is shown, with all context consumers lighting up on theme change (correct — this is intended, every component needs the theme). Then a "high-frequency" counter in context is shown — every increment causes the entire consumer subtree to re-render (orange cascade). The fix — moving the counter to local state or a dedicated context — is shown reducing the re-render surface.
- Wow moment: "Context is great for state that changes rarely and needs to be read everywhere. For state that changes frequently, use local state or a state manager with selector-based subscriptions to avoid re-rendering the whole tree."

---

**06-03 — Zustand (External State with Selectors)**
- Icon: `Z`
- Title: Zustand — Minimal External State Management
- Description: Zustand provides a global store outside the React tree. Components subscribe to slices of state via selector functions. Only components whose selected slice changed re-render — unlike Context, which re-renders all consumers. This makes Zustand appropriate for frequently-changing shared state.
- Difficulty: Intermediate
- Steps: 10
- Visualizer concept: A Zustand store panel showing the full state object. Multiple components are shown subscribing to different slices (Component A subscribes to `user`, Component B subscribes to `cart.items`, Component C subscribes to `ui.theme`). When `cart.items` changes, only Component B re-renders (single flash). Components A and C stay gray. The contrast with Context (all three would re-render) is shown side by side.
- Wow moment: "Zustand components subscribe to specific slices of state. If the slice I care about didn't change, I don't re-render — even if other parts of the store did. That's selector-based subscription."

---

**06-04 — When to Reach for External State**
- Icon: `⊕`
- Title: Choosing the Right State Tool
- Description: A decision framework covering all state options: local useState/useReducer, lifted state + props, Context API, Zustand, and when Redux/Jotai/Recoil might be appropriate. The goal is choosing the simplest tool that solves the problem — not defaulting to global state for everything.
- Difficulty: Intermediate
- Steps: 8
- Visualizer concept: An interactive decision tree. The learner answers questions: "Is the state used in more than one component?" → "Yes." "Do those components share a close common ancestor?" → "No." "Does the state change frequently?" → "Yes." The path through the tree leads to a tool recommendation with reasoning. Clicking "What if I said No here?" replays the tree with the alternate path.
- Wow moment: "There's no single right answer for state management. The right tool depends on: how many components need it, how often it changes, and whether those components share an ancestor."

---

### Section 07: Performance

**Section premise:** React is fast by default. Most performance problems are self-inflicted — over-lifting state, over-using context, creating new object/function references on every render. This section teaches diagnosis before optimization.

---

**07-01 — React.memo — Skipping Unnecessary Re-renders**
- Icon: `≡`
- Title: React.memo — Memoizing Components
- Description: `React.memo` wraps a component in a higher-order component that performs a shallow prop comparison before re-rendering. If props are shallowly equal to the previous render's props, the component is skipped. The limitation: it fails with inline objects and functions (new reference every render).
- Difficulty: Intermediate
- Steps: 10
- Visualizer concept: The component tree hero panel with a parent and memoized child. Parent re-renders (parent flashes). Without memo: child flashes (unnecessary re-render). With React.memo: React performs a prop comparison (shown as a side-by-side table of old/new props). All props equal → child stays gray (skipped). One prop changed → child flashes. An "inline object trap" sub-animation shows `prop={{ style: 'red' }}` causing the memo check to fail every time (new object reference each render, despite same content).
- Wow moment: "React.memo compares props by reference, not value. Passing an inline object or function creates a new reference every render, making the memo check always fail. Memoize the prop with useMemo/useCallback, or move it outside the component."

---

**07-02 — useMemo vs useCallback — When Each Helps**
- Icon: `⚡ƒ`
- Title: useMemo vs useCallback — The Complete Picture
- Description: `useMemo` memoizes the *result* of calling a function. `useCallback` memoizes the *function itself* (its reference). They both use dependency arrays and both add overhead. This topic provides a clear mental model for when each is appropriate and when they are premature optimization.
- Difficulty: Intermediate
- Steps: 9
- Visualizer concept: A decision matrix panel. Rows: "expensive computation" / "cheap computation" / "function reference for memo child". Columns: useMemo / useCallback / neither. Each cell shows the recommendation with a performance cost indicator. An "overhead counter" animation shows that calling useMemo/useCallback with a dep array has its own cost — for cheap operations, the memoization cost exceeds the savings.
- Wow moment: "useMemo is not a free cache — it has overhead. Only memoize computations whose cost exceeds the cost of the cache check. Profile first; optimize second."

---

**07-03 — Code Splitting with lazy + Suspense**
- Icon: `✂`
- Title: Code Splitting — Loading Less JavaScript
- Description: `React.lazy` + `Suspense` enables dynamic import of components, splitting the JavaScript bundle into smaller chunks loaded on demand. This improves initial page load time by deferring the loading of components that are not immediately visible.
- Difficulty: Intermediate
- Steps: 9
- Visualizer concept: A "bundle visualization" panel showing the initial bundle size. Without lazy: all components loaded upfront (large single bundle bar). With lazy: the main bundle is smaller; a separate chunk bar for `LazyComponent` appears only when the route that uses it is navigated to. The network waterfall diagram shows the second chunk loading on-demand. The Suspense fallback is shown rendering during the load delay.
- Wow moment: "React.lazy lets me split my app into chunks. The component's code doesn't load until React needs to render it — not at page load. Suspense shows a fallback while the chunk is downloading."

---

**07-04 — The React Profiler**
- Icon: `📊`
- Title: Reading the React Profiler
- Description: The React DevTools Profiler records which components rendered, why they rendered, and how long each render took. It is the authoritative tool for identifying performance problems in a React application. This topic teaches how to read a Profiler flame chart and identify "wasted renders."
- Difficulty: Advanced
- Steps: 10
- Visualizer concept: A simulated Profiler flame chart within the visualizer. A recorded interaction is shown. The chart displays component render bars color-coded by duration (gray = not rendered, green = fast, yellow = slow, orange = very slow). Clicking a bar reveals "Why did this render?": props changed / state changed / hooks changed / parent rendered. A "wasted render" is identified: a component rendered because its parent did, but none of its props or state changed — a candidate for React.memo.
- Wow moment: "The Profiler tells me exactly which component is slow and exactly why it re-rendered. I never need to guess. I fix what the Profiler shows me, not what I think is slow."

---

**07-05 — State Colocation and Performance**
- Icon: `◎`
- Title: Colocation — The Best Optimization
- Description: Moving state down to the component that uses it (colocation) is often more effective than memoization. When state lives higher than necessary, every state change re-renders all components below the state owner — even those that don't use the state. Colocation eliminates these wasted renders at the root.
- Difficulty: Intermediate
- Steps: 9
- Visualizer concept: The hero component tree panel with an over-lifted state scenario. A `searchQuery` state lives in `<App>` but is only used by `<SearchBar>`. Every keystroke re-renders the entire `<App>` tree (orange cascade). Moving `searchQuery` down to `<SearchBar>`: only `<SearchBar>` re-renders on keystroke (single green flash). The rest of the tree is unaffected.
- Wow moment: "The best performance optimization is often not useMemo or React.memo — it's moving state to where it's actually used. Unnecessary re-renders disappear without any memoization overhead."

---

## 6. Ordered Syllabus

The following ordering is designed for a learner progressing from zero React knowledge to production-ready competence. Prerequisites are noted where applicable.

### Week 1: Foundations (render model + component basics)

| Order | Topic ID | Title | Difficulty | Prerequisite |
|---|---|---|---|---|
| 1 | 01-01 | JSX Transform | Beginner | — |
| 2 | 01-02 | createElement & React Elements | Beginner | 01-01 |
| 3 | 01-03 | Render vs Commit | Beginner | 01-02 |
| 4 | 01-06 | Strict Mode Double Rendering | Beginner | 01-03 |
| 5 | 02-01 | Function Components | Beginner | 01-03 |
| 6 | 02-02 | Props: Inputs to Components | Beginner | 02-01 |
| 7 | 01-05 | Conditional Rendering | Beginner | 02-01 |

### Week 2: State and the closure model

| Order | Topic ID | Title | Difficulty | Prerequisite |
|---|---|---|---|---|
| 8 | 03-01 | useState Basics | Beginner | 02-01 |
| 9 | 03-03 | useState Batching | Intermediate | 03-01 |
| 10 | 03-02 | useState Closure Trap | Intermediate | 03-01 + JS Closures |
| 11 | 03-07 | useRef | Intermediate | 03-01 |
| 12 | 01-04 | Keys in Lists | Beginner | 03-01 |
| 13 | 02-06 | Lifting State | Intermediate | 03-01 + 02-02 |

### Week 3: Effects and lifecycle

| Order | Topic ID | Title | Difficulty | Prerequisite |
|---|---|---|---|---|
| 14 | 03-04 | useEffect Three Modes | Beginner | 03-01 |
| 15 | 03-05 | useEffect Cleanup | Intermediate | 03-04 |
| 16 | 03-06 | Dependency Array Deep Dive | Intermediate | 03-04 + 03-02 |
| 17 | 04-01 | Mount / Update / Unmount | Beginner | 03-04 |
| 18 | 04-03 | Strict Mode Effects | Intermediate | 04-01 + 03-05 |
| 19 | 04-02 | Cleanup In Depth | Intermediate | 03-05 |
| 20 | 04-04 | Race Conditions | Advanced | 03-04 + JS Promises |
| 21 | 04-05 | exhaustive-deps Linting | Intermediate | 03-06 |

### Week 4: Advanced hooks + context

| Order | Topic ID | Title | Difficulty | Prerequisite |
|---|---|---|---|---|
| 22 | 03-10 | useContext | Intermediate | 02-02 |
| 23 | 03-11 | useReducer | Intermediate | 03-01 |
| 24 | 03-12 | useId | Beginner | 03-01 |
| 25 | 03-13 | useTransition | Advanced | 03-01 |

### Week 5: Patterns

| Order | Topic ID | Title | Difficulty | Prerequisite |
|---|---|---|---|---|
| 26 | 05-01 | Custom Hooks | Intermediate | 03-04, 03-07 |
| 27 | 02-04 | Children Prop | Beginner | 02-02 |
| 28 | 02-05 | Component Composition | Intermediate | 02-04 |
| 29 | 05-05 | Controlled vs Uncontrolled | Beginner | 03-01, 03-07 |
| 30 | 05-06 | Portals | Intermediate | 04-01 |
| 31 | 05-04 | Compound Components | Advanced | 03-10 |
| 32 | 05-02 | Render Props (Legacy) | Intermediate | 05-01 |
| 33 | 05-03 | HOCs (Legacy) | Intermediate | 05-02 |
| 34 | 02-03 | PropTypes | Beginner | 02-02 |

### Week 6: State management + performance

| Order | Topic ID | Title | Difficulty | Prerequisite |
|---|---|---|---|---|
| 35 | 06-01 | Local vs Shared State | Beginner | 02-06 |
| 36 | 06-02 | Context for Global State | Intermediate | 03-10 |
| 37 | 06-03 | Zustand | Intermediate | 06-01 |
| 38 | 06-04 | Choosing State Tools | Intermediate | 06-01, 06-02, 06-03 |
| 39 | 07-05 | State Colocation | Intermediate | 06-01 |
| 40 | 07-01 | React.memo | Intermediate | 02-01 |
| 41 | 03-09 | useCallback | Intermediate | 07-01 |
| 42 | 03-08 | useMemo | Intermediate | 07-01 |
| 43 | 07-02 | useMemo vs useCallback | Intermediate | 03-08, 03-09 |
| 44 | 07-03 | lazy + Suspense | Intermediate | 04-01 |
| 45 | 07-04 | React Profiler | Advanced | All previous |

---

## 7. Visualizer Design Notes Per Section

### The re-render highlighting panel — the hero concept

This panel is the defining visual language of the React Visualizer module. It appears as a sidebar or top panel in nearly every topic's interactive visualization. Specification:

**Structure:**
- A component tree rendered as a vertical hierarchy of rounded rectangles
- Each rectangle shows: component name in `Fira Code`, a render counter badge (small pill in top-right corner), and a status indicator
- Components connected by vertical lines with arrows indicating the parent-child relationship

**Color semantics:**
- Gray border + muted text: stable, not rendered on this update
- Cyan (`--a1`) border + glow pulse animation: re-rendered this frame (expected)
- Orange (`--warn`) border + pulse: re-rendered unnecessarily (wasted render, no props/state changed from this component's perspective)
- Red (`--err`) border: error boundary caught error here

**Animation spec:**
- Re-render flash: `@keyframes rerender-flash { 0% { box-shadow: 0 0 0 0px var(--a1); } 50% { box-shadow: 0 0 12px 3px var(--a1); background: color-mix(in srgb, var(--a1) 10%, var(--card)); } 100% { box-shadow: 0 0 0 0px var(--a1); } }` — duration 400ms ease-out
- Wasted render flash: same but with `--warn` instead of `--a1`
- Mount: component node fades in from opacity 0, slides down 8px into position
- Unmount: component node fades out and collapses height

**Render counter badge:**
- Small pill in top-right: `background: var(--subtle); border: 1px solid var(--border); font: 10px Fira Code; color: var(--muted)`
- Increments atomically with the flash animation
- Background becomes `var(--a1)` briefly when incrementing, then returns to subtle

### Section-by-section notes

**Section 01 — JSX & Rendering:**
The component tree panel is minimal (1-2 components). The primary visualization is the JSX/createElement split-screen (01-01, 01-02) and the render-vs-commit timeline (01-03). The hero panel is introduced in 01-05 (conditional rendering) as a first look at mount/unmount behavior.

**Section 02 — Components & Props:**
The hero panel takes center stage in 02-02 (props waterfall), 02-06 (lifting state). For 02-02, animated "prop flow" lines animate from parent to child nodes. For 02-06, the three-phase animation (local → lifted → synced) is the most complex multi-step visualization in this section.

**Section 03 — Core Hooks:**
The hook slot linked list visualization (03-01 through 03-13) appears as a persistent sidebar. Each hook is a slot: `[slot 0: useState "count" = 3] [slot 1: useEffect fn] [slot 2: useRef {current: null}]`. This persists and updates in sync with the render animation. For 03-02 (closure trap), the snapshot bubble timeline is the defining visualization — allocate the most design attention here.

**Section 04 — Lifecycle:**
The horizontal timeline visualization (04-01) should use the existing color system: mount phase in `--ok` (green), update phase in `--a1` (cyan), unmount phase in `--warn` (orange). Cleanup animations in 04-02 should use a "wire cutting" metaphor consistent with the subscription wire style used in 03-10 (useContext).

**Section 05 — Patterns:**
Custom hooks (05-01) must clearly show the "three separate state boxes" for three component instances — this is the most important visual distinction from shared state. The Compound Component visualization (05-04) is the most complex layout — a full component tree + context overlay + state panel showing how the internal context state propagates.

**Section 06 — State Management:**
The "state position slider" (06-01) is a unique interaction: the learner literally drags state up and down the component tree to see re-render impact in real time. This is the most interactive visualization in the module and should be designed as a "playground" rather than a step-through.

**Section 07 — Performance:**
The Profiler visualization (07-04) should use a real flame chart layout. The x-axis is time; the y-axis is component depth. Bars are sized by render duration. The color encoding must match React DevTools conventions (gray, green, yellow, orange) so learners recognize the real tool when they open it.

### Common visual elements across all sections

1. **Code panel**: Left-aligned, 45-50% of width. Uses `background: var(--surface); border: 1px solid var(--border); border-radius: var(--r)`. Syntax highlighting via CSS classes (no external library — inline `<span>` tags with color class names). Active line highlighted: `background: color-mix(in srgb, var(--a1) 8%, transparent); border-left: 2px solid var(--a1)`.

2. **Explanation panel**: Below the visualization panel. Font size 14px, `color: var(--text)`, `line-height: 1.7`. Step title in `font-weight: 700; color: var(--a1)`. Uses the same `background: var(--card); border: 1px solid var(--border)` card style.

3. **Controls bar**: `display: flex; gap: 8px; align-items: center`. Button styles inherit from existing `.btn` classes. Step counter: `font-family: Fira Code; font-size: 12px; color: var(--muted)` between prev/next buttons.

4. **Hook slot panel**: Appears only in Section 03+ visualizations. Right rail, 28-30% of width. Each slot is `display: flex; align-items: center; gap: 8px; padding: 6px 10px; background: var(--subtle); border: 1px solid var(--border); border-radius: 4px; font-family: Fira Code; font-size: 12px`. Active slot (currently executing) gets `border-color: var(--a1); background: color-mix(in srgb, var(--a1) 6%, transparent)`.

---

## 8. MVP Scope — 12 Topics

The MVP targets the 12 topics that deliver the highest conceptual ROI — the ones developers most commonly get wrong and most need visual help to understand. All 12 are hooks-focused, as requested.

Priority criteria:
1. **Frequency of misunderstanding** — based on React community questions and bug reports
2. **Uniqueness of visual insight** — concepts that words alone cannot adequately convey
3. **Foundation for other topics** — concepts that unlock correct understanding of downstream topics

### MVP Topic List (ordered for development priority)

| Priority | Topic ID | Title | Why MVP |
|---|---|---|---|
| 1 | 03-01 | useState Basics | Foundation for everything else |
| 2 | 03-02 | useState Closure Trap | #1 most confusing React concept; hero animation |
| 3 | 03-04 | useEffect Three Modes | #2 most confusing; foundation for all effect topics |
| 4 | 03-05 | useEffect Cleanup | Prerequisite for correct effects; memory leak prevention |
| 5 | 01-03 | Render vs Commit | Establishes the render mental model early |
| 6 | 03-06 | Dependency Array Deep Dive | Direct consequence of closure trap understanding |
| 7 | 07-01 | React.memo | Re-render hero panel debut; visual performance feedback |
| 8 | 03-09 | useCallback | Completes the memo story |
| 9 | 03-08 | useMemo | Completes the memoization picture |
| 10 | 03-07 | useRef | Counterpart to useState; resolves common confusion |
| 11 | 04-01 | Mount / Update / Unmount | Bridges class-component mental models to hooks |
| 12 | 03-10 | useContext | Enables state management section; intro to subscriptions |

### MVP Success Criteria

A learner who completes all 12 MVP topics should be able to:
- Write `useState` without stale closure bugs 90% of the time
- Write `useEffect` with a correct dependency array without needing the linter
- Explain why `useCallback` + `React.memo` must be used together
- Distinguish `useRef` from `useState` and choose correctly
- Explain what triggers a re-render and what does not
- Read a component tree and predict the re-render cascade from a state change
- Recognize when `useContext` will cause performance problems

### MVP Development Order

Development should follow the visual complexity curve — simpler visualizations first to establish patterns, more complex ones later.

1. **01-03 Render vs Commit** — Establishes the fundamental two-phase mental model and the render timeline component (reused in many subsequent visualizations)
2. **03-01 useState Basics** — Introduces the hook slot panel and re-render hero panel; both are reused throughout
3. **04-01 Mount / Update / Unmount** — Introduces the lifecycle timeline component
4. **03-07 useRef** — Simple sidebar panel; comparison with useState reuses existing components
5. **03-04 useEffect Three Modes** — Introduces the dependency comparison panel; reused in 03-06
6. **03-05 useEffect Cleanup** — Wire animation system; reused in 03-10
7. **03-06 Dependency Array Deep Dive** — Combines dep comparison panel + closure snapshot from 03-02 (build 03-02 first or develop in tandem)
8. **03-02 useState Closure Trap** — The most ambitious visualization; build it here after the component library is established
9. **03-10 useContext** — Broadcast animation; introduces multi-consumer re-render patterns
10. **07-01 React.memo** — Full hero panel with wasted render detection; the culmination of the render mental model
11. **03-09 useCallback** — Extends React.memo visualization; relatively low lift after 07-01
12. **03-08 useMemo** — Completes the memoization picture; similar pattern to useCallback

### File structure for MVP

```
03-react/
├── 01-jsx-rendering/
│   └── 03-render-vs-commit/
│       ├── index.html
│       └── README.md
├── 03-core-hooks/
│   ├── 01-use-state-basics/
│   │   ├── index.html
│   │   └── README.md
│   ├── 02-use-state-closure-trap/
│   │   ├── index.html
│   │   └── README.md
│   ├── 04-use-effect-three-modes/
│   │   ├── index.html
│   │   └── README.md
│   ├── 05-use-effect-cleanup/
│   │   ├── index.html
│   │   └── README.md
│   ├── 06-use-effect-deps-deep-dive/
│   │   ├── index.html
│   │   └── README.md
│   ├── 07-use-ref/
│   │   ├── index.html
│   │   └── README.md
│   ├── 08-use-memo/
│   │   ├── index.html
│   │   └── README.md
│   ├── 09-use-callback/
│   │   ├── index.html
│   │   └── README.md
│   └── 10-use-context/
│       ├── index.html
│       └── README.md
├── 04-lifecycle/
│   └── 01-mount-update-unmount/
│       ├── index.html
│       └── README.md
└── 07-performance/
    └── 01-react-memo/
        ├── index.html
        └── README.md
```

### Platform index integration

Once the first MVP topic is complete, the main `index.html` should gain a new section block for the React module using the existing section/card-grid pattern. Cards for non-live topics show `badge-soon`. The section badge should use a React-specific color accent (the React logo blue `#61dafb` overriding `--a1` for the section badge only).

---

*Document version 1.0 — MVP planning phase*
*Platform: js-viz-2 / React Visualizer module*
*Technologies: Alpine.js, Tailwind CSS (CDN), single HTML files — no build tools*
