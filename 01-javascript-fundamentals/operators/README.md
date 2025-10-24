# Operators & Expressions

> Understanding how JavaScript performs operations and evaluates expressions

---

## 📋 Quick Reference

### Operator Precedence (Highest to Lowest)

| Precedence | Operator | Description | Example |
|------------|----------|-------------|---------|
| **19** | `()` | Grouping | `(a + b) * c` |
| **17** | `a.b`, `a?.b` | Member access, Optional chaining | `obj.prop`, `obj?.prop` |
| **16** | `new` | Constructor call | `new Date()` |
| **15** | `a++`, `a--` | Postfix increment/decrement | `i++` |
| **14** | `!a`, `++a`, `--a`, `+a`, `-a` | Unary operators | `!true`, `++i`, `-5` |
| **13** | `**` | Exponentiation | `2 ** 3` (8) |
| **12** | `*`, `/`, `%` | Multiplication, Division, Remainder | `10 * 2`, `10 / 2`, `10 % 3` |
| **11** | `+`, `-` | Addition, Subtraction | `5 + 3`, `5 - 3` |
| **9** | `<`, `<=`, `>`, `>=` | Comparison | `5 < 10`, `5 >= 3` |
| **8** | `==`, `!=`, `===`, `!==` | Equality | `5 === 5`, `5 !== '5'` |
| **4** | `&&` | Logical AND | `true && false` |
| **3** | `\|\|` | Logical OR | `true \|\| false` |
| **3** | `??` | Nullish coalescing | `null ?? 'default'` |
| **2** | `? :` | Ternary (conditional) | `age >= 18 ? 'adult' : 'minor'` |
| **2** | `=`, `+=`, `-=`, etc. | Assignment | `x = 5`, `x += 10` |

---

## ➕ Arithmetic Operators

**Perform mathematical operations on numbers.**

```javascript
// Basic arithmetic
console.log(10 + 5);    // 15 - Addition
console.log(10 - 5);    // 5  - Subtraction
console.log(10 * 5);    // 50 - Multiplication
console.log(10 / 5);    // 2  - Division
console.log(10 % 3);    // 1  - Remainder (modulo)
console.log(2 ** 3);    // 8  - Exponentiation (2^3)

// Increment / Decrement
let x = 5;
x++;                    // x = 6 (postfix - returns old value, then increments)
++x;                    // x = 7 (prefix - increments, then returns new value)
x--;                    // x = 6 (postfix - returns old value, then decrements)
--x;                    // x = 5 (prefix - decrements, then returns new value)
```

### Prefix vs Postfix:

```javascript
// Postfix (x++) - returns OLD value, then increments
let a = 5;
let b = a++;
console.log(a);  // 6 (incremented)
console.log(b);  // 5 (old value returned)

// Prefix (++x) - increments first, then returns NEW value
let x = 5;
let y = ++x;
console.log(x);  // 6 (incremented)
console.log(y);  // 6 (new value returned)
```

### Division Edge Cases:

```javascript
console.log(10 / 2);        // 5
console.log(10 / 3);        // 3.3333333333333335 (no integer division!)
console.log(10 / 0);        // Infinity ⚠️
console.log(-10 / 0);       // -Infinity
console.log(0 / 0);         // NaN ⚠️

// Integer division (use Math.floor or Math.trunc)
console.log(Math.floor(10 / 3));  // 3
console.log(Math.trunc(10 / 3));  // 3
```

### Remainder (Modulo) Operator:

```javascript
// Remainder operator (%)
console.log(10 % 3);        // 1  (10 = 3*3 + 1)
console.log(10 % 5);        // 0  (10 = 5*2 + 0)
console.log(-10 % 3);       // -1 ⚠️ (sign of dividend)

// Common uses
// Check if even/odd
if (num % 2 === 0) {
  console.log('Even');
} else {
  console.log('Odd');
}

// Cycle through values
const colors = ['red', 'green', 'blue'];
for (let i = 0; i < 10; i++) {
  console.log(colors[i % colors.length]); // Cycles: red, green, blue, red...
}
```

---

## 🔢 Assignment Operators

**Assign values to variables.**

```javascript
let x = 10;         // Assignment

// Compound assignment operators
x += 5;             // x = x + 5  (15)
x -= 3;             // x = x - 3  (12)
x *= 2;             // x = x * 2  (24)
x /= 4;             // x = x / 4  (6)
x %= 4;             // x = x % 4  (2)
x **= 3;            // x = x ** 3 (8)

// Logical assignment (ES2021)
x ||= 10;           // x = x || 10  (assign if falsy)
x &&= 20;           // x = x && 20  (assign if truthy)
x ??= 30;           // x = x ?? 30  (assign if null/undefined)
```

### Logical Assignment Examples:

```javascript
// ||= (OR assignment) - assigns if left side is falsy
let name = '';
name ||= 'Anonymous';
console.log(name);  // "Anonymous"

let count = 5;
count ||= 10;
console.log(count); // 5 (already truthy, not reassigned)

// &&= (AND assignment) - assigns if left side is truthy
let user = { name: 'Alice' };
user.name &&= user.name.toUpperCase();
console.log(user.name); // "ALICE"

let guest = null;
guest &&= guest.toUpperCase(); // Doesn't execute (guest is falsy)
console.log(guest); // null (no error!)

// ??= (Nullish assignment) - assigns if left side is null or undefined
let config = { timeout: 0 };
config.timeout ??= 3000;
console.log(config.timeout); // 0 ✅ (not null/undefined, keeps original)

config.retries ??= 3;
console.log(config.retries); // 3 ✅ (was undefined, now assigned)
```

---

## 🔍 Comparison Operators

**Compare two values and return a boolean.**

```javascript
// Relational operators
console.log(5 > 3);     // true
console.log(5 < 3);     // false
console.log(5 >= 5);    // true
console.log(5 <= 3);    // false

// Equality operators
console.log(5 == '5');  // true  ⚠️ (loose equality - type coercion!)
console.log(5 === '5'); // false ✅ (strict equality - no coercion)
console.log(5 != '5');  // false ⚠️ (loose inequality)
console.log(5 !== '5'); // true  ✅ (strict inequality)
```

### Loose vs Strict Equality:

```javascript
// == (loose equality) - performs type coercion
console.log(5 == '5');              // true  ⚠️
console.log(true == 1);             // true  ⚠️
console.log(false == 0);            // true  ⚠️
console.log(null == undefined);     // true  ⚠️
console.log('' == false);           // true  ⚠️
console.log('0' == false);          // true  ⚠️

// === (strict equality) - no type coercion
console.log(5 === '5');             // false ✅
console.log(true === 1);            // false ✅
console.log(false === 0);           // false ✅
console.log(null === undefined);    // false ✅
console.log('' === false);          // false ✅
console.log('0' === false);         // false ✅

// Best practice: ALWAYS use === and !==
if (value === 5) { }    // ✅ Good
if (value == 5) { }     // ❌ Avoid
```

### String Comparison:

```javascript
// Strings are compared lexicographically (alphabetically)
console.log('a' < 'b');     // true
console.log('apple' < 'banana'); // true
console.log('10' < '2');    // true ⚠️ (string comparison, not numeric!)

// Compare numbers as strings (wrong!)
console.log('10' < '2');    // true ⚠️ ('1' < '2')

// Convert to numbers first (correct)
console.log(Number('10') < Number('2')); // false ✅
console.log(+'10' < +'2');  // false ✅ (unary plus converts to number)
```

### Special Value Comparisons:

```javascript
// NaN is never equal to anything (including itself!)
console.log(NaN === NaN);   // false ⚠️
console.log(NaN == NaN);    // false ⚠️
console.log(Number.isNaN(NaN)); // true ✅ (correct way)

// null and undefined
console.log(null == undefined);  // true  ⚠️ (loose equality)
console.log(null === undefined); // false ✅ (strict equality)

// Comparing null/undefined with other values
console.log(null > 0);      // false
console.log(null == 0);     // false
console.log(null >= 0);     // true ⚠️ (weird!)
```

---

## 🧮 Logical Operators

**Combine or invert boolean values.**

```javascript
// Logical AND (&&) - returns first falsy value or last value
console.log(true && true);      // true
console.log(true && false);     // false
console.log(false && true);     // false

// Logical OR (||) - returns first truthy value or last value
console.log(true || false);     // true
console.log(false || true);     // true
console.log(false || false);    // false

// Logical NOT (!) - inverts boolean
console.log(!true);             // false
console.log(!false);            // true
console.log(!!true);            // true (double NOT converts to boolean)
```

### Short-Circuit Evaluation:

**Logical operators don't always evaluate all operands - they "short-circuit" when the result is determined.**

```javascript
// && (AND) - stops at first falsy value
console.log(false && console.log('Never runs')); // false (right side not evaluated)
console.log(true && console.log('Runs!'));       // Runs! (right side evaluated)

// || (OR) - stops at first truthy value
console.log(true || console.log('Never runs'));  // true (right side not evaluated)
console.log(false || console.log('Runs!'));      // Runs! (right side evaluated)

// Practical uses
let user = null;
let name = user && user.name; // null (stops at user, doesn't throw error)

let count = 0;
let displayCount = count || 'No items'; // "No items" (0 is falsy)
```

### Truthy/Falsy with Logical Operators:

```javascript
// && returns first FALSY value or LAST value
console.log(5 && 10);           // 10 (both truthy, returns last)
console.log(0 && 10);           // 0  (first falsy)
console.log(5 && 0);            // 0  (second falsy)
console.log(null && 'hello');   // null (first falsy)

// || returns first TRUTHY value or LAST value
console.log(5 || 10);           // 5 (first truthy)
console.log(0 || 10);           // 10 (second truthy)
console.log(null || 'hello');   // "hello" (second truthy)
console.log(0 || null);         // null (both falsy, returns last)

// Common pattern: default values
function greet(name) {
  name = name || 'Guest';       // Use 'Guest' if name is falsy
  console.log('Hello, ' + name);
}

greet();            // "Hello, Guest"
greet('Alice');     // "Hello, Alice"
greet('');          // "Hello, Guest" ⚠️ (empty string is falsy!)
```

---

## 🆕 Nullish Coalescing Operator (??)

**Returns the right operand when left is `null` or `undefined` (not just any falsy value).**

```javascript
// ?? only treats null and undefined as "nullish"
console.log(null ?? 'default');      // "default"
console.log(undefined ?? 'default'); // "default"

// But keeps other falsy values!
console.log(0 ?? 'default');         // 0       ✅
console.log('' ?? 'default');        // ''      ✅
console.log(false ?? 'default');     // false   ✅
console.log(NaN ?? 'default');       // NaN     ✅

// Compare with || (treats ALL falsy values)
console.log(0 || 'default');         // "default" ⚠️
console.log('' || 'default');        // "default" ⚠️
console.log(false || 'default');     // "default" ⚠️
```

### When to Use ?? vs ||:

```javascript
// ❌ Using || with falsy values (wrong!)
let timeout = 0;
let delay = timeout || 3000;
console.log(delay); // 3000 ⚠️ (but we wanted 0!)

// ✅ Using ?? for null/undefined only (correct!)
let timeout = 0;
let delay = timeout ?? 3000;
console.log(delay); // 0 ✅

// Real-world example: API config
const config = {
  retries: 0,         // 0 is a valid value!
  timeout: null,      // null means "not set"
  debug: false        // false is a valid value!
};

// ❌ Using || (wrong!)
const retries = config.retries || 3;   // 3 ⚠️ (but we wanted 0!)
const debug = config.debug || true;    // true ⚠️ (but we wanted false!)

// ✅ Using ?? (correct!)
const retries = config.retries ?? 3;   // 0 ✅
const timeout = config.timeout ?? 5000; // 5000 ✅
const debug = config.debug ?? true;    // false ✅
```

---

## 🔗 Optional Chaining Operator (?.)

**Safely access nested object properties that might be null or undefined.**

```javascript
// Without optional chaining
const user = {
  name: 'Alice',
  address: {
    city: 'New York'
  }
};

// ❌ Crashes if address is undefined
console.log(user.address.city);

// ✅ Must check every level
if (user && user.address && user.address.city) {
  console.log(user.address.city);
}

// ✅ Optional chaining - stops if null/undefined
console.log(user?.address?.city);      // "New York"
console.log(user?.contact?.phone);     // undefined (no error!)

// Works with arrays
const users = [{ name: 'Alice' }, { name: 'Bob' }];
console.log(users?.[0]?.name);         // "Alice"
console.log(users?.[5]?.name);         // undefined (no error!)

// Works with functions
const obj = {
  greet: function() { return 'Hello!'; }
};
console.log(obj.greet?.());            // "Hello!"
console.log(obj.goodbye?.());          // undefined (no error!)
```

### Optional Chaining with Nullish Coalescing:

```javascript
// Combine ?. and ?? for safe access with defaults
const user = {
  profile: {
    settings: {
      theme: null
    }
  }
};

const theme = user?.profile?.settings?.theme ?? 'light';
console.log(theme); // "light" ✅

// Without optional chaining
const theme = (user && user.profile && user.profile.settings && user.profile.settings.theme) || 'light';
console.log(theme); // "light" (but much uglier!)
```

### Optional Chaining Gotchas:

```javascript
// ?. only checks null/undefined (not other falsy values)
const obj = {
  value: 0
};
console.log(obj?.value);    // 0 ✅ (not undefined!)

// Can't use on left side of assignment
obj?.newProp = 123;         // ❌ SyntaxError!

// Use optional chaining for reading only
if (obj?.prop === undefined) {
  obj.prop = 123;           // ✅ Regular assignment
}
```

---

## ❓ Ternary (Conditional) Operator

**Shorthand for `if-else` statements.**

```javascript
// Syntax: condition ? valueIfTrue : valueIfFalse
const age = 20;
const status = age >= 18 ? 'adult' : 'minor';
console.log(status); // "adult"

// Equivalent if-else
let status;
if (age >= 18) {
  status = 'adult';
} else {
  status = 'minor';
}
```

### Nested Ternary:

```javascript
// ⚠️ Nested ternary can be hard to read
const score = 85;
const grade = score >= 90 ? 'A' :
              score >= 80 ? 'B' :
              score >= 70 ? 'C' :
              score >= 60 ? 'D' : 'F';
console.log(grade); // "B"

// ✅ Better: use if-else or switch for complex conditions
let grade;
if (score >= 90) {
  grade = 'A';
} else if (score >= 80) {
  grade = 'B';
} else if (score >= 70) {
  grade = 'C';
} else if (score >= 60) {
  grade = 'D';
} else {
  grade = 'F';
}
```

### Ternary Best Practices:

```javascript
// ✅ Good: simple conditions
const discount = isMember ? 0.1 : 0;
const message = isLoggedIn ? 'Welcome back!' : 'Please log in';

// ✅ Good: with function calls
const result = isValid ? process(data) : showError();

// ⚠️ Avoid: complex expressions
const result = (user && user.isActive && user.hasPermission('read')) ?
  fetchData() :
  (user && !user.isActive ? showInactiveMessage() : showUnauthorizedMessage());

// ✅ Better: use if-else for complex logic
let result;
if (user && user.isActive && user.hasPermission('read')) {
  result = fetchData();
} else if (user && !user.isActive) {
  result = showInactiveMessage();
} else {
  result = showUnauthorizedMessage();
}
```

---

## 🔢 Unary Operators

**Operators that work on a single operand.**

```javascript
// Unary plus (+) - converts to number
console.log(+'5');          // 5 (number)
console.log(+'hello');      // NaN
console.log(+true);         // 1
console.log(+false);        // 0

// Unary negation (-) - converts to number and negates
console.log(-'5');          // -5
console.log(-true);         // -1

// Logical NOT (!)
console.log(!true);         // false
console.log(!0);            // true (0 is falsy)
console.log(!'hello');      // false ('hello' is truthy)

// Double NOT (!!) - converts to boolean
console.log(!!'hello');     // true
console.log(!!0);           // false
console.log(!!'');          // false

// typeof - returns type as string
console.log(typeof 5);      // "number"
console.log(typeof 'hello'); // "string"

// delete - removes property from object
const obj = { name: 'Alice', age: 30 };
delete obj.age;
console.log(obj);           // { name: "Alice" }

// void - evaluates expression and returns undefined
console.log(void 0);        // undefined
console.log(void(2 + 2));   // undefined (still evaluates, but returns undefined)
```

---

## 🔀 Operator Precedence

**Order in which operators are evaluated (like math's PEMDAS).**

```javascript
// Multiplication before addition
console.log(2 + 3 * 4);         // 14 (not 20!)
console.log((2 + 3) * 4);       // 20 (parentheses override)

// Comparison before logical
console.log(5 > 3 && 10 > 8);   // true (comparisons first, then &&)

// Assignment has lowest precedence
let x = 5 + 3;                  // 8 (addition before assignment)

// Ternary vs logical operators
const result = true || false ? 'yes' : 'no';
console.log(result);            // 'yes' ⚠️ (|| has higher precedence!)
// Evaluated as: (true || false) ? 'yes' : 'no'
//               true ? 'yes' : 'no'
//               'yes'

// Use parentheses for clarity!
const result2 = true || (false ? 'yes' : 'no');
console.log(result2);           // true
```

### Common Precedence Gotchas:

```javascript
// 1. ! has higher precedence than ==
console.log(!5 == true);        // false ⚠️
// Evaluated as: (!5) == true
//               false == true
//               false

// 2. && has higher precedence than ||
console.log(true || false && false);  // true ⚠️
// Evaluated as: true || (false && false)
//               true || false
//               true

// 3. Comparison has higher precedence than assignment
let x = 5 > 3;                  // true (comparison first)

// 4. Member access has higher precedence than function call
const obj = {
  fn: function() { return { value: 10 }; }
};
console.log(obj.fn().value);    // 10
// Evaluated as: ((obj.fn)()).value
```

---

## ⚠️ Common Pitfalls

### 1. String Concatenation vs Addition

```javascript
console.log('5' + 3);       // "53" ⚠️ (concatenation)
console.log('5' - 3);       // 2 ✅ (subtraction coerces to number)

// ✅ Convert explicitly
console.log(Number('5') + 3); // 8
console.log(+'5' + 3);        // 8
```

### 2. Loose Equality Surprises

```javascript
console.log('' == 0);       // true ⚠️
console.log('0' == 0);      // true ⚠️
console.log('' == '0');     // false ⚠️

// ✅ Use strict equality
console.log('' === 0);      // false ✅
```

### 3. NaN Comparisons

```javascript
const value = 'hello' * 2;  // NaN
console.log(value === NaN); // false ⚠️ (NaN !== NaN)

// ✅ Use Number.isNaN()
console.log(Number.isNaN(value)); // true ✅
```

### 4. Falsy Values with ||

```javascript
const count = 0;
const display = count || 'No items';
console.log(display);       // "No items" ⚠️ (but we wanted 0!)

// ✅ Use ?? for null/undefined only
const display2 = count ?? 'No items';
console.log(display2);      // 0 ✅
```

### 5. Floating-Point Precision

```javascript
console.log(0.1 + 0.2);         // 0.30000000000000004 ⚠️
console.log(0.1 + 0.2 === 0.3); // false ⚠️

// ✅ Use epsilon comparison or toFixed
console.log((0.1 + 0.2).toFixed(2)); // "0.30"
```

### 6. Operator Precedence Confusion

```javascript
console.log(5 + 3 * 2);     // 11 ⚠️ (not 16!)
console.log((5 + 3) * 2);   // 16 ✅

// Use parentheses for clarity!
```

### 7. Assignment in Conditions

```javascript
let x = 5;
if (x = 10) {               // ⚠️ Assignment, not comparison!
  console.log('Runs!');     // Always runs (10 is truthy)
}
console.log(x);             // 10 (x was reassigned!)

// ✅ Use === for comparison
if (x === 10) {
  console.log('x is 10');
}
```

---

## 💡 Best Practices

### 1. Use Strict Equality (===)

```javascript
// ❌ Avoid
if (value == 5) { }

// ✅ Prefer
if (value === 5) { }
```

### 2. Use Parentheses for Clarity

```javascript
// ❌ Confusing
const result = a && b || c && d;

// ✅ Clear
const result = (a && b) || (c && d);
```

### 3. Use ?? for Null/Undefined Checks

```javascript
// ❌ Treats all falsy values
const value = input || defaultValue;

// ✅ Only null/undefined
const value = input ?? defaultValue;
```

### 4. Use ?. for Safe Property Access

```javascript
// ❌ Verbose
if (obj && obj.prop && obj.prop.nested) {
  use(obj.prop.nested);
}

// ✅ Concise
const value = obj?.prop?.nested;
```

### 5. Avoid Nested Ternaries

```javascript
// ❌ Hard to read
const result = a ? b ? c : d : e;

// ✅ Use if-else for complex logic
let result;
if (a) {
  result = b ? c : d;
} else {
  result = e;
}
```

### 6. Convert Types Explicitly

```javascript
// ❌ Implicit coercion
const num = '5' - 0;

// ✅ Explicit conversion
const num = Number('5');
```

### 7. Use Descriptive Variable Names

```javascript
// ❌ Unclear
const x = a > b ? c : d;

// ✅ Clear
const selectedValue = userScore > threshold ? highValue : lowValue;
```

---

## 📚 Summary

### Key Takeaways:

1. **Operator Precedence**:
   - Parentheses `()` have highest precedence
   - Multiplication/division before addition/subtraction
   - Comparisons before logical operators
   - Assignment has lowest precedence

2. **Comparison**:
   - Use `===` and `!==` (strict equality) instead of `==` and `!=`
   - `NaN !== NaN` (use `Number.isNaN()` instead)
   - String comparison is lexicographic (alphabetical)

3. **Logical Operators**:
   - `&&` returns first falsy or last value
   - `||` returns first truthy or last value
   - Both short-circuit (stop when result is determined)

4. **Modern Operators**:
   - `??` (nullish coalescing) - only treats `null`/`undefined` as nullish
   - `?.` (optional chaining) - safe property access
   - `||=`, `&&=`, `??=` (logical assignment) - assign conditionally

5. **Ternary Operator**:
   - `condition ? valueIfTrue : valueIfFalse`
   - Good for simple conditions
   - Avoid nesting (use if-else instead)

6. **Type Coercion**:
   - `+` coerces to string (if one operand is string)
   - `-`, `*`, `/`, `%` coerce to number
   - Use explicit conversion for clarity

7. **Best Practices**:
   - Use strict equality (`===`)
   - Use parentheses for clarity
   - Use `??` for null/undefined checks
   - Use `?.` for safe property access
   - Convert types explicitly

---

## 🔗 Related Topics

- **[Variables & Data Types](../variables/)** - Understanding types and type coercion
- **[Execution Context](../execution-context/)** - How expressions are evaluated
- **[Higher-Order Functions](../higher-order-functions/)** - Functions that use operators
- **[Closures](../closures/)** - Capturing operator results

---

**Next Topic:** [ES6 Modules](../../02-javascript-advanced/modules/) →
