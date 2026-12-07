# Modern JavaScript Features

Modern JavaScript provides several features that make code shorter, cleaner and easier to maintain.

## 1. Spread Operator

The spread operator (`...`) is used to expand elements of an array or properties of an object.

It is commonly used to copy arrays, combine arrays and copy or update objects.

### Using Spread with Arrays

We can use the spread operator to copy an array.

```javascript
const numbers = [10, 20, 30];

const copiedNumbers = [...numbers];

console.log(copiedNumbers);
```

**Output:**

```text
[10, 20, 30]
```

### Combining Arrays

```javascript
const first = [10, 20];
const second = [30, 40];

const result = [...first, ...second];

console.log(result);
```

**Output:**

```text
[10, 20, 30, 40]
```

### Using Spread with Objects

We can copy properties from one object into another.

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

const updatedStudent = {
    ...student,
    course: "JavaScript"
};

console.log(updatedStudent);
```

**Output:**

```text
{ name: "Jyothish", age: 22, course: "JavaScript" }
```

**Remember:** The spread operator creates a shallow copy. Nested objects and arrays are still shared between the original and copied structures.

---

## 2. Template Literals

Template literals provide an easy way to work with strings.

They use backticks (`` ` ``) instead of single or double quotes.

We can use template literals to insert variables and expressions directly into a string.

### Example

```javascript
const name = "Jyothish";
const age = 22;

const message = `My name is ${name} and I am ${age} years old.`;

console.log(message);
```

**Output:**

```text
My name is Jyothish and I am 22 years old.
```

### Using Expressions

We can also perform calculations inside `${}`.

```javascript
const a = 10;
const b = 20;

console.log(`The sum is ${a + b}`);
```

**Output:**

```text
The sum is 30
```

### Multi-line Strings

Template literals allow us to write strings across multiple lines.

```javascript
const message = `Hello,
Welcome to JavaScript.
Keep learning!`;

console.log(message);
```

**Output:**

```text
Hello,
Welcome to JavaScript.
Keep learning!
```

Template literals make string formatting easier and more readable.

---

## 3. Default Parameters

Default parameters allow us to assign default values to function parameters.

If an argument is not provided, the default value is used.

### Example

```javascript
function greet(name = "Guest") {
    console.log(`Hello, ${name}!`);
}

greet("Jyothish");
greet();
```

**Output:**

```text
Hello, Jyothish!
Hello, Guest!
```

In the second function call, no argument is passed, so JavaScript uses `"Guest"`.

### Default Parameter with Calculations

```javascript
function calculateTotal(price, quantity = 1) {
    return price * quantity;
}

console.log(calculateTotal(500, 3));
console.log(calculateTotal(500));
```

**Output:**

```text
1500
500
```

**Remember:** Default parameters are used when an argument is missing or its value is `undefined`. They are not used when the argument is `null`, `0` or an empty string.

---

## 4. Destructuring

Destructuring is a JavaScript feature that allows us to extract values from arrays or properties from objects and store them in variables.

### Array Destructuring

We can extract array elements into separate variables.

```javascript
const fruits = ["Apple", "Banana", "Mango"];

const [first, second, third] = fruits;

console.log(first);
console.log(second);
console.log(third);
```

**Output:**

```text
Apple
Banana
Mango
```

We can also skip elements.

```javascript
const numbers = [10, 20, 30];

const [first, , third] = numbers;

console.log(first);
console.log(third);
```

**Output:**

```text
10
30
```

### Object Destructuring

We can extract object properties using their property names.

```javascript
const student = {
    name: "Jyothish",
    age: 22,
    course: "JavaScript"
};

const { name, age } = student;

console.log(name);
console.log(age);
```

**Output:**

```text
Jyothish
22
```

### Renaming Variables

We can assign a different variable name while destructuring an object.

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

const { name: studentName } = student;

console.log(studentName);
```

**Output:**

```text
Jyothish
```

### Default Values in Destructuring

We can provide default values when a property or array element is `undefined`.

```javascript
const student = {
    name: "Jyothish"
};

const { name, course = "JavaScript" } = student;

console.log(name);
console.log(course);
```

**Output:**

```text
Jyothish
JavaScript
```

Destructuring makes it easier to access values without repeatedly using property names or array indexes.

---

## 5. Difference Between == and ===

JavaScript provides two operators to compare values: `==` and `===`.

### Loose Equality (==)

The `==` operator compares two values after performing type conversion when necessary.

**Example:**

```javascript
console.log(10 == "10");
console.log(5 == 10);
```

**Output:**

```text
true
false
```

Here, JavaScript converts the string `"10"` into a number before comparing.

### Strict Equality (===)

The `===` operator compares both the value and the data type.

It does not perform automatic type conversion.

**Example:**

```javascript
console.log(10 === "10");
console.log(10 === 10);
```

**Output:**

```text
false
true
```

### Comparison

| Feature | `==` | `===` |
|---|---|---|
| Comparison | Compares values after type conversion when needed | Compares value and type |
| Type conversion | Yes | No |
| Behaviour | Can produce unexpected results | More predictable |

**Best Practice:** Prefer `===` in most situations because it avoids unexpected type conversions.

---

## 6. Why value === undefined Is Better Than !value

In JavaScript, `undefined` means that a value has not been assigned or is missing.

We should use `value === undefined` when we specifically want to check whether a value is undefined.

Using `!value` checks whether a value is falsy. It does not check only for `undefined`.

### Example Using !value

```javascript
const values = [undefined, null, 0, "", false];

values.forEach(value => {
    if (!value) {
        console.log("Value is missing");
    }
});
```

**Output:**

```text
Value is missing
Value is missing
Value is missing
Value is missing
Value is missing
```

All these values are falsy, but they are not the same.

### Example Using === undefined

```javascript
const value = 0;

if (value === undefined) {
    console.log("Value is undefined");
} else {
    console.log("Value is:", value);
}
```

**Output:**

```text
Value is: 0
```

The condition checks only whether the value is `undefined`.

### Comparison

| Expression | What it checks |
|---|---|
| `!value` | Whether the value is falsy |
| `value === undefined` | Whether the value is exactly `undefined` |
| `value === null` | Whether the value is exactly `null` |

**Remember:** Use `value === undefined` when checking specifically for undefined. Use `!value` only when you want to check for any falsy value.

---

## 7. Difference Between null and undefined

Both `null` and `undefined` represent the absence of a value, but they are used in different situations.

### Undefined

`undefined` usually means a variable has been declared but has not been assigned a value.

**Example:**

```javascript
let age;

console.log(age);
console.log(typeof age);
```

**Output:**

```text
undefined
undefined
```

### Null

`null` represents an intentional absence of a value.

**Example:**

```javascript
const selectedUser = null;

console.log(selectedUser);
console.log(typeof selectedUser);
```

**Output:**

```text
null
object
```

The `typeof null` result is `"object"` because of a historical JavaScript behaviour.

### Comparison

| Feature | undefined | null |
|---|---|---|
| Meaning | Value has not been assigned | Intentional absence of value |
| Type using `typeof` | `"undefined"` | `"object"` |
| Common usage | Missing or uninitialized values | Explicitly empty values |

### Equality Example

```javascript
console.log(null == undefined);
console.log(null === undefined);
```

**Output:**

```text
true
false
```

The `==` operator treats them as equal, but the `===` operator considers them different because their types are different.

---

## References

- [MDN - Spread Syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
- [MDN - Template Literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
- [MDN - Default Parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
- [MDN - Destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring)
- [MDN - Equality Comparisons](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)
- [MDN - Undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)
- [MDN - Null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null)
