# JavaScript Callbacks - Complete Guide

Understanding callback functions, the foundation of asynchronous JavaScript before Promises.

## 🎯 What is a Callback?

**A callback is a function passed as an argument to another function, to be executed later.**

Think of it as saying: "Here's a function. Call it back when you're done."

```javascript
function greet(name, callback) {
  console.log('Hello, ' + name);
  callback(); // Call the callback function
}

function sayGoodbye() {
  console.log('Goodbye!');
}

greet('Alice', sayGoodbye);
// Output:
// Hello, Alice
// Goodbye!
```

**Key Concept:** Callbacks enable functions to be more flexible and reusable by allowing different behaviors to be passed in.

---

## 📊 Quick Reference Table

| Type | Execution | Use Case | Example |
|------|-----------|----------|---------|
| **Synchronous** | Immediately | Array methods, custom functions | `arr.map(callback)` |
| **Asynchronous** | Later (after event/timer) | File I/O, HTTP requests, timers | `fs.readFile(path, callback)` |
| **Error-First** | Node.js pattern | Handle errors consistently | `callback(err, result)` |
| **Named** | Reusable function | Common operations | `function handler() {}` |
| **Anonymous** | One-time use | Quick inline logic | `setTimeout(() => {}, 1000)` |

---

## 🔄 Synchronous Callbacks

**Callbacks that execute immediately during the function call.**

### Array Methods

```javascript
const numbers = [1, 2, 3, 4, 5];

// map - transform each element
const doubled = numbers.map(function(num) {
  return num * 2;
});
console.log(doubled); // [2, 4, 6, 8, 10]

// filter - select elements that match condition
const evens = numbers.filter(function(num) {
  return num % 2 === 0;
});
console.log(evens); // [2, 4]

// reduce - combine elements into single value
const sum = numbers.reduce(function(accumulator, num) {
  return accumulator + num;
}, 0);
console.log(sum); // 15

// forEach - perform action on each element
numbers.forEach(function(num) {
  console.log(num);
});
// Output: 1, 2, 3, 4, 5
```

### Custom Synchronous Functions

```javascript
function calculate(a, b, operation) {
  return operation(a, b); // Execute callback immediately
}

function add(x, y) {
  return x + y;
}

function multiply(x, y) {
  return x * y;
}

console.log(calculate(5, 3, add));      // 8
console.log(calculate(5, 3, multiply)); // 15

// With arrow functions
console.log(calculate(10, 2, (a, b) => a - b)); // 8
console.log(calculate(10, 2, (a, b) => a / b)); // 5
```

### Event Handling (Synchronous Registration)

```javascript
const button = document.getElementById('myButton');

// Callback registered synchronously, executed async when clicked
button.addEventListener('click', function(event) {
  console.log('Button clicked!', event.target);
});

// Named callback for reusability
function handleClick(event) {
  console.log('Clicked:', event.target.id);
}

button.addEventListener('click', handleClick);

// Can remove later
button.removeEventListener('click', handleClick);
```

---

## ⏰ Asynchronous Callbacks

**Callbacks that execute later, after an asynchronous operation completes.**

### setTimeout & setInterval

```javascript
console.log('Start');

setTimeout(function() {
  console.log('After 2 seconds');
}, 2000);

console.log('End');

// Output:
// Start
// End
// After 2 seconds (after 2000ms)
```

**setInterval:**

```javascript
let count = 0;

const intervalId = setInterval(function() {
  count++;
  console.log('Tick:', count);

  if (count === 5) {
    clearInterval(intervalId); // Stop after 5 ticks
    console.log('Done!');
  }
}, 1000);

// Output (every second):
// Tick: 1
// Tick: 2
// Tick: 3
// Tick: 4
// Tick: 5
// Done!
```

### File Operations (Node.js)

```javascript
const fs = require('fs');

console.log('Starting to read file...');

fs.readFile('data.txt', 'utf8', function(error, data) {
  if (error) {
    console.error('Error reading file:', error);
    return;
  }
  console.log('File contents:', data);
});

console.log('File read initiated...');

// Output:
// Starting to read file...
// File read initiated...
// File contents: [contents of data.txt]
```

### HTTP Requests (Old Way with XMLHttpRequest)

```javascript
function fetchUser(userId, callback) {
  const xhr = new XMLHttpRequest();

  xhr.open('GET', `https://api.example.com/users/${userId}`);

  xhr.onload = function() {
    if (xhr.status === 200) {
      const user = JSON.parse(xhr.responseText);
      callback(null, user); // Success - no error, return user
    } else {
      callback(new Error('User not found'), null); // Error
    }
  };

  xhr.onerror = function() {
    callback(new Error('Network error'), null);
  };

  xhr.send();
}

// Using the callback
fetchUser(123, function(error, user) {
  if (error) {
    console.error('Failed to fetch user:', error);
    return;
  }
  console.log('User:', user.name);
});
```

---

## 🎯 Error-First Callbacks (Node.js Convention)

**Node.js established a pattern: first parameter is error, second is result.**

### Basic Pattern

```javascript
function doSomethingAsync(input, callback) {
  setTimeout(function() {
    if (input < 0) {
      // Error case - pass error as first argument
      callback(new Error('Input must be positive'), null);
    } else {
      // Success case - pass null for error, result as second argument
      callback(null, input * 2);
    }
  }, 1000);
}

// Using error-first callback
doSomethingAsync(5, function(error, result) {
  if (error) {
    console.error('Error:', error.message);
    return;
  }
  console.log('Result:', result); // 10
});

doSomethingAsync(-5, function(error, result) {
  if (error) {
    console.error('Error:', error.message); // "Input must be positive"
    return;
  }
  console.log('Result:', result);
});
```

### Node.js File System Example

```javascript
const fs = require('fs');

fs.readFile('config.json', 'utf8', function(err, data) {
  if (err) {
    console.error('Failed to read config:', err);
    return;
  }

  try {
    const config = JSON.parse(data);
    console.log('Config loaded:', config);
  } catch (parseError) {
    console.error('Failed to parse config:', parseError);
  }
});
```

### Multiple Operations

```javascript
function readUserData(userId, callback) {
  fs.readFile(`users/${userId}.json`, 'utf8', function(err, data) {
    if (err) {
      return callback(err, null);
    }

    try {
      const user = JSON.parse(data);
      callback(null, user);
    } catch (parseErr) {
      callback(parseErr, null);
    }
  });
}

readUserData(123, function(err, user) {
  if (err) {
    console.error('Error:', err);
    return;
  }
  console.log('User:', user.name);
});
```

---

## 😱 Callback Hell (Pyramid of Doom)

**When callbacks are nested multiple levels deep, code becomes hard to read and maintain.**

### The Problem

```javascript
// ❌ Callback Hell - deeply nested, hard to read
getUserById(userId, function(err, user) {
  if (err) {
    console.error('Error fetching user:', err);
    return;
  }

  getPostsByUser(user.id, function(err, posts) {
    if (err) {
      console.error('Error fetching posts:', err);
      return;
    }

    getCommentsForPost(posts[0].id, function(err, comments) {
      if (err) {
        console.error('Error fetching comments:', err);
        return;
      }

      getUserById(comments[0].authorId, function(err, commentAuthor) {
        if (err) {
          console.error('Error fetching comment author:', err);
          return;
        }

        console.log('Comment author:', commentAuthor.name);
        // And it could keep going... 😱
      });
    });
  });
});
```

**Problems with Callback Hell:**
1. Hard to read (rightward drift)
2. Hard to maintain
3. Error handling is repetitive
4. Hard to reason about flow
5. Difficult to add features

### Solution 1: Named Functions

```javascript
// ✅ Better - use named functions
function handleCommentAuthor(err, commentAuthor) {
  if (err) {
    console.error('Error fetching comment author:', err);
    return;
  }
  console.log('Comment author:', commentAuthor.name);
}

function handleComments(err, comments) {
  if (err) {
    console.error('Error fetching comments:', err);
    return;
  }
  getUserById(comments[0].authorId, handleCommentAuthor);
}

function handlePosts(err, posts) {
  if (err) {
    console.error('Error fetching posts:', err);
    return;
  }
  getCommentsForPost(posts[0].id, handleComments);
}

function handleUser(err, user) {
  if (err) {
    console.error('Error fetching user:', err);
    return;
  }
  getPostsByUser(user.id, handlePosts);
}

getUserById(userId, handleUser);
```

### Solution 2: Promises (Modern Approach)

```javascript
// ✅ Best - use Promises
getUserById(userId)
  .then(user => getPostsByUser(user.id))
  .then(posts => getCommentsForPost(posts[0].id))
  .then(comments => getUserById(comments[0].authorId))
  .then(commentAuthor => {
    console.log('Comment author:', commentAuthor.name);
  })
  .catch(err => {
    console.error('Error:', err);
  });
```

### Solution 3: async/await (Most Modern)

```javascript
// ✅ Best - use async/await
async function getCommentAuthor(userId) {
  try {
    const user = await getUserById(userId);
    const posts = await getPostsByUser(user.id);
    const comments = await getCommentsForPost(posts[0].id);
    const commentAuthor = await getUserById(comments[0].authorId);

    console.log('Comment author:', commentAuthor.name);
  } catch (err) {
    console.error('Error:', err);
  }
}

getCommentAuthor(userId);
```

---

## 💡 Common Callback Patterns

### 1. Iterator Pattern

```javascript
function forEach(array, callback) {
  for (let i = 0; i < array.length; i++) {
    callback(array[i], i, array);
  }
}

forEach([1, 2, 3], function(item, index) {
  console.log(`Index ${index}: ${item}`);
});
// Output:
// Index 0: 1
// Index 1: 2
// Index 2: 3
```

### 2. Filter Pattern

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

const numbers = [1, 2, 3, 4, 5, 6];
const evens = filter(numbers, function(num) {
  return num % 2 === 0;
});

console.log(evens); // [2, 4, 6]
```

### 3. Map Pattern

```javascript
function map(array, transform) {
  const result = [];

  for (let i = 0; i < array.length; i++) {
    result.push(transform(array[i], i, array));
  }

  return result;
}

const numbers = [1, 2, 3, 4, 5];
const squared = map(numbers, function(num) {
  return num * num;
});

console.log(squared); // [1, 4, 9, 16, 25]
```

### 4. Retry Pattern

```javascript
function retryOperation(operation, maxRetries, callback) {
  let attempts = 0;

  function attempt() {
    attempts++;

    operation(function(err, result) {
      if (err) {
        if (attempts < maxRetries) {
          console.log(`Attempt ${attempts} failed, retrying...`);
          setTimeout(attempt, 1000); // Wait 1 second before retry
        } else {
          callback(new Error(`Failed after ${maxRetries} attempts`), null);
        }
      } else {
        callback(null, result);
      }
    });
  }

  attempt();
}

// Usage
function unreliableOperation(callback) {
  if (Math.random() < 0.7) {
    callback(new Error('Random failure'), null);
  } else {
    callback(null, 'Success!');
  }
}

retryOperation(unreliableOperation, 3, function(err, result) {
  if (err) {
    console.error('Operation failed:', err.message);
  } else {
    console.log('Operation succeeded:', result);
  }
});
```

### 5. Once Pattern

```javascript
function once(callback) {
  let called = false;
  let result;

  return function(...args) {
    if (!called) {
      called = true;
      result = callback.apply(this, args);
    }
    return result;
  };
}

const initialize = once(function() {
  console.log('Initializing...');
  return { initialized: true };
});

console.log(initialize()); // "Initializing..." then { initialized: true }
console.log(initialize()); // { initialized: true } (no log)
console.log(initialize()); // { initialized: true } (no log)
```

---

## 🚨 Common Pitfalls

### Pitfall 1: Forgetting to Call the Callback

```javascript
// ❌ Wrong - callback never called
function fetchData(callback) {
  setTimeout(function() {
    const data = { name: 'Alice' };
    // Forgot to call callback!
  }, 1000);
}

fetchData(function(result) {
  console.log(result); // Never runs!
});

// ✅ Correct
function fetchData(callback) {
  setTimeout(function() {
    const data = { name: 'Alice' };
    callback(data); // Call the callback
  }, 1000);
}
```

### Pitfall 2: Calling Callback Multiple Times

```javascript
// ❌ Wrong - callback called twice
function processData(data, callback) {
  if (!data) {
    callback(new Error('No data')); // First call
    callback(null, 'default'); // Second call - WRONG!
  } else {
    callback(null, data);
  }
}

// ✅ Correct - use return
function processData(data, callback) {
  if (!data) {
    return callback(new Error('No data')); // Return stops execution
  }
  callback(null, data);
}
```

### Pitfall 3: Not Handling Errors

```javascript
// ❌ Wrong - doesn't check for errors
fs.readFile('data.txt', 'utf8', function(err, data) {
  const parsed = JSON.parse(data); // Crashes if err exists!
  console.log(parsed);
});

// ✅ Correct - always check errors first
fs.readFile('data.txt', 'utf8', function(err, data) {
  if (err) {
    console.error('Error:', err);
    return;
  }

  try {
    const parsed = JSON.parse(data);
    console.log(parsed);
  } catch (parseErr) {
    console.error('Parse error:', parseErr);
  }
});
```

### Pitfall 4: Creating Closures in Loops

```javascript
// ❌ Wrong - all callbacks share same 'i'
for (var i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i); // Always prints 3
  }, 1000);
}

// ✅ Solution 1: Use let (block scope)
for (let i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i); // Prints 0, 1, 2
  }, 1000);
}

// ✅ Solution 2: IIFE
for (var i = 0; i < 3; i++) {
  (function(j) {
    setTimeout(function() {
      console.log(j); // Prints 0, 1, 2
    }, 1000);
  })(i);
}

// ✅ Solution 3: Use forEach
[0, 1, 2].forEach(function(i) {
  setTimeout(function() {
    console.log(i); // Prints 0, 1, 2
  }, 1000);
});
```

### Pitfall 5: Modifying Arguments

```javascript
// ❌ Wrong - modifying original array
function processItems(items, callback) {
  items.forEach(function(item) {
    items.shift(); // Modifies original array during iteration!
    callback(item);
  });
}

// ✅ Correct - work with a copy
function processItems(items, callback) {
  const itemsCopy = items.slice(); // Make a copy

  itemsCopy.forEach(function(item) {
    callback(item);
  });
}
```

### Pitfall 6: Synchronous Callback in Async Context

```javascript
// ❌ Confusing - looks async but isn't
function getData(callback) {
  const data = { name: 'Alice' };
  callback(data); // Synchronous!
}

console.log('Before');
getData(function(result) {
  console.log('Got:', result.name);
});
console.log('After');

// Output:
// Before
// Got: Alice
// After

// ✅ Be explicit if async is needed
function getData(callback) {
  const data = { name: 'Alice' };

  // Make it actually async
  setTimeout(function() {
    callback(data);
  }, 0);
}
```

---

## ✅ Best Practices

### 1. Use Error-First Convention

```javascript
// ✅ Good - consistent error handling
function fetchUser(id, callback) {
  if (id < 0) {
    return callback(new Error('Invalid ID'), null);
  }

  // Simulate async operation
  setTimeout(function() {
    callback(null, { id: id, name: 'Alice' });
  }, 100);
}
```

### 2. Always Handle Errors

```javascript
// ✅ Good - comprehensive error handling
function processFile(filename, callback) {
  fs.readFile(filename, 'utf8', function(err, data) {
    if (err) {
      return callback(err);
    }

    try {
      const parsed = JSON.parse(data);
      callback(null, parsed);
    } catch (parseErr) {
      callback(parseErr);
    }
  });
}
```

### 3. Name Your Callbacks

```javascript
// ❌ Anonymous - hard to debug
fetchUser(123, function(err, user) {
  if (err) return console.error(err);
  console.log(user);
});

// ✅ Named - better stack traces
function handleUser(err, user) {
  if (err) return console.error(err);
  console.log(user);
}

fetchUser(123, handleUser);
```

### 4. Keep Callbacks Shallow

```javascript
// ❌ Deep nesting
doA(function(err, a) {
  if (err) return handleError(err);
  doB(function(err, b) {
    if (err) return handleError(err);
    doC(function(err, c) {
      if (err) return handleError(err);
      // ...
    });
  });
});

// ✅ Flat structure with named functions
function handleC(err, c) {
  if (err) return handleError(err);
  // Use c
}

function handleB(err, b) {
  if (err) return handleError(err);
  doC(handleC);
}

function handleA(err, a) {
  if (err) return handleError(err);
  doB(handleB);
}

doA(handleA);
```

### 5. Document Callback Signatures

```javascript
/**
 * Fetches user data from the API
 * @param {number} userId - The user's ID
 * @param {function(Error|null, Object|null)} callback - Error-first callback
 * @returns {void}
 */
function fetchUser(userId, callback) {
  // Implementation
}
```

---

## 🔄 Converting Callbacks to Promises

### Manual Promisification

```javascript
// Callback-based function
function fetchUserCallback(id, callback) {
  setTimeout(function() {
    if (id > 0) {
      callback(null, { id: id, name: 'Alice' });
    } else {
      callback(new Error('Invalid ID'), null);
    }
  }, 1000);
}

// Convert to Promise
function fetchUserPromise(id) {
  return new Promise(function(resolve, reject) {
    fetchUserCallback(id, function(err, user) {
      if (err) {
        reject(err);
      } else {
        resolve(user);
      }
    });
  });
}

// Use as Promise
fetchUserPromise(123)
  .then(user => console.log(user))
  .catch(err => console.error(err));
```

### Node.js util.promisify

```javascript
const util = require('util');
const fs = require('fs');

// Callback-based
fs.readFile('data.txt', 'utf8', function(err, data) {
  if (err) return console.error(err);
  console.log(data);
});

// Convert to Promise
const readFilePromise = util.promisify(fs.readFile);

// Use as Promise
readFilePromise('data.txt', 'utf8')
  .then(data => console.log(data))
  .catch(err => console.error(err));

// Or with async/await
async function readData() {
  try {
    const data = await readFilePromise('data.txt', 'utf8');
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```

---

## 🎓 Summary

**Key Takeaways:**

1. **What are callbacks:**
   - Functions passed as arguments
   - Execute now (sync) or later (async)
   - Foundation of JavaScript async patterns

2. **Types:**
   - Synchronous: Execute immediately (array methods)
   - Asynchronous: Execute later (timers, I/O, events)
   - Error-first: Node.js convention (err, result)

3. **Callback Hell:**
   - Problem: Deep nesting, hard to read
   - Solutions: Named functions, Promises, async/await

4. **Common Patterns:**
   - Iterator (forEach)
   - Filter/Map/Reduce
   - Retry logic
   - Once execution

5. **Pitfalls:**
   - Forgetting to call callback
   - Calling callback multiple times
   - Not handling errors
   - Closure issues in loops

6. **Best Practices:**
   - Use error-first convention
   - Always handle errors
   - Name your callbacks
   - Keep nesting shallow
   - Document callback signatures

7. **Modern Alternatives:**
   - Promises (chaining, error handling)
   - async/await (synchronous-looking code)
   - Convert callbacks with promisify

8. **Remember:**
   - Callbacks are the foundation
   - Understanding them helps you understand Promises
   - They're still used in many APIs
   - Know when to use them vs Promises

---

## 🚀 Interactive Visualization

Open `index.html` to see how callbacks execute in the Event Loop, especially the difference between synchronous and asynchronous callbacks!

## 📚 Related Topics

- [Promises](../promises/README.md) - Modern replacement for callback-based async
- [Event Loop](../event-loop/README.md) - How async callbacks are executed
- [Higher-Order Functions](../higher-order-functions/README.md) - Functions that take/return functions
- [Closures](../closures/README.md) - How callbacks capture variables

---

**Created**: 2025-10-21
**Purpose**: Comprehensive guide to JavaScript callbacks
**Note**: Callbacks are the foundation of async JavaScript - understanding them is essential even though Promises are now preferred!
