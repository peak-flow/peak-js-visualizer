# Variables & Data Types

> Understanding how JavaScript stores and manipulates different types of data

---

## 📋 Quick Reference

| Data Type | Type | Example | Mutable? | typeof Result |
|-----------|------|---------|----------|---------------|
| **String** | Primitive | `"hello"`, `'world'`, `` `hi` `` | ❌ No | `"string"` |
| **Number** | Primitive | `42`, `3.14`, `NaN`, `Infinity` | ❌ No | `"number"` |
| **BigInt** | Primitive | `9007199254740991n` | ❌ No | `"bigint"` |
| **Boolean** | Primitive | `true`, `false` | ❌ No | `"boolean"` |
| **Undefined** | Primitive | `undefined` | ❌ No | `"undefined"` |
| **Null** | Primitive | `null` | ❌ No | `"object"` ⚠️ |
| **Symbol** | Primitive | `Symbol('id')` | ❌ No | `"symbol"` |
| **Object** | Reference | `{}`, `[]`, `function() {}` | ✅ Yes | `"object"` or `"function"` |

---

## 🎯 What Are Variables?

**Variables are named containers that store values in memory.**

JavaScript has three ways to declare variables:

```javascript
var name = 'Alice';    // Function-scoped (old way)
let age = 30;          // Block-scoped (modern)
const PI = 3.14159;    // Block-scoped, can't be reassigned (modern)
```

### Variable Declaration Rules:

```javascript
// ✅ Valid variable names
let userName = 'Alice';
let user_name = 'Alice';
let $price = 99.99;
let _internal = true;
let user2 = 'Bob';

// ❌ Invalid variable names
let 2users = 'invalid';     // Can't start with number
let user-name = 'invalid';  // Hyphens not allowed
let class = 'invalid';      // Reserved keyword
```

**Naming Conventions:**
- **camelCase** - for variables and functions: `firstName`, `getUserData()`
- **PascalCase** - for classes and constructors: `UserAccount`, `ShoppingCart`
- **SCREAMING_SNAKE_CASE** - for constants: `MAX_USERS`, `API_KEY`

---

## 🔢 Primitive Data Types

**Primitives are immutable (cannot be changed) and stored directly in the variable.**

### 1. String

Represents text data. JavaScript strings are **immutable** - operations create new strings.

```javascript
let greeting = "Hello";
let name = 'Alice';
let message = `${greeting}, ${name}!`; // Template literals

// Strings are immutable
let str = "hello";
str[0] = 'H';           // ❌ Doesn't work!
console.log(str);       // "hello" - unchanged

let newStr = str.toUpperCase(); // ✅ Creates new string
console.log(newStr);    // "HELLO"
console.log(str);       // "hello" - original unchanged
```

### 2. Number

Represents both integers and floating-point numbers. JavaScript uses **64-bit floating-point** (IEEE 754).

```javascript
let integer = 42;
let float = 3.14;
let negative = -10;
let scientific = 2.5e6;  // 2,500,000

// Special numeric values
let infinity = Infinity;
let negInfinity = -Infinity;
let notANumber = NaN;

// Number limitations
console.log(Number.MAX_SAFE_INTEGER);  // 9007199254740991
console.log(Number.MIN_SAFE_INTEGER);  // -9007199254740991

// Floating-point precision issues
console.log(0.1 + 0.2);                // 0.30000000000000004 ⚠️
console.log(0.1 + 0.2 === 0.3);        // false ⚠️
```

**NaN (Not-a-Number):**

```javascript
console.log(typeof NaN);        // "number" ⚠️ (confusing but true!)
console.log(NaN === NaN);       // false ⚠️ (NaN is not equal to itself!)

// Check for NaN
console.log(isNaN(NaN));        // true
console.log(Number.isNaN(NaN)); // true (preferred - more strict)

// NaN results from invalid math
console.log('hello' * 2);       // NaN
console.log(Math.sqrt(-1));     // NaN
console.log(parseInt('abc'));   // NaN
```

### 3. BigInt

Represents integers larger than `Number.MAX_SAFE_INTEGER`. Added in ES2020.

```javascript
// Numbers lose precision after ~9 quadrillion
const bigNumber = 9007199254740991;
console.log(bigNumber + 1);     // 9007199254740992
console.log(bigNumber + 2);     // 9007199254740992 ⚠️ (same!)

// BigInt can handle arbitrarily large integers
const bigInt1 = 9007199254740991n;  // Add 'n' suffix
const bigInt2 = BigInt('9007199254740991');

console.log(bigInt1 + 1n);      // 9007199254740992n
console.log(bigInt1 + 2n);      // 9007199254740993n ✅

// ❌ Can't mix BigInt with Number
console.log(10n + 5);           // TypeError!

// ✅ Must convert first
console.log(10n + BigInt(5));   // 15n
console.log(Number(10n) + 5);   // 15
```

### 4. Boolean

Represents logical values: `true` or `false`.

```javascript
let isLoggedIn = true;
let hasPermission = false;

// Boolean results from comparisons
console.log(5 > 3);             // true
console.log('a' === 'b');       // false

// Boolean() converts to boolean
console.log(Boolean(1));        // true
console.log(Boolean(0));        // false
console.log(Boolean('hello'));  // true
console.log(Boolean(''));       // false
```

### 5. Undefined

Represents a variable that has been declared but not assigned a value.

```javascript
let x;
console.log(x);                 // undefined
console.log(typeof x);          // "undefined"

// Undefined in different contexts
let obj = { name: 'Alice' };
console.log(obj.age);           // undefined (property doesn't exist)

function greet() {
  // No return statement
}
console.log(greet());           // undefined

function add(a, b) {
  return a + b;
}
console.log(add(5));            // NaN (b is undefined)
```

### 6. Null

Represents the **intentional absence** of a value. You must explicitly assign it.

```javascript
let user = null;                // Explicitly set to "no value"
console.log(user);              // null
console.log(typeof user);       // "object" ⚠️ (JavaScript bug!)
```

**Undefined vs Null:**

```javascript
// undefined - "hasn't been set yet"
let notSet;
console.log(notSet);            // undefined

// null - "intentionally empty"
let empty = null;
console.log(empty);             // null

// Checking for both
if (value == null) {            // == (loose equality)
  // Catches both undefined and null
}

if (value === null) {           // === (strict equality)
  // Only catches null
}

if (value === undefined) {
  // Only catches undefined
}
```

### 7. Symbol

Represents a unique, immutable identifier. Added in ES2015.

```javascript
// Each Symbol is unique
const id1 = Symbol('id');
const id2 = Symbol('id');
console.log(id1 === id2);       // false ⚠️

// Used for object properties (won't collide)
const ID = Symbol('id');
const user = {
  name: 'Alice',
  [ID]: 12345              // Unique property key
};

console.log(user[ID]);          // 12345
console.log(user['ID']);        // undefined

// Symbols are hidden from normal iteration
console.log(Object.keys(user)); // ['name'] - Symbol not shown
```

---

## 📦 Reference Data Types (Objects)

**Reference types are mutable and stored as references (pointers) to memory locations.**

### Object

The fundamental reference type. Arrays, functions, dates, etc. are all objects.

```javascript
// Object literal
const person = {
  name: 'Alice',
  age: 30,
  greet: function() {
    console.log('Hello!');
  }
};

// Array (special type of object)
const numbers = [1, 2, 3, 4, 5];
console.log(typeof numbers);    // "object"
console.log(Array.isArray(numbers)); // true

// Function (special type of object)
function add(a, b) {
  return a + b;
}
console.log(typeof add);        // "function"
```

---

## 🧠 Primitive vs Reference: Memory Model

### Primitives: Pass by Value

**Primitives are copied when assigned or passed to functions.**

```javascript
let a = 5;
let b = a;      // b gets a COPY of a's value

b = 10;         // Changing b doesn't affect a

console.log(a); // 5  ← unchanged
console.log(b); // 10
```

**Memory Visualization:**

```
Stack Memory:
┌──────┬──────┐
│  a   │   5  │  ← Original value
├──────┼──────┤
│  b   │  10  │  ← Separate copy
└──────┴──────┘
```

### References: Pass by Reference

**Objects are NOT copied - variables store references (pointers) to the object in memory.**

```javascript
let obj1 = { name: 'Alice' };
let obj2 = obj1;  // obj2 gets a REFERENCE to obj1 (not a copy!)

obj2.name = 'Bob'; // Modifying obj2 affects obj1!

console.log(obj1.name); // "Bob" ⚠️
console.log(obj2.name); // "Bob"
console.log(obj1 === obj2); // true (same reference)
```

**Memory Visualization:**

```
Stack Memory:        Heap Memory:
┌──────┬──────┐     ┌─────────────────┐
│ obj1 │ ref1 │────>│ { name: "Bob" } │
├──────┼──────┤     └─────────────────┘
│ obj2 │ ref1 │────>       ↑
└──────┴──────┘            │
                (same object!)
```

### Function Arguments

```javascript
// Primitives - passed by value (copied)
function changePrimitive(x) {
  x = 10;  // Only changes local copy
}

let num = 5;
changePrimitive(num);
console.log(num);   // 5 ← unchanged

// Objects - passed by reference
function changeObject(obj) {
  obj.name = 'Bob';  // Modifies the original object!
}

let person = { name: 'Alice' };
changeObject(person);
console.log(person.name); // "Bob" ⚠️

// BUT reassigning the parameter doesn't affect original
function reassignObject(obj) {
  obj = { name: 'Charlie' }; // Creates new object, local only
}

let user = { name: 'Alice' };
reassignObject(user);
console.log(user.name); // "Alice" ← unchanged
```

---

## 🔄 Type Coercion

**JavaScript automatically converts types in certain situations (implicit coercion).**

### String Coercion

```javascript
console.log('5' + 3);       // "53" (number → string)
console.log('5' + true);    // "5true"
console.log('5' + null);    // "5null"
console.log('5' + undefined); // "5undefined"

// Template literals always coerce to string
console.log(`Result: ${5 + 3}`); // "Result: 8"
```

### Number Coercion

```javascript
console.log('5' - 3);       // 2 (string → number)
console.log('5' * 2);       // 10
console.log('5' / 2);       // 2.5
console.log('5' - 'abc');   // NaN

console.log(true + 1);      // 2 (true → 1)
console.log(false + 1);     // 1 (false → 0)
console.log(null + 1);      // 1 (null → 0)
console.log(undefined + 1); // NaN
```

### Boolean Coercion

```javascript
// Explicit conversion
console.log(Boolean(1));        // true
console.log(Boolean(0));        // false
console.log(Boolean('hello'));  // true
console.log(Boolean(''));       // false

// Implicit conversion (if statements, logical operators)
if ('hello') {  // Coerced to true
  console.log('Truthy!');
}

if (0) {        // Coerced to false
  console.log('Never runs');
}
```

### Equality Coercion

```javascript
// == (loose equality) - performs type coercion
console.log(5 == '5');      // true ⚠️
console.log(true == 1);     // true ⚠️
console.log(null == undefined); // true ⚠️

// === (strict equality) - no coercion
console.log(5 === '5');     // false ✅
console.log(true === 1);    // false ✅
console.log(null === undefined); // false ✅
```

---

## ✅ Truthy & Falsy Values

**In boolean contexts, values are coerced to `true` (truthy) or `false` (falsy).**

### The 8 Falsy Values:

```javascript
// Only these 8 values are falsy:
Boolean(false)      // false
Boolean(0)          // false
Boolean(-0)         // false
Boolean(0n)         // false (BigInt zero)
Boolean('')         // false (empty string)
Boolean(null)       // false
Boolean(undefined)  // false
Boolean(NaN)        // false

// EVERYTHING ELSE is truthy!
Boolean('hello')    // true
Boolean('0')        // true ⚠️ (non-empty string)
Boolean(' ')        // true ⚠️ (whitespace)
Boolean([])         // true ⚠️ (empty array)
Boolean({})         // true ⚠️ (empty object)
Boolean(function() {}) // true
Boolean(-1)         // true
Boolean(Infinity)   // true
```

### Common Truthy/Falsy Pitfalls:

```javascript
// Empty array/object are truthy!
if ([]) {
  console.log('Runs!'); // ✅ Always runs
}

if ({}) {
  console.log('Runs!'); // ✅ Always runs
}

// String '0' is truthy!
if ('0') {
  console.log('Runs!'); // ✅ Always runs
}

// Check array length instead
if (arr.length > 0) {
  console.log('Has items');
}

// Check object keys instead
if (Object.keys(obj).length > 0) {
  console.log('Has properties');
}
```

---

## 🛠️ Type Checking

### typeof Operator

```javascript
// Primitives
console.log(typeof 'hello');    // "string"
console.log(typeof 42);         // "number"
console.log(typeof 42n);        // "bigint"
console.log(typeof true);       // "boolean"
console.log(typeof undefined);  // "undefined"
console.log(typeof Symbol());   // "symbol"

// Objects
console.log(typeof null);       // "object" ⚠️ (JavaScript bug!)
console.log(typeof {});         // "object"
console.log(typeof []);         // "object" ⚠️ (not "array"!)
console.log(typeof function() {}); // "function"
```

### Better Type Checking:

```javascript
// Check for null
value === null

// Check for array
Array.isArray(value)

// Check for object (not array or null)
typeof value === 'object' && value !== null && !Array.isArray(value)

// Check for function
typeof value === 'function'

// Check for number (not NaN)
typeof value === 'number' && !Number.isNaN(value)

// General object type
Object.prototype.toString.call(value) // "[object Type]"
```

**Examples:**

```javascript
function getType(value) {
  // Handle null explicitly
  if (value === null) return 'null';

  // Handle arrays
  if (Array.isArray(value)) return 'array';

  // Handle primitives and functions
  return typeof value;
}

console.log(getType(null));         // "null"
console.log(getType([]));           // "array"
console.log(getType({}));           // "object"
console.log(getType(function() {})); // "function"
```

---

## 🔄 Type Conversion

### Explicit Conversion (You Control):

```javascript
// To String
String(123)             // "123"
String(true)            // "true"
(123).toString()        // "123"
'' + 123                // "123" (using coercion)

// To Number
Number('123')           // 123
Number('123abc')        // NaN
parseInt('123px')       // 123 ✅ (stops at non-digit)
parseFloat('3.14')      // 3.14
+'123'                  // 123 (unary plus)

// To Boolean
Boolean(1)              // true
Boolean(0)              // false
!!1                     // true (double NOT)
!!0                     // false
```

### parseInt and parseFloat:

```javascript
// parseInt - extracts integer from start of string
parseInt('123')         // 123
parseInt('123.45')      // 123 (stops at decimal)
parseInt('123px')       // 123 ✅
parseInt('px123')       // NaN ⚠️ (doesn't start with number)

// Always use radix (base) parameter!
parseInt('10', 10)      // 10 (decimal)
parseInt('10', 2)       // 2 (binary)
parseInt('10', 16)      // 16 (hexadecimal)

// parseFloat - extracts decimal from start of string
parseFloat('3.14')      // 3.14
parseFloat('3.14px')    // 3.14 ✅
parseFloat('.5')        // 0.5
parseFloat('5.')        // 5
```

---

## ⚠️ Common Pitfalls

### 1. typeof null Returns "object"

```javascript
console.log(typeof null); // "object" ⚠️

// ❌ Wrong way to check for object
if (typeof value === 'object') {
  // This includes null!
}

// ✅ Correct way
if (typeof value === 'object' && value !== null) {
  // Now it's actually an object
}
```

### 2. NaN is Not Equal to Itself

```javascript
console.log(NaN === NaN); // false ⚠️

// ❌ Can't check with ===
if (value === NaN) {
  // Never true!
}

// ✅ Use Number.isNaN()
if (Number.isNaN(value)) {
  console.log('It\'s NaN!');
}
```

### 3. Empty Arrays/Objects are Truthy

```javascript
if ([]) {
  console.log('Runs!'); // ✅ Always runs
}

// ✅ Check length or keys
if (arr.length > 0) {
  console.log('Has items');
}

if (Object.keys(obj).length > 0) {
  console.log('Has properties');
}
```

### 4. String '0' is Truthy

```javascript
if ('0') {
  console.log('Runs!'); // ✅ Always runs
}

// ✅ Convert to number first
if (Number('0')) {
  console.log('Never runs'); // Correctly evaluates to false
}
```

### 5. Floating-Point Precision

```javascript
console.log(0.1 + 0.2);         // 0.30000000000000004 ⚠️
console.log(0.1 + 0.2 === 0.3); // false ⚠️

// ✅ Use epsilon comparison
function areEqual(a, b) {
  return Math.abs(a - b) < Number.EPSILON;
}

console.log(areEqual(0.1 + 0.2, 0.3)); // true ✅

// ✅ Or round to fixed decimal places
console.log((0.1 + 0.2).toFixed(2)); // "0.30"
```

### 6. Object Reference Comparisons

```javascript
console.log({} === {});         // false ⚠️
console.log([] === []);         // false ⚠️

// Objects are compared by reference, not content
const obj1 = { name: 'Alice' };
const obj2 = { name: 'Alice' };
console.log(obj1 === obj2);     // false ⚠️

// Same reference
const obj3 = obj1;
console.log(obj1 === obj3);     // true ✅
```

### 7. Accidental Global Variables

```javascript
function test() {
  x = 10; // ❌ No var/let/const - creates global!
}

test();
console.log(x); // 10 ⚠️ (global variable!)

// ✅ Always use var/let/const
function test() {
  let x = 10; // ✅ Local variable
}
```

---

## 💡 Best Practices

### 1. Use const by Default, let When Needed

```javascript
// ✅ Use const for values that won't be reassigned
const PI = 3.14159;
const users = ['Alice', 'Bob'];

// ✅ Use let for values that will change
let counter = 0;
for (let i = 0; i < 10; i++) {
  counter++;
}

// ❌ Avoid var (function-scoped, hoisted weirdly)
var x = 10; // Old style
```

### 2. Use Strict Equality (===)

```javascript
// ❌ Avoid loose equality
if (value == '5') { }

// ✅ Use strict equality
if (value === 5) { }
```

### 3. Be Explicit with Type Conversions

```javascript
// ❌ Implicit coercion is confusing
const result = '5' - 3;

// ✅ Explicit conversion is clear
const result = Number('5') - 3;
```

### 4. Check Types Before Operations

```javascript
// ❌ Assume type
function add(a, b) {
  return a + b; // What if a or b are strings?
}

// ✅ Validate types
function add(a, b) {
  if (typeof a !== 'number' || typeof b !== 'number') {
    throw new TypeError('Both arguments must be numbers');
  }
  return a + b;
}
```

### 5. Use Descriptive Variable Names

```javascript
// ❌ Unclear
let d = new Date();
let x = users.filter(u => u.age > 18);

// ✅ Clear
let currentDate = new Date();
let adultUsers = users.filter(user => user.age > 18);
```

### 6. Initialize Variables

```javascript
// ❌ Uninitialized
let count;
count++; // NaN ⚠️

// ✅ Initialize
let count = 0;
count++; // 1
```

### 7. Handle Null and Undefined

```javascript
// ❌ Assume property exists
console.log(user.address.city); // TypeError if address is undefined

// ✅ Check with optional chaining
console.log(user?.address?.city);

// ✅ Provide default value
const city = user?.address?.city ?? 'Unknown';
```

---

## 📚 Summary

### Key Takeaways:

1. **7 Primitive Types** (immutable, pass by value):
   - String, Number, BigInt, Boolean, Undefined, Null, Symbol

2. **Reference Types** (mutable, pass by reference):
   - Object, Array, Function, etc.

3. **Memory Model**:
   - Primitives: copied when assigned
   - Objects: reference (pointer) is copied, not the object

4. **Type Coercion**:
   - Implicit: JavaScript converts types automatically (often confusing)
   - Explicit: Use `String()`, `Number()`, `Boolean()` for clarity

5. **Truthy/Falsy**:
   - 8 falsy values: `false`, `0`, `-0`, `0n`, `''`, `null`, `undefined`, `NaN`
   - Everything else is truthy (including `[]`, `{}`, `'0'`)

6. **Type Checking**:
   - Use `typeof` for primitives
   - Use `Array.isArray()` for arrays
   - Check `value === null` for null explicitly

7. **Best Practices**:
   - Use `const` by default, `let` when needed
   - Use strict equality (`===`)
   - Be explicit with type conversions
   - Validate types before operations

---

## 🔗 Related Topics

- **[Hoisting](../hoisting/)** - How variable declarations are hoisted
- **[Scope & Scope Chain](../scope/)** - Where variables are accessible
- **[Execution Context](../execution-context/)** - How JavaScript manages variables in memory
- **[Prototypes & Inheritance](../prototypes/)** - How objects inherit properties
- **[Arrow Functions](../arrow-functions/)** - Modern function syntax

---

**Next Topic:** [Operators & Expressions](../operators/) →
