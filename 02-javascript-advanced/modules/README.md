# ES6 Modules

> Understanding how to organize and share code using JavaScript modules

---

## 📋 Quick Reference

### Export Syntax

| Type | Syntax | Import Syntax |
|------|--------|---------------|
| **Named Export** | `export const name = 'Alice';` | `import { name } from './file.js';` |
| **Multiple Named** | `export { name, age, greet };` | `import { name, age, greet } from './file.js';` |
| **Default Export** | `export default function() {}` | `import anything from './file.js';` |
| **Mixed** | `export default User; export const version = '1.0';` | `import User, { version } from './file.js';` |
| **Rename Export** | `export { name as userName };` | `import { userName } from './file.js';` |
| **Rename Import** | `export const name = 'Alice';` | `import { name as userName } from './file.js';` |
| **Namespace** | `export const a = 1; export const b = 2;` | `import * as utils from './file.js';` |
| **Re-export** | `export { name } from './other.js';` | `import { name } from './file.js';` |

### CommonJS vs ES6 Modules

| Feature | CommonJS (Node.js) | ES6 Modules |
|---------|-------------------|-------------|
| **Syntax** | `require()` / `module.exports` | `import` / `export` |
| **Loading** | Synchronous | Asynchronous |
| **File Extension** | `.js` | `.mjs` or `.js` with `"type": "module"` |
| **Dynamic Import** | ✅ `require(variable)` | ✅ `await import(variable)` (async) |
| **Tree Shaking** | ❌ No | ✅ Yes |
| **Top-level await** | ❌ No | ✅ Yes |
| **Browser Support** | ❌ No (needs bundler) | ✅ Yes (modern browsers) |
| **this in module** | `exports` object | `undefined` |

---

## 🎯 What Are Modules?

**Modules are separate files that contain code (functions, classes, variables) that can be imported and used in other files.**

### Why Use Modules?

1. **Code Organization** - Break large codebases into smaller, manageable files
2. **Reusability** - Share code across different parts of your application
3. **Encapsulation** - Keep implementation details private, expose only what's needed
4. **Namespace Management** - Avoid global variable pollution
5. **Dependency Management** - Explicitly declare what code depends on what

### Before Modules (The Old Way):

```html
<!-- ❌ Old way: Multiple script tags, global scope pollution -->
<!DOCTYPE html>
<html>
<head>
  <script src="utils.js"></script>      <!-- Defines global functions -->
  <script src="helpers.js"></script>    <!-- Might overwrite globals! -->
  <script src="app.js"></script>        <!-- Uses globals, order matters! -->
</head>
<body>
  <!-- Everything is in global scope, naming conflicts likely -->
</body>
</html>
```

### With Modules (The Modern Way):

```html
<!-- ✅ Modern way: ES6 modules, explicit imports, no globals -->
<!DOCTYPE html>
<html>
<head>
  <script type="module" src="app.js"></script>
  <!-- app.js imports only what it needs, no global pollution -->
</head>
<body>
  <!-- Clean global scope, explicit dependencies -->
</body>
</html>
```

---

## 📤 Export Syntax

### Named Exports

**Export individual values by name. Can have multiple named exports per file.**

```javascript
// math.js

// Export during declaration
export const PI = 3.14159;
export const E = 2.71828;

export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}

export class Calculator {
  constructor() {
    this.result = 0;
  }

  add(n) {
    this.result += n;
    return this;
  }
}
```

**Or export at the end:**

```javascript
// math.js

const PI = 3.14159;
const E = 2.71828;

function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

class Calculator {
  constructor() {
    this.result = 0;
  }
}

// Export all at once
export { PI, E, add, multiply, Calculator };
```

### Default Export

**Export a single "main" value from a file. Only one default export per file.**

```javascript
// User.js

// Default export (one per file)
export default class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    return `Hello, ${this.name}!`;
  }
}
```

**Or export at the end:**

```javascript
// User.js

class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    return `Hello, ${this.name}!`;
  }
}

export default User;
```

**Default export with anonymous function/class:**

```javascript
// greet.js
export default function(name) {
  return `Hello, ${name}!`;
}

// Calculator.js
export default class {
  constructor() {
    this.result = 0;
  }
  add(n) {
    this.result += n;
    return this;
  }
}
```

### Mixed Exports (Named + Default)

**You can combine one default export with multiple named exports.**

```javascript
// config.js

const API_URL = 'https://api.example.com';
const TIMEOUT = 5000;

export default {
  url: API_URL,
  timeout: TIMEOUT,
  retries: 3
};

export { API_URL, TIMEOUT };
export const VERSION = '1.0.0';
```

---

## 📥 Import Syntax

### Named Imports

```javascript
// Import specific named exports
import { PI, add, multiply } from './math.js';

console.log(PI);          // 3.14159
console.log(add(2, 3));   // 5
console.log(multiply(2, 3)); // 6

// Import and rename
import { add as sum, multiply as product } from './math.js';

console.log(sum(2, 3));     // 5
console.log(product(2, 3)); // 6

// Import all named exports as namespace
import * as math from './math.js';

console.log(math.PI);          // 3.14159
console.log(math.add(2, 3));   // 5
console.log(math.multiply(2, 3)); // 6
```

### Default Import

```javascript
// Import default export (can use any name)
import User from './User.js';

const user = new User('Alice');
console.log(user.greet()); // "Hello, Alice!"

// Can use any name for default import
import MyUser from './User.js';
import Person from './User.js';
// All refer to the same default export
```

### Mixed Imports (Named + Default)

```javascript
// Import default + named exports
import config, { API_URL, TIMEOUT, VERSION } from './config.js';

console.log(config.url);     // 'https://api.example.com'
console.log(API_URL);        // 'https://api.example.com'
console.log(VERSION);        // '1.0.0'

// Import default with namespace
import config, * as constants from './config.js';

console.log(config.url);           // Default export
console.log(constants.API_URL);    // Named export
console.log(constants.VERSION);    // Named export
```

### Import for Side Effects Only

```javascript
// Just execute the module code, don't import anything
import './polyfills.js';  // Runs code, imports nothing
import './styles.css';    // Loads styles

// Useful for:
// - Polyfills
// - Global setup
// - CSS imports (in bundlers)
```

---

## 🔄 Re-exporting

**Re-export items from other modules (useful for creating "barrel" files).**

### Re-export Named Exports:

```javascript
// shapes/index.js (barrel file)

// Re-export specific items
export { Circle } from './Circle.js';
export { Square } from './Square.js';
export { Triangle } from './Triangle.js';

// Re-export everything from a module
export * from './Rectangle.js';

// Re-export with rename
export { default as Polygon } from './Polygon.js';
```

**Usage:**

```javascript
// Instead of:
import { Circle } from './shapes/Circle.js';
import { Square } from './shapes/Square.js';
import { Triangle } from './shapes/Triangle.js';

// Can import from barrel file:
import { Circle, Square, Triangle } from './shapes/index.js';
// Or even shorter (if index.js):
import { Circle, Square, Triangle } from './shapes';
```

### Re-export Default as Named:

```javascript
// auth/index.js

// Re-export default as named
export { default as login } from './login.js';
export { default as logout } from './logout.js';
export { default as signup } from './signup.js';
```

---

## ⚡ Dynamic Imports

**Import modules dynamically at runtime using `import()` (returns a Promise).**

### Basic Dynamic Import:

```javascript
// Static import - loaded immediately
import { add } from './math.js';

// Dynamic import - loaded on demand
async function loadMath() {
  const math = await import('./math.js');
  console.log(math.add(2, 3)); // 5
}

// Or with .then()
import('./math.js')
  .then(math => {
    console.log(math.add(2, 3)); // 5
  })
  .catch(err => {
    console.error('Failed to load module:', err);
  });
```

### Use Cases for Dynamic Imports:

**1. Code Splitting (Load on Demand):**

```javascript
// Load heavy module only when needed
button.addEventListener('click', async () => {
  const { Chart } = await import('./chart-library.js');
  const chart = new Chart(data);
  chart.render();
});
```

**2. Conditional Loading:**

```javascript
// Load different modules based on condition
let parser;

if (fileType === 'json') {
  parser = await import('./json-parser.js');
} else if (fileType === 'xml') {
  parser = await import('./xml-parser.js');
}

const data = parser.parse(content);
```

**3. Lazy Loading Routes:**

```javascript
// Load route components only when navigated to
const routes = {
  '/home': () => import('./pages/Home.js'),
  '/about': () => import('./pages/About.js'),
  '/contact': () => import('./pages/Contact.js')
};

async function navigateTo(path) {
  const { default: Page } = await routes[path]();
  const page = new Page();
  page.render();
}
```

**4. Import Based on User Input:**

```javascript
// Load translation files dynamically
async function setLanguage(lang) {
  const translations = await import(`./i18n/${lang}.js`);
  applyTranslations(translations.default);
}

setLanguage('es'); // Loads ./i18n/es.js
```

---

## 🔒 Module Scope

**Each module has its own scope - variables are private by default.**

```javascript
// user.js

// Private - not exported, not accessible from outside
const SECRET_KEY = 'abc123';

function hashPassword(password) {
  return password + SECRET_KEY;
}

// Public - exported, accessible from outside
export class User {
  constructor(name, password) {
    this.name = name;
    this.password = hashPassword(password); // Uses private function
  }
}

// Private variable
let currentUser = null;

export function login(user) {
  currentUser = user; // Modifies private variable
}

export function getCurrentUser() {
  return currentUser; // Access private variable
}
```

**Importing:**

```javascript
// app.js

import { User, login, getCurrentUser } from './user.js';

// ✅ Can use exports
const user = new User('Alice', 'pass123');
login(user);
console.log(getCurrentUser()); // User instance

// ❌ Cannot access private variables/functions
console.log(SECRET_KEY);     // ReferenceError!
console.log(hashPassword);   // ReferenceError!
console.log(currentUser);    // ReferenceError!
```

### Module Singleton Pattern:

**Modules are evaluated once and cached - all imports share the same instance.**

```javascript
// counter.js

let count = 0;

export function increment() {
  count++;
}

export function getCount() {
  return count;
}
```

**Usage:**

```javascript
// fileA.js
import { increment, getCount } from './counter.js';

increment();
console.log(getCount()); // 1

// fileB.js
import { increment, getCount } from './counter.js';

increment();
console.log(getCount()); // 2 ✅ (shared state!)

// Both files share the same module instance
```

---

## 📦 CommonJS vs ES6 Modules

### CommonJS (Node.js Traditional)

**Node.js's original module system, still widely used.**

```javascript
// math.js (CommonJS)

const PI = 3.14159;

function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

// Export
module.exports = {
  PI,
  add,
  multiply
};

// Or individual exports
exports.PI = PI;
exports.add = add;
exports.multiply = multiply;

// Default export
module.exports = add;
```

**Importing (CommonJS):**

```javascript
// app.js

const math = require('./math.js');
console.log(math.PI);        // 3.14159
console.log(math.add(2, 3)); // 5

// Destructure
const { PI, add, multiply } = require('./math.js');

// Dynamic require
const moduleName = './math.js';
const math = require(moduleName); // ✅ Works (synchronous)
```

### ES6 Modules (ESM)

**Modern JavaScript module system with static imports.**

```javascript
// math.js (ES6)

export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}

// Default export
export default function add(a, b) {
  return a + b;
}
```

**Importing (ES6):**

```javascript
// app.js

import { PI, add, multiply } from './math.js';
console.log(PI);        // 3.14159
console.log(add(2, 3)); // 5

// Default import
import add from './math.js';

// Dynamic import (asynchronous)
const moduleName = './math.js';
const math = await import(moduleName); // ✅ Must be async
```

### Key Differences:

```javascript
// CommonJS - Synchronous, runtime loading
const fs = require('fs');               // Loaded at runtime
const data = require('./data.json');    // JSON parsed immediately
if (condition) {
  const util = require('./util.js');    // ✅ Works
}

// ES6 Modules - Asynchronous, static analysis
import fs from 'fs';                    // Analyzed at compile time
import data from './data.json';         // JSON parsed immediately
if (condition) {
  import util from './util.js';         // ❌ SyntaxError! (must be top-level)
  const util = await import('./util.js'); // ✅ Use dynamic import
}
```

### Using ES6 Modules in Node.js:

**Option 1: Use `.mjs` extension:**

```javascript
// math.mjs
export const add = (a, b) => a + b;

// app.mjs
import { add } from './math.mjs';
```

**Option 2: Add `"type": "module"` to package.json:**

```json
{
  "type": "module"
}
```

```javascript
// Now .js files use ES6 modules
// math.js
export const add = (a, b) => a + b;

// app.js
import { add } from './math.js';
```

**Option 3: Use CommonJS with `.cjs` extension (if "type": "module" is set):**

```json
{
  "type": "module"
}
```

```javascript
// math.cjs (CommonJS)
module.exports = {
  add: (a, b) => a + b
};

// app.js (ES6 Module)
import { createRequire } from 'module';
const require = createRequire(import.meta.url);
const { add } = require('./math.cjs');
```

---

## 🌐 Module Loading in Browsers

### Basic Usage:

```html
<!DOCTYPE html>
<html>
<head>
  <!-- type="module" enables ES6 modules -->
  <script type="module">
    import { greet } from './greet.js';
    greet('Alice');
  </script>

  <!-- External module -->
  <script type="module" src="./app.js"></script>
</head>
<body>
  <!-- Modules are deferred by default (like defer attribute) -->
</body>
</html>
```

### Module Features in Browsers:

```javascript
// Modules automatically use strict mode
// (no need for 'use strict')

// 'this' is undefined in modules (not window)
console.log(this); // undefined

// Modules are deferred by default
// (run after HTML is parsed)

// Modules can use top-level await
const data = await fetch('/api/data').then(r => r.json());
```

### Import Maps (Modern Browsers):

**Define module name mappings:**

```html
<!DOCTYPE html>
<html>
<head>
  <script type="importmap">
    {
      "imports": {
        "lodash": "https://cdn.jsdelivr.net/npm/lodash-es@4.17.21/lodash.js",
        "vue": "https://unpkg.com/vue@3/dist/vue.esm-browser.js"
      }
    }
  </script>

  <script type="module">
    // Can import using short names
    import _ from 'lodash';
    import { createApp } from 'vue';
  </script>
</head>
</html>
```

---

## ⚠️ Common Pitfalls

### 1. Forgetting File Extensions

```javascript
// ❌ Works in bundlers (Webpack, Vite), fails in browsers
import { add } from './math';

// ✅ Always include extension in browsers
import { add } from './math.js';
```

### 2. Circular Dependencies

```javascript
// a.js
import { b } from './b.js';
export const a = 'A';
console.log(b); // undefined ⚠️ (b not yet initialized!)

// b.js
import { a } from './a.js';
export const b = 'B';
console.log(a); // undefined ⚠️ (a not yet initialized!)

// ✅ Avoid circular dependencies by restructuring code
// Extract shared code to third module
```

### 3. Cannot Use Import in Non-Module Scripts

```html
<!-- ❌ Regular script, can't use import -->
<script>
  import { add } from './math.js'; // SyntaxError!
</script>

<!-- ✅ Add type="module" -->
<script type="module">
  import { add } from './math.js'; // Works!
</script>
```

### 4. Dynamic Import Path Must Be Known

```javascript
// ❌ Cannot dynamically construct entire path
const path = './utils/';
const file = 'math.js';
import(path + file); // ⚠️ May not work (depends on bundler)

// ✅ Use template literal with partial path
import(`./utils/${file}`); // ✅ Better (static part visible)

// ✅ Best: Enumerate possibilities
const modules = {
  math: './utils/math.js',
  string: './utils/string.js'
};
import(modules[file]);
```

### 5. Named Import from Default Export

```javascript
// user.js
export default class User {
  constructor(name) {
    this.name = name;
  }
}

// ❌ Can't destructure default export
import { User } from './user.js'; // undefined!

// ✅ Import as default
import User from './user.js';

// ✅ Or import default with namespace
import * as userModule from './user.js';
const User = userModule.default;
```

### 6. Mixing Named and Default Exports (Confusing)

```javascript
// ❌ Confusing: both named and default exports
export default function add(a, b) {
  return a + b;
}
export function multiply(a, b) {
  return a * b;
}

// Imports are confusing
import add, { multiply } from './math.js'; // Which is which?

// ✅ Better: Use either all named or all default (per file)
// Named exports (preferred for multiple exports)
export function add(a, b) { return a + b; }
export function multiply(a, b) { return a * b; }

// Default export (preferred for single export)
export default function add(a, b) { return a + b; }
```

### 7. Module Scripts Load Differently

```html
<!-- Regular scripts: load and execute in order, blocking -->
<script src="a.js"></script>
<script src="b.js"></script>

<!-- Module scripts: load in parallel, execute in order, deferred -->
<script type="module" src="a.js"></script>
<script type="module" src="b.js"></script>
<!-- Both load in parallel, but execute after HTML is parsed -->
```

---

## 💡 Best Practices

### 1. Prefer Named Exports

```javascript
// ✅ Named exports (better for tree shaking)
export function add(a, b) { return a + b; }
export function multiply(a, b) { return a * b; }

// ⚠️ Default export (okay for single export)
export default class User { }
```

### 2. One Module = One Purpose

```javascript
// ❌ Too many unrelated exports
export const add = (a, b) => a + b;
export const formatDate = (date) => date.toISOString();
export class User { }

// ✅ Split into focused modules
// math.js
export const add = (a, b) => a + b;

// date-utils.js
export const formatDate = (date) => date.toISOString();

// User.js
export default class User { }
```

### 3. Use Barrel Files for Clean Imports

```javascript
// components/index.js
export { Button } from './Button.js';
export { Input } from './Input.js';
export { Modal } from './Modal.js';

// Usage
import { Button, Input, Modal } from './components';
```

### 4. Keep Module Side Effects Minimal

```javascript
// ❌ Module with side effects (bad)
console.log('Module loaded!'); // Runs on import
fetch('/api/init').then(init); // Makes HTTP request!

let count = 0;
setInterval(() => count++, 1000); // Starts timer!

export function getCount() {
  return count;
}

// ✅ Export functions, let caller decide when to run
export function initialize() {
  return fetch('/api/init').then(init);
}

export function startCounter() {
  let count = 0;
  return setInterval(() => count++, 1000);
}
```

### 5. Use Absolute Imports with Bundlers

```javascript
// ❌ Relative imports get messy
import { User } from '../../../models/User.js';
import { formatDate } from '../../../../utils/date.js';

// ✅ Configure bundler for absolute imports
import { User } from '@/models/User.js';
import { formatDate } from '@/utils/date.js';
```

### 6. Type Your Module Interfaces (TypeScript)

```typescript
// math.ts
export function add(a: number, b: number): number {
  return a + b;
}

export function multiply(a: number, b: number): number {
  return a * b;
}

// Import with type safety
import { add, multiply } from './math';
add(2, 3);      // ✅
add('2', '3');  // ❌ Type error!
```

### 7. Document Your Module API

```javascript
/**
 * Math utilities for basic arithmetic operations.
 * @module utils/math
 */

/**
 * Adds two numbers.
 * @param {number} a - First number
 * @param {number} b - Second number
 * @returns {number} Sum of a and b
 */
export function add(a, b) {
  return a + b;
}
```

---

## 📚 Summary

### Key Takeaways:

1. **Module Types**:
   - **Named exports** - Multiple exports per file, import by name
   - **Default export** - One main export per file, import with any name
   - **Mixed** - Combine default + named (use sparingly)

2. **Import Syntax**:
   - Static imports: `import { name } from './file.js'` (top-level only)
   - Dynamic imports: `await import('./file.js')` (async, anywhere)
   - Namespace import: `import * as name from './file.js'`

3. **Module Scope**:
   - Each module has private scope
   - Only exports are accessible
   - Modules are singletons (shared state)

4. **CommonJS vs ES6**:
   - CommonJS: `require()`/`module.exports` (Node.js traditional)
   - ES6 Modules: `import`/`export` (modern standard)
   - ES6 supports tree shaking and static analysis

5. **Best Practices**:
   - Prefer named exports for multiple exports
   - Use barrel files for clean imports
   - One module = one purpose
   - Avoid circular dependencies
   - Keep side effects minimal
   - Always include file extensions in browsers

6. **Common Pitfalls**:
   - Forgetting file extensions
   - Circular dependencies
   - Mixing import styles
   - Dynamic import path construction

---

## 🔗 Related Topics

- **[Closures](../../01-javascript-fundamentals/closures/)** - Module scope uses closures
- **[Scope & Scope Chain](../../01-javascript-fundamentals/scope/)** - Understanding module scope
- **[Execution Context](../../01-javascript-fundamentals/execution-context/)** - How modules are evaluated
- **[Higher-Order Functions](../../01-javascript-fundamentals/higher-order-functions/)** - Often exported from modules

---

**Next Topic:** [Destructuring](../destructuring/) →
