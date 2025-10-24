# JavaScript Higher-Order Functions - Complete Guide

Understanding functions that operate on other functions - the foundation of functional programming in JavaScript.

## 🎯 What is a Higher-Order Function?

**A higher-order function is a function that:**
1. **Takes one or more functions as arguments**, OR
2. **Returns a function as its result**

Functions in JavaScript are "first-class citizens" - they can be treated like any other value.

```javascript
// Example 1: Takes a function as argument
function repeat(n, action) {
  for (let i = 0; i < n; i++) {
    action(i);
  }
}

repeat(3, console.log);
// Output: 0, 1, 2

// Example 2: Returns a function
function multiplier(factor) {
  return function(number) {
    return number * factor;
  };
}

const double = multiplier(2);
console.log(double(5)); // 10
```

**Key Concept:** Higher-order functions enable code reuse, composition, and abstraction.

---

## 📊 Quick Reference Table

| Type | What It Does | Example |
|------|--------------|---------|
| **Takes function** | Accepts function as parameter | `array.map(fn)` |
| **Returns function** | Creates and returns new function | `multiplier(2)` |
| **Both** | Takes and returns functions | `compose(f, g)` |
| **Transformation** | Transforms data | `map`, `filter` |
| **Aggregation** | Combines values | `reduce` |
| **Predicate** | Tests condition | `some`, `every`, `find` |
| **Composition** | Combines functions | `compose`, `pipe` |
| **Partial** | Pre-fills arguments | `bind`, custom partial |

---

## 🎨 Functions as First-Class Citizens

**In JavaScript, functions are values - they can be:**

### 1. Assigned to Variables

```javascript
const greet = function(name) {
  return `Hello, ${name}!`;
};

console.log(greet('Alice')); // "Hello, Alice!"
```

### 2. Stored in Data Structures

```javascript
const operations = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b,
  multiply: (a, b) => a * b,
  divide: (a, b) => a / b
};

console.log(operations.add(5, 3));      // 8
console.log(operations.multiply(5, 3)); // 15

// Array of functions
const transforms = [
  x => x * 2,
  x => x + 10,
  x => x - 5
];

let value = 5;
transforms.forEach(fn => {
  value = fn(value);
});
console.log(value); // 15 (5 * 2 = 10, 10 + 10 = 20, 20 - 5 = 15)
```

### 3. Passed as Arguments

```javascript
function executeOperation(a, b, operation) {
  return operation(a, b);
}

console.log(executeOperation(10, 5, (x, y) => x + y)); // 15
console.log(executeOperation(10, 5, (x, y) => x - y)); // 5
console.log(executeOperation(10, 5, (x, y) => x * y)); // 50
```

### 4. Returned from Functions

```javascript
function createGreeter(greeting) {
  return function(name) {
    return `${greeting}, ${name}!`;
  };
}

const sayHello = createGreeter('Hello');
const sayHi = createGreeter('Hi');

console.log(sayHello('Alice')); // "Hello, Alice!"
console.log(sayHi('Bob'));      // "Hi, Bob!"
```

---

## 🔧 Built-In Array Higher-Order Functions

### map() - Transform Each Element

**Creates a new array by transforming each element.**

```javascript
const numbers = [1, 2, 3, 4, 5];

// Double each number
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// Square each number
const squared = numbers.map(num => num ** 2);
console.log(squared); // [1, 4, 9, 16, 25]

// Extract property from objects
const users = [
  { name: 'Alice', age: 25 },
  { name: 'Bob', age: 30 },
  { name: 'Charlie', age: 35 }
];

const names = users.map(user => user.name);
console.log(names); // ['Alice', 'Bob', 'Charlie']

// Transform to different structure
const userCards = users.map(user => ({
  title: user.name,
  subtitle: `${user.age} years old`
}));
```

### filter() - Select Elements

**Creates a new array with elements that pass the test.**

```javascript
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Get even numbers
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4, 6, 8, 10]

// Get numbers greater than 5
const greaterThan5 = numbers.filter(num => num > 5);
console.log(greaterThan5); // [6, 7, 8, 9, 10]

// Filter objects
const users = [
  { name: 'Alice', age: 25, active: true },
  { name: 'Bob', age: 30, active: false },
  { name: 'Charlie', age: 35, active: true }
];

const activeUsers = users.filter(user => user.active);
console.log(activeUsers); // Alice and Charlie

const adults = users.filter(user => user.age >= 30);
console.log(adults); // Bob and Charlie
```

### reduce() - Combine Elements

**Reduces array to a single value by applying a function.**

```javascript
const numbers = [1, 2, 3, 4, 5];

// Sum all numbers
const sum = numbers.reduce((accumulator, current) => {
  return accumulator + current;
}, 0);
console.log(sum); // 15

// Product of all numbers
const product = numbers.reduce((acc, curr) => acc * curr, 1);
console.log(product); // 120

// Find maximum
const max = numbers.reduce((max, curr) => curr > max ? curr : max);
console.log(max); // 5

// Count occurrences
const fruits = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple'];
const count = fruits.reduce((acc, fruit) => {
  acc[fruit] = (acc[fruit] || 0) + 1;
  return acc;
}, {});
console.log(count); // { apple: 3, banana: 2, orange: 1 }

// Group by property
const users = [
  { name: 'Alice', role: 'admin' },
  { name: 'Bob', role: 'user' },
  { name: 'Charlie', role: 'admin' }
];

const grouped = users.reduce((acc, user) => {
  if (!acc[user.role]) {
    acc[user.role] = [];
  }
  acc[user.role].push(user);
  return acc;
}, {});
console.log(grouped);
// { admin: [Alice, Charlie], user: [Bob] }
```

### forEach() - Iterate Over Elements

**Executes a function for each element (no return value).**

```javascript
const numbers = [1, 2, 3, 4, 5];

numbers.forEach((num, index) => {
  console.log(`Index ${index}: ${num}`);
});

// With side effects
let sum = 0;
numbers.forEach(num => {
  sum += num;
});
console.log(sum); // 15
```

### find() - Find First Match

**Returns the first element that matches the condition.**

```javascript
const users = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 3, name: 'Charlie' }
];

const user = users.find(u => u.id === 2);
console.log(user); // { id: 2, name: 'Bob' }

const notFound = users.find(u => u.id === 99);
console.log(notFound); // undefined
```

### findIndex() - Find First Match Index

**Returns the index of the first element that matches.**

```javascript
const numbers = [5, 12, 8, 130, 44];

const index = numbers.findIndex(num => num > 10);
console.log(index); // 1 (12 is at index 1)
```

### some() - Test if Any Match

**Returns true if at least one element passes the test.**

```javascript
const numbers = [1, 2, 3, 4, 5];

const hasEven = numbers.some(num => num % 2 === 0);
console.log(hasEven); // true

const hasNegative = numbers.some(num => num < 0);
console.log(hasNegative); // false
```

### every() - Test if All Match

**Returns true if all elements pass the test.**

```javascript
const numbers = [2, 4, 6, 8, 10];

const allEven = numbers.every(num => num % 2 === 0);
console.log(allEven); // true

const allPositive = numbers.every(num => num > 0);
console.log(allPositive); // true

const allGreaterThan5 = numbers.every(num => num > 5);
console.log(allGreaterThan5); // false
```

### sort() - Sort Elements

**Sorts array in place using a comparison function.**

```javascript
const numbers = [3, 1, 4, 1, 5, 9, 2, 6];

// Ascending
numbers.sort((a, b) => a - b);
console.log(numbers); // [1, 1, 2, 3, 4, 5, 6, 9]

// Descending
numbers.sort((a, b) => b - a);
console.log(numbers); // [9, 6, 5, 4, 3, 2, 1, 1]

// Sort objects
const users = [
  { name: 'Charlie', age: 35 },
  { name: 'Alice', age: 25 },
  { name: 'Bob', age: 30 }
];

users.sort((a, b) => a.age - b.age);
console.log(users); // Sorted by age: Alice, Bob, Charlie
```

---

## 🎨 Creating Custom Higher-Order Functions

### Example 1: Custom forEach

```javascript
function forEach(array, callback) {
  for (let i = 0; i < array.length; i++) {
    callback(array[i], i, array);
  }
}

forEach([1, 2, 3], (num, index) => {
  console.log(`${index}: ${num}`);
});
```

### Example 2: Custom map

```javascript
function map(array, transform) {
  const result = [];

  for (let i = 0; i < array.length; i++) {
    result.push(transform(array[i], i, array));
  }

  return result;
}

const doubled = map([1, 2, 3], num => num * 2);
console.log(doubled); // [2, 4, 6]
```

### Example 3: Custom filter

```javascript
function filter(array, predicate) {
  const result = [];

  for (let i = 0; i < array.length; i++) {
    if (predicate(array[i], i, array)) {
      result.push(array[i]);
    }
  }

  return result;
}

const evens = filter([1, 2, 3, 4, 5], num => num % 2 === 0);
console.log(evens); // [2, 4]
```

### Example 4: Custom reduce

```javascript
function reduce(array, reducer, initialValue) {
  let accumulator = initialValue;

  for (let i = 0; i < array.length; i++) {
    accumulator = reducer(accumulator, array[i], i, array);
  }

  return accumulator;
}

const sum = reduce([1, 2, 3, 4, 5], (acc, num) => acc + num, 0);
console.log(sum); // 15
```

### Example 5: pipe() - Function Pipeline

```javascript
function pipe(...functions) {
  return function(value) {
    return functions.reduce((acc, fn) => fn(acc), value);
  };
}

const addOne = x => x + 1;
const double = x => x * 2;
const square = x => x ** 2;

const transform = pipe(addOne, double, square);

console.log(transform(2)); // ((2 + 1) * 2)^2 = 36
```

### Example 6: compose() - Function Composition

```javascript
function compose(...functions) {
  return function(value) {
    return functions.reduceRight((acc, fn) => fn(acc), value);
  };
}

const addOne = x => x + 1;
const double = x => x * 2;
const square = x => x ** 2;

const transform = compose(square, double, addOne);

console.log(transform(2)); // (2 + 1) * 2 then squared = 36
```

---

## 🔗 Function Composition

**Combining simple functions to build complex operations.**

### Basic Composition

```javascript
const add = x => y => x + y;
const multiply = x => y => x * y;

const add5 = add(5);
const double = multiply(2);

// Manual composition
const add5ThenDouble = x => double(add5(x));

console.log(add5ThenDouble(10)); // (10 + 5) * 2 = 30
```

### Real-World Example: Data Processing

```javascript
// Individual transformations
const removeSpaces = str => str.replace(/\s/g, '');
const toLowerCase = str => str.toLowerCase();
const capitalizeFirst = str => str.charAt(0).toUpperCase() + str.slice(1);

// Compose them
const processName = pipe(
  removeSpaces,
  toLowerCase,
  capitalizeFirst
);

console.log(processName('  john DOE  ')); // "Johndoe"

// With arrays
const users = [
  { name: '  alice  ', age: 25 },
  { name: 'BOB', age: 30 },
  { name: '  Charlie  ', age: 35 }
];

const cleanUsers = users.map(user => ({
  ...user,
  name: processName(user.name)
}));

console.log(cleanUsers);
// [{ name: 'Alice', age: 25 }, ...]
```

---

## 🎯 Currying

**Transforming a function with multiple arguments into a sequence of functions with single arguments.**

### Manual Currying

```javascript
// Regular function
function add(a, b, c) {
  return a + b + c;
}

// Curried version
function addCurried(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}

console.log(add(1, 2, 3));           // 6
console.log(addCurried(1)(2)(3));    // 6

// Partial application
const add5 = addCurried(5);
const add5And10 = add5(10);

console.log(add5And10(3)); // 18
```

### Currying with Arrow Functions

```javascript
const add = a => b => c => a + b + c;

console.log(add(1)(2)(3)); // 6

const add10 = add(10);
console.log(add10(5)(3)); // 18
```

### Generic Curry Function

```javascript
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    } else {
      return function(...moreArgs) {
        return curried.apply(this, args.concat(moreArgs));
      };
    }
  };
}

// Usage
function sum(a, b, c) {
  return a + b + c;
}

const curriedSum = curry(sum);

console.log(curriedSum(1)(2)(3));     // 6
console.log(curriedSum(1, 2)(3));     // 6
console.log(curriedSum(1)(2, 3));     // 6
console.log(curriedSum(1, 2, 3));     // 6
```

### Practical Currying Example

```javascript
const log = level => message => timestamp => {
  console.log(`[${timestamp}] [${level}] ${message}`);
};

const info = log('INFO');
const error = log('ERROR');

const now = new Date().toISOString();

info('Application started')(now);
error('Connection failed')(now);

// With partial application
const logNow = level => message => log(level)(message)(new Date().toISOString());

const infoNow = logNow('INFO');
const errorNow = logNow('ERROR');

infoNow('User logged in');
errorNow('Database error');
```

---

## 🎨 Partial Application

**Pre-filling some arguments of a function.**

### Using bind()

```javascript
function greet(greeting, name) {
  return `${greeting}, ${name}!`;
}

const sayHello = greet.bind(null, 'Hello');

console.log(sayHello('Alice')); // "Hello, Alice!"
console.log(sayHello('Bob'));   // "Hello, Bob!"
```

### Custom Partial Function

```javascript
function partial(fn, ...presetArgs) {
  return function(...laterArgs) {
    return fn(...presetArgs, ...laterArgs);
  };
}

function multiply(a, b, c) {
  return a * b * c;
}

const double = partial(multiply, 2);
console.log(double(3, 4)); // 2 * 3 * 4 = 24

const triple = partial(multiply, 3);
console.log(triple(2, 5)); // 3 * 2 * 5 = 30
```

---

## 💡 Practical Patterns

### 1. Chaining Array Methods

```javascript
const users = [
  { name: 'Alice', age: 25, active: true },
  { name: 'Bob', age: 30, active: false },
  { name: 'Charlie', age: 35, active: true },
  { name: 'David', age: 28, active: true }
];

const result = users
  .filter(user => user.active)           // Get active users
  .filter(user => user.age >= 30)        // 30 or older
  .map(user => user.name)                // Extract names
  .map(name => name.toUpperCase());      // Uppercase

console.log(result); // ['CHARLIE']
```

### 2. Memoization

```javascript
function memoize(fn) {
  const cache = new Map();

  return function(...args) {
    const key = JSON.stringify(args);

    if (cache.has(key)) {
      console.log('Cache hit!');
      return cache.get(key);
    }

    console.log('Computing...');
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

const fibonacci = memoize(function(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
});

console.log(fibonacci(10)); // Computing...
console.log(fibonacci(10)); // Cache hit!
```

### 3. Debounce

```javascript
function debounce(fn, delay) {
  let timeoutId;

  return function(...args) {
    clearTimeout(timeoutId);

    timeoutId = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  };
}

// Usage
const handleSearch = debounce(function(query) {
  console.log('Searching for:', query);
}, 300);

handleSearch('a');
handleSearch('ab');
handleSearch('abc'); // Only this runs after 300ms
```

### 4. Throttle

```javascript
function throttle(fn, limit) {
  let inThrottle;

  return function(...args) {
    if (!inThrottle) {
      fn.apply(this, args);
      inThrottle = true;

      setTimeout(() => {
        inThrottle = false;
      }, limit);
    }
  };
}

// Usage
const handleScroll = throttle(function() {
  console.log('Scrolling...');
}, 1000);

window.addEventListener('scroll', handleScroll);
```

### 5. Once

```javascript
function once(fn) {
  let result;
  let called = false;

  return function(...args) {
    if (!called) {
      called = true;
      result = fn.apply(this, args);
    }
    return result;
  };
}

const initialize = once(function() {
  console.log('Initializing...');
  return { initialized: true };
});

console.log(initialize()); // "Initializing..." { initialized: true }
console.log(initialize()); // { initialized: true } (no log)
```

---

## 🚨 Common Pitfalls

### Pitfall 1: Mutating Original Array

```javascript
// ❌ Mutates original
const numbers = [3, 1, 4, 1, 5];
const sorted = numbers.sort((a, b) => a - b);

console.log(numbers); // [1, 1, 3, 4, 5] - MUTATED!

// ✅ Create copy first
const numbers2 = [3, 1, 4, 1, 5];
const sorted2 = [...numbers2].sort((a, b) => a - b);

console.log(numbers2); // [3, 1, 4, 1, 5] - Original intact
console.log(sorted2);  // [1, 1, 3, 4, 5]
```

### Pitfall 2: Forgetting to Return in map

```javascript
// ❌ Returns undefined
const doubled = [1, 2, 3].map(num => {
  num * 2; // Missing return!
});

console.log(doubled); // [undefined, undefined, undefined]

// ✅ Return the value
const doubled2 = [1, 2, 3].map(num => {
  return num * 2;
});

console.log(doubled2); // [2, 4, 6]

// ✅ Or use implicit return
const doubled3 = [1, 2, 3].map(num => num * 2);
```

### Pitfall 3: Using forEach When You Need a Return Value

```javascript
// ❌ forEach returns undefined
const doubled = [1, 2, 3].forEach(num => num * 2);
console.log(doubled); // undefined

// ✅ Use map for transformations
const doubled2 = [1, 2, 3].map(num => num * 2);
console.log(doubled2); // [2, 4, 6]
```

### Pitfall 4: Modifying Objects in map

```javascript
const users = [
  { name: 'Alice', age: 25 },
  { name: 'Bob', age: 30 }
];

// ❌ Mutates original objects
const olderUsers = users.map(user => {
  user.age += 1;
  return user;
});

console.log(users[0].age); // 26 - MUTATED!

// ✅ Create new objects
const olderUsers2 = users.map(user => ({
  ...user,
  age: user.age + 1
}));

console.log(users[0].age); // 25 - Original intact
```

---

## ✅ Best Practices

### 1. Use Descriptive Names

```javascript
// ❌ Unclear
const result = items.filter(x => x.a && x.b > 10);

// ✅ Clear
const activeExpensiveItems = items.filter(item =>
  item.isActive && item.price > 10
);
```

### 2. Keep Functions Pure

```javascript
// ❌ Impure - has side effects
let total = 0;
function addToTotal(n) {
  total += n;
  return total;
}

// ✅ Pure - no side effects
function add(a, b) {
  return a + b;
}
```

### 3. Chain Wisely

```javascript
// ❌ Too many iterations
const result = numbers
  .map(x => x * 2)
  .filter(x => x > 10)
  .map(x => x + 5)
  .filter(x => x < 30);

// ✅ Combine when possible
const result2 = numbers
  .map(x => x * 2)
  .filter(x => x > 10 && (x + 5) < 30)
  .map(x => x + 5);
```

### 4. Use reduce for Complex Operations

```javascript
// Instead of multiple passes
const users = [/* ... */];

const active = users.filter(u => u.active);
const names = active.map(u => u.name);
const upperNames = names.map(n => n.toUpperCase());

// ✅ Single pass with reduce
const result = users.reduce((acc, user) => {
  if (user.active) {
    acc.push(user.name.toUpperCase());
  }
  return acc;
}, []);
```

---

## 🎓 Summary

**Key Takeaways:**

1. **Higher-Order Functions:**
   - Take functions as arguments
   - Return functions as results
   - Enable abstraction and composition

2. **Built-in Array Methods:**
   - `map()` - transform elements
   - `filter()` - select elements
   - `reduce()` - combine elements
   - `forEach()` - iterate (side effects)
   - `some()`/`every()` - test conditions
   - `find()`/`findIndex()` - search

3. **Function Composition:**
   - Combine simple functions
   - Build complex operations
   - `pipe()` - left to right
   - `compose()` - right to left

4. **Currying:**
   - Transform multi-arg functions
   - Enable partial application
   - Create specialized functions

5. **Practical Patterns:**
   - Memoization - cache results
   - Debounce - delay execution
   - Throttle - limit rate
   - Once - execute once

6. **Best Practices:**
   - Keep functions pure
   - Use descriptive names
   - Avoid mutations
   - Chain wisely

7. **Benefits:**
   - More readable code
   - Easier to test
   - Better composition
   - Less duplication

---

## 🚀 Interactive Visualization

Open `index.html` to see how data flows through higher-order functions like map, filter, and reduce!

## 📚 Related Topics

- [Callbacks](../callbacks/README.md) - Functions as arguments
- [Closures](../closures/README.md) - How returned functions capture scope
- [Arrow Functions](../arrow-functions/README.md) - Concise function syntax
- [Promises](../promises/README.md) - Higher-order async patterns

---

**Created**: 2025-10-21
**Purpose**: Comprehensive guide to higher-order functions and functional programming
**Note**: Higher-order functions are the foundation of modern JavaScript - master them for cleaner, more maintainable code!
