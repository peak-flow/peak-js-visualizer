# JavaScript Scope & Scope Chain - Complete Guide

Understanding how JavaScript determines where variables are accessible and how it looks them up.

## 🎯 What is Scope?

**Scope determines the accessibility (visibility) of variables in different parts of your code.**

Think of scope as "where can I access this variable?"

```javascript
const globalVar = 'I am global';

function myFunction() {
  const localVar = 'I am local';

  console.log(globalVar); // ✅ Can access global
  console.log(localVar);  // ✅ Can access local
}

myFunction();
console.log(globalVar); // ✅ Can access global
console.log(localVar);  // ❌ ReferenceError - localVar is not defined
```

**Key Point:** Scope is **static** (lexical) - determined by where you write your code, not where you call it from.

---

## 📦 Types of Scope

### 1. Global Scope

**Variables declared outside any function or block.**

```javascript
// Global scope
const globalName = 'Alice';
var globalAge = 25;
let globalCity = 'NYC';

function showGlobal() {
  console.log(globalName); // ✅ Accessible anywhere
  console.log(globalAge);  // ✅ Accessible anywhere
  console.log(globalCity); // ✅ Accessible anywhere
}

showGlobal();
```

**Characteristics:**
- Accessible from anywhere in your code
- Created when script starts
- Exists for lifetime of the application
- In browsers: attached to `window` object (for `var`)
- Can lead to naming conflicts and pollution

**Global Scope Pollution:**
```javascript
// ❌ Bad - polluting global scope
var data = [1, 2, 3];
var count = 0;
var helper = function() {};

// ✅ Good - use modules or IIFE to avoid pollution
(function() {
  const data = [1, 2, 3];
  const count = 0;
  const helper = function() {};
})();
```

---

### 2. Function Scope

**Variables declared inside a function are only accessible within that function.**

```javascript
function myFunction() {
  // Function scope
  var functionVar = 'I am function scoped';
  let functionLet = 'Me too';
  const functionConst = 'Me three';

  console.log(functionVar);   // ✅ Works
  console.log(functionLet);   // ✅ Works
  console.log(functionConst); // ✅ Works
}

myFunction();

console.log(functionVar);   // ❌ ReferenceError
console.log(functionLet);   // ❌ ReferenceError
console.log(functionConst); // ❌ ReferenceError
```

**Characteristics:**
- Created when function is invoked
- Destroyed when function completes
- Each function call creates a new scope
- `var`, `let`, and `const` are all function-scoped

**Function Scope with `var`:**
```javascript
function test() {
  if (true) {
    var x = 1; // Function scoped, NOT block scoped
  }
  console.log(x); // 1 - accessible outside the if block!
}
test();
```

---

### 3. Block Scope (ES6)

**Variables declared with `let` and `const` inside `{}` blocks.**

```javascript
{
  // Block scope
  let blockLet = 'I am block scoped';
  const blockConst = 'Me too';
  var blockVar = 'I am NOT block scoped';
}

console.log(blockVar);   // ✅ 'I am NOT block scoped' (var ignores blocks)
console.log(blockLet);   // ❌ ReferenceError
console.log(blockConst); // ❌ ReferenceError
```

**Common Blocks:**
- `if` statements
- `for` loops
- `while` loops
- `try/catch` blocks
- Standalone `{}` blocks

**Block Scope Examples:**

**if blocks:**
```javascript
if (true) {
  let x = 1;
  const y = 2;
  var z = 3;
}

console.log(z); // 3 (var is function scoped)
console.log(x); // ReferenceError (let is block scoped)
console.log(y); // ReferenceError (const is block scoped)
```

**for loops:**
```javascript
// ✅ Good - let is block scoped
for (let i = 0; i < 3; i++) {
  console.log(i); // 0, 1, 2
}
console.log(i); // ReferenceError - i doesn't exist outside loop

// ❌ Problematic - var is function scoped
for (var j = 0; j < 3; j++) {
  console.log(j); // 0, 1, 2
}
console.log(j); // 3 - j still exists! (leaks into outer scope)
```

**try/catch blocks:**
```javascript
try {
  throw new Error('Oops');
} catch (error) {
  console.log(error.message); // 'Oops'
}

console.log(error); // ReferenceError - error only exists in catch block
```

---

## 🔗 The Scope Chain

**When JavaScript looks for a variable, it searches through nested scopes from innermost to outermost.**

### How Scope Chain Works

```javascript
const global = 'Global';

function outer() {
  const outerVar = 'Outer';

  function middle() {
    const middleVar = 'Middle';

    function inner() {
      const innerVar = 'Inner';

      console.log(innerVar);   // Found in: inner scope
      console.log(middleVar);  // Found in: middle scope
      console.log(outerVar);   // Found in: outer scope
      console.log(global);     // Found in: global scope
    }

    inner();
  }

  middle();
}

outer();
```

**Scope Chain Lookup Process:**

```
Step 1: Look for variable in current scope (inner)
   ↓ Not found?
Step 2: Look in parent scope (middle)
   ↓ Not found?
Step 3: Look in grandparent scope (outer)
   ↓ Not found?
Step 4: Look in global scope
   ↓ Not found?
Step 5: ReferenceError: variable is not defined
```

**Visual Representation:**

```
┌─────────────────────────────────────────────┐
│ Global Scope                                │
│ - global = 'Global'                         │
│                                             │
│  ┌──────────────────────────────────────┐  │
│  │ Outer Function Scope                 │  │
│  │ - outerVar = 'Outer'                 │  │
│  │                                      │  │
│  │  ┌───────────────────────────────┐  │  │
│  │  │ Middle Function Scope         │  │  │
│  │  │ - middleVar = 'Middle'        │  │  │
│  │  │                               │  │  │
│  │  │  ┌────────────────────────┐  │  │  │
│  │  │  │ Inner Function Scope   │  │  │  │
│  │  │  │ - innerVar = 'Inner'   │  │  │  │
│  │  │  │                        │  │  │  │
│  │  │  │ Scope Chain:           │  │  │  │
│  │  │  │ [Inner → Middle →      │  │  │  │
│  │  │  │  Outer → Global]       │  │  │  │
│  │  │  └────────────────────────┘  │  │  │
│  │  └───────────────────────────────┘  │  │
│  └──────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

---

## 🎯 Lexical Scope (Static Scope)

**JavaScript uses lexical scope: A function's scope is determined by WHERE it's written in the code, not where it's called from.**

### Example: Lexical Scope

```javascript
const name = 'Global Alice';

function outer() {
  const name = 'Outer Bob';

  function inner() {
    console.log(name); // Which 'name' will this use?
  }

  return inner;
}

const name2 = 'Different Charlie';

const myFunc = outer();
myFunc(); // "Outer Bob" - uses lexical scope (where it was WRITTEN)
```

**Why "Outer Bob"?**
- `inner()` was **written** inside `outer()`
- Lexical scope means it looks in the scope where it was **defined**
- It doesn't matter that `myFunc()` was **called** in global scope

### Lexical Scope vs Dynamic Scope

**JavaScript uses Lexical Scope:**
```javascript
let value = 'global';

function show() {
  console.log(value);
}

function outer() {
  let value = 'outer';
  show(); // What will this print?
}

outer(); // "global" - show() looks where it was DEFINED (global scope)
```

**If JavaScript used Dynamic Scope (it doesn't):**
```javascript
// Hypothetical - JavaScript does NOT work this way
outer(); // Would print "outer" - would look where it was CALLED
```

---

## 🚫 Scope vs "this" - Key Difference

**IMPORTANT:** Scope and `this` are different concepts!

### Scope is About Variables

```javascript
const name = 'Alice';

function outer() {
  const age = 25;

  function inner() {
    console.log(name); // Scope chain lookup ✅
    console.log(age);  // Scope chain lookup ✅
  }

  inner();
}
```

**Variable lookup uses the scope chain.**

### "this" is NOT in the Scope Chain

```javascript
const obj = {
  name: 'Alice',
  greet: function() {
    console.log(this.name); // 'this' is determined by HOW function is called
  }
};

obj.greet();        // "Alice" - this = obj
const fn = obj.greet;
fn();               // undefined - this = window/undefined (not obj!)
```

**`this` is determined by HOW the function is called, not where it's defined.**

### Summary Table: Scope vs "this"

| Feature | Scope | "this" |
|---------|-------|--------|
| **What it is** | Variable accessibility | Context object |
| **Determined by** | Where code is WRITTEN (lexical) | How function is CALLED (runtime) |
| **Lookup method** | Scope chain | Execution context binding |
| **Affects** | Variables (`let`, `const`, `var`) | Object context |
| **Can change?** | ❌ No (static) | ✅ Yes (dynamic) |

---

## 🏹 Arrow Functions and "this" (Scope-Related!)

**Arrow functions DON'T have their own `this` - they inherit it from the surrounding lexical scope.**

This is a **scope concept** because arrow functions capture `this` lexically, just like they capture variables!

### Regular Function vs Arrow Function

**Regular Function (has its own "this"):**
```javascript
const obj = {
  name: 'Alice',

  greet: function() {
    console.log(this.name); // 'this' determined by caller
  }
};

obj.greet(); // "Alice" - this = obj

const greetFunc = obj.greet;
greetFunc(); // undefined - this = window/undefined
```

**Arrow Function (inherits "this" from lexical scope):**
```javascript
const obj = {
  name: 'Alice',

  greet: () => {
    console.log(this.name); // 'this' from surrounding scope (global)
  }
};

obj.greet(); // undefined - this = window (inherited from global scope)
```

### Why Arrow Functions Inherit "this"

```javascript
const obj = {
  name: 'Alice',
  numbers: [1, 2, 3],

  // Regular function method
  printNumbers: function() {
    // 'this' here is obj

    // ❌ Problem with regular function callback
    this.numbers.forEach(function(num) {
      console.log(this.name + ': ' + num); // 'this' is undefined!
    });
  },

  // ✅ Solution: Arrow function callback
  printNumbersFixed: function() {
    // 'this' here is obj

    this.numbers.forEach((num) => {
      console.log(this.name + ': ' + num); // 'this' inherited from printNumbersFixed
    });
  }
};

obj.printNumbers();      // undefined: 1, undefined: 2, undefined: 3
obj.printNumbersFixed(); // Alice: 1, Alice: 2, Alice: 3
```

**Why does this work?**
- Arrow functions don't create their own `this`
- They look up `this` through the scope chain (lexically)
- Just like variables!

### Arrow Function "this" Lookup

```javascript
const name = 'Global';

const obj = {
  name: 'Alice',

  outer: function() {
    // Regular function - 'this' = obj

    const inner = () => {
      // Arrow function - 'this' inherited from outer scope
      console.log(this.name); // Looks up 'this' lexically → finds outer's 'this' → obj
    };

    inner();
  }
};

obj.outer(); // "Alice"
```

**Scope chain for "this" in arrow functions:**
```
Arrow function 'this' lookup:
1. Check own scope - no 'this' (arrow function)
2. Check parent scope - outer() has 'this' = obj ✅
3. Use obj as 'this'
```

### Common Use Cases

**Timer callbacks:**
```javascript
const obj = {
  name: 'Alice',
  count: 0,

  start: function() {
    // ❌ Regular function - loses 'this'
    setTimeout(function() {
      this.count++; // 'this' is window/undefined
    }, 1000);

    // ✅ Arrow function - preserves 'this'
    setTimeout(() => {
      this.count++; // 'this' is obj
      console.log(this.name + ': ' + this.count);
    }, 1000);
  }
};

obj.start(); // "Alice: 1" (after 1 second)
```

**Event handlers:**
```javascript
class Counter {
  constructor() {
    this.count = 0;

    // ❌ Regular function - 'this' becomes button element
    document.getElementById('btn1').addEventListener('click', function() {
      this.count++; // 'this' is the button!
      console.log(this.count); // undefined
    });

    // ✅ Arrow function - 'this' stays as Counter instance
    document.getElementById('btn2').addEventListener('click', () => {
      this.count++; // 'this' is the Counter instance
      console.log(this.count); // 1, 2, 3...
    });
  }
}
```

---

## 🎯 Nested Scopes and Variable Shadowing

### Variable Shadowing

**When an inner scope declares a variable with the same name as an outer scope.**

```javascript
const name = 'Global';

function outer() {
  const name = 'Outer'; // Shadows global 'name'

  function inner() {
    const name = 'Inner'; // Shadows outer 'name'
    console.log(name); // "Inner" - finds closest 'name'
  }

  inner();
  console.log(name); // "Outer"
}

outer();
console.log(name); // "Global"
```

**Shadowing stops the scope chain lookup:**
```javascript
const x = 10;

function test() {
  const x = 20; // Shadows outer x

  console.log(x); // 20 - scope chain stops at first match
  // Cannot access outer x from here!
}

test();
```

**Accessing shadowed variables (not possible directly):**
```javascript
const value = 'global';

function test() {
  const value = 'local';

  console.log(value);        // "local"
  console.log(window.value); // undefined (let/const not on window)

  // No way to access outer 'value' when shadowed by let/const!
}
```

### var vs let/const in Nested Scopes

```javascript
// var - function scoped
function testVar() {
  var x = 1;

  if (true) {
    var x = 2; // Same variable! Overwrites outer x
    console.log(x); // 2
  }

  console.log(x); // 2 - was overwritten!
}

// let - block scoped
function testLet() {
  let x = 1;

  if (true) {
    let x = 2; // Different variable! Shadows outer x
    console.log(x); // 2
  }

  console.log(x); // 1 - outer x unchanged
}

testVar();
testLet();
```

---

## 🔍 Scope Chain Lookup Examples

### Example 1: Simple Lookup

```javascript
const a = 'global a';

function outer() {
  const b = 'outer b';

  function inner() {
    const c = 'inner c';

    console.log(c); // Step 1: Found in inner scope ✅
    console.log(b); // Step 1: Not in inner → Step 2: Found in outer ✅
    console.log(a); // Step 1: Not in inner → Step 2: Not in outer → Step 3: Found in global ✅
  }

  inner();
}

outer();
```

### Example 2: Failed Lookup

```javascript
function outer() {
  function inner() {
    console.log(nonExistent);
    // Step 1: Not in inner scope
    // Step 2: Not in outer scope
    // Step 3: Not in global scope
    // Result: ReferenceError: nonExistent is not defined
  }

  inner();
}

outer();
```

### Example 3: Complex Nesting

```javascript
const level = 'global';

function one() {
  const level = 'one';

  function two() {
    const level = 'two';

    function three() {
      console.log(level); // Finds 'level' in two() scope
    }

    three();
  }

  two();
}

one(); // "two"
```

---

## 💡 Practical Examples

### Example 1: Counter with Closure

```javascript
function createCounter() {
  let count = 0; // Private variable in function scope

  return {
    increment() {
      count++; // Accesses count via scope chain
      return count;
    },
    decrement() {
      count--;
      return count;
    },
    getCount() {
      return count;
    }
  };
}

const counter = createCounter();
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.getCount());  // 2

// 'count' is private - cannot access directly
console.log(counter.count); // undefined
```

### Example 2: Loop with Block Scope

```javascript
// ❌ Problem with var (function scoped)
for (var i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i); // All log 3 (same variable)
  }, 100);
}
// Output: 3, 3, 3

// ✅ Solution with let (block scoped)
for (let j = 0; j < 3; j++) {
  setTimeout(function() {
    console.log(j); // Each has own j
  }, 100);
}
// Output: 0, 1, 2
```

### Example 3: Module Pattern

```javascript
const Calculator = (function() {
  // Private scope
  let result = 0;

  function log(operation, value) {
    console.log(`${operation}: ${value}, result: ${result}`);
  }

  // Public API
  return {
    add(n) {
      result += n;
      log('Add', n);
      return this;
    },
    subtract(n) {
      result -= n;
      log('Subtract', n);
      return this;
    },
    getResult() {
      return result;
    }
  };
})();

Calculator.add(10).subtract(3);
console.log(Calculator.getResult()); // 7

// Cannot access private variables
console.log(Calculator.result); // undefined
console.log(Calculator.log);    // undefined
```

---

## 🚨 Common Pitfalls

### Pitfall 1: Accidental Global Variables

```javascript
function test() {
  // ❌ Forgot 'let', 'const', or 'var'
  accidentalGlobal = 'Oops';
}

test();
console.log(accidentalGlobal); // "Oops" - created global variable!

// ✅ Always declare variables
function testFixed() {
  const intentional = 'Good';
}
```

### Pitfall 2: Var in Loops

```javascript
// ❌ All callbacks share same 'i'
const buttons = document.querySelectorAll('button');

for (var i = 0; i < buttons.length; i++) {
  buttons[i].addEventListener('click', function() {
    console.log(i); // Always logs buttons.length
  });
}

// ✅ Each iteration has own 'i'
for (let i = 0; i < buttons.length; i++) {
  buttons[i].addEventListener('click', function() {
    console.log(i); // Logs correct index
  });
}
```

### Pitfall 3: Block Scope Confusion

```javascript
// ❌ Expecting block scope with var
if (true) {
  var x = 1;
}
console.log(x); // 1 - var is function scoped!

// ✅ Use let for block scope
if (true) {
  let y = 1;
}
console.log(y); // ReferenceError - proper block scope
```

### Pitfall 4: TDZ with let/const in Nested Scopes

```javascript
let x = 'outer';

function test() {
  console.log(x); // ReferenceError! Not "outer"
  let x = 'inner'; // This x is hoisted but in TDZ
}

test();
```

---

## ✅ Best Practices

### 1. Use const by Default

```javascript
// ✅ Good - immutable binding
const config = { apiUrl: 'https://api.example.com' };
const helpers = {
  format() {},
  validate() {}
};

// Only use let when you need to reassign
let counter = 0;
counter++;
```

### 2. Avoid Global Variables

```javascript
// ❌ Bad - polluting global scope
var data = [];
var process = function() {};

// ✅ Good - use modules or IIFE
const MyModule = (function() {
  const data = [];

  function process() {
    // ...
  }

  return { process };
})();
```

### 3. Use Block Scope

```javascript
// ✅ Good - limit variable lifetime
if (condition) {
  const tempValue = calculateSomething();
  doSomething(tempValue);
  // tempValue is gone after this block
}

// ❌ Bad - variable lives longer than needed
const tempValue = calculateSomething();
if (condition) {
  doSomething(tempValue);
}
// tempValue still exists here
```

### 4. Declare Variables at the Top of Scope

```javascript
// ✅ Good - clear what's available in scope
function processData(items) {
  const results = [];
  let count = 0;
  let error = null;

  // ... rest of function
}
```

### 5. Avoid Shadowing When Possible

```javascript
// ❌ Confusing - same name at different levels
function outer(data) {
  const data = processData(data); // Shadows parameter!
  // ...
}

// ✅ Clear - different names
function outer(rawData) {
  const processedData = processData(rawData);
  // ...
}
```

---

## 🎓 Summary

**Key Takeaways:**

1. **Three Types of Scope:**
   - Global: Accessible everywhere
   - Function: Accessible within function
   - Block: Accessible within `{}` (let/const only)

2. **Scope Chain:**
   - JavaScript looks for variables from innermost to outermost scope
   - Search stops at first match
   - ReferenceError if not found anywhere

3. **Lexical (Static) Scope:**
   - Scope determined by WHERE code is written
   - NOT where code is called from
   - Enables closures

4. **Scope vs "this":**
   - Scope: Variable accessibility (static/lexical)
   - "this": Context object (dynamic/runtime)
   - Completely different concepts!

5. **Arrow Functions and "this":**
   - Don't have their own "this"
   - Inherit "this" from lexical scope
   - Look up "this" like any other variable

6. **var vs let/const:**
   - var: Function scoped, hoisted to undefined
   - let/const: Block scoped, TDZ until declaration

7. **Best Practices:**
   - Use const by default, let when needed, never var
   - Avoid global variables
   - Declare at top of scope
   - Minimize shadowing

---

## 🚀 Interactive Visualization

Open `index.html` to see an interactive visualization of scope chain traversal and variable lookup!

## 📚 Related Topics

- [Execution Context](../execution-context/README.md) - How scope is created
- [Hoisting](../hoisting/README.md) - How declarations are processed
- [Closures](../closures/README.md) - How functions remember scope
- "this" Keyword - Context binding (different from scope!)

---

**Created**: 2025-10-21
**Purpose**: Comprehensive guide to JavaScript scope and scope chain
**Note**: Understanding scope is fundamental to understanding closures and "this"!
