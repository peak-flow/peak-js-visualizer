# JavaScript Prototypes & Inheritance - Complete Guide

Understanding how JavaScript implements object-oriented programming through prototypes and the prototype chain.

## 🎯 What are Prototypes?

**Every JavaScript object has a hidden internal property called `[[Prototype]]` that references another object (or `null`).**

This creates a **prototype chain** used for property lookup and inheritance.

```javascript
const person = {
  name: 'Alice',
  greet() {
    console.log(`Hello, I'm ${this.name}`);
  }
};

const employee = {
  jobTitle: 'Developer'
};

// Set employee's prototype to person
Object.setPrototypeOf(employee, person);

console.log(employee.name);     // "Alice" - found via prototype chain!
console.log(employee.jobTitle); // "Developer" - own property
employee.greet();               // "Hello, I'm Alice"
```

**Key Concept:** If a property isn't found on an object, JavaScript looks at its prototype, then the prototype's prototype, and so on.

---

## 📊 Quick Reference Table

| Concept | What It Is | Access Method |
|---------|------------|---------------|
| `[[Prototype]]` | Hidden internal property | `Object.getPrototypeOf(obj)` |
| `__proto__` | Accessor for `[[Prototype]]` | `obj.__proto__` (deprecated) |
| `prototype` | Property on constructor functions | `Constructor.prototype` |
| `constructor` | Reference back to constructor | `obj.constructor` |
| Prototype chain | Series of prototype links | Traversed automatically |
| `Object.prototype` | Top of prototype chain | End of chain (prototype is `null`) |

---

## 🔗 The Prototype Chain

**When you access a property, JavaScript searches:**

1. The object itself
2. The object's prototype
3. The prototype's prototype
4. ... continues until reaching `null`

```javascript
const grandparent = {
  lastName: 'Smith'
};

const parent = {
  job: 'Engineer'
};

const child = {
  age: 5
};

// Set up chain: child → parent → grandparent
Object.setPrototypeOf(child, parent);
Object.setPrototypeOf(parent, grandparent);

console.log(child.age);       // 5 - found on child
console.log(child.job);       // "Engineer" - found on parent
console.log(child.lastName);  // "Smith" - found on grandparent
console.log(child.toString()); // [object Object] - from Object.prototype
```

**Prototype Chain Visualization:**

```
child
  ↓ [[Prototype]]
parent
  ↓ [[Prototype]]
grandparent
  ↓ [[Prototype]]
Object.prototype
  ↓ [[Prototype]]
null
```

### Property Lookup Example

```javascript
const obj = { a: 1 };

console.log(obj.a);        // 1 - found on obj
console.log(obj.toString); // [Function] - from Object.prototype
console.log(obj.foo);      // undefined - not found anywhere

// Lookup process:
// 1. Check obj.foo → not found
// 2. Check Object.prototype.foo → not found
// 3. Object.prototype's prototype is null → return undefined
```

---

## 🎭 `__proto__` vs `prototype`

**This is the most confusing part of prototypes!**

### `__proto__` (Property on ALL Objects)

**The actual prototype chain link. Points to the object's prototype.**

```javascript
const obj = {};

console.log(obj.__proto__ === Object.prototype); // true

// __proto__ is how you ACCESS the [[Prototype]]
// (deprecated - use Object.getPrototypeOf instead)
```

### `prototype` (Property on FUNCTIONS Only)

**A property that exists ONLY on functions. Used when the function is called with `new`.**

```javascript
function Person(name) {
  this.name = name;
}

// Person.prototype is an object
console.log(typeof Person.prototype); // "object"

// When we create an instance with 'new':
const alice = new Person('Alice');

// alice's [[Prototype]] is set to Person.prototype
console.log(Object.getPrototypeOf(alice) === Person.prototype); // true
console.log(alice.__proto__ === Person.prototype); // true (deprecated way)
```

### The Relationship

```javascript
function Dog(name) {
  this.name = name;
}

Dog.prototype.bark = function() {
  console.log('Woof!');
};

const rex = new Dog('Rex');

// Understanding the relationship:
console.log(rex.__proto__ === Dog.prototype);              // true
console.log(Dog.prototype.__proto__ === Object.prototype); // true
console.log(Object.prototype.__proto__ === null);          // true
```

**Visualization:**

```
rex (instance)
  .__proto__ ────────► Dog.prototype (object)
                         .constructor ────► Dog (function)
                         .__proto__ ──────► Object.prototype
                                              .__proto__ ──► null
```

### Key Differences Table

| Feature | `__proto__` | `prototype` |
|---------|-------------|-------------|
| **Exists on** | All objects | Only functions |
| **Points to** | Object's prototype | Object that will be prototype of instances |
| **Used for** | Prototype chain lookup | Setting up inheritance with `new` |
| **Modern way** | `Object.getPrototypeOf()` | Still use `.prototype` |
| **Example** | `obj.__proto__` | `Constructor.prototype` |

---

## 🏗️ Constructor Functions

**Functions called with `new` create objects and set up prototypes.**

### Basic Constructor

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
}

// Add methods to prototype (shared by all instances)
Person.prototype.greet = function() {
  console.log(`Hi, I'm ${this.name}, ${this.age} years old`);
};

// Create instances
const alice = new Person('Alice', 25);
const bob = new Person('Bob', 30);

alice.greet(); // "Hi, I'm Alice, 25 years old"
bob.greet();   // "Hi, I'm Bob, 30 years old"

// Both share the same method
console.log(alice.greet === bob.greet); // true (same function reference)
```

### What Happens with `new`

```javascript
function Person(name) {
  // 1. A new empty object is created: {}
  // 2. The new object's [[Prototype]] is set to Person.prototype
  // 3. 'this' is bound to the new object
  // 4. Constructor function runs

  this.name = name;

  // 5. The new object is returned (implicit)
}

const alice = new Person('Alice');

// Equivalent to:
const alice = Object.create(Person.prototype);
Person.call(alice, 'Alice');
```

### Instance Properties vs Prototype Properties

```javascript
function Dog(name) {
  // Instance property (unique to each dog)
  this.name = name;
}

// Prototype property (shared by all dogs)
Dog.prototype.species = 'Canis familiaris';

// Prototype method (shared by all dogs)
Dog.prototype.bark = function() {
  console.log(`${this.name} says woof!`);
};

const rex = new Dog('Rex');
const max = new Dog('Max');

// Instance properties (different)
console.log(rex.name); // "Rex"
console.log(max.name); // "Max"

// Prototype properties (same reference)
console.log(rex.species === max.species); // true
console.log(rex.bark === max.bark);       // true

// Modifying prototype affects all instances
Dog.prototype.species = 'Canis lupus';
console.log(rex.species); // "Canis lupus" (changed!)
console.log(max.species); // "Canis lupus" (changed!)
```

### Constructor Property

```javascript
function Person(name) {
  this.name = name;
}

const alice = new Person('Alice');

// Every instance has a constructor property
console.log(alice.constructor === Person); // true

// It's actually from Person.prototype
console.log(alice.hasOwnProperty('constructor')); // false
console.log(Person.prototype.hasOwnProperty('constructor')); // true
```

---

## 🎨 Object.create()

**Create a new object with a specific prototype.**

```javascript
const personPrototype = {
  greet() {
    console.log(`Hello, I'm ${this.name}`);
  }
};

// Create object with personPrototype as its prototype
const alice = Object.create(personPrototype);
alice.name = 'Alice';
alice.greet(); // "Hello, I'm Alice"

console.log(Object.getPrototypeOf(alice) === personPrototype); // true
```

### Object.create() vs Constructor Functions

**Object.create():**
```javascript
const proto = {
  greet() {
    console.log('Hello');
  }
};

const obj = Object.create(proto);
obj.name = 'Alice';
```

**Constructor Function:**
```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function() {
  console.log('Hello');
};

const obj = new Person('Alice');
```

### Creating Objects Without Prototype

```javascript
// Object with no prototype (no Object.prototype methods!)
const obj = Object.create(null);

console.log(obj.toString); // undefined (no Object.prototype)
console.log(obj.hasOwnProperty); // undefined

// Useful for pure data dictionaries
const dict = Object.create(null);
dict.toString = 'custom value'; // Won't conflict with Object.prototype.toString
```

---

## 🏛️ Inheritance Patterns

### Classical Inheritance Pattern (Old Way)

```javascript
// Parent constructor
function Animal(name) {
  this.name = name;
}

Animal.prototype.eat = function() {
  console.log(`${this.name} is eating`);
};

// Child constructor
function Dog(name, breed) {
  // Call parent constructor
  Animal.call(this, name);
  this.breed = breed;
}

// Set up prototype chain
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog; // Fix constructor reference

// Add child methods
Dog.prototype.bark = function() {
  console.log(`${this.name} says woof!`);
};

// Create instance
const rex = new Dog('Rex', 'German Shepherd');

rex.eat();  // "Rex is eating" (from Animal)
rex.bark(); // "Rex says woof!" (from Dog)

console.log(rex instanceof Dog);    // true
console.log(rex instanceof Animal); // true
```

**Prototype Chain:**
```
rex
  → Dog.prototype
    → Animal.prototype
      → Object.prototype
        → null
```

### Multiple Levels of Inheritance

```javascript
function LivingThing() {}
LivingThing.prototype.breathe = function() {
  console.log('Breathing...');
};

function Animal(name) {
  this.name = name;
}
Animal.prototype = Object.create(LivingThing.prototype);
Animal.prototype.constructor = Animal;
Animal.prototype.eat = function() {
  console.log(`${this.name} is eating`);
};

function Dog(name, breed) {
  Animal.call(this, name);
  this.breed = breed;
}
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;
Dog.prototype.bark = function() {
  console.log('Woof!');
};

const rex = new Dog('Rex', 'Labrador');

rex.breathe(); // "Breathing..." (from LivingThing)
rex.eat();     // "Rex is eating" (from Animal)
rex.bark();    // "Woof!" (from Dog)
```

---

## 🎓 ES6 Classes (Syntactic Sugar)

**Classes are just syntactic sugar over prototypes!**

### Basic Class Syntax

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }

  static species() {
    return 'Homo sapiens';
  }
}

const alice = new Person('Alice', 25);
alice.greet(); // "Hi, I'm Alice"
console.log(Person.species()); // "Homo sapiens"
```

**Under the hood, it's still prototypes:**

```javascript
// This class:
class Dog {
  constructor(name) {
    this.name = name;
  }

  bark() {
    console.log('Woof!');
  }
}

// Is equivalent to:
function Dog(name) {
  this.name = name;
}

Dog.prototype.bark = function() {
  console.log('Woof!');
};
```

### Class Inheritance with `extends`

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }

  eat() {
    console.log(`${this.name} is eating`);
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // Call parent constructor
    this.breed = breed;
  }

  bark() {
    console.log(`${this.name} says woof!`);
  }
}

const rex = new Dog('Rex', 'Labrador');

rex.eat();  // "Rex is eating" (inherited from Animal)
rex.bark(); // "Rex says woof!" (from Dog)

console.log(rex instanceof Dog);    // true
console.log(rex instanceof Animal); // true
```

### Class vs Constructor Function Comparison

**Class:**
```javascript
class Person {
  constructor(name) {
    this.name = name;
  }

  greet() {
    console.log(`Hello, ${this.name}`);
  }
}
```

**Constructor Function:**
```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function() {
  console.log(`Hello, ${this.name}`);
};
```

**They produce the same result!**

### Static Methods

```javascript
class MathHelper {
  static add(a, b) {
    return a + b;
  }

  static PI = 3.14159;
}

// Static methods belong to the class, not instances
console.log(MathHelper.add(5, 3)); // 8
console.log(MathHelper.PI);        // 3.14159

const helper = new MathHelper();
console.log(helper.add); // undefined (not on instances)
```

### Getters and Setters

```javascript
class Circle {
  constructor(radius) {
    this._radius = radius;
  }

  get radius() {
    return this._radius;
  }

  set radius(value) {
    if (value < 0) {
      throw new Error('Radius cannot be negative');
    }
    this._radius = value;
  }

  get area() {
    return Math.PI * this._radius ** 2;
  }
}

const circle = new Circle(5);
console.log(circle.radius); // 5
console.log(circle.area);   // 78.54

circle.radius = 10;
console.log(circle.area);   // 314.16

circle.radius = -5; // Error: Radius cannot be negative
```

---

## 🔍 Property Lookup and Checking

### hasOwnProperty()

**Check if property exists directly on object (not in prototype chain).**

```javascript
function Dog(name) {
  this.name = name;
}

Dog.prototype.species = 'Canis familiaris';

const rex = new Dog('Rex');

console.log(rex.hasOwnProperty('name'));    // true (own property)
console.log(rex.hasOwnProperty('species')); // false (from prototype)
console.log('species' in rex);              // true (exists in chain)
```

### in Operator

**Check if property exists anywhere in prototype chain.**

```javascript
const obj = { a: 1 };

console.log('a' in obj);        // true
console.log('toString' in obj); // true (from Object.prototype)
console.log('foo' in obj);      // false
```

### Object.keys() vs Object.getOwnPropertyNames()

```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function() {};

const alice = new Person('Alice');

// Only own enumerable properties
console.log(Object.keys(alice)); // ['name']

// Own properties (enumerable and non-enumerable)
console.log(Object.getOwnPropertyNames(alice)); // ['name']

// Includes prototype chain
for (let key in alice) {
  console.log(key); // 'name', 'greet'
}

// Only own properties in for...in
for (let key in alice) {
  if (alice.hasOwnProperty(key)) {
    console.log(key); // 'name'
  }
}
```

### Shadowing Properties

**Own properties shadow prototype properties.**

```javascript
function Dog() {}
Dog.prototype.name = 'Generic Dog';

const rex = new Dog();

console.log(rex.name); // "Generic Dog" (from prototype)

rex.name = 'Rex'; // Create own property (shadows prototype)

console.log(rex.name); // "Rex" (own property)
console.log(Dog.prototype.name); // "Generic Dog" (unchanged)

delete rex.name; // Remove own property

console.log(rex.name); // "Generic Dog" (prototype visible again)
```

---

## 🚨 Common Pitfalls

### Pitfall 1: Modifying Prototype After Creating Instances

```javascript
function Dog(name) {
  this.name = name;
}

const rex = new Dog('Rex');

// Add method to prototype
Dog.prototype.bark = function() {
  console.log('Woof!');
};

rex.bark(); // Works! "Woof!"

// Replace entire prototype
Dog.prototype = {
  speak() {
    console.log('Hello');
  }
};

rex.bark(); // Still works! "Woof!"
rex.speak(); // undefined (rex still points to old prototype)

const max = new Dog('Max');
max.speak(); // Works! "Hello"
max.bark(); // undefined (new instances use new prototype)
```

### Pitfall 2: Forgetting `new` Keyword

```javascript
function Person(name) {
  this.name = name;
}

// ❌ Without 'new' - 'this' is window/undefined
const alice = Person('Alice');
console.log(alice); // undefined
console.log(window.name); // "Alice" (in non-strict mode)

// ✅ With 'new'
const bob = new Person('Bob');
console.log(bob); // Person { name: 'Bob' }
```

**Fix: Use new.target**
```javascript
function Person(name) {
  if (!new.target) {
    return new Person(name);
  }
  this.name = name;
}

const alice = Person('Alice'); // Works even without 'new'
```

### Pitfall 3: Sharing Reference Types in Prototype

```javascript
function User() {}

// ❌ Array in prototype - shared by all instances!
User.prototype.hobbies = [];

const alice = new User();
const bob = new User();

alice.hobbies.push('reading');
console.log(bob.hobbies); // ['reading'] - Oops! Shared!

// ✅ Put arrays in constructor
function User() {
  this.hobbies = []; // Each instance gets its own array
}
```

### Pitfall 4: Incorrectly Setting Up Inheritance

```javascript
function Animal() {}
Animal.prototype.eat = function() {};

function Dog() {}

// ❌ Wrong - points directly to Animal.prototype
Dog.prototype = Animal.prototype;

Dog.prototype.bark = function() {}; // ALSO adds bark to Animal.prototype!

// ✅ Correct - create new object
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;
Dog.prototype.bark = function() {};
```

### Pitfall 5: Losing Constructor Reference

```javascript
function Dog() {}

Dog.prototype = {
  bark() {
    console.log('Woof!');
  }
  // Lost constructor reference!
};

const rex = new Dog();
console.log(rex.constructor === Dog); // false (points to Object)

// ✅ Fix - restore constructor
Dog.prototype = {
  constructor: Dog, // Restore reference
  bark() {
    console.log('Woof!');
  }
};
```

---

## ✅ Best Practices

### 1. Use Classes for Clarity (Modern)

```javascript
// ✅ Modern - clear intent
class Dog {
  constructor(name) {
    this.name = name;
  }

  bark() {
    console.log('Woof!');
  }
}

// ❌ Old way - more verbose
function Dog(name) {
  this.name = name;
}

Dog.prototype.bark = function() {
  console.log('Woof!');
};
```

### 2. Put Methods on Prototype, Not in Constructor

```javascript
// ❌ Bad - each instance gets its own function
function Dog(name) {
  this.name = name;
  this.bark = function() { // New function for each dog!
    console.log('Woof!');
  };
}

// ✅ Good - shared method on prototype
function Dog(name) {
  this.name = name;
}

Dog.prototype.bark = function() { // One function shared by all
  console.log('Woof!');
};
```

### 3. Don't Put Reference Types in Prototype

```javascript
// ❌ Bad - shared array
Dog.prototype.tricks = [];

// ✅ Good - each instance gets its own
function Dog(name) {
  this.tricks = [];
}
```

### 4. Use Object.getPrototypeOf() Instead of __proto__

```javascript
// ❌ Deprecated
const proto = obj.__proto__;

// ✅ Modern
const proto = Object.getPrototypeOf(obj);
```

### 5. Check hasOwnProperty() in for...in Loops

```javascript
// ✅ Good - only own properties
for (let key in obj) {
  if (obj.hasOwnProperty(key)) {
    console.log(key, obj[key]);
  }
}

// ✅ Better - Object.keys (only own enumerable)
Object.keys(obj).forEach(key => {
  console.log(key, obj[key]);
});
```

---

## 🎓 Summary

**Key Takeaways:**

1. **Every object has a prototype:**
   - Internal `[[Prototype]]` link
   - Accessed via `Object.getPrototypeOf()` or `__proto__` (deprecated)
   - Forms the prototype chain

2. **Prototype chain lookup:**
   - Property search goes: object → prototype → prototype's prototype → ... → null
   - First match wins
   - Returns undefined if not found

3. **`__proto__` vs `prototype`:**
   - `__proto__`: On all objects, points to prototype
   - `prototype`: On functions, used when called with `new`
   - `instance.__proto__ === Constructor.prototype`

4. **Constructor functions:**
   - Called with `new` to create objects
   - Set up prototype chain automatically
   - Methods should be on prototype (shared)

5. **Object.create():**
   - Create object with specific prototype
   - More explicit than constructor functions
   - Can create objects without prototype (null)

6. **Inheritance:**
   - Classical pattern: `Object.create()` for prototype chain
   - Modern: ES6 classes with `extends` and `super`
   - Same underlying mechanism (prototypes)

7. **ES6 Classes:**
   - Syntactic sugar over prototypes
   - Clearer syntax, same behavior
   - Use `extends` for inheritance

8. **Property checking:**
   - `hasOwnProperty()` - own properties only
   - `in` operator - entire prototype chain
   - `Object.keys()` - own enumerable properties

9. **Common mistakes:**
   - Forgetting `new` keyword
   - Reference types in prototype
   - Replacing prototype after instances created
   - Not restoring constructor reference

10. **Best practices:**
    - Use classes (modern, clear)
    - Methods on prototype, data in constructor
    - No reference types in prototype
    - Use `Object.getPrototypeOf()` not `__proto__`

---

## 🚀 Interactive Visualization

Open `index.html` to see an interactive visualization of the prototype chain and inheritance!

## 📚 Related Topics

- [Execution Context](../execution-context/README.md) - How objects are created
- [this Keyword](../this-keyword/README.md) - How 'this' works in constructors
- [Closures](../closures/README.md) - How methods capture variables
- Classes - ES6 class syntax (syntactic sugar over prototypes)

---

**Created**: 2025-10-21
**Purpose**: Comprehensive guide to JavaScript prototypes and inheritance
**Note**: Prototypes are the foundation of JavaScript's object system - understanding them is key to mastering the language!
