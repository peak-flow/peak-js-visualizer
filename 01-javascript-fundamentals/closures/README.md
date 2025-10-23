# JavaScript Closures - Complete Guide

An interactive guide explaining how JavaScript closures work, why they exist, and how to use them effectively.

## 🎯 What is a Closure?

**A closure is a function that has access to variables from its outer (enclosing) scope, even after the outer function has returned.**

Simple definition: **A closure gives you access to an outer function's scope from an inner function.**

```javascript
function outer() {
  const message = 'Hello'; // outer scope variable

  function inner() {
    console.log(message); // ✅ Can access outer's variable
  }

  return inner;
}

const myFunc = outer(); // outer() has finished executing
myFunc(); // "Hello" - but inner() still has access to 'message'!
```

**Why is this special?** Normally, when a function finishes executing, its variables are garbage collected. But closures keep those variables alive!

---

## 🧠 How Closures Work

### The Three Scopes Every Function Has Access To:

1. **Its own scope** - Variables defined inside the function
2. **Outer function's scope** - Variables in the parent function
3. **Global scope** - Variables in the global context

```javascript
const globalVar = 'global';

function outer() {
  const outerVar = 'outer';

  function middle() {
    const middleVar = 'middle';

    function inner() {
      const innerVar = 'inner';

      console.log(innerVar);   // ✅ Own scope
      console.log(middleVar);  // ✅ Outer scope (middle)
      console.log(outerVar);   // ✅ Outer scope (outer)
      console.log(globalVar);  // ✅ Global scope
    }

    return inner;
  }

  return middle;
}

const myFunc = outer()(); // Call outer, then middle
myFunc(); // inner, middle, outer, global
```

---

## 📦 Lexical Scope (Static Scope)

**Lexical scope** means that a function's scope is determined by where it's **written** in the code, not where it's **called** from.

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
myFunc(); // "Outer Bob" - uses lexical scope (where it was written)
```

**Key Point:** The inner function "remembers" the environment where it was **created**, not where it's **executed**.

---

## 🔍 When Are Closures Created?

**Closures are created automatically whenever you define a function inside another function.**

### Example 1: Return a Function

```javascript
function makeGreeter(greeting) {
  // greeting is in outer scope

  return function(name) {
    console.log(`${greeting}, ${name}!`);
  };
}

const sayHello = makeGreeter('Hello');
const sayHi = makeGreeter('Hi');

sayHello('Alice'); // "Hello, Alice!"
sayHi('Bob');      // "Hi, Bob!"

// Each function has its own closure with different 'greeting' values!
```

### Example 2: Event Handlers

```javascript
function setupButton(buttonId, message) {
  const button = document.getElementById(buttonId);

  button.addEventListener('click', function() {
    alert(message); // Closure! Remembers 'message'
  });
}

setupButton('btn1', 'Button 1 clicked');
setupButton('btn2', 'Button 2 clicked');

// Each button's handler has a closure over its own 'message'
```

### Example 3: Callbacks

```javascript
function fetchUserData(userId) {
  const requestTime = Date.now();

  setTimeout(function() {
    console.log(`User ${userId} loaded in ${Date.now() - requestTime}ms`);
    // Closure over userId and requestTime
  }, 1000);
}

fetchUserData(123); // User 123 loaded in 1001ms
```

---

## 💡 Common Use Cases

### 1. Private Variables (Data Encapsulation)

```javascript
function createCounter() {
  let count = 0; // Private variable - cannot be accessed directly

  return {
    increment() {
      count++;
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
console.log(counter.decrement()); // 1
console.log(counter.getCount());  // 1

// Cannot access count directly:
console.log(counter.count); // undefined
// count is truly private!
```

### 2. Factory Functions

```javascript
function createPerson(name, age) {
  // Private variables
  let _name = name;
  let _age = age;

  return {
    // Public methods with closures
    getName() {
      return _name;
    },
    getAge() {
      return _age;
    },
    haveBirthday() {
      _age++;
      console.log(`Happy birthday! ${_name} is now ${_age}`);
    }
  };
}

const alice = createPerson('Alice', 25);
const bob = createPerson('Bob', 30);

alice.haveBirthday(); // Happy birthday! Alice is now 26
bob.haveBirthday();   // Happy birthday! Bob is now 31

// Each person has their own closure with separate variables
```

### 3. Function Factories

```javascript
function multiplier(factor) {
  return function(number) {
    return number * factor;
  };
}

const double = multiplier(2);
const triple = multiplier(3);
const quadruple = multiplier(4);

console.log(double(5));     // 10
console.log(triple(5));     // 15
console.log(quadruple(5));  // 20

// Each function has a closure over its own 'factor'
```

### 4. Partial Application / Currying

```javascript
function add(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}

const add5 = add(5);
const add5And10 = add5(10);

console.log(add5And10(3));  // 18
console.log(add(1)(2)(3));  // 6

// More practical example:
function createUrl(protocol, domain) {
  return function(path) {
    return `${protocol}://${domain}${path}`;
  };
}

const createHttpsUrl = createUrl('https', 'example.com');
console.log(createHttpsUrl('/api/users'));     // https://example.com/api/users
console.log(createHttpsUrl('/api/products'));  // https://example.com/api/products
```

### 5. Memoization (Caching)

```javascript
function memoize(fn) {
  const cache = {}; // Closure over cache

  return function(...args) {
    const key = JSON.stringify(args);

    if (key in cache) {
      console.log('Returning cached result');
      return cache[key];
    }

    console.log('Computing result');
    const result = fn(...args);
    cache[key] = result;
    return result;
  };
}

function expensiveCalculation(n) {
  // Simulate expensive operation
  let sum = 0;
  for (let i = 0; i < n; i++) {
    sum += i;
  }
  return sum;
}

const memoizedCalc = memoize(expensiveCalculation);

console.log(memoizedCalc(1000000)); // Computing result -> 499999500000
console.log(memoizedCalc(1000000)); // Returning cached result -> 499999500000
```

### 6. Module Pattern

```javascript
const ShoppingCart = (function() {
  // Private variables
  let items = [];
  let total = 0;

  // Private function
  function calculateTotal() {
    total = items.reduce((sum, item) => sum + item.price, 0);
  }

  // Public API
  return {
    addItem(item) {
      items.push(item);
      calculateTotal();
    },
    removeItem(itemId) {
      items = items.filter(item => item.id !== itemId);
      calculateTotal();
    },
    getTotal() {
      return total;
    },
    getItems() {
      return [...items]; // Return copy to protect original
    }
  };
})();

ShoppingCart.addItem({ id: 1, name: 'Book', price: 10 });
ShoppingCart.addItem({ id: 2, name: 'Pen', price: 2 });
console.log(ShoppingCart.getTotal()); // 12

// Cannot access private variables:
console.log(ShoppingCart.items); // undefined
console.log(ShoppingCart.calculateTotal); // undefined
```

---

## 🚨 Common Pitfalls

### Pitfall 1: Closures in Loops (Classic Problem)

```javascript
// ❌ WRONG - All functions share same 'i'
function createFunctions() {
  const functions = [];

  for (var i = 0; i < 3; i++) {
    functions.push(function() {
      console.log(i);
    });
  }

  return functions;
}

const funcs = createFunctions();
funcs[0](); // 3 (not 0!)
funcs[1](); // 3 (not 1!)
funcs[2](); // 3 (not 2!)

// Why? All functions share the same 'i' from the outer scope
// When they execute, i is already 3
```

**Solution 1: Use `let` (Block Scope)**

```javascript
// ✅ CORRECT - Each iteration has its own 'i'
function createFunctions() {
  const functions = [];

  for (let i = 0; i < 3; i++) { // Use 'let' instead of 'var'
    functions.push(function() {
      console.log(i);
    });
  }

  return functions;
}

const funcs = createFunctions();
funcs[0](); // 0 ✅
funcs[1](); // 1 ✅
funcs[2](); // 2 ✅
```

**Solution 2: IIFE (Immediately Invoked Function Expression)**

```javascript
// ✅ CORRECT - Create new scope for each iteration
function createFunctions() {
  const functions = [];

  for (var i = 0; i < 3; i++) {
    (function(j) { // IIFE creates new scope
      functions.push(function() {
        console.log(j);
      });
    })(i); // Pass 'i' as argument
  }

  return functions;
}

const funcs = createFunctions();
funcs[0](); // 0 ✅
funcs[1](); // 1 ✅
funcs[2](); // 2 ✅
```

### Pitfall 2: Memory Leaks

```javascript
// ❌ POTENTIAL MEMORY LEAK
function createHeavyClosures() {
  const hugeArray = new Array(1000000).fill('data');

  return function() {
    console.log('Function executed');
    // Even if we don't use hugeArray, it's kept in memory!
  };
}

const func = createHeavyClosures();
// hugeArray stays in memory as long as func exists

// ✅ SOLUTION - Don't capture unnecessary variables
function createLightClosures() {
  const hugeArray = new Array(1000000).fill('data');
  const important = hugeArray[0]; // Only keep what you need

  return function() {
    console.log(important);
    // Only 'important' is captured, hugeArray can be GC'd
  };
}
```

### Pitfall 3: Modifying Variables by Reference

```javascript
function createCounter() {
  const state = { count: 0 }; // Object is passed by reference

  return {
    increment() {
      state.count++;
    },
    getState() {
      return state; // Returns reference to original object!
    }
  };
}

const counter = createCounter();
counter.increment();
console.log(counter.getState()); // { count: 1 }

// ❌ PROBLEM - Can modify internal state!
const state = counter.getState();
state.count = 999;
console.log(counter.getState()); // { count: 999 } - oops!

// ✅ SOLUTION - Return a copy
function createSafeCounter() {
  const state = { count: 0 };

  return {
    increment() {
      state.count++;
    },
    getState() {
      return { ...state }; // Return a copy
    }
  };
}
```

---

## 🎯 Closure vs Scope

### Scope

**Scope** determines where variables are accessible.

```javascript
function outer() {
  const x = 1;

  function inner() {
    console.log(x); // 'x' is in scope here
  }

  inner(); // inner() can access 'x' because of scope
}

outer();
```

### Closure

**Closure** allows a function to access its scope even after the outer function has returned.

```javascript
function outer() {
  const x = 1;

  function inner() {
    console.log(x); // 'x' is accessible via closure
  }

  return inner;
}

const myFunc = outer(); // outer() has returned and finished
myFunc(); // 1 - but 'x' is still accessible via closure!
```

**Key Difference:** Scope is about access during execution. Closure is about retaining access after execution completes.

---

## 🧪 Testing Your Understanding

### Quiz 1: What will this print?

```javascript
function makeCounter() {
  let count = 0;

  return function() {
    return ++count;
  };
}

const counter1 = makeCounter();
const counter2 = makeCounter();

console.log(counter1()); // ?
console.log(counter1()); // ?
console.log(counter2()); // ?
```

<details>
<summary>Answer</summary>

```
1
2
1
```

Each call to `makeCounter()` creates a new closure with its own `count` variable.
- `counter1` has its own `count` starting at 0
- `counter2` has a separate `count` starting at 0
</details>

### Quiz 2: What will this print?

```javascript
function outer() {
  let x = 1;

  function inner() {
    console.log(x);
    x++;
  }

  return inner;
}

const func = outer();
func(); // ?
func(); // ?
func(); // ?
```

<details>
<summary>Answer</summary>

```
1
2
3
```

The closure retains access to `x`, and modifications persist between calls.
</details>

### Quiz 3: What will this print?

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i);
  }, 100);
}
```

<details>
<summary>Answer</summary>

```
3
3
3
```

All setTimeout callbacks share the same `i` (var is function-scoped). By the time they execute, the loop has finished and `i` is 3.

Fix with `let`:
```javascript
for (let i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i);
  }, 100);
}
// Prints: 0, 1, 2
```
</details>

---

## ✅ Best Practices

### 1. Use Closures for Data Privacy

```javascript
// Good - Private implementation
function createBankAccount(initialBalance) {
  let balance = initialBalance;

  return {
    deposit(amount) {
      if (amount > 0) {
        balance += amount;
        return balance;
      }
    },
    withdraw(amount) {
      if (amount > 0 && amount <= balance) {
        balance -= amount;
        return balance;
      }
    },
    getBalance() {
      return balance;
    }
  };
}

const account = createBankAccount(1000);
account.deposit(500);   // 1500
account.withdraw(200);  // 1300
// Cannot directly access or modify balance
```

### 2. Be Mindful of Memory

```javascript
// ❌ Bad - Captures large object unnecessarily
function processData(largeDataSet) {
  return function(id) {
    return largeDataSet.find(item => item.id === id);
  };
}

// ✅ Good - Only capture what's needed
function processData(largeDataSet) {
  const index = new Map(largeDataSet.map(item => [item.id, item]));

  return function(id) {
    return index.get(id);
  };
}
```

### 3. Document Closure Dependencies

```javascript
/**
 * Creates a rate limiter function
 * @param {number} maxCalls - Maximum calls allowed
 * @param {number} timeWindow - Time window in ms
 * @returns {Function} Rate-limited function
 *
 * Closure variables:
 * - calls: Array tracking call timestamps
 */
function createRateLimiter(maxCalls, timeWindow) {
  const calls = []; // Closure variable

  return function() {
    const now = Date.now();

    // Remove old calls outside time window
    while (calls.length && calls[0] < now - timeWindow) {
      calls.shift();
    }

    if (calls.length < maxCalls) {
      calls.push(now);
      return true;
    }

    return false;
  };
}
```

---

## 🎓 Summary

**Remember:**

1. **A closure is created when a function is defined inside another function** and has access to the outer function's variables

2. **Closures remember their lexical scope** - where they were written, not where they're called

3. **Common uses:**
   - Private variables
   - Factory functions
   - Callbacks and event handlers
   - Function composition
   - Module pattern

4. **Watch out for:**
   - Loop variable sharing (use `let` instead of `var`)
   - Memory leaks from unnecessary closures
   - Modifying objects by reference

5. **Every function in JavaScript forms a closure** - it's not something special you do, it just happens automatically

---

## 🚀 Interactive Visualization

Open `index.html` to see an interactive visualization of how closures work!

## 📚 Related Topics

- [Hoisting](../hoisting/README.md) - How declarations are processed
- [Event Loop](../event-loop/README.md) - How async code executes
- Scope Chain - How JavaScript looks up variables
- Execution Context - The environment where code runs

---

**Created**: 2025-10-20
**Purpose**: Comprehensive guide to JavaScript closures
