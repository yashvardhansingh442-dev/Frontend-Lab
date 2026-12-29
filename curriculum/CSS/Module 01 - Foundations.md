# Module 01: CSS Foundations

```mermaid
flowchart LR
  A[1 What CSS is] --> B[2 Add CSS] --> C[3 Syntax] --> D[4 Selectors] --> E[5 Color and text] --> F[6 Project]
```

[All modules](README.md) | [Next](Module%2002%20-%20Selectors-and-Cascade.md)

**Lessons**

- [Lesson 1: What CSS Is](#lesson-1-what-css-is)
- [Lesson 2: Three Ways to Add CSS](#lesson-2-three-ways-to-add-css)
- [Lesson 3: CSS Syntax](#lesson-3-css-syntax)
- [Lesson 4: Basic Selectors](#lesson-4-basic-selectors)
- [Lesson 5: Color, Text, and Developer Tools](#lesson-5-color-text-and-developer-tools)
- [Lesson 6: Module Project - Style Your First Page](#lesson-6-module-project---style-your-first-page)

**Folder:** `01-foundations/`
**Level:** Beginner (with Advanced notes)
**Time:** 6 to 8 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Learn what CSS does. Connect a style sheet to a page. Write your first rules.

### Prerequisites
- You can write a valid HTML document.
- You have VS Code, a modern browser, and Git.

### What you learn
After this module, you can:
1. Explain what CSS does and how the browser uses it.
2. Add CSS to a page in three ways, and choose the correct one.
3. Write valid rules, declarations, and comments.
4. Select elements by type, class, and id.
5. Set colors and basic text styles.
6. Find and test styles in Developer Tools.

### How to use this module
- Read each lesson in order.
- Do the **Try It** tasks while you read.
- Read the **Advanced Note** boxes if you have experience.
- Do the **Exercises**, then answer **Check your understanding**.
- Do the **Module Project** last.

### Folder structure for this module
```
01-foundations/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: What CSS Is

## 1.1 Learning objectives
After this lesson, you can:
- Explain the job of CSS.
- Explain why content and style are in different files.
- Name the source of the default styles.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| CSS | Cascading Style Sheets. The language that controls how a page looks. |
| Style sheet | A list of CSS rules. |
| Rule | A selector and a block of declarations. |
| Render | To draw a page on the screen. |
| User agent style sheet | The default styles that the browser has. |

## 1.3 HTML gives meaning, CSS gives appearance

HTML says **what** a thing is. CSS says **how** it looks.

```html
<h1>My Garden</h1>
```

```css
h1 {
    color: darkgreen;
    text-align: center;
}
```

The HTML stays the same when you change the design. One CSS file can style 100 pages. Change one line, and all 100 pages change.

## 1.4 Default styles

A page with no CSS is not without style. The browser adds its own rules. For example:
- `<h1>` is large and bold.
- Links are blue and underlined.
- `<body>` has a margin of 8px.

Your CSS replaces these defaults.

## 1.5 What the browser does

1. It reads the HTML and builds the **DOM**.
2. It reads the CSS and builds the **CSSOM**.
3. It combines them into the **render tree**.
4. It calculates the size and position of each box (**layout**).
5. It draws the pixels (**paint**).

## 1.6 Try It: Turn off CSS

1. Open any website in Chrome or Edge.
2. Press `F12`, then open the **Elements** tab.
3. In the `<head>`, delete the `<link rel="stylesheet">` and `<style>` elements one by one.
4. Watch the page change. The content stays. The design goes away.
5. Reload the page to restore it.

## 1.7 Advanced Note: CSS blocks rendering

The browser does not paint the page before it has the CSS in the `<head>`. A large or slow style sheet delays the first paint. Keep style sheets small. Do not load CSS that the page does not use.

## 1.8 Exercises
1. Write 3 differences between the jobs of HTML and CSS.
2. Open a page with no CSS. List 5 default styles that you see.
3. **Advanced:** In the **Styles** panel, find a rule with the label "user agent stylesheet". Write what it does.

## 1.9 Check your understanding
- What does CSS control?
- Why does an `<h1>` look large with no CSS?
- What is the CSSOM?

---

# Lesson 2: Three Ways to Add CSS

## 2.1 Learning objectives
After this lesson, you can:
- Add inline, internal, and external CSS.
- Choose the correct method.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Inline style | CSS in the `style` attribute of one element. |
| Internal style sheet | CSS in a `<style>` element in the page. |
| External style sheet | CSS in a separate `.css` file. |
| Relative path | A path that starts from the current file. |

## 2.3 Inline styles

```html
<p style="color: crimson;">This text is red.</p>
```

The style applies to this one element only. It is difficult to reuse and difficult to override.

## 2.4 Internal style sheet

```html
<head>
    <style>
        p {
            color: crimson;
        }
    </style>
</head>
```

The rules apply to this one page.

## 2.5 External style sheet

`index.html`:

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My page</title>
    <link rel="stylesheet" href="css/style.css">
</head>
```

`css/style.css`:

```css
p {
    color: crimson;
}
```

| Method | Applies to | Use it for |
|--------|-----------|------------|
| Inline | One element | Quick tests, values that a script calculates |
| Internal | One page | Small single-page demos |
| External | Many pages | Almost everything |

**Rule:** Use an external style sheet by default.

## 2.6 Try It: Connect a file

1. Make a folder `01-foundations/examples/`.
2. Make `index.html` with one heading and two paragraphs.
3. Make `style.css` in the same folder. Add `body { background-color: lightyellow; }`.
4. Add `<link rel="stylesheet" href="style.css">` to the `<head>`.
5. Open the page. The background is light yellow.
6. Change the file name in `href` to a wrong name. Reload. Find the 404 in the **Network** tab. Then repair it.

## 2.7 Advanced Note: `@import` and `media`

`@import url("other.css");` loads one style sheet from another. The browser finds the second file late, so prefer two `<link>` elements. You can also limit a sheet to a condition:

```html
<link rel="stylesheet" href="print.css" media="print">
```

## 2.8 Exercises
1. Style the same paragraph with all three methods. Use a different color for each. Which color wins? Why do you think so?
2. Move `style.css` into a `css/` folder. Repair the path.
3. **Advanced:** Add a print style sheet that hides images. Test it with Print Preview.

## 2.9 Check your understanding
- Which element connects an external style sheet?
- Why is an external style sheet better for a large site?

---

# Lesson 3: CSS Syntax

## 3.1 Learning objectives
After this lesson, you can:
- Name each part of a rule.
- Write comments.
- Predict what the browser does with an error.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Selector | The part that chooses elements. |
| Declaration | A property and a value. |
| Property | The thing that you change. |
| Value | The new setting. |
| Declaration block | The declarations between `{` and `}`. |

## 3.3 Anatomy of a rule

```
selector   declaration block
   |       |
   h1      {
             color: navy;        <- declaration
             font-size: 2rem;    <- property: value;
           }
```

- Put a colon `:` between the property and the value.
- Put a semicolon `;` after each declaration.
- Put one declaration on each line.

## 3.4 Comments

```css
/* This is a comment. */

/*
   A comment can use
   more than one line.
*/
```

CSS does not support `//` comments. A `//` line can break the next declaration.

## 3.5 Errors

CSS does not stop on an error. The browser ignores the part that it does not understand.

```css
p {
    colr: red;          /* Ignored: wrong property name */
    font-size: big;     /* Ignored: wrong value */
    color: green;       /* Works */
}
```

A missing semicolon is different. The browser reads two lines as one bad value, and ignores both.

```css
p {
    color: red          /* Missing ; */
    font-size: 20px;    /* Lost together with color */
}
```

## 3.6 Try It: Find the errors

```css
h1 {
    color = blue;
    font-size: 30 px;
    text-align: center
    margin-top: 0;
}
```

Find 3 errors. Then check your answer.

**Answer:** `=` must be `:`. `30 px` must be `30px` (no space). `text-align: center` needs a semicolon.

## 3.7 Advanced Note: Feature queries and fallbacks

Because the browser ignores unknown values, you can write a fallback first:

```css
.hero {
    height: 100vh;     /* All browsers */
    height: 100dvh;    /* Used if the browser knows dvh */
}
```

Use `@supports` to test a feature:

```css
@supports (display: grid) {
    .list { display: grid; }
}
```

## 3.8 Exercises
1. Write a rule that makes all `<h2>` elements purple and centered.
2. Add a comment above each rule in your style sheet.
3. Break one declaration on purpose. See how Developer Tools marks it.

## 3.9 Check your understanding
- Name the 4 parts of a rule.
- What does the browser do with an unknown property?
- How do you write a CSS comment?

---

# Lesson 4: Basic Selectors

## 4.1 Learning objectives
After this lesson, you can:
- Use type, class, id, and universal selectors.
- Group selectors.
- Choose between a class and an id.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Type selector | Selects all elements of one name, such as `p`. |
| Class selector | Selects elements with a class, such as `.note`. |
| ID selector | Selects the element with an id, such as `#main`. |
| Universal selector | `*`. Selects all elements. |
| Selector list | Selectors separated by commas. |

## 4.3 The selectors

```html
<h1 id="page-title">Recipes</h1>
<p class="note">Wash your hands.</p>
<p class="note important">The pan is hot.</p>
```

```css
* { box-sizing: border-box; }        /* universal */
p { line-height: 1.5; }              /* type */
.note { color: dimgray; }            /* class */
#page-title { font-size: 2.5rem; }   /* id */
.note.important { font-weight: bold; }  /* both classes */
h1, h2, h3 { font-family: Georgia, serif; }  /* list */
```

## 4.4 Class or id

| | Class | ID |
|---|-------|----|
| Times on one page | Many | One |
| Classes or ids on one element | Many | One |
| Good for CSS | Yes | Rarely |

**Rule:** Use classes for style. Use an id for a link target or a script.

## 4.5 Good class names

Name the **purpose**, not the appearance.

| Weak | Better | Reason |
|------|--------|--------|
| `.red-text` | `.error` | The color can change later. |
| `.big` | `.page-title` | The name says what it is. |
| `.Box1` | `.product-card` | Use lowercase and hyphens. |

## 4.6 Try It: Select one thing

1. Make a list with 5 `<li>` elements.
2. Add `class="done"` to two of them.
3. Make the done items gray, with `text-decoration: line-through`.
4. Run `document.querySelectorAll(".done")` in the **Console**. It returns 2 elements.

## 4.7 Advanced Note: One bad selector breaks the list

If one selector in a list is not valid, the browser ignores the **whole rule**.

```css
h1, p:unknown-thing { color: red; }   /* h1 is not red */
```

## 4.8 Exercises
1. Style all paragraphs, then make one paragraph different with a class.
2. Give two classes to one element. Write a rule that needs both.
3. Rename `.blue-box` to a name that shows its purpose.

## 4.9 Check your understanding
- What is the difference between `p.note` and `.note`?
- How many times can you use one id on a page?

---

# Lesson 5: Color, Text, and Developer Tools

## 5.1 Learning objectives
After this lesson, you can:
- Write colors in common formats.
- Set font, size, line height, and alignment.
- Test styles in Developer Tools.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Hex color | A color as `#` and hexadecimal digits. |
| Alpha | The level of opacity of a color. |
| Font stack | A list of fonts. The browser uses the first one that it has. |
| Contrast | The difference in light between text and background. |

## 5.3 Color formats

```css
color: tomato;                  /* named */
color: #ff6347;                 /* hex */
color: rgb(255 99 71);          /* red green blue */
color: rgb(255 99 71 / 50%);    /* 50% opacity */
color: hsl(9 100% 64%);         /* hue saturation lightness */
```

`color` sets the text. `background-color` sets the area behind it.

**Contrast:** Normal text needs a ratio of 4.5:1 or more (WCAG AA). Large text needs 3:1 or more.

## 5.4 Text properties

```css
body {
    font-family: system-ui, "Segoe UI", Arial, sans-serif;
    font-size: 1rem;          /* usually 16px */
    line-height: 1.5;         /* 1.5 times the font size */
}

h1 {
    font-weight: 700;
    text-align: center;
}
```

Always end a font stack with a generic family, such as `serif`, `sans-serif`, or `monospace`.

## 5.5 Try It: Use Developer Tools

1. Right-click a heading and select **Inspect**.
2. Look at the **Styles** panel. The rules that win are at the top.
3. A line through a declaration means that another declaration replaced it, or that it is not valid.
4. Click a color square. Change the color.
5. Open **Computed**. It shows the final value of each property.
6. Reload. Your changes are gone, because Developer Tools does not edit your file.

## 5.6 Advanced Note: `currentColor` and `color-scheme`

`currentColor` is the value of the element's `color`:

```css
.button {
    color: navy;
    border: 2px solid currentColor;
}
```

`:root { color-scheme: light dark; }` tells the browser that the page supports both themes.

## 5.7 Exercises
1. Write the same color as a name, a hex value, and `rgb()`.
2. Choose a text color and a background. Check the contrast in Developer Tools.
3. Change the `line-height` to 1, then 2. Write which is easier to read.

## 5.8 Check your understanding
- What is the difference between `color` and `background-color`?
- Why does a font stack end with a generic family?

---

# Lesson 6: Module Project - Style Your First Page

## 6.1 Project goal
Style a one-page "About Me" page with an external style sheet.

## 6.2 Requirements

### Level 1: Beginner (required)
- One HTML file and one CSS file. No inline styles.
- A font stack on `body`, with `line-height`.
- A text color and a background color with good contrast.
- At least one type selector and one class selector.

### Level 2: Intermediate (recommended)
- A color palette of 3 colors, used in the same way on all the page.
- A centered column: `max-width: 40rem; margin: 0 auto;`
- A comment above each group of rules.

### Level 3: Advanced (optional)
- A second page that uses the same style sheet.
- A print style sheet.

## 6.3 Project folder
```
01-foundations/project/
├── index.html
└── css/
    └── style.css
```

## 6.4 Steps
1. Write the HTML. Do not style it yet.
2. Link the style sheet.
3. Style `body` first.
4. Style the headings and links.
5. Add classes for special parts.
6. Validate, then commit.

## 6.5 Starter template

```css
/* Page */
body {
    max-width: 40rem;
    margin: 0 auto;
    padding: 1rem;
    font-family: system-ui, sans-serif;
    line-height: 1.5;
    color: #1f2933;
    background-color: #fafafa;
}

/* Headings */
h1,
h2 {
    color: #0b4f6c;
}

/* Special text */
.highlight {
    background-color: #fff3bf;
}
```

## 6.6 Self-check list
- [ ] The page has no inline styles.
- [ ] The CSS passes the [W3C CSS Validator](https://jigsaw.w3.org/css-validator/).
- [ ] Text is easy to read on a phone width.
- [ ] The **Network** tab shows no 404.

## 6.7 Publish
Commit the folder and push it to GitHub. Turn on GitHub Pages to see it online.

## 6.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 2 | Valid HTML and CSS |
| 2 | Good class names |
| 2 | Good contrast and readable text |
| 1 | Clear commit message |

---

# Module 01 Review

## Final quiz

1. What does CSS control?
2. Which of the three methods is the best default?
3. Which element connects a `.css` file?
4. What ends a declaration?
5. How do you write a comment?
6. What does `.card` select?
7. What does `#card` select?
8. What happens with a misspelled property?
9. What contrast ratio does normal text need for WCAG AA?
10. Do changes in Developer Tools save to your file?

**Answers**

1. The appearance and layout of a page.
2. An external style sheet.
3. `<link rel="stylesheet">`.
4. A semicolon.
5. `/* comment */`.
6. All elements with `class="card"`.
7. The element with `id="card"`.
8. The browser ignores that declaration.
9. 4.5:1 or more.
10. No (not by default).

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Missing semicolon | End each declaration with `;`. |
| Space before a unit (`10 px`) | Write `10px`. |
| `class=".note"` in HTML | Write `class="note"`. The dot is for CSS only. |
| Using `//` for comments | Use `/* */`. |
| Wrong path to the CSS file | Check the folder and the letter case. |

## Glossary

| Term | Definition |
|------|------------|
| Declaration | A property and a value. |
| Font stack | A list of fonts in order of choice. |
| Rule | A selector and a declaration block. |
| Selector | The pattern that chooses elements. |
| Style sheet | A set of CSS rules. |
| User agent style sheet | The default styles of the browser. |

## Module 01 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 01: Foundations
- [ ] Lesson 1: What CSS is
- [ ] Lesson 2: Three ways to add CSS
- [ ] Lesson 3: CSS syntax
- [ ] Lesson 4: Basic selectors
- [ ] Lesson 5: Color, text, and Developer Tools
- [ ] Lesson 6: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 01

```css
selector { property: value; }     /* rule */
p        { }                      /* type */
.note    { }                      /* class */
#main    { }                      /* id */
*        { }                      /* all */
h1, h2   { }                      /* list */

color: #0b4f6c;                   /* text */
background-color: rgb(0 0 0 / 5%);
font-family: system-ui, sans-serif;
font-size: 1rem;
line-height: 1.5;
text-align: center;
```

## Next module
Go to **Module 02: Selectors and the Cascade**. You learn how to target elements exactly, and which rule wins.
