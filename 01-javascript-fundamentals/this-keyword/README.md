# JavaScript "this" Keyword - Complete Guide

Understanding how JavaScript determines the value of `this` in different contexts and how to control it.

## 🎯 What is "this"?

**`this` is a special keyword that refers to the context object in which the current code is executing.**

Unlike variables (which use scope chain lookup), **`this` is determined by HOW a function is called, not where it's defined.**

```javascript
const user = {
  name: 'Alice',
  greet() {
    console.log(this.name); // 'this' refers to the object that called the method
  }
};

user.greet(); // "Alice" - 'this' is user
const greetFunc = user.greet;
greetFunc();  // undefined - 'this' is window/undefined
```

**Key Point:** The value of `this` is **dynamic** (determined at runtime), not **lexical** (determined at write time).

---

## 📊 Quick Reference Table

| Context | "this" Value | Example |
|---------|--------------|---------|
| **Global** (non-strict) | `window` (browser) / `global` (Node.js) | `console.log(this)` |
| **Global** (strict mode) | `undefined` | `'use strict'; console.log(this)` |
| **Regular Function Call** | `window` / `undefined` (strict) | `function f() { return this; }; f()` |
| **Method Call** | Object that owns the method | `obj.method()` → `this` = `obj` |
| **Constructor (new)** | New object being created | `new Person()` → `this` = new instance |
| **Arrow Function** | Inherited from outer scope | `() => this` → inherits parent's `this` |
| **call/apply** | First argument passed | `func.call(obj)` → `this` = `obj` |
| **bind** | Bound object (permanent) | `func.bind(obj)` → always `obj` |
| **Event Handler** | Element that received event | `button.onclick` → `this` = button |
| **Class Method** | Instance of the class | `instance.method()` → `this` = instance |

---

## 🎯 The Four Binding Rules

JavaScript has **4 rules** that determine the value of `this`. They have a specific **order of precedence**.

### 1. Default Binding (Lowest Precedence)

**When a function is called standalone (not as a method, constructor, or with call/apply/bind).**

```javascript
function showThis() {
  console.log(this);
}

showThis(); // window (non-strict) or undefined (strict mode)
```

**Non-Strict Mode:**
```javascript
function test() {
  console.log(this === window); // true (in browsers)
}

test();
```

**Strict Mode:**
```javascript
'use strict';

function test() {
  console.log(this === undefined); // true
}

test();
```

**Why?** When there's no other binding rule, JavaScript falls back to the default:
- Non-strict: `this` = global object
- Strict: `this` = `undefined`

---

### 2. Implicit Binding

**When a function is called as a method of an object.**

```javascript
const person = {
  name: 'Alice',
  greet() {
    console.log(this.name);
  }
};

person.greet(); // "Alice" - 'this' is person
```

**The object before the dot (`.`) becomes `this`:**

```javascript
const obj1 = {
  name: 'Object 1',
  obj2: {
    name: 'Object 2',
    greet() {
      console.log(this.name);
    }
  }
};

obj1.obj2.greet(); // "Object 2" - 'this' is obj2 (last object before the dot)
```

**Implicit Binding Loss (Common Pitfall!):**

```javascript
const person = {
  name: 'Alice',
  greet() {
    console.log(this.name);
  }
};

person.greet(); // "Alice" - implicit binding ✅

// Lost binding - assigning to variable
const greetFunc = person.greet;
greetFunc(); // undefined - default binding! ❌

// Lost binding - passing as callback
setTimeout(person.greet, 1000); // undefined - default binding! ❌
```

**Why does it lose binding?**
```javascript
// When you do this:
const greetFunc = person.greet;

// You're doing this:
const greetFunc = function() {
  console.log(this.name);
};

// Now when you call greetFunc(), there's no object before the dot!
greetFunc(); // No implicit binding, falls back to default binding
```

---

### 3. Explicit Binding (Higher Precedence)

**Using `call()`, `apply()`, or `bind()` to explicitly set `this`.**

#### call()

**Calls a function with a given `this` value and arguments provided individually.**

```javascript
function greet(greeting, punctuation) {
  console.log(greeting + ', ' + this.name + punctuation);
}

const person = { name: 'Alice' };

greet.call(person, 'Hello', '!'); // "Hello, Alice!"
//           ↑       ↑       ↑
//         'this'   arg1    arg2
```

#### apply()

**Same as `call()`, but arguments are passed as an array.**

```javascript
function greet(greeting, punctuation) {
  console.log(greeting + ', ' + this.name + punctuation);
}

const person = { name: 'Alice' };

greet.apply(person, ['Hello', '!']); // "Hello, Alice!"
//            ↑          ↑
//          'this'    arguments array
```

**When to use `call()` vs `apply()`:**
- `call()`: When you know arguments individually
- `apply()`: When you have arguments in an array

```javascript
const numbers = [5, 6, 2, 3, 7];

// apply is perfect for this
const max = Math.max.apply(null, numbers); // 7

// With spread operator (modern approach)
const max2 = Math.max(...numbers); // 7
```

#### bind()

**Creates a new function with `this` permanently bound to the specified value.**

```javascript
function greet() {
  console.log(this.name);
}

const person = { name: 'Alice' };

const boundGreet = greet.bind(person); // Returns new function

boundGreet(); // "Alice" - 'this' is always person
boundGreet(); // "Alice" - always!

// Even if you try to change it:
boundGreet.call({ name: 'Bob' }); // "Alice" - bind is permanent!
```

**bind() is useful for callbacks:**

```javascript
const person = {
  name: 'Alice',
  greet() {
    console.log(this.name);
  }
};

// ❌ Lost binding
setTimeout(person.greet, 1000); // undefined

// ✅ Fixed with bind
setTimeout(person.greet.bind(person), 1000); // "Alice"
```

**bind() with partial application:**

```javascript
function multiply(a, b) {
  return a * b;
}

const double = multiply.bind(null, 2); // Pre-fill first argument

console.log(double(5));  // 10 (2 * 5)
console.log(double(10)); // 20 (2 * 10)
```

---

### 4. new Binding (Highest Precedence)

**When a function is called with the `new` keyword (constructor).**

```javascript
function Person(name) {
  this.name = name;
  this.greet = function() {
    console.log('Hello, ' + this.name);
  };
}

const alice = new Person('Alice');
alice.greet(); // "Hello, Alice" - 'this' is the new instance
```

**What happens with `new`:**

```javascript
function Person(name) {
  // 1. A new empty object is created: {}
  // 2. 'this' is bound to that new object
  // 3. The new object is linked to Person.prototype

  this.name = name;

  // 4. The new object is returned (implicit return)
}

const alice = new Person('Alice');
// alice = { name: 'Alice' }
```

**Explicit return overrides new binding:**

```javascript
function Person(name) {
  this.name = name;

  // If you return an object, that's what 'new' returns
  return { custom: 'object' };
}

const alice = new Person('Alice');
console.log(alice); // { custom: 'object' } - not { name: 'Alice' }

// But if you return a primitive, it's ignored
function Person2(name) {
  this.name = name;
  return 'ignored';
}

const bob = new Person2('Bob');
console.log(bob); // { name: 'Bob' } - primitive return is ignored
```

---

## 🥇 Binding Precedence (Most Important!)

**When multiple rules apply, which one wins?**

**Precedence Order (Highest to Lowest):**
1. **new binding** (highest)
2. **Explicit binding** (call, apply, bind)
3. **Implicit binding** (method call)
4. **Default binding** (lowest)

### Examples:

**new vs implicit:**
```javascript
const obj = {
  value: 'obj value',
  getValue: function() {
    console.log(this.value);
  }
};

obj.getValue(); // "obj value" - implicit binding

const newObj = new obj.getValue(); // undefined - new binding wins!
// new creates a new empty object, so 'this' is {}, not obj
```

**Explicit vs implicit:**
```javascript
const obj1 = {
  name: 'Object 1',
  greet() {
    console.log(this.name);
  }
};

const obj2 = { name: 'Object 2' };

obj1.greet(); // "Object 1" - implicit binding

obj1.greet.call(obj2); // "Object 2" - explicit binding wins!
```

**bind vs call:**
```javascript
function greet() {
  console.log(this.name);
}

const obj1 = { name: 'Alice' };
const obj2 = { name: 'Bob' };

const boundGreet = greet.bind(obj1);

boundGreet();              // "Alice"
boundGreet.call(obj2);     // "Alice" - bind wins over call!
boundGreet.apply(obj2);    // "Alice" - bind wins over apply!
```

---

## 🏹 Arrow Functions and "this"

**Arrow functions DON'T have their own `this` - they inherit it from the enclosing lexical scope.**

This means arrow functions **ignore all the binding rules above!**

```javascript
const obj = {
  name: 'Alice',

  // Regular function - has its own 'this'
  regularGreet: function() {
    console.log(this.name);
  },

  // Arrow function - inherits 'this' from outer scope
  arrowGreet: () => {
    console.log(this.name);
  }
};

obj.regularGreet(); // "Alice" - implicit binding works
obj.arrowGreet();   // undefined - 'this' is inherited from global scope
```

**Why arrow functions?**

**Problem with regular functions in callbacks:**
```javascript
const person = {
  name: 'Alice',
  hobbies: ['reading', 'coding'],

  showHobbies() {
    this.hobbies.forEach(function(hobby) {
      console.log(this.name + ' likes ' + hobby);
      // ❌ 'this' is undefined! (default binding in callback)
    });
  }
};

person.showHobbies();
// undefined likes reading
// undefined likes coding
```

**Solution 1: Arrow function (inherits 'this'):**
```javascript
const person = {
  name: 'Alice',
  hobbies: ['reading', 'coding'],

  showHobbies() {
    this.hobbies.forEach((hobby) => {
      console.log(this.name + ' likes ' + hobby);
      // ✅ Arrow function inherits 'this' from showHobbies
    });
  }
};

person.showHobbies();
// Alice likes reading
// Alice likes coding
```

**Solution 2: Save 'this' to variable (old way):**
```javascript
const person = {
  name: 'Alice',
  hobbies: ['reading', 'coding'],

  showHobbies() {
    const self = this; // Save reference

    this.hobbies.forEach(function(hobby) {
      console.log(self.name + ' likes ' + hobby);
    });
  }
};
```

**Solution 3: bind() (old way):**
```javascript
const person = {
  name: 'Alice',
  hobbies: ['reading', 'coding'],

  showHobbies() {
    this.hobbies.forEach(function(hobby) {
      console.log(this.name + ' likes ' + hobby);
    }.bind(this)); // Bind 'this' to callback
  }
};
```

### Arrow Functions Can't Be Bound

```javascript
const obj = { name: 'Alice' };

const arrowFunc = () => {
  console.log(this.name);
};

// These all do NOTHING to arrow functions:
arrowFunc.call(obj);   // 'this' still from lexical scope
arrowFunc.apply(obj);  // 'this' still from lexical scope
arrowFunc.bind(obj)(); // 'this' still from lexical scope

// Arrow functions can't be used as constructors:
const instance = new arrowFunc(); // TypeError: arrowFunc is not a constructor
```

### Arrow Functions in Objects

```javascript
const obj = {
  name: 'Alice',

  // ❌ Arrow function as method - 'this' is global
  greet: () => {
    console.log(this.name); // undefined - 'this' from outer scope (global)
  },

  // ✅ Regular function as method
  greet2: function() {
    console.log(this.name); // "Alice" - implicit binding
  },

  // ✅ ES6 shorthand
  greet3() {
    console.log(this.name); // "Alice" - implicit binding
  }
};

obj.greet();  // undefined
obj.greet2(); // "Alice"
obj.greet3(); // "Alice"
```

**When to use arrow functions:**
- ✅ Callbacks where you want to preserve outer `this`
- ✅ Array methods (map, filter, forEach)
- ✅ Event handlers where you want outer `this`

**When NOT to use arrow functions:**
- ❌ Object methods (use regular functions)
- ❌ Prototype methods
- ❌ Constructors (arrow functions can't be used with `new`)
- ❌ When you need `this` to be dynamic

---

## 🌍 "this" in Different Contexts

### Global Context

```javascript
console.log(this); // window (browser) or global (Node.js)

function test() {
  console.log(this);
}

test(); // window (non-strict) or undefined (strict)
```

### Function Context

```javascript
// Non-strict mode
function showThis() {
  console.log(this === window); // true
}

showThis();

// Strict mode
'use strict';
function showThis() {
  console.log(this === undefined); // true
}

showThis();
```

### Method Context

```javascript
const calculator = {
  value: 0,
  add(n) {
    this.value += n;
    return this; // Method chaining
  },
  subtract(n) {
    this.value -= n;
    return this;
  },
  getValue() {
    return this.value;
  }
};

calculator.add(10).subtract(3).add(5);
console.log(calculator.getValue()); // 12
```

### Constructor Context

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;

  this.greet = function() {
    console.log(`Hi, I'm ${this.name}`);
  };
}

const alice = new Person('Alice', 25);
alice.greet(); // "Hi, I'm Alice"
```

### Class Context

```javascript
class Person {
  constructor(name) {
    this.name = name;
  }

  greet() {
    console.log(`Hello, I'm ${this.name}`);
  }

  // Arrow function as class field - preserves 'this'
  greetArrow = () => {
    console.log(`Hello, I'm ${this.name}`);
  }
}

const alice = new Person('Alice');

alice.greet(); // "Hello, I'm Alice"

// Lost binding with regular method
const greet = alice.greet;
greet(); // TypeError: Cannot read property 'name' of undefined

// Preserved with arrow function
const greetArrow = alice.greetArrow;
greetArrow(); // "Hello, I'm Alice" - arrow function preserves 'this'
```

### Event Handler Context

```javascript
const button = document.getElementById('myButton');

// Regular function - 'this' is the button element
button.addEventListener('click', function() {
  console.log(this); // <button id="myButton">
  this.textContent = 'Clicked!';
});

// Arrow function - 'this' is from outer scope
button.addEventListener('click', () => {
  console.log(this); // Window or outer context
  // this.textContent won't work!
});

// When you need both button reference AND outer 'this':
const app = {
  message: 'Button clicked!',

  init() {
    button.addEventListener('click', (event) => {
      console.log(this.message); // "Button clicked!" - outer 'this'
      console.log(event.currentTarget); // <button> - from event object
    });
  }
};
```

### Callback Context

```javascript
const obj = {
  name: 'Alice',

  delayedGreet() {
    // ❌ Regular function - loses 'this'
    setTimeout(function() {
      console.log(this.name); // undefined
    }, 1000);

    // ✅ Arrow function - preserves 'this'
    setTimeout(() => {
      console.log(this.name); // "Alice"
    }, 1000);
  }
};

obj.delayedGreet();
```

---

## 🚨 Common Pitfalls

### Pitfall 1: Lost Binding in Callbacks

```javascript
class Component {
  constructor() {
    this.count = 0;
  }

  increment() {
    this.count++;
  }

  setup() {
    // ❌ Lost binding
    button.addEventListener('click', this.increment);
    // When clicked, 'this' inside increment is the button, not Component!

    // ✅ Fix 1: bind
    button.addEventListener('click', this.increment.bind(this));

    // ✅ Fix 2: arrow function
    button.addEventListener('click', () => this.increment());

    // ✅ Fix 3: arrow function as class field
    // Define increment as arrow function in constructor or class field
  }
}
```

### Pitfall 2: Arrow Functions as Object Methods

```javascript
const counter = {
  count: 0,

  // ❌ Arrow function - 'this' is NOT the counter object
  increment: () => {
    this.count++; // 'this' is window/global!
  },

  // ✅ Regular function
  incrementCorrect() {
    this.count++;
  }
};

counter.increment();
console.log(counter.count); // 0 - didn't work!

counter.incrementCorrect();
console.log(counter.count); // 1 - worked!
```

### Pitfall 3: Nested Functions Lose 'this'

```javascript
const obj = {
  name: 'Alice',

  greet() {
    console.log(this.name); // "Alice" - 'this' is obj

    function inner() {
      console.log(this.name); // undefined - 'this' is window/undefined!
    }

    inner(); // Regular function call = default binding
  }
};

obj.greet();
```

**Fix 1: Arrow function:**
```javascript
const obj = {
  name: 'Alice',

  greet() {
    console.log(this.name); // "Alice"

    const inner = () => {
      console.log(this.name); // "Alice" - inherited from greet
    };

    inner();
  }
};
```

**Fix 2: Save 'this':**
```javascript
const obj = {
  name: 'Alice',

  greet() {
    const self = this;

    function inner() {
      console.log(self.name); // "Alice"
    }

    inner();
  }
};
```

### Pitfall 4: Extracting Methods

```javascript
const user = {
  name: 'Alice',
  greet() {
    console.log(this.name);
  }
};

user.greet(); // "Alice" - implicit binding ✅

const greet = user.greet;
greet(); // undefined - lost binding! ❌

// Fix: bind
const boundGreet = user.greet.bind(user);
boundGreet(); // "Alice" ✅
```

### Pitfall 5: 'this' in Array Methods

```javascript
const numbers = {
  values: [1, 2, 3, 4, 5],
  multiplier: 2,

  // ❌ Regular function callback
  multiplyWrong() {
    return this.values.map(function(n) {
      return n * this.multiplier; // 'this' is undefined!
    });
  },

  // ✅ Arrow function callback
  multiplyRight() {
    return this.values.map((n) => {
      return n * this.multiplier; // 'this' is numbers object
    });
  },

  // ✅ Use thisArg parameter
  multiplyWithThisArg() {
    return this.values.map(function(n) {
      return n * this.multiplier;
    }, this); // Pass 'this' as second argument
  }
};

console.log(numbers.multiplyWrong());  // [NaN, NaN, NaN, NaN, NaN]
console.log(numbers.multiplyRight());  // [2, 4, 6, 8, 10]
console.log(numbers.multiplyWithThisArg()); // [2, 4, 6, 8, 10]
```

---

## ✅ Best Practices

### 1. Use Arrow Functions for Callbacks

```javascript
// ✅ Good - arrow function preserves 'this'
class Timer {
  constructor() {
    this.seconds = 0;
    setInterval(() => {
      this.seconds++;
    }, 1000);
  }
}
```

### 2. Don't Use Arrow Functions as Methods

```javascript
// ❌ Bad
const obj = {
  value: 42,
  getValue: () => this.value // 'this' is NOT obj!
};

// ✅ Good
const obj = {
  value: 42,
  getValue() {
    return this.value; // 'this' is obj
  }
};
```

### 3. Bind Early, Use Often

```javascript
// ✅ Good - bind in constructor
class Component {
  constructor() {
    this.handleClick = this.handleClick.bind(this);
  }

  handleClick() {
    console.log(this); // Always the component instance
  }

  render() {
    return <button onClick={this.handleClick}>Click</button>;
  }
}
```

### 4. Use Class Fields with Arrow Functions (Modern)

```javascript
// ✅ Modern approach - arrow function as class field
class Component {
  handleClick = () => {
    console.log(this); // Always the component instance
  }

  render() {
    return <button onClick={this.handleClick}>Click</button>;
  }
}
```

### 5. Be Explicit with 'this'

```javascript
// ✅ Good - clear intent
function greet() {
  console.log(this.name);
}

const person = { name: 'Alice' };
greet.call(person); // Clear that we're setting 'this'
```

---

## 🎓 Summary

**Key Takeaways:**

1. **"this" is NOT lexical (scope-based) - it's determined by HOW a function is called**

2. **Four Binding Rules (precedence order):**
   - `new` binding (highest)
   - Explicit binding (call, apply, bind)
   - Implicit binding (method call)
   - Default binding (lowest)

3. **Arrow Functions:**
   - Don't have their own `this`
   - Inherit `this` from enclosing scope (lexically)
   - Can't be bound with call/apply/bind
   - Can't be used as constructors

4. **Common Patterns:**
   - Use arrow functions for callbacks to preserve `this`
   - Use regular functions for object methods
   - Use `bind()` for permanent binding
   - Use class field arrow functions in modern classes

5. **'this' vs Scope:**
   - Scope: Variable accessibility (static/lexical)
   - 'this': Context object (dynamic/runtime)
   - Completely different mechanisms!

6. **Remember:**
   - Regular function: `this` = how it's called
   - Arrow function: `this` = where it's defined
   - When in doubt, `console.log(this)`!

---

## 🚀 Interactive Visualization

Open `index.html` to see an interactive visualization showing how `this` changes based on different binding rules!

## 📚 Related Topics

- [Scope & Scope Chain](../scope/README.md) - How 'this' differs from scope
- [Execution Context](../execution-context/README.md) - How 'this' is determined
- [Arrow Functions](../arrow-functions/README.md) - Detailed arrow function behavior
- [Closures](../closures/README.md) - How functions capture scope (vs 'this')

---

**Created**: 2025-10-21
**Purpose**: Comprehensive guide to JavaScript "this" keyword
**Note**: Understanding 'this' is crucial for working with objects, classes, and callbacks!
