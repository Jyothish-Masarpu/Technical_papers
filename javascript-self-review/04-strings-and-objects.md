# JavaScript Strings and Objects

## 1. Popular String Utility Methods

Strings are used to store and work with text in JavaScript.

JavaScript provides built-in string methods to search, extract, replace and modify text.

**Important:** Strings are immutable in JavaScript. This means string methods do not change the original string. They return a new string or another value.

### String.length

The `length` property returns the number of characters in a string.

**Example:**

```javascript
const message = "JavaScript";

console.log(message.length);
```

**Output:**

```text
10
```

**Mutable:** Not applicable. It is a property and does not modify the string.

### String.toUpperCase()

The `toUpperCase()` method converts a string into uppercase letters.

**Example:**

```javascript
const message = "hello javascript";

console.log(message.toUpperCase());
```

**Output:**

```text
HELLO JAVASCRIPT
```

**Mutable:** No. It returns a new string.

### String.toLowerCase()

The `toLowerCase()` method converts a string into lowercase letters.

**Example:**

```javascript
const message = "HELLO JAVASCRIPT";

console.log(message.toLowerCase());
```

**Output:**

```text
hello javascript
```

**Mutable:** No. It returns a new string.

### String.trim()

The `trim()` method removes whitespace from the beginning and end of a string.

**Example:**

```javascript
const username = "  Jyothish  ";

console.log(username.trim());
```

**Output:**

```text
Jyothish
```

**Mutable:** No. It returns a new string.

### String.includes()

The `includes()` method checks whether a string contains a particular sequence of characters.

It returns `true` or `false`.

**Example:**

```javascript
const message = "Learning JavaScript";

console.log(message.includes("JavaScript"));
console.log(message.includes("Python"));
```

**Output:**

```text
true
false
```

**Mutable:** No. It does not modify the original string.

### String.indexOf()

The `indexOf()` method returns the index of the first occurrence of a specified value. If the value is not found, it returns `-1`.

**Example:**

```javascript
const message = "Hello JavaScript";

console.log(message.indexOf("JavaScript"));
console.log(message.indexOf("Python"));
```

**Output:**

```text
6
-1
```

**Mutable:** No. It does not modify the original string.

### String.slice()

The `slice()` method extracts a portion of a string and returns it as a new string.

The ending index is not included.

**Example:**

```javascript
const message = "JavaScript";

console.log(message.slice(0, 4));
console.log(message.slice(4));
```

**Output:**

```text
Java
Script
```

**Mutable:** No. It returns a new string.

### String.substring()

The `substring()` method extracts characters between two specified indexes.

The ending index is not included.

**Example:**

```javascript
const message = "JavaScript";

console.log(message.substring(0, 4));
```

**Output:**

```text
Java
```

**Mutable:** No. It returns a new string.

### String.replace()

The `replace()` method replaces the first matching occurrence of a value with another value.

**Example:**

```javascript
const message = "I like Java";

const result = message.replace("Java", "JavaScript");

console.log(result);
```

**Output:**

```text
I like JavaScript
```

**Mutable:** No. It returns a new string.

### String.replaceAll()

The `replaceAll()` method replaces all occurrences of a specified value.

**Example:**

```javascript
const message = "Java is easy. Java is useful.";

const result = message.replaceAll("Java", "JavaScript");

console.log(result);
```

**Output:**

```text
JavaScript is easy. JavaScript is useful.
```

**Mutable:** No. It returns a new string.

### String.split()

The `split()` method divides a string into an array based on a specified separator.

**Example:**

```javascript
const message = "HTML,CSS,JavaScript";

const technologies = message.split(",");

console.log(technologies);
```

**Output:**

```text
["HTML", "CSS", "JavaScript"]
```

**Mutable:** No. It returns a new array.

### String.charAt()

The `charAt()` method returns the character at a specified index.

**Example:**

```javascript
const language = "JavaScript";

console.log(language.charAt(0));
console.log(language.charAt(4));
```

**Output:**

```text
J
S
```

**Mutable:** No. It does not modify the original string.

### String.concat()

The `concat()` method joins two or more strings and returns a new string.

**Example:**

```javascript
const firstName = "Jyothish";
const lastName = "Masarapu";

const fullName = firstName.concat(" ", lastName);

console.log(fullName);
```

**Output:**

```text
Jyothish Masarapu
```

**Mutable:** No. It returns a new string.

### String.startsWith() and String.endsWith()

These methods check whether a string starts or ends with a specified value.

**Example:**

```javascript
const message = "Learning JavaScript";

console.log(message.startsWith("Learning"));
console.log(message.endsWith("JavaScript"));
```

**Output:**

```text
true
true
```

**Mutable:** No. They do not modify the original string.

---

## 2. Popular Object Utility Methods

Objects are used to store related data in the form of key-value pairs.

JavaScript provides built-in methods to access, update, check and convert object properties.

### Object.keys()

The `Object.keys()` method returns an array containing the keys of an object.

**Example:**

```javascript
const student = {
    name: "Jyothish",
    age: 22,
    course: "JavaScript"
};

console.log(Object.keys(student));
```

**Output:**

```text
["name", "age", "course"]
```

**Mutable:** No. It returns a new array and does not modify the original object.

### Object.values()

The `Object.values()` method returns an array containing the values of an object.

**Example:**

```javascript
const student = {
    name: "Jyothish",
    age: 22,
    course: "JavaScript"
};

console.log(Object.values(student));
```

**Output:**

```text
["Jyothish", 22, "JavaScript"]
```

**Mutable:** No. It returns a new array.

### Object.entries()

The `Object.entries()` method returns an array containing the key-value pairs of an object.

Each pair is represented as an array.

**Example:**

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

console.log(Object.entries(student));
```

**Output:**

```text
[["name", "Jyothish"], ["age", 22]]
```

**Mutable:** No. It returns a new array.

### Object.assign()

The `Object.assign()` method copies properties from one or more source objects into a target object.

**Example:**

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

const updatedStudent = Object.assign({}, student, {
    course: "JavaScript"
});

console.log(updatedStudent);
console.log(student);
```

**Output:**

```text
{ name: "Jyothish", age: 22, course: "JavaScript" }
{ name: "Jyothish", age: 22 }
```

**Mutable:** It modifies the target object. In this example, the target is a new empty object, so the original object remains unchanged.

### Object.hasOwn()

The `Object.hasOwn()` method checks whether an object has a particular property directly.

It returns `true` or `false`.

**Example:**

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

console.log(Object.hasOwn(student, "name"));
console.log(Object.hasOwn(student, "salary"));
```

**Output:**

```text
true
false
```

**Mutable:** No. It does not modify the object.

### Object.fromEntries()

The `Object.fromEntries()` method converts an array of key-value pairs into an object.

**Example:**

```javascript
const entries = [
    ["name", "Jyothish"],
    ["age", 22],
    ["course", "JavaScript"]
];

const student = Object.fromEntries(entries);

console.log(student);
```

**Output:**

```text
{ name: "Jyothish", age: 22, course: "JavaScript" }
```

**Mutable:** No. It creates and returns a new object.

### Object.freeze()

The `Object.freeze()` method prevents changes to an object's existing properties. It also prevents adding or removing properties.

**Example:**

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

Object.freeze(student);

student.age = 23;

console.log(student.age);
```

**Output:**

```text
22
```

The object cannot be modified after it is frozen.

**Mutable:** It does not modify the object's properties. It changes the object's integrity level by making it non-extensible and its existing properties non-writable and non-configurable.

**Note:** `Object.freeze()` is shallow. Nested objects are not automatically frozen.

---

## 3. Mutable and Immutable Methods

Understanding mutable and immutable operations is important when working with strings, arrays and objects.

### Mutable Operations

Mutable operations change the original value or data structure.

Examples:

- Array `push()`
- Array `pop()`
- Array `splice()`
- Array `sort()`
- Modifying object properties
- `Object.assign()` when the target is the original object

### Immutable Operations

Immutable operations do not change the original value or data structure. They return a new value or provide information.

Examples:

- String `toUpperCase()`
- String `toLowerCase()`
- String `trim()`
- String `slice()`
- Array `map()`
- Array `filter()`
- Array `concat()`
- `Object.keys()`
- `Object.values()`
- `Object.entries()`

### Example: Strings Are Immutable

```javascript
let message = "hello";

message.toUpperCase();

console.log(message);
```

**Output:**

```text
hello
```

The original string remains unchanged.

To store the modified string, we must assign the returned value.

```javascript
let message = "hello";

message = message.toUpperCase();

console.log(message);
```

**Output:**

```text
HELLO
```

### Example: Objects Are Mutable

```javascript
const student = {
    name: "Jyothish",
    age: 22
};

student.age = 23;

console.log(student);
```

**Output:**

```text
{ name: "Jyothish", age: 23 }
```

The object's property is modified even though the object was declared using `const`.

**Remember:**

- Strings are immutable.
- Arrays are mutable.
- Objects are mutable.
- `const` prevents reassignment of a variable, but it does not make arrays or objects immutable.

---

## References

- [MDN - String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
- [MDN - String Methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String#instance_methods)
- [MDN - Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
- [MDN - Object.keys()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys)
- [MDN - Object.values()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/values)
- [MDN - Object.entries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries)
- [MDN - Object.assign()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)
- [MDN - Object.freeze()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)
