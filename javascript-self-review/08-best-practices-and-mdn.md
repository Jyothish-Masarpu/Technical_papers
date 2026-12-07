# JavaScript Best Practices and MDN

## 1. What Is MDN?

MDN stands for Mozilla Developer Network. It is a documentation platform that provides information about web technologies such as JavaScript, HTML and CSS.

Developers use MDN to understand language features, check syntax, explore examples and learn how built-in methods work.

**MDN:** https://developer.mozilla.org/

## 2. How to Search on MDN

When working with JavaScript, we may come across methods or concepts that we do not understand.

Instead of depending only on random examples, we can use MDN to find reliable documentation.

### Example 1: Searching for an Array Method

Suppose we want to understand the `map()` method.

1. Open MDN.
2. Search for `JavaScript Array map`.
3. Open the Array.prototype.map() documentation.
4. Read the description and syntax.
5. Go through the examples.
6. Understand what the method returns and whether it modifies the original array.

### Example 2: Searching for a JavaScript Concept

Suppose we want to understand closures.

Search for:

```text
JavaScript closures MDN
```

Read the explanation and examples to understand how closures work.

### What Should We Check in MDN?

When reading documentation, pay attention to:

- What the method or concept does.
- Its syntax and parameters.
- What value it returns.
- Whether it modifies the original value.
- Examples and common use cases.
- Any important limitations or browser compatibility details.

**Remember:** Do not just copy examples from documentation. Try to understand what each line does and why it is used.

---

## 3. JavaScript Coding Best Practices

Writing code that works is important, but writing code that is easy to understand and maintain is equally important.

Following good coding practices helps us avoid mistakes and makes collaboration easier.

### 1. Use Proper Indentation

Indentation makes code easier to read by showing the structure of blocks.

**Not Recommended:**

```javascript
function calculateTotal(price, quantity) {
const total = price * quantity;
console.log(total);
}
```

**Recommended:**

```javascript
function calculateTotal(price, quantity) {
    const total = price * quantity;
    console.log(total);
}
```

Use consistent indentation throughout the project. Follow the indentation rules provided by the project or LMS.

### 2. Use Meaningful Variable Names

Variable names should explain what the variable stores.

**Not Recommended:**

```javascript
const x = 500;
const y = 3;

const z = x * y;
```

**Recommended:**

```javascript
const price = 500;
const quantity = 3;

const total = price * quantity;
```

Meaningful names make code easier to understand without requiring additional comments.

### 3. Follow Proper Naming Conventions

JavaScript commonly uses camelCase for variables and functions.

**Example:**

```javascript
const studentName = "Jyothish";
const totalMarks = 450;

function calculateAverage() {
    return totalMarks / 5;
}
```

Some common naming practices:

| Element | Naming Convention | Example |
|---|---|---|
| Variables | camelCase | `studentName` |
| Functions | camelCase | `calculateTotal()` |
| Constants | camelCase for ordinary constants | `totalAmount` |
| Classes | PascalCase | `StudentDetails` |

For constants representing fixed values, uppercase names with underscores are also commonly used.

```javascript
const MAX_RETRY_COUNT = 3;
const API_BASE_URL = "https://example.com";
```

### 4. Use Meaningful Loop Variable Names

Loop variables should make it clear what each iteration represents.

**Not Recommended:**

```javascript
const students = ["Jyothish", "Rahul", "Kiran"];

for (let i = 0; i < students.length; i++) {
    console.log(students[i]);
}
```

**Recommended:**

```javascript
const students = ["Jyothish", "Rahul", "Kiran"];

for (let studentIndex = 0; studentIndex < students.length; studentIndex++) {
    console.log(students[studentIndex]);
}
```

For simple loops, `i` is perfectly acceptable. However, descriptive names can improve readability when loops are more complex or nested.

### 5. Prefer const and let Over var

Use `const` when a variable does not need reassignment.

Use `let` when its value needs to change.

Avoid `var` in modern JavaScript because of its function scope and redeclaration behaviour.

**Example:**

```javascript
const company = "MountBlue";

let experience = 0;

experience = 1;

console.log(company);
console.log(experience);
```

### 6. Use Strict Equality

Prefer `===` instead of `==` when comparing values.

**Example:**

```javascript
const age = 22;

if (age === 22) {
    console.log("Age matches");
}
```

Strict equality avoids unexpected results caused by automatic type conversion.

### 7. Avoid Unnecessary Global Variables

Keep variables within the smallest scope possible.

Instead of sharing and modifying global variables, pass values through function parameters and return results when needed.

**Example:**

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

### 8. Keep Functions Small and Focused

A function should ideally perform one clear task.

Avoid writing very large functions that handle unrelated operations.

**Example:**

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}

function displayTotal(total) {
    console.log("Total:", total);
}

const total = calculateTotal(500, 3);

displayTotal(total);
```

**Output:**

```text
Total: 1500
```

Here, one function calculates the total and another displays it.

### 9. Avoid Repeating Code

If the same logic is needed in multiple places, consider creating a reusable function.

**Not Recommended:**

```javascript
console.log(10 * 2);
console.log(20 * 2);
console.log(30 * 2);
```

**Recommended:**

```javascript
function doubleNumber(number) {
    return number * 2;
}

console.log(doubleNumber(10));
console.log(doubleNumber(20));
console.log(doubleNumber(30));
```

**Output:**

```text
20
40
60
```

Reusable functions reduce duplication and make future changes easier.

### 10. Use Comments Where Necessary

Comments should explain why something is done when the reason is not obvious.

Avoid writing comments that simply repeat what the code already says.

**Example:**

```javascript
// Apply the discount before calculating the final amount.
function calculateFinalPrice(price, discount) {
    return price - discount;
}
```

### 11. Handle Errors Properly

Use `try...catch` when an operation may throw an error and the application needs to handle it.

Use meaningful error messages so that problems can be understood easily.

```javascript
try {
    throw new Error("Invalid student details");
} catch (error) {
    console.error(error.message);
}
```

**Output:**

```text
Invalid student details
```

### 12. Avoid Unnecessary Code

Keep code simple and remove unused variables, unnecessary conditions and duplicate statements.

Write code that solves the problem without making it unnecessarily complicated.

### 13. Use Consistent Formatting

Maintain consistency throughout the project.

Follow the agreed formatting rules for:

- Indentation
- Spaces around operators
- Braces
- Semicolons
- Quotes
- Line breaks

A formatter such as Prettier can help maintain consistent formatting.

---

## 4. General Coding Practices to Follow

Before submitting code, check the following:

- Use meaningful variable and function names.
- Follow consistent indentation.
- Prefer `const` and `let` over `var`.
- Use strict equality (`===`) when appropriate.
- Avoid unnecessary global variables.
- Keep functions small and reusable.
- Avoid repeating the same code.
- Handle errors properly.
- Remove unused variables and unnecessary code.
- Use comments only when they add useful information.
- Check edge cases before considering a problem complete.
- Follow the coding standards and instructions provided on the LMS.

**Remember:** Good code should not only produce the correct output. It should also be readable, consistent and easy for another developer to understand.

---

## References

- [MDN - JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [MDN - JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)
- [MDN - JavaScript Best Practices](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Code_style_guide/JavaScript)
- [MDN - JavaScript Data Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
- [Prettier - Documentation](https://prettier.io/docs/)
