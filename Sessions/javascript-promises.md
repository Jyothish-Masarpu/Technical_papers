# JavaScript Promises

## Topics Covered

1. What Is a Promise?
2. How to Create a New Promise
3. Different States of a Promise
4. How to Consume an Existing Promise
5. Complete Code Example

---

## 1. What Is a Promise?

A **Promise** is a JavaScript object that represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

### Key Terms

* **JavaScript object:** A Promise is a built-in object provided by JavaScript.
* **Asynchronous operation:** An operation whose result becomes available later, allowing the rest of the program to continue running without waiting.
* **Eventual completion:** The operation completes successfully in the future.
* **Failure:** The operation fails instead of completing successfully.
* **Resulting value:** The Promise provides a *fulfillment value* on success or a *rejection reason* on failure.

### Why Do We Need Promises?

JavaScript applications frequently perform operations that take time, such as:

* Sending requests to a server
* Fetching data from an API
* Reading files
* Waiting for a timer

Promises provide a clean, structured way to handle the eventual success or failure of these operations.

### A Simple Promise

```javascript
const responsePromise = new Promise((resolve, reject) => {
    resolve("Data received successfully.");
});
```

**Explanation:**

* `new Promise()` creates a Promise object.
* The function passed to the constructor is called the **executor function**.
* `resolve()` fulfills the Promise with the given value.
* The Promise is now fulfilled, though nothing is printed automatically.

> **Note:** A Promise does not automatically make an operation asynchronous. The executor function runs immediately; the operation inside it determines whether asynchronous work takes place.

---

## 2. How to Create a New Promise

JavaScript provides the built-in `Promise` constructor. We use the `new` keyword to create a Promise.

### Syntax

```javascript
const myPromise = new Promise((resolve, reject) => {
    // Operation to be performed
});
```

### Anatomy of a Promise

| Code | Explanation |
| :--- | :--- |
| `new Promise()` | Creates a new Promise object. |
| `resolve` | Function used to fulfill the Promise. |
| `reject` | Function used to reject the Promise. |
| Executor function | Function passed to the Promise constructor. |

### Example 1: Creating a Fulfilled Promise

```javascript
const dataPromise = new Promise((resolve, reject) => {
    resolve("Data loaded successfully.");
});
```

**Execution:**

1. JavaScript creates a new Promise.
2. The executor function runs immediately.
3. `resolve()` is called.
4. The Promise becomes **fulfilled** with the supplied value.

### Example 2: Creating a Rejected Promise

```javascript
const dataPromise = new Promise((resolve, reject) => {
    reject("Unable to load data.");
});
```

**Execution:**

1. A new Promise is created.
2. The executor function runs immediately.
3. `reject()` is called.
4. The Promise becomes **rejected** with the supplied reason.

### Important Points

* The executor function executes immediately when the Promise is constructed.
* `resolve` and `reject` are functions supplied by JavaScript (they are not keywords).
* Calling `resolve()` or `reject()` settles the Promise.
* If neither is called, the Promise remains **pending**.

---

## 3. Different States of a Promise

A Promise has exactly **three states**:

1. **Pending:** The initial state. The operation has not settled yet.
2. **Fulfilled:** The operation completed successfully, and the Promise has a fulfillment value.
3. **Rejected:** The operation failed, and the Promise has a rejection reason.

### State Transition Diagram

```text
             Promise created
                    |
                    v
                 PENDING
                    |
          +---------+---------+
          |                   |
      resolve()           reject()
          |                   |
          v                   v
      FULFILLED            REJECTED
       (success)            (failure)
```

### Pending State Example

```javascript
const taskPromise = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve("Task completed.");
    }, 2000);
});
```

* The Promise starts in the **pending** state.
* `setTimeout()` schedules the callback to run after 2 seconds.
* Until `resolve()` is called, the Promise remains pending.
* After 2 seconds, it transitions to **fulfilled**.

### Fulfilled State Example

```javascript
const taskPromise = new Promise((resolve, reject) => {
    resolve("Task completed.");
});
```

### Rejected State Example

```javascript
const taskPromise = new Promise((resolve, reject) => {
    reject("Task could not be completed.");
});
```

### Key Rules

1. Every newly created Promise starts in the **pending** state.
2. A pending Promise can transition to either **fulfilled** or **rejected**.
3. Both fulfilled and rejected are called **settled** states.
4. Once settled, a Promise's state is final and cannot change.
5. Only the first settlement takes effect (e.g., calling `reject()` after `resolve()` has no effect).

---

## 4. How to Consume an Existing Promise

Creating a Promise is only half the work; we also need to handle the result it produces. **Consuming a Promise** means attaching handlers to process its eventual fulfillment or rejection.

The three core methods for consuming a Promise are:

* `.then()`
* `.catch()`
* `.finally()`

### A. `.then()` — Handling Fulfillment

The `.then()` method handles the fulfilled value of a Promise.

```javascript
const dataPromise = new Promise((resolve, reject) => {
    resolve("Data loaded successfully.");
});

dataPromise.then((result) => {
    console.log(result);
});
```

**Output:**

```text
Data loaded successfully.
```

### B. `.catch()` — Handling Rejection

The `.catch()` method handles the rejection reason of a Promise.

```javascript
const dataPromise = new Promise((resolve, reject) => {
    reject("Unable to load data.");
});

dataPromise.catch((error) => {
    console.log(error);
});
```

**Output:**

```text
Unable to load data.
```

### C. `.finally()` — Executing After Settlement

The `.finally()` method runs after the Promise settles, regardless of whether it was fulfilled or rejected.

```javascript
const dataPromise = new Promise((resolve, reject) => {
    resolve("Data loaded successfully.");
});

dataPromise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    })
    .finally(() => {
        console.log("Promise execution completed.");
    });
```

**Output:**

```text
Data loaded successfully.
Promise execution completed.
```

> **Note:** `.finally()` does not receive the fulfillment value or rejection reason as an argument.

---

## 5. Complete Code Example

This single program demonstrates all four topics together: Promise creation, the pending state, fulfillment/rejection, and consumption.

```javascript
const operationPromise = new Promise((resolve, reject) => {
    console.log("Operation started.");

    const operationSuccessful = true;

    setTimeout(() => {
        if (operationSuccessful) {
            resolve("Operation completed successfully.");
        } else {
            reject("Operation failed.");
        }
    }, 2000);
});

operationPromise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    })
    .finally(() => {
        console.log("Operation process finished.");
    });
```

### Output (When `operationSuccessful = true`)

```text
Operation started.
(wait 2 seconds)
Operation completed successfully.
Operation process finished.
```

### Output (When `operationSuccessful = false`)

```text
Operation started.
(wait 2 seconds)
Operation failed.
Operation process finished.
```

### Step-by-Step Execution

1. `new Promise()` creates the Promise and runs the executor function immediately.
2. `"Operation started."` is printed to the console.
3. `setTimeout()` schedules the callback to run after 2 seconds; the Promise stays **pending** during this time.
4. After 2 seconds, the condition is checked and either `resolve()` or `reject()` settles the Promise.
5. `.then()` runs if fulfilled, or `.catch()` runs if rejected.
6. `.finally()` runs last in either case.