# JavaScript Loops and Arrays

## 1. Different Types of Loops in JavaScript

Loops are used to execute a block of code repeatedly. JavaScript provides different types of loops to work with numbers, arrays and objects.

### For Loop

A `for` loop is commonly used when we know how many times we want to execute a block of code.

**Example:**

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

**Output:**

```text
1
2
3
4
5
```

A `for` loop has three parts:

- Initialization: Creates and initializes the loop variable.
- Condition: Checks whether the loop should continue.
- Update: Changes the loop variable after each iteration.

### for...in Loop

The `for...in` loop is used to iterate over the enumerable property names of an object.

**Example:**

```javascript
const student = {
    name: "Jyothish",
    age: 22,
    course: "JavaScript"
};

for (const key in student) {
    console.log(key, student[key]);
}
```

**Output:**

```text
name Jyothish
age 22
course JavaScript
```

Here, `key` represents each property name, and `student[key]` accesses its value.

**Remember:** `for...in` is mainly used for objects. For arrays, it iterates over index keys, so `for...of` is generally a better choice when we need array values.

### for...of Loop

The `for...of` loop is used to iterate over the values of iterable objects such as arrays and strings.

**Example:**

```javascript
const fruits = ["Apple", "Banana", "Mango"];

for (const fruit of fruits) {
    console.log(fruit);
}
```

**Output:**

```text
Apple
Banana
Mango
```

Here, `fruit` directly represents each value in the array.

### forEach() Method

The `forEach()` method executes a callback function once for each array element.

**Example:**

```javascript
const numbers = [10, 20, 30];

numbers.forEach(function(number) {
    console.log(number);
});
```

**Output:**

```text
10
20
30
```

We can also use an arrow function:

```javascript
const numbers = [10, 20, 30];

numbers.forEach(number => {
    console.log(number);
});
```

**Remember:**
- `forEach()` is used to perform an operation for every array element.
- It does not return a new array.
- It cannot be stopped using `break` or `continue`.

### While Loop

A `while` loop executes a block of code as long as its condition is true.

**Example:**

```javascript
let count = 1;

while (count <= 5) {
    console.log(count);
    count++;
}
```

**Output:**

```text
1
2
3
4
5
```

Make sure to update the loop variable. Otherwise, the condition may remain true and create an infinite loop.

---

## 2. Popular Array Utility Methods

Arrays are used to store multiple values in a single variable.

JavaScript provides built-in array methods that make it easier to add, remove, search, transform and process array elements.

### Basics

#### Array.push()

The `push()` method adds one or more elements to the end of an array.

**Example:**

```javascript
const fruits = ["Apple", "Banana"];

fruits.push("Mango");

console.log(fruits);
```

**Output:**

```text
["Apple", "Banana", "Mango"]
```

**Mutable:** Yes. It modifies the original array.

#### Array.pop()

The `pop()` method removes the last element from an array and returns the removed element.

**Example:**

```javascript
const fruits = ["Apple", "Banana", "Mango"];

const removedFruit = fruits.pop();

console.log(removedFruit);
console.log(fruits);
```

**Output:**

```text
Mango
["Apple", "Banana"]
```

**Mutable:** Yes. It modifies the original array.

### Array.shift()

The `shift()` method removes the first element from an array and returns the removed element.

**Example:**

```javascript
const fruits = ["Apple", "Banana", "Mango", "Orange"];

const removedFruit = fruits.shift();

console.log("Removed fruit:", removedFruit);
console.log("Updated array:", fruits);
```

**Output:**

```text
Removed fruit: Apple
Updated array: [ 'Banana', 'Mango', 'Orange' ]
```

**Note:** `shift()` removes the first element and modifies the original array (mutable).

### Array.unshift()

The `unshift()` method adds one or more elements to the beginning of an array and returns the new length of the array.

**Example:**

```javascript
const fruits = ["Banana", "Mango", "Orange"];

const newLength = fruits.unshift("Apple");

console.log("New array length:", newLength);
console.log("Updated array:", fruits);
```

**Output:**

```text
New array length: 4
Updated array: [ 'Apple', 'Banana', 'Mango', 'Orange' ]
```

**Note:** `unshift()` adds elements at the beginning and modifies the original array (mutable).

#### Array.concat()

The `concat()` method combines two or more arrays and returns a new array.

**Example:**

```javascript
const first = [10, 20];
const second = [30, 40];

const result = first.concat(second);

console.log(result);
console.log(first);
```

**Output:**

```text
[10, 20, 30, 40]
[10, 20]
```

**Mutable:** No. It returns a new array without modifying the original arrays.

#### Array.slice()

The `slice()` method returns a selected portion of an array without changing the original array.

It accepts a start index and an optional end index. The end index is not included.

**Example:**

```javascript
const numbers = [10, 20, 30, 40, 50];

const result = numbers.slice(1, 4);

console.log(result);
console.log(numbers);
```

**Output:**

```text
[20, 30, 40]
[10, 20, 30, 40, 50]
```

**Mutable:** No. It returns a new array.

#### Array.splice()

The `splice()` method adds, removes or replaces elements in an array.

**Example:**

```javascript
const fruits = ["Apple", "Banana", "Mango"];

fruits.splice(1, 1, "Orange");

console.log(fruits);
```

**Output:**

```text
["Apple", "Orange", "Mango"]
```

Here:

- `1` is the starting index.
- `1` is the number of elements to remove.
- `"Orange"` is the new element to insert.

**Mutable:** Yes. It modifies the original array.

#### Array.join()

The `join()` method combines all array elements into a string using a specified separator.

**Example:**

```javascript
const fruits = ["Apple", "Banana", "Mango"];

const result = fruits.join(", ");

console.log(result);
```

**Output:**

```text
Apple, Banana, Mango
```

**Mutable:** No. It returns a new string and does not modify the original array.

#### Array.flat()

The `flat()` method creates a new array by flattening nested arrays.

**Example:**

```javascript
const numbers = [1, 2, [3, 4], [5, 6]];

const result = numbers.flat();

console.log(result);
```

**Output:**

```text
[1, 2, 3, 4, 5, 6]
```

By default, `flat()` flattens one level of nesting. We can pass a depth value to flatten more levels.

```javascript
const numbers = [1, [2, [3, 4]]];

console.log(numbers.flat(2));
```

**Output:**

```text
[1, 2, 3, 4]
```

**Mutable:** No. It returns a new array.

---

### Finding Methods

These methods help us search for elements in an array.

#### Array.find()

The `find()` method returns the first element that satisfies the given condition. If no element matches, it returns `undefined`.

**Example:**

```javascript
const numbers = [10, 20, 30, 40];

const result = numbers.find(number => number > 20);

console.log(result);
```

**Output:**

```text
30
```

**Mutable:** No. It does not modify the original array.

#### Array.indexOf()

The `indexOf()` method returns the index of the first occurrence of a specified value. If the value is not found, it returns `-1`.

**Example:**

```javascript
const fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.indexOf("Banana"));
console.log(fruits.indexOf("Orange"));
```

**Output:**

```text
1
-1
```

**Mutable:** No. It does not modify the original array.

#### Array.includes()

The `includes()` method checks whether an array contains a particular value. It returns `true` or `false`.

**Example:**

```javascript
const fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.includes("Apple"));
console.log(fruits.includes("Orange"));
```

**Output:**

```text
true
false
```

**Mutable:** No. It does not modify the original array.

#### Array.findIndex()

The `findIndex()` method returns the index of the first element that satisfies the given condition. If no element matches, it returns `-1`.

**Example:**

```javascript
const numbers = [10, 20, 30, 40];

const result = numbers.findIndex(number => number > 25);

console.log(result);
```

**Output:**

```text
2
```

**Mutable:** No. It does not modify the original array.

---

### Higher Order Functions

Higher-order functions are functions that accept other functions as arguments or return functions.

Methods such as `forEach()`, `filter()`, `map()` and `reduce()` are commonly used to process arrays.

#### Array.forEach()

The `forEach()` method executes a callback function for each array element.

**Example:**

```javascript
const numbers = [1, 2, 3];

numbers.forEach(number => {
    console.log(number * 2);
});
```

**Output:**

```text
2
4
6
```

**Mutable:** The method itself does not modify the original array, but the callback can modify the array or its objects.

**Remember:** `forEach()` returns `undefined`.

#### Array.filter()

The `filter()` method creates a new array containing only the elements that satisfy a condition.

**Example:**

```javascript
const numbers = [10, 15, 20, 25, 30];

const result = numbers.filter(number => number > 20);

console.log(result);
```

**Output:**

```text
[25, 30]
```

**Mutable:** No. It returns a new array.

#### Array.map()

The `map()` method creates a new array by applying a function to every element in the original array.

**Example:**

```javascript
const numbers = [1, 2, 3, 4];

const result = numbers.map(number => number * 2);

console.log(result);
```

**Output:**

```text
[2, 4, 6, 8]
```

**Mutable:** No. It returns a new array.

#### Array.reduce()

The `reduce()` method processes array elements and combines them into a single result.

It uses an accumulator to store the result during each iteration.

**Example:**

```javascript
const numbers = [10, 20, 30, 40];

const total = numbers.reduce((sum, number) => {
    return sum + number;
}, 0);

console.log(total);
```

**Output:**

```text
100
```

Here:

- `sum` is the accumulator.
- `number` is the current array element.
- `0` is the initial value of the accumulator.

**Mutable:** No. It does not modify the original array by itself. However, the callback can mutate objects if it is written to do so.

#### Array.sort()

The `sort()` method sorts the elements of an array. By default, it sorts values as strings.

**Example:**

```javascript
const fruits = ["Mango", "Apple", "Banana"];

fruits.sort();

console.log(fruits);
```

**Output:**

```text
["Apple", "Banana", "Mango"]
```

For numbers, we should provide a comparison function.

```javascript
const numbers = [40, 10, 30, 20];

numbers.sort((a, b) => a - b);

console.log(numbers);
```

**Output:**

```text
[10, 20, 30, 40]
```

**Mutable:** Yes. It modifies the original array.

---

## 3. Array Methods Chaining

Method chaining means calling multiple array methods one after another.

It helps us perform multiple operations without creating separate variables for every step.

### Example

```javascript
const numbers = [1, 2, 3, 4, 5, 6];

const result = numbers
    .filter(number => number % 2 === 0)
    .map(number => number * number)
    .reduce((total, number) => total + number, 0);

console.log(result);
```

**Output:**

```text
56
```

### Explanation

1. `filter()` selects the even numbers: `[2, 4, 6]`.
2. `map()` squares each number: `[4, 16, 36]`.
3. `reduce()` adds all the numbers: `56`.

Each method returns a value that can be passed to the next method.

---

## 4. When to Use forEach(), map(), filter() and reduce()

These methods are useful for different situations.

| Method | When to Use | Return Value |
|---|---|---|
| `forEach()` | When we want to perform an action for every element | `undefined` |
| `map()` | When we want to transform every element | New array |
| `filter()` | When we want to select elements based on a condition | New array |
| `reduce()` | When we want to combine elements into a single result | Accumulated value |

### Example

```javascript
const numbers = [1, 2, 3, 4, 5];

// forEach: Print every number
numbers.forEach(number => console.log(number));

// map: Double every number
const doubled = numbers.map(number => number * 2);

// filter: Get even numbers
const evenNumbers = numbers.filter(number => number % 2 === 0);

// reduce: Calculate the total
const total = numbers.reduce((sum, number) => sum + number, 0);

console.log(doubled);
console.log(evenNumbers);
console.log(total);
```

**Output:**

```text
1
2
3
4
5
[2, 4, 6, 8, 10]
[2, 4]
15
```

**Remember:**

- Use `forEach()` when you only need to perform an action.
- Use `map()` when you need a transformed array.
- Use `filter()` when you need selected elements.
- Use `reduce()` when you need a single accumulated result.

---

## 5. Mutable and Immutable Array Methods

Array methods can be classified based on whether they modify the original array.

### Mutable Methods

Mutable methods change the original array.

Examples:

- `push()`
- `pop()`
- `splice()`
- `sort()`

### Immutable Methods

Immutable methods do not modify the original array. They return a new value or provide information about the array.

Examples:

- `concat()`
- `slice()`
- `flat()`
- `map()`
- `filter()`
- `find()`
- `findIndex()`
- `includes()`
- `indexOf()`
- `join()`
- `reduce()`

### Example

```javascript
const numbers = [10, 20, 30];

const newNumbers = numbers.map(number => number * 2);

console.log(numbers);
console.log(newNumbers);
```

**Output:**

```text
[10, 20, 30]
[20, 40, 60]
```

The original array remains unchanged because `map()` returns a new array.

**Important:** A new array does not always mean that every nested object inside it is copied. Some methods create a shallow copy, so nested objects may still be shared.

---

## References

- [MDN - Loops and Iteration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)
- [MDN - Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN - Array Methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods)
- [MDN - Array.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN - Array.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [MDN - Array.prototype.reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [MDN - Array.prototype.forEach()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
