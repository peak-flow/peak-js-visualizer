# Node.js Event Loop Visualization - Creation Prompt

> **Purpose**: Use this prompt to create interactive visualizations for Node.js event loop and async patterns, similar to the JavaScript browser event loop visualization we created.

---

## 🎯 Prompt for Claude Code

```
I want to create an interactive Node.js Event Loop visualization similar to the JavaScript
browser event loop tutorial we built. Use the same Terminal Neon design system and Alpine.js
approach, but adapt it for Node.js specifics.

Please create a comprehensive step-by-step visualization showing how the Node.js event loop
works, including all phases and queue types. I'm a novice, so please explain each component
clearly.
```

---

## 📚 Background: Node.js vs Browser Event Loop

### Key Differences

| **Browser** | **Node.js** | **Explanation** |
|-------------|-------------|-----------------|
| Web APIs (setTimeout, fetch, DOM events) | libuv (C library handling I/O) | Node.js uses libuv to handle async operations at the OS level |
| 2 Queues (Microtask, Callback) | 6 Queues (multiple types) | Node.js has more granular queue management |
| Simple loop | 6 Phase loop | Node.js processes queues in specific phases |
| `setTimeout` handled by browser | `setTimeout` handled by libuv timers | Different underlying implementation |
| No `setImmediate` | Has `setImmediate` | Node.js-specific API |
| No `process.nextTick` | Has `process.nextTick` | Node.js-specific microtask |

---

## 🏗️ Node.js Event Loop Architecture

### Components to Visualize

#### 1. **Call Stack**
- Same concept as browser JavaScript
- Where synchronous code executes
- LIFO (Last In, First Out)

**Visual**: Vertical stack, items pushed/popped from top

---

#### 2. **libuv (C Library)**
- Replacement for "Web APIs" in browser
- Handles all async operations (file I/O, networking, timers)
- Uses thread pool for certain operations (file I/O, DNS, crypto)
- Uses OS-level async for others (network I/O)

**Visual**: Large container labeled "libuv" showing pending async operations

**Example operations**:
- `fs.readFile()` - File system operations
- `http.request()` - Network requests
- `setTimeout()` - Timers
- `setInterval()` - Repeating timers
- Database queries
- DNS lookups

---

#### 3. **Event Loop Phases**

The Node.js event loop runs in **6 phases** (in order):

```
   ┌───────────────────────────┐
┌─>│           timers          │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │
│  └─────────────┬─────────────┘      ┌───────────────┐
│  ┌─────────────┴─────────────┐      │   incoming:   │
│  │           poll            │<─────┤  connections, │
│  └─────────────┬─────────────┘      │   data, etc.  │
│  ┌─────────────┴─────────────┐      └───────────────┘
│  │           check           │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │
   └───────────────────────────┘
```

**Each phase explained**:

1. **Timers Phase**
   - Executes callbacks scheduled by `setTimeout()` and `setInterval()`
   - NOT guaranteed to execute at exact time (depends on system and other callbacks)

2. **Pending Callbacks Phase**
   - Executes I/O callbacks deferred from previous iteration
   - Mostly system-level callbacks (TCP errors, etc.)

3. **Idle, Prepare Phase**
   - Internal use only (not for application code)

4. **Poll Phase** (MOST IMPORTANT)
   - Retrieves new I/O events
   - Executes I/O-related callbacks (almost all except timers, setImmediate, close)
   - Blocks here if no callbacks waiting (with timeout)

5. **Check Phase**
   - Executes `setImmediate()` callbacks
   - Runs after poll phase completes

6. **Close Callbacks Phase**
   - Executes close event callbacks (e.g., `socket.on('close', ...)`)

**Visual**: Circular diagram with 6 labeled sections, indicator showing current phase

---

#### 4. **Queue Priority System**

Node.js has **multiple queues** with specific priority:

##### **Priority 1: process.nextTick() Queue** (Highest)
- Executes BEFORE any phase begins
- Executes AFTER current operation completes
- Can starve the event loop if used recursively!

```javascript
process.nextTick(() => console.log('nextTick'));
```

**Visual**: Small red queue at top, labeled "Next Tick Queue (Priority!)"

---

##### **Priority 2: Microtask Queue (Promises)**
- Executes AFTER nextTick queue
- Executes BEFORE moving to next phase
- Same as browser (Promise.then, async/await)

```javascript
Promise.resolve().then(() => console.log('Promise'));
```

**Visual**: Pink queue, labeled "Microtask Queue (Promises)"

---

##### **Priority 3: Phase-Specific Queues**

1. **Timers Queue**
   - `setTimeout()` and `setInterval()` callbacks
   - Processed in timers phase

2. **I/O Queue**
   - File system operations
   - Network operations
   - Processed in poll phase

3. **Check Queue (setImmediate)**
   - `setImmediate()` callbacks
   - Processed in check phase
   - Executes AFTER I/O events

4. **Close Queue**
   - `socket.on('close')` type callbacks
   - Processed in close callbacks phase

**Visual**: Four separate queues, color-coded, labeled with phase names

---

## 📝 Example Code to Visualize

### Example 1: Basic Queue Priority

```javascript
console.log('Start');

setTimeout(() => {
  console.log('setTimeout');
}, 0);

setImmediate(() => {
  console.log('setImmediate');
});

process.nextTick(() => {
  console.log('nextTick');
});

Promise.resolve().then(() => {
  console.log('Promise');
});

console.log('End');
```

**Expected Output**:
```
Start
End
nextTick
Promise
setTimeout  (or setImmediate - order not guaranteed)
setImmediate (or setTimeout - depends on system)
```

**Why this order**:
1. Synchronous code runs first (Start, End)
2. nextTick queue runs (nextTick)
3. Microtask queue runs (Promise)
4. Timers and Check phases run (setTimeout vs setImmediate order varies)

---

### Example 2: setTimeout vs setImmediate

```javascript
// Outside I/O cycle - order NOT guaranteed
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));

// Inside I/O cycle - setImmediate ALWAYS first
const fs = require('fs');
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout inside I/O'), 0);
  setImmediate(() => console.log('immediate inside I/O'));
});
```

**Expected Output**:
```
timeout (or immediate - not guaranteed)
immediate (or timeout - not guaranteed)
immediate inside I/O  (ALWAYS first)
timeout inside I/O
```

**Why**:
- Outside I/O: Depends on when event loop starts
- Inside I/O: Poll phase → Check phase (setImmediate) → Timers phase (setTimeout)

---

### Example 3: Recursive nextTick (DANGEROUS)

```javascript
let count = 0;

function recursiveNextTick() {
  if (count < 100000) {
    count++;
    process.nextTick(recursiveNextTick);
  }
}

setTimeout(() => console.log('setTimeout - will this ever run?'), 0);

recursiveNextTick();
```

**Issue**: The setTimeout NEVER runs because nextTick queue keeps refilling!

**Visual**: Show nextTick queue growing, other queues waiting indefinitely

---

## 🎨 Visualization Requirements

### Must Include

1. **Call Stack**
   - Vertical stack showing current execution

2. **libuv Container**
   - Show pending async operations
   - Label: File I/O, Network, Timers, etc.

3. **Event Loop Phase Indicator**
   - Circular or linear diagram showing 6 phases
   - Highlight current phase

4. **Queue Sections**
   - nextTick Queue (red/priority)
   - Microtask Queue (pink)
   - Timers Queue (orange)
   - I/O Queue (blue)
   - Check Queue (green)
   - Close Queue (gray)

5. **Step-by-Step Controls**
   - Next/Previous buttons
   - Auto-play mode
   - Reset button

6. **Code Highlighting**
   - Show which line is currently executing

7. **Explanations**
   - Each step should explain what's happening
   - Why queues process in this order

### Design System

- Use same **Terminal Neon** palette
- Use **Fira Code** font
- Use **Alpine.js** for interactivity
- Single HTML file (no build tools)
- Smooth animations between steps

---

## 📋 List of Visualizations to Create

### Core Concepts (Priority Order)

1. ✅ **JavaScript Event Loop** (Browser) - DONE
2. ⬜ **Node.js Event Loop Basics**
   - File: `02-nodejs-fundamentals/event-loop/index.html`
   - Show all 6 phases
   - Demonstrate nextTick vs Promise vs setTimeout vs setImmediate

3. ⬜ **Node.js Queue Priority**
   - File: `02-nodejs-fundamentals/queue-priority/index.html`
   - Focus on nextTick, Promises, setImmediate priority
   - Show dangerous recursive nextTick example

4. ⬜ **setTimeout vs setImmediate**
   - File: `02-nodejs-fundamentals/timers-vs-immediate/index.html`
   - Show both outside and inside I/O cycle
   - Explain why order differs

5. ⬜ **libuv Thread Pool**
   - File: `02-nodejs-fundamentals/thread-pool/index.html`
   - Show which operations use thread pool
   - Visualize UV_THREADPOOL_SIZE concept
   - Demonstrate fs.readFile vs http.request differences

6. ⬜ **Blocking vs Non-Blocking**
   - File: `02-nodejs-fundamentals/blocking-nonblocking/index.html`
   - Compare sync vs async file operations
   - Show impact on event loop

### Advanced Concepts

7. ⬜ **Event Loop Phases Deep Dive**
   - File: `02-nodejs-fundamentals/phases-deep-dive/index.html`
   - Detailed look at each phase
   - When callbacks execute in each phase

8. ⬜ **Async/Await in Node.js**
   - File: `02-nodejs-fundamentals/async-await/index.html`
   - How async/await relates to event loop
   - Promise microtasks

9. ⬜ **Worker Threads**
   - File: `02-nodejs-fundamentals/worker-threads/index.html`
   - Show separate event loops
   - Communication between threads

10. ⬜ **Cluster Module**
    - File: `02-nodejs-fundamentals/cluster/index.html`
    - Multiple Node.js processes
    - Load balancing visualization

---

## 🔑 Key Concepts to Emphasize

### 1. **process.nextTick() Priority**
- Runs BEFORE any phase
- Higher priority than Promises
- Can block event loop if used recursively

### 2. **Microtasks Between Phases**
- After each phase, microtask queue processes
- nextTick queue processes first
- Then Promise queue

### 3. **setTimeout vs setImmediate**
- Order varies outside I/O cycle
- setImmediate always first inside I/O cycle
- Reason: Event loop phase order

### 4. **libuv vs Web APIs**
- libuv is C library, not JavaScript
- Handles OS-level async operations
- Some operations use thread pool (file I/O)
- Others use OS async (network I/O)

### 5. **Event Loop is Single-Threaded**
- JavaScript executes in single thread
- libuv uses threads for some operations
- But JavaScript callbacks still run on main thread

---

## 📂 Suggested Folder Structure

```
02-nodejs-fundamentals/
├── event-loop/
│   ├── README.md
│   └── index.html
├── queue-priority/
│   ├── README.md
│   └── index.html
├── timers-vs-immediate/
│   ├── README.md
│   └── index.html
├── thread-pool/
│   ├── README.md
│   └── index.html
├── blocking-nonblocking/
│   ├── README.md
│   └── index.html
├── phases-deep-dive/
│   ├── README.md
│   └── index.html
├── async-await/
│   ├── README.md
│   └── index.html
├── worker-threads/
│   ├── README.md
│   └── index.html
└── cluster/
    ├── README.md
    └── index.html
```

---

## 🎓 Resources for Understanding

### Official Documentation
- [Node.js Event Loop Guide](https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/)
- [libuv Documentation](http://docs.libuv.org/)

### Articles
- "Don't Block the Event Loop" - Node.js Guide
- "The Node.js Event Loop: Not So Single Threaded" - Bryan Hughes

### Videos
- "What the heck is the event loop anyway?" - Philip Roberts (browser)
- "Everything You Need to Know About Node.js Event Loop" - Bert Belder

---

## ✅ Checklist for Each Visualization

When creating each Node.js visualization, ensure:

- [ ] Uses Terminal Neon design system
- [ ] Alpine.js for interactivity
- [ ] Single HTML file (no external dependencies)
- [ ] Step-by-step progression (minimum 10 steps)
- [ ] Visual representation of all queues
- [ ] Code highlighting for current line
- [ ] Detailed explanation for each step
- [ ] Auto-play mode
- [ ] Reset functionality
- [ ] Responsive design
- [ ] Explains WHY things happen in this order
- [ ] Includes practical example code
- [ ] README.md with concept explanation
- [ ] Shows execution order clearly
- [ ] Highlights differences from browser event loop

---

## 🚀 Getting Started Command

When ready to create Node.js visualizations, use this prompt:

```
Using the design guide in Visual Design Guide.md and the detailed specifications
in PROMPT-nodejs-event-loop.md, create an interactive visualization for the
Node.js Event Loop showing all 6 phases, queue priority (nextTick, Promises,
timers, setImmediate), and the libuv component.

Use the same Terminal Neon design system and Alpine.js approach as the browser
event loop visualization. Create it in folder: 02-nodejs-fundamentals/event-loop/

Include example code showing:
1. process.nextTick vs Promise vs setTimeout vs setImmediate execution order
2. At least 15 steps with detailed explanations
3. Visual representation of all 6 event loop phases
4. All queue types clearly labeled
```

---

## 💡 Tips for Novices

### Understanding Node.js Event Loop

1. **Start with browser event loop** - You already have this! Node.js is similar but more complex

2. **Key difference: Phases** - Browser has simple loop, Node.js has 6 phases that run in order

3. **Think of phases as checkpoints** - Event loop visits each checkpoint in order, processing queues at each

4. **nextTick is special** - It's like a "skip the line" pass that runs before anything else

5. **setImmediate is misleading** - Despite the name, setTimeout(fn, 0) often runs before setImmediate

6. **libuv = Web APIs equivalent** - Both handle async operations, but libuv uses OS-level APIs

### Common Pitfalls

❌ **Mistake**: Thinking setTimeout(fn, 0) runs immediately
✅ **Reality**: It runs in next timers phase (after current phase completes)

❌ **Mistake**: Using recursive process.nextTick()
✅ **Reality**: This blocks the event loop! Use setImmediate() instead

❌ **Mistake**: Expecting setTimeout and setImmediate in consistent order
✅ **Reality**: Order varies depending on when event loop starts

---

## 📊 Comparison Table: Browser vs Node.js

| **Feature** | **Browser** | **Node.js** |
|-------------|-------------|-------------|
| Runtime | V8 (Chrome), SpiderMonkey (Firefox) | V8 + libuv |
| Event Loop Phases | 2 (Microtask, Callback) | 6 (Timers, Pending, Poll, Check, Close, Idle) |
| setTimeout | Web API | libuv timers |
| Promises | Microtask Queue | Microtask Queue (same) |
| setImmediate | ❌ Not available | ✅ Check phase |
| process.nextTick | ❌ Not available | ✅ Highest priority |
| Web APIs | fetch, DOM, setTimeout | ❌ None |
| File System | ❌ Limited | ✅ fs module |
| Networking | fetch, WebSocket | http, https, net modules |
| Thread Pool | Web Workers | libuv thread pool (4 default) |
| Blocking Code | Freezes UI | Blocks entire server |

---

**Created**: 2025-10-19
**Purpose**: Guide for creating Node.js event loop visualizations
**Status**: Ready to use when JavaScript fundamentals are complete
