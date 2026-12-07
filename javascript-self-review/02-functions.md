# JavaScript Functions

## 1. Function Hoisting

Function hoisting is a JavaScript behaviour where function declarations are moved to the top of their scope during execution.

This means we can call a function before its declaration.

### Example

```javascript
greet();

function greet() {
    console.log("Hello, welcome to JavaScript!");
}
```

**Output:**
```text
Hello, welcome to JavaScript!
```

Function declarations are hoisted completely, so they can be called before they appear in the code.

However, function expressions and arrow functions cannot be called before their initialization.

```javascript
// greet(); // ReferenceError

const greet = function() {
    console.log("Hello!");
};

greet();
```

**Output:**
```text
Hello!
```

---

## 2. What Happens When a Function Does Not Have a Return Statement

If a function does not have a `return` statement, JavaScript automatically returns `undefined`.

### Example

```javascript
function add(a, b) {
    const result = a + b;
}

const value = add(10, 20);

console.log(value);
```

**Output:**
```text
undefined
```

### Function With a Return Statement

```javascript
function add(a, b) {
    return a + b;
}

const value = add(10, 20);

console.log(value);
```

**Output:**
```text
30
```

The `return` statement sends a value back to the place where the function was called.

---

## 3. Different Ways of Declaring a Function

JavaScript provides different ways to create functions.

### Function Declaration

A function declaration defines a function using the `function` keyword.

```javascript
function greet() {
    console.log("Hello!");
}

greet();
```

**Output:**
```text
Hello!
```

### Function Expression

A function expression stores a function inside a variable.

```javascript
const greet = function() {
    console.log("Hello from function expression");
};

greet();
```

**Output:**
```text
Hello from function expression
```

### Arrow Function

Arrow functions provide a shorter way to write functions.

```javascript
const greet = () => {
    console.log("Hello from arrow function");
};

greet();
```

**Output:**
```text
Hello from arrow function
```

### Method Shorthand

Functions can also be defined as methods inside objects.

```javascript
const student = {
    name: "Jyothish",

    greet() {
        console.log("Hello, " + this.name);
    }
};

student.greet();
```

**Output:**
```text
Hello, Jyothish
```

---

## 4. Pass by Value and Pass by Reference

JavaScript passes function arguments by value.

For primitive values, the function receives a copy of the value. For objects, the copied value refers to the same object.

### Passing Primitive Values

Changes made to the parameter do not affect the original variable.

```javascript
let age = 22;

function updateAge(value) {
    value = 25;
}

updateAge(age);

console.log(age);
```

**Output:**
```text
22
```

The function receives a copy of the primitive value. Changing that copy does not change the original variable.

### Passing Objects

When an object is passed to a function, the function receives a copy of its reference value. Both references point to the same object.

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

function updateStudent(person) {
    person.age = 23;
}

updateStudent(student);

console.log(student.age);
```

**Output:**
```text
23
```

The object's property changes because both references point to the same object.

However, reassigning the parameter does not change the original object reference.

```javascript
const student = {
    name: "Jyothish"
};

function updateStudent(person) {
    person = {
        name: "Rahul"
    };
}

updateStudent(student);

console.log(student.name);
```

**Output:**
```text
Jyothish
```

---

## 5. Closures

A closure is created when an inner function remembers and accesses variables from its outer function, even after the outer function has finished executing.

### Example

```javascript
function outerFunction() {
    let count = 0;

    function innerFunction() {
        count++;
        console.log(count);
    }

    return innerFunction;
}

const counter = outerFunction();

counter();
counter();
counter();
```

**Output:**
```text
1
2
3
```

The `innerFunction` remembers the `count` variable from its outer function.

Even after `outerFunction()` finishes executing, the inner function can still access and update `count`.

Closures are useful for maintaining data between function calls and creating private variables.

---

## 6. Difference Between Arrow Functions and Regular Functions

JavaScript supports regular functions and arrow functions. Both can perform similar tasks, but they behave differently in some situations.

| Feature | Regular Function | Arrow Function |
|---|---|---|
| Syntax | Uses `function` keyword | Uses `=>` |
| `this` | Depends on how the function is called | Inherits `this` from surrounding scope |
| `arguments` | Has its own `arguments` object | Does not have its own `arguments` object |
| Constructor | Can be used with `new` | Cannot be used with `new` |
| Hoisting | Function declarations are hoisted | Function expressions are not usable before initialization |

### Regular Function

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(10, 20));
```

**Output:**
```text
30
```

### Arrow Function

```javascript
const add = (a, b) => {
    return a + b;
};

console.log(add(10, 20));
```

**Output:**
```text
30
```

### Short Arrow Function

When an arrow function contains only a single expression, we can write it without curly braces and the `return` keyword.

```javascript
const square = number => number * number;

console.log(square(5));
```

**Output:**
```text
25
```

### Difference in `this`

Regular functions have their own `this` depending on how they are called. Arrow functions inherit `this` from their surrounding scope.

```javascript
const student = {
    name: "Jyothish",

    greet() {
        console.log(this.name);

        const showName = () => {
            console.log(this.name);
        };

        showName();
    }
};

student.greet();
```

**Output:**
```text
Jyothish
Jyothish
```

The arrow function uses the `this` value from the surrounding `greet()` method.

---

## 7. Passing Functions to Other Functions and Invoking Them on Demand

In JavaScript, functions can be passed as arguments to other functions.

A function passed as an argument is commonly called a callback function.

### Example

```javascript
function greet(name) {
    console.log("Hello, " + name);
}

function processUser(callback) {
    const username = "Jyothish";

    callback(username);
}

processUser(greet);
```

**Output:**
```text
Hello, Jyothish
```

Here:

- `greet` is passed as an argument to `processUser`.
- `processUser` receives it through the `callback` parameter.
- The callback is invoked when `callback(username)` is executed.

### Another Example

```javascript
function calculate(a, b, operation) {
    return operation(a, b);
}

function add(a, b) {
    return a + b;
}

function multiply(a, b) {
    return a * b;
}

console.log(calculate(10, 5, add));
console.log(calculate(10, 5, multiply));
```

**Output:**
```text
15
50
```

The same `calculate` function can perform different operations depending on which function is passed to it.

---

## 8. Differences Between Named Functions and Anonymous Functions

A named function has a name, whereas an anonymous function does not have an explicitly assigned function name.

### Named Function

```javascript
function greet() {
    console.log("Hello!");
}

greet();
```

**Output:**
```text
Hello!
```

### Anonymous Function

```javascript
const greet = function() {
    console.log("Hello!");
};

greet();
```

**Output:**
```text
Hello!
```

The function itself has no explicitly written name, but it is stored in the `greet` variable.

### Named Function Expression

We can also give a name to a function expression.

```javascript
const greet = function sayHello() {
    console.log("Hello!");
};

greet();
```

**Output:**
```text
Hello!
```

Named functions are useful for debugging because their names can make stack traces easier to understand.

---

## 9. Variable Number of Arguments Passed to Functions

Sometimes we may not know how many arguments will be passed to a function.

JavaScript provides the rest parameter (`...`) to collect multiple arguments into an array.

### Example

```javascript
function addNumbers(...numbers) {
    let total = 0;

    for (const number of numbers) {
        total += number;
    }

    return total;
}

console.log(addNumbers(10, 20));
console.log(addNumbers(10, 20, 30));
console.log(addNumbers(10, 20, 30, 40));
```

**Output:**
```text
30
60
100
```

The `...numbers` rest parameter collects all the remaining arguments into an array.

We can then use normal array operations to process them.

**Note:** The rest parameter must be the last parameter in a function definition.

---

## References

- [MDN - Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [MDN - Function Hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)
- [MDN - Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)
- [MDN - Arrow Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
- [MDN - Rest Parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters)
- [MDN - Callback Function](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)
