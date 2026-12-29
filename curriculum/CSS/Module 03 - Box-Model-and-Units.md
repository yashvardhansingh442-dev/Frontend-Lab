# Module 03: Box Model and Units

```mermaid
flowchart LR
  A[1 The box model] --> B[2 Size] --> C[3 Spacing] --> D[4 Borders] --> E[5 Units] --> F[6 Display and overflow] --> G[7 Project]
```

[All modules](README.md) | [Previous](Module%2002%20-%20Selectors-and-Cascade.md)

**Lessons**

- [Lesson 1: The Box Model](#lesson-1-the-box-model)
- [Lesson 2: Width, Height, and box-sizing](#lesson-2-width-height-and-box-sizing)
- [Lesson 3: Padding and Margin](#lesson-3-padding-and-margin)
- [Lesson 4: Borders, Corners, and Outlines](#lesson-4-borders-corners-and-outlines)
- [Lesson 5: Units](#lesson-5-units)
- [Lesson 6: Display and Overflow](#lesson-6-display-and-overflow)
- [Lesson 7: Module Project - Profile Card](#lesson-7-module-project---profile-card)

**Folder:** `03-box-model-and-units/`
**Level:** Beginner to Intermediate
**Time:** 7 to 9 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Control the size of each box and the space around it.

### Prerequisites
- CSS Modules 01 and 02.

### What you learn
After this module, you can:
1. Name the 4 layers of a box.
2. Calculate the real size of an element.
3. Use padding and margin correctly.
4. Add borders, round corners, and outlines.
5. Choose a unit.
6. Control display and overflow.

### How to use this module
- Read each lesson in order.
- Keep Developer Tools open.
- Calculate first. Then check in the **Computed** panel.
- Do the **Module Project** last.

### Folder structure for this module
```
03-box-model-and-units/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: The Box Model

## 1.1 Learning objectives
After this lesson, you can:
- Name the layers of a box.
- Read the box diagram in Developer Tools.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Content | The text or image in the box. |
| Padding | Space inside the border. |
| Border | The line around the padding. |
| Margin | Space outside the border. |

## 1.3 Four layers

```
+---------------- margin ----------------+
|  +------------- border -------------+  |
|  |  +---------- padding ----------+ |  |
|  |  |           content           | |  |
|  |  +-----------------------------+ |  |
|  +----------------------------------+  |
+----------------------------------------+
```

- The background color covers the content and the padding. By default, it also goes below the border.
- The margin is always transparent.

## 1.4 Try It: See the box
1. Make a `div` with `padding: 20px; border: 5px solid; margin: 30px;`.
2. Inspect it.
3. In **Computed**, find the colored box diagram.
4. Move the mouse over each layer. The page shows the area.

## 1.5 Advanced Note: A debug outline
```css
* { outline: 1px solid red; }
```
An outline does not change the layout. Remove this line when you finish.

## 1.6 Exercises
1. Draw the box of an `h1` and write its 4 values.
2. Find the default margin of `body` and `p`.

## 1.7 Check your understanding
- Which layer is transparent at all times?
- Is padding inside or outside the border?

---

# Lesson 2: Width, Height, and box-sizing

## 2.1 Learning objectives
After this lesson, you can:
- Calculate the rendered width.
- Use `border-box`.
- Use `max-width` and `min-height`.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| `content-box` | The default. `width` is the content only. |
| `border-box` | `width` includes content, padding, and border. |

## 2.3 The two calculations

```css
.box {
    width: 300px;
    padding: 20px;
    border: 5px solid;
}
```

| `box-sizing` | Visible width |
|--------------|---------------|
| `content-box` | 300 + 40 + 10 = **350px** |
| `border-box` | **300px** (the content is 250px) |

Margin is not part of either value.

Use this at the start of your style sheets:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

## 2.4 Flexible sizes

```css
.card {
    width: 100%;
    max-width: 24rem;   /* Never wider than this */
    min-height: 10rem;  /* Can grow with more text */
}

img {
    max-width: 100%;    /* Never wider than its container */
    height: auto;       /* Keeps the shape */
}
```

**Rule:** Avoid a fixed `height` on boxes with text. The text can overflow.

## 2.5 Try It: Compare
1. Make 2 boxes with the CSS in 2.3.
2. Give one `box-sizing: content-box` and the other `border-box`.
3. Measure both in Developer Tools.

## 2.6 Advanced Note: Percent height
`height: 50%` usually works only when the parent has a definite height. For a full screen section, use `min-height: 100dvh`.

## 2.7 Exercises
1. A box has `width: 200px; padding: 10px 30px; border: 2px solid;`. Find the width in both modes.
2. Make an image that shrinks on a narrow screen.

**Answer for 1:** `content-box` = 264px. `border-box` = 200px.

## 2.8 Check your understanding
- Which mode includes padding in `width`?
- Why is `max-width` better than `width` for a text column?

---

# Lesson 3: Padding and Margin

## 3.1 Learning objectives
After this lesson, you can:
- Use the shorthand.
- Center a block.
- Predict margin collapse.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Shorthand | One property that sets several properties. |
| Margin collapse | Two vertical margins that become one. |

## 3.3 Shorthand

```css
margin: 10px;                  /* all sides */
margin: 10px 20px;             /* top-bottom, left-right */
margin: 10px 20px 30px;        /* top, left-right, bottom */
margin: 10px 20px 30px 40px;   /* top, right, bottom, left */
```

The order with 4 values is clockwise from the top.

## 3.4 Logical properties

```css
.note {
    padding-block: 1rem;    /* top and bottom in English */
    padding-inline: 2rem;   /* left and right in English */
    margin-inline: auto;    /* center the block */
}
```

They adapt to other writing directions. To center with `auto`, the block must be narrower than its container.

## 3.5 Margin collapse

In normal block layout, vertical margins that touch become one margin. With two positive values, the larger one wins.

```css
h2 { margin-bottom: 30px; }
p  { margin-top: 20px; }     /* Space between them: 30px, not 50px */
```

- A first child's top margin can also go outside its parent.
- Left and right margins do not collapse.
- Flex and grid items do not collapse.

To keep a child's margin inside, give the parent padding, a border, or `display: flow-root`.

## 3.6 Try It: Measure the space
1. Build the `h2` and `p` example.
2. Measure the gap. It is 30px.
3. Put both in a parent with `display: flex; flex-direction: column;`. The gap is now 50px.

## 3.7 Advanced Note: Negative margins and percent
Margins can be negative. Padding cannot. A percent value for padding or margin uses the **width** of the containing block, also for top and bottom.

## 3.8 Exercises
1. Center a 30rem column.
2. Make equal space between paragraphs with only `margin-top`.

## 3.9 Check your understanding
- In `margin: 1px 2px 3px 4px`, what is the left margin?
- Margins of 40px and 10px collapse. What is the space?

---

# Lesson 4: Borders, Corners, and Outlines

## 4.1 Learning objectives
After this lesson, you can:
- Set borders and rounded corners.
- Choose between a border and an outline.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Radius | The size of the curve at a corner. |
| Outline | A line outside the border that takes no space. |

## 4.3 Syntax

```css
.card {
    border: 1px solid #cbd5e1;      /* width style color */
    border-left: 6px solid tomato;
    border-radius: 12px;
}

.avatar { border-radius: 50%; }     /* circle, if width = height */

button:focus-visible {
    outline: 3px solid #ff8800;
    outline-offset: 3px;
}
```

A border needs a **style**. `border: 2px red;` shows nothing.

## 4.4 Try It: Shapes
Make a square, a rounded card, a pill (`border-radius: 999px`), and a circle.

## 4.5 Advanced Note: Shadows
`box-shadow: 0 4px 12px rgb(0 0 0 / 15%);` adds depth and takes no layout space. You learn more in Module 05.

## 4.6 Exercises
1. Make a quote with a left border only.
2. Add a border on hover without a jump. (Hint: start with a transparent border.)

## 4.7 Check your understanding
- Which takes space, a border or an outline?

---

# Lesson 5: Units

## 5.1 Learning objectives
After this lesson, you can:
- Choose between absolute and relative units.
- Use `calc()` and `clamp()`.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Absolute unit | A unit with a fixed size, such as `px`. |
| Relative unit | A unit that depends on a different value. |
| Viewport | The visible area of the page. |

## 5.3 The units

| Unit | Depends on | Use it for |
|------|-----------|------------|
| `px` | Fixed CSS pixel | Borders, shadows |
| `rem` | Font size of the root element | Text and spacing |
| `em` | Font size of the element (for `font-size`: of the parent) | Space that grows with its text |
| `%` | Usually the containing block | Flexible widths |
| `vw`, `vh` | 1% of the viewport width or height | Large sections |
| `dvh` | Viewport height that follows mobile toolbars | Full screen on phones |
| `ch` | Width of the digit `0` | Line length |

Use `rem` for font size. It follows the text size that the user selected.

## 5.4 Functions

```css
.page  { width: min(65ch, 100% - 2rem); margin-inline: auto; }
.side  { width: calc(100% - 16rem); }
h1     { font-size: clamp(1.75rem, 1rem + 3vw, 3rem); }  /* min, preferred, max */
```

In `calc()`, put spaces around `+` and `-`.

## 5.5 Try It: `em` grows, `rem` does not

```css
.parent { font-size: 20px; }
.a { font-size: 1.5em; }    /* 30px */
.b { font-size: 1.5rem; }   /* 24px, if the root is 16px */
```

Put an `.a` inside an `.a`. The inner text is 45px.

## 5.6 Advanced Note: Do not fix the root in px
`html { font-size: 16px; }` removes the user's text size choice. Leave the root size alone.

## 5.7 Exercises
1. The root is 16px. Find `2.5rem` in px.
2. Make a heading that is fluid between 2rem and 4rem.
3. Test your page at 200% zoom.

**Answer for 1:** 40px.

## 5.8 Check your understanding
- What is the difference between `em` and `rem`?
- Why is `ch` useful for text?

---

# Lesson 6: Display and Overflow

## 6.1 Learning objectives
After this lesson, you can:
- Explain block, inline, and inline-block.
- Hide elements correctly.
- Control overflow.

## 6.2 Key terms

| Term | Meaning |
|------|---------|
| Block box | Starts on a new line and fills the width. |
| Inline box | Stays in a line of text. |
| Overflow | Content that does not fit in its box. |

## 6.3 Display

| Value | New line | Accepts width and height |
|-------|----------|--------------------------|
| `block` | Yes | Yes |
| `inline` | No | No (except images and form controls) |
| `inline-block` | No | Yes |
| `none` | Not shown | No box |

| Method | Keeps space | Screen reader reads it |
|--------|-------------|------------------------|
| `display: none` | No | No |
| `visibility: hidden` | Yes | No |
| `opacity: 0` | Yes | Yes |

An element with `opacity: 0` can still get clicks and focus.

## 6.4 Overflow

```css
.log {
    max-height: 12rem;
    overflow: auto;              /* Scrollbar only when necessary */
}

.title {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;     /* Shows ... */
}
```

## 6.5 Try It: Break a box
1. Put a very long word in a narrow box.
2. Add `overflow-wrap: anywhere;`. The word now breaks.

## 6.6 Advanced Note: The gap below images
An image is inline, so it sits on the text baseline. This can leave a small gap below it. `display: block;` removes the gap.

## 6.7 Exercises
1. Make navigation links with `inline-block` and padding.
2. Make a code block that scrolls sideways.

## 6.8 Check your understanding
- Why does `width` not change a `span`?
- Which hiding method keeps the space?

---

# Lesson 7: Module Project - Profile Card

## 7.1 Project goal
Build a profile card that fits a phone and a desktop.

## 7.2 Requirements

### Level 1: Beginner (required)
- A photo, a name, a short text, and a link.
- Padding, border, and rounded corners.
- A round photo.
- The card is centered.

### Level 2: Intermediate (recommended)
- Sizes in `rem`, with `max-width`.
- A clear focus style on the link.
- No horizontal scroll at 320px width.

### Level 3: Advanced (optional)
- A fluid name size with `clamp()`.
- Three cards that wrap with `inline-block`.

## 7.3 Project folder
```
03-box-model-and-units/project/
├── index.html
├── style.css
└── assets/
```

## 7.4 Steps
1. Write the HTML with an `<article>`.
2. Add the `border-box` rule.
3. Size the card.
4. Add spacing.
5. Style the photo and the link.
6. Test at 320px. Validate and commit.

## 7.5 Starter template

```css
*, *::before, *::after { box-sizing: border-box; }

.card {
    max-width: 20rem;
    margin: 2rem auto;
    padding: 1.5rem;
    border: 1px solid #cbd5e1;
    border-radius: 1rem;
    text-align: center;
}

.card img {
    width: 8rem;
    height: 8rem;
    border-radius: 50%;
    object-fit: cover;
}
```

## 7.6 Self-check list
- [ ] No fixed height on the card.
- [ ] The photo is not stretched.
- [ ] The photo has `alt` text.
- [ ] You own the photo, or its license lets you use it.

## 7.7 Publish
Commit, push, and check the card on your phone.

## 7.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Works from 320px to desktop |
| 2 | Correct units and spacing |
| 2 | Valid code and a clear commit |

---

# Module 03 Review

## Final quiz

1. Name the 4 layers from the inside.
2. What is the default `box-sizing`?
3. In `margin: 5px 10px`, what is the top margin?
4. Vertical margins of 20px and 30px collapse to what?
5. Which unit follows the root font size?
6. Does an outline take space?
7. Does `width` apply to a normal `span`?
8. Which value shows a scrollbar only when necessary?
9. What are the 3 values of `clamp()`?
10. Which hiding method removes the box fully?

**Answers**

1. Content, padding, border, margin.
2. `content-box`.
3. 5px.
4. 30px.
5. `rem`.
6. No.
7. No.
8. `overflow: auto`.
9. Minimum, preferred, maximum.
10. `display: none`.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Box wider than its parent | Use `border-box` and `max-width: 100%`. |
| Fixed height for text | Use `min-height`. |
| No border style | Write width, style, and color. |
| `calc(100%-2rem)` | Write `calc(100% - 2rem)`. |
| Surprise gap above a parent | Check for margin collapse. |

## Glossary

| Term | Definition |
|------|------------|
| Box model | Content, padding, border, and margin. |
| Margin collapse | Vertical margins that combine. |
| Overflow | Content larger than its box. |
| Relative unit | A unit based on a different value. |
| Viewport | The visible page area. |

## Module 03 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 03: Box Model and Units
- [ ] Lesson 1: The box model
- [ ] Lesson 2: Size and box-sizing
- [ ] Lesson 3: Padding and margin
- [ ] Lesson 4: Borders and outlines
- [ ] Lesson 5: Units
- [ ] Lesson 6: Display and overflow
- [ ] Lesson 7: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 03

```css
box-sizing: border-box;
margin: top right bottom left;
padding-inline: 1rem;   margin-inline: auto;
border: 1px solid #ccc; border-radius: 8px;
width: min(65ch, 100% - 2rem);
font-size: clamp(1rem, 2.5vw, 2rem);
display: block | inline | inline-block | none;
overflow: auto;
```

## Next module
**Module 04: Typography** is planned. Until then, see the [track plan](README.md).
