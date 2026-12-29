# Module 02: Selectors and the Cascade

```mermaid
flowchart LR
  A[1 Combinators] --> B[2 Attributes] --> C[3 Pseudo-classes] --> D[4 Pseudo-elements] --> E[5 Specificity] --> F[6 Cascade] --> G[7 Project]
```

[All modules](README.md) | [Previous](Module%2001%20-%20Foundations.md) | [Next](Module%2003%20-%20Box-Model-and-Units.md)

**Lessons**

- [Lesson 1: Combinators](#lesson-1-combinators)
- [Lesson 2: Attribute Selectors](#lesson-2-attribute-selectors)
- [Lesson 3: Pseudo-classes](#lesson-3-pseudo-classes)
- [Lesson 4: Pseudo-elements](#lesson-4-pseudo-elements)
- [Lesson 5: Specificity](#lesson-5-specificity)
- [Lesson 6: The Cascade and Inheritance](#lesson-6-the-cascade-and-inheritance)
- [Lesson 7: Module Project - Styled Article](#lesson-7-module-project---styled-article)

**Folder:** `02-selectors-and-cascade/`
**Level:** Beginner to Intermediate
**Time:** 7 to 9 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Select exactly the elements that you want. Know why one rule wins over a different rule.

### Prerequisites
- CSS Module 01.

### What you learn
After this module, you can:
1. Select elements by their position in the HTML tree.
2. Select elements by attribute and by state.
3. Style parts of an element.
4. Calculate specificity.
5. Explain the cascade and inheritance.

### How to use this module
- Read each lesson in order.
- Do the **Try It** tasks in a browser.
- Guess the result before you reload the page.
- Do the **Module Project** last.

### Folder structure for this module
```
02-selectors-and-cascade/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: Combinators

## 1.1 Learning objectives
After this lesson, you can:
- Use the 4 combinators.
- Read a selector from right to left.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Combinator | A symbol that shows the relation between two selectors. |
| Descendant | An element inside a different element, at any depth. |
| Child | An element directly inside its parent. |
| Sibling | An element with the same parent. |

## 1.3 The four combinators

| Selector | Name | Selects |
|----------|------|---------|
| `nav a` | Descendant | All `a` inside `nav`, at any depth |
| `ul > li` | Child | `li` that is directly inside `ul` |
| `h2 + p` | Next sibling | The `p` immediately after an `h2` |
| `h2 ~ p` | Subsequent sibling | All `p` after an `h2`, with the same parent |

```html
<article>
    <h2>Tea</h2>
    <p>First paragraph.</p>
    <p>Second paragraph.</p>
    <div><p>Deep paragraph.</p></div>
</article>
```

| Selector | Result |
|----------|--------|
| `article p` | All 3 paragraphs |
| `article > p` | First and second |
| `h2 + p` | First only |
| `h2 ~ p` | First and second |

## 1.4 Try It: Predict the result
1. Type the HTML above.
2. Add one rule from the table: `{ background-color: khaki; }`.
3. Guess the result, then reload.
4. Repeat for the other 3 selectors.

## 1.5 Advanced Note: Keep selectors short
The browser matches selectors from right to left. Speed is rarely a problem. Long selectors are a **maintenance** problem: `body main div ul li a` breaks when the HTML changes. A class such as `.menu-link` does not.

## 1.6 Exercises
1. Style links in `<nav>` only.
2. Remove the top margin of a paragraph that comes immediately after a heading.
3. **Advanced:** Add space between items with `li + li { margin-top: 0.5rem; }`. Explain why the first item gets no space.

## 1.7 Check your understanding
- What is the difference between `div p` and `div > p`?
- Can `h2 + p` select a paragraph before the `h2`?

---

# Lesson 2: Attribute Selectors

## 2.1 Learning objectives
After this lesson, you can:
- Select elements by attribute or attribute value.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Attribute selector | A selector in square brackets. |
| Prefix | The start of a value. |
| Suffix | The end of a value. |

## 2.3 The forms

| Selector | Matches |
|----------|---------|
| `[required]` | Has the attribute |
| `[type="email"]` | Value is exactly `email` |
| `a[href^="https://"]` | Value starts with |
| `a[href$=".pdf"]` | Value ends with |
| `a[href*="example"]` | Value contains |
| `[class~="note"]` | List of words contains `note` |
| `[lang\|="en"]` | `en`, or starts with `en-` |

Add `i` to ignore letter case: `a[href$=".pdf" i]`.

## 2.4 Try It: Mark the PDF links

```css
a[href$=".pdf" i]::after {
    content: " (PDF)";
}
```

Make 3 links. Make 1 of them end in `.pdf`. Only that link gets the label.

## 2.5 Advanced Note: State in attributes
Attributes can hold state, such as `aria-current="page"`. Style the attribute, and the style and the meaning stay together:

```css
[aria-current="page"] { font-weight: bold; }
```

## 2.6 Exercises
1. Give all required inputs a thicker border.
2. Style external links that start with `https://`.

## 2.7 Check your understanding
- What do `^=`, `$=`, and `*=` mean?

---

# Lesson 3: Pseudo-classes

## 3.1 Learning objectives
After this lesson, you can:
- Style states such as hover and focus.
- Select by position.
- Use `:not()`, `:is()`, `:where()`, and `:has()`.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Pseudo-class | A keyword with `:` that selects a state or a position. |
| Focus | The element that receives keyboard input. |

## 3.3 User states

```css
a:link    { color: #0b4f6c; }
a:visited { color: #6b3fa0; }
a:hover   { text-decoration-thickness: 3px; }
a:active  { color: #b00020; }

a:focus-visible {
    outline: 3px solid #ff8800;
    outline-offset: 2px;
}
```

Write the link states in this order: link, visited, hover, active. All have the same specificity, so the order decides.

**Never remove the focus outline without a replacement.** Keyboard users need it.

## 3.4 Position

```css
li:first-child    { font-weight: bold; }
li:last-child     { border-bottom: 0; }
tr:nth-child(odd) { background-color: #f1f5f9; }
li:nth-child(3n)  { color: teal; }     /* 3, 6, 9 ... */
p:first-of-type   { font-size: 1.2rem; }
```

`:first-child` counts all siblings. `:first-of-type` counts siblings with the same element name.

## 3.5 Forms

```css
input:checked + label { font-weight: bold; }
input:disabled        { opacity: 0.5; }
input:user-invalid    { border-color: #b00020; }
```

`:user-invalid` waits until the user uses the field.

## 3.6 Logic

```css
button:not(.primary)    { background: white; }
:is(header, footer) a   { color: inherit; }
:where(ul, ol)          { padding-left: 1.25rem; }
figure:has(figcaption)  { border: 1px solid #ccc; }
```

`:has()` selects a parent by what is inside it.

## 3.7 Try It: Zebra table
1. Make a table with a `<tbody>` and 6 rows.
2. Style `tbody tr:nth-child(even)`.
3. Add `tbody tr:hover`.

## 3.8 Advanced Note: Why `:visited` is limited
The browser lets `:visited` change colors only. This stops a page from reading your history.

## 3.9 Exercises
1. Make a visible focus style for links and buttons. Test it with the `Tab` key.
2. Select every third card in a list.
3. **Advanced:** Style a form that contains a checked checkbox, with `:has()`.

## 3.10 Check your understanding
- Why is `:focus-visible` important?
- What is the difference between `:first-child` and `:first-of-type`?

---

# Lesson 4: Pseudo-elements

## 4.1 Learning objectives
After this lesson, you can:
- Style a part of an element.
- Add decoration with `::before` and `::after`.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Pseudo-element | A keyword with `::` that styles a part of an element. |
| Generated content | Content that CSS adds. |

## 4.3 Common pseudo-elements

```css
p::first-line      { font-weight: 600; }
p::first-letter    { font-size: 2em; }
::selection        { background: #ffe066; }
input::placeholder { color: #6b7280; }
li::marker         { color: tomato; }
```

## 4.4 `::before` and `::after`

```css
.tip::before {
    content: "Tip: ";
    font-weight: bold;
}
```

- The `content` property is necessary. Without it, nothing appears.
- They do not work on void elements such as `<img>` and `<input>`.

**Rule:** Do not put important text in CSS. Put it in HTML.

## 4.5 Try It: A decorative line

```css
h2::after {
    content: "";
    display: block;
    width: 4rem;
    height: 4px;
    background: tomato;
}
```

## 4.6 Advanced Note: One colon or two
Old code uses `:before`. Browsers still accept it. Write `::before` in new code, because two colons show a pseudo-element.

## 4.7 Exercises
1. Change the color of list markers.
2. Add a quotation mark before each `<blockquote>`.

## 4.8 Check your understanding
- What happens if `::after` has no `content`?

---

# Lesson 5: Specificity

## 5.1 Learning objectives
After this lesson, you can:
- Calculate the specificity of a selector.
- Keep specificity low.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Specificity | The weight of a selector. |

## 5.3 Count three columns: (ID, CLASS, TYPE)

- **ID:** each `#id`.
- **CLASS:** each class, attribute selector, and pseudo-class.
- **TYPE:** each element name and pseudo-element.

| Selector | Specificity |
|----------|-------------|
| `*` | 0,0,0 |
| `p` | 0,0,1 |
| `ul li` | 0,0,2 |
| `.note` | 0,1,0 |
| `p.note:hover` | 0,2,1 |
| `#main` | 1,0,0 |
| `#main .note p` | 1,1,1 |

Compare from left to right. `0,1,0` wins over `0,0,9`. Columns do not carry over.

## 5.4 Special cases
- `:is()`, `:not()`, and `:has()` take the specificity of their strongest argument.
- `:where()` always has 0,0,0.
- Combinators add nothing.
- A `style` attribute wins over all selectors.
- `!important` wins over normal declarations.

## 5.5 Try It: Which color?

```html
<p id="intro" class="lead">Hello</p>
```

```css
#intro { color: green; }
p.lead { color: blue; }
p      { color: red; }
```

**Answer:** Green. `1,0,0` is stronger than `0,1,1` and `0,0,1`. The order does not matter here.

## 5.6 Advanced Note: Avoid `!important`
`!important` makes the next change difficult, because only a different `!important` can replace it. First lower the specificity of the old rule, or change the order.

## 5.7 Exercises
1. Calculate: `nav ul li a`, `.menu a:focus`, `#top nav`, `a[href]::after`.
2. Replace an id selector in your CSS with a class.

**Answers for 1:** 0,0,4. 0,2,1. 1,0,1. 0,1,2.

## 5.8 Check your understanding
- Can 11 classes win over 1 id?
- What is the specificity of `:where(#a)`?

---

# Lesson 6: The Cascade and Inheritance

## 6.1 Learning objectives
After this lesson, you can:
- Explain the order in which the browser decides.
- Use `inherit`, `initial`, `unset`, and `revert`.
- Use `@layer`.

## 6.2 Key terms

| Term | Meaning |
|------|---------|
| Cascade | The steps that select one winning declaration. |
| Inheritance | A child gets a value from its parent. |
| Origin | The source of a style: browser, user, or author (you). |
| Layer | A named group of rules with its own priority. |

## 6.3 The decision order (simplified)

When two declarations set the same property on the same element:

1. **Origin and importance.** Your normal styles win over browser styles.
2. **Style attribute.** An inline style wins over your style sheets.
3. **Layer.** For normal declarations, a later layer wins. Styles outside all layers win over all layers.
4. **Specificity.** The higher value wins.
5. **Order.** The last one wins.

With `!important`, the order of origins and layers is reversed.

## 6.4 Inheritance

Text properties usually inherit, such as `color`, `font-family`, and `line-height`. Box properties do not, such as `margin`, `padding`, and `border`.

A rule on the element itself always wins over an inherited value, even a weak rule such as `* { color: black; }`.

| Keyword | Effect |
|---------|--------|
| `inherit` | Use the value of the parent. |
| `initial` | Use the value from the CSS specification. |
| `unset` | `inherit` if the property inherits, or else `initial`. |
| `revert` | Go back to the value of an earlier origin, usually the browser style. |

```css
button {
    font: inherit;    /* Buttons do not use the page font by default */
}
```

## 6.5 Layers

```css
@layer base, components;

@layer base {
    a { color: navy; }
}

@layer components {
    a { color: teal; }   /* Wins: later layer */
}
```

## 6.6 Try It: Read the Styles panel
1. Make two rules for the same property.
2. Inspect the element.
3. Find the crossed-out declaration. Say which step of the cascade removed it.

## 6.7 Advanced Note: `@scope`
`@scope` limits rules to one part of the page, and adds "nearness" to the cascade. Check browser support on MDN before you use it.

## 6.8 Exercises
1. Set the font on `body`. Which elements do not use it?
2. Put a reset in a `reset` layer. Show that a simple class rule replaces it.

## 6.9 Check your understanding
- Two rules have equal specificity. Which wins?
- Does `border` inherit?

---

# Lesson 7: Module Project - Styled Article

## 7.1 Project goal
Style a long article with good selectors and no `!important`.

## 7.2 Requirements

### Level 1: Beginner (required)
- A title, 3 sections, a list, a table, and links.
- At least one child or sibling combinator.
- Styles for `:hover` and `:focus-visible`.

### Level 2: Intermediate (recommended)
- A zebra table with `:nth-child`.
- A `::before` label on tip boxes.
- A special first paragraph.

### Level 3: Advanced (optional)
- Layers: `reset`, `base`, `components`.
- One useful `:has()` rule.

## 7.3 Project folder
```
02-selectors-and-cascade/project/
├── index.html
└── style.css
```

## 7.4 Steps
1. Write the HTML.
2. Add base styles with type selectors.
3. Add classes for components.
4. Add states. Test them with the keyboard.
5. Validate, then commit.

## 7.5 Starter template

```css
@layer reset, base, components;

@layer reset {
    * { box-sizing: border-box; }
}

@layer base {
    body { max-width: 45rem; margin: 0 auto; padding: 1rem; line-height: 1.6; }
    h2 + p { margin-top: 0; }
    a:focus-visible { outline: 3px solid #ff8800; }
}

@layer components {
    .tip::before { content: "Tip: "; font-weight: bold; }
}
```

## 7.6 Self-check list
- [ ] No `!important`.
- [ ] No id selectors.
- [ ] Each selector has 3 parts or fewer.
- [ ] You can see the focus on every link.

## 7.7 Publish
Commit, push, and check the page on GitHub Pages.

## 7.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Low and clear specificity |
| 2 | Keyboard focus and contrast |
| 2 | Valid code and a clear commit |

---

# Module 02 Review

## Final quiz

1. Which combinator selects direct children only?
2. What does `a[href$=".zip"]` select?
3. Which pseudo-class selects even rows?
4. What property must `::before` have?
5. What is the specificity of `.a .b p`?
6. What is the specificity of `:where(.a)`?
7. Which wins: `#x` or `.a.b.c`?
8. Does `color` inherit?
9. Two equal rules: which wins?
10. Which layer wins for normal declarations, the first or the last?

**Answers**

1. `>`.
2. Links with an `href` that ends in `.zip`.
3. `:nth-child(even)`.
4. `content`.
5. 0,2,1.
6. 0,0,0.
7. `#x`.
8. Yes.
9. The last one.
10. The last.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `.a.b` when you mean `.a .b` | No space: one element. Space: descendant. |
| Removing `outline` | Give a clear replacement. |
| `:hover` before `:visited` | Use the order link, visited, hover, active. |
| Adding ids to win | Lower the other specificity. |

## Glossary

| Term | Definition |
|------|------------|
| Cascade | The method that selects the winning declaration. |
| Combinator | A symbol between selectors. |
| Inheritance | Passing a value from parent to child. |
| Pseudo-class | A state or position selector. |
| Pseudo-element | A part of an element. |
| Specificity | The weight of a selector. |

## Module 02 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 02: Selectors and the Cascade
- [ ] Lesson 1: Combinators
- [ ] Lesson 2: Attribute selectors
- [ ] Lesson 3: Pseudo-classes
- [ ] Lesson 4: Pseudo-elements
- [ ] Lesson 5: Specificity
- [ ] Lesson 6: Cascade and inheritance
- [ ] Lesson 7: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 02

```css
a b      { }   /* descendant */
a > b    { }   /* child */
a + b    { }   /* next sibling */
a ~ b    { }   /* later siblings */

[attr]  [attr="v"]  [attr^="v"]  [attr$="v"]  [attr*="v"]

:hover  :focus-visible  :checked  :nth-child(2n)  :not()  :is()  :where()  :has()
::before  ::after  ::marker  ::selection

/* specificity: (ID, CLASS, TYPE) */
```

## Next module
Go to **Module 03: Box Model and Units**. You learn how large each box is, and why.
