# Promise Chaining and Error Handling

## 1. How to Chain Promises Using `.then()`

Promise chaining means connecting multiple `.then()` methods to execute asynchronous operations one after another.

Each `.then()` receives the result returned by the previous `.then()`.

### Example

```javascript
const orderPromise = new Promise((resolve) => {
    resolve(1001);
});

orderPromise
    .then((orderId) => {
        console.log("Order ID:", orderId);
        return "Order confirmed";
    })
    .then((message) => {
        console.log(message);
        return "Preparing order";
    })
    .then((status) => {
        console.log(status);
    });
```

**Output:**

```text
Order ID: 1001
Order confirmed
Preparing order
```

**How it works:**

1. The Promise is fulfilled with the order ID `1001`.
2. The first `.then()` receives the order ID and returns `"Order confirmed"`.
3. The second `.then()` receives that returned value and returns `"Preparing order"`.
4. The third `.then()` receives and prints the final status.

**Remember:**
- Every `.then()` returns a new Promise.
- The next `.then()` receives the value returned by the previous one.
- If a `.then()` returns another Promise, the next `.then()` waits for it to settle.

---

## 2. How to Handle Errors Using `.catch()`

The `.catch()` method is used to handle errors or rejected Promises in a Promise chain.

### Example

```javascript
const paymentPromise = new Promise((resolve, reject) => {
    reject("Payment failed");
});

paymentPromise
    .then((message) => {
        console.log(message);
    })
    .catch((error) => {
        console.log("Error:", error);
    });
```

**Output:**

```text
Error: Payment failed
```

**How it works:**

1. The Promise is rejected with `"Payment failed"`.
2. The `.then()` callback is skipped because the Promise was rejected.
3. The `.catch()` method receives the rejection reason.
4. The error message is printed.

### Important: Errors Thrown Inside `.then()`

An error thrown inside a `.then()` callback automatically rejects the Promise returned by that `.then()`.

**Example: When `.catch()` Exists**

```javascript
Promise.resolve("Order received")
    .then((message) => {
        console.log(message);
        throw new Error("Something went wrong");
    })
    .catch((error) => {
        console.log("Error:", error.message);
    });
```

**Output:**

```text
Order received
Error: Something went wrong
```

**Explanation:**

- The first `.then()` executes successfully.
- `throw new Error()` creates an error and rejects the Promise returned by `.then()`.
- The `.catch()` handles that error.

**Example: When `.catch()` Does Not Exist**

```javascript
Promise.resolve("Order received")
    .then((message) => {
        console.log(message);
        throw new Error("Something went wrong");
    });
```

**Output:**

```text
Order received
```

The error is not handled by this chain because there is no `.catch()` attached.

The resulting Promise becomes rejected. If no rejection handler is attached, the runtime may report an unhandled Promise rejection.

**Remember:** Always handle Promise rejections to avoid unhandled errors.

---

## 3. `finally()` Block in a Promise Chain

The `.finally()` method executes after a Promise settles, whether it is fulfilled or rejected.

It is generally used for cleanup operations, such as hiding a loading indicator or closing a resource.

### Example

```javascript
const paymentPromise = new Promise((resolve) => {
    resolve("Payment successful");
});

paymentPromise
    .then((message) => {
        console.log(message);
    })
    .catch((error) => {
        console.log("Error:", error);
    })
    .finally(() => {
        console.log("Payment process completed");
    });
```

**Output:**

```text
Payment successful
Payment process completed
```

**How it works:**

1. The Promise is fulfilled.
2. The `.then()` method handles the successful result.
3. The `.finally()` method executes after the Promise settles.

**Important points:**

- `.finally()` executes whether the Promise is fulfilled or rejected.
- It does not normally receive the fulfillment value or rejection reason.
- It is commonly used for cleanup operations.
- Unless it throws an error or returns a rejected Promise, it preserves the original outcome.

---

## 4. Why Is `.catch()` Generally Placed Towards the End?

Placing `.catch()` towards the end of a Promise chain is a common practice because it allows us to handle errors from multiple preceding operations in one place.

### Example

```javascript
Promise.resolve("User found")
    .then((message) => {
        console.log(message);
        throw new Error("Failed to load profile");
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
User found
Error: Failed to load profile
```

**Explanation:**

- The first `.then()` executes and throws an error.
- The next `.then()` is skipped because the Promise is rejected.
- The `.catch()` handles the error.

**Why place it towards the end?**

- It handles errors from multiple operations in the chain.
- It avoids writing separate error handlers after every `.then()`.
- It keeps error handling in one place.

**Note:** `.catch()` does not have to be at the end. It can also be placed in the middle of a chain to handle an error and recover, allowing the remaining chain to continue.

---

## 5. Quick Revision

| Method / Concept | Purpose |
|---|---|
| `.then()` | Handles a fulfilled Promise and continues the chain. |
| `.catch()` | Handles rejected Promises and errors. |
| `.finally()` | Executes after a Promise settles, regardless of its outcome. |
| `throw new Error()` | Throws an error and rejects the Promise returned by the current `.then()`. |
| Promise chaining | Connects multiple asynchronous operations in sequence. |
| `.catch()` at the end | Provides a common place to handle errors from preceding operations. |

**Key takeaway:** Promise chaining helps execute asynchronous operations in sequence. Use `.then()` to process results, `.catch()` to handle errors, and `.finally()` for cleanup operations.
