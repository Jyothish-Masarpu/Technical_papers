# Promise Fundamentals

## 1. What Is a Promise?

A **Promise** is a JavaScript object that represents the eventual result of an asynchronous operation.

An asynchronous operation may complete successfully or fail. A Promise helps us handle both outcomes.

For example, when an application processes an online payment, the result may be successful or unsuccessful. A Promise can represent that result.

### Why Do We Need Promises?

Before Promises, callbacks were commonly used to handle asynchronous operations. When callbacks became deeply nested, the code was difficult to manage.

Promises provide a more structured way to handle asynchronous operations and their results.

---

## 2. How to Create a New Promise?

We can create a Promise using the `Promise` constructor and the `new` keyword.

### Syntax

```javascript
const myPromise = new Promise((resolve, reject) => {
    // Perform an operation

    resolve(value); // On success
    // reject(error); // On failure
});
```

The Promise constructor accepts a function called the **Executor Function**.

It receives two arguments:

- `resolve`: Used to fulfill the Promise with a value.
- `reject`: Used to reject the Promise with a reason or error.

Normally, we call either `resolve()` or `reject()` depending on the outcome of the operation. Once the Promise is settled, its state cannot change.

### Example: Payment Processing

```javascript
const paymentPromise = new Promise((resolve, reject) => {
    const paymentSuccessful = true;

    if (paymentSuccessful) {
        resolve("Payment successful");
    } else {
        reject("Payment failed");
    }
});
```

Here:

- `new Promise()` creates a Promise.
- If the payment is successful, `resolve()` fulfills the Promise.
- Otherwise, `reject()` rejects the Promise.

**Remember:** The executor function runs immediately when the Promise is created. The Promise's result is handled separately.

---

## 3. What Are the Different States of a Promise?

A Promise has three possible states:

| State | Description |
|---|---|
| Pending | The operation is still in progress. |
| Fulfilled | The operation completed successfully. |
| Rejected | The operation failed. |

### Understanding Promise States

A Promise starts in the **Pending** state. It eventually moves to either Fulfilled or Rejected.

```text
             Pending
                |
          +-----+-----+
          |           |
       resolve()   reject()
          |           |
      Fulfilled    Rejected
```

**Important points:**

- A Promise starts as Pending.
- `resolve()` fulfills the Promise.
- `reject()` rejects the Promise.
- Once fulfilled or rejected, the Promise is settled.
- A settled Promise cannot change its state again.

**Note:** Fulfilled and Rejected are settled states. Pending is the initial state.

---

## 4. How to Consume an Existing Promise?

Consuming a Promise means handling the result of a Promise that has already been created or returned by another function.

We commonly use `.then()` to handle a successful result.

### Example

```javascript
const paymentPromise = new Promise((resolve, reject) => {
    const paymentSuccessful = true;

    if (paymentSuccessful) {
        resolve("Payment successful");
    } else {
        reject("Payment failed");
    }
});

paymentPromise.then((message) => {
    console.log(message);
});
```

**Output:**

```text
Payment successful
```

**How it works:**

1. `paymentPromise` is created.
2. `resolve()` fulfills the Promise with `"Payment successful"`.
3. `.then()` handles the fulfilled value.
4. The value is received through the `message` parameter and printed.

### Consuming a Promise Returned by Fetch

The `fetch()` API returns a Promise. We can consume that Promise using `.then()`.

```javascript
fetch("https://jsonplaceholder.typicode.com/users/1")
    .then((response) => response.json())
    .then((user) => {
        console.log(user.name);
    });
```

**Explanation:**

- `fetch()` sends a request to the given URL and returns a Promise.
- The first `.then()` receives the response and converts it into JSON.
- `response.json()` also returns a Promise.
- The next `.then()` receives the parsed user data.
- Finally, the user's name is printed.

**Important:** `fetch()` rejects for network errors, but HTTP error responses such as `404 Not Found` do not automatically reject the Promise. We need to check `response.ok` to handle those cases.

We'll cover proper error handling in the next file.

---

## 5. Quick Revision

| Term | Meaning |
|---|---|
| Promise | Represents the eventual result of an asynchronous operation. |
| `new Promise()` | Creates a new Promise. |
| Executor Function | Function passed to the Promise constructor. |
| `resolve()` | Fulfills a Promise with a value. |
| `reject()` | Rejects a Promise with a reason or error. |
| Pending | Operation is still in progress. |
| Fulfilled | Operation completed successfully. |
| Rejected | Operation failed. |
| `.then()` | Handles a fulfilled Promise. |

**Key takeaway:** A Promise represents the result of an asynchronous operation. We create it using `new Promise()`, settle it using `resolve()` or `reject()`, and consume its result using methods such as `.then()`.
