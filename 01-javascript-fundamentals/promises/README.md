# JavaScript Promises & Async/Await - Complete Guide

Understanding asynchronous JavaScript, promises, and modern async/await syntax.

## 🎯 What is a Promise?

**A Promise is an object representing the eventual completion (or failure) of an asynchronous operation.**

Think of it as a "promise" for a future value:
- "I **promise** to get you data from the server"
- "I **promise** to read this file"
- "I **promise** to wait 2 seconds"

```javascript
// Creating a promise
const promise = new Promise((resolve, reject) => {
  // Async operation
  setTimeout(() => {
    resolve('Success!'); // Promise fulfilled
  }, 1000);
});

// Using the promise
promise.then((result) => {
  console.log(result); // "Success!" after 1 second
});
```

**Why Promises?** They solve the "callback hell" problem and make async code easier to read and maintain.

---

## 📊 Promise States

A promise can be in one of **three states**:

### 1. Pending (Initial State)

**The operation is still in progress.**

```javascript
const promise = new Promise((resolve, reject) => {
  // Promise is PENDING while setTimeout waits
  setTimeout(() => {
    resolve('Done!');
  }, 2000);
});

console.log(promise); // Promise { <pending> }
```

### 2. Fulfilled (Resolved)

**The operation completed successfully.**

```javascript
const promise = new Promise((resolve, reject) => {
  resolve('Success!'); // Promise is now FULFILLED
});

promise.then((value) => {
  console.log(value); // "Success!"
});
```

### 3. Rejected

**The operation failed.**

```javascript
const promise = new Promise((resolve, reject) => {
  reject('Error!'); // Promise is now REJECTED
});

promise.catch((error) => {
  console.log(error); // "Error!"
});
```

**State Transitions:**

```
┌──────────┐
│ PENDING  │ ──────────┐
└──────────┘           │
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
┌───────────────┐            ┌──────────────┐
│   FULFILLED   │            │   REJECTED   │
│  (resolved)   │            │   (failed)   │
└───────────────┘            └──────────────┘

Once fulfilled or rejected, a promise is "settled"
and can NEVER change state again!
```

**Key Points:**
- A promise starts in **pending** state
- It can transition to **fulfilled** OR **rejected** (not both!)
- Once settled, it **cannot change** (immutable state)

---

## 🏗️ Creating Promises

### Basic Promise Creation

```javascript
const promise = new Promise((resolve, reject) => {
  // Do async work
  const success = true;

  if (success) {
    resolve('Operation succeeded!'); // Fulfill the promise
  } else {
    reject('Operation failed!');     // Reject the promise
  }
});
```

### Real-World Example: Simulating API Call

```javascript
function fetchUser(userId) {
  return new Promise((resolve, reject) => {
    // Simulate network delay
    setTimeout(() => {
      if (userId > 0) {
        resolve({
          id: userId,
          name: 'Alice',
          email: 'alice@example.com'
        });
      } else {
        reject('Invalid user ID');
      }
    }, 1000);
  });
}

// Using the promise
fetchUser(1)
  .then((user) => {
    console.log('User:', user);
  })
  .catch((error) => {
    console.log('Error:', error);
  });
```

### Immediately Resolved/Rejected Promises

```javascript
// Immediately fulfilled
const resolved = Promise.resolve('Already done!');
resolved.then(console.log); // "Already done!"

// Immediately rejected
const rejected = Promise.reject('Already failed!');
rejected.catch(console.log); // "Already failed!"
```

---

## 🔗 Promise Methods

### .then()

**Handles successful promise resolution.**

```javascript
promise.then(
  (value) => {
    // Success handler
    console.log('Success:', value);
  },
  (error) => {
    // Error handler (optional, prefer .catch())
    console.log('Error:', error);
  }
);

// More common: only success handler
promise.then((value) => {
  console.log('Success:', value);
});
```

### .catch()

**Handles promise rejection (errors).**

```javascript
promise
  .then((value) => {
    console.log('Success:', value);
  })
  .catch((error) => {
    console.log('Error:', error);
  });
```

### .finally()

**Executes regardless of success or failure.**

```javascript
promise
  .then((value) => {
    console.log('Success:', value);
  })
  .catch((error) => {
    console.log('Error:', error);
  })
  .finally(() => {
    console.log('Cleanup: This always runs!');
  });
```

**Practical Example:**

```javascript
function fetchData() {
  showLoadingSpinner(); // Show loading UI

  return fetch('/api/data')
    .then((response) => response.json())
    .then((data) => {
      displayData(data);
    })
    .catch((error) => {
      showError(error);
    })
    .finally(() => {
      hideLoadingSpinner(); // Always hide spinner
    });
}
```

---

## 🔄 Promise Chaining

**Promises can be chained to perform sequential async operations.**

```javascript
fetch('/api/user/1')
  .then((response) => response.json())        // Parse JSON
  .then((user) => fetch(`/api/posts/${user.id}`)) // Fetch user's posts
  .then((response) => response.json())        // Parse posts JSON
  .then((posts) => {
    console.log('User posts:', posts);
  })
  .catch((error) => {
    console.log('Error:', error); // Catches any error in the chain
  });
```

**Key Rules:**

1. **Always return from .then()** to chain properly
2. **Each .then() creates a new promise**
3. **Errors propagate down the chain** until caught

### Returning Values in Chains

```javascript
Promise.resolve(5)
  .then((value) => {
    console.log(value); // 5
    return value * 2;   // Return a value
  })
  .then((value) => {
    console.log(value); // 10
    return value + 3;
  })
  .then((value) => {
    console.log(value); // 13
  });
```

### Returning Promises in Chains

```javascript
function step1() {
  return Promise.resolve('Step 1 done');
}

function step2(previousResult) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(previousResult + ' → Step 2 done');
    }, 1000);
  });
}

step1()
  .then((result) => {
    console.log(result); // "Step 1 done"
    return step2(result); // Return a promise
  })
  .then((result) => {
    console.log(result); // "Step 1 done → Step 2 done"
  });
```

### Error Handling in Chains

```javascript
Promise.resolve(5)
  .then((value) => {
    console.log(value); // 5
    throw new Error('Something went wrong!');
  })
  .then((value) => {
    console.log(value); // SKIPPED! (error occurred)
  })
  .catch((error) => {
    console.log('Caught:', error.message); // "Caught: Something went wrong!"
    return 'Recovered!'; // Can recover from error
  })
  .then((value) => {
    console.log(value); // "Recovered!" - chain continues
  });
```

---

## 🎯 Promise Static Methods

### Promise.all()

**Waits for ALL promises to resolve. Rejects if ANY promise rejects.**

```javascript
const promise1 = Promise.resolve(1);
const promise2 = Promise.resolve(2);
const promise3 = Promise.resolve(3);

Promise.all([promise1, promise2, promise3])
  .then((results) => {
    console.log(results); // [1, 2, 3]
  });
```

**Use Case: Parallel requests**

```javascript
Promise.all([
  fetch('/api/users'),
  fetch('/api/posts'),
  fetch('/api/comments')
])
  .then(async ([usersRes, postsRes, commentsRes]) => {
    const users = await usersRes.json();
    const posts = await postsRes.json();
    const comments = await commentsRes.json();

    console.log({ users, posts, comments });
  })
  .catch((error) => {
    console.log('One of the requests failed:', error);
  });
```

**Fails Fast:**

```javascript
Promise.all([
  Promise.resolve(1),
  Promise.reject('Error!'), // This rejects
  Promise.resolve(3)
])
  .then((results) => {
    console.log(results); // Never runs
  })
  .catch((error) => {
    console.log(error); // "Error!" - stops at first rejection
  });
```

### Promise.allSettled()

**Waits for ALL promises to settle (resolve or reject). Never rejects.**

```javascript
Promise.allSettled([
  Promise.resolve(1),
  Promise.reject('Error!'),
  Promise.resolve(3)
])
  .then((results) => {
    console.log(results);
    // [
    //   { status: 'fulfilled', value: 1 },
    //   { status: 'rejected', reason: 'Error!' },
    //   { status: 'fulfilled', value: 3 }
    // ]
  });
```

**Use Case: Want results from all promises, even if some fail**

```javascript
const requests = [
  fetch('/api/user/1'),
  fetch('/api/user/999'), // Might fail
  fetch('/api/user/2')
];

Promise.allSettled(requests)
  .then((results) => {
    const successful = results.filter(r => r.status === 'fulfilled');
    const failed = results.filter(r => r.status === 'rejected');

    console.log(`Success: ${successful.length}, Failed: ${failed.length}`);
  });
```

### Promise.race()

**Returns the first promise to settle (fulfill or reject).**

```javascript
const slow = new Promise(resolve => setTimeout(() => resolve('slow'), 2000));
const fast = new Promise(resolve => setTimeout(() => resolve('fast'), 100));

Promise.race([slow, fast])
  .then((result) => {
    console.log(result); // "fast" - wins the race!
  });
```

**Use Case: Timeout pattern**

```javascript
function timeout(ms) {
  return new Promise((_, reject) => {
    setTimeout(() => reject(new Error('Timeout!')), ms);
  });
}

Promise.race([
  fetch('/api/slow-endpoint'),
  timeout(5000) // 5 second timeout
])
  .then((response) => response.json())
  .catch((error) => {
    console.log(error.message); // "Timeout!" if too slow
  });
```

### Promise.any()

**Returns the first promise to FULFILL. Rejects only if ALL reject.**

```javascript
Promise.any([
  Promise.reject('Error 1'),
  Promise.resolve('Success!'),
  Promise.reject('Error 2')
])
  .then((result) => {
    console.log(result); // "Success!" - first fulfillment
  });
```

**All Rejected:**

```javascript
Promise.any([
  Promise.reject('Error 1'),
  Promise.reject('Error 2'),
  Promise.reject('Error 3')
])
  .catch((error) => {
    console.log(error); // AggregateError: All promises were rejected
  });
```

**Use Case: Multiple fallback sources**

```javascript
Promise.any([
  fetch('https://api1.example.com/data'),
  fetch('https://api2.example.com/data'),
  fetch('https://api3.example.com/data')
])
  .then((response) => response.json())
  .then((data) => {
    console.log('Got data from fastest working API:', data);
  })
  .catch(() => {
    console.log('All APIs failed!');
  });
```

### Comparison Table

| Method | Returns When | Rejects When | Use Case |
|--------|--------------|--------------|----------|
| `Promise.all()` | All fulfill | Any rejects | Need all results, fail if any fails |
| `Promise.allSettled()` | All settle | Never | Want all results, even failures |
| `Promise.race()` | First settles | First rejects | Need fastest result (timeout) |
| `Promise.any()` | First fulfills | All reject | Need any success, multiple fallbacks |

---

## 🎭 Async/Await (Modern Syntax)

**async/await is syntactic sugar over promises. It makes async code look synchronous.**

### Basic Syntax

```javascript
// Promise version
function fetchUser() {
  return fetch('/api/user')
    .then(response => response.json())
    .then(user => {
      console.log(user);
      return user;
    });
}

// Async/await version (much cleaner!)
async function fetchUser() {
  const response = await fetch('/api/user');
  const user = await response.json();
  console.log(user);
  return user;
}
```

### async Keyword

**Functions declared with `async` always return a promise.**

```javascript
async function example() {
  return 'Hello';
}

// Equivalent to:
function example() {
  return Promise.resolve('Hello');
}

example().then(console.log); // "Hello"
```

### await Keyword

**`await` pauses execution until the promise settles.**

```javascript
async function getData() {
  console.log('Start');

  const result = await Promise.resolve('Data');
  // Execution pauses here until promise resolves

  console.log(result); // "Data"
  console.log('End');
}

getData();
// Output:
// Start
// Data
// End
```

**await only works inside async functions:**

```javascript
// ❌ Error: await is only valid in async function
function invalid() {
  const result = await fetch('/api/data');
}

// ✅ Correct
async function valid() {
  const result = await fetch('/api/data');
}
```

### Error Handling with try/catch

```javascript
async function fetchUser(id) {
  try {
    const response = await fetch(`/api/user/${id}`);

    if (!response.ok) {
      throw new Error('User not found');
    }

    const user = await response.json();
    return user;

  } catch (error) {
    console.log('Error:', error.message);
    return null; // Return fallback value
  }
}
```

### Sequential vs Parallel Execution

**Sequential (one after another):**

```javascript
async function sequential() {
  const user = await fetchUser(1);    // Wait 1 second
  const posts = await fetchPosts(1);  // Wait 1 second
  const comments = await fetchComments(1); // Wait 1 second

  // Total: ~3 seconds
  return { user, posts, comments };
}
```

**Parallel (at the same time):**

```javascript
async function parallel() {
  // Start all requests at once
  const userPromise = fetchUser(1);
  const postsPromise = fetchPosts(1);
  const commentsPromise = fetchComments(1);

  // Wait for all to complete
  const user = await userPromise;
  const posts = await postsPromise;
  const comments = await commentsPromise;

  // Total: ~1 second (all parallel)
  return { user, posts, comments };
}

// Better: Use Promise.all
async function parallelBetter() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(1),
    fetchPosts(1),
    fetchComments(1)
  ]);

  return { user, posts, comments };
}
```

### Async/Await with Loops

**Sequential processing:**

```javascript
async function processUsers(userIds) {
  for (const id of userIds) {
    const user = await fetchUser(id); // One at a time
    console.log(user);
  }
}

processUsers([1, 2, 3]); // Processes sequentially
```

**Parallel processing:**

```javascript
async function processUsersParallel(userIds) {
  const promises = userIds.map(id => fetchUser(id));
  const users = await Promise.all(promises); // All at once

  users.forEach(user => console.log(user));
}

processUsersParallel([1, 2, 3]); // Processes in parallel
```

---

## 🔄 Promises and the Event Loop

**Promises use the MICROTASK QUEUE, which has HIGHER priority than the callback queue.**

### Microtask Queue Priority

```javascript
console.log('1: Sync');

setTimeout(() => {
  console.log('2: Callback Queue');
}, 0);

Promise.resolve().then(() => {
  console.log('3: Microtask Queue');
});

console.log('4: Sync');

// Output:
// 1: Sync
// 4: Sync
// 3: Microtask Queue  ← Runs before setTimeout!
// 2: Callback Queue
```

**Why?**

```
Event Loop Priority:
1. Call Stack (synchronous code)
2. Microtask Queue (promises, queueMicrotask)
3. Callback Queue (setTimeout, setInterval, I/O)

The microtask queue is completely emptied before
the callback queue is checked!
```

### Example: Nested Promises

```javascript
console.log('Start');

Promise.resolve()
  .then(() => {
    console.log('Promise 1');
    return Promise.resolve();
  })
  .then(() => {
    console.log('Promise 2');
  });

Promise.resolve()
  .then(() => {
    console.log('Promise 3');
  })
  .then(() => {
    console.log('Promise 4');
  });

console.log('End');

// Output:
// Start
// End
// Promise 1
// Promise 3
// Promise 2
// Promise 4
```

### Mixing Promises and setTimeout

```javascript
setTimeout(() => console.log('Timeout 1'), 0);

Promise.resolve()
  .then(() => console.log('Promise 1'))
  .then(() => console.log('Promise 2'));

setTimeout(() => console.log('Timeout 2'), 0);

Promise.resolve()
  .then(() => console.log('Promise 3'));

// Output:
// Promise 1
// Promise 2
// Promise 3
// Timeout 1
// Timeout 2
```

**All microtasks run before ANY callback queue tasks!**

---

## 🚨 Common Pitfalls

### Pitfall 1: Forgetting to Return in Promise Chains

```javascript
// ❌ Wrong - doesn't wait for inner promise
fetch('/api/user')
  .then((response) => {
    response.json(); // Missing return!
  })
  .then((user) => {
    console.log(user); // undefined!
  });

// ✅ Correct
fetch('/api/user')
  .then((response) => {
    return response.json(); // Return the promise
  })
  .then((user) => {
    console.log(user); // Works!
  });
```

### Pitfall 2: Creating Unnecessary Promise Chains

```javascript
// ❌ Anti-pattern - unnecessary nesting
async function bad() {
  return fetch('/api/data')
    .then(response => response.json())
    .then(data => {
      return data;
    });
}

// ✅ Better - use async/await
async function good() {
  const response = await fetch('/api/data');
  const data = await response.json();
  return data;
}
```

### Pitfall 3: Not Handling Errors

```javascript
// ❌ Wrong - unhandled promise rejection
async function fetchUser(id) {
  const response = await fetch(`/api/user/${id}`);
  const user = await response.json(); // What if this fails?
  return user;
}

// ✅ Correct - handle errors
async function fetchUser(id) {
  try {
    const response = await fetch(`/api/user/${id}`);

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    const user = await response.json();
    return user;
  } catch (error) {
    console.error('Failed to fetch user:', error);
    throw error; // Re-throw or return fallback
  }
}
```

### Pitfall 4: Sequential Instead of Parallel

```javascript
// ❌ Slow - sequential (3 seconds total)
async function slow() {
  const user = await fetchUser(1);     // 1 sec
  const posts = await fetchPosts(1);   // 1 sec
  const profile = await fetchProfile(1); // 1 sec
  return { user, posts, profile };
}

// ✅ Fast - parallel (1 second total)
async function fast() {
  const [user, posts, profile] = await Promise.all([
    fetchUser(1),
    fetchPosts(1),
    fetchProfile(1)
  ]);
  return { user, posts, profile };
}
```

### Pitfall 5: Mixing async/await with .then()

```javascript
// ❌ Confusing - mixing styles
async function mixed() {
  const response = await fetch('/api/data');
  return response.json().then(data => {
    return data.value;
  });
}

// ✅ Consistent - stick to one style
async function consistent() {
  const response = await fetch('/api/data');
  const data = await response.json();
  return data.value;
}
```

### Pitfall 6: Forgetting await

```javascript
// ❌ Wrong - returns a promise, not the value
async function wrong() {
  const data = fetchData(); // Missing await!
  console.log(data); // Promise { <pending> }
  return data;
}

// ✅ Correct
async function correct() {
  const data = await fetchData();
  console.log(data); // Actual data
  return data;
}
```

### Pitfall 7: Async Constructor

```javascript
// ❌ Can't use async constructors
class User {
  async constructor(id) { // SyntaxError!
    this.data = await fetchUser(id);
  }
}

// ✅ Use static factory method
class User {
  constructor(data) {
    this.data = data;
  }

  static async create(id) {
    const data = await fetchUser(id);
    return new User(data);
  }
}

// Usage:
const user = await User.create(1);
```

---

## ✅ Best Practices

### 1. Prefer async/await Over .then()

```javascript
// ✅ Good - easier to read
async function fetchUserData(id) {
  try {
    const user = await fetchUser(id);
    const posts = await fetchPosts(id);
    return { user, posts };
  } catch (error) {
    console.error(error);
  }
}
```

### 2. Always Handle Errors

```javascript
// ✅ Good - comprehensive error handling
async function robustFetch(url) {
  try {
    const response = await fetch(url);

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }

    return await response.json();

  } catch (error) {
    if (error.name === 'TypeError') {
      console.error('Network error:', error);
    } else {
      console.error('Request failed:', error);
    }

    throw error; // Re-throw for caller to handle
  }
}
```

### 3. Use Promise.all for Parallel Operations

```javascript
// ✅ Good - parallel execution
async function loadPage() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(),
    fetchPosts(),
    fetchComments()
  ]);

  renderPage({ user, posts, comments });
}
```

### 4. Use Promise.allSettled When Some Failures Are OK

```javascript
// ✅ Good - handle partial failures
async function loadOptionalData() {
  const results = await Promise.allSettled([
    fetchCriticalData(),
    fetchOptionalAds(),
    fetchOptionalRecommendations()
  ]);

  const critical = results[0].status === 'fulfilled' ? results[0].value : null;
  const ads = results[1].status === 'fulfilled' ? results[1].value : [];
  const recommendations = results[2].status === 'fulfilled' ? results[2].value : [];

  return { critical, ads, recommendations };
}
```

### 5. Don't Forget Top-Level Error Handlers

```javascript
// ✅ Good - catch unhandled promise rejections
window.addEventListener('unhandledrejection', (event) => {
  console.error('Unhandled promise rejection:', event.reason);
  // Log to error tracking service
});
```

### 6. Use Named Functions for Better Stack Traces

```javascript
// ❌ Anonymous - harder to debug
const data = await fetch('/api/data').then(r => r.json());

// ✅ Named - better stack traces
async function fetchData() {
  const response = await fetch('/api/data');
  return response.json();
}

const data = await fetchData();
```

---

## 🎓 Summary

**Key Takeaways:**

1. **Promises have 3 states:**
   - Pending → Fulfilled or Rejected
   - Once settled, state never changes

2. **Promise Methods:**
   - `.then()` - handle success
   - `.catch()` - handle errors
   - `.finally()` - always runs
   - Chains allow sequential async operations

3. **Static Methods:**
   - `Promise.all()` - all must succeed
   - `Promise.allSettled()` - wait for all (even failures)
   - `Promise.race()` - first to settle wins
   - `Promise.any()` - first to fulfill wins

4. **async/await:**
   - Cleaner syntax for promises
   - `async` function always returns promise
   - `await` pauses until promise settles
   - Use `try/catch` for error handling

5. **Event Loop Integration:**
   - Promises use microtask queue
   - Microtasks run BEFORE callback queue
   - Higher priority than setTimeout

6. **Best Practices:**
   - Prefer async/await over .then()
   - Always handle errors
   - Use Promise.all for parallel ops
   - Don't mix styles (async/await vs .then)
   - Sequential vs parallel awareness

7. **Common Patterns:**
   - Parallel execution with Promise.all
   - Timeout with Promise.race
   - Fallbacks with Promise.any
   - Partial failures with Promise.allSettled

---

## 🚀 Interactive Visualization

Open `index.html` to see how promises interact with the Event Loop's microtask queue!

## 📚 Related Topics

- [Event Loop](../event-loop/README.md) - How promises use the microtask queue
- [Closures](../closures/README.md) - How promise callbacks capture variables
- [Callbacks](../callbacks/README.md) - What promises replaced
- [Error Handling](../error-handling/README.md) - Comprehensive error strategies

---

**Created**: 2025-10-21
**Purpose**: Comprehensive guide to JavaScript Promises and async/await
**Note**: Promises revolutionized async JavaScript - master them to write modern, maintainable code!
