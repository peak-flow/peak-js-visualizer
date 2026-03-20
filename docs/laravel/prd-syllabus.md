# Laravel Visualizer — Product Requirements Document & Syllabus

**Document Status:** Draft v1.0
**Date:** 2026-03-19
**Modeled After:** JavaScript Visualized (`/Users/dabraham/CascadeProjects/js-viz-2/`)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Target Audience](#2-target-audience)
3. [Learning Objectives](#3-learning-objectives)
4. [Platform Design Notes](#4-platform-design-notes)
5. [Topic Catalogue](#5-topic-catalogue)
6. [Ordered Syllabus](#6-ordered-syllabus)
7. [Visualizer Design Notes Per Section](#7-visualizer-design-notes-per-section)
8. [MVP Scope](#8-mvp-scope-12-most-impactful-topics)

---

## 1. Executive Summary

Laravel Visualizer is an interactive, step-by-step visual learning platform for the Laravel PHP framework, built as a sibling project to JavaScript Visualized. Where JS Visualized makes invisible runtime mechanics tangible (call stacks, closures, the event loop), Laravel Visualized makes invisible framework mechanics tangible: the request traveling through middleware layers, SQL queries materializing from Eloquent method chains, the service container wiring dependencies at boot time, and queue workers consuming jobs from Redis.

Laravel is notoriously "magical" — `Auth::user()`, `DB::table()`, and `Route::get()` all work through facades, service containers, and dependency injection without the learner ever seeing a `new` keyword. This magic is the primary barrier to deep Laravel understanding. The visualizer tears the curtain away, one animated step at a time.

**The core proposition:** Every Laravel concept has a natural visual metaphor. The visualizer makes those metaphors interactive, code-synced, and explorable.

**Technology approach:** Pure HTML, CSS custom properties, vanilla JS — no frameworks. Same architecture as JavaScript Visualized: a single `index.html` topic catalogue, with each topic living in its own directory (`01-routing-http/route-registration/index.html`). This keeps the project portable, zero-dependency, and deployable anywhere.

**Scope:** 7 sections, ~40 topics total. MVP delivers 12 topics covering the highest-leverage concepts.

---

## 2. Target Audience

### Primary: PHP Developer Learning Laravel

- Knows PHP syntax, OOP basics (classes, interfaces, traits), arrays, and string manipulation
- Has likely written procedural PHP or used a simpler framework (CodeIgniter, Slim, raw PHP)
- Understands HTTP at a surface level: requests have URLs and methods, responses have status codes
- Does NOT necessarily understand: dependency injection, service containers, ORMs, middleware pipelines, queue workers
- Age range: 20s–40s, self-taught or bootcamp graduate, often learning on side projects
- Learning style: learns by doing, gets frustrated by documentation without examples, needs to see things run

### Secondary: Intermediate Laravel Developer Filling Gaps

- Uses Laravel daily but relies on copy-paste patterns without understanding why they work
- Can write a route and controller but cannot explain what happens between `php artisan serve` and the response
- Wants to understand N+1 queries, eager loading, and query scopes without reading Eloquent source code
- Uses `Auth::user()` everywhere but has never looked at what a Facade actually does

### Non-Target

- Complete PHP beginners (PHP knowledge is a prerequisite, not a teaching goal)
- Experienced Laravel developers seeking advanced optimization (this is a learning tool, not a reference)
- Developers who prefer reading documentation (they are already well-served by laravel.com)

### Persona: Matias, 27

PHP freelancer building his first SaaS. Learned PHP through YouTube tutorials. Has the Laravel docs open in one tab and Stack Overflow in another. Copies route/controller patterns without understanding middleware, gets bitten by N+1 queries on every project, has never written a test. Needs to see the framework from the inside out — not more text, but motion and state.

---

## 3. Learning Objectives

By completing the full curriculum, a learner will be able to:

### Routing & HTTP
- Trace a real HTTP request from browser to controller response, naming every layer it passes through
- Explain what middleware does and write a custom middleware from scratch
- Understand how route model binding resolves a `{user}` parameter into a User model instance
- Read a routes file and predict which controller method handles a given URL+method combination

### Blade & Views
- Explain the difference between `{{ }}` and `{!! !!}` and when to use each
- Compose layouts using `@extends`, `@section`, `@yield`, and anonymous components
- Write reusable Blade components with typed props, slots, and named slots
- Understand that Blade compiles to PHP and know where the compiled output lives

### Eloquent ORM
- Map a model method chain (`User::where()->with()->get()`) to its generated SQL
- Identify and fix an N+1 query problem using eager loading
- Distinguish `hasMany`, `belongsTo`, `belongsToMany`, and `hasOneThrough` and write the correct migration
- Write and use local scopes to keep query logic encapsulated
- Use accessors and mutators to transform attribute values at model layer

### Service Container & DI
- Explain what dependency injection is and why it makes testing easier
- Describe the difference between `bind` and `singleton` in the container
- Explain what a Facade is (a static proxy to a container binding) and why it's not a real static call
- Write a service provider that registers a binding and boots the application

### Authentication & Authorization
- Explain the difference between authentication (who you are) and authorization (what you can do)
- Implement basic auth using Laravel Breeze or Fortify scaffolding
- Write a Gate closure and a Policy class, and know when to use each
- Issue and validate Sanctum API tokens for a mobile or SPA client

### Queues & Jobs
- Describe why queues exist (offload slow work from the request/response cycle)
- Write a Job class, dispatch it, and run a worker to process it
- Understand what happens to a failed job: retry, dead-letter, notification
- Schedule recurring tasks with `artisan schedule:run` and understand how the cron entry works

### Testing
- Write a feature test that hits a route, asserts a database state, and checks the response
- Use model factories to seed realistic test data in one line
- Mock external services and assert that methods were called with correct arguments

---

## 4. Platform Design Notes

### What Makes Laravel Uniquely Visualizable

Laravel differs from JavaScript's runtime model in a critical way: JavaScript visualization is about **time** (when does code run, in what order, in which context). Laravel visualization is about **space** (where does a request travel, which objects get created, how do layers communicate).

This distinction drives the entire visualizer architecture.

#### The Request/Response Lifecycle Is the Central Metaphor

Every Laravel application does one thing: receive an HTTP request and produce an HTTP response. The entire framework — routing, middleware, controllers, views, Eloquent — exists to service this pipeline. The visualizer makes this pipeline literal: a horizontal flow diagram where the request object is a visible artifact moving left to right, being transformed at each station.

Unlike JavaScript's linear call stack, Laravel's lifecycle is a **pipeline with branches**: the request can be rejected by middleware (return early), can hit a controller (which may hit the database), and the response flows back through the same middleware stack in reverse. This two-directional flow is the "wow" that no docs page ever shows clearly.

#### The Database Is Always Present

JavaScript has no persistent state between executions. Laravel always has a database. Every Eloquent visualizer needs a **live DB State panel** — a small table view showing what rows exist before a query, the generated SQL query highlighted, and the resulting collection after. This is the single most valuable panel in the entire platform because it demystifies "what did that method chain actually do?"

Design requirement: The DB State panel must show:
1. The PHP Eloquent method chain (left panel, step highlighted)
2. The generated SQL query in a monospace SQL panel (bottom left, auto-generated and color-highlighted)
3. The "before" database rows (top right)
4. The resulting Eloquent collection as a PHP array representation (bottom right)
5. Relationships shown as connecting lines between the "before" table and the returned objects

#### Middleware Is a Pipeline Metaphor

The middleware stack is not a simple before/after — it is a **nested, onion-layer structure** where each middleware wraps the next. The visualizer should render this literally: concentric rectangles where the request travels inward, hits the controller at the center, and the response travels back outward. Each layer should be named, colored, and highlight when active.

Middleware the learner sees in the default Laravel stack that need visualizing:
- `CheckForMaintenanceMode`
- `ValidatePostSize`
- `TrimStrings`
- `ConvertEmptyStringsToNull`
- `VerifyCsrfToken` (web group)
- `StartSession` (web group)
- `SubstituteBindings` (route model binding)
- `Authenticate` (auth group)

Each one should be a named, interactive layer with a tooltip explaining what it does.

#### The Service Container Needs a Dependency Graph Panel

When a controller is constructed, Laravel automatically resolves its dependencies. This resolution is invisible to the developer. The visualizer should show a **dependency graph**: nodes for each class, directed edges for "requires", and an animation showing the container walking the graph in reverse (resolving from leaves to root).

Key moments to visualize:
1. `app()->bind(LoggerInterface::class, FileLogger::class)` — registering a binding
2. `app()->make(UserController::class)` — triggering auto-resolution
3. The container reflects on `UserController::__construct(LoggerInterface $log, Mailer $mail)` and resolves each type-hint
4. The resolved graph populating with actual instances

#### Facades Demystified

The single biggest conceptual blocker for intermediate Laravel developers is: "Is `Auth::user()` a static call? Where is the actual object?" The Facade visualizer should show:
- The call to `Auth::user()` on the left (looks static)
- `Auth` facade class with its `getFacadeAccessor()` returning `'auth'`
- The container looking up the binding for `'auth'`
- The actual `AuthManager` instance being found
- `user()` being called on the real instance (animated method dispatch)

This is the single most "aha" moment in the entire platform.

#### Eloquent Relationships: The N+1 Trap

The N+1 problem is the most common performance issue beginners hit and the hardest to understand from code alone. The visualizer needs a **query log panel** that shows in real time how many SQL queries fired. Two modes:
- Mode A (Lazy loading): Show `SELECT * FROM posts` then `N` individual `SELECT * FROM users WHERE id = ?` queries firing one by one, each adding to a growing query count badge
- Mode B (Eager loading): Show `SELECT * FROM posts` then a single `SELECT * FROM users WHERE id IN (1,2,3)`, total 2 queries

Switching between modes with a toggle, watching the query count change from 51 to 2, is the most viscerally satisfying interaction on the platform.

#### What Laravel Visualized Is NOT

- Not a REPL or code executor (no server-side PHP execution; all state is simulated in JS)
- Not a full IDE (code is pre-written and stepped through, not free-form)
- Not a documentation replacement (no API reference, no exhaustive option lists)
- Not a testing environment (though it teaches testing concepts)

---

## 5. Topic Catalogue

### Section 01 — Routing & HTTP

> Core section. The request lifecycle is the foundation every other section builds on.

| Icon | Title | Description | Difficulty | Steps | Visualizer Concept (Right Panel) | Key Wow Moment |
|------|-------|-------------|-----------|-------|----------------------------------|----------------|
| 🌐 | Route Registration | How `Route::get()` registers a route in the router's route collection at boot time, before any request arrives | Beginner | 8 | Boot-time router registry table — shows route entries (method, URI, action) being added one by one as `web.php` is parsed | Seeing that routes are compiled into a lookup table before the first request ever arrives |
| 🏗️ | Request Lifecycle | End-to-end: browser sends a request, Laravel's `index.php` catches it, creates a `Request` object, dispatches through the kernel, gets a `Response` | Beginner | 12 | Horizontal pipeline diagram: Browser → `public/index.php` → `App\Http\Kernel` → Middleware Stack → Router → Controller → Response → Browser | The two-way middleware traversal — the same stack that processed the request also processes the response on the way back |
| 🧅 | Middleware Pipeline | The onion model — how each middleware calls `$next($request)` to pass control inward, and the response bubbles back outward | Intermediate | 10 | Concentric onion-ring diagram; each ring highlights when active; a `$request` dot travels inward then outward as a `$response` dot | Realizing the response doesn't come back on a different path — it comes back through the same middleware in reverse |
| 🎛️ | Controllers | How the router maps a URL to a controller method, injects the `Request`, and the controller returns a `Response` | Beginner | 8 | Split panel: route definition on left, controller class on right; animated arrow shows the router finding and calling the method | The URL `GET /users/42` resolving to exactly `UserController@show` with `$id = 42` — no magic, just a lookup |
| 📦 | Resource Routes | `Route::resource('photos', PhotoController::class)` expanding into 7 conventional routes (index, create, store, show, edit, update, destroy) | Beginner | 6 | Expandable route table: one line of PHP expands into 7 rows, each row showing method, URI, controller action, and route name | One line of PHP generating a fully RESTful API surface — the convention payoff |
| 🔗 | Route Model Binding | The `SubstituteBindings` middleware resolving `{user}` in the URI to a `User` model instance via automatic `findOrFail()` | Intermediate | 9 | Three-panel: route parameter (`{user}` = `42`) → SQL query (`SELECT * FROM users WHERE id = 42`) → resolved `$user` object passed to controller | The moment `{user}` disappears and a full `User` model object materializes in the controller signature |
| 📋 | Request Object | The `Illuminate\Http\Request` object — its properties (method, URL, headers, input, files) and how it wraps PHP's `$_SERVER`, `$_GET`, `$_POST` | Beginner | 7 | Property inspector panel: raw PHP superglobals on the left, wrapped `Request` object properties on the right; arrow showing the wrapping | Seeing that Laravel's clean `$request->input('email')` is just a well-organized wrapper around `$_POST['email']` |
| 🔀 | Route Groups & Prefixes | How `Route::prefix()`, `Route::middleware()`, and `Route::namespace()` apply shared settings to multiple routes at once | Intermediate | 7 | Group expansion tree: a parent group node expanding into child route nodes, each inheriting the group's settings (color-coded) | Understanding that route groups are purely organizational — they generate the same individual route entries, just with inherited settings applied |

---

### Section 02 — Blade & Views

> Template compilation and the view layer. Less "magic" than Eloquent but crucial for understanding how Blade is not just HTML.

| Icon | Title | Description | Difficulty | Steps | Visualizer Concept (Right Panel) | Key Wow Moment |
|------|-------|-------------|-----------|-------|----------------------------------|----------------|
| ⚙️ | Blade Compilation | How Blade syntax (`{{ }}`, `@if`, `@foreach`) is compiled to plain PHP and cached in `storage/framework/views/` | Beginner | 8 | Side-by-side diff panel: Blade source on left, compiled PHP output on right; each directive highlights its compiled equivalent as the step advances | Seeing `{{ $name }}` become `<?= e($name) ?>` — understanding the XSS protection is built into the compilation |
| 🧩 | Components & Props | Anonymous components (`<x-alert>`) and class-based components — how props are declared, validated, and passed into the component view | Intermediate | 9 | Component tree: parent template → `<x-alert type="error">` → `Alert` component PHP class → `alert.blade.php` view; props highlighted at each handoff | Props flowing from the parent template through the component class into the child view as a typed, declared interface |
| 🏛️ | Layouts & Sections | `@extends('layouts.app')`, `@section('content')`, `@yield('content')` — how child templates fill named slots in a parent layout | Beginner | 7 | Template hierarchy diagram: child view declares sections, parent layout has `@yield` placeholders; section content travels up and fills the parent's holes | The "inversion" — the child template defines what goes inside the parent, not the other way around |
| 🎰 | Slots & Named Slots | Component slots for passing template content (not just data) into a component, including named slots for header/footer/body of a card component | Intermediate | 8 | Card component with three named slot zones visually highlighted; content from parent flows into each zone, showing how components accept both data and markup | A single `<x-card>` component with three distinct content areas, all independently defined by the calling template |
| 📡 | Directives Deep Dive | `@auth`, `@guest`, `@can`, `@env`, `@production` — the conditional directives that bridge Blade with Laravel's auth and environment system | Intermediate | 7 | Directive resolver panel: each directive highlighted, with a side-panel showing which Laravel service it calls internally (Auth, Gate, Config) | `@can('update', $post)` resolving through the Gate, checking the Policy, and conditionally rendering — all in one Blade tag |
| 🔄 | Loops & Variables | `@foreach`, `@forelse`, `@for`, `@while` and the magic `$loop` variable — its properties (`$loop->index`, `$loop->last`, nested loops) | Beginner | 6 | Loop state panel: the `$loop` variable object updating in real time with each iteration, all properties visible — index, iteration, remaining, count, depth | `$loop->last` saving an `@if ($i < count($items) - 1)` check — a tiny convenience that demonstrates why conventions reduce boilerplate |

---

### Section 03 — Eloquent ORM

> The most complex section. Every topic needs a DB State panel. This section is where the most "aha" moments live.

| Icon | Title | Description | Difficulty | Steps | Visualizer Concept (Right Panel) | Key Wow Moment |
|------|-------|-------------|-----------|-------|----------------------------------|----------------|
| 🗂️ | Models & Migrations | The relationship between a Migration (database schema) and a Model (PHP class). How `$fillable`, `$table`, `$primaryKey`, and `$timestamps` control the mapping | Beginner | 8 | Split panel: Migration file defines the `users` table schema on the left; Model class on the right shows which properties map to which columns | Seeing that the model has no column definitions — it infers them from the database schema at runtime |
| 🔄 | Query Builder Chain | How `User::where('active', 1)->orderBy('name')->limit(10)->get()` builds an AST internally, and only executes SQL when `->get()` is called (deferred execution) | Intermediate | 10 | Builder state panel: method-by-method animation of internal query state building up; SQL preview panel updating with each chained call; the query only fires at `->get()` | The SQL doesn't run when you call `->where()` — it accumulates. The entire chain is a query description, not a query execution |
| 👨‍👧 | hasMany / belongsTo | One-to-many relationships — how `hasMany('App\Post')` and `belongsTo('App\User')` work at the SQL level, which side holds the foreign key, and why | Beginner | 9 | Two-table DB panel: `users` table and `posts` table, with the foreign key `user_id` highlighted; animated arrows show which model "owns" the relationship | The foreign key lives on the `posts` table, not the `users` table — and `hasMany` vs `belongsTo` tells you which side you're on |
| 🤝 | belongsToMany | Many-to-many relationships with a pivot table — `users`, `roles`, and `role_user` pivot — how `attach()`, `detach()`, and `sync()` modify the pivot | Intermediate | 11 | Three-table panel: `users`, `role_user`, and `roles` all visible; `attach()`/`detach()`/`sync()` operations animate rows appearing and disappearing in the pivot table | `sync([1, 3])` removing the user's old roles and adding new ones in a single operation — three SQL statements, one method call |
| ⚡ | Eager Loading & N+1 | The N+1 query problem: loading 50 posts with lazy loading fires 51 queries; eager loading fires 2. Interactive toggle between the two modes | Intermediate | 10 | Query log panel (center): queries firing in real time, count badge incrementing; toggle switch between lazy and eager mode; 51 vs 2 queries side by side | Toggling from lazy to eager loading watching the query count badge drop from 51 to 2 — the most viscerally satisfying interaction on the platform |
| 🔭 | Scopes | Local scopes (`scopeActive()`, `scopePopular()`) and global scopes — how they add reusable query constraints and how global scopes are automatically applied | Intermediate | 8 | Query diff panel: query without scope vs. query with scope; SQL generated by each highlighted; global scope shown as an automatic injection invisible in the model call | A global scope adding `WHERE deleted_at IS NULL` to every query automatically — understanding why soft-deleted records disappear without explicit filtering |
| 🔄 | Mutators & Accessors | Casting, accessors (`getFirstNameAttribute`), mutators (`setPasswordAttribute`), and Laravel 9+ casts via `$casts` — how attribute values are transformed when reading/writing | Intermediate | 9 | Attribute transform pipeline: raw database value on left → accessor/cast transformation → PHP value returned to code on right; reverse for mutator | The `password` mutator hashing the value before it ever reaches the database — no `Hash::make()` in the controller because the model handles it |
| 🌊 | Collections | The Eloquent Collection — how it extends Laravel's base Collection, and the higher-order methods (`filter`, `map`, `groupBy`, `pluck`) that work on in-memory results | Intermediate | 8 | Collection transformation pipeline: original collection of model objects on left, each chained method showing the in-memory transformation; no SQL after `get()` | `$users->groupBy('department')` grouping 1000 users in PHP memory with no additional SQL — understanding when to use collection methods vs. database queries |
| 🏗️ | Factories & Seeders | Model Factories (`User::factory()->times(50)->create()`) and how they use Faker to generate realistic data for testing and development | Beginner | 7 | DB State panel: empty `users` table before; factory definition showing Faker calls; table populating row-by-row as `create()` runs; final state with 50 rows | A single line of PHP populating a table with 50 realistic, unique users — understanding that factories are not just for seeding but for isolated test setup |
| 🔎 | hasOneThrough / hasManyThrough | Accessing distant relationships — `User -> hasMany(Country) -> hasMany(Post)` resolved as `hasManyThrough` — how Laravel writes the JOIN for you | Advanced | 10 | Three-table JOIN visualization: all three tables visible, the JOIN condition highlighted, the SQL Laravel generates shown step by step | Laravel writing a complex multi-table JOIN from a single model method definition — the ORM as a query author, not just a query wrapper |

---

### Section 04 — Service Container & DI

> The hardest conceptual section. These are the "why does any of this work?" topics. Critical for writing testable code.

| Icon | Title | Description | Difficulty | Steps | Visualizer Concept (Right Panel) | Key Wow Moment |
|------|-------|-------------|-----------|-------|----------------------------------|----------------|
| 📦 | Container Bindings | `app()->bind()` vs `app()->singleton()` — how the container stores bindings, what a "binding" actually is (a closure or a class name), and when re-instantiation happens | Intermediate | 9 | Container registry panel: a visual hash-map of `abstract → concrete` bindings; `bind` shown creating a new instance on each resolve (counter incrementing); `singleton` shown returning the same instance | Calling `app()->make()` twice on a `bind` binding and seeing two different objects; doing the same on a `singleton` and seeing the same object both times |
| 🔍 | Auto-Resolution | How the container uses PHP reflection to read a constructor's type-hints and automatically resolves the entire dependency graph without any explicit `bind` call | Advanced | 11 | Dependency graph panel: `UserController` node at the top, child nodes for each constructor dependency, grandchild nodes for their dependencies; container walks the tree leaf-to-root resolving each | A controller with 3 dependencies, each with their own dependencies, all resolved automatically — no `new` keyword anywhere in the application code |
| 🪟 | Facades Explained | What a Facade really is: a static proxy that calls `getFacadeAccessor()` to get a container key, resolves the binding, and forwards the call to the real instance | Advanced | 10 | Two-panel: left shows `Auth::user()` call; right shows `Auth` facade class → `getFacadeAccessor()` → container lookup → real `AuthManager` instance → `user()` call dispatched | The "static call" that isn't static — seeing `Auth::user()` resolve through 4 hops to a real object method call |
| 🏭 | Service Providers | The `register()` vs `boot()` lifecycle — how service providers are the mechanism for binding things into the container, and why order matters | Intermediate | 9 | App bootstrap timeline: a linear sequence of `register()` calls across all providers (container not ready for resolution), then all `boot()` calls (container fully registered); bindings available at boot | Seeing that `boot()` can safely type-hint dependencies because all `register()` calls are guaranteed to have completed first |
| 🔌 | Contextual Binding | Giving different implementations to different classes — `UserController` gets `FileMailer` but `AdminController` gets `SmtpMailer` from the same `Mailer` interface | Advanced | 8 | Branching resolver panel: same `Mailer` interface, two different consumer classes, two different concrete resolutions; the container choosing the correct implementation per context | The same interface resolving to different classes depending on who asks for it — inversion of control made concrete |

---

### Section 05 — Authentication & Authorization

> Guards, gates, and policies. Explains the auth layer that most developers use without understanding.

| Icon | Title | Description | Difficulty | Steps | Visualizer Concept (Right Panel) | Key Wow Moment |
|------|-------|-------------|-----------|-------|----------------------------------|----------------|
| 🔐 | Auth Scaffolding | What Laravel Breeze generates — the routes, controllers, views, and middleware that constitute the full auth flow (register, login, logout, password reset) | Beginner | 8 | Auth flow diagram: all generated routes shown as nodes, directed edges showing user journey through the flows; session lifecycle shown alongside | Understanding that "auth" is just a handful of routes, controllers, and session reads — demystifying the installed package |
| 🛡️ | Guards & Providers | The `auth.php` config — guards (how users are authenticated: session, token), providers (where users are looked up: Eloquent, DB), and how to configure multiple | Intermediate | 8 | Config-to-code linkage panel: `auth.php` on left, each key color-coded to the class it loads on right; auth cycle showing guard asking provider for a user | `Auth::user()` going through: guard → session lookup → user ID → provider → Eloquent query → `User` model |
| 🚦 | Gates | `Gate::define('update-post', ...)` — simple closure-based authorization for actions not tied to a model, and how `Gate::allows()`, `Gate::denies()`, and `@can` use them | Intermediate | 8 | Gate evaluation panel: the closure definition, the user and arguments passed in, the boolean result; Blade `@can` shown resolving through the same Gate | A Gate closure receiving `$user` and `$post`, comparing `$user->id === $post->user_id`, and returning a boolean that controls what HTML renders |
| 📋 | Policies | Resource-level authorization — `PostPolicy::update(User $user, Post $post)` — how policies are auto-discovered, how `authorize()` in controllers uses them, and the 403 response | Intermediate | 9 | Policy method map: all 7 CRUD policy methods listed; the authorization chain from `$this->authorize()` → Gate → Policy method → boolean → 403 or proceed | The controller calling `$this->authorize('update', $post)` and the framework automatically finding `PostPolicy::update()` by naming convention |
| 🪙 | Sanctum Tokens | How Sanctum issues opaque tokens for API authentication — the `personal_access_tokens` table, hashed token storage, token abilities (scopes), and request authentication via Bearer header | Intermediate | 10 | Token lifecycle panel: `createToken('mobile-app')` call → plaintext token returned (only time shown) → hashed record in DB → subsequent API request with Bearer token → hash comparison | The plaintext token only being accessible the moment it's created — after that, only a hash is stored, making token theft from the DB impossible |

---

### Section 06 — Queues & Jobs

> The asynchronous side of Laravel. Explains how background processing works at the infrastructure level.

| Icon | Title | Description | Difficulty | Steps | Visualizer Concept (Right Panel) | Key Wow Moment |
|------|-------|-------------|-----------|-------|----------------------------------|----------------|
| 📬 | Dispatching Jobs | `SendWelcomeEmail::dispatch($user)` — how the Job class is serialized, pushed onto the queue backend (Redis/database), and the HTTP request completes immediately without waiting | Intermediate | 9 | Two-timeline panel: HTTP request timeline (fast, completes after dispatch) and queue worker timeline (slower, processes the job later); job payload serialization shown | The HTTP request completing in 12ms while the email job sits in Redis waiting — the request never waits for the email to send |
| ⚙️ | Queue Workers | How `php artisan queue:work` polls the queue backend in a loop, deserializes a job payload, instantiates the Job class, calls `handle()`, and acknowledges or releases the job | Intermediate | 10 | Worker process loop animation: poll → fetch → deserialize → instantiate → handle() → acknowledge; queue depth counter decreasing as worker processes | The worker as an infinite loop — polling, working, repeating — a long-running process that Laravel restarts automatically after deploys |
| ❌ | Failed Jobs | What happens when a job throws an exception: retry delay, max attempts, `failed_jobs` table, the `failed()` callback, and dead-letter notification | Intermediate | 9 | Job state machine: queued → processing → failed (exception) → retry queue → (N attempts) → dead letter (failed_jobs table); exception details shown at failure | A job failing, being automatically retried 3 times with exponential backoff, and finally landing in the `failed_jobs` table with the exception trace |
| 🕐 | Task Scheduling | `$schedule->command('reports:daily')->daily()->emailOutputTo('admin@app.com')` — how one cron entry (`* * * * * php artisan schedule:run`) drives the entire scheduler | Intermediate | 8 | Cron timeline: minute-by-minute clock advancing, `schedule:run` firing each minute, the scheduler checking which tasks are due and running them | One cron entry. Unlimited scheduled tasks. The scheduler checks `isDue()` on every task every minute — no additional cron entries needed |
| 📊 | Job Chains & Batches | `Bus::chain([Job1, Job2, Job3])` for sequential jobs and `Bus::batch([...])` for parallel fan-out — how chain failures propagate and batch completion callbacks work | Advanced | 10 | Chain/batch flow diagram: sequential chain as a linked list with failure propagation arrows; batch as a fork-join diagram with completion/failure callbacks | A chain of 5 jobs where job 3 failing automatically cancels jobs 4 and 5, and fires a failure callback — distributed workflow in one fluent definition |

---

### Section 07 — Testing

> Testing is where the platform's value compounds: every other topic taught here can now be tested with confidence.

| Icon | Title | Description | Difficulty | Steps | Visualizer Concept (Right Panel) | Key Wow Moment |
|------|-------|-------------|-----------|-------|----------------------------------|----------------|
| 🧪 | Feature Tests | How `$this->get('/users')` in a `TestCase` boots Laravel, fires the real router, runs middleware, hits the controller, and returns a `TestResponse` for assertion | Intermediate | 10 | Test execution flow: `php artisan test` → TestCase bootstrap → HTTP kernel instantiation → route dispatch → controller → response → assertions; each assertion shown as pass/fail | A test that looks like a real HTTP request actually running through the full Laravel kernel — not a mock, not a stub, the real framework |
| 🏭 | Model Factories | `User::factory()->has(Post::factory()->count(3))->create()` — how factory definitions, states, relationships, and `afterCreating` hooks compose to create rich test data | Intermediate | 8 | Factory composition tree: parent `User::factory()` node with 3 `Post::factory()` child nodes; DB State panel showing rows created after `create()` | A 12-line factory definition generating a fully related object graph (user + posts + tags + author profile) in one fluent call |
| 🎭 | Mocking & Faking | `Mail::fake()`, `Queue::fake()`, `Storage::fake()` — how Laravel's service fakes work, how to assert that a mailable/job was dispatched without actually sending/running it | Intermediate | 9 | Fake registry panel: real binding replaced by fake at test start; test actions fire; assertion panel showing what the fake recorded (emails sent, jobs dispatched, files stored) | `Mail::fake()` replacing the real mailer with a spy, allowing `Mail::assertSent(WelcomeEmail::class)` — testing that the email was sent without an SMTP server |
| 🔬 | Database Testing | `RefreshDatabase` and `DatabaseTransactions` traits — how each test gets a clean database state, and the tradeoff between full migration vs. transaction rollback | Intermediate | 7 | Database state timeline: pre-test clean state → test creates data → assertions run → post-test rollback/refresh restoring clean state; comparison of RefreshDatabase (slower) vs. DatabaseTransactions (faster but constraints) | Every test starting with a guaranteed clean database regardless of what previous tests did — isolation as a first-class feature |

---

## 6. Ordered Syllabus

The recommended learning sequence. Each topic lists its prerequisites to prevent learners from jumping ahead and getting lost.

```
PHASE 1: THE REQUEST PIPELINE (Week 1-2)
─────────────────────────────────────────
01. Route Registration              (no prereqs)
02. Request Lifecycle               (prereq: 01)
03. Middleware Pipeline             (prereq: 02)
04. Controllers                     (prereq: 01, 02)
05. Request Object                  (prereq: 02, 04)
06. Resource Routes                 (prereq: 01, 04)
07. Route Groups & Prefixes         (prereq: 01)
08. Route Model Binding             (prereq: 04, 06)

PHASE 2: THE VIEW LAYER (Week 2-3)
───────────────────────────────────
09. Blade Compilation               (prereq: 04)
10. Layouts & Sections              (prereq: 09)
11. Components & Props              (prereq: 09, 10)
12. Slots & Named Slots             (prereq: 11)
13. Directives Deep Dive            (prereq: 09)
14. Loops & Variables               (prereq: 09)

PHASE 3: THE DATA LAYER (Week 3-5)
───────────────────────────────────
15. Models & Migrations             (prereq: 01)
16. Query Builder Chain             (prereq: 15)
17. hasMany / belongsTo             (prereq: 15)
18. belongsToMany                   (prereq: 17)
19. Eager Loading & N+1             (prereq: 16, 17)
20. Scopes                          (prereq: 16)
21. Mutators & Accessors            (prereq: 15)
22. Collections                     (prereq: 16)
23. Factories & Seeders             (prereq: 15)
24. hasOneThrough / hasManyThrough  (prereq: 17, 18)

PHASE 4: THE FRAMEWORK INTERNALS (Week 5-6)
─────────────────────────────────────────────
25. Container Bindings              (prereq: none; best after 15)
26. Auto-Resolution                 (prereq: 25)
27. Service Providers               (prereq: 25)
28. Facades Explained               (prereq: 25, 26)
29. Contextual Binding              (prereq: 26, 27)

PHASE 5: AUTH & AUTHORIZATION (Week 6-7)
──────────────────────────────────────────
30. Auth Scaffolding                (prereq: 02, 04, 15)
31. Guards & Providers              (prereq: 25, 30)
32. Gates                           (prereq: 30)
33. Policies                        (prereq: 32, 17)
34. Sanctum Tokens                  (prereq: 30, 25)

PHASE 6: QUEUES & ASYNC (Week 7-8)
────────────────────────────────────
35. Dispatching Jobs                (prereq: 25, 27)
36. Queue Workers                   (prereq: 35)
37. Failed Jobs                     (prereq: 36)
38. Task Scheduling                 (prereq: 36)
39. Job Chains & Batches            (prereq: 35, 36)

PHASE 7: TESTING (Week 8-9)
─────────────────────────────
40. Feature Tests                   (prereq: 02, 04, 15)
41. Model Factories                 (prereq: 23, 40)
42. Mocking & Faking                (prereq: 35, 40)
43. Database Testing                (prereq: 15, 40)
```

**Total: 43 topics, ~9 weeks at a comfortable pace**

### Prerequisite Dependency Graph (Simplified)

```
Route Registration
    └── Request Lifecycle
            └── Middleware Pipeline
            └── Controllers ──── Request Object
                    └── Resource Routes
                    └── Route Model Binding
                    └── Blade Compilation
                            └── Layouts & Sections
                                    └── Components & Props
                                            └── Slots

Models & Migrations
    └── Query Builder Chain
            └── Scopes
            └── Collections
            └── Eager Loading & N+1 ← hasMany / belongsTo ← belongsToMany
    └── Factories & Seeders

Container Bindings
    └── Auto-Resolution
            └── Facades Explained
    └── Service Providers
    └── Contextual Binding

Feature Tests ← (Models + Controllers)
    └── Model Factories
    └── Mocking & Faking ← Dispatching Jobs
    └── Database Testing
```

---

## 7. Visualizer Design Notes Per Section

### Section 01: Routing & HTTP — Technical Design

**Layout:** Horizontal pipeline. The browser is a box on the far left; the response returns to the far right (same box). Between them: `public/index.php`, the `Application` bootstrap, `Http\Kernel`, the middleware stack (represented as a column of named horizontal bands), the router, and the controller.

**Interaction model:** The learner steps forward/backward through the request journey. At each step, a cursor or animated dot moves along the pipeline, the relevant component highlights, and a prose description appears. Code panels show the relevant source snippet.

**Step granularity:** Each topic gets 6–12 steps. The Route Registration topic's steps might be:
1. `php artisan serve` starts; web server listening
2. `routes/web.php` is loaded
3. `Route::get('/users', [UserController::class, 'index'])` evaluated
4. Router stores the entry in its internal RouteCollection
5. (Repeat for remaining routes)
6. Request arrives; router looks up the collection
7. Match found; controller dispatched

**State panels for this section:**
- Router registry table (step-by-step population during registration topics)
- Request object inspector (expandable property tree)
- Middleware stack list with checkboxes showing which have been traversed
- HTTP response panel (status, headers, body)

**The middleware "onion" interaction (Topic: Middleware Pipeline):**
- Render 5 concentric rounded rectangles, each labeled with a middleware name
- A `$request` object (small labeled card) starts outside all rings
- User clicks "Next": the card slides through one ring (the outermost middleware runs, calls `$next()`)
- Continue until the card reaches the center (controller runs)
- `$response` card created at center, slides back outward through each ring
- Each ring that the response passes back through highlights in a different color than the request pass
- This is the key moment where "middleware runs twice" clicks for the learner

**Color coding for this section:**
- Incoming request: `--a1` (cyan/blue)
- Outgoing response: `--a2` (pink/orange)
- Middleware layers: alternating shades of `--surface` and `--subtle`
- Matched route: `--ok` (green)
- Error state: `--err` (red)

---

### Section 02: Blade & Views — Technical Design

**Layout:** The Blade section uses a two-column split: code on left, rendered output on right. A third panel at the bottom shows compiled PHP for the Blade Compilation topic.

**Compilation topic interaction:**
- Load the Blade source in the left panel with syntax highlighting
- User steps forward; each Blade directive highlights in yellow
- The corresponding compiled PHP appears highlighted in the right panel
- A running "diff" shows the transformation: `{{ $name }}` → `<?= e($name) ?>`, `@if` → `<?php if(`:

```
Blade Source              Compiled PHP
──────────────            ─────────────────
{{ $name }}        →      <?= e($name); ?>
{!! $html !!}      →      <?= $html; ?>
@if ($auth)        →      <?php if($auth): ?>
@foreach ($x as $y)→      <?php foreach($x as $y): ?>
@endforeach        →      <?php endforeach; ?>
```

**Component composition topic interaction:**
- Show the parent template calling `<x-alert type="danger" message="Error!" />`
- Animate: component tag → Laravel's component compiler finds `Alert` class → reads `type` and `message` props → passes to `components/alert.blade.php`
- The component view renders with the resolved prop values
- Key: show that props defined in `public $type` in the class become available as `$type` in the view

**Template inheritance (Layouts):**
- Render the parent layout as a wireframe with named `@yield` placeholder boxes
- Render the child view as code blocks labeled with `@section` names
- Animate: each section from the child "flying" into its corresponding yield box in the parent
- Final assembled page shown as the right panel output

---

### Section 03: Eloquent ORM — Technical Design

**This is the most technically demanding section. Every topic MUST have a DB State panel.**

**Standard 3-panel layout for Eloquent topics:**
```
┌─────────────────────┬──────────────────────────┐
│  PHP Code Panel     │  DB State Panel           │
│  (left, 50%)        │  (right, 50%)             │
│                     │  ┌────────────────────┐   │
│  User::where(...)   │  │  users table       │   │
│    ->with('posts')  │  │  id │ name │ ...   │   │
│    ->get()          │  │  1  │ Alice│ ...   │   │
│                     │  │  2  │ Bob  │ ...   │   │
│                     │  └────────────────────┘   │
├─────────────────────┴──────────────────────────┤
│  SQL Panel (bottom, full width)                 │
│  SELECT * FROM `users` WHERE `active` = 1      │
│  LIMIT 10                                       │
└─────────────────────────────────────────────────┘
```

**N+1 Query topic — the star of the section:**

This topic needs the most interactive design investment. Two modes triggered by a toggle:

Mode A — Lazy Loading (the problem):
```
Step 1: $posts = Post::all()
        SQL: SELECT * FROM posts
        Query count badge: 1

Step 2-51: foreach ($posts as $post) {
               echo $post->user->name;  // triggers a new query
           }
        SQL (fires 50 times): SELECT * FROM users WHERE id = ?
        Query count badge: 1 → 2 → 3 → ... → 51
```
Animate the badge incrementing from 1 to 51, each increment a flash of red. The DB State panel shows each user row loading individually.

Mode B — Eager Loading (the fix):
```
Step 1: $posts = Post::with('user')->get()
        SQL 1: SELECT * FROM posts
        SQL 2: SELECT * FROM users WHERE id IN (1, 2, 3, ...)
        Query count badge: 2 (stays at 2)
```
The contrast — 51 queries reduced to 2 — should be shown side-by-side after both modes have been stepped through.

**Relationships visualization:**

For `hasMany` / `belongsTo`:
- Two tables visible side by side: `users` (left) and `posts` (right)
- The `user_id` column in `posts` highlighted with a connecting line back to the `id` column in `users`
- Clicking a user row highlights all posts belonging to that user
- Arrow labels: "User hasMany Posts (foreign key is on posts table)" and "Post belongsTo User"

For `belongsToMany`:
- Three tables: `users`, `role_user`, `roles`
- The pivot table center stage, with connecting lines to both sides
- `attach(2)` operation: animate a new row appearing in `role_user`
- `detach(2)` operation: animate the row disappearing
- `sync([1, 3])` operation: show rows 2 removed, rows 1 and 3 confirmed — three SQL statements animated sequentially

---

### Section 04: Service Container & DI — Technical Design

**This is the most abstract section. The challenge is making invisible framework machinery visible.**

**Container registry panel:**

Render the container as a visual hash table: keys are abstract class/interface names, values are concrete bindings (closures or class names).

```
Container Registry
┌─────────────────────────────────────────────────────┐
│  Abstract                  │  Concrete               │
├────────────────────────────┼─────────────────────────┤
│  LoggerInterface           │  FileLogger (bind)      │
│  Mailer                    │  SmtpMailer (singleton) │
│  UserRepository            │  EloquentUserRepo (bind)│
│  CacheRepository           │  RedisCache (singleton) │
└─────────────────────────────────────────────────────┘
```

Each row is interactive: click a row to see the binding definition code. `singleton` entries have a lock icon indicating they are instantiated once.

**Auto-Resolution visualization:**

Render as a directed acyclic graph. Nodes are classes; edges point from dependent to dependency.

```
UserController
    ├── UserRepository
    │       └── DatabaseConnection
    ├── Mailer
    │       └── SmtpConfig
    └── Logger
```

Animation: the container starts at the root (`UserController`), reads its constructor, and recursively walks down the tree. Leaf nodes are resolved first (no dependencies), then their parents, up to the root. Each node changes color as it resolves (grey → animating → green with checkmark).

**Facades deep-dive interaction:**

Step 1: Show `Auth::user()` call in PHP code panel
Step 2: Highlight the `Auth` class — show it extends `Facade`
Step 3: Highlight `getFacadeAccessor()` returning string `'auth'`
Step 4: Show the container registry — `'auth'` key resolves to `AuthManager`
Step 5: Show the `AuthManager` instance with a `user()` method
Step 6: Show `user()` being called on the real instance
Step 7: Show the `User` model returned

The code panel should make clear at each step whether we're in the Facade class or the real class — a class label badge on the code panel that changes.

---

### Section 05: Auth & Authorization — Technical Design

**The auth section spans two different subsystems: authentication (who you are) and authorization (what you can do). Keep these clearly separated in UI.**

**Auth flow visualization (Auth Scaffolding):**

Use a node-graph flow diagram:

```
/register (GET)  → RegisterController@showForm
/register (POST) → RegisterController@store → create User → login → redirect /home
/login   (GET)  → LoginController@showForm
/login   (POST) → LoginController@attempt → Auth::attempt() → session → redirect
/logout  (POST) → LogoutController@logout → session invalidate → redirect /
```

Each node is clickable to see the relevant controller method. The session lifecycle runs in a persistent side panel showing session state (empty → has user ID → empty after logout).

**Gate vs Policy distinction:**

This is a common confusion point. Show a clear decision tree:

```
Is the action tied to a specific model instance?
    ├── No  → Use a Gate    (Gate::define('view-dashboard', fn($user) => ...))
    └── Yes → Use a Policy  (PostPolicy::update(User $user, Post $post))
```

Then show both patterns side-by-side with the same authorization logic implemented both ways.

**Sanctum token lifecycle:**

This needs careful sequencing because the token handling is security-critical:

```
Step 1: POST /sanctum/token
Step 2: Server creates PersonalAccessToken record
Step 3: Plain text token generated (token = hash_prefix + plain)
Step 4: ONLY NOW is the plain text returned in JSON response (highlight: last time!)
Step 5: DB stores HASHED token
Step 6: Client stores plain token in local storage / keychain

Subsequent requests:
Step 7: Client sends: Authorization: Bearer <plain_token>
Step 8: Server hashes the received token
Step 9: Hashed value compared against DB record
Step 10: If match, user resolved and authenticated
```

The DB State panel must show the `personal_access_tokens` table with the hashed token visible — and a callout that the plain text is never stored.

---

### Section 06: Queues & Jobs — Technical Design

**The queue section requires a two-timeline layout: the web request timeline and the worker timeline run on different "processes" with different lifecycles.**

**Two-timeline layout:**

```
Web Request Process (top row, fast):
[Request arrives] → [Controller dispatches job] → [Job pushed to Redis] → [Response: 200 OK] ← ends

Queue Worker Process (bottom row, slower):
[worker:poll] → [job found] → [deserialize] → [handle()] → [acknowledge] → [poll again...]
                                                                ↑
                                              Time gap here — the request is long gone
```

This temporal separation — the request completing before the job runs — is the core concept. Use a timestamp marker to show the delta.

**Failed job state machine:**

```
QUEUED → PROCESSING → FAILED (exception thrown)
                          ↓
                      retries_remaining > 0?
                          ├── Yes → back to QUEUED (with delay)
                          │         (repeat up to max_tries)
                          └── No  → DEAD LETTER (failed_jobs table)
                                        ↓
                                    failed() callback called
                                    notification sent
```

Each state shown as a node, transitions as labeled arrows. The `failed_jobs` table shown populating in the DB State panel.

**Scheduling visualization:**

Use a clock metaphor — an animated minute hand advancing through 5 minutes of "fake time":

```
Minute 1 (00:00): schedule:run fires → checks all tasks → none due
Minute 2 (01:00): schedule:run fires → checks all tasks → none due
...
Minute 60 (60:00): schedule:run fires → daily() task is due → runs report command
```

The `everyMinute()`, `hourly()`, `daily()`, and `weekly()` frequencies shown as horizontal bands on a timeline grid — like a Gantt chart — with each `schedule:run` invocation shown as a vertical line sweeping across.

---

### Section 07: Testing — Technical Design

**The testing section should make tests feel like superpowers, not chores. The key is showing the test running through the real framework, not a mock framework.**

**Feature test execution flow:**

```
PHPUnit starts → TestCase::setUp() → RefreshDatabase migrates
→ $this->get('/users/1')
    → Http\Kernel instantiated (real kernel!)
    → Middleware stack runs
    → Router dispatches
    → UserController@show runs
    → Eloquent query fires (using in-memory SQLite)
    → View rendered (or JSON returned)
    → TestResponse returned
→ ->assertStatus(200)
→ ->assertSee('Alice')
→ ->assertDatabaseHas('users', [...])
```

Each assertion shown as a colored badge: green check for pass, red X for fail. The DB State panel shows the SQLite database used in the test.

**Factory composition tree:**

For complex factory relationships, render the factory call as a tree that expands as it builds:

```
User::factory()                    → creates 1 user
    ->has(Post::factory()->count(3)) → creates 3 posts, linked to user
    ->has(Profile::factory())        → creates 1 profile, linked to user
    ->create()
```

Show the DB State panel with `users`, `posts`, and `profiles` tables populating as each factory runs. Total DB writes: 5 rows across 3 tables, from one fluent call.

**Fakes visualization:**

Show the service container replacement:

```
Before test:    'mailer' → SmtpMailer (real, would send emails)
During test:    'mailer' → MailFake (fake, records calls internally)
After test:     'mailer' → SmtpMailer (restored)
```

The `MailFake` object shown as a notebook — every `send()` call is written into the notebook rather than sent. `Mail::assertSent()` reads the notebook and asserts the entry exists.

---

## 8. MVP Scope (12 Most Impactful Topics)

The MVP delivers the 12 topics with the highest learner-value-per-development-hour ratio. Selected to cover every major section, prioritizing topics where the visualizer provides understanding unavailable from text alone.

### Selection Criteria

1. **Blocking concepts**: Without understanding this, learner cannot progress
2. **Visual payoff**: The visualization is dramatically better than reading docs
3. **Frequency of confusion**: Topics where developers most often operate on wrong mental models
4. **Foundation for other topics**: Understanding it unlocks multiple other topics

### MVP Topic List

| Priority | Section | Topic | Justification |
|----------|---------|-------|---------------|
| 1 | Routing & HTTP | **Request Lifecycle** | Foundation for everything; every other topic assumes this mental model |
| 2 | Routing & HTTP | **Middleware Pipeline** | The "onion" animation is a top-1 visual payoff; middleware confusion is #1 blocker |
| 3 | Eloquent ORM | **Eager Loading & N+1** | The query count badge dropping from 51→2 is the platform's hero moment; affects every real app |
| 4 | Service Container | **Facades Explained** | Most common "magic" that confuses intermediate developers; 6-step demystification is the key unlock |
| 5 | Eloquent ORM | **Query Builder Chain** | Deferred execution is misunderstood by most beginners; explains why WHERE doesn't hit the DB |
| 6 | Routing & HTTP | **Route Model Binding** | Used constantly; the `SubstituteBindings` → `findOrFail()` chain is never explained in docs |
| 7 | Eloquent ORM | **hasMany / belongsTo** | Every non-trivial app uses relationships; the foreign-key placement confusion affects schema design |
| 8 | Service Container | **Container Bindings** | Understanding `bind` vs `singleton` is prerequisite to understanding the entire framework boot |
| 9 | Blade & Views | **Blade Compilation** | Seeing `{{ }}` compile to `e()` explains XSS protection and demystifies the template engine |
| 10 | Auth & Authorization | **Gates** | Authorization is universally needed and universally misunderstood; Gate visualization is self-contained |
| 11 | Queues & Jobs | **Dispatching Jobs** | The two-timeline visualization of the async gap is unavailable anywhere else; fundamental to scalable apps |
| 12 | Testing | **Feature Tests** | Shows that testing the real kernel is possible and not hard; highest leverage for adoption |

### MVP Development Sequence

Build in this order to maximize usability during development (each shipped topic can be used by learners immediately):

```
Sprint 1 (Foundation)
  1. Request Lifecycle          — establishes the platform template and pipeline layout
  2. Middleware Pipeline         — reuses pipeline layout; high-payoff visual
  3. Blade Compilation          — independent section; simpler to build (no DB panel)

Sprint 2 (Eloquent Core)
  4. Models & Migrations        — prerequisites the remaining Eloquent topics
  5. Query Builder Chain        — establishes DB State panel pattern for the section
  6. hasMany / belongsTo        — establishes relationship visualization pattern
  7. Eager Loading & N+1        — the platform's marquee feature

Sprint 3 (Framework Internals + Auth)
  8. Container Bindings         — establishes container registry panel pattern
  9. Facades Explained          — reuses container panel; high payoff
 10. Route Model Binding        — reuses pipeline + DB panel patterns already built
 11. Gates                      — self-contained; good ramp into auth section

Sprint 4 (Async + Testing)
 12. Dispatching Jobs           — establishes two-timeline layout pattern
     (Feature Tests defer to post-MVP: needs RefreshDatabase + assertion panel design)
```

### What MVP Excludes (and Why)

| Excluded Topic | Reason |
|----------------|--------|
| Feature Tests | High design complexity (needs in-browser SQLite simulation); defer to v1.1 |
| belongsToMany | Builds on hasMany; better as a follow-on topic |
| Service Providers | Important but learnable after Container Bindings; less visual payoff |
| Sanctum Tokens | Security nuance requires careful UX design; high risk for v1 |
| Queue Workers | Better after Dispatching Jobs; two-timeline already introduced |
| All Blade slots/components | Blade Compilation unlocks these; defer after MVP |
| All Scheduling | Lower urgency than core queue concepts |

### MVP Success Metrics

- **Completion rate**: >60% of users who start a topic complete all steps (vs. ~20% for text tutorials)
- **Time-to-insight**: User reaches the "wow moment" step within 5 minutes of opening a topic
- **Return visits**: >40% of users return within 7 days to complete a second topic
- **Share rate**: >15% of users share a topic link (visualizer as the "aha" shareable artifact)
- **N+1 topic engagement**: Average time on Eager Loading & N+1 topic >8 minutes (high engagement = high value)

---

## Appendix A: File Structure

```
laravel-viz/
├── index.html                          # Topic catalogue (mirrors js-viz-2 structure)
├── docs/
│   └── laravel/
│       └── prd-syllabus.md             # This document
│
├── 01-routing-http/
│   ├── route-registration/index.html
│   ├── request-lifecycle/index.html    # MVP Sprint 1
│   ├── middleware-pipeline/index.html  # MVP Sprint 1
│   ├── controllers/index.html
│   ├── resource-routes/index.html
│   ├── route-model-binding/index.html  # MVP Sprint 3
│   ├── request-object/index.html
│   └── route-groups/index.html
│
├── 02-blade-views/
│   ├── blade-compilation/index.html    # MVP Sprint 1
│   ├── components-props/index.html
│   ├── layouts-sections/index.html
│   ├── slots-named-slots/index.html
│   ├── directives/index.html
│   └── loops-variables/index.html
│
├── 03-eloquent-orm/
│   ├── models-migrations/index.html    # MVP Sprint 2
│   ├── query-builder/index.html        # MVP Sprint 2
│   ├── has-many-belongs-to/index.html  # MVP Sprint 2
│   ├── belongs-to-many/index.html
│   ├── eager-loading-n1/index.html     # MVP Sprint 2 (hero)
│   ├── scopes/index.html
│   ├── mutators-accessors/index.html
│   ├── collections/index.html
│   ├── factories-seeders/index.html
│   └── has-one-through/index.html
│
├── 04-service-container/
│   ├── container-bindings/index.html   # MVP Sprint 3
│   ├── auto-resolution/index.html
│   ├── facades/index.html              # MVP Sprint 3
│   ├── service-providers/index.html
│   └── contextual-binding/index.html
│
├── 05-auth-authorization/
│   ├── auth-scaffolding/index.html
│   ├── guards-providers/index.html
│   ├── gates/index.html                # MVP Sprint 3
│   ├── policies/index.html
│   └── sanctum-tokens/index.html
│
├── 06-queues-jobs/
│   ├── dispatching-jobs/index.html     # MVP Sprint 4
│   ├── queue-workers/index.html
│   ├── failed-jobs/index.html
│   ├── task-scheduling/index.html
│   └── job-chains-batches/index.html
│
└── 07-testing/
    ├── feature-tests/index.html
    ├── model-factories/index.html
    ├── mocking-faking/index.html
    └── database-testing/index.html
```

---

## Appendix B: Topic Card Data Structure for `index.html`

Each topic in the catalogue `index.html` follows the same data shape as JavaScript Visualized, extended with Laravel-specific metadata:

```javascript
{
  icon: '🌐',
  title: 'Route Registration',
  desc: 'How Route::get() registers a route in the router\'s route collection at boot time, before any request arrives',
  path: '01-routing-http/route-registration/index.html',  // null = coming soon
  difficulty: 'beginner',      // 'beginner' | 'intermediate' | 'advanced'
  steps: 8,                    // estimated step count for planning only
  section: '01-routing-http',  // for filtering
  mvp: false,                  // true = include in MVP badge
}
```

The `steps` field is planning metadata only — it does not render in the card. The `mvp` field could render an optional "MVP" badge in early development to signal which topics are prioritized.

---

## Appendix C: Visual Panel Vocabulary

Establishing consistent names for panel types used across all topics, so development and design can reference them without ambiguity:

| Panel Name | Description | First Used In |
|------------|-------------|---------------|
| **Code Panel** | Left panel showing PHP/Blade source with step-synchronized highlighting | All topics |
| **Pipeline Panel** | Horizontal flow diagram showing request/response travel through layers | Request Lifecycle, Middleware |
| **DB State Panel** | Table view showing rows before and after a database operation | All Eloquent topics |
| **SQL Panel** | Monospace SQL query display, auto-generated from Eloquent chain | All Eloquent topics |
| **Container Registry Panel** | Visual hash-map of container bindings (abstract → concrete) | Service Container topics |
| **Dependency Graph Panel** | DAG visualization of class dependencies | Auto-Resolution, Facades |
| **Query Log Panel** | Running list of fired SQL queries with count badge | Eager Loading & N+1 |
| **Collection Panel** | Array/object tree showing an Eloquent collection's contents | Collections, Relationships |
| **Auth Flow Panel** | Node-graph of auth routes and session state | Auth Scaffolding, Guards |
| **Worker Timeline** | Dual-row timeline showing web process and worker process | Queue topics |
| **Cron Grid Panel** | Gantt-style grid showing scheduled task frequencies | Task Scheduling |
| **Fake Notebook Panel** | Recorded calls panel for Mail::fake(), Queue::fake() etc | Testing/Mocking |
| **Assertion Panel** | Test assertion results with pass/fail badges | Feature Tests |

---

*End of Document — Laravel Visualizer PRD & Syllabus v1.0*
