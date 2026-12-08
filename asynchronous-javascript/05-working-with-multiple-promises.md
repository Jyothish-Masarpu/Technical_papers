# Working with Multiple Promises

## 1. Consuming Multiple Promises by Chaining

Promise chaining allows us to execute asynchronous operations one after another.

It is useful when one operation depends on the result of another.

### Example: Fetching User Details and Orders

```javascript
function getUser() {
    return Promise.resolve({ id: 101, name: "John" });
}

function getOrders(userId) {
    return Promise.resolve(`Orders fetched for user ${userId}`);
}

getUser()
    .then((user) => {
        console.log("User:", user.name);
        return getOrders(user.id);
    })
    .then((message) => {
        console.log(message);
    })
    .catch((error) => {
        console.log("Error:", error.message);
    });
```

**Output:**

```text
User: John
Orders fetched for user 101
```

**Explanation:**

1. `getUser()` returns a Promise containing user details.
2. The first `.then()` receives the user object.
3. `user.id` is passed to `getOrders()`.
4. `getOrders()` returns another Promise.
5. The next `.then()` receives its result.
6. `.catch()` handles errors from the chain.

**Remember:** Use Promise chaining when the next operation needs the result of the previous operation.

---

## 2. Consuming Multiple Promises Using `Promise.all()`

`Promise.all()` is used to handle multiple independent Promises concurrently.

It fulfills when all input Promises are fulfilled. If any Promise rejects, the returned Promise rejects with that reason.

### Syntax

```javascript
Promise.all([promise1, promise2, promise3])
    .then((results) => {
        // Handle results
    })
    .catch((error) => {
        // Handle error
    });
```

### Example: Loading Dashboard Data

```javascript
const userPromise = Promise.resolve("User details loaded");
const ordersPromise = Promise.resolve("Orders loaded");
const productsPromise = Promise.resolve("Products loaded");

Promise.all([userPromise, ordersPromise, productsPromise])
    .then((results) => {
        console.log(results);
    })
    .catch((error) => {
        console.log("Error:", error.message);
    });
```

**Output:**

```text
[
  'User details loaded',
  'Orders loaded',
  'Products loaded'
]
```

**Explanation:**

- All three Promises are passed to `Promise.all()`.
- It waits for all of them to fulfill.
- The results are returned in the same order as the input Promises.
- If even one Promise rejects, the returned Promise rejects with that reason.
- Other ongoing operations are not automatically cancelled.

**Remember:** Use `Promise.all()` when all operations must succeed before proceeding.

---

## 3. Error Handling with Promises

An asynchronous operation may fail because of network problems, invalid data, server errors or other unexpected situations.

We use `.catch()` to handle rejected Promises.

### Example

```javascript
const userPromise = Promise.resolve("User details loaded");

const ordersPromise = Promise.reject(
    new Error("Unable to load orders")
);

Promise.all([userPromise, ordersPromise])
    .then((results) => {
        console.log(results);
    })
    .catch((error) => {
        console.log("Error:", error.message);
    });
```

**Output:**

```text
Error: Unable to load orders
```

**Explanation:**

1. The user Promise is fulfilled.
2. The orders Promise is rejected.
3. `Promise.all()` returns a rejected Promise.
4. The `.catch()` method handles the error.

### Why Is Error Handling Important?

- Prevents unhandled Promise rejections.
- Helps identify problems in asynchronous operations.
- Allows meaningful error messages to be displayed.
- Makes applications more reliable.
- Helps applications respond properly when an operation fails.

**Remember:** Always consider what should happen when an asynchronous operation fails, not just when it succeeds.

---

## 4. Promisifying Callback-Based Functions

**Promisification** means converting a callback-based function into a function that returns a Promise.

This allows us to use `.then()` and `.catch()` instead of directly handling callbacks.

### Example 1: Promisifying `setTimeout()`

The `setTimeout()` function accepts a callback that executes after a specified delay. We can wrap it inside a Promise.

```javascript
function delay(ms) {
    return new Promise((resolve) => {
        setTimeout(resolve, ms);
    });
}

delay(2000)
    .then(() => {
        console.log("Task completed");
    });
```

**Output (after approximately 2 seconds):**

```text
Task completed
```

**Explanation:**

1. `delay()` creates and returns a Promise.
2. `setTimeout()` schedules the `resolve()` function.
3. After approximately 2 seconds, `resolve()` is called.
4. The Promise is fulfilled and `.then()` executes.

### Example 2: Promisifying `fs.readFile()`

In Node.js, `fs.readFile()` uses a callback to handle file-reading results.

We can convert it into a Promise-based function using `util.promisify()`.

```javascript
const fs = require("fs");
const { promisify } = require("util");

const readFile = promisify(fs.readFile);

readFile("sample.txt", "utf8")
    .then((data) => {
        console.log(data);
    })
    .catch((error) => {
        console.log("Error:", error.message);
    });
```

**Output (if `sample.txt` contains `Hello JavaScript`):**

```text
Hello JavaScript
```

**Explanation:**

- `fs` provides file system operations in Node.js.
- `promisify()` converts the callback-based `fs.readFile()` function into a Promise-based function.
- `readFile()` returns a Promise.
- `.then()` receives the file content.
- `.catch()` handles errors, such as when the file does not exist.

**Note:** Keep `sample.txt` in the directory from which you execute the Node.js program.

**Remember:** Promisification makes callback-based functions easier to use with Promises.

---

## 5. Promise-Based Static Methods

JavaScript provides static methods on the `Promise` object to handle different asynchronous situations.

### 5.1 `Promise.resolve()`

Returns a Promise resolved with the given value.

**Example:**

```javascript
Promise.resolve("Login successful")
    .then((message) => {
        console.log(message);
    });
```

**Output:**

```text
Login successful
```

**Use:** When we need an already fulfilled Promise.

### 5.2 `Promise.reject()`

Returns a rejected Promise with the given reason.

**Example:**

```javascript
Promise.reject(new Error("Invalid password"))
    .catch((error) => {
        console.log(error.message);
    });
```

**Output:**

```text
Invalid password
```

**Use:** When we need an already rejected Promise.

### 5.3 `Promise.all()`

Fulfills when all input Promises fulfill. If any one rejects, the returned Promise rejects.

**Example:**

```javascript
const p1 = Promise.resolve(10);
const p2 = Promise.resolve(20);
const p3 = Promise.resolve(30);

Promise.all([p1, p2, p3])
    .then((results) => {
        console.log(results);
    });
```

**Output:**

```text
[10, 20, 30]
```

**Use:** When all operations must succeed.

### 5.4 `Promise.allSettled()`

Waits for all input Promises to settle, whether fulfilled or rejected.

It returns an array containing the status and result of every Promise.

**Example:**

```javascript
const p1 = Promise.resolve("File uploaded");
const p2 = Promise.reject("File upload failed");

Promise.allSettled([p1, p2])
    .then((results) => {
        console.log(results);
    });
```

**Output:**

```text
[
  { status: 'fulfilled', value: 'File uploaded' },
  { status: 'rejected', reason: 'File upload failed' }
]
```

**Use:** When we need to know the outcome of every operation, including failures.

### 5.5 `Promise.any()`

Fulfills as soon as any one input Promise fulfills.

It ignores rejected Promises as long as at least one Promise fulfills. If all input Promises reject, it rejects with an `AggregateError`.

It returns the first Promise that fulfills, regardless of its position in the input array.

**Example:**

```javascript
const server1 = Promise.reject("Server 1 unavailable");
const server2 = Promise.resolve("Server 2 connected");
const server3 = Promise.resolve("Server 3 connected");

Promise.any([server1, server2, server3])
    .then((result) => {
        console.log(result);
    });
```

**Output:**

```text
Server 2 connected
```

**Use:** When the first successful result is enough.

### 5.6 `Promise.race()`

Settles as soon as the first input Promise settles. The result can be either fulfilled or rejected.

**Example:**

```javascript
const fastTask = new Promise((resolve) => {
    setTimeout(() => resolve("Fast task completed"), 1000);
});

const slowTask = new Promise((resolve) => {
    setTimeout(() => resolve("Slow task completed"), 2000);
});

Promise.race([fastTask, slowTask])
    .then((result) => {
        console.log(result);
    });
```

**Output (after approximately 1 second):**

```text
Fast task completed
```

**Use:** When we need the outcome of whichever operation settles first.

---

## 6. Comparison of Promise Methods

| Method | Behaviour |
|---|---|
| `Promise.resolve()` | Returns a fulfilled Promise. |
| `Promise.reject()` | Returns a rejected Promise. |
| `Promise.all()` | Fulfills when all Promises fulfill; rejects if any rejects. |
| `Promise.allSettled()` | Waits for all Promises to settle. |
| `Promise.any()` | Fulfills with the first successful result. |
| `Promise.race()` | Settles with the first settled Promise. |

---

## 7. Quick Revision

| Concept | Key Point |
|---|---|
| Promise Chaining | Executes dependent asynchronous operations one after another. |
| `Promise.all()` | Waits for all Promises to fulfill. |
| Error Handling | Uses `.catch()` to handle rejected Promises. |
| Promisification | Converts callback-based functions into Promise-based functions. |
| `Promise.resolve()` | Creates a fulfilled Promise. |
| `Promise.reject()` | Creates a rejected Promise. |
| `Promise.allSettled()` | Returns the outcome of every Promise. |
| `Promise.any()` | Returns the first fulfilled result. |
| `Promise.race()` | Returns the outcome of the first settled Promise. |

**Key takeaway:** Promise methods help us manage multiple asynchronous operations. Understanding how each method behaves helps us choose the right approach for different situations.
