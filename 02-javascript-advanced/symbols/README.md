# Symbols

> Understanding JavaScript's unique primitive type for creating hidden object properties and implementing well-known behaviors

---

## 📋 Quick Reference

### Symbol Basics

| Feature | Syntax | Description |
|---------|--------|-------------|
| **Create Symbol** | `Symbol()` | Creates unique symbol |
| **With Description** | `Symbol('desc')` | Symbol with description (for debugging) |
| **Global Symbol** | `Symbol.for('key')` | Get/create global symbol |
| **Get Key** | `Symbol.keyFor(sym)` | Get key of global symbol |
| **As Property** | `obj[sym] = value` | Use symbol as object property key |

### Well-Known Symbols

| Symbol | Purpose | Used In |
|--------|---------|---------|
| **Symbol.iterator** | Define iterator | `for...of`, spread, destructuring |
| **Symbol.toStringTag** | Custom `toString()` | `Object.prototype.toString.call()` |
| **Symbol.hasInstance** | Custom `instanceof` | `instanceof` operator |
| **Symbol.toPrimitive** | Type conversion | Coercion to primitive |
| **Symbol.species** | Constructor for derived objects | Array methods |
| **Symbol.asyncIterator** | Async iterator | `for await...of` |
| **Symbol.match** | String matching | `String.prototype.match()` |
| **Symbol.replace** | String replacement | `String.prototype.replace()` |
| **Symbol.search** | String search | `String.prototype.search()` |
| **Symbol.split** | String splitting | `String.prototype.split()` |

---

## 🎯 What Are Symbols?

**Symbols are unique, immutable primitive values that can be used as object property keys.**

### Key Characteristics:

1. **Always unique** - Every symbol is different (even with same description)
2. **Immutable** - Cannot be changed after creation
3. **Hidden** - Not shown in `Object.keys()`, `for...in`, `JSON.stringify()`
4. **Primitive type** - Like string, number, boolean

### Creating Symbols:

```javascript
// Create unique symbol
const sym1 = Symbol();
const sym2 = Symbol();

console.log(sym1 === sym2); // false ⚠️ (always unique!)

// Symbol with description (for debugging only)
const id = Symbol('id');
console.log(id.toString()); // "Symbol(id)"
console.log(id.description); // "id"

// Description doesn't affect uniqueness
const sym3 = Symbol('id');
const sym4 = Symbol('id');
console.log(sym3 === sym4); // false ⚠️ (still unique!)
```

### Why Symbols?

```javascript
// Problem: Property name collisions
const user1 = {
  id: 123,
  name: 'Alice'
};

// Library adds 'id' property - COLLISION!
user1.id = 'lib-456'; // Overwrites our id!

// Solution: Use symbols
const ID = Symbol('id');
const user2 = {
  [ID]: 123,
  name: 'Alice'
};

// Library uses its own symbol - NO COLLISION!
const LIB_ID = Symbol('id');
user2[LIB_ID] = 'lib-456';

console.log(user2[ID]);     // 123 ✅
console.log(user2[LIB_ID]); // "lib-456" ✅
```

---

## 🔑 Symbols as Object Properties

### Using Symbols as Keys:

```javascript
const id = Symbol('id');
const user = {
  name: 'Alice',
  [id]: 123  // Computed property with symbol
};

console.log(user[id]); // 123
console.log(user.id);  // undefined (not the same!)

// Add symbol property later
const email = Symbol('email');
user[email] = 'alice@example.com';

console.log(user[email]); // "alice@example.com"
```

### Symbols Are Hidden:

```javascript
const secret = Symbol('secret');
const user = {
  name: 'Alice',
  age: 30,
  [secret]: 'hidden value'
};

// Symbol properties are hidden from normal iteration
console.log(Object.keys(user));        // ['name', 'age'] ⚠️
console.log(Object.values(user));      // ['Alice', 30] ⚠️
console.log(Object.entries(user));     // [['name', 'Alice'], ['age', 30]] ⚠️

// Not shown in for...in
for (const key in user) {
  console.log(key); // 'name', 'age' (no symbol!)
}

// Not serialized in JSON
console.log(JSON.stringify(user)); // {"name":"Alice","age":30}

// Can still access symbols!
console.log(Object.getOwnPropertySymbols(user)); // [Symbol(secret)]
console.log(Reflect.ownKeys(user));              // ['name', 'age', Symbol(secret)]
```

---

## 🌍 Global Symbol Registry

**Share symbols across different parts of code using the global registry:**

```javascript
// Symbol.for() - get or create global symbol
const id1 = Symbol.for('user.id');
const id2 = Symbol.for('user.id');

console.log(id1 === id2); // true ✅ (same global symbol!)

// Symbol.keyFor() - get key of global symbol
console.log(Symbol.keyFor(id1)); // "user.id"

// Regular symbols are NOT in registry
const local = Symbol('test');
console.log(Symbol.keyFor(local)); // undefined
```

### When to Use Global Symbols:

```javascript
// ✅ Good use case: Cross-module constants
// file1.js
export const USER_ID = Symbol.for('app.user.id');

// file2.js
import { USER_ID } from './file1.js';
const user = { [USER_ID]: 123 };

// file3.js
// Can access without import!
const USER_ID = Symbol.for('app.user.id');
console.log(user[USER_ID]); // 123

// ❌ Don't use for truly private data
// Global symbols can be accessed by anyone!
```

---

## ⚙️ Well-Known Symbols

**JavaScript uses special symbols to customize object behavior:**

### 1. Symbol.iterator - Custom Iteration

```javascript
// Make object iterable
const range = {
  start: 1,
  end: 5,

  [Symbol.iterator]() {
    let current = this.start;
    const end = this.end;

    return {
      next() {
        if (current < end) {
          return { value: current++, done: false };
        }
        return { done: true };
      }
    };
  }
};

// Now works with for...of!
for (const num of range) {
  console.log(num); // 1, 2, 3, 4
}

// And spread operator
console.log([...range]); // [1, 2, 3, 4]
```

### 2. Symbol.toStringTag - Custom Type String

```javascript
// Default behavior
console.log(Object.prototype.toString.call({}));    // "[object Object]"
console.log(Object.prototype.toString.call([]));    // "[object Array]"

// Custom type string
class User {
  [Symbol.toStringTag] = 'User';
}

const user = new User();
console.log(Object.prototype.toString.call(user)); // "[object User]"

// Useful for library detection
class MyArray extends Array {
  get [Symbol.toStringTag]() {
    return 'MyArray';
  }
}

const arr = new MyArray(1, 2, 3);
console.log(Object.prototype.toString.call(arr)); // "[object MyArray]"
```

### 3. Symbol.hasInstance - Custom instanceof

```javascript
class MyClass {
  static [Symbol.hasInstance](obj) {
    // Custom instanceof logic
    return obj.hasOwnProperty('special');
  }
}

const obj1 = { special: true };
const obj2 = { normal: true };

console.log(obj1 instanceof MyClass); // true ✅
console.log(obj2 instanceof MyClass); // false

// Real-world example: check for "array-like" objects
class ArrayLike {
  static [Symbol.hasInstance](obj) {
    return obj != null &&
           typeof obj.length === 'number' &&
           obj.length >= 0;
  }
}

console.log([1, 2, 3] instanceof ArrayLike);           // true
console.log({ length: 5 } instanceof ArrayLike);       // true
console.log('hello' instanceof ArrayLike);             // true (strings are array-like)
console.log({ foo: 'bar' } instanceof ArrayLike);      // false
```

### 4. Symbol.toPrimitive - Custom Type Conversion

```javascript
const obj = {
  value: 100,

  [Symbol.toPrimitive](hint) {
    // hint: "string", "number", or "default"

    if (hint === 'string') {
      return `$${this.value}`;
    }

    if (hint === 'number') {
      return this.value;
    }

    // Default (used in +obj, ==, etc.)
    return this.value;
  }
};

console.log(String(obj));    // "$100" (hint: "string")
console.log(Number(obj));    // 100 (hint: "number")
console.log(+obj);           // 100 (hint: "number")
console.log(`Price: ${obj}`); // "Price: $100" (hint: "string")
console.log(obj + 50);       // 150 (hint: "default")
```

### 5. Symbol.species - Constructor for Derived Objects

```javascript
class MyArray extends Array {
  // Default: returns MyArray constructor
  static get [Symbol.species]() {
    return Array; // Return regular Array instead
  }
}

const myArr = new MyArray(1, 2, 3);
const mapped = myArr.map(x => x * 2);

console.log(mapped instanceof MyArray); // false ⚠️
console.log(mapped instanceof Array);   // true ✅

// Without Symbol.species:
class MyArray2 extends Array {}

const myArr2 = new MyArray2(1, 2, 3);
const mapped2 = myArr2.map(x => x * 2);

console.log(mapped2 instanceof MyArray2); // true ✅
console.log(mapped2 instanceof Array);    // true ✅
```

### 6. Symbol.asyncIterator - Async Iteration

```javascript
const asyncRange = {
  start: 1,
  end: 5,

  [Symbol.asyncIterator]() {
    let current = this.start;
    const end = this.end;

    return {
      async next() {
        // Simulate async operation
        await new Promise(resolve => setTimeout(resolve, 100));

        if (current < end) {
          return { value: current++, done: false };
        }
        return { done: true };
      }
    };
  }
};

// Use with for-await-of
async function iterate() {
  for await (const num of asyncRange) {
    console.log(num); // 1, 2, 3, 4 (with delays)
  }
}

iterate();
```

### 7. Symbol.match/replace/search/split - String Methods

```javascript
class CustomMatcher {
  constructor(value) {
    this.value = value;
  }

  [Symbol.match](string) {
    const index = string.indexOf(this.value);
    return index !== -1 ? [this.value] : null;
  }

  [Symbol.replace](string, replacement) {
    return string.replace(this.value, replacement);
  }
}

const matcher = new CustomMatcher('hello');

console.log('hello world'.match(matcher));           // ['hello']
console.log('hello world'.replace(matcher, 'hi'));   // 'hi world'

// String methods check for these symbols!
const notRegex = {
  [Symbol.match]: null // Prevents being treated as regex
};

console.log('/test/'.startsWith(notRegex)); // Works! (no regex error)
```

---

## 💼 Practical Use Cases

### 1. Private Object Properties:

```javascript
// "Private" properties using symbols
const _password = Symbol('password');
const _token = Symbol('token');

class User {
  constructor(name, password) {
    this.name = name;
    this[_password] = password;
  }

  authenticate(password) {
    return this[_password] === password;
  }

  getInfo() {
    return { name: this.name }; // Password not exposed
  }
}

const user = new User('Alice', 'secret123');

console.log(user.name);        // "Alice"
console.log(user.password);    // undefined ✅
console.log(user[_password]);  // ReferenceError (symbol not accessible)

console.log(Object.keys(user)); // ['name'] (password hidden)
console.log(JSON.stringify(user)); // {"name":"Alice"}
```

### 2. Enum-Like Constants:

```javascript
// Before symbols: risk of value collisions
const STATUS = {
  PENDING: 'pending',
  APPROVED: 'approved',
  REJECTED: 'rejected'
};

// With symbols: guaranteed unique values
const STATUS = {
  PENDING: Symbol('pending'),
  APPROVED: Symbol('approved'),
  REJECTED: Symbol('rejected')
};

let orderStatus = STATUS.PENDING;

// Can't accidentally use wrong value
orderStatus = 'pending'; // ❌ Won't match (different type)
orderStatus = STATUS.PENDING; // ✅ Correct

// Can't forge status
const fakeStatus = Symbol('pending');
console.log(fakeStatus === STATUS.PENDING); // false ✅
```

### 3. Metadata Properties:

```javascript
// Library adds metadata without colliding with user properties
const LIBRARY_META = Symbol.for('library.metadata');

function enhanceObject(obj) {
  obj[LIBRARY_META] = {
    version: '1.0',
    timestamp: Date.now()
  };
  return obj;
}

const user = { name: 'Alice', age: 30 };
enhanceObject(user);

console.log(user); // { name: 'Alice', age: 30 } (metadata hidden)
console.log(user[LIBRARY_META]); // { version: '1.0', timestamp: ... }
```

### 4. Singleton Pattern:

```javascript
const INSTANCE = Symbol('instance');

class Singleton {
  static [INSTANCE] = null;

  constructor() {
    if (Singleton[INSTANCE]) {
      return Singleton[INSTANCE];
    }

    this.value = Math.random();
    Singleton[INSTANCE] = this;
  }
}

const s1 = new Singleton();
const s2 = new Singleton();

console.log(s1 === s2); // true ✅ (same instance)
console.log(s1.value === s2.value); // true
```

### 5. Observable Pattern:

```javascript
const OBSERVERS = Symbol('observers');

class Observable {
  constructor() {
    this[OBSERVERS] = [];
  }

  subscribe(callback) {
    this[OBSERVERS].push(callback);
  }

  notify(data) {
    this[OBSERVERS].forEach(callback => callback(data));
  }
}

const observable = new Observable();
observable.subscribe(data => console.log('Observer 1:', data));
observable.subscribe(data => console.log('Observer 2:', data));

observable.notify('Hello'); // Both observers receive "Hello"

// Observers list is hidden
console.log(Object.keys(observable)); // []
```

### 6. Protocol Implementation:

```javascript
// Define custom protocol
const SERIALIZABLE = Symbol.for('serializable');

class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  [SERIALIZABLE]() {
    return {
      type: 'User',
      data: { name: this.name, email: this.email }
    };
  }
}

// Generic serializer
function serialize(obj) {
  if (typeof obj[SERIALIZABLE] === 'function') {
    return JSON.stringify(obj[SERIALIZABLE]());
  }
  return JSON.stringify(obj);
}

const user = new User('Alice', 'alice@example.com');
console.log(serialize(user));
// {"type":"User","data":{"name":"Alice","email":"alice@..."}}
```

---

## ⚠️ Common Pitfalls

### 1. Symbols Are NOT Strings:

```javascript
const sym = Symbol('id');

// ❌ Can't use as string
console.log('Symbol: ' + sym); // TypeError!

// ✅ Convert explicitly
console.log('Symbol: ' + String(sym));     // "Symbol: Symbol(id)"
console.log('Symbol: ' + sym.toString());  // "Symbol: Symbol(id)"
console.log('Symbol: ' + sym.description); // "Symbol: id"
```

### 2. Symbols Are NOT Truly Private:

```javascript
const secret = Symbol('secret');
const obj = {
  [secret]: 'hidden'
};

// ❌ Not truly private - can still access!
const symbols = Object.getOwnPropertySymbols(obj);
console.log(obj[symbols[0]]); // "hidden"

// Also accessible via Reflect.ownKeys()
const keys = Reflect.ownKeys(obj);
console.log(obj[keys[0]]); // "hidden"

// Use closures or # private fields for true privacy
```

### 3. Symbol() !== Symbol.for():

```javascript
const sym1 = Symbol('key');
const sym2 = Symbol.for('key');

console.log(sym1 === sym2); // false ⚠️

// Symbol() creates unique symbol every time
const a = Symbol('test');
const b = Symbol('test');
console.log(a === b); // false

// Symbol.for() returns same symbol
const c = Symbol.for('test');
const d = Symbol.for('test');
console.log(c === d); // true ✅
```

### 4. Cannot Use new Symbol():

```javascript
// ❌ Symbols are primitives, not objects
const sym = new Symbol(); // TypeError!

// ✅ Call as function
const sym = Symbol();
```

### 5. Symbols Not Coerced to Strings:

```javascript
const sym = Symbol('id');

// ❌ Implicit coercion throws
const key = sym + '';        // TypeError!
const obj = { [sym + '']: 1 }; // TypeError!

// ✅ Explicit conversion works
const str = String(sym);     // "Symbol(id)"
const desc = sym.description; // "id"
```

### 6. JSON.stringify Ignores Symbols:

```javascript
const id = Symbol('id');
const obj = {
  name: 'Alice',
  [id]: 123
};

const json = JSON.stringify(obj);
console.log(json); // {"name":"Alice"} ⚠️ (symbol lost!)

// Need custom serialization if symbols are important
```

### 7. Well-Known Symbols Are Shared:

```javascript
// All objects share the same Symbol.iterator
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

console.log(arr1[Symbol.iterator] === arr2[Symbol.iterator]); // false ⚠️
// (different iterator functions, but same symbol key)

const key1 = Object.getOwnPropertySymbols(arr1)[0];
const key2 = Object.getOwnPropertySymbols(arr2)[0];
// These will be Symbol.iterator if arrays have it
```

---

## 💡 Best Practices

### 1. Use Descriptive Names:

```javascript
// ❌ Unclear
const s = Symbol();

// ✅ Clear purpose
const USER_ID = Symbol('user.id');
const INTERNAL_STATE = Symbol('internal.state');
```

### 2. Use Symbols for Internal Properties:

```javascript
// ✅ Good: internal state
const _state = Symbol('state');

class StateMachine {
  constructor() {
    this[_state] = 'idle';
  }

  // Public API
  getState() {
    return this[_state];
  }
}
```

### 3. Use Symbol.for() for Cross-Realm Sharing:

```javascript
// ✅ Share symbols across modules/realms
export const APP_ID = Symbol.for('app.id');

// Other files can get same symbol without import
const id = Symbol.for('app.id');
```

### 4. Document Well-Known Symbol Usage:

```javascript
/**
 * Custom collection that implements iteration protocol.
 * @implements {Iterable}
 */
class MyCollection {
  /**
   * Returns iterator for collection.
   * @returns {Iterator}
   */
  [Symbol.iterator]() {
    // ...
  }
}
```

### 5. Don't Rely on Symbols for Security:

```javascript
// ❌ Bad: thinking symbols provide security
const SECRET_KEY = Symbol('secret');
user[SECRET_KEY] = 'sensitive data';
// Still accessible via Object.getOwnPropertySymbols()!

// ✅ Good: use closures or WeakMap for true privacy
const privateData = new WeakMap();

class User {
  constructor(secret) {
    privateData.set(this, { secret });
  }

  getSecret() {
    return privateData.get(this).secret;
  }
}
```

### 6. Use Symbols for Protocols:

```javascript
// ✅ Good: define custom protocol
const DISPOSABLE = Symbol.for('disposable');

class Resource {
  [DISPOSABLE]() {
    // Cleanup logic
  }
}

// Generic cleanup function
function dispose(obj) {
  if (typeof obj[DISPOSABLE] === 'function') {
    obj[DISPOSABLE]();
  }
}
```

### 7. Cache Symbols in Constants:

```javascript
// ❌ Recreating symbols (different each time)
obj[Symbol('id')] = 1;
console.log(obj[Symbol('id')]); // undefined!

// ✅ Store in constant
const ID = Symbol('id');
obj[ID] = 1;
console.log(obj[ID]); // 1 ✅
```

---

## 📚 Summary

### Key Takeaways:

1. **What Are Symbols**:
   - Unique, immutable primitive values
   - Can be used as object property keys
   - Hidden from normal iteration
   - Not coerced to strings

2. **Creating Symbols**:
   - `Symbol()` - creates unique local symbol
   - `Symbol('desc')` - with description (debugging only)
   - `Symbol.for('key')` - global symbol registry
   - `Symbol.keyFor(sym)` - get key of global symbol

3. **As Object Properties**:
   - Use with bracket notation: `obj[sym]`
   - Hidden from Object.keys(), for...in, JSON.stringify()
   - Can be found with Object.getOwnPropertySymbols()

4. **Well-Known Symbols**:
   - Symbol.iterator - custom iteration
   - Symbol.toStringTag - custom type string
   - Symbol.hasInstance - custom instanceof
   - Symbol.toPrimitive - type conversion
   - Symbol.species - constructor for derived objects
   - Symbol.asyncIterator - async iteration
   - Symbol.match/replace/search/split - string methods

5. **Use Cases**:
   - "Private" object properties (not truly private!)
   - Enum-like constants (guaranteed unique)
   - Metadata properties (no collision)
   - Protocol implementation
   - Singleton pattern
   - Observable pattern

6. **Common Pitfalls**:
   - Symbols are not strings (can't concatenate)
   - Not truly private (use closures/WeakMap instead)
   - Symbol() !== Symbol.for()
   - Cannot use new Symbol()
   - JSON.stringify ignores symbols

7. **Best Practices**:
   - Use descriptive names
   - Use for internal properties
   - Use Symbol.for() for cross-realm sharing
   - Document well-known symbol usage
   - Don't rely on for security
   - Use for protocols
   - Cache in constants

---

## 🔗 Related Topics

- **[Iterators & Generators](../iterators/)** - Symbol.iterator enables iteration
- **[Variables & Data Types](../../01-javascript-fundamentals/variables/)** - Symbols are primitive type
- **[Prototypes & Inheritance](../../01-javascript-fundamentals/prototypes/)** - Well-known symbols customize behavior
- **[WeakMap & WeakSet](../weakmap/)** - True privacy alternative

---

**Next Topic:** [Proxy & Reflect](../proxy/) →
