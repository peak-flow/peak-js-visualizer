# Iterators & Generators

> Understanding iteration protocols and generator functions for lazy evaluation and custom iteration

---

## 📋 Quick Reference

### Iterator Protocol

| Requirement | Description |
|-------------|-------------|
| **next() method** | Returns `{value: any, done: boolean}` |
| **value** | Current iteration value |
| **done** | `true` when iteration complete, `false` otherwise |

### Generator Syntax

| Feature | Syntax | Description |
|---------|--------|-------------|
| **Generator Function** | `function* gen() {}` | Creates generator (note the `*`) |
| **Yield** | `yield value` | Pause and return value |
| **Yield Delegation** | `yield* iterable` | Delegate to another generator/iterable |
| **Return** | `return value` | End generator with final value |
| **Calling** | `const g = gen()` | Returns generator object (not executed) |
| **Next** | `g.next()` | Resume execution, get next value |
| **Sending Values** | `g.next(value)` | Send value back to generator |
| **Throw** | `g.throw(error)` | Throw error into generator |
| **Return** | `g.return(value)` | Force generator to return |

### Async Generators

| Feature | Syntax |
|---------|--------|
| **Async Generator** | `async function* gen() {}` |
| **Await in Generator** | `yield await promise` |
| **For-await-of** | `for await (const item of asyncGen()) {}` |

---

## 🎯 What Are Iterators?

**An iterator is an object that defines a sequence and provides a way to access items one at a time.**

### The Iterator Protocol:

An object is an iterator when it implements a `next()` method that returns:
```javascript
{
  value: any,    // The current value
  done: boolean  // true when sequence is complete
}
```

### Built-in Iterables:

Many JavaScript objects are already iterable:

```javascript
// Arrays
const arr = [1, 2, 3];
for (const item of arr) {
  console.log(item); // 1, 2, 3
}

// Strings
const str = 'ABC';
for (const char of str) {
  console.log(char); // 'A', 'B', 'C'
}

// Maps
const map = new Map([['a', 1], ['b', 2]]);
for (const [key, value] of map) {
  console.log(key, value); // 'a' 1, 'b' 2
}

// Sets
const set = new Set([1, 2, 3]);
for (const item of set) {
  console.log(item); // 1, 2, 3
}

// NodeList (DOM)
const elements = document.querySelectorAll('div');
for (const el of elements) {
  console.log(el);
}
```

---

## 🔄 Creating Custom Iterators

### Manual Iterator Implementation:

```javascript
// Range iterator (like Python's range)
function range(start, end) {
  let current = start;

  return {
    // Iterator protocol: must have next() method
    next() {
      if (current < end) {
        return { value: current++, done: false };
      } else {
        return { value: undefined, done: true };
      }
    }
  };
}

// Usage
const numbers = range(1, 5);
console.log(numbers.next()); // { value: 1, done: false }
console.log(numbers.next()); // { value: 2, done: false }
console.log(numbers.next()); // { value: 3, done: false }
console.log(numbers.next()); // { value: 4, done: false }
console.log(numbers.next()); // { value: undefined, done: true }
```

### Making Objects Iterable:

**To make an object work with `for...of`, implement the `[Symbol.iterator]` method:**

```javascript
const range = {
  start: 1,
  end: 5,

  // Symbol.iterator makes object iterable
  [Symbol.iterator]() {
    let current = this.start;
    const end = this.end;

    return {
      next() {
        if (current < end) {
          return { value: current++, done: false };
        } else {
          return { done: true };
        }
      }
    };
  }
};

// Now works with for...of!
for (const num of range) {
  console.log(num); // 1, 2, 3, 4
}

// Also works with spread operator
const arr = [...range];
console.log(arr); // [1, 2, 3, 4]

// And array destructuring
const [first, second, ...rest] = range;
console.log(first, second, rest); // 1 2 [3, 4]
```

---

## ⭐ Generator Functions

**Generators are functions that can be paused and resumed, making it easy to create iterators.**

### Basic Generator:

```javascript
// Generator function (note the *)
function* simpleGenerator() {
  yield 1;
  yield 2;
  yield 3;
}

// Calling a generator returns a generator object
const gen = simpleGenerator();

// Generator object is an iterator
console.log(gen.next()); // { value: 1, done: false }
console.log(gen.next()); // { value: 2, done: false }
console.log(gen.next()); // { value: 3, done: false }
console.log(gen.next()); // { value: undefined, done: true }

// Works with for...of
for (const value of simpleGenerator()) {
  console.log(value); // 1, 2, 3
}
```

### Generator Syntax Variations:

```javascript
// Function declaration
function* gen() { yield 1; }

// Function expression
const gen = function*() { yield 1; };

// Method in object
const obj = {
  *gen() { yield 1; }
};

// Method in class
class MyClass {
  *gen() { yield 1; }
}

// Arrow functions CANNOT be generators!
const gen = *() => { yield 1; }; // ❌ SyntaxError!
```

### Yield Keyword:

**`yield` pauses the generator and returns a value:**

```javascript
function* countToThree() {
  console.log('Start');

  yield 1;
  console.log('After first yield');

  yield 2;
  console.log('After second yield');

  yield 3;
  console.log('After third yield');
}

const gen = countToThree();

console.log('Calling next()');
console.log(gen.next()); // Logs: "Start", returns { value: 1, done: false }

console.log('Calling next()');
console.log(gen.next()); // Logs: "After first yield", returns { value: 2, done: false }

console.log('Calling next()');
console.log(gen.next()); // Logs: "After second yield", returns { value: 3, done: false }

console.log('Calling next()');
console.log(gen.next()); // Logs: "After third yield", returns { value: undefined, done: true }
```

### Infinite Generators:

```javascript
// Infinite sequence generator
function* infiniteSequence() {
  let i = 0;
  while (true) {
    yield i++;
  }
}

const gen = infiniteSequence();
console.log(gen.next().value); // 0
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
// Can keep calling forever!

// Take only what you need
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}

// Get first 10 Fibonacci numbers
const fibs = [];
const fibGen = fibonacci();
for (let i = 0; i < 10; i++) {
  fibs.push(fibGen.next().value);
}
console.log(fibs); // [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

---

## 💬 Two-Way Communication

### Sending Values into Generator:

**The value passed to `next()` becomes the result of the `yield` expression:**

```javascript
function* twoWayGenerator() {
  console.log('Started');

  const x = yield 'What is x?';
  console.log('x =', x);

  const y = yield 'What is y?';
  console.log('y =', y);

  return x + y;
}

const gen = twoWayGenerator();

console.log(gen.next());     // { value: 'What is x?', done: false }
                             // (first next() starts generator)

console.log(gen.next(10));   // Logs "x = 10"
                             // { value: 'What is y?', done: false }

console.log(gen.next(20));   // Logs "y = 20"
                             // { value: 30, done: true }
```

**Important:** The first `next()` starts the generator (no value needed). Subsequent `next(value)` calls send values.

### Throwing Errors into Generator:

```javascript
function* errorHandlingGen() {
  try {
    const value = yield 'Ready';
    console.log('Received:', value);
  } catch (error) {
    console.log('Caught error:', error.message);
  }

  yield 'Done';
}

const gen = errorHandlingGen();

console.log(gen.next());                    // { value: 'Ready', done: false }
console.log(gen.throw(new Error('Boom!'))); // Logs: "Caught error: Boom!"
                                            // { value: 'Done', done: false }
console.log(gen.next());                    // { value: undefined, done: true }
```

### Early Return:

```javascript
function* cancelableGen() {
  try {
    yield 1;
    yield 2;
    yield 3;
  } finally {
    console.log('Cleanup!');
  }
}

const gen = cancelableGen();

console.log(gen.next());       // { value: 1, done: false }
console.log(gen.return(999));  // Logs "Cleanup!"
                               // { value: 999, done: true }
console.log(gen.next());       // { value: undefined, done: true }
```

---

## 🔗 Yield Delegation (yield*)

**Delegate iteration to another generator or iterable:**

```javascript
function* gen1() {
  yield 1;
  yield 2;
}

function* gen2() {
  yield 'a';
  yield* gen1();  // Delegate to gen1
  yield 'b';
}

const gen = gen2();
console.log([...gen]); // ['a', 1, 2, 'b']

// Works with any iterable
function* delegateToArray() {
  yield 'start';
  yield* [1, 2, 3];  // Delegate to array
  yield 'end';
}

console.log([...delegateToArray()]); // ['start', 1, 2, 3, 'end']

// Delegate to string
function* chars(str) {
  yield* str;  // Iterates over each character
}

console.log([...chars('ABC')]); // ['A', 'B', 'C']
```

### Recursive Generators:

```javascript
// Tree traversal with yield*
function* traverseTree(node) {
  yield node.value;

  if (node.children) {
    for (const child of node.children) {
      yield* traverseTree(child); // Recursive delegation
    }
  }
}

const tree = {
  value: 1,
  children: [
    {
      value: 2,
      children: [
        { value: 4 },
        { value: 5 }
      ]
    },
    { value: 3 }
  ]
};

console.log([...traverseTree(tree)]); // [1, 2, 4, 5, 3]
```

---

## ⏱️ Async Generators

**Combine async/await with generators for asynchronous iteration:**

```javascript
// Async generator function
async function* asyncGenerator() {
  yield await Promise.resolve(1);
  yield await Promise.resolve(2);
  yield await Promise.resolve(3);
}

// Consume with for-await-of
async function consume() {
  for await (const value of asyncGenerator()) {
    console.log(value); // 1, 2, 3
  }
}

consume();
```

### Practical Example - Paginated API:

```javascript
async function* fetchPages(url) {
  let page = 1;
  let hasMore = true;

  while (hasMore) {
    const response = await fetch(`${url}?page=${page}`);
    const data = await response.json();

    yield data.items;

    hasMore = data.hasMore;
    page++;
  }
}

// Usage
async function loadAllData() {
  for await (const items of fetchPages('/api/users')) {
    console.log('Loaded page:', items);
    // Process each page as it arrives
  }
}
```

### Async Generator with Streams:

```javascript
async function* readLines(stream) {
  let buffer = '';

  for await (const chunk of stream) {
    buffer += chunk;
    const lines = buffer.split('\n');
    buffer = lines.pop(); // Keep incomplete line

    for (const line of lines) {
      yield line;
    }
  }

  if (buffer) {
    yield buffer; // Yield final line
  }
}

// Usage
async function processFile(stream) {
  for await (const line of readLines(stream)) {
    console.log('Line:', line);
  }
}
```

---

## 💼 Practical Use Cases

### 1. Lazy Evaluation:

```javascript
// Generate large dataset without storing in memory
function* largeDataset() {
  for (let i = 0; i < 1000000; i++) {
    yield { id: i, data: `Item ${i}` };
  }
}

// Only generate what's needed
function findItem(id) {
  for (const item of largeDataset()) {
    if (item.id === id) {
      return item; // Stops generating early!
    }
  }
}

console.log(findItem(42)); // Only generates 43 items!
```

### 2. ID Generator:

```javascript
function* idGenerator() {
  let id = 1;
  while (true) {
    yield id++;
  }
}

const ids = idGenerator();
console.log(ids.next().value); // 1
console.log(ids.next().value); // 2
console.log(ids.next().value); // 3

// Unique ID generator with prefix
function* createIdGenerator(prefix = 'id') {
  let count = 0;
  while (true) {
    yield `${prefix}-${count++}`;
  }
}

const userIds = createIdGenerator('user');
const postIds = createIdGenerator('post');

console.log(userIds.next().value); // "user-0"
console.log(postIds.next().value); // "post-0"
console.log(userIds.next().value); // "user-1"
```

### 3. Iterator Combinators:

```javascript
// take - take first n items
function* take(iterable, n) {
  let count = 0;
  for (const item of iterable) {
    if (count++ >= n) break;
    yield item;
  }
}

// filter - filter items
function* filter(iterable, predicate) {
  for (const item of iterable) {
    if (predicate(item)) {
      yield item;
    }
  }
}

// map - transform items
function* map(iterable, fn) {
  for (const item of iterable) {
    yield fn(item);
  }
}

// chain - combine iterables
function* chain(...iterables) {
  for (const iterable of iterables) {
    yield* iterable;
  }
}

// Usage
const numbers = function*() {
  let i = 0;
  while (true) yield i++;
}();

const result = take(
  map(
    filter(numbers, n => n % 2 === 0),
    n => n * 2
  ),
  5
);

console.log([...result]); // [0, 4, 8, 12, 16]
```

### 4. State Machine:

```javascript
function* trafficLight() {
  while (true) {
    yield 'red';
    yield 'yellow';
    yield 'green';
  }
}

const light = trafficLight();
console.log(light.next().value); // "red"
console.log(light.next().value); // "yellow"
console.log(light.next().value); // "green"
console.log(light.next().value); // "red" (cycles)
```

### 5. Batch Processing:

```javascript
function* batch(iterable, size) {
  let chunk = [];

  for (const item of iterable) {
    chunk.push(item);

    if (chunk.length === size) {
      yield chunk;
      chunk = [];
    }
  }

  if (chunk.length > 0) {
    yield chunk; // Yield remaining items
  }
}

// Process array in batches of 3
const numbers = [1, 2, 3, 4, 5, 6, 7, 8];

for (const group of batch(numbers, 3)) {
  console.log(group);
  // [1, 2, 3]
  // [4, 5, 6]
  // [7, 8]
}
```

### 6. Permutations Generator:

```javascript
function* permutations(arr) {
  if (arr.length <= 1) {
    yield arr;
    return;
  }

  for (let i = 0; i < arr.length; i++) {
    const rest = [...arr.slice(0, i), ...arr.slice(i + 1)];

    for (const perm of permutations(rest)) {
      yield [arr[i], ...perm];
    }
  }
}

const perms = [...permutations([1, 2, 3])];
console.log(perms);
// [[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]]
```

### 7. Rate Limiting:

```javascript
async function* rateLimiter(iterable, maxPerSecond) {
  const delay = 1000 / maxPerSecond;

  for (const item of iterable) {
    yield item;
    await new Promise(resolve => setTimeout(resolve, delay));
  }
}

// Limit API calls to 2 per second
async function makeApiCalls(urls) {
  for await (const url of rateLimiter(urls, 2)) {
    const response = await fetch(url);
    console.log('Fetched:', url);
  }
}
```

---

## ⚠️ Common Pitfalls

### 1. Forgetting to Call next() First:

```javascript
function* gen() {
  const x = yield 'First';
  console.log('Received:', x);
}

const g = gen();

// ❌ Wrong - first next() can't send value
g.next(100); // { value: 'First', done: false }
             // x is undefined! (first next() just starts)

// ✅ Correct
const g2 = gen();
g2.next();     // Start generator
g2.next(100);  // Send value to yield
```

### 2. Generator Functions Must Have `*`:

```javascript
// ❌ Regular function, not generator
function gen() {
  yield 1; // SyntaxError!
}

// ✅ Generator function
function* gen() {
  yield 1;
}
```

### 3. Return Ends Generator:

```javascript
function* gen() {
  yield 1;
  return 2; // Ends generator
  yield 3;  // Never reached!
}

const g = gen();
console.log(g.next()); // { value: 1, done: false }
console.log(g.next()); // { value: 2, done: true } ⚠️
console.log(g.next()); // { value: undefined, done: true }

// return value is lost in for...of!
console.log([...gen()]); // [1] (not [1, 2])
```

### 4. Generators Are Not Reusable:

```javascript
function* gen() {
  yield 1;
  yield 2;
}

const g = gen();
console.log([...g]); // [1, 2]
console.log([...g]); // [] ⚠️ (generator exhausted!)

// ✅ Create new generator each time
const g1 = gen();
const g2 = gen();
console.log([...g1]); // [1, 2]
console.log([...g2]); // [1, 2]
```

### 5. yield* Only Works with Iterables:

```javascript
function* gen() {
  yield* 123; // ❌ TypeError: 123 is not iterable
}

// ✅ Must be iterable
function* gen() {
  yield* [1, 2, 3];
  yield* 'ABC';
  yield* new Set([4, 5, 6]);
}
```

### 6. Arrow Functions Can't Be Generators:

```javascript
// ❌ SyntaxError
const gen = *() => {
  yield 1;
};

// ✅ Use function* instead
const gen = function*() {
  yield 1;
};
```

### 7. Infinite Generators with Spread:

```javascript
function* infinite() {
  let i = 0;
  while (true) yield i++;
}

// ❌ NEVER DO THIS - infinite loop!
const arr = [...infinite()];

// ✅ Use take() or limit manually
function* take(gen, n) {
  let count = 0;
  for (const val of gen) {
    if (count++ >= n) break;
    yield val;
  }
}

const arr = [...take(infinite(), 10)]; // ✅ Safe
```

---

## 💡 Best Practices

### 1. Use Generators for Lazy Sequences:

```javascript
// ✅ Lazy - only generates what's needed
function* range(start, end) {
  for (let i = start; i < end; i++) {
    yield i;
  }
}

// ❌ Eager - creates entire array in memory
function range(start, end) {
  const arr = [];
  for (let i = start; i < end; i++) {
    arr.push(i);
  }
  return arr;
}
```

### 2. Use yield* for Composition:

```javascript
// ✅ Clean with yield*
function* all() {
  yield* part1();
  yield* part2();
}

// ❌ Manual iteration
function* all() {
  for (const item of part1()) {
    yield item;
  }
  for (const item of part2()) {
    yield item;
  }
}
```

### 3. Use Async Generators for Async Streams:

```javascript
// ✅ Async generator for streaming data
async function* fetchUsers() {
  let page = 1;
  while (true) {
    const users = await fetch(`/api/users?page=${page++}`);
    if (users.length === 0) break;
    yield* users;
  }
}

// ❌ Load everything at once
async function fetchUsers() {
  const allUsers = [];
  let page = 1;
  while (true) {
    const users = await fetch(`/api/users?page=${page++}`);
    if (users.length === 0) break;
    allUsers.push(...users);
  }
  return allUsers;
}
```

### 4. Document Generator Behavior:

```javascript
/**
 * Generates Fibonacci numbers indefinitely.
 * @yields {number} The next Fibonacci number
 * @example
 * const fib = fibonacci();
 * fib.next().value; // 0
 * fib.next().value; // 1
 * fib.next().value; // 1
 */
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}
```

### 5. Use try/finally for Cleanup:

```javascript
function* withResource() {
  const resource = acquire();

  try {
    yield resource;
  } finally {
    // Always cleanup, even if generator is abandoned
    resource.release();
  }
}
```

### 6. Prefer Generators Over Complex Iterators:

```javascript
// ❌ Complex manual iterator
const range = {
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

// ✅ Simple generator
function* range(start, end) {
  for (let i = start; i < end; i++) {
    yield i;
  }
}
```

---

## 📚 Summary

### Key Takeaways:

1. **Iterators**:
   - Objects with `next()` method returning `{value, done}`
   - `Symbol.iterator` makes objects work with `for...of`
   - Many built-in objects are iterable (arrays, strings, maps, sets)

2. **Generators**:
   - Functions with `function*` syntax
   - Use `yield` to pause and return values
   - Return generator objects (which are iterators)
   - Lazy evaluation - values generated on demand

3. **Two-Way Communication**:
   - `next(value)` sends values into generator
   - `throw(error)` throws errors into generator
   - `return(value)` forces early completion

4. **Yield Delegation**:
   - `yield*` delegates to another iterable/generator
   - Useful for composition and recursion

5. **Async Generators**:
   - `async function*` for asynchronous iteration
   - `for await...of` to consume async generators
   - Perfect for streaming data

6. **Use Cases**:
   - Lazy sequences (infinite iterators)
   - ID generators
   - Iterator combinators (map, filter, take)
   - State machines
   - Batch processing
   - Rate limiting
   - Streaming data

7. **Common Pitfalls**:
   - First `next()` starts generator (can't send value)
   - `return` ends generator (value lost in `for...of`)
   - Generators not reusable (must create new instance)
   - Arrow functions can't be generators
   - Don't spread infinite generators

8. **Best Practices**:
   - Use for lazy sequences
   - Use `yield*` for composition
   - Use async generators for streams
   - Document behavior
   - Use try/finally for cleanup
   - Prefer generators over manual iterators

---

## 🔗 Related Topics

- **[Destructuring](../destructuring/)** - Works with iterables
- **[Promises & Async/Await](../../01-javascript-fundamentals/promises/)** - Used in async generators
- **[Higher-Order Functions](../../01-javascript-fundamentals/higher-order-functions/)** - Iterator combinators
- **[Closures](../../01-javascript-fundamentals/closures/)** - Generators use closures for state

---

**Next Topic:** [Symbols](../symbols/) →
