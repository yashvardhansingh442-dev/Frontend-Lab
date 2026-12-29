# Module 02: Values, Variables, and Operators

```mermaid
flowchart LR
  A[1 Variables] --> B[2 Types] --> C[3 Strings] --> D[4 Numbers] --> E[5 Compare and logic] --> F[6 Conversion] --> G[7 Project]
```

[All modules](README.md) | [Previous](Module%2001%20-%20JavaScript-Foundations.md)

**Lessons**

- [Lesson 1: Variables](#lesson-1-variables)
- [Lesson 2: Data Types](#lesson-2-data-types)
- [Lesson 3: Strings](#lesson-3-strings)
- [Lesson 4: Numbers and Arithmetic](#lesson-4-numbers-and-arithmetic)
- [Lesson 5: Comparison and Logic](#lesson-5-comparison-and-logic)
- [Lesson 6: Type Conversion](#lesson-6-type-conversion)
- [Lesson 7: Module Project - Bill Splitter](#lesson-7-module-project---bill-splitter)

**Folder:** `02-values-and-operators/`
**Level:** Beginner
**Time:** 7 to 9 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Store data, know its type, and calculate with it correctly.

### Prerequisites
- JavaScript Module 01.

### What you learn
After this module, you can:
1. Declare variables with `const` and `let`.
2. Name the 8 data types.
3. Work with strings and numbers.
4. Compare values and combine conditions.
5. Convert user input to the correct type.

### How to use this module
- Read each lesson in order.
- Test each line in the Console.
- Guess the result first.
- Do the **Module Project** last.

### Folder structure for this module
```
02-values-and-operators/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: Variables

## 1.1 Learning objectives
After this lesson, you can:
- Choose between `const`, `let`, and `var`.
- Explain block scope.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Variable | A name for a value. |
| Declare | To create a name. |
| Assign | To give a value to a name. |
| Scope | The part of the code that can use a name. |

## 1.3 Declare and assign

```js
const city = "Noida";   // cannot be assigned again
let score = 0;          // can change
score = score + 10;
score += 5;             // short form: 15
```

**Rule:** Use `const`. Use `let` when the value must change. Do not use `var` in new code.

## 1.4 `const` does not freeze an object

```js
const user = { name: "Asha" };
user.name = "Ravi";     // Allowed: the content changes
user = {};              // TypeError: the name cannot change
```

## 1.5 Block scope

```js
if (true) {
    let secret = 42;
}
console.log(secret);    // ReferenceError
```

`let` and `const` exist only in their block. `var` ignores blocks, which causes errors that are hard to find.

## 1.6 Try It: Change and fail
1. Declare a `const`.
2. Assign a new value. Read the error.
3. Change it to `let`. Run again.

## 1.7 Advanced Note: The temporal dead zone
You cannot use a `let` or `const` name before its declaration line. This gives a `ReferenceError`. A `var` name gives `undefined` there instead.

## 1.8 Exercises
1. Declare a name, a price, and a quantity. Use the correct keyword for each.
2. Swap the values of two `let` variables.

## 1.9 Check your understanding
- When do you use `let`?
- Can you change a property of a `const` object?

---

# Lesson 2: Data Types

## 2.1 Learning objectives
After this lesson, you can:
- Name the 8 types.
- Use `typeof`.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Primitive | A simple value that cannot change. |
| Object | A collection of values with names. |

## 2.3 The types

| Type | Example | `typeof` |
|------|---------|----------|
| String | `"Tea"` | `"string"` |
| Number | `42`, `3.14` | `"number"` |
| BigInt | `9007199254740993n` | `"bigint"` |
| Boolean | `true` | `"boolean"` |
| Undefined | `undefined` | `"undefined"` |
| Null | `null` | `"object"` (an old error in the language) |
| Symbol | `Symbol("id")` | `"symbol"` |
| Object | `{}`, `[]` | `"object"` |

The first 7 are primitives. A function is an object, but `typeof` gives `"function"`.

## 2.4 `undefined` and `null`
- `undefined`: no value was given.
- `null`: you set "no value" on purpose.

To test for an array, use `Array.isArray(value)`.

## 2.5 Try It: Ask `typeof`
Run `typeof` on each example in the table.

## 2.6 Advanced Note: Copy behavior

```js
let a = 1;
let b = a;
b = 2;                  // a is still 1

const x = { n: 1 };
const y = x;
y.n = 2;                // x.n is also 2
```

A variable with an object holds a reference. Both names point to one object.

## 2.7 Exercises
1. Write one value of each primitive type.

## 2.8 Check your understanding
- What is `typeof null`?

---

# Lesson 3: Strings

## 3.1 Learning objectives
After this lesson, you can:
- Join strings with template literals.
- Use common string methods.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Template literal | A string in backticks. |
| Method | A function that belongs to a value. |

## 3.3 Quotes and templates

```js
const name = "Asha";
const items = 3;

const a = "Hello, " + name;
const b = `Hello, ${name}. You have ${items} items.`;
const c = `Line one
Line two`;
```

## 3.4 Useful methods

| Code | Result |
|------|--------|
| `"Tea".length` | `3` |
| `"Tea".toUpperCase()` | `"TEA"` |
| `"  hi  ".trim()` | `"hi"` |
| `"hello".includes("ell")` | `true` |
| `"hello".slice(1, 4)` | `"ell"` |
| `"hello".slice(-3)` | `"llo"` |
| `"a-b-c".split("-")` | `["a", "b", "c"]` |
| `"a-a".replaceAll("a", "o")` | `"o-o"` |
| `"7".padStart(2, "0")` | `"07"` |

Strings cannot change. A method gives a new string.

## 3.5 Try It: Clean a name
Start with `"  aSHA "`. Make `"Asha"`.

**Answer:**

```js
const raw = "  aSHA ".trim();
const clean = raw[0].toUpperCase() + raw.slice(1).toLowerCase();
```

This code needs a string that is not empty.

## 3.6 Advanced Note: Length and emoji
`"😀".length` is `2`. `length` counts code units, not the characters that you see.

## 3.7 Exercises
1. Make initials from a first name and a last name.
2. Check that an email text contains `@`.

## 3.8 Check your understanding
- What does `trim()` remove?
- Does `toUpperCase()` change the first string?

---

# Lesson 4: Numbers and Arithmetic

## 4.1 Learning objectives
After this lesson, you can:
- Calculate and round.
- Explain decimal errors.
- Format money.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Operator | A symbol that does an action. |
| `NaN` | "Not a Number". The result of an invalid calculation. |

## 4.3 Operators

| Code | Result |
|------|--------|
| `7 + 2` | `9` |
| `7 - 2` | `5` |
| `7 * 2` | `14` |
| `7 / 2` | `3.5` |
| `7 % 2` | `1` (remainder) |
| `7 ** 2` | `49` (power) |
| `2 + 3 * 4` | `14` |
| `(2 + 3) * 4` | `20` |

## 4.4 `Math`

```js
Math.round(4.5);   // 5
Math.floor(4.9);   // 4
Math.ceil(4.1);    // 5
Math.max(3, 9, 1); // 9
Math.floor(Math.random() * 6) + 1;  // 1 to 6
```

## 4.5 Decimals are not exact

```js
0.1 + 0.2;             // 0.30000000000000004
(0.1 + 0.2).toFixed(2) // "0.30" (a string)
```

For money, count in the smallest unit, such as paise, and round at clear points.

## 4.6 Format for people

```js
const money = new Intl.NumberFormat("en-IN", {
    style: "currency",
    currency: "INR",
});
money.format(1234.5);  // "₹1,234.50"
```

## 4.7 Try It: Even or odd
Use `%` to find the remainder of a number divided by 2.

## 4.8 Advanced Note: Safe integers
Whole numbers are exact up to `Number.MAX_SAFE_INTEGER`. Use `BigInt` for larger whole numbers.

## 4.9 Exercises
1. Change 200 minutes into hours and minutes.
2. Make a random number from 1 to 100.

**Answer for 1:** `Math.floor(200 / 60)` is 3. `200 % 60` is 20.

## 4.10 Check your understanding
- What does `%` give?
- Why is `0.1 + 0.2 === 0.3` false?

---

# Lesson 5: Comparison and Logic

## 5.1 Learning objectives
After this lesson, you can:
- Compare with `===`.
- Use `&&`, `||`, `!`, `??`, and `? :`.
- Name the falsy values.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Condition | An expression that decides what happens. |
| Falsy | A value that acts as `false` in a condition. |
| Truthy | All other values. |

## 5.3 Compare

```js
5 === 5;       // true
"5" === 5;     // false: different types
"5" == 5;      // true: == converts first
5 !== 3;       // true
10 >= 10;      // true
```

**Rule:** Use `===` and `!==`.

## 5.4 Logic

| Operator | Meaning |
|----------|---------|
| `a && b` | Both. Gives `a` if it is falsy, or else `b`. |
| `a \|\| b` | One or both. Gives `a` if it is truthy, or else `b`. |
| `!a` | Not. |
| `a ?? b` | Gives `b` only when `a` is `null` or `undefined`. |

```js
const volume = 0;
volume || 50;    // 50 (wrong here: 0 is falsy)
volume ?? 50;    // 0  (correct)
```

## 5.5 The falsy values
`false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

`"0"`, `"false"`, `[]`, and `{}` are truthy.

## 5.6 The conditional operator

```js
const age = 20;
const label = age >= 18 ? "Adult" : "Child";
```

Use it for a simple choice. Module 03 teaches `if`.

## 5.7 Try It: Predict
`"" || "Guest"`, `"Asha" && "Hello"`, `null ?? 0`.

**Answer:** `"Guest"`, `"Hello"`, `0`.

## 5.8 Advanced Note: Short circuit
`&&` and `||` stop as soon as the result is known. The right side does not always run.

## 5.9 Exercises
1. Write a condition: age is 18 or more and the user has a ticket.
2. Give a default name when the input is empty.

## 5.10 Check your understanding
- What is the difference between `||` and `??`?
- Is `[]` truthy?

---

# Lesson 6: Type Conversion

## 6.1 Learning objectives
After this lesson, you can:
- Convert strings to numbers.
- Test for `NaN`.

## 6.2 Key terms

| Term | Meaning |
|------|---------|
| Conversion | A change from one type to a different type. |
| Coercion | A conversion that the language does automatically. |

## 6.3 Surprises

```js
"5" + 2;     // "52"
"5" - 2;     // 3
"5" * "2";   // 10
```

`+` joins when one side is a string.

## 6.4 Convert on purpose

| Code | Result |
|------|--------|
| `Number("42")` | `42` |
| `Number("12px")` | `NaN` |
| `Number("")` | `0` |
| `Number.parseInt("12px", 10)` | `12` |
| `String(42)` | `"42"` |
| `Boolean("")` | `false` |

## 6.5 Input values are strings

```js
const quantity = Number(input.value);
const valid = input.value !== "" && Number.isFinite(quantity);
```

Check for empty text first, because `Number("")` is `0`.

`NaN === NaN` is `false`. Use `Number.isNaN(value)`.

## 6.6 Try It: Break a sum
1. Make two number inputs.
2. Add their `value` properties. See the joined text.
3. Convert with `Number()`. Add again.

## 6.7 Advanced Note: `valueAsNumber`
A number input has `input.valueAsNumber`. It gives `NaN` when the field is empty.

## 6.8 Exercises
1. Convert a temperature from Celsius to Fahrenheit from an input.

**Answer:** `const f = Number(input.value) * 9 / 5 + 32;`

## 6.9 Check your understanding
- What is `"10" + 1`?
- What is `Number("")`?

---

# Lesson 7: Module Project - Bill Splitter

## 7.1 Project goal
Split a restaurant bill with a tip.

## 7.2 Requirements

### Level 1: Beginner (required)
- Inputs for the bill, the tip percent, and the number of people.
- A button and a result.

### Level 2: Intermediate (recommended)
- A message for invalid input.
- Money format with `Intl.NumberFormat`.

### Level 3: Advanced (optional)
- Show the total tip and the total bill too.

## 7.3 Project folder
```
02-values-and-operators/project/
├── index.html
├── style.css
└── script.js
```

## 7.4 Steps
1. Write the HTML with labels.
2. Select the elements.
3. Read and convert the values.
4. Check the values.
5. Calculate and show.
6. Test with empty, zero, and negative values. Commit.

## 7.5 Starter template

```html
<form id="bill-form" novalidate>
    <label for="bill">Bill amount</label>
    <input type="number" id="bill" min="0" step="0.01">
    <label for="tip">Tip percent</label>
    <input type="number" id="tip" min="0" value="10">
    <label for="people">People</label>
    <input type="number" id="people" min="1" value="2">
    <button type="submit">Split</button>
</form>
<p id="result" aria-live="polite"></p>
```

```js
const money = new Intl.NumberFormat("en-IN", { style: "currency", currency: "INR" });
const result = document.querySelector("#result");

document.querySelector("#bill-form").addEventListener("submit", (event) => {
    event.preventDefault();

    const bill = Number(document.querySelector("#bill").value);
    const tip = Number(document.querySelector("#tip").value);
    const people = Number(document.querySelector("#people").value);

    const valid = bill > 0 && tip >= 0 && Number.isInteger(people) && people > 0;
    const share = (bill * (1 + tip / 100)) / people;

    result.textContent = valid
        ? `Each person pays ${money.format(share)}`
        : "Enter a bill above 0, a tip of 0 or more, and a whole number of people.";
});
```

## 7.6 Self-check list
- [ ] Bill 1000, tip 10, 4 people gives ₹275.00.
- [ ] Zero people gives a message, not `Infinity`.
- [ ] No errors in the Console.

## 7.7 Publish
Commit, push, and test on your phone.

## 7.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Invalid input is handled |
| 2 | Clear names, `const` where possible |
| 2 | Clean Console and a clear commit |

---

# Module 02 Review

## Final quiz

1. Which keyword do you use by default?
2. What is `typeof []`?
3. What is `typeof null`?
4. Which quotes allow `${ }`?
5. What is `10 % 3`?
6. Which comparison does not convert types?
7. Is `"0"` truthy?
8. What is `0 ?? 5`?
9. What is `"3" + 4`?
10. How do you test for `NaN`?

**Answers**

1. `const`.
2. `"object"`.
3. `"object"`.
4. Backticks.
5. 1.
6. `===`.
7. Yes.
8. 0.
9. `"34"`.
10. `Number.isNaN()`.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Adding input strings | Convert with `Number()`. |
| `=` in a condition | Use `===`. |
| `\|\|` for a default when 0 is valid | Use `??`. |
| `var` in new code | Use `const` or `let`. |

## Glossary

| Term | Definition |
|------|------------|
| Coercion | Automatic conversion. |
| Primitive | A simple value. |
| Scope | Where a name works. |
| Variable | A name for a value. |

## Module 02 progress checklist (copy to `PROGRESS.md`)

```markdown
## JavaScript Module 02: Values, Variables, and Operators
- [ ] Lesson 1: Variables
- [ ] Lesson 2: Data types
- [ ] Lesson 3: Strings
- [ ] Lesson 4: Numbers
- [ ] Lesson 5: Comparison and logic
- [ ] Lesson 6: Type conversion
- [ ] Lesson 7: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 02

```js
const a = 1;  let b = 2;
typeof value;
`Hi ${name}`;
7 % 2;  2 ** 3;
===  !==  &&  ||  !  ??
condition ? yes : no;
Number(text);  String(n);  Number.isNaN(n);
```

## Next module
**Module 03: Control Flow and Loops** is planned. Until then, see the [track plan](README.md).
