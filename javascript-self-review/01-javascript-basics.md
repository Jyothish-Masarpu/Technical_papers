# JavaScript Basics

## 1. Different Datatypes in JavaScript

JavaScript has two main categories of data types:

- **Primitive:** Represents a single value that is not an object.
- **Non-Primitive:** Represents objects that can contain collections of values and related properties.

### Primitive Data Types

JavaScript has seven primitive data types.

| Data Type | Description | Example |
|---|---|---|
| String | Represents text | `"Hello"` |
| Number | Represents integers and decimal numbers | `25`, `10.5` |
| Boolean | Represents true or false | `true` |
| Undefined | A variable declared without an assigned value | `undefined` |
| Null | Represents an intentional absence of value | `null` |
| BigInt | Represents integers larger than the safe Number limit | `12345678901234567890n` |
| Symbol | Represents a unique identifier | `Symbol("id")` |

### Example

```javascript
const name = "Jyothish";
const age = 22;
const salary = 25000.50;
const isWorking = true;
let address;
const selectedValue = null;
const largeNumber = 12345678901234567890n;
const userId = Symbol("userId");

console.log(typeof name);
console.log(typeof age);
console.log(typeof salary);
console.log(typeof isWorking);
console.log(typeof address);
console.log(typeof selectedValue);
console.log(typeof largeNumber);
console.log(typeof userId);
```

**Output:**

```text
string
number
number
boolean
undefined
object
bigint
symbol
```

**Note:** `typeof null` returns `"object"`. This is a historical JavaScript behaviour, not an indication that null is an object.

### Non-Primitive Data Types

Objects are used to store related data and more complex structures.

Common examples:

- Object
- Array
- Function

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

const marks = [85, 90, 95];

function greet() {
    return "Hello!";
}

console.log(typeof student);
console.log(typeof marks);
console.log(typeof greet);
```

**Output:**

```text
object
object
function
```

**Remember:** Arrays are special types of objects. Functions are callable objects.

---

## 2. Scopes in JavaScript

Scope determines where a variable can be accessed in a program.

### Global Scope

A variable declared outside functions and blocks is generally accessible throughout its applicable scope.

```javascript
const company = "MountBlue";

function displayCompany() {
    console.log(company);
}

displayCompany();
console.log(company);
```

**Output:**

```text
MountBlue
MountBlue
```

### Function Scope

Variables declared inside a function cannot be accessed outside that function.

- `var` has function scope.
- `let` and `const` have block scope.

```javascript
function checkScope() {
  if (true) {
    var message = "I leak out of blocks!";
  }
  // Accessible here because 'var' is scoped to checkScope()
  console.log(message); // "I leak out of blocks!"
}
```

### Block Scope

Variables declared using `let` and `const` are accessible only inside the block where they are declared.

```javascript
if (true) {
    let age = 22;
    const name = "Jyothish";

    console.log(age);
    console.log(name);
}

// console.log(age);  // ReferenceError
// console.log(name); // ReferenceError
```

### Lexical Scope

An inner function can access variables declared in its outer function.

```javascript
function outerFunction() {
    const message = "Hello from outer function";

    function innerFunction() {
        console.log(message);
    }

    innerFunction();
}

outerFunction();
```

**Output:**

```text
Hello from outer function
```

---

## 3. let, var and const

JavaScript provides three keywords to declare variables: `var`, `let` and `const`.

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function | Block | Block |
| Redeclaration in same scope | Allowed | Not allowed | Not allowed |
| Reassignment | Allowed | Allowed | Not allowed |
| Hoisting | Initialized as `undefined` | Temporal Dead Zone | Temporal Dead Zone |

### var

Variables declared using `var` can be redeclared and reassigned.

```javascript
var city = "Bangalore";

var city = "Chennai";

city = "Hyderabad";

console.log(city);
```

**Output:**

```text
Hyderabad
```

### let

Variables declared using `let` can be reassigned but cannot be redeclared in the same scope.

```javascript
let score = 80;

score = 95;

console.log(score);
```

**Output:**

```text
95
```

### const

Variables declared using `const` cannot be reassigned or redeclared in the same scope.

```javascript
const country = "India";

console.log(country);

// country = "USA"; // TypeError
```

**Output:**

```text
India
```

A `const` object can still have its properties modified.

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

student.age = 23;

console.log(student.age);
```

**Output:**

```text
23
```

The variable cannot be reassigned to another object, but its existing properties can be modified.

### Temporal Dead Zone (TDZ)

The period between entering a scope and initializing a `let` or `const` variable is called the Temporal Dead Zone.

Accessing the variable during this period results in a `ReferenceError`.

```javascript
console.log(age); // ReferenceError

let age = 22;
```

---

## 4. Why We Must Not Use var

Using `var` can lead to unexpected behaviour because of its function scope, redeclaration and hoisting behaviour.

### Problem 1: No Block Scope

```javascript
if (true) {
    var message = "Hello";
}

console.log(message);
```

**Output:**

```text
Hello
```

The variable is accessible outside the block because `var` does not have block scope.

Using `let` avoids this issue:

```javascript
if (true) {
    let message = "Hello";
}

// console.log(message); // ReferenceError
```

### Problem 2: Accidental Redeclaration

```javascript
var total = 100;

var total = 500;

console.log(total);
```

**Output:**

```text
500
```

The second declaration redeclares the same variable, and the new assignment changes its value.

### Problem 3: Hoisting Behaviour

```javascript
console.log(price);

var price = 100;
```

**Output:**

```text
undefined
```

The declaration is hoisted and initialized with `undefined`, but its assignment remains in its original position.

With `let` and `const`, accessing the variable before initialization results in a `ReferenceError`.

### Best Practice

- Prefer `const` when reassignment is not required.
- Use `let` when the value needs to change.
- Avoid `var` in modern JavaScript.

---

## 5. Why Using Global Variables Is Bad

Global variables can be accessed from many parts of a program. Using too many of them makes code harder to maintain and debug.

### Example

```javascript
let total = 0;

function addPrice(price) {
    total += price;
}

function applyDiscount(discount) {
    total -= discount;
}

addPrice(1000);
applyDiscount(200);

console.log(total);
```

**Output:**

```text
800
```

Both functions modify the same global variable. If another function changes `total` unexpectedly, finding the source of the problem becomes difficult.

### Better Approach

Keep variables within the function that needs them and pass values through parameters.

```javascript
function calculateTotal(price, discount) {
    return price - discount;
}

const total = calculateTotal(1000, 200);

console.log(total);
```

**Output:**

```text
800
```

### Problems With Global Variables

- Any accessible part of the program can modify them.
- Different functions may accidentally use the same variable name.
- Testing individual functions becomes harder.
- Changes in one place can affect other parts of the application.
- They can cause naming conflicts with other scripts or libraries.

**Best Practice:** Keep variables in the smallest scope possible.

---

## 6. Truthy and Falsy Values

JavaScript converts values to Boolean when they are evaluated in conditions.

- **Truthy:** Values that behave like `true`.
- **Falsy:** Values that behave like `false`.

### Falsy Values

JavaScript has the following falsy values:

| Value | Description |
|---|---|
| `false` | Boolean false |
| `0` | Zero |
| `-0` | Negative zero |
| `0n` | BigInt zero |
| `""` | Empty string |
| `null` | No value |
| `undefined` | Unassigned value |
| `NaN` | Not a Number |

### Example

```javascript
const values = [false, 0, -0, 0n, "", null, undefined, NaN];

values.forEach(value => {
    console.log(Boolean(value));
});
```

**Output:**

```text
false
false
false
false
false
false
false
false
```

### Truthy Values

Any value that is not falsy is truthy.

Examples:

- `"Hello"`
- `"0"`
- `1`
- `-1`
- `[]`
- `{}`
- `function() {}`

```javascript
console.log(Boolean("Hello"));
console.log(Boolean("0"));
console.log(Boolean(1));
console.log(Boolean([]));
console.log(Boolean({}));
```

**Output:**

```text
true
true
true
true
true
```

### Practical Example

```javascript
const username = "";

if (username) {
    console.log("Username is available");
} else {
    console.log("Please enter a username");
}
```

**Output:**

```text
Please enter a username
```

### Using the OR Operator

The `||` operator returns the first truthy value. If the first value is falsy, it returns the second value.

```javascript
const username = "";
const displayName = username || "Guest";

console.log(displayName);
```

**Output:**

```text
Guest
```

**Remember:** Empty arrays and empty objects are truthy in JavaScript.

---

## References

- [MDN - JavaScript Data Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
- [MDN - Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
- [MDN - var](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var)
- [MDN - let](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let)
- [MDN - const](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)
- [MDN - Truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)
- [MDN - Falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy)
