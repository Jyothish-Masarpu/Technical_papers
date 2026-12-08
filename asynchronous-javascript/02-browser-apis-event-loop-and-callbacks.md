# Browser APIs, Event Loop and Callbacks

## 1. What Are Web Browser APIs?

JavaScript runs inside an environment such as a web browser. The browser provides additional features called **Web APIs**, which allow JavaScript to interact with the browser and perform different tasks.

### Common Web Browser APIs

| API | Purpose |
|---|---|
| DOM API | Accesses and modifies HTML elements. |
| Fetch API | Makes network requests to servers. |
| Timer API | Provides `setTimeout()` and `setInterval()`. |
| Geolocation API | Accesses the device's location with permission. |
| Event API | Handles events such as clicks and keyboard input. |

### Example: Handling a Button Click

**HTML:**

```html
<button id="submitBtn">Submit</button>
```

**JavaScript:**

```javascript
const button = document.querySelector("#submitBtn");

button.addEventListener("click", () => {
    console.log("Button clicked!");
});
```

**Output when the button is clicked:**

```text
Button clicked!
```

**Explanation:**

- `document.querySelector()` selects the button from the webpage.
- `addEventListener()` registers a click event handler.
- When the user clicks the button, the browser triggers the callback.

**Remember:** Web Browser APIs provide browser-related functionality that JavaScript can use.

---

## 2. What Is the Event Loop?

The **Event Loop** is responsible for coordinating JavaScript execution with callbacks waiting to run.

It checks whether the Call Stack is empty and allows waiting callbacks to execute at the appropriate time.

### Main Components

| Component | Purpose |
|---|---|
| Call Stack | Executes JavaScript functions. |
| Web APIs | Provide browser features such as events and network requests. |
| Task Queue | Holds callbacks waiting to execute as tasks. |
| Microtask Queue | Holds Promise callbacks such as `.then()` and `.catch()`. |
| Event Loop | Coordinates the execution of waiting callbacks. |

### How Does the Event Loop Work?

Let's understand it using a button click and a Promise.

**HTML:**

```html
<button id="clickBtn">Click Me</button>
```

**JavaScript:**

```javascript
const button = document.querySelector("#clickBtn");

button.addEventListener("click", () => {
    console.log("Click handler started");

    Promise.resolve().then(() => {
        console.log("Promise callback");
    });

    console.log("Click handler ended");
});
```

**Output when the button is clicked:**

```text
Click handler started
Click handler ended
Promise callback
```

**How it works:**

1. The browser detects the button click and schedules its event handler.
2. The event handler starts executing.
3. `"Click handler started"` is printed.
4. `Promise.resolve().then()` schedules a callback in the Microtask Queue.
5. `"Click handler ended"` is printed.
6. The event handler finishes, and the Call Stack becomes empty.
7. The Event Loop allows the Promise callback to execute.
8. `"Promise callback"` is printed.

### Microtask Queue vs Task Queue

JavaScript processes microtasks before moving to the next task.

| Microtask Queue | Task Queue |
|---|---|
| Handles Promise callbacks. | Handles callbacks from events and timers. |
| Higher priority than the next task. | Processed after the microtask queue is drained. |
| Example: `.then()`, `.catch()`. | Example: Click event handlers, `setTimeout()` callbacks. |

**Important points:**

- Synchronous code executes first.
- Promise callbacks are processed as microtasks.
- Microtasks are processed before the next task.
- The Event Loop coordinates when waiting callbacks can execute.

**Remember:** The Event Loop helps JavaScript handle asynchronous operations without blocking the main execution thread.

---

## 3. What Is Callback Hell?

**Callback Hell** occurs when multiple callbacks are nested inside one another to perform a sequence of asynchronous operations.

As the nesting increases, the code becomes difficult to read, understand and maintain.

It is also known as the **Pyramid of Doom**.

### Example

Imagine an application that performs three operations:

1. Get user details.
2. Get the user's orders.
3. Get the details of an order.

```javascript
getUser(1, function (user) {
    console.log(user);

    getOrders(user.id, function (orders) {
        console.log(orders);

        getOrderDetails(orders[0], function (details) {
            console.log(details);
        });
    });
});
```

**Explanation:**

- `getUser()` retrieves user information.
- Once the user is available, `getOrders()` retrieves their orders.
- Once the orders are available, `getOrderDetails()` retrieves the order details.

Each operation depends on the result of the previous operation, creating nested callbacks.

*Note: These function names represent hypothetical asynchronous operations.*

### Problems with Callback Hell

- Difficult to read and understand.
- Difficult to debug and maintain.
- Error handling becomes complicated.
- Deep nesting makes code harder to manage.

**Remember:** Promises provide a cleaner way to handle sequences of asynchronous operations.

---

## 4. What Is Inversion of Control in Callbacks?

**Inversion of Control (IoC)** occurs when we pass a callback function to another function and give that function control over when and how the callback is executed.

In simple terms, we write the callback, but another function decides when to execute it.

### Example

```javascript
function processTask(callback) {
    console.log("Processing task");

    callback();
}

processTask(function () {
    console.log("Task completed");
});
```

**Output:**

```text
Processing task
Task completed
```

**Explanation:**

1. We define a callback function.
2. We pass it to `processTask()`.
3. `processTask()` decides when to execute the callback.
4. The callback executes when `callback()` is called.

Here, control over callback execution is given to `processTask()`.

### Why Can This Be a Problem?

When we pass a callback to another function, we depend on that function to execute it correctly.

For example, it might:

- Never execute the callback.
- Execute it more than once.
- Execute it at an unexpected time.
- Pass an unexpected result.

This makes it harder to control asynchronous operations.

**Remember:** Inversion of Control means handing over control of callback execution to another function. Promises provide a more structured way to manage asynchronous results and errors.

---

## 5. Quick Revision

| Concept | Meaning |
|---|---|
| Web Browser APIs | Browser-provided features used by JavaScript. |
| Event Loop | Coordinates the Call Stack and callback execution. |
| Call Stack | Executes JavaScript functions. |
| Task Queue | Holds callbacks waiting to execute as tasks. |
| Microtask Queue | Holds Promise-related callbacks. |
| Callback Hell | Deeply nested callbacks that make code difficult to manage. |
| Inversion of Control | Giving another function control over callback execution. |

**Key takeaway:** Web APIs provide browser functionality, and the Event Loop coordinates asynchronous execution. However, deeply nested callbacks and handing over callback control can make code difficult to manage. Promises help solve these problems.
