# Module 11: Web Components and HTML APIs

![Map of the lessons in this module](../../assets/module-11.svg)

[Previous](Module%2010%20-%20Connecting-CSS-%26-javascript.md) | [All modules](README.md) | [Next](Module%2012%20-%20Validate-test-%26-publish.md)

**Lessons**

- [Lesson 1: Data Attributes and Templates](#lesson-1-data-attributes-and-templates)
- [Lesson 2: Custom Elements](#lesson-2-custom-elements)
- [Lesson 3: Shadow DOM and Slots](#lesson-3-shadow-dom-and-slots)
- [Lesson 4: Accessible and Form-Ready Components](#lesson-4-accessible-and-form-ready-components)
- [Lesson 5: Popover and Canvas](#lesson-5-popover-and-canvas)
- [Lesson 6: Module Project - Quantity Stepper](#lesson-6-module-project---quantity-stepper)

**Project folder:** `11-web-components/` (you make it in Lesson 6)
**Level:** Intermediate (with Advanced notes)
**Time:** 8 to 10 hours
**Writing style:** ASD-STE100 (Simplified Technical English)
**Prerequisites:** Modules 01 to 10

---

## Module Overview

### Goal
Make your own HTML elements and use built-in browser features.

### What you learn
After this module, you can:
1. Store data with `data-*` and reuse markup with `<template>`.
2. Define a custom element.
3. Use shadow DOM and slots.
4. Make a component that works with a keyboard and a form.
5. Use `popover` and `<canvas>`.

### The main idea of this module
Use a **native element first**. Make a component only when HTML has no element that does the job, or when you repeat the same structure many times.

---

# Lesson 1: Data Attributes and Templates

## 1.1 Learning objectives
After this lesson, you can:
- Read `data-*` values with `dataset`.
- Copy the content of a `<template>`.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Data attribute | An attribute that starts with `data-`. |
| Template | Markup that the browser keeps, but does not show. |
| Clone | A copy of a node. |

## 1.3 `data-*`

```html
<button type="button" data-product-id="42" data-action="buy">Buy</button>
```

```js
const btn = document.querySelector('[data-action="buy"]');
console.log(btn.dataset.productId); // "42"
```

`data-product-id` becomes `dataset.productId`. The value is always a string.

Do not store secrets. Each user can read them.

## 1.4 `<template>`

```html
<ul id="list"></ul>

<template id="row">
  <li><span class="name"></span></li>
</template>
```

```js
const template = document.querySelector('#row');
const list = document.querySelector('#list');

for (const name of ['Rice', 'Dal']) {
  const copy = template.content.cloneNode(true);
  copy.querySelector('.name').textContent = name;
  list.append(copy);
}
```

## 1.5 Try It
1. Add three more names to the list.
2. Look at the `<template>` in DevTools. Find `#document-fragment`.

## 1.6 Advanced Note
- Scripts and images in a template do not load until you put a copy in the page.
- `document.querySelector` does not search inside `template.content`.

## 1.7 Exercises
1. Build a card list from an array of five books.
2. Use `data-id` and one click listener to remove a card.

## 1.8 Check your understanding
- What does `cloneNode(true)` copy?
- What is the JavaScript name of `data-user-name`?

---

# Lesson 2: Custom Elements

## 2.1 Learning objectives
After this lesson, you can:
- Define and use a custom element.
- React to attribute changes.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Custom element | An element that you define. |
| Lifecycle callback | A method that the browser calls at a certain time. |
| Upgrade | The browser connects your class to an element that is in the page. |

## 2.3 A first element

```html
<hello-badge name="Meera"></hello-badge>
```

```js
class HelloBadge extends HTMLElement {
  static observedAttributes = ['name'];

  connectedCallback() {
    this.render();
  }

  attributeChangedCallback() {
    this.render();
  }

  render() {
    this.textContent = `Hello, ${this.getAttribute('name') ?? 'friend'}`;
  }
}

customElements.define('hello-badge', HelloBadge);
```

## 2.4 Rules
1. The name must have a hyphen and use lowercase letters.
2. Write the closing tag. A custom element cannot close itself.
3. You can define each name only one time.
4. In the constructor, do not read attributes or add children to the element itself.

## 2.5 Lifecycle callbacks

| Callback | The browser calls it when |
|----------|---------------------------|
| `connectedCallback` | The element goes into the page. |
| `disconnectedCallback` | The element leaves the page. |
| `attributeChangedCallback` | An observed attribute changes. |
| `adoptedCallback` | The element moves to another document. |

`connectedCallback` can run more than one time. Stop timers in `disconnectedCallback`.

## 2.6 Try It
1. In the console, change the `name` attribute. Look at the page.
2. Create the element with `document.createElement('hello-badge')` and add it.

## 2.7 Advanced Note
- `hello-badge:not(:defined)` selects an element before its upgrade.
- `customElements.whenDefined('hello-badge')` returns a promise.
- You can extend built-in elements with `is="..."`, but Safari does not support this.

## 2.8 Exercises
1. Make `<current-year>` that shows the year.
2. Make `<char-counter>` that shows the number of characters in a text area.

## 2.9 Check your understanding
- Why must the name have a hyphen?
- When does `attributeChangedCallback` run?

---

# Lesson 3: Shadow DOM and Slots

## 3.1 Learning objectives
After this lesson, you can:
- Attach a shadow root.
- Keep styles inside a component.
- Use slots.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Shadow DOM | A private tree inside an element. |
| Host | The element that has the shadow root. |
| Light DOM | The normal children that the page author writes. |
| Slot | A place where light DOM children appear. |

## 3.3 A card with slots

```html
<info-card>
  <h2 slot="title">Opening hours</h2>
  <p>Monday to Friday, 9 to 5.</p>
</info-card>

<template id="info-card-template">
  <style>
    :host { display: block; border: 1px solid #999; border-radius: 8px; padding: 1rem; }
    ::slotted(h2) { margin-top: 0; }
  </style>
  <slot name="title">Untitled</slot>
  <slot></slot>
</template>
```

```js
class InfoCard extends HTMLElement {
  constructor() {
    super();
    const template = document.querySelector('#info-card-template');
    this.attachShadow({ mode: 'open' }).append(template.content.cloneNode(true));
  }
}

customElements.define('info-card', InfoCard);
```

The text in `<slot name="title">` is the fallback. It shows when the page gives no title.

## 3.4 What crosses the shadow border?

| Item | Goes inside? |
|------|--------------|
| Page selectors such as `p { }` | No, not to shadow elements |
| Inherited values such as `color` and `font` | Yes |
| CSS custom properties such as `--accent` | Yes |
| `::part()` rules for elements with `part` | Yes |

## 3.5 Selectors inside a component

| Selector | Selects |
|----------|---------|
| `:host` | The host element |
| `:host([hidden])` | The host with `hidden` |
| `::slotted(p)` | A slotted `<p>` child |

If you set `display` on `:host`, add `:host([hidden]) { display: none; }`.

## 3.6 Try It
1. Add `p { color: red; }` to the page. Look at the slotted paragraph and at elements in the shadow tree.
2. Remove the title. Look at the fallback.

## 3.7 Advanced Note
- **Declarative shadow DOM:** `<template shadowrootmode="open">` makes a shadow root from HTML, without a script.
- **`mode: 'closed'`:** It hides `shadowRoot`. It is not a security feature.
- **IDs:** An ID inside a shadow tree is private to that tree.

## 3.8 Exercises
1. Add a footer slot to the card.
2. Let the page set the border color with `--card-border`.

## 3.9 Check your understanding
- What is the host?
- Name two things that go into a shadow tree from the page.

---

# Lesson 4: Accessible and Form-Ready Components

## 4.1 Learning objectives
After this lesson, you can:
- Keep native behavior in a component.
- Send a value from a component in a form.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| `ElementInternals` | An object that gives a custom element form and accessibility features. |
| Form-associated element | A custom element that takes part in a form. |

## 4.3 A custom element has no meaning by default

A `<my-button>` element has no role, no focus, and no keyboard support. Put a real `<button>` inside it:

```js
class ToggleButton extends HTMLElement {
  constructor() {
    super();
    const root = this.attachShadow({ mode: 'open', delegatesFocus: true });
    root.innerHTML = '<button type="button" aria-pressed="false"><slot></slot></button>';
    const button = root.querySelector('button');
    button.addEventListener('click', () => {
      const on = button.getAttribute('aria-pressed') === 'true';
      button.setAttribute('aria-pressed', String(!on));
    });
  }
}

customElements.define('toggle-button', ToggleButton);
```

```html
<toggle-button>Mute</toggle-button>
```

## 4.4 Join a form

A normal input inside shadow DOM is **not** part of the outer form. Use `ElementInternals`:

```js
class YesField extends HTMLElement {
  static formAssociated = true;

  constructor() {
    super();
    this.internals = this.attachInternals();
    this.internals.setFormValue('yes');
  }
}

customElements.define('yes-field', YesField);
```

```html
<form>
  <yes-field name="agree"></yes-field>
  <button type="submit">Send</button>
</form>
```

The form sends `agree=yes`.

## 4.5 Try It
1. Press `Tab` to move to the toggle button. Press `Space`.
2. Check the state in DevTools > Accessibility.

## 4.6 Advanced Note
- An ARIA ID reference such as `aria-labelledby` cannot point from one tree into another by ID.
- `internals.setValidity()` connects your component to form validation.
- `formResetCallback()` runs when the form resets.

## 4.7 Exercises
1. Add an `on` attribute to the toggle button.
2. Explain why `<button>` is better than `<div role="button">` here.

## 4.8 Check your understanding
- What does `delegatesFocus` do?
- How does a custom element send a value in a form?

---

# Lesson 5: Popover and Canvas

## 5.1 Learning objectives
After this lesson, you can:
- Make a popover without JavaScript.
- Draw simple shapes on a canvas.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Popover | Content that opens on top of the page. |
| Light dismiss | A click outside or `Esc` closes it. |
| Canvas | A drawing area that scripts paint. |

## 5.3 Popover

```html
<button type="button" popovertarget="help">Help</button>
<div id="help" popover>
  <p>Use 8 characters or more.</p>
</div>
```

| Need | Use |
|------|-----|
| A small menu or hint that does not block the page | `popover` |
| A task that the user must finish or cancel | `<dialog>` with `showModal()` |

## 5.4 Canvas

```html
<canvas id="chart" width="300" height="150" role="img" aria-label="Sales: January 40, February 90">
  Sales: January 40, February 90.
</canvas>
```

```js
const ctx = document.querySelector('#chart').getContext('2d');
ctx.fillStyle = '#2563eb';
ctx.fillRect(40, 110, 60, 40);
ctx.fillRect(160, 60, 60, 90);
```

A screen reader cannot read the drawing. Give a text alternative.

| Canvas | SVG |
|--------|-----|
| Pixels | Shapes in the DOM |
| Games, many objects | Icons, diagrams, small charts |

## 5.5 Try It
1. Open and close the popover with the keyboard.
2. Add a third bar to the chart.

## 5.6 Advanced Note
- `popover="manual"` does not close on an outside click.
- For a sharp canvas on a dense screen, multiply its pixel size by `devicePixelRatio`.

## 5.7 Exercises
1. Make a popover menu with three links.
2. Draw a bar chart from an array. Write the same data in a table.

## 5.8 Check your understanding
- What is light dismiss?
- When do you use SVG and not canvas?

---

# Lesson 6: Module Project - Quantity Stepper

## 6.1 Project goal
Build `<quantity-stepper>`: a number field with minus and plus buttons that works in a form.

## 6.2 Project folder

```
11-web-components/
├── index.html
├── quantity-stepper.js
└── README.md
```

## 6.3 Requirements

**Level 1: Beginner (required)**
- A shadow root with two buttons and a number input.
- A `label` attribute that names the input.

**Level 2: Intermediate (recommended)**
- `min`, `max`, and `value` attributes.
- The form sends the value and reset works.

**Level 3: Advanced (optional)**
- Style the buttons from the page with `::part(button)`.

## 6.4 Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Quantity stepper demo</title>
    <script src="quantity-stepper.js" defer></script>
  </head>
  <body>
    <main>
      <h1>Order tea</h1>
      <form>
        <p>Cups</p>
        <quantity-stepper name="cups" label="Cups" min="1" max="10" value="2"></quantity-stepper>
        <button type="submit">Order</button>
        <button type="reset">Reset</button>
      </form>
    </main>
  </body>
</html>
```

## 6.5 Starter JavaScript (`quantity-stepper.js`)

```js
const template = document.createElement('template');
template.innerHTML = `
  <style>
    :host { display: inline-flex; gap: 0.25rem; margin-right: 0.5rem; }
    button, input { font: inherit; min-height: 44px; }
    button { min-width: 44px; }
    input { width: 5rem; }
  </style>
  <button type="button" part="button" data-step="down" aria-label="Decrease">−</button>
  <input type="number">
  <button type="button" part="button" data-step="up" aria-label="Increase">+</button>
`;

class QuantityStepper extends HTMLElement {
  static formAssociated = true;

  constructor() {
    super();
    this.internals = this.attachInternals();
    const root = this.attachShadow({ mode: 'open', delegatesFocus: true });
    root.append(template.content.cloneNode(true));
    this.input = root.querySelector('input');

    root.addEventListener('click', (event) => {
      const button = event.target.closest('button');
      if (!button) return;
      if (button.dataset.step === 'up') this.input.stepUp();
      else this.input.stepDown();
      this.update();
      this.dispatchEvent(new Event('change', { bubbles: true }));
    });

    this.input.addEventListener('input', () => this.update());
  }

  connectedCallback() {
    this.input.min = this.getAttribute('min') ?? '0';
    this.input.max = this.getAttribute('max') ?? '99';
    this.input.setAttribute('aria-label', this.getAttribute('label') ?? 'Quantity');
    if (this.input.value === '') this.formResetCallback();
  }

  formResetCallback() {
    this.input.value = this.getAttribute('value') ?? this.input.min;
    this.update();
  }

  get value() {
    return this.input.value;
  }

  update() {
    this.internals.setFormValue(this.input.value);
    if (this.input.validity.valid) {
      this.internals.setValidity({});
    } else {
      this.internals.setValidity(this.input.validity, this.input.validationMessage, this.input);
    }
  }
}

customElements.define('quantity-stepper', QuantityStepper);
```

## 6.6 Self-check list
1. Can you use both buttons with the keyboard?
2. Does the address bar show `cups=` and the value after you select **Order**?
3. Does **Reset** bring back the first value?
4. Does the form refuse the value 20?

## 6.7 Grading guide (self-assessment)

| Area | Points |
|------|--------|
| Correct custom element and shadow DOM | 25 |
| Attributes | 20 |
| Form value, reset, and validity | 25 |
| Accessibility | 20 |
| README and Git commits | 10 |
| **Total** | **100** |

A score of 80 or more means you are ready for Module 12.

---

# Module 11 Review

## Final quiz

**Questions**

1. What does `dataset.userId` read?
2. Does `<template>` content show on the page?
3. What must a custom element name contain?
4. Which callback runs when an element goes into the page?
5. What does a slot do?
6. Do CSS custom properties go into shadow DOM?
7. Is `mode: 'closed'` a security feature?
8. What does `formAssociated` do?
9. Which attribute connects a button to a popover?
10. Can a screen reader read canvas pixels?

**Answers**

1. The `data-user-id` attribute.
2. No.
3. A hyphen.
4. `connectedCallback`.
5. It shows light DOM children inside the shadow tree.
6. Yes.
7. No.
8. It lets the element take part in a form.
9. `popovertarget`.
10. No.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `<my-card />` | Write `<my-card></my-card>`. |
| A clickable custom element with no button | Put a native `<button>` inside. |
| Event listeners added in each `connectedCallback` | Add them in the constructor. |
| User text in `innerHTML` | Use `textContent`. |
| A component for a native job | Use the native element. |

## Module 11 progress checklist (copy to `PROGRESS.md`)

```markdown
## Module 11: Web Components and HTML APIs
- [ ] Lesson 1: data-* and templates
- [ ] Lesson 2: Custom elements
- [ ] Lesson 3: Shadow DOM and slots
- [ ] Lesson 4: Accessible and form-ready components
- [ ] Lesson 5: Popover and canvas
- [ ] Lesson 6: Quantity stepper project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 11

```js
el.dataset.productId;
template.content.cloneNode(true);

class MyElement extends HTMLElement {
  static formAssociated = true;
  constructor() {
    super();
    this.internals = this.attachInternals();
    this.attachShadow({ mode: 'open' });
  }
}
customElements.define('my-element', MyElement);
```

```html
<slot name="title">Fallback</slot>
<button popovertarget="box">Open</button>
<div id="box" popover>...</div>
```

## Next module
Go to **Module 12: Validate, Test, and Publish**. You check your pages and put a site online.
