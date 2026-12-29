# Module 10: Connecting CSS and JavaScript

![Map of the lessons in this module](../../assets/module-10.svg)

[Previous](Module%2009%20-%20Head-meta-%26-SEO.md) | [All modules](README.md) | [Next](Module%2011%20-%20Web-component-%26-HTML-API.md)

**Lessons**

- [Lesson 1: Connecting CSS](#lesson-1-connecting-css)
- [Lesson 2: The Cascade and the Box Model](#lesson-2-the-cascade-and-the-box-model)
- [Lesson 3: Loading JavaScript](#lesson-3-loading-javascript)
- [Lesson 4: The DOM and Events](#lesson-4-the-dom-and-events)
- [Lesson 5: Forms with JavaScript](#lesson-5-forms-with-javascript)
- [Lesson 6: Module Project - Signup Form](#lesson-6-module-project---signup-form)

**Project folder:** `10-css-javascript/` (you make it in Lesson 6)
**Level:** Beginner (with Advanced notes)
**Time:** 8 to 10 hours
**Writing style:** ASD-STE100 (Simplified Technical English)
**Prerequisites:** Modules 01 to 09

---

## Module Overview

### Goal
Connect style and behavior to your HTML.

### What you learn
After this module, you can:
1. Connect a stylesheet to a page.
2. Explain the cascade, specificity, and the box model.
3. Load scripts with `defer` and `type="module"`.
4. Find and change elements with JavaScript.
5. React to events.
6. Read and check form data.

### The main idea of this module

| Layer | Job |
|-------|-----|
| HTML | Meaning and structure |
| CSS | Appearance |
| JavaScript | Behavior |

Keep the layers in separate files. Build the HTML first.

---

# Lesson 1: Connecting CSS

## 1.1 Learning objectives
After this lesson, you can:
- Use external, internal, and inline CSS.
- Choose the correct method.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Stylesheet | A list of CSS rules. |
| Selector | The part of a rule that chooses elements. |
| Declaration | A property and a value. |

## 1.3 Three methods

```html
<!-- 1. External: best for most pages -->
<link rel="stylesheet" href="style.css" />

<!-- 2. Internal: for one page -->
<style>
  h1 { color: darkgreen; }
</style>

<!-- 3. Inline: for one element. Use it rarely. -->
<p style="color: darkgreen;">Text</p>
```

| Method | Good | Bad |
|--------|------|-----|
| External | Many pages share it. The browser can cache it. | One more request. |
| Internal | All in one file. | Other pages cannot use it. |
| Inline | Fast to test. | Hard to change. Hard to override. |

## 1.4 A rule

```css
p {
  color: #1c1b19;
  line-height: 1.6;
}
```

`p` is the selector. `color: #1c1b19` is a declaration.

## 1.5 Styles for different situations

```html
<link rel="stylesheet" href="print.css" media="print" />
```

```css
@media (min-width: 40rem) {
  .cards { display: grid; grid-template-columns: 1fr 1fr; }
}
```

## 1.6 Try It
1. Make `index.html` and `style.css`.
2. Make all headings green.
3. Change the file name in `href`. Look at the error in DevTools > Console or Network.

## 1.7 Advanced Note
- **Render blocking:** The browser waits for CSS before it draws the page.
- **`@import`:** It can delay loading. Prefer `<link>`.
- **`disabled`:** A script can turn a stylesheet off with `link.disabled = true`.

## 1.8 Exercises
1. Move all inline styles from an earlier page into one file.
2. Make a print stylesheet that hides the navigation.

## 1.9 Check your understanding
- Which method do you use for a site with ten pages?
- What does `media="print"` do?

---

# Lesson 2: The Cascade and the Box Model

## 2.1 Learning objectives
After this lesson, you can:
- Select by element, class, and ID.
- Predict which rule wins.
- Use margin, border, and padding.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Cascade | The method that chooses between rules. |
| Specificity | The weight of a selector. |
| Inheritance | A child gets some values from its parent. |

## 2.3 Basic selectors

| Selector | Selects |
|----------|---------|
| `p` | All `<p>` elements |
| `.note` | All elements with `class="note"` |
| `#intro` | The element with `id="intro"` |
| `nav a` | All links inside `<nav>` |
| `a:hover` | A link under the pointer |

## 2.4 Which rule wins?

For your own normal rules (no `!important`, no layers):

1. An inline style wins over a selector.
2. A more specific selector wins: ID, then class, then element.
3. If specificity is equal, the **later** rule wins.

```css
p { color: black; }
.note { color: blue; }   /* wins for <p class="note"> */
```

## 2.5 The box model

Each element is a box:

```
margin
  └─ border
       └─ padding
            └─ content
```

```css
* { box-sizing: border-box; }

.card {
  width: 100%;
  max-width: 20rem;
  padding: 1rem;
  border: 1px solid #999;
  margin: 1rem auto;
}
```

- `border-box` includes padding and border in the width.
- `max-width` prevents sideways scrolling on small screens.
- Use margin and padding for space. Do not use `<br>` or `&nbsp;`.

## 2.6 Try It
1. Open DevTools > Elements > Computed.
2. Select an element. Look at the box model picture.
3. Change the padding in DevTools.

## 2.7 Advanced Note
- **`!important`:** It overrides normal rules. It makes later changes hard.
- **Cascade layers:** `@layer reset, base, components;` sets the order of groups.
- **Margin collapse:** Vertical margins of two blocks can join into one margin.

## 2.8 Exercises
1. Write three rules for one element. Predict the color. Then test.
2. Make a card with 16 px padding and a border.

## 2.9 Check your understanding
- What is between the content and the border?
- Which is more specific: `.menu` or `#menu`?

---

# Lesson 3: Loading JavaScript

## 3.1 Learning objectives
After this lesson, you can:
- Explain how a script can block the parser.
- Use `defer`, `async`, and `type="module"`.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Parser | The part of the browser that reads HTML. |
| Blocking | The browser stops and waits. |
| Module | A script file with its own scope, `import`, and `export`. |

## 3.3 Four ways to load a file

```html
<script src="a.js"></script>
<script src="b.js" defer></script>
<script src="c.js" async></script>
<script src="d.js" type="module"></script>
```

| Method | Stops the parser? | Runs when | Keeps order? |
|--------|-------------------|-----------|--------------|
| Plain | Yes | At once | Yes |
| `defer` | No | After the HTML is read | Yes |
| `async` | Only while it runs | As soon as it arrives | No |
| `type="module"` | No | After the HTML is read | Yes, by default |

## 3.4 Which one to use?
- Your page script: `defer` or `type="module"`.
- An independent script, such as statistics: `async`.

## 3.5 Module files need a server

A browser does not load module files from `file://`. Start a local server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## 3.6 When JavaScript is off

```html
<noscript>
  <p>This calculator needs JavaScript.</p>
</noscript>
```

Where possible, make the basic task work without JavaScript. This is **progressive enhancement**.

## 3.7 Try It
1. Put a plain script in `<head>` that changes the `<h1>`. Read the console error.
2. Add `defer`. Test again.

## 3.8 Advanced Note
- `defer` has no effect on a script without `src`.
- `DOMContentLoaded` fires after deferred and module scripts run.
- A module script uses strict mode.

## 3.9 Exercises
1. Three scripts depend on each other. Which attribute do you use?
2. Explain the difference between `defer` and `async` with a timeline drawing.

## 3.10 Check your understanding
- Why can a plain script in `<head>` fail to find an element?
- Which method does not keep the order?

---

# Lesson 4: The DOM and Events

## 4.1 Learning objectives
After this lesson, you can:
- Select elements.
- Change text, classes, and attributes.
- Add event listeners.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| DOM | Document Object Model. The tree of objects that the browser makes from HTML. |
| Event | Something that occurs, such as a click. |
| Listener | A function that runs when an event occurs. |

## 4.3 Select elements

```js
const title = document.querySelector('h1');
const items = document.querySelectorAll('.item');
```

`querySelector` returns the first match, or `null`.

## 4.4 Change elements

```js
title.textContent = 'New title';
title.classList.add('active');
title.setAttribute('data-state', 'ready');

const li = document.createElement('li');
li.textContent = 'Milk';
document.querySelector('#list').append(li);
```

**Warning:** Do not put user text into `innerHTML`. An attacker can add code. This attack is **XSS** (cross-site scripting). Use `textContent`.

## 4.5 Events

```html
<button type="button" id="menu-btn" aria-expanded="false" aria-controls="menu">Menu</button>
<ul id="menu" hidden>
  <li><a href="#about">About</a></li>
</ul>
```

```js
const btn = document.querySelector('#menu-btn');
const menu = document.querySelector('#menu');

btn.addEventListener('click', () => {
  const open = btn.getAttribute('aria-expanded') === 'true';
  btn.setAttribute('aria-expanded', String(!open));
  menu.hidden = open;
});
```

The button works with a mouse, touch, and keyboard. You write no key code.

## 4.6 One listener for many items

```js
document.querySelector('#list').addEventListener('click', (event) => {
  const button = event.target.closest('button.remove');
  if (button) button.closest('li').remove();
});
```

This is **event delegation**. It also works for items that you add later.

## 4.7 Try It
1. Open the console. Run `document.querySelector('h1').textContent`.
2. Change the text from the console.

## 4.8 Advanced Note
- **Bubbling:** An event goes from the target up to its parents.
- **`defaultPrevented`:** It shows if some code called `preventDefault()`.
- **Focus:** If you remove the element that has focus, move focus to a logical place.

## 4.9 Exercises
1. Make a button that changes between a light and a dark theme.
2. Make a list where the user can add and remove items.

## 4.10 Check your understanding
- Why is `textContent` safer than `innerHTML`?
- What is event delegation?

---

# Lesson 5: Forms with JavaScript

## 5.1 Learning objectives
After this lesson, you can:
- Stop the normal form submit.
- Read data with `FormData`.
- Add your own validation rule.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| `FormData` | An object that holds the names and values of a form. |
| Constraint validation | The browser checks of `required`, `type`, `pattern`, and others. |

## 5.3 Read the form

```js
const form = document.querySelector('#signup');

form.addEventListener('submit', (event) => {
  event.preventDefault();
  const data = new FormData(form);
  console.log(data.get('email'));
  console.log(data.getAll('topic')); // all checked boxes
});
```

- Only controls with a `name` are included.
- `Object.fromEntries(data)` keeps only **one** value for each name. Use `getAll` for groups.

## 5.4 Built-in validation first

The `submit` event occurs only if all constraints pass. Let HTML do as much work as possible.

## 5.5 Your own rule

```js
const password = document.querySelector('#password');
const confirmBox = document.querySelector('#confirm');

function checkMatch() {
  const same = password.value === confirmBox.value;
  confirmBox.setCustomValidity(same ? '' : 'The passwords do not match.');
}

password.addEventListener('input', checkMatch);
confirmBox.addEventListener('input', checkMatch);
```

A text that is not empty makes the control invalid. An empty text makes it valid.

## 5.6 Send the data

```js
async function send(form) {
  const response = await fetch(form.action, {
    method: 'POST',
    body: new FormData(form),
  });
  if (!response.ok) throw new Error(`Error ${response.status}`);
}
```

This needs a server that accepts the request. The server must check all data again.

## 5.7 Try It
1. Submit a form with an empty required field. Check if your `submit` code runs.
2. Fill in the field. Submit again.

## 5.8 Advanced Note
- `form.checkValidity()` returns `true` or `false`. `form.reportValidity()` also shows the messages.
- `form.submit()` skips validation and the `submit` event. `form.requestSubmit()` does not.
- `input.validity.patternMismatch` and similar properties tell which check failed.

## 5.9 Exercises
1. Show the form values in a list after submit.
2. Require at least one checkbox in a group.

## 5.10 Check your understanding
- What does `preventDefault()` do in a submit event?
- Why must the server check the data?

---

# Lesson 6: Module Project - Signup Form

## 6.1 Project goal
Build a signup form that checks the data and shows a success message.

## 6.2 Project folder

```
10-css-javascript/
├── index.html
├── style.css
├── script.js
└── README.md
```

## 6.3 Requirements

**Level 1: Beginner (required)**
- Name, email, password, and confirm password, each with a label.
- External CSS and a deferred script.
- A password match rule.

**Level 2: Intermediate (recommended)**
- A success message in a `role="status"` area.
- No sideways scroll at 320 px.

**Level 3: Advanced (optional)**
- A password strength hint.

## 6.4 Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Create an account</title>
    <link rel="stylesheet" href="style.css" />
    <script src="script.js" defer></script>
  </head>
  <body>
    <main>
      <h1>Create an account</h1>
      <form id="signup">
        <label for="name">Name</label>
        <input id="name" name="name" autocomplete="name" required />

        <label for="email">Email</label>
        <input id="email" name="email" type="email" autocomplete="email" required />

        <label for="password">Password (8 characters or more)</label>
        <input id="password" name="password" type="password" minlength="8" autocomplete="new-password" required />

        <label for="confirm">Confirm password</label>
        <input id="confirm" name="confirm" type="password" autocomplete="new-password" required />

        <button type="submit">Create account</button>
      </form>
      <p id="result" role="status"></p>
    </main>
  </body>
</html>
```

## 6.5 Starter CSS (`style.css`)

```css
* { box-sizing: border-box; }
body { margin: 0; font: 16px/1.6 system-ui, sans-serif; }
main { max-width: 26rem; margin: 0 auto; padding: 1rem; }
label { display: block; margin-top: 1rem; }
input, button { width: 100%; padding: 0.6rem; font: inherit; }
button { margin-top: 1.5rem; }
input:user-invalid { border: 2px solid #b91c1c; }
:focus-visible { outline: 3px solid #2563eb; outline-offset: 2px; }
```

## 6.6 Starter JavaScript (`script.js`)

```js
const form = document.querySelector('#signup');
const password = document.querySelector('#password');
const confirmBox = document.querySelector('#confirm');
const result = document.querySelector('#result');

function checkMatch() {
  const same = password.value === confirmBox.value;
  confirmBox.setCustomValidity(same ? '' : 'The passwords do not match.');
}

password.addEventListener('input', checkMatch);
confirmBox.addEventListener('input', checkMatch);

form.addEventListener('submit', (event) => {
  event.preventDefault();
  const name = new FormData(form).get('name');
  result.textContent = `Thank you, ${name}. This demo does not send data.`;
  form.reset();
});
```

This form has no `method`. If the script fails, the browser sends the values in the URL. In a real form, set `method="post"` and a server `action`.

## 6.7 Self-check list
1. Do the two password fields show an error when they differ?
2. Can you use the form with only the keyboard?
3. Is there no console error?
4. Does the validator show 0 errors?

## 6.8 Grading guide (self-assessment)

| Area | Points |
|------|--------|
| Correct HTML and labels | 25 |
| CSS layout and focus style | 20 |
| Validation | 25 |
| Safe DOM updates | 15 |
| README and Git commits | 15 |
| **Total** | **100** |

A score of 80 or more means you are ready for Module 11.

---

# Module 10 Review

## Final quiz

**Questions**

1. Which element connects an external stylesheet?
2. Which is stronger: a class selector or an element selector?
3. What does `box-sizing: border-box` do?
4. Does `defer` keep script order?
5. Why do module files need a server?
6. What does `querySelector` return if nothing matches?
7. Why can `innerHTML` be dangerous?
8. How do you read all checked boxes with one name?
9. What does `setCustomValidity('')` do?
10. Does client validation protect the server?

**Answers**

1. `<link rel="stylesheet">`.
2. The class selector.
3. The width includes padding and border.
4. Yes.
5. The browser blocks module loading from `file://`.
6. `null`.
7. It can run code from user text (XSS).
8. `formData.getAll('name')`.
9. It removes your custom error.
10. No.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Script runs before the element exists | Use `defer`. |
| `onclick` on a `<div>` | Use a `<button>`. |
| User text in `innerHTML` | Use `textContent`. |
| Fixed width in pixels | Use `max-width`. |
| Input with no `name` | Add `name`. |

## Module 10 progress checklist (copy to `PROGRESS.md`)

```markdown
## Module 10: CSS and JavaScript
- [ ] Lesson 1: Connecting CSS
- [ ] Lesson 2: Cascade and box model
- [ ] Lesson 3: Loading JavaScript
- [ ] Lesson 4: DOM and events
- [ ] Lesson 5: Forms with JavaScript
- [ ] Lesson 6: Signup form project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 10

```html
<link rel="stylesheet" href="style.css" />
<script src="script.js" defer></script>
```

```js
const el = document.querySelector('.name');
el.textContent = 'Text';
el.classList.toggle('open');
el.addEventListener('click', (event) => {});
const data = new FormData(form);
input.setCustomValidity('Message');
```

## Next module
Go to **Module 11: Web Components and HTML APIs**. You learn `data-*`, templates, custom elements, shadow DOM, popovers, and canvas.
