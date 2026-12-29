# Module 01: JavaScript Foundations

```mermaid
flowchart LR
  A[1 What JavaScript is] --> B[2 Add a script] --> C[3 Console] --> D[4 Syntax] --> E[5 Change the page] --> F[6 Project]
```

[All modules](README.md) | [Next](Module%2002%20-%20Values-Variables-Operators.md)

**Lessons**

- [Lesson 1: What JavaScript Is](#lesson-1-what-javascript-is)
- [Lesson 2: Add JavaScript to a Page](#lesson-2-add-javascript-to-a-page)
- [Lesson 3: The Console and Errors](#lesson-3-the-console-and-errors)
- [Lesson 4: Syntax Rules](#lesson-4-syntax-rules)
- [Lesson 5: Your First Page Changes](#lesson-5-your-first-page-changes)
- [Lesson 6: Module Project - Greeting Page](#lesson-6-module-project---greeting-page)

**Folder:** `01-javascript-foundations/`
**Level:** Beginner
**Time:** 6 to 8 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Run your first JavaScript, find errors, and change a web page.

### Prerequisites
- HTML: you can write a valid page with headings, inputs, and buttons.
- CSS: you can connect a style sheet.

### What you learn
After this module, you can:
1. Explain the job of JavaScript.
2. Connect a script file in the correct way.
3. Use the Console and read an error message.
4. Write statements and comments.
5. Select an element, change its text, and react to a click.

### How to use this module
- Read each lesson in order.
- Type the code. Do not copy and paste it.
- Change one thing, then guess the result.
- Do the **Module Project** last.

### Folder structure for this module
```
01-javascript-foundations/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: What JavaScript Is

## 1.1 Learning objectives
After this lesson, you can:
- Name the job of JavaScript.
- Say where JavaScript can run.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| JavaScript | A programming language. It adds behavior to web pages. |
| Program | A list of instructions. |
| Engine | The part of a browser that runs JavaScript. |
| Runtime | A place where code runs, such as a browser or Node.js. |
| ECMAScript | The official standard of the language. |

## 1.3 Three layers

| Layer | Question | Example |
|-------|----------|---------|
| HTML | What is it? | A button |
| CSS | How does it look? | A blue button |
| JavaScript | What does it do? | Saves your note when you click |

## 1.4 What JavaScript can do
- React to clicks, keys, and form input.
- Change text, attributes, and classes.
- Ask a server for data.
- Save small data in the browser.

**JavaScript is not Java.** They are different languages.

## 1.5 Where it runs
In a browser, JavaScript can work with the page. In **Node.js**, it runs outside the browser, for example on a server. This track uses the browser first.

## 1.6 Try It: Run one line
1. Open any page. Press `F12`.
2. Open the **Console** tab.
3. Type `2 + 3` and press `Enter`. The result is `5`.
4. Type `document.title` and press `Enter`.

## 1.7 Advanced Note: How an engine runs code
An engine reads the code, turns it into a form that it can run, and makes the parts that run often faster. This is called **just-in-time compilation**.

## 1.8 Exercises
1. Name 3 actions on a website that need JavaScript.
2. Turn off JavaScript in Developer Tools. Reload a site. Write what stops working.

## 1.9 Check your understanding
- What is the difference between HTML and JavaScript?
- Name 2 runtimes.

---

# Lesson 2: Add JavaScript to a Page

## 2.1 Learning objectives
After this lesson, you can:
- Connect an external script.
- Use `defer`.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Script | A file or block of JavaScript. |
| Parse | To read HTML and build the page. |

## 2.3 Three ways

```html
<!-- 1. Inline handler: avoid -->
<button onclick="alert('Hi')">Hi</button>

<!-- 2. Internal: for small demos -->
<script>
    console.log("Hello from the page");
</script>

<!-- 3. External: use this -->
<script src="script.js" defer></script>
```

## 2.4 Why `defer`

Put the external script in the `<head>` with `defer`:

```html
<head>
    <meta charset="UTF-8">
    <title>My app</title>
    <script src="script.js" defer></script>
</head>
```

The browser downloads the file while it reads the HTML. It runs the script **after** the HTML is complete. The elements exist when your code looks for them.

| Attribute | When the script runs |
|-----------|----------------------|
| None | At once. HTML reading stops. |
| `defer` | After HTML reading. In the order of the files. |
| `async` | As soon as it arrives. The order is not fixed. |

A script at the end of `<body>` also finds the elements.

## 2.5 Try It: Connect a file
1. Make `index.html` and `script.js` in one folder.
2. Add `console.log("Connected");` to `script.js`.
3. Connect it with `defer`.
4. Open the page. Read the message in the Console.
5. Change the file name in `src` to a wrong name. Find the error. Repair it.

## 2.6 Advanced Note: Module scripts
`<script type="module">` waits for the HTML by default and has its own scope. Module files usually need a local server, not a `file://` address. Module 11 covers modules.

## 2.7 Exercises
1. Put a script in the `<head>` with no `defer`. Try to read an element from `<body>`. Explain the result.

## 2.8 Check your understanding
- What does `defer` do?
- Why is an external file better than inline code?

---

# Lesson 3: The Console and Errors

## 3.1 Learning objectives
After this lesson, you can:
- Print values.
- Read an error message.
- Stop code at a line.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Console | A panel that shows messages and runs code. |
| Error | A problem that stops or prevents code. |
| Breakpoint | A line where the debugger stops. |

## 3.3 Messages

```js
console.log("Normal message");
console.warn("Warning");
console.error("Error");
console.table([{ name: "Tea", price: 20 }]);
```

## 3.4 Three common errors

| Error | Meaning | Example |
|-------|---------|---------|
| `SyntaxError` | The code is not written correctly. | `console.log("Hi)` |
| `ReferenceError` | The name does not exist here. | `console.log(mesage)` |
| `TypeError` | The value cannot do that. | `null.textContent` |

A syntax error stops the whole script from starting. The other two stop it at that line, if your code does not handle them.

## 3.5 Read an error

```
Uncaught ReferenceError: mesage is not defined
    at script.js:4:13
```

1. Read the type: `ReferenceError`.
2. Read the message: `mesage is not defined`.
3. Read the place: file `script.js`, line 4, column 13.
4. Click the link to open the line.

## 3.6 Try It: Use a breakpoint
1. Open the **Sources** tab.
2. Click a line number in your script.
3. Reload. The code stops at that line.
4. Look at the values. Press **Step over**.

## 3.7 Advanced Note: `debugger`
The statement `debugger;` stops the code when Developer Tools is open. Remove it before you commit.

## 3.8 Exercises
1. Make each of the 3 errors on purpose. Copy each message.
2. Repair each one.

## 3.9 Check your understanding
- What does `script.js:4:13` mean?
- Which error comes from a wrong name?

---

# Lesson 4: Syntax Rules

## 4.1 Learning objectives
After this lesson, you can:
- Write statements, blocks, and comments.
- Use names correctly.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Statement | One instruction. |
| Expression | Code that gives a value. |
| Block | Statements inside `{ }`. |
| Keyword | A reserved word, such as `const`. |

## 4.3 Rules

```js
// A one-line comment

/* A comment
   on more lines */

const price = 20;          // statement; 20 is an expression
const total = price * 3;   // price * 3 is an expression
```

- JavaScript is **case-sensitive**: `total` and `Total` are different.
- End each statement with `;`. The engine can add some automatically, but not always as you expect.
- Use `camelCase` for names: `userName`.
- A name cannot start with a digit.

## 4.4 A semicolon trap

```js
function getNumber() {
    return
        5;
}
// getNumber() gives undefined, not 5
```

The engine adds `;` after `return`. Keep the value on the same line.

## 4.5 Try It: Find the errors

```js
Const 1stName = "Asha"
console.log(1stname);
```

**Answer:** `const` is lowercase. A name cannot start with a digit. The two names must use the same letters.

## 4.6 Advanced Note: Strict mode
`"use strict";` at the top of a script turns silent mistakes into errors. Modules and classes use strict mode automatically.

## 4.7 Exercises
1. Write 5 good variable names for a shopping page.
2. Add comments that explain **why**, not what.

## 4.8 Check your understanding
- Is `userName` the same as `username`?

---

# Lesson 5: Your First Page Changes

## 5.1 Learning objectives
After this lesson, you can:
- Select one element.
- Change its text and class.
- Run code on a click.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| DOM | The tree of objects that the browser builds from HTML. |
| Event | Something that happens, such as a click. |
| Event listener | Code that waits for an event. |

## 5.3 Select and change

```html
<h1 id="title">Hello</h1>
<button type="button" id="change">Change</button>
```

```js
const title = document.querySelector("#title");
const button = document.querySelector("#change");

button.addEventListener("click", () => {
    title.textContent = "You clicked";
    title.classList.toggle("active");
});
```

- `querySelector` uses CSS selectors. It gives the first match, or `null`.
- `textContent` sets plain text.
- `() => { }` is a function. It runs on each click. You learn functions in Module 04.

## 5.4 Safety: `textContent` and `innerHTML`
`innerHTML` reads text as HTML. Text from a user can then run harmful code. **Use `textContent` for user input.**

## 5.5 Try It: A counter

```js
let count = 0;
const output = document.querySelector("#count");

document.querySelector("#add").addEventListener("click", () => {
    count += 1;
    output.textContent = count;
});
```

Write the HTML for `#count` and `#add`.

## 5.6 Advanced Note: Announce changes
A screen reader does not always report a text change. Add `aria-live="polite"` to the element that shows the result.

## 5.7 Exercises
1. Add a button that resets the counter.
2. Change the page theme with `document.body.classList.toggle("dark")`.

## 5.8 Check your understanding
- What does `querySelector` give when nothing matches?
- Why is `textContent` safer?

---

# Lesson 6: Module Project - Greeting Page

## 6.1 Project goal
A user types a name, presses a button, and sees a greeting.

## 6.2 Requirements

### Level 1: Beginner (required)
- A labeled input, a button, and an output element.
- An external script with `defer`.
- The greeting uses `textContent`.

### Level 2: Intermediate (recommended)
- A message if the input is empty.
- The `Enter` key also works, with a `<form>`.

### Level 3: Advanced (optional)
- A greeting that changes with the time of day.

## 6.3 Project folder
```
01-javascript-foundations/project/
├── index.html
├── style.css
└── script.js
```

## 6.4 Steps
1. Write the HTML.
2. Style it.
3. Select the elements.
4. Add the listener.
5. Test with an empty name.
6. Check the Console. Commit.

## 6.5 Starter template

```html
<form id="greet-form">
    <label for="name">Name</label>
    <input type="text" id="name">
    <button type="submit">Greet</button>
</form>
<p id="result" aria-live="polite"></p>
```

```js
const form = document.querySelector("#greet-form");
const input = document.querySelector("#name");
const result = document.querySelector("#result");

form.addEventListener("submit", (event) => {
    event.preventDefault();               // Stop the page reload
    const name = input.value.trim();
    result.textContent = name ? `Hello, ${name}!` : "Type your name.";
});
```

The last line uses `? :`. Module 02 explains it.

## 6.6 Self-check list
- [ ] No errors in the Console.
- [ ] The keyboard can do all actions.
- [ ] Input such as `<b>A</b>` shows as plain text.

## 6.7 Publish
Commit, push, and test the page on GitHub Pages.

## 6.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Empty input and keyboard work |
| 2 | Clear names |
| 2 | Clean Console and a clear commit |

---

# Module 01 Review

## Final quiz

1. What job does JavaScript do on a page?
2. Which attribute runs a script after HTML reading?
3. Which method prints a message?
4. Which error comes from an unknown name?
5. Is JavaScript case-sensitive?
6. How do you write a one-line comment?
7. Which method selects with a CSS selector?
8. Which property sets plain text?
9. Which method adds an event listener?
10. What does `event.preventDefault()` do in a form submit?

**Answers**

1. Behavior.
2. `defer`.
3. `console.log()`.
4. `ReferenceError`.
5. Yes.
6. `// comment`.
7. `querySelector`.
8. `textContent`.
9. `addEventListener`.
10. It stops the page from sending the form and reloading.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Script runs before elements exist | Use `defer`. |
| `querySelector("title")` for an id | Write `"#title"`. |
| `onClick` as the event name | Write `"click"`. |
| `innerHTML` with user text | Use `textContent`. |

## Glossary

| Term | Definition |
|------|------------|
| DOM | The page as a tree of objects. |
| Event | An action or signal. |
| Expression | Code that gives a value. |
| Statement | One instruction. |

## Module 01 progress checklist (copy to `PROGRESS.md`)

```markdown
## JavaScript Module 01: Foundations
- [ ] Lesson 1: What JavaScript is
- [ ] Lesson 2: Add a script
- [ ] Lesson 3: Console and errors
- [ ] Lesson 4: Syntax rules
- [ ] Lesson 5: First page changes
- [ ] Lesson 6: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 01

```js
console.log(value);
const el = document.querySelector("#id");
el.textContent = "Text";
el.classList.toggle("active");
el.addEventListener("click", () => { });
```

## Next module
Go to **Module 02: Values, Variables, and Operators**.
