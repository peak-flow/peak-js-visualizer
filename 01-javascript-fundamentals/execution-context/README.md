# JavaScript Execution Context - Complete Guide

Understanding the fundamental mechanism that powers JavaScript execution, hoisting, closures, and the "this" keyword.

## 🎯 What is an Execution Context?

**An Execution Context is the environment in which JavaScript code is evaluated and executed.**

Think of it as a "box" that contains:
- **Variables** defined in that scope
- **Functions** defined in that scope
- **The value of `this`**
- **Scope chain** for variable lookup
- **Reference to outer environment**

Every time you run JavaScript code, an execution context is created.

---

## 📦 Types of Execution Contexts

### 1. Global Execution Context (GEC)

**Created when JavaScript starts running.** There's only ONE global execution context.

```javascript
// This code runs in the Global Execution Context
const globalVar = 'I am global';

function myFunc() {
  console.log(globalVar); // Can access global scope
}
```

**Global Context contains:**
- Global object (`window` in browsers, `global` in Node.js)
- `this` points to global object
- All global variables and functions

### 2. Function Execution Context (FEC)

**Created every time a function is invoked.** A new FEC is created for each function call.

```javascript
function outer() {
  const outerVar = 'outer';

  function inner() {
    const innerVar = 'inner';
    console.log(outerVar); // Has reference to outer's context
  }

  inner(); // Creates new execution context
}

outer(); // Creates new execution context
```

### 3. Eval Execution Context (Rare)

**Created when code runs inside `eval()` function.** (Avoid using eval!)

```javascript
eval('const x = 1'); // Creates eval execution context
```

---

## 🔄 How Execution Contexts are Created

### Two Phases:

#### **Phase 1: Creation Phase (Memory Creation Phase)**

Before code executes, JavaScript sets up the execution context:

**Steps:**
1. Create the Variable Environment (VE)
2. Create the Scope Chain
3. Determine the value of `this`

**During Creation:**

```javascript
function example() {
  console.log(a); // undefined (hoisted)
  console.log(b); // ReferenceError (TDZ)

  var a = 1;
  let b = 2;

  function foo() {
    return 'Hello';
  }
}
```

**Memory Created:**
```javascript
ExecutionContext = {
  VariableEnvironment: {
    a: undefined,           // var is initialized
    b: <uninitialized>,     // let is in TDZ
    foo: <function object>  // function is fully hoisted
  },
  ScopeChain: [/* references to outer scopes */],
  this: <determined by how function is called>
}
```

#### **Phase 2: Execution Phase (Code Execution Phase)**

JavaScript executes the code line by line and assigns values:

```javascript
ExecutionContext = {
  VariableEnvironment: {
    a: 1,                   // assigned during execution
    b: 2,                   // assigned during execution
    foo: <function object>  // already set
  },
  ScopeChain: [/* ... */],
  this: <...>
}
```

---

## 📚 The Call Stack (Execution Stack)

**The Call Stack manages execution contexts using LIFO (Last In, First Out).**

```javascript
function first() {
  console.log('Inside first');
  second();
  console.log('Back to first');
}

function second() {
  console.log('Inside second');
  third();
  console.log('Back to second');
}

function third() {
  console.log('Inside third');
}

first();
```

**Call Stack Evolution:**

```
Step 1: Program starts
┌─────────────────┐
│ Global Context  │ ← Bottom of stack (always present)
└─────────────────┘

Step 2: first() is called
┌─────────────────┐
│ first() Context │ ← Top of stack
├─────────────────┤
│ Global Context  │
└─────────────────┘

Step 3: second() is called from first()
┌─────────────────┐
│ second() Context│ ← Top of stack
├─────────────────┤
│ first() Context │
├─────────────────┤
│ Global Context  │
└─────────────────┘

Step 4: third() is called from second()
┌─────────────────┐
│ third() Context │ ← Top of stack (currently executing)
├─────────────────┤
│ second() Context│
├─────────────────┤
│ first() Context │
├─────────────────┤
│ Global Context  │
└─────────────────┘

Step 5: third() finishes
┌─────────────────┐
│ second() Context│ ← Back to executing second()
├─────────────────┤
│ first() Context │
├─────────────────┤
│ Global Context  │
└─────────────────┘

Step 6: second() finishes
┌─────────────────┐
│ first() Context │ ← Back to executing first()
├─────────────────┤
│ Global Context  │
└─────────────────┘

Step 7: first() finishes
┌─────────────────┐
│ Global Context  │ ← Back to global
└─────────────────┘
```

**Output:**
```
Inside first
Inside second
Inside third
Back to second
Back to first
```

---

## 🎨 Detailed Example: Step-by-Step

```javascript
let global = 'Global';

function outer(a) {
  let outerVar = 'Outer';

  function inner(b) {
    let innerVar = 'Inner';
    console.log(global, outerVar, innerVar, a, b);
  }

  inner(20);
}

outer(10);
```

### Step 1: Global Execution Context Created

**Creation Phase:**
```javascript
GlobalExecutionContext = {
  VariableEnvironment: {
    global: <uninitialized>,  // let is in TDZ
    outer: <function object>  // function hoisted
  },
  ScopeChain: [GlobalScope],
  this: window (or global)
}
```

**Execution Phase:**
```javascript
GlobalExecutionContext = {
  VariableEnvironment: {
    global: 'Global',         // assigned
    outer: <function object>
  },
  ScopeChain: [GlobalScope],
  this: window
}
```

### Step 2: outer(10) is called - New FEC Created

**Creation Phase:**
```javascript
OuterFunctionContext = {
  VariableEnvironment: {
    a: 10,                    // parameter
    outerVar: <uninitialized>,
    inner: <function object>
  },
  ScopeChain: [OuterScope, GlobalScope],
  this: window (non-strict) or undefined (strict)
}
```

**Execution Phase:**
```javascript
OuterFunctionContext = {
  VariableEnvironment: {
    a: 10,
    outerVar: 'Outer',        // assigned
    inner: <function object>
  },
  ScopeChain: [OuterScope, GlobalScope],
  this: window
}
```

### Step 3: inner(20) is called - New FEC Created

**Creation Phase:**
```javascript
InnerFunctionContext = {
  VariableEnvironment: {
    b: 20,                    // parameter
    innerVar: <uninitialized>
  },
  ScopeChain: [InnerScope, OuterScope, GlobalScope],
  this: window
}
```

**Execution Phase:**
```javascript
InnerFunctionContext = {
  VariableEnvironment: {
    b: 20,
    innerVar: 'Inner'         // assigned
  },
  ScopeChain: [InnerScope, OuterScope, GlobalScope],
  this: window
}

// console.log executes
// Looks up variables in scope chain:
// - global: not in InnerScope, not in OuterScope, found in GlobalScope ✅
// - outerVar: not in InnerScope, found in OuterScope ✅
// - innerVar: found in InnerScope ✅
// - a: not in InnerScope, found in OuterScope ✅
// - b: found in InnerScope ✅

// Output: "Global Outer Inner 10 20"
```

### Step 4: Functions Complete, Contexts Pop Off Stack

```
inner() finishes → InnerFunctionContext removed
outer() finishes → OuterFunctionContext removed
Program ends → GlobalExecutionContext remains
```

---

## 🔍 Variable Environment vs Lexical Environment

### Variable Environment

Contains:
- Variables declared with `var`
- Function declarations
- Function parameters

### Lexical Environment

Contains:
- Variables declared with `let` and `const`
- Outer environment reference (parent scope)

**Combined, they form the complete Execution Context.**

```javascript
function example(param) {
  var varVariable = 1;
  let letVariable = 2;
  const constVariable = 3;

  function innerFunc() {}
}

// Execution Context created:
{
  VariableEnvironment: {
    param: <value>,
    varVariable: undefined → 1,
    innerFunc: <function>
  },
  LexicalEnvironment: {
    letVariable: <TDZ> → 2,
    constVariable: <TDZ> → 3
  },
  OuterEnvironment: <reference to parent scope>,
  ThisBinding: <value of this>
}
```

---

## 🧠 This is Why Hoisting Works!

### Hoisting Explained Through Execution Context

```javascript
console.log(myVar);      // undefined
console.log(myFunc);     // [Function: myFunc]
console.log(myLet);      // ReferenceError

var myVar = 1;
let myLet = 2;

function myFunc() {
  return 'Hello';
}
```

**During Creation Phase:**

```javascript
ExecutionContext = {
  VariableEnvironment: {
    myVar: undefined,        // ← This is hoisting!
    myFunc: <function object> // ← Function fully hoisted!
  },
  LexicalEnvironment: {
    myLet: <uninitialized>   // ← In TDZ!
  }
}
```

**Hoisting isn't "moving code"** - it's the Execution Context creation phase setting up memory!

---

## 🎯 This is How Closures Work!

### Closures Explained Through Execution Context

```javascript
function outer() {
  let count = 0;

  function inner() {
    count++;
    console.log(count);
  }

  return inner;
}

const myFunc = outer();
myFunc(); // 1
myFunc(); // 2
```

**What happens:**

**1. outer() executes, creates context:**
```javascript
OuterContext = {
  VariableEnvironment: {
    count: 0,
    inner: <function object>
  },
  ScopeChain: [OuterScope, GlobalScope]
}
```

**2. outer() returns inner function**

Normally, OuterContext would be garbage collected.

**BUT** - inner() has a reference to OuterContext in its scope chain!

**3. inner() is called later:**
```javascript
InnerContext = {
  VariableEnvironment: {},
  ScopeChain: [InnerScope, OuterScope, GlobalScope]
                          ↑
                    Still has reference!
}
```

**The scope chain keeps OuterContext alive!** That's a closure!

---

## 🎭 This is How "this" Works!

The value of `this` is determined **when the execution context is created**.

### Global Context

```javascript
console.log(this); // window (browser) or global (Node.js)
```

### Function Context (Normal Function)

```javascript
function showThis() {
  console.log(this);
}

showThis(); // window (non-strict) or undefined (strict mode)
```

### Method Context

```javascript
const obj = {
  name: 'Alice',
  greet() {
    console.log(this.name);
  }
};

obj.greet(); // "Alice" - this is obj

const greetFunc = obj.greet;
greetFunc(); // undefined - this is window/undefined
```

### Arrow Function Context

```javascript
const obj = {
  name: 'Alice',
  greet: () => {
    console.log(this.name);
  }
};

obj.greet(); // undefined - arrow functions don't have their own 'this'
// They inherit 'this' from outer execution context
```

---

## 📊 Complete Execution Context Structure

```javascript
ExecutionContext = {

  // 1. Variable Environment (var, functions, parameters)
  VariableEnvironment: {
    EnvironmentRecord: {
      // Variables and function declarations
    },
    OuterEnvironment: <reference or null>
  },

  // 2. Lexical Environment (let, const)
  LexicalEnvironment: {
    EnvironmentRecord: {
      // Variables declared with let/const
    },
    OuterEnvironment: <reference or null>
  },

  // 3. This Binding
  ThisBinding: <value of this>,

  // 4. Additional (in some engines)
  ScopeChain: [/* array of scope references */]
}
```

---

## 🚨 Common Questions

### Q1: Why can't I access let/const before declaration?

**A:** During the creation phase, `let` and `const` are hoisted but **not initialized**. They're in the Temporal Dead Zone (TDZ) until their declaration line is executed.

```javascript
// Creation Phase
ExecutionContext = {
  LexicalEnvironment: {
    myLet: <uninitialized> // ← In TDZ!
  }
}

// Execution Phase
console.log(myLet); // ReferenceError - accessing TDZ variable
let myLet = 1;      // TDZ ends here
```

### Q2: Why does function hoisting work differently than var hoisting?

**A:** Function declarations are completely hoisted (both name and body) during creation phase.

```javascript
// Creation Phase
ExecutionContext = {
  VariableEnvironment: {
    myFunc: <actual function object> // ← Fully available!
  }
}

// Can call before declaration
myFunc(); // Works!

function myFunc() {
  return 'Hello';
}
```

### Q3: What's the difference between scope and execution context?

**Scope:**
- **Static** - determined by where code is written
- Defines **visibility** of variables
- Created at **write time**

**Execution Context:**
- **Dynamic** - created when code runs
- Contains the **actual values** of variables
- Created at **runtime**

```javascript
function outer() {
  const x = 1; // Scope: outer function

  function inner() {
    console.log(x); // Scope: can see outer's x
  }

  inner(); // New execution context created
}
```

---

## 🎓 Summary

**Key Takeaways:**

1. **Execution Context = Environment where code runs**
   - Contains variables, functions, scope chain, and `this`

2. **Two Phases:**
   - Creation Phase: Memory allocation (hoisting happens here!)
   - Execution Phase: Code runs line by line

3. **Three Types:**
   - Global: Created when program starts
   - Function: Created for each function call
   - Eval: Created for eval() (avoid!)

4. **Call Stack:**
   - Manages execution contexts
   - LIFO: Last In, First Out
   - Stack overflow = too many contexts

5. **This Explains:**
   - ✅ Hoisting (creation phase memory allocation)
   - ✅ Closures (scope chain preservation)
   - ✅ "this" keyword (binding during creation)
   - ✅ TDZ (uninitialized variables in creation phase)

6. **Variable vs Lexical Environment:**
   - Variable: `var`, functions, parameters
   - Lexical: `let`, `const`

---

## 🚀 Interactive Visualization

Open `index.html` to see how execution contexts are created and managed on the call stack!

## 📚 Related Topics

- [Event Loop](../event-loop/README.md) - How async code executes
- [Hoisting](../hoisting/README.md) - What the creation phase does
- [Closures](../closures/README.md) - How scope chain works
- Scope Chain - Variable lookup mechanism
- "this" Keyword - Context binding rules

---

**Created**: 2025-10-20
**Purpose**: Deep dive into JavaScript's execution model
**Note**: This is the foundation that makes hoisting, closures, and "this" possible!
