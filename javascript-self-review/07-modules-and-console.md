# JavaScript Modules and Console

## 1. What Are Modules in JavaScript?

Modules help us divide JavaScript code into separate files.

Instead of writing the entire application in one file, we can keep related functions and variables in different files and use them wherever required.

This makes code easier to organize, reuse and maintain.

In Node.js, we can use `require()` and `module.exports` to work with CommonJS modules.

## 2. module.exports

The `module.exports` object is used to export functions, variables or objects from a JavaScript file so that other files can use them.

### Example

Consider a file named `math.js`.

**math.js**

```javascript
function add(a, b) {
    return a + b;
}

function multiply(a, b) {
    return a * b;
}

module.exports = {
    add,
    multiply
};
```

Here, we are exporting the `add` and `multiply` functions.

## 3. require()

The `require()` function is used to import code from another module in Node.js.

Consider another file named `app.js`.

**app.js**

```javascript
const math = require("./math");

console.log(math.add(10, 20));
console.log(math.multiply(5, 4));
```

**Output:**

```text
30
20
```

Here:

- `require("./math")` imports the exported code from `math.js`.
- `math.add()` calls the exported addition function.
- `math.multiply()` calls the exported multiplication function.

The `./` indicates that the module is located in the current directory.

## 4. Exporting a Single Function

We can also export a single function directly.

**greet.js**

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}

module.exports = greet;
```

**app.js**

```javascript
const greet = require("./greet");

console.log(greet("Jyothish"));
```

**Output:**

```text
Hello, Jyothish!
```

In this example, the `greet` function is exported directly and imported into `app.js`.

## 5. Difference Between require() and module.exports

| require() | module.exports |
|---|---|
| Used to import code from another module | Used to export code from a module |
| Loads the exported value | Defines the value that other files can import |
| Commonly written in the file that needs the code | Written in the file that provides the code |

**Remember:**

- Use `module.exports` to make code available to other files.
- Use `require()` to access that exported code.
- CommonJS modules are commonly used in Node.js applications.

---

## 6. Different Console Methods in JavaScript

The console object provides methods that help us display information, check values and debug JavaScript code.

### console.log()

The `console.log()` method displays general information in the console.

**Example:**

```javascript
const name = "Jyothish";

console.log("Welcome", name);
```

**Output:**

```text
Welcome Jyothish
```

### console.error()

The `console.error()` method displays an error message.

**Example:**

```javascript
console.error("Something went wrong");
```

**Output:**

```text
Something went wrong
```

### console.warn()

The `console.warn()` method displays a warning message.

**Example:**

```javascript
console.warn("Please check your input");
```

**Output:**

```text
Please check your input
```

### console.info()

The `console.info()` method displays informational messages.

**Example:**

```javascript
console.info("Application started successfully");
```

**Output:**

```text
Application started successfully
```

### console.table()

The `console.table()` method displays arrays or objects in a tabular format.

**Example:**

```javascript
const students = [
    { name: "Jyothish", age: 22 },
    { name: "Rahul", age: 23 }
];

console.table(students);
```

**Output:**

The console displays the student details in a table with columns for the index, name and age.

### console.assert()

The `console.assert()` method displays an assertion message when the given condition is false.

**Example:**

```javascript
const age = 16;

console.assert(age >= 18, "Age must be 18 or above");
```

**Output:**

```text
Assertion failed: Age must be 18 or above
```

If the condition is true, no message is displayed.

### console.time() and console.timeEnd()

These methods help us measure how long a block of code takes to execute.

**Example:**

```javascript
console.time("Loop");

for (let i = 0; i < 100000; i++) {
    // Loop execution
}

console.timeEnd("Loop");
```

**Output:**

```text
Loop: <execution time> ms
```

The actual execution time depends on the system and environment.

### console.group() and console.groupEnd()

These methods group related console messages together.

**Example:**

```javascript
console.group("Student Details");

console.log("Name: Jyothish");
console.log("Age: 22");
console.log("Course: JavaScript");

console.groupEnd();
```

**Output:**

The console displays the three student details inside a collapsible group.

### console.clear()

The `console.clear()` method clears the console when the environment supports it.

**Example:**

```javascript
console.log("This message will be cleared");

console.clear();
```

**Output:**

The console is cleared.

### Quick Reference

| Method | Purpose |
|---|---|
| `console.log()` | Displays general information |
| `console.error()` | Displays error messages |
| `console.warn()` | Displays warnings |
| `console.info()` | Displays informational messages |
| `console.table()` | Displays data in table format |
| `console.assert()` | Displays a message when a condition is false |
| `console.time()` | Starts measuring execution time |
| `console.timeEnd()` | Ends the timer and displays elapsed time |
| `console.group()` | Groups related messages |
| `console.groupEnd()` | Ends a console group |
| `console.clear()` | Clears the console |

**Remember:** Console methods are useful during development and debugging. They help us understand what is happening while our code executes.

---

## References

- [Node.js - Modules](https://nodejs.org/api/modules.html)
- [Node.js - CommonJS Modules](https://nodejs.org/api/modules.html#modules-commonjs-modules)
- [MDN - require()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/require)
- [MDN - Console](https://developer.mozilla.org/en-US/docs/Web/API/console)
- [MDN - console.log()](https://developer.mozilla.org/en-US/docs/Web/API/console/log_static)
