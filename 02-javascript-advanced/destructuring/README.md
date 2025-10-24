# Destructuring

> Unpacking values from arrays and properties from objects into distinct variables

---

## 📋 Quick Reference

### Array Destructuring

| Pattern | Syntax | Result |
|---------|--------|--------|
| **Basic** | `const [a, b] = [1, 2]` | `a=1, b=2` |
| **Skip items** | `const [a, , c] = [1, 2, 3]` | `a=1, c=3` |
| **Rest** | `const [first, ...rest] = [1, 2, 3, 4]` | `first=1, rest=[2,3,4]` |
| **Default** | `const [a = 5] = []` | `a=5` |
| **Swap** | `[a, b] = [b, a]` | Swaps values |
| **Nested** | `const [a, [b, c]] = [1, [2, 3]]` | `a=1, b=2, c=3` |

### Object Destructuring

| Pattern | Syntax | Result |
|---------|--------|--------|
| **Basic** | `const {name, age} = obj` | Extract properties |
| **Rename** | `const {name: userName} = obj` | `userName=obj.name` |
| **Default** | `const {name = 'Guest'} = {}` | `name='Guest'` |
| **Rest** | `const {name, ...rest} = obj` | Extract rest properties |
| **Nested** | `const {address: {city}} = obj` | Extract nested property |
| **Computed** | `const {[key]: value} = obj` | Dynamic property |

---

## 🎯 What Is Destructuring?

**Destructuring is a convenient way to extract values from arrays or properties from objects into separate variables.**

### Without Destructuring (The Old Way):

```javascript
// Arrays
const numbers = [1, 2, 3];
const first = numbers[0];
const second = numbers[1];
const third = numbers[2];

// Objects
const user = { name: 'Alice', age: 30, city: 'NYC' };
const name = user.name;
const age = user.age;
const city = user.city;
```

### With Destructuring (The Modern Way):

```javascript
// Arrays
const numbers = [1, 2, 3];
const [first, second, third] = numbers;

// Objects
const user = { name: 'Alice', age: 30, city: 'NYC' };
const { name, age, city } = user;
```

---

## 📦 Array Destructuring

### Basic Array Destructuring:

```javascript
const colors = ['red', 'green', 'blue'];

// Destructure into variables
const [first, second, third] = colors;

console.log(first);   // "red"
console.log(second);  // "green"
console.log(third);   // "blue"

// Works with any iterable
const [a, b, c] = 'abc';
console.log(a, b, c); // "a" "b" "c"

const [x, y] = new Set([1, 2, 3]);
console.log(x, y);    // 1 2
```

### Skipping Items:

```javascript
const numbers = [1, 2, 3, 4, 5];

// Skip items with empty slots
const [first, , third, , fifth] = numbers;

console.log(first);  // 1
console.log(third);  // 3
console.log(fifth);  // 5

// Get first and last
const [head, , , , tail] = numbers;
console.log(head, tail); // 1 5
```

### Rest Pattern (...):

```javascript
const numbers = [1, 2, 3, 4, 5];

// Rest collects remaining items
const [first, second, ...rest] = numbers;

console.log(first);   // 1
console.log(second);  // 2
console.log(rest);    // [3, 4, 5]

// Rest must be last
const [a, ...middle, last] = numbers; // ❌ SyntaxError!

// Get all but first
const [, ...tail] = numbers;
console.log(tail);    // [2, 3, 4, 5]
```

### Default Values:

```javascript
// Default values for missing items
const [a = 1, b = 2, c = 3] = [10, 20];

console.log(a); // 10 (provided)
console.log(b); // 20 (provided)
console.log(c); // 3  (default used)

// Only undefined triggers default
const [x = 5] = [null];
console.log(x); // null ⚠️ (not undefined, so default not used)

const [y = 5] = [undefined];
console.log(y); // 5 ✅ (undefined triggers default)

// Default can be expression
const [value = getValue()] = [];
// getValue() only called if array is empty
```

### Nested Array Destructuring:

```javascript
const nested = [1, [2, 3], 4];

// Destructure nested arrays
const [a, [b, c], d] = nested;

console.log(a); // 1
console.log(b); // 2
console.log(c); // 3
console.log(d); // 4

// Complex nesting
const matrix = [[1, 2], [3, 4], [5, 6]];
const [[a1, a2], [b1, b2], [c1, c2]] = matrix;

console.log(a1, a2); // 1 2
console.log(b1, b2); // 3 4
console.log(c1, c2); // 5 6
```

### Swapping Variables:

```javascript
let a = 1;
let b = 2;

// Swap without temp variable!
[a, b] = [b, a];

console.log(a); // 2
console.log(b); // 1

// Rotate three variables
let x = 1, y = 2, z = 3;
[x, y, z] = [z, x, y];
console.log(x, y, z); // 3 1 2
```

### Function Return Values:

```javascript
function getCoordinates() {
  return [40.7128, -74.0060];
}

const [latitude, longitude] = getCoordinates();
console.log(latitude);  // 40.7128
console.log(longitude); // -74.0060

// Ignore values you don't need
const [lat] = getCoordinates();
console.log(lat); // 40.7128
```

---

## 📋 Object Destructuring

### Basic Object Destructuring:

```javascript
const user = {
  name: 'Alice',
  age: 30,
  city: 'NYC'
};

// Extract properties
const { name, age, city } = user;

console.log(name); // "Alice"
console.log(age);  // 30
console.log(city); // "NYC"

// Order doesn't matter!
const { city: c, name: n, age: a } = user;
console.log(c, n, a); // "NYC" "Alice" 30
```

### Renaming Variables:

```javascript
const user = {
  name: 'Alice',
  age: 30
};

// Rename while destructuring
const { name: userName, age: userAge } = user;

console.log(userName); // "Alice"
console.log(userAge);  // 30
console.log(name);     // ReferenceError! (name doesn't exist)

// Useful for avoiding conflicts
function printUser() {
  const name = 'Global';
  const user = { name: 'Alice' };

  const { name: userName } = user;
  console.log(name);     // "Global"
  console.log(userName); // "Alice"
}
```

### Default Values:

```javascript
const user = {
  name: 'Alice'
};

// Default values for missing properties
const { name, age = 18, city = 'Unknown' } = user;

console.log(name);  // "Alice" (exists)
console.log(age);   // 18 (default)
console.log(city);  // "Unknown" (default)

// Combine renaming + defaults
const { name: userName = 'Guest', age: userAge = 0 } = {};

console.log(userName); // "Guest"
console.log(userAge);  // 0

// Only undefined triggers default
const { count = 5 } = { count: null };
console.log(count); // null ⚠️ (not undefined)
```

### Rest Properties:

```javascript
const user = {
  name: 'Alice',
  age: 30,
  city: 'NYC',
  country: 'USA',
  email: 'alice@example.com'
};

// Extract some, collect rest
const { name, age, ...rest } = user;

console.log(name);  // "Alice"
console.log(age);   // 30
console.log(rest);  // { city: 'NYC', country: 'USA', email: 'alice@...' }

// Useful for removing properties
const { password, ...publicUser } = {
  name: 'Alice',
  email: 'alice@example.com',
  password: 'secret123'
};

console.log(publicUser); // { name: 'Alice', email: 'alice@...' }
// Password excluded!
```

### Nested Object Destructuring:

```javascript
const user = {
  name: 'Alice',
  age: 30,
  address: {
    city: 'NYC',
    state: 'NY',
    zip: '10001'
  }
};

// Destructure nested objects
const {
  name,
  address: { city, state, zip }
} = user;

console.log(name);  // "Alice"
console.log(city);  // "NYC"
console.log(state); // "NY"
console.log(zip);   // "10001"

// Note: 'address' variable is NOT created
console.log(address); // ReferenceError!

// To get both parent and nested:
const {
  address,
  address: { city: cityName }
} = user;

console.log(address);  // { city: 'NYC', state: 'NY', zip: '10001' }
console.log(cityName); // "NYC"
```

### Computed Property Names:

```javascript
const key = 'name';
const user = { name: 'Alice', age: 30 };

// Use computed property
const { [key]: value } = user;

console.log(value); // "Alice"

// Dynamic extraction
function getProperty(obj, propName) {
  const { [propName]: value } = obj;
  return value;
}

console.log(getProperty(user, 'age')); // 30
```

---

## 🔧 Function Parameters

### Array Destructuring in Parameters:

```javascript
// Without destructuring
function printCoordinates(coords) {
  console.log(`Lat: ${coords[0]}, Lng: ${coords[1]}`);
}

// With destructuring
function printCoordinates([lat, lng]) {
  console.log(`Lat: ${lat}, Lng: ${lng}`);
}

printCoordinates([40.7128, -74.0060]);
// "Lat: 40.7128, Lng: -74.0060"

// With defaults
function printCoordinates([lat = 0, lng = 0] = []) {
  console.log(`Lat: ${lat}, Lng: ${lng}`);
}

printCoordinates();           // "Lat: 0, Lng: 0"
printCoordinates([40.7128]);  // "Lat: 40.7128, Lng: 0"
```

### Object Destructuring in Parameters:

```javascript
// Without destructuring
function createUser(options) {
  const name = options.name;
  const age = options.age || 18;
  const role = options.role || 'user';
  // ...
}

// With destructuring
function createUser({ name, age = 18, role = 'user' }) {
  console.log(`Name: ${name}, Age: ${age}, Role: ${role}`);
}

createUser({ name: 'Alice' });
// "Name: Alice, Age: 18, Role: user"

createUser({ name: 'Bob', age: 25, role: 'admin' });
// "Name: Bob, Age: 25, Role: admin"

// With defaults for missing object
function createUser({ name, age = 18 } = {}) {
  console.log(`Name: ${name}, Age: ${age}`);
}

createUser();                  // "Name: undefined, Age: 18"
createUser({ name: 'Alice' }); // "Name: Alice, Age: 18"
```

### Nested Destructuring in Parameters:

```javascript
function printUser({ name, address: { city, state } }) {
  console.log(`${name} from ${city}, ${state}`);
}

const user = {
  name: 'Alice',
  address: {
    city: 'NYC',
    state: 'NY'
  }
};

printUser(user); // "Alice from NYC, NY"

// With defaults for missing nested
function printUser({
  name = 'Guest',
  address: { city = 'Unknown', state = 'Unknown' } = {}
} = {}) {
  console.log(`${name} from ${city}, ${state}`);
}

printUser(); // "Guest from Unknown, Unknown"
```

### Rest in Parameters:

```javascript
// Collect remaining arguments
function logUser({ name, age, ...rest }) {
  console.log(`Name: ${name}, Age: ${age}`);
  console.log('Other properties:', rest);
}

logUser({
  name: 'Alice',
  age: 30,
  city: 'NYC',
  country: 'USA',
  email: 'alice@example.com'
});
// Name: Alice, Age: 30
// Other properties: { city: 'NYC', country: 'USA', email: '...' }
```

---

## 🔄 Mixed Destructuring

### Objects with Arrays:

```javascript
const data = {
  name: 'Alice',
  scores: [95, 87, 92]
};

// Destructure object, then array
const { name, scores: [test1, test2, test3] } = data;

console.log(name);  // "Alice"
console.log(test1); // 95
console.log(test2); // 87
console.log(test3); // 92
```

### Arrays with Objects:

```javascript
const users = [
  { name: 'Alice', age: 30 },
  { name: 'Bob', age: 25 },
  { name: 'Charlie', age: 35 }
];

// Destructure array, then objects
const [
  { name: name1, age: age1 },
  { name: name2, age: age2 }
] = users;

console.log(name1, age1); // "Alice" 30
console.log(name2, age2); // "Bob" 25

// Common: map with destructuring
const names = users.map(({ name }) => name);
console.log(names); // ["Alice", "Bob", "Charlie"]
```

### Complex Nesting:

```javascript
const data = {
  user: {
    name: 'Alice',
    contacts: [
      { type: 'email', value: 'alice@example.com' },
      { type: 'phone', value: '555-1234' }
    ]
  }
};

// Deep destructuring
const {
  user: {
    name,
    contacts: [
      { value: email },
      { value: phone }
    ]
  }
} = data;

console.log(name);  // "Alice"
console.log(email); // "alice@example.com"
console.log(phone); // "555-1234"
```

---

## 💼 Practical Use Cases

### 1. React Component Props:

```javascript
// Without destructuring
function UserCard(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.email}</p>
      <p>{props.age}</p>
    </div>
  );
}

// With destructuring
function UserCard({ name, email, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
      <p>{age}</p>
    </div>
  );
}
```

### 2. Extracting from API Responses:

```javascript
async function fetchUser(id) {
  const response = await fetch(`/api/users/${id}`);
  const { data, status, message } = await response.json();

  if (status === 'error') {
    throw new Error(message);
  }

  return data;
}

// Extract specific fields
async function getUserName(id) {
  const { data: { name, email } } = await fetchUserData(id);
  return { name, email };
}
```

### 3. Swapping Values:

```javascript
// Sort array in-place
function bubbleSort(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]]; // Swap!
      }
    }
  }
  return arr;
}
```

### 4. Extracting Config Options:

```javascript
function initializeApp(config) {
  const {
    apiUrl = 'https://api.example.com',
    timeout = 5000,
    retries = 3,
    debug = false,
    ...additionalOptions
  } = config || {};

  console.log('API URL:', apiUrl);
  console.log('Timeout:', timeout);
  console.log('Additional options:', additionalOptions);
}
```

### 5. Iterating with Destructuring:

```javascript
const users = [
  { name: 'Alice', age: 30 },
  { name: 'Bob', age: 25 },
  { name: 'Charlie', age: 35 }
];

// forEach with destructuring
users.forEach(({ name, age }) => {
  console.log(`${name} is ${age} years old`);
});

// for...of with destructuring
for (const { name, age } of users) {
  console.log(`${name}: ${age}`);
}

// Object.entries() with destructuring
const obj = { a: 1, b: 2, c: 3 };
for (const [key, value] of Object.entries(obj)) {
  console.log(`${key} = ${value}`);
}
```

### 6. Importing Modules:

```javascript
// Named imports are destructuring!
import { useState, useEffect } from 'react';
import { map, filter, reduce } from 'lodash';

// Renaming
import { default as React, useState as useStateHook } from 'react';
```

---

## ⚠️ Common Pitfalls

### 1. Property Name Must Match:

```javascript
const user = { name: 'Alice', age: 30 };

// ❌ userName doesn't exist in object
const { userName } = user;
console.log(userName); // undefined

// ✅ Use correct property name
const { name } = user;
console.log(name); // "Alice"

// ✅ Or rename
const { name: userName } = user;
console.log(userName); // "Alice"
```

### 2. Destructuring null or undefined:

```javascript
// ❌ Crashes if user is null/undefined
const user = null;
const { name } = user; // TypeError!

// ✅ Provide default object
const { name } = user || {};
console.log(name); // undefined (no crash)

// ✅ Or use optional chaining
const name = user?.name;
```

### 3. Parentheses Required for Object Literals:

```javascript
let a, b;

// ❌ SyntaxError (looks like code block)
{a, b} = {a: 1, b: 2};

// ✅ Wrap in parentheses
({a, b} = {a: 1, b: 2});
console.log(a, b); // 1 2
```

### 4. Rest Must Be Last:

```javascript
const arr = [1, 2, 3, 4];

// ❌ SyntaxError
const [...rest, last] = arr;

// ✅ Rest must be last
const [first, ...rest] = arr;
console.log(first); // 1
console.log(rest);  // [2, 3, 4]
```

### 5. Default vs Falsy Values:

```javascript
const { count = 5 } = { count: 0 };
console.log(count); // 0 ⚠️ (not 5!)

const { value = 10 } = { value: null };
console.log(value); // null ⚠️ (not 10!)

// Only undefined triggers default
const { result = 20 } = { result: undefined };
console.log(result); // 20 ✅
```

### 6. Nested Destructuring Creates No Parent Variable:

```javascript
const user = {
  address: {
    city: 'NYC'
  }
};

// ❌ address variable not created
const { address: { city } } = user;
console.log(city);    // "NYC" ✅
console.log(address); // ReferenceError!

// ✅ Create both
const { address, address: { city: cityName } } = user;
console.log(address);  // { city: 'NYC' }
console.log(cityName); // "NYC"
```

### 7. Cannot Redeclare with const/let:

```javascript
let name = 'Alice';

// ❌ Cannot redeclare
const { name } = { name: 'Bob' }; // SyntaxError!

// ✅ Use different name
const { name: userName } = { name: 'Bob' };

// ✅ Or use var (but not recommended)
var { name } = { name: 'Bob' };
```

---

## 💡 Best Practices

### 1. Use Destructuring for Function Parameters:

```javascript
// ❌ Less readable
function createUser(name, age, email, role, active) {
  // Easy to mix up parameter order!
}
createUser('Alice', 30, 'alice@example.com', 'admin', true);

// ✅ More readable
function createUser({ name, age, email, role, active }) {
  // Clear what each value represents
}
createUser({
  name: 'Alice',
  age: 30,
  email: 'alice@example.com',
  role: 'admin',
  active: true
});
```

### 2. Provide Defaults for Optional Properties:

```javascript
// ✅ Clear defaults
function fetchData({ url, method = 'GET', timeout = 5000, headers = {} } = {}) {
  // All optional properties have sensible defaults
}
```

### 3. Use Rest to Exclude Properties:

```javascript
// ✅ Remove sensitive data
function publicUser(user) {
  const { password, ssn, ...publicData } = user;
  return publicData;
}
```

### 4. Extract Only What You Need:

```javascript
// ❌ Destructure everything
const { name, age, email, address, phone, job, company, ...rest } = user;

// ✅ Extract only what you need
const { name, email } = user;
```

### 5. Use Meaningful Variable Names When Renaming:

```javascript
// ❌ Cryptic rename
const { n: x, a: y } = user;

// ✅ Clear rename
const { name: userName, age: userAge } = user;
```

### 6. Don't Over-Nest:

```javascript
// ❌ Too deep, hard to read
const { a: { b: { c: { d: { e } } } } } = obj;

// ✅ Break into steps
const { a } = obj;
const { b } = a;
const { c } = b;
// ...
```

---

## 📚 Summary

### Key Takeaways:

1. **Array Destructuring**:
   - Extract values by position: `const [a, b] = [1, 2]`
   - Skip items: `const [a, , c] = [1, 2, 3]`
   - Rest: `const [first, ...rest] = arr`
   - Defaults: `const [a = 5] = []`

2. **Object Destructuring**:
   - Extract by property name: `const {name, age} = obj`
   - Rename: `const {name: userName} = obj`
   - Defaults: `const {name = 'Guest'} = {}`
   - Rest: `const {name, ...rest} = obj`

3. **Function Parameters**:
   - Destructure directly in parameters
   - Provide defaults for optional values
   - More readable than positional parameters

4. **Mixed Destructuring**:
   - Combine array and object destructuring
   - Useful for complex data structures

5. **Common Pitfalls**:
   - Property names must match
   - Can't destructure null/undefined
   - Parentheses needed for object literals in statements
   - Rest must be last
   - Only undefined triggers defaults

6. **Best Practices**:
   - Use for function parameters
   - Provide defaults
   - Extract only what you need
   - Use meaningful names when renaming
   - Don't over-nest

---

## 🔗 Related Topics

- **[ES6 Modules](../modules/)** - Named imports use destructuring syntax
- **[Rest/Spread Operators](../rest-spread/)** - Rest pattern in destructuring
- **[Variables & Data Types](../../01-javascript-fundamentals/variables/)** - Understanding variable declarations
- **[Higher-Order Functions](../../01-javascript-fundamentals/higher-order-functions/)** - Destructuring in callbacks

---

**Next Topic:** [Iterators & Generators](../iterators/) →
