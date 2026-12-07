# JavaScript Error Handling and Debugging

## 1. Error Handling in JavaScript

Errors can occur while executing a JavaScript program. They may happen because of invalid input, incorrect operations or unexpected situations.

Error handling helps us manage these situations without allowing the program to stop unexpectedly.

JavaScript provides `try`, `catch` and `finally` to handle errors.

### try...catch

- `try`: Contains the code that may produce an error.
- `catch`: Executes when an error occurs in the `try` block.
- `finally`: Executes after the `try` and `catch` blocks, whether an error occurs or not.

### Example

```javascript
try {
    const result = 10 / 0;

    console.log(result);

    console.log(userName);
} catch (error) {
    console.log("An error occurred:", error.message);
}
```

**Output:**

```text
Infinity
An error occurred: userName is not defined
```

The division does not produce an error in JavaScript. However, accessing `userName` causes a `ReferenceError`.

The `catch` block handles the error and displays its message.

### Using finally

The `finally` block executes whether an error occurs or not.

```javascript
try {
    console.log("Inside try block");

    const result = 10 / 0;

    console.log(result);
} catch (error) {
    console.log("An error occurred");
} finally {
    console.log("Execution completed");
}
```

**Output:**

```text
Inside try block
Infinity
Execution completed
```

The `finally` block is commonly used for cleanup operations, such as closing resources.

---

## 2. Throwing Errors

Sometimes JavaScript does not automatically detect a situation as an error, but we may want to stop the execution because a condition is not satisfied.

We can use the `throw` statement to create and throw an error.

### Example

```javascript
function withdraw(amount) {
    if (amount <= 0) {
        throw new Error("Amount must be greater than zero");
    }

    console.log("Withdrawal successful");
}

withdraw(0);
```

**Output:**

```text
Error: Amount must be greater than zero
```

The function throws an error when the withdrawal amount is zero or negative.

### Handling a Thrown Error

We can use `try...catch` to handle the error.

```javascript
function withdraw(amount) {
    if (amount <= 0) {
        throw new Error("Amount must be greater than zero");
    }

    return "Withdrawal successful";
}

try {
    console.log(withdraw(0));
} catch (error) {
    console.log(error.message);
}
```

**Output:**

```text
Amount must be greater than zero
```

The error is thrown inside the function and handled by the `catch` block.

---

## 3. Difference Between throw new Error() and throw a String

JavaScript allows us to throw different values using the `throw` statement.

However, throwing an `Error` object is the recommended approach.

### Using throw new Error()

```javascript
try {
    throw new Error("Something went wrong");
} catch (error) {
    console.log(error.message);
    console.log(error.name);
}
```

**Output:**

```text
Something went wrong
Error
```

`new Error()` creates an Error object containing useful information such as:

- Error message
- Error name
- Stack trace

### Using throw with a String

```javascript
try {
    throw "Something went wrong";
} catch (error) {
    console.log(error);
    console.log(typeof error);
}
```

**Output:**

```text
Something went wrong
string
```

Here, a string is thrown instead of an Error object.

### Comparison

| Feature | `throw new Error()` | `throw "Error message"` |
|---|---|---|
| Value thrown | Error object | String |
| Error message | Available through `.message` | The string itself |
| Error name | Available through `.name` | Not available |
| Stack trace | Available | Not automatically available |
| Recommended | Yes | No |

**Best Practice:** Always prefer `throw new Error("Error message")` because it provides better debugging information and a stack trace.

---

## 4. Reading Error Messages and Stack Traces

When an error occurs, JavaScript provides information that helps us understand what went wrong.

Two important things to check are:

1. Error message
2. Stack trace

### Error Message

The error message explains the problem.

For example:

```javascript
const student = undefined;

console.log(student.name);
```

**Example Error:**

```text
TypeError: Cannot read properties of undefined (reading 'name')
```

This tells us that we are trying to access the `name` property of an undefined value.

### Stack Trace

A stack trace shows where an error occurred and the sequence of function calls that led to it.

**Example:**

```javascript
function displayStudent() {
    showDetails();
}

function showDetails() {
    const student = undefined;

    console.log(student.name);
}

displayStudent();
```

**Example Stack Trace:**

```text
TypeError: Cannot read properties of undefined (reading 'name')
    at showDetails
    at displayStudent
```

The stack trace helps us identify:

- The function where the error occurred.
- The sequence of function calls.
- The location in the code that needs to be checked.

### How to Read an Error

Whenever an error occurs:

1. Read the error type, such as `TypeError` or `ReferenceError`.
2. Read the error message carefully.
3. Check the file name and line number.
4. Follow the stack trace to understand how the code reached that point.
5. Inspect the variables involved.
6. Fix the actual cause instead of changing code randomly.

**Important:** Do not ignore error messages. They often provide the exact information needed to find the problem.

### Daily Error-Handling Practice

For two weeks, practise reading and debugging different errors every day.

Try examples involving:

- `ReferenceError`
- `TypeError`
- `SyntaxError`
- Incorrect function arguments
- Accessing missing object properties
- Invalid array operations
- Incorrect variable names
- Unexpected `undefined` values

First, try to understand the error yourself. Then check the line number, read the stack trace and fix the issue.

The goal is to become comfortable finding and solving errors independently.

---

## 5. Importance of the catch Block

The `catch` block handles errors that occur inside the corresponding `try` block.

Without proper error handling, an uncaught error can stop the normal execution of the current code.

### Example Without Handling an Error

```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}

divide(10, 0);

console.log("Program completed");
```

**Output:**

```text
Error: Cannot divide by zero
```

The error is not handled, so the remaining code in the current execution flow does not run.

### Example With a catch Block

```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}

try {
    console.log(divide(10, 0));
} catch (error) {
    console.log("Error:", error.message);
}

console.log("Program completed");
```

**Output:**

```text
Error: Cannot divide by zero
Program completed
```

The `catch` block handles the error, allowing execution to continue after the `try...catch` statement.

### Why Is catch Important?

- It prevents errors from remaining unhandled.
- It helps display meaningful error messages.
- It makes debugging easier.
- It allows applications to handle unexpected situations.
- It helps maintain a better user experience.

**Remember:** A `catch` block should not simply hide errors. It should handle them properly or report them so the actual problem can be fixed.

---

## 6. Debugging Strategies

Debugging is the process of finding and fixing errors in a program.

It is an important skill because errors are a normal part of software development.

### 1. Read Error Messages

Always read the complete error message before changing the code.

It usually tells us the error type and where the problem occurred.

### 2. Use console.log()

We can use `console.log()` to check variable values and understand how the program executes.

**Example:**

```javascript
const price = 500;
const quantity = 3;

console.log("Price:", price);
console.log("Quantity:", quantity);

const total = price * quantity;

console.log("Total:", total);
```

**Output:**

```text
Price: 500
Quantity: 3
Total: 1500
```

### 3. Use Breakpoints

A breakpoint pauses program execution at a specific line.

Using browser developer tools or a code editor debugger, we can inspect variable values and follow the execution step by step.

### 4. Check Variable Names

Check whether variables are declared correctly and whether their names are spelled consistently.

JavaScript is case-sensitive.

For example, `studentName` and `studentname` are different identifiers.

### 5. Check Input Values

Unexpected input values can cause errors.

Check whether the values are `undefined`, `null`, empty strings or of an unexpected data type.

### 6. Debug One Problem at a Time

Avoid changing many lines of code at once.

Identify the problem, make one change and check whether it solves the issue.

### 7. Reproduce the Error

Try to reproduce the same error with the same input.

This makes it easier to understand the actual cause of the problem.

### 8. Test After Fixing

After fixing an error, test the code with different inputs to make sure the solution works correctly.

**Remember:** Good debugging is not about guessing. It is about understanding the error, finding its cause and fixing it carefully.

---

## References

- [MDN - Control Flow and Error Handling](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)
- [MDN - try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
- [MDN - throw](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/throw)
- [MDN - Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
- [MDN - TypeError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError)
- [MDN - ReferenceError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ReferenceError)
- [MDN - JavaScript Debugging](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors)
