# JavaScript Execution and Asynchronous Programming

## 1. How Does JavaScript Execute Code?

JavaScript executes code from top to bottom, one statement at a time.

To manage function calls, JavaScript uses a data structure called the **Call Stack**.

### Call Stack

The Call Stack keeps track of function execution. It follows the **LIFO (Last In, First Out)** principle.

- A function is pushed onto the stack when it is called.
- It is removed from the stack when it finishes executing.

### Example

```javascript
function greet() {
    console.log("Hello!");
}

function displayMessage() {
    console.log("Welcome to JavaScript");
}

greet();
displayMessage();

console.log("Program ended");
```

**Output:**

```text
Hello!
Welcome to JavaScript
Program ended
```

JavaScript executes each function call in order. Once a function finishes, execution moves to the next statement.

### Understanding Nested Function Calls

```javascript
function first() {
    console.log("First function");

    second();

    console.log("Back to first function");
}

function second() {
    console.log("Second function");
}

first();
```

**Output:**

```text
First function
Second function
Back to first function
```

**How it works:**

1. `first()` is added to the Call Stack.
2. `second()` is called and added on top of `first()`.
3. `second()` finishes and is removed from the stack.
4. Execution returns to `first()`, which continues running.

**Remember:** The most recently called function finishes first.

---

## 2. Synchronous JavaScript

Synchronous JavaScript executes statements one after another. Each statement waits for the previous statement to finish.

### Example

```javascript
console.log("Start");

console.log("Processing");

console.log("End");
```

**Output:**

```text
Start
Processing
End
```

All three statements execute in the order they appear.

---

## 3. Asynchronous JavaScript

Asynchronous JavaScript allows certain operations to be handled without blocking the main JavaScript execution.

JavaScript can continue executing other statements while waiting for an operation, such as a timer or network request, to complete.

### Example

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timer completed");
}, 2000);

console.log("End");
```

**Output:**

```text
Start
End
Timer completed
```

**Explanation:**

- `setTimeout()` schedules a callback to run after approximately 2 seconds.
- JavaScript continues executing instead of waiting for the timer.
- Therefore, `"End"` is printed before `"Timer completed"`.

**Note:** The delay is a minimum waiting time, not a guarantee that the callback will execute at exactly 2 seconds.

---

## 4. What Are the Ways to Make Code Asynchronous?

JavaScript provides different ways to work with asynchronous operations.

The commonly used approaches are:

### 1. Callbacks

A callback is a function passed as an argument to another function. It can be executed later when an operation is completed.

```javascript
setTimeout(() => {
    console.log("Task completed");
}, 2000);
```

Here, the arrow function is a callback that executes after the timer finishes.

### 2. Promises

A Promise represents the eventual result of an asynchronous operation. It can either complete successfully or fail.

- `resolve()` is used to fulfill a Promise with a value.
- `.then()` handles the fulfilled value of a Promise.

**Example:**

```javascript
const task = new Promise((resolve, reject) => {
    resolve("Task completed");
});

task.then((result) => {
    console.log(result);
});
```

**Output:**

```text
Task completed
```

**How it works:**

1. `new Promise()` creates a Promise.
2. `resolve("Task completed")` fulfills the Promise with the given value.
3. `.then()` handles the successful result.
4. The fulfilled value is received through the `result` parameter and printed.

**Remember:**
- `resolve()` fulfills a Promise.
- `.then()` handles its successful result.
- `.then()` returns a new Promise, which allows Promise chaining.

### 3. Async and Await

`async` and `await` provide a cleaner way to write code that works with Promises.

**Example:**

```javascript
function getData() {
    return Promise.resolve("Data received");
}

async function displayData() {
    const result = await getData();
    console.log(result);
}

displayData();
```

**Output:**

```text
Data received
```

Here:

- `async` makes a function return a Promise.
- `await` waits for the Promise to settle before continuing inside the async function.

**Remember:** `async/await` is built on Promises. It does not block the main JavaScript execution.

---

## 5. Synchronous vs Asynchronous JavaScript

| Synchronous | Asynchronous |
|---|---|
| Executes statements one after another. | Allows certain operations to complete later. |
| The current operation must finish before the next statement executes. | Other statements can execute while waiting for an asynchronous operation. |
| A long-running operation can block further execution. | Helps keep applications responsive. |
| Example: Normal function execution. | Example: `setTimeout()`, `fetch()`. |

---

## 6. Quick Revision

- **JavaScript:** Executes code using a single main execution thread.
- **Call Stack:** Keeps track of function calls.
- **LIFO:** Last In, First Out.
- **Synchronous:** Executes code step by step.
- **Asynchronous:** Allows certain operations to complete later without blocking the main execution.
- **Callbacks:** Functions passed to other functions to be executed later.
- **Promises:** Represent the eventual result of an asynchronous operation.
- **Async/Await:** Provides a cleaner way to work with Promises.

**Key takeaway:** JavaScript executes synchronous code directly. Asynchronous operations can be handled using callbacks, Promises and async/await. The runtime environment provides the mechanisms that make this possible. We'll understand those mechanisms through Browser APIs and the Event Loop in the next file.
