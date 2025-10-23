# JavaScript Hoisting - Complete Guide

An interactive visualization explaining how JavaScript hoisting works for different types of declarations.

## 🎯 What is Hoisting?

**Hoisting** is JavaScript's behavior of moving declarations to the top of their scope during the **compilation phase** (before code execution). However, different types of declarations are hoisted differently!

## 📊 Quick Reference Table

| Declaration Type | Hoisted? | Initialized? | Initial Value | Accessible Before Declaration? | TDZ? |
|-----------------|----------|--------------|---------------|--------------------------------|------|
| `var` | ✅ Yes | ✅ Yes | `undefined` | ✅ Yes (returns `undefined`) | ❌ No |
| `let` | ✅ Yes | ❌ No | uninitialized | ❌ No (ReferenceError) | ✅ Yes |
| `const` | ✅ Yes | ❌ No | uninitialized | ❌ No (ReferenceError) | ✅ Yes |
| Function Declaration | ✅ Yes | ✅ Yes | Function itself | ✅ Yes (fully usable) | ❌ No |
| Arrow Function (`const`) | ✅ Yes | ❌ No | uninitialized | ❌ No (ReferenceError) | ✅ Yes |
| Function Expression (`var`) | ✅ Yes | ✅ Yes | `undefined` | ❌ No (TypeError) | ❌ No |
| Function Expression (`let/const`) | ✅ Yes | ❌ No | uninitialized | ❌ No (ReferenceError) | ✅ Yes |
| Class Declaration | ✅ Yes | ❌ No | uninitialized | ❌ No (ReferenceError) | ✅ Yes |

---

## 🔍 Detailed Explanations

### 1. `var` Declaration

```javascript
console.log(myVar); // undefined (not an error!)
var myVar = 'Hello';
console.log(myVar); // 'Hello'
```

**What happens:**

**Compilation Phase (Hoisting):**
```javascript
var myVar = undefined; // Declaration + Initialization to undefined
```

**Execution Phase:**
```javascript
console.log(myVar); // undefined
myVar = 'Hello';    // Assignment
console.log(myVar); // 'Hello'
```

**Key Points:**
- ✅ **Hoisted**: Yes, moved to top of scope
- ✅ **Initialized**: Yes, set to `undefined` automatically
- ✅ **Accessible Before Declaration**: Returns `undefined` (no error)
- ❌ **No TDZ**: Can be accessed anytime

---

### 2. `let` Declaration

```javascript
console.log(myLet); // ReferenceError: Cannot access 'myLet' before initialization
let myLet = 'Hello';
console.log(myLet); // 'Hello'
```

**What happens:**

**Compilation Phase (Hoisting):**
```javascript
// myLet exists but is NOT initialized (in TDZ)
let myLet; // Declaration only, no initialization
```

**Execution Phase:**
```javascript
// TDZ starts here
console.log(myLet); // ❌ ReferenceError! Still in TDZ
// TDZ ends here when we reach the declaration
myLet = 'Hello';    // Initialization + Assignment
console.log(myLet); // 'Hello'
```

**Key Points:**
- ✅ **Hoisted**: Yes, but in "uninitialized" state
- ❌ **Not Initialized**: No automatic value
- ❌ **Not Accessible Before Declaration**: ReferenceError
- ✅ **Has TDZ**: Temporal Dead Zone from scope start to declaration

**TDZ (Temporal Dead Zone)**: The period between entering scope and the actual declaration line where the variable exists but cannot be accessed.

---

### 3. `const` Declaration

```javascript
console.log(myConst); // ReferenceError: Cannot access 'myConst' before initialization
const myConst = 'Hello';
console.log(myConst); // 'Hello'
```

**What happens:**

**Compilation Phase (Hoisting):**
```javascript
// myConst exists but is NOT initialized (in TDZ)
const myConst; // Declaration only, no initialization
```

**Execution Phase:**
```javascript
// TDZ starts here
console.log(myConst); // ❌ ReferenceError! Still in TDZ
// TDZ ends here when we reach the declaration
myConst = 'Hello';     // Initialization (must happen here, can't reassign later)
console.log(myConst);  // 'Hello'
```

**Key Points:**
- ✅ **Hoisted**: Yes, but in "uninitialized" state
- ❌ **Not Initialized**: No automatic value
- ❌ **Not Accessible Before Declaration**: ReferenceError
- ✅ **Has TDZ**: Same as `let`
- 🔒 **Must Initialize on Declaration**: `const x;` is invalid
- 🔒 **Cannot Reassign**: Immutable binding (not immutable value!)

---

### 4. Function Declaration

```javascript
sayHello(); // "Hello!" - Works perfectly!

function sayHello() {
  console.log('Hello!');
}

sayHello(); // "Hello!"
```

**What happens:**

**Compilation Phase (Hoisting):**
```javascript
// Entire function is hoisted and fully initialized!
function sayHello() {
  console.log('Hello!');
}
```

**Execution Phase:**
```javascript
sayHello(); // ✅ Works! Function is already available
```

**Key Points:**
- ✅ **Hoisted**: Yes, completely
- ✅ **Initialized**: Yes, with the entire function
- ✅ **Accessible Before Declaration**: Fully usable
- ❌ **No TDZ**: Available immediately
- 🎯 **Full Hoisting**: Both declaration AND definition are hoisted

---

### 5. Arrow Function (with `const`)

```javascript
sayHello(); // ReferenceError: Cannot access 'sayHello' before initialization

const sayHello = () => {
  console.log('Hello!');
};

sayHello(); // "Hello!"
```

**What happens:**

**Compilation Phase (Hoisting):**
```javascript
// Only the 'const sayHello' binding is hoisted (uninitialized)
const sayHello; // In TDZ, no function assigned yet
```

**Execution Phase:**
```javascript
// TDZ starts here
sayHello(); // ❌ ReferenceError! Still in TDZ
// TDZ ends here
const sayHello = () => { console.log('Hello!'); }; // Function assigned
sayHello(); // ✅ Works now
```

**Key Points:**
- ✅ **Hoisted**: Yes, but the `const` binding, not the function
- ❌ **Not Initialized**: In TDZ
- ❌ **Not Accessible Before Declaration**: ReferenceError
- ✅ **Has TDZ**: Same as regular `const`
- 🎯 **Function is the value**: Arrow function is assigned like any other value

---

### 6. Function Expression (with `var`)

```javascript
sayHello(); // TypeError: sayHello is not a function

var sayHello = function() {
  console.log('Hello!');
};

sayHello(); // "Hello!"
```

**What happens:**

**Compilation Phase (Hoisting):**
```javascript
var sayHello = undefined; // Only variable hoisted, initialized to undefined
```

**Execution Phase:**
```javascript
sayHello(); // ❌ TypeError! sayHello is undefined, not a function
var sayHello = function() { console.log('Hello!'); }; // Function assigned
sayHello(); // ✅ Works now
```

**Key Points:**
- ✅ **Hoisted**: Yes, but only the `var` binding
- ✅ **Initialized**: Yes, to `undefined`
- ❌ **Not Callable Before Assignment**: TypeError (not ReferenceError!)
- ❌ **No TDZ**: Variable exists but holds `undefined`
- 🎯 **Different Error**: `undefined is not a function` (TypeError)

---

### 7. Function Expression (with `let` or `const`)

```javascript
sayHello(); // ReferenceError: Cannot access 'sayHello' before initialization

let sayHello = function() {
  console.log('Hello!');
};

sayHello(); // "Hello!"
```

**What happens:**

**Compilation Phase (Hoisting):**
```javascript
let sayHello; // In TDZ, uninitialized
```

**Execution Phase:**
```javascript
// TDZ starts here
sayHello(); // ❌ ReferenceError! Still in TDZ
// TDZ ends here
let sayHello = function() { console.log('Hello!'); }; // Function assigned
sayHello(); // ✅ Works now
```

**Key Points:**
- ✅ **Hoisted**: Yes, but the `let`/`const` binding only
- ❌ **Not Initialized**: In TDZ
- ❌ **Not Accessible Before Declaration**: ReferenceError
- ✅ **Has TDZ**: Same as regular `let`/`const`
- 🎯 **Different from var version**: ReferenceError instead of TypeError

---

### 8. Method Functions (Object Methods)

```javascript
const obj = {
  sayHello: function() {
    console.log('Hello!');
  },

  // or ES6 shorthand
  sayBye() {
    console.log('Bye!');
  },

  // or arrow function
  sayHi: () => {
    console.log('Hi!');
  }
};
```

**What happens:**

These are **NOT hoisted** because they're properties of an object. The object itself follows hoisting rules based on how it's declared:

```javascript
// With var
console.log(obj); // undefined
var obj = { sayHello() {} };

// With let/const
console.log(obj); // ReferenceError
const obj = { sayHello() {} };
```

**Key Points:**
- ❌ **Not Hoisted Separately**: Only the containing variable is hoisted
- 🎯 **Follow Container Rules**: Behavior depends on `var`, `let`, or `const`
- 📦 **Part of Object**: Created when object is created

---

## 🧠 Memory Model Explanation

### During Compilation Phase:

JavaScript engine scans code and allocates memory for declarations:

```javascript
// Your code:
console.log(a);
var a = 5;
let b = 10;
function foo() {}
const bar = () => {};

// Memory allocation during compilation:
/*
Memory Space Created:
┌─────────────────────────────────┐
│ a: undefined (var)              │ ✅ Initialized
│ b: <uninitialized> (let)        │ ❌ In TDZ
│ foo: function foo() {} (hoisted)│ ✅ Fully available
│ bar: <uninitialized> (const)    │ ❌ In TDZ
└─────────────────────────────────┘
*/
```

### During Execution Phase:

Code runs line by line, assignments happen:

```javascript
console.log(a); // undefined (already initialized)
a = 5;          // Assignment happens now

console.log(b); // ReferenceError (still in TDZ)
b = 10;         // TDZ ends, initialization + assignment

foo();          // Works! Already hoisted

bar();          // ReferenceError (still in TDZ)
bar = () => {}; // TDZ ends, function assigned
```

---

## 🎯 Common Pitfalls & Best Practices

### ❌ Pitfall 1: Assuming `let`/`const` aren't hoisted

```javascript
// They ARE hoisted, just not initialized
let x = 'outer';

function test() {
  console.log(x); // ReferenceError, not 'outer'!
  let x = 'inner'; // This x is hoisted but in TDZ
}
```

### ❌ Pitfall 2: Using function expressions with `var`

```javascript
// Bad - hard to debug
if (true) {
  var myFunc = function() {}; // Hoisted to function scope
}

// Good - block scoped
if (true) {
  const myFunc = () => {}; // Block scoped
}
```

### ✅ Best Practice 1: Always declare at the top

```javascript
// Good - clear intent
function myFunction() {
  const a = 1;
  const b = 2;
  let result;

  // ... rest of code
}
```

### ✅ Best Practice 2: Use `const` by default

```javascript
// Good - prevents accidental reassignment
const user = { name: 'John' };
const calculateTotal = (items) => { /* ... */ };

// Only use let when you need to reassign
let counter = 0;
counter++;
```

### ✅ Best Practice 3: Avoid `var` entirely

```javascript
// Bad - function scoped, hoisted to undefined
var x = 1;

// Good - block scoped, TDZ protection
const x = 1;
```

---

## 🔄 Scope Differences

### `var` - Function Scope

```javascript
function test() {
  if (true) {
    var x = 1; // Function scoped
  }
  console.log(x); // 1 - accessible!
}
```

### `let`/`const` - Block Scope

```javascript
function test() {
  if (true) {
    let x = 1; // Block scoped
  }
  console.log(x); // ReferenceError - not accessible!
}
```

---

## 🎓 Summary Cheat Sheet

**To remember forever:**

1. **ALL declarations are hoisted** (moved to top of scope during compilation)

2. **Initialization is different:**
   - `var`: Initialized to `undefined` ✅
   - `let`/`const`: Uninitialized (TDZ) ❌
   - `function`: Fully initialized ✅

3. **Errors you'll see:**
   - `var` before assignment: `undefined` (no error)
   - `let`/`const` before assignment: `ReferenceError: Cannot access before initialization`
   - Calling `var` function before assignment: `TypeError: not a function`
   - Function declaration before declaration: No error! ✅

4. **TDZ (Temporal Dead Zone):**
   - Only affects `let`, `const`, and `class`
   - Period from scope start to declaration line
   - Accessing variable in TDZ = `ReferenceError`

5. **Function hoisting:**
   - Declaration: Fully hoisted ✅
   - Expression: Only variable hoisted, not function ❌
   - Arrow: Follows `const`/`let`/`var` rules ❌

---

## 🚀 Interactive Visualization

Open `index.html` to see an interactive step-by-step visualization of how hoisting works in different scenarios!

## 📚 Related Topics

- [Event Loop](../event-loop/README.md) - How JavaScript executes async code
- Execution Context - How scope is created
- Closures - How functions remember their scope

---

**Created**: 2025-10-20
**Purpose**: Comprehensive guide to JavaScript hoisting behavior
