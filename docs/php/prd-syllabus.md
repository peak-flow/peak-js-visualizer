# PHP Visualized — Product Requirements Document & Syllabus

**Version:** 1.0
**Date:** 2026-03-19
**Status:** Draft — for development planning
**Modeled after:** JavaScript Visualized (`/js-viz-2/`)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Target Audience](#2-target-audience)
3. [Learning Objectives](#3-learning-objectives)
4. [Platform Design Notes](#4-platform-design-notes)
5. [Topic Catalogue](#5-topic-catalogue)
6. [Ordered Syllabus](#6-ordered-syllabus)
7. [Visualizer Design Notes Per Section](#7-visualizer-design-notes-per-section)
8. [MVP Scope](#8-mvp-scope)

---

## 1. Executive Summary

**PHP Visualized** is an interactive, step-by-step visual learning tool for the PHP language. It follows the same pedagogical model as the JavaScript Visualized project: each topic is a self-contained, single-file HTML page where the learner clicks through numbered steps and watches language mechanics play out visually in real time — call stacks light up, type coercions animate, request lifecycles flow, memory diagrams update.

PHP is the language powering roughly 80% of the web's server-side code (WordPress, Laravel, Symfony, Drupal). Yet it is routinely taught through dry documentation or tutorial blogs that describe behavior without ever showing it. The consequence is a large class of developers who can write PHP procedurally but do not understand why type juggling produces surprising results, what actually happens during a request, or how opcache changes execution.

**Core value proposition:** Stop describing PHP — show it running. Step by step. With color, animation, and a clear visual model for every concept.

**Platform identity:** Pure HTML + Alpine.js + Tailwind CDN. No build tools. No frameworks. Each topic lives at `03-php-fundamentals/<topic>/index.html` or `04-php-intermediate/<topic>/index.html`, following the existing folder convention. The index page (`php-index.html` or an updated root `index.html`) renders topic cards using the same card + badge + difficulty system already established.

**Relationship to JS Visualized:** PHP Visualized is a sibling platform, not a fork. It reuses the visual design system (Terminal Neon theme, Fira Code font, gradient borders, card glow, Alpine.js reactivity, Tailwind), but the right-panel content is fundamentally different because PHP is server-side, typed-at-runtime, and request-scoped.

---

## 2. Target Audience

### Primary Audience: Junior PHP Developers (0–2 years experience)

- Have written basic PHP (variables, loops, functions, maybe a CMS plugin)
- Know HTML/CSS; may know a little JavaScript
- Struggle to explain *why* PHP behaves the way it does (type juggling, references, OOP internals)
- Learn best visually; documentation walls are a barrier
- Prior knowledge assumed: basic programming concepts, variables, control flow

### Secondary Audience: JavaScript Developers Learning PHP

- Comfortable with JS; coming to PHP for backend work, Laravel, or WordPress
- Mental model shaped by JS — will be actively confused by PHP's differences (eager evaluation, pass-by-value for objects, type coercion rules, no event loop)
- Will benefit from explicit JS-vs-PHP comparison callouts inside each visualizer

### Tertiary Audience: Intermediate PHP Developers Filling Gaps

- Can ship features but have never visualized scope chains, reference semantics, or the OPcache lifecycle
- Use the advanced section to correct misconceptions built up over years

### What Is Explicitly NOT the Audience

- Absolute beginners who have never written code
- Senior engineers who already understand the internals
- Learners seeking framework-specific tutorials (Laravel, Symfony) — this platform covers the language, not frameworks

---

## 3. Learning Objectives

After completing all modules, a learner will be able to:

### Fundamentals
- Explain PHP's type system, the 8 scalar and compound types, and why PHP is "dynamically typed but typed"
- Predict the output of any type-juggling expression using the comparison table rules
- Trace variable scope in a PHP script: global, function, static, and the `global` keyword's mechanism
- Describe how PHP passes values by value vs. by reference, and what `&` actually does in memory
- Write and mentally execute array operations using PHP's array-as-ordered-map internal model
- Understand string interpolation, heredoc, nowdoc, and why `"$arr['key']"` fails
- Reason about function arguments, default values, variadic `...$args`, and named arguments

### Object-Oriented PHP
- Describe the PHP class instantiation sequence: `__construct`, property initialization order
- Explain interfaces vs. abstract classes vs. traits — when each is appropriate and why
- Understand late static binding (`static::` vs. `self::`) and trace it through inheritance
- Explain PHP's object reference model — objects are not passed by reference by default, but by "object handle"
- Use namespaces and autoloading and understand what the PSR-4 autoloader actually does at runtime

### Request & Runtime
- Trace a complete PHP HTTP request lifecycle: SAPI → script parse → execute → output → shutdown
- Explain OPcache: what it caches, when it invalidates, and how it changes performance characteristics
- Understand PHP's share-nothing architecture and why there is no global state between requests
- Explain sessions: what `session_start()` does at the OS level (file lock, cookie, $_SESSION superglobal)

### Intermediate
- Write correct error handling using exceptions, set_error_handler, and error levels
- Explain generators: how `yield` suspends execution and how `send()` passes values back
- Describe closures in PHP: how `use()` captures variables and the difference between capture-by-value and capture-by-reference
- Understand PHP streams and what `fopen`, `file_get_contents`, and stream wrappers abstract
- Explain Fibers (PHP 8.1+) as cooperative concurrency and how they differ from async/await

### Advanced
- Understand the SPL data structures (SplStack, SplQueue, SplHeap) and when they outperform arrays
- Use Reflection to introspect classes at runtime and understand its cost
- Explain attributes (PHP 8.0+) and how they replace docblock annotations
- Trace a match expression through type-safe comparison and contrast with switch's loose comparison
- Understand JIT compilation (PHP 8.0+): when it helps, when it does not

---

## 4. Platform Design Notes

PHP and JavaScript share syntactic surface area but are fundamentally different execution environments. The visualizer must reflect these differences explicitly.

### 4.1 Server-Side Execution Model

JavaScript Visualized's biggest visual metaphor is the **Event Loop**: a live, animated diagram showing the call stack, Web APIs, microtask queue, and callback queue running in the browser. PHP has none of this. PHP is:

- **Synchronous and blocking** by default
- **Share-nothing**: each request gets a fresh process or thread; no global state persists
- **Lifecycle-scoped**: execution begins at SAPI entry, runs top-to-bottom, and terminates — flushing output, running shutdown functions, and releasing memory

The visualizer replacement for the Event Loop is the **Request Lifecycle Panel**: a vertical pipeline showing `HTTP Request → SAPI → Parse/Lex → Compile to opcodes → Execute → Output Buffer → HTTP Response → Shutdown`. Each step highlights as the animation progresses.

### 4.2 Type Juggling vs. Type Coercion

JavaScript has type coercion; PHP has type juggling — and PHP's rules are objectively stranger. The classic PHP gotcha (`0 == "foo"` was `true` before PHP 8) requires an animated **Type Comparison Matrix** panel: show the two operands, the operator, the juggling rule applied, and the result. This is the single most important unique visual in the platform.

### 4.3 Memory Model

JavaScript Visualized shows a heap/stack diagram for variables. PHP needs a similar panel but with PHP-specific concepts:

- **zval** (PHP's internal value container): type tag + value + reference count + copy-on-write flag
- **Copy-on-write**: show two variables sharing a zval until one is modified
- **Reference semantics with `&`**: show the refcount rising and the separate refcount flag

The right panel for memory topics is a **zval Inspector**: a table showing variable name → zval (type, value, refcount, is_ref).

### 4.4 No Closures Over Environment by Default

In JavaScript, every function closes over its lexical scope automatically. In PHP, closures require explicit `use ($var)` capture — and the learner must choose value vs. reference capture. This is counterintuitive for JS developers. The visualizer needs a **Capture Scope Panel** that explicitly shows which variables are in the closure's captured scope vs. which are inaccessible, step by step.

### 4.5 OPcache Layer

JavaScript Visualized has no equivalent to OPcache because V8 JIT is invisible to the developer. PHP's OPcache is developer-visible (you flush it in deployment, you tune it, it causes stale-code bugs). A dedicated **OPcache Lifecycle Panel** showing parse → compile → store in shared memory → subsequent request hits cache is a high-value unique visualization.

### 4.6 Output Buffering

PHP's `echo`/`print` model and output buffering (`ob_start()`, `ob_get_clean()`) have no JS analog. The right-panel **Output Buffer Panel** shows content flowing into the buffer, then being flushed to the response, and explains why headers must be sent before any output.

### 4.7 Superglobals and Scope

PHP superglobals (`$_GET`, `$_POST`, `$_SESSION`, `$_SERVER`) are globally accessible from any scope without `global`. This is counterintuitive and dangerous. The visualizer for scope must explicitly show superglobals as a separate "always-visible" layer above the normal scope chain.

### 4.8 Layout Convention (Inherited from JS Visualized)

The JS Visualized event loop uses a **3-column flexbox layout**: `50% code / 25% panel A / 25% panel B`. PHP Visualized adopts the same system with these column assignments per topic category:

| Category | Left (50%) | Middle (25%) | Right (25%) |
|---|---|---|---|
| Types & Variables | PHP code | zval Inspector | Output console |
| OOP | PHP code | Class diagram / stack | Object state panel |
| Request lifecycle | PHP code | Request pipeline | Output buffer |
| Generators/Fibers | PHP code | Execution state | Yield/resume log |
| Error handling | PHP code | Call stack | Error/exception panel |

### 4.9 Color Semantics Extension

The existing Terminal Neon semantic color system maps cleanly to PHP concepts:

| Color | JS Visualized meaning | PHP Visualized reuse |
|---|---|---|
| `active` #06b6d4 | Currently executing | Currently executing line / active frame |
| `external` #a855f7 | Web APIs | SAPI / I/O operations / file system |
| `priority` #ec4899 | Microtasks | Exception propagation / destructor calls |
| `ready` #10b981 | Callback queue ready | Value resolved / output flushed |
| `delayed` #f97316 | setTimeout/deferred | OPcache hit / static cached value |
| `system` #22d3ee | Event Loop mechanism | PHP runtime / Zend Engine internals |
| `danger` #ef4444 | Errors | Fatal errors / type errors |

---

## 5. Topic Catalogue

### 01 PHP Fundamentals

| # | Icon | Title | Description | Difficulty | Est. Steps | Visualizer Concept | Key Wow Moment |
|---|------|-------|-------------|------------|------------|-------------------|----------------|
| 1 | 🔤 | Variables & Data Types | PHP's 8 types, dynamic typing, type declarations, and `gettype()` | beginner | 7 | **zval Inspector panel**: shows variable name, type tag, and raw value updating at each assignment | The learner sees that `$x = 42` and `$x = "42"` store fundamentally different zval type tags even though the variable name is identical |
| 2 | 🎭 | Type Juggling | How PHP silently converts types during comparisons and arithmetic; loose vs. strict comparison | beginner | 8 | **Comparison Matrix panel**: two operands + operator → juggling rule applied (highlighted in color) → result; toggle between `==` and `===` to see behavior change | `0 == "foo"` animated step-by-step shows PHP converting `"foo"` to `0` then comparing — the rule clicks visually |
| 3 | 📝 | Strings & String Functions | Single-quoted vs. double-quoted, heredoc, nowdoc, interpolation rules, and core string functions | beginner | 7 | **String Parsing panel**: shows the string literal with interpolated segments highlighted; heredoc vs. nowdoc shown side-by-side with parse markers | Seeing `"Hello $name"` tokenized — the `$name` span literally glows and resolves to its value while single-quoted version stays inert |
| 4 | 📦 | Arrays (Ordered Maps) | PHP arrays as ordered hash maps: numeric, associative, mixed keys; array functions pipeline | beginner | 8 | **Array Internals panel**: hash table visualization with key→value slots; pointer showing the internal array pointer; `array_push`, `unset`, `array_values` reindexing animated | `unset($arr[1])` does NOT reindex — the gap stays in the hash table. `array_values()` creates a new contiguous map. |
| 5 | 🔁 | Control Flow & Loops | if/elseif/else, match expression, for/foreach/while; break/continue with labels | beginner | 7 | **Execution Trace panel**: each line highlights as it executes; branch taken shown with an arrow; loop iteration counter badge | `foreach` on an array copy vs. `foreach ($arr as &$val)` — the reference variant lights up the original array cells |
| 6 | 🔧 | Functions & Arguments | Declaration, default values, type hints, named arguments, variadic `...$args`, return types | beginner | 8 | **Function Frame panel**: shows the call stack frame appearing with argument binding; named args shown landing on the right parameter slot regardless of order | Named arguments (`myFunc(b: 2, a: 1)`) animated landing out-of-order onto parameter slots — the "it just works" moment |
| 7 | 🔭 | Variable Scope | Global scope, function scope, `global` keyword, `static` variables, superglobals layer | beginner | 7 | **Scope Chain panel** (3 layers): Superglobals (always visible) / Global scope / Current function frame; variable lookup highlighted across layers | `$counter` inside a function is `null` unless you `global $counter` — the function frame panel shows the wall between scopes |
| 8 | 🤝 | Pass by Value vs. Reference | Copy-on-write semantics, `&` reference, object handles vs. true references | intermediate | 8 | **Memory Diagram panel**: two variable boxes; COW shows shared zval until mutation triggers a copy; `&` shows refcount rising and both variables pointing to the same zval | Copy-on-write: modifying `$b = $a` only allocates new memory at the moment of write — the split animation makes COW tangible |
| 9 | 🏗️ | Classes & Objects | Class declaration, properties, methods, `__construct`, `new`, access modifiers, `$this` | beginner | 8 | **Object State panel**: shows the object instance with its property values updating at each method call; heap diagram showing the object handle vs. variable | `new Foo()` animated: allocating memory, running `__construct`, returning a handle — the object is in the heap, the variable holds only a handle |
| 10 | 🧬 | Inheritance & Late Static Binding | `extends`, `parent::`, `static::` vs. `self::`, method resolution order | intermediate | 8 | **Class Hierarchy panel**: parent/child boxes with method resolution arrows; `static::` vs. `self::` toggle shows different class binding | `self::create()` always resolves to the class where the method was defined; `static::` follows the actual runtime class — watching the resolution arrow jump to different boxes |
| 11 | 🎭 | Interfaces, Abstract Classes & Traits | Contracts vs. partial implementations vs. horizontal reuse; conflict resolution in traits | intermediate | 8 | **Class Composition panel**: shows interface checkboxes as a "contract checklist", abstract class as a template with blanks, traits as puzzle pieces snapping in | Trait conflict: two traits define the same method — the conflict indicator fires; `insteadof` resolves it — the winning method lights green |
| 12 | 📡 | Error Handling & Exceptions | Error levels, `set_error_handler`, try/catch/finally, exception hierarchy, custom exceptions | intermediate | 8 | **Exception Propagation panel**: call stack with frames; exception object thrown upward through frames; catch blocks evaluated; finally runs regardless | `finally` running even when an exception is caught (or re-thrown) — watching the finally block execute in both paths makes the guarantee visceral |
| 13 | 🌐 | Request Lifecycle | SAPI entry → parse → compile → execute → output buffer → response → shutdown functions | beginner | 8 | **Request Pipeline panel**: vertical flowchart with stages; each stage highlights in sequence; output buffer fills as `echo` statements execute | The "share-nothing" revelation: at the end of the animation, all variables evaporate — nothing persists to the next request |

### 02 PHP Intermediate

| # | Icon | Title | Description | Difficulty | Est. Steps | Visualizer Concept | Key Wow Moment |
|---|------|-------|-------------|------------|------------|-------------------|----------------|
| 14 | 📁 | Namespaces & Autoloading | Namespace declaration, `use` aliases, PSR-4 autoloading, `spl_autoload_register` | intermediate | 7 | **Namespace Resolution panel**: shows fully-qualified class name being resolved; PSR-4 path mapping shown as a file-tree lookup animation | `use App\Models\User` does NOT load the file — the `new User()` call triggers autoloading and the file-tree panel animates the lookup |
| 15 | ✨ | Closures & Anonymous Functions | `function() use ($var)` capture mechanics; value vs. reference capture; `Closure::bind` | intermediate | 8 | **Capture Scope panel**: outer scope variables listed; `use()` pulls selected vars into closure scope box; mutation inside closure shown with/without `&` | Without `use`, the closure sees nothing. With `use ($x)`, a copy lands in the closure box. With `use (&$x)`, a wire connects them — the difference is unmistakable |
| 16 | ⏸️ | Generators | `function*` equivalent in PHP: `yield`, `yield from`, `send()`, return value, generator lifecycle | intermediate | 8 | **Generator State Machine panel**: shows generator suspended at each `yield`; `send()` value flowing in; `current()`/`next()` calls shown on timeline | The generator is PAUSED between yields — the execution pointer literally freezes mid-function and resumes where it left off on `next()` |
| 17 | 💾 | Sessions & Cookies | `session_start()` mechanics: file lock, cookie, `$_SESSION` superglobal, session security | intermediate | 7 | **Session Lifecycle panel**: browser ↔ server diagram; session file on disk shown; `$_SESSION` superglobal lighting up; cookie header in response | `session_start()` acquires a file lock — if two tabs hit the same session, one waits. Seeing the lock icon pause the second request is the "aha" |
| 18 | 🗄️ | Database Interaction & PDO | PDO connection, prepared statements, parameterized queries, SQL injection prevention | intermediate | 8 | **Query Lifecycle panel**: shows raw query string, placeholder binding, and the final parameterized query sent to DB; injection attempt shown being neutralized | The injection attempt (`'; DROP TABLE--`) entering a prepared statement is shown being escaped to a literal string — not executed |
| 19 | 📂 | File I/O & Streams | `fopen`/`fread`/`fwrite`/`fclose`; stream wrappers (`file://`, `php://`, `http://`); stream context | intermediate | 7 | **Stream Pipeline panel**: data source → stream wrapper → buffer → your code; different wrappers shown as interchangeable pipe fittings | Swapping `file://` for `php://memory` or `http://` — the same `fread()` call reading from three completely different sources through the same API |
| 20 | 🔒 | OPcache & Execution Pipeline | Lexer → Parser → AST → Compiler → Opcodes → OPcache → Executor | intermediate | 8 | **Compilation Pipeline panel**: horizontal stages; first request goes through all stages; second request jumps directly to "Execute from cache" (stages 1–5 greyed out) | The second request skipping parsing and compilation is viscerally fast — watching 5 stages go dark on cache hit makes OPcache's value immediate |
| 21 | 🪢 | PHP 8 Features (Match, Nullsafe, Named Args) | `match` vs. `switch`, nullsafe operator `?->`, union types, attributes (`#[...]`) | intermediate | 7 | **Side-by-side Comparison panel**: switch (left) vs. match (right); strict comparison highlighted; no type coercion on match shown in real time | `match(0)` does NOT match `"foo"` — watching the strict comparison block the case while `switch(0)` matches it makes the safety improvement clear |
| 22 | 🧵 | Fibers (PHP 8.1) | Cooperative concurrency: `Fiber::start()`, `Fiber::suspend()`, fiber lifecycle, vs. generators | advanced | 8 | **Dual Execution Track panel**: main execution and fiber execution shown as parallel tracks; `suspend()` switches control with an animated handoff arrow | The fiber suspends in the middle of its stack and returns to the caller — unlike a generator, the FULL call stack is preserved during suspension |

### 03 PHP Advanced

| # | Icon | Title | Description | Difficulty | Est. Steps | Visualizer Concept | Key Wow Moment |
|---|------|-------|-------------|------------|------------|-------------------|----------------|
| 23 | 🔍 | Reflection API | `ReflectionClass`, `ReflectionMethod`, `ReflectionProperty`; inspecting class structure at runtime | advanced | 7 | **Class X-Ray panel**: class source on left; Reflection API calls on right; properties/methods/annotations revealed with each API call as if scanning with a torch | Calling `$ref->getMethods()` and watching every method light up in the source — including private ones — makes reflection's power (and danger) land |
| 24 | 📚 | SPL Data Structures | `SplStack`, `SplQueue`, `SplDoublyLinkedList`, `SplHeap`, `SplFixedArray`; when to use over arrays | advanced | 7 | **Data Structure Anatomy panel**: visual of the data structure (node chain for linked list, binary heap tree for SplHeap) updating as elements are pushed/popped | `SplFixedArray(1000)` allocating a contiguous block vs. PHP array's hash table — the memory layout panels side-by-side make the performance trade-off visual |
| 25 | 🏷️ | Attributes & Annotations | PHP 8.0 `#[Attribute]` declaration, reading with Reflection, use in ORMs/routing/validators | advanced | 7 | **Attribute Resolution panel**: class source with `#[Route('/foo')]`; Reflection scanner reads it; framework code reacts — the full annotation-to-behavior pipeline | Watching an attribute on a class method cause a router to register a URL without a single `addRoute()` call — "the attribute IS the configuration" |
| 26 | ⚡ | JIT Compilation | Tracing JIT vs. function JIT; when JIT helps (CPU-bound) vs. does not (I/O-bound); php.ini config | advanced | 7 | **JIT Decision Tree panel**: code path goes through interpreter first; hot path counter increments; threshold crossed → JIT compiles → native code path lights up | The counter ticking up to threshold and then the `[JIT]` badge appearing on the hot loop — "now it's running machine code, not opcodes" |
| 27 | 🔐 | PHP Security Internals | XSS, CSRF, SQL injection, `filter_var`, `htmlspecialchars`, CSP — the attack and the mitigation animated | advanced | 8 | **Attack/Defense panel**: two-column — left shows attack vector in action (user input flowing into output unescaped), right shows the same flow with mitigation applied | Watching raw `$_GET['name']` injected into a page render XSS vs. `htmlspecialchars()` neutralizing it at the output step — the same data, two outcomes |

---

## 6. Ordered Syllabus

The recommended learning sequence with rationale. Prerequisites are listed for each topic. Topics must be completed before their dependents.

### Section 01 — PHP Fundamentals (complete in order)

| Order | Topic | Prerequisites | Rationale |
|-------|-------|---------------|-----------|
| 1 | Variables & Data Types | none | Foundation of everything. PHP's type system must be understood before type juggling, scope, or functions can be taught. |
| 2 | Type Juggling | #1 Variables | Immediately follows types because type juggling is the most common PHP footgun; establishing correct mental model early prevents bad habits. |
| 3 | Strings & String Functions | #1 Variables | Strings are the most common PHP data type in web development. Teaches interpolation, which depends on understanding variables. |
| 4 | Arrays (Ordered Maps) | #1 Variables | PHP arrays are the universal data container. Needed before any loop or function topic can use realistic data. |
| 5 | Control Flow & Loops | #4 Arrays | `foreach` requires arrays. `match` benefits from type juggling context. Natural third step after data types and containers. |
| 6 | Functions & Arguments | #1-5 | Functions require knowing types (for type hints), arrays (for variadic args), and control flow (for function bodies). |
| 7 | Variable Scope | #6 Functions | Scope only makes sense once learners have written functions. The `global` keyword has no context without a function boundary. |
| 8 | Pass by Value vs. Reference | #7 Scope, #4 Arrays | References depend on understanding scope (where does the variable live?) and arrays (COW is most visible with large arrays). |
| 9 | Classes & Objects | #6 Functions, #8 Pass-by | OOP requires functions, scope, and reference understanding before properties, `$this`, and object handles make sense. |
| 10 | Inheritance & Late Static Binding | #9 Classes | Must follow basic class understanding. LSB (`static::` vs. `self::`) is meaningless without a class hierarchy to demonstrate it. |
| 11 | Interfaces, Abstract Classes & Traits | #10 Inheritance | Builds on inheritance. Trait conflict resolution requires understanding method resolution order from inheritance. |
| 12 | Error Handling & Exceptions | #9 Classes | Exceptions are objects; try/catch requires understanding the call stack; custom exceptions extend the Exception class hierarchy. |
| 13 | Request Lifecycle | #1-7 | Conceptual capstone for fundamentals. The learner has seen variables, functions, and scope — now they see how one HTTP request creates and destroys all of it. |

### Section 02 — PHP Intermediate (complete in order; all Section 01 topics are prerequisites)

| Order | Topic | Prerequisites | Rationale |
|-------|-------|---------------|-----------|
| 14 | Namespaces & Autoloading | #9 Classes, #13 Request Lifecycle | Namespaces only matter in the context of multiple classes; autoloading only matters in the context of the request lifecycle triggering class instantiation. |
| 15 | Closures & Anonymous Functions | #6 Functions, #7 Scope, #8 References | Closures are functions that capture scope — cannot be understood without scope and reference concepts. |
| 16 | Generators | #15 Closures, #6 Functions | Generators are a special kind of function; understanding function execution and suspension benefits from closure understanding. |
| 17 | Sessions & Cookies | #13 Request Lifecycle | Sessions are a lifecycle-spanning mechanism; the request lifecycle panel from #13 is directly extended. |
| 18 | Database Interaction & PDO | #6 Functions, #12 Error Handling | PDO uses OOP; prepared statements require understanding functions and argument binding; exceptions are the primary error mechanism. |
| 19 | File I/O & Streams | #6 Functions | Stream functions follow the same function-argument-return pattern; stream wrappers conceptually extend closures (interchangeable behavior). |
| 20 | OPcache & Execution Pipeline | #13 Request Lifecycle | The compilation pipeline is a deep-dive extension of the request lifecycle. Learner must understand the basic request flow first. |
| 21 | PHP 8 Features | #2 Type Juggling, #11 Traits | `match` requires type juggling context; nullsafe operator requires OOP; attributes require understanding class structure. |
| 22 | Fibers | #16 Generators | Fibers are the evolution of generators for cooperative concurrency. The generator mental model (suspend/resume) is a direct prerequisite. |

### Section 03 — PHP Advanced (no enforced order; all prior sections recommended)

| Order | Topic | Prerequisites | Rationale |
|-------|-------|---------------|-----------|
| 23 | Reflection API | #9-#11 OOP, #14 Namespaces | Reflection targets classes, methods, and properties. Cannot be demonstrated without a rich OOP codebase to reflect on. |
| 24 | SPL Data Structures | #4 Arrays, #9 Classes | SPL structures are classes that expose a typed API; comparison to arrays is the core teaching point. |
| 25 | Attributes & Annotations | #21 PHP 8 Features, #23 Reflection | Attributes are read via Reflection. Must understand both before the pipeline from attribute declaration to runtime behavior can be shown. |
| 26 | JIT Compilation | #20 OPcache | JIT is a layer on top of OPcache. Understanding the opcache pipeline (Stage 5 → opcodes) is a prerequisite for understanding where JIT intercepts. |
| 27 | PHP Security Internals | All fundamentals | Security topics require understanding every data pathway: user input (superglobals), string handling, SQL, output. Placed last intentionally. |

---

## 7. Visualizer Design Notes Per Section

### Section 01 — PHP Fundamentals

**Common visual metaphor:** The **Zend Engine internals made visible**. This section is about establishing a mental model of how PHP stores and processes data at the engine level, not just "what code to write."

**Panel patterns:**

- **Left panel (50%):** PHP source code with line-by-line highlighting. Syntax colors follow the existing Terminal Neon system: keywords in `external` purple, strings in `ready` green, variables in `active` cyan, numbers in `delayed` orange.
- **Middle panel (25%):** Topic-specific state visualization (zval inspector, scope chain, array hash table, class diagram). This panel is the "engine room" — always showing internal state, not just output.
- **Right panel (25%):** Console output / return value / type-annotated result.

**Tone:** Ground-level. Show the bits. For the type juggling visualizer, use a bright red warning color when the implicit conversion fires — make it feel slightly alarming, because it should be. For variables and references, use the COW animation (two boxes sharing an arrow, arrow splitting on write) consistently across all topics in this section.

**Step narration:** Each step card should answer "What did PHP just do internally?" not just "What does the output show?" Example: Step 3 for Variables should read "PHP allocates a zval on the heap with type IS_LONG, value 42, refcount=1" — not just "x is now 42."

**Transitions between topics:** The zval inspector used in Variables (#1) reappears as a small reference panel in References (#8). The scope chain introduced in Scope (#7) reappears in Closures (#15). Visual continuity reinforces conceptual continuity.

---

### Section 02 — PHP Intermediate

**Common visual metaphor:** **Systems connecting**. Each intermediate topic is about PHP connecting to something outside its core execution: file systems, databases, HTTP, the opcode cache, or the OS scheduler (Fibers). The right panel in this section tends to be an **integration diagram** rather than a pure internal diagram.

**Panel patterns:**

- **Left panel (50%):** PHP source code (same convention).
- **Middle panel (25%):** The connection point — a session file on disk, a PDO query pipeline, a stream wrapper chain, an OPcache storage block, a fiber suspension point.
- **Right panel (25%):** The result at the integration boundary — HTTP headers, DB result set, file contents, cache state, fiber resume value.

**Tone:** Operational. This section teaches "how PHP behaves in a real server environment" not "how the language syntax works." The animations should feel more like system diagrams (arrows between boxes representing services) and less like memory introspection.

**Namespaces & Autoloading (#14):** Use a file-tree widget on the right panel. As the autoloader resolves a class name, the corresponding file path lights up in the tree. This is uniquely effective because autoloading is invisible at runtime and developers rarely think about what `new Foo()` actually triggers.

**OPcache (#20):** This topic benefits from a **split timeline animation**: Request 1 flows through all 5 pipeline stages (each lights up sequentially, ~600ms each). Request 2 starts and stages 1-5 immediately grey out — a "cache hit" badge fires, and execution begins at stage 6. The speed difference should be emotionally perceptible.

---

### Section 03 — PHP Advanced

**Common visual metaphor:** **Meta-programming and the machine**. This section is about PHP reasoning about itself (Reflection, Attributes), the runtime making optimization decisions (JIT), and security properties of the language's data handling.

**Panel patterns:**

- **Left panel (50%):** PHP source code, but now including the framework/consumer code that reacts to the meta-programming feature, not just the library code.
- **Middle panel (25%):** The meta-layer — the Reflection scanner, the JIT decision tree, the attribute registry, the SPL data structure's internal representation.
- **Right panel (25%):** The concrete outcome — a route registered, a JIT-compiled native function, a class method list, a security breach blocked.

**Tone:** Technical and rewarding. This section is for learners who want to understand how senior PHP developers think. The step narration can be more technical. The visualizations should feel like opening a machine's casing to see the gears.

**JIT (#26):** Show a "hot path counter" badge incrementing with each loop iteration. When it crosses the JIT threshold, the execution path branches — a `[INTERPRETED]` label on the left track and a `[JIT NATIVE]` label on the right track. After threshold, subsequent iterations take the JIT path. The counter makes the profiling-based nature of JIT concrete.

**Security Internals (#27):** Use a **Red Team / Blue Team** two-column layout. Left column (red border) shows the attack input flowing through unsanitized code. Right column (green border) shows the same input sanitized. Both animate in parallel. The attack side should visually "break" — inject into the output string — while the defense side neutralizes it at the exact mitigation point.

---

## 8. MVP Scope

The following 10 topics form the minimum viable platform: they deliver the core PHP learning value, are distinct enough to demonstrate the visualizer format's range, and can be completed sequentially as a cohesive curriculum.

| Priority | Topic | Justification |
|----------|-------|---------------|
| 1 | **Type Juggling** (#2) | The single most confusing PHP concept. The comparison matrix visualizer is unique to PHP — no other language teaches this. Highest potential for "aha" moment. Build first to anchor the platform's identity. |
| 2 | **Variables & Data Types** (#1) | Prerequisite for everything. The zval inspector panel establishes the visual language that reappears across all other topics. |
| 3 | **Request Lifecycle** (#13) | The conceptual heart of PHP. Every web developer who has used PHP but doesn't understand share-nothing needs this. High value, dramatic animation. |
| 4 | **Pass by Value vs. Reference** (#8) | The COW animation is the most visually distinctive topic in the fundamentals. Makes an abstract concept (memory sharing) completely concrete. |
| 5 | **Variable Scope** (#7) | The `global` keyword mystifies beginners. The three-layer scope chain panel (superglobals / global / function frame) is immediately useful in real code. |
| 6 | **Classes & Objects** (#9) | PHP's object handle model confuses JS developers. The heap diagram showing "variable holds handle, not object" corrects a deep misconception. |
| 7 | **Arrays (Ordered Maps)** (#4) | PHP arrays are used everywhere and their hash-map internals explain many performance and ordering behaviors. The unset/reindex animation has genuine daily-work value. |
| 8 | **OPcache & Execution Pipeline** (#20) | Every PHP developer deploys OPcache but few understand it. The split-timeline animation (cache miss vs. hit) has immediate practical value for DevOps understanding. |
| 9 | **Generators** (#16) | Generators are underused because they are poorly understood. The suspended-execution-pointer animation solves this definitively. High intermediate value. |
| 10 | **Closures & Anonymous Functions** (#15) | The `use()` capture panel addresses one of the biggest PHP-vs-JS mental model gaps. Essential for anyone writing modern PHP (Laravel callbacks, array functions, etc.). |

### MVP Build Order

Build in this order to maximize reusability of visual components:

1. Variables & Data Types → establishes zval inspector component
2. Type Juggling → reuses type display component; adds comparison matrix
3. Variable Scope → reuses zval inspector; adds scope chain panel
4. Pass by Value vs. Reference → reuses scope chain + zval inspector; adds COW animation
5. Arrays → reuses zval inspector; adds hash table visualization
6. Classes & Objects → reuses zval inspector; adds object heap diagram
7. Request Lifecycle → new standalone pipeline panel (no prior component dependency)
8. Closures → reuses scope chain + COW animation; adds capture scope panel
9. Generators → reuses function frame panel; adds state machine tracker
10. OPcache → reuses request lifecycle pipeline; adds cache layer stage

### MVP Success Criteria

- All 10 topics have a working `index.html` with minimum 6 animated steps each
- Each visualizer has Next / Previous / Reset / Auto-play controls (matching JS Visualized)
- All 10 topics appear on the PHP index page with correct difficulty badges
- The index page shows progress stats (10/27 topics interactive)
- Responsive down to 768px (two-column collapses to single column)
- Zero external dependencies beyond Tailwind CDN and Alpine.js CDN
- Each single HTML file is self-contained and openable from the filesystem without a server

### Post-MVP Priorities (in order)

1. Complete all 13 Section 01 topics (remaining: Strings, Control Flow, Functions, Inheritance, Interfaces/Traits, Error Handling)
2. Complete Section 02 topics (Namespaces, Sessions, PDO, File I/O, PHP 8 Features)
3. Add Fibers — unique, high-interest topic once foundational section is complete
4. Section 03 Advanced topics
5. Cross-topic navigation links (each topic links to prerequisites and next steps)
6. Progress persistence via localStorage (same pattern as JS Visualized could adopt)

---

*End of document. This PRD drives the initial build sprint. Revisit after MVP completion to reprioritize Section 02 topics based on learner feedback.*
