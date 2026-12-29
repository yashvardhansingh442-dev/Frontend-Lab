# Module 06: Display and Positioning

```mermaid
flowchart LR
  A[1 Normal flow] --> B[2 Relative and absolute] --> C[3 Fixed and sticky] --> D[4 Stacking] --> E[5 Floats] --> F[6 Project]
```

[All modules](README.md) | [Previous](Module%2005%20-%20Colors-Backgrounds-Effects.md) | [Next](Module%2007%20-%20Flexbox.md)

**Lessons**

- [Lesson 1: Normal Flow](#lesson-1-normal-flow)
- [Lesson 2: Relative and Absolute](#lesson-2-relative-and-absolute)
- [Lesson 3: Fixed and Sticky](#lesson-3-fixed-and-sticky)
- [Lesson 4: Stacking and z-index](#lesson-4-stacking-and-z-index)
- [Lesson 5: Floats](#lesson-5-floats)
- [Lesson 6: Module Project - Page with a Sticky Header](#lesson-6-module-project---page-with-a-sticky-header)

**Folder:** `06-display-and-positioning/`
**Level:** Intermediate
**Time:** 6 to 8 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Place an element where you want it, and know what happens to the elements near it.

### Prerequisites
- CSS Modules 01 to 05. You know `block`, `inline`, and `inline-block` from Module 03.

### What you learn
After this module, you can:
1. Explain normal flow.
2. Use all 5 values of `position`.
3. Find the containing block.
4. Control which element is on top.
5. Wrap text around an image.

### How to use this module
- Read each lesson in order.
- Open the [position practice page](../../experimentation/learning-codes/CSS/02_box_model_and_layout/position.html).
- Change one value at a time.
- Do the **Module Project** last.

### Folder structure for this module
```
06-display-and-positioning/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: Normal Flow

## 1.1 Learning objectives
After this lesson, you can:
- Predict where elements go with no positioning.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Normal flow | The default layout of a page. |
| Out of flow | An element that leaves no space in the flow. |

## 1.3 The rules
- Block boxes stack from top to bottom.
- Inline boxes go along a line, then wrap.
- The order on screen follows the order in HTML.

**Rule:** Use normal flow first. Use Flexbox or Grid (Modules 07 and 08) for rows and columns. Use positioning for small, special cases.

## 1.4 Try It: Change display
Give 3 `span` elements `display: block`. Then give 3 `div` elements `display: inline`.

## 1.5 Advanced Note: `display: contents`
The element makes no box, and its children act as children of its parent. Some browsers have had accessibility errors with it. Test before you use it.

## 1.6 Exercises
1. Draw the flow of a heading, two paragraphs, and two links.

## 1.7 Check your understanding
- What is normal flow?

---

# Lesson 2: Relative and Absolute

## 2.1 Learning objectives
After this lesson, you can:
- Move an element with `relative`.
- Place an element with `absolute`.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Offset | `top`, `right`, `bottom`, or `left`. |
| Containing block | The box that offsets and percent sizes use. |

## 2.3 The values

| Value | Keeps its space | Offsets start from |
|-------|-----------------|--------------------|
| `static` (default) | Yes | No effect |
| `relative` | Yes | Its normal place |
| `absolute` | No | The nearest positioned ancestor |

```html
<div class="card">
    <span class="badge">New</span>
    <h2>Course</h2>
</div>
```

```css
.card  { position: relative; padding: 2rem 1rem 1rem; }
.badge { position: absolute; top: 0.5rem; right: 0.5rem; }
```

If no ancestor is positioned, the badge uses the initial containing block of the page.

## 2.4 Fill and center

```css
.overlay { position: absolute; inset: 0; }   /* all 4 offsets are 0 */

.center {
    position: absolute;
    inset: 0;
    margin: auto;
    width: 10rem;
    height: 6rem;
}
```

## 2.5 Try It: Remove the parent
Delete `position: relative` from `.card`. Watch the badge move. Then restore it.

## 2.6 Advanced Note: Other containing blocks
A `transform`, `filter`, or `perspective` on an ancestor also makes it the containing block.

## 2.7 Exercises
1. Put a number badge on the corner of a button.
2. Put a caption on the lower edge of an image.

## 2.8 Check your understanding
- Which value keeps the space of the element?

---

# Lesson 3: Fixed and Sticky

## 3.1 Learning objectives
After this lesson, you can:
- Keep an element on the screen.
- Repair a sticky element that does not stick.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Scroll container | A box that can scroll. |
| Threshold | The offset where a sticky element starts to stick. |

## 3.3 Code

```css
.to-top {
    position: fixed;
    right: 1rem;
    bottom: 1rem;
}

.header {
    position: sticky;
    top: 0;               /* Necessary */
    background: white;
}
```

- `fixed` is out of flow. It uses the viewport.
- `sticky` keeps its space. It sticks only inside its parent.

## 3.4 Sticky does not work?
1. Is there a `top` or other offset?
2. Is the parent tall enough to scroll past?
3. Does an ancestor have `overflow: hidden`, `auto`, or `scroll`?

## 3.5 Try It: Section headings
Make 3 sections. Give each `h2` `position: sticky; top: 0;`. Scroll.

## 3.6 Advanced Note: Do not hide the target
A sticky header can cover a link target or a focused item. Add this:

```css
html { scroll-padding-top: 5rem; }   /* About the header height */
```

## 3.7 Exercises
1. Make a "back to top" link.
2. Break a sticky header with `overflow: hidden` on its parent. Explain the result.

## 3.8 Check your understanding
- What is the difference between `fixed` and `sticky`?

---

# Lesson 4: Stacking and z-index

## 4.1 Learning objectives
After this lesson, you can:
- Control the order of elements that overlap.
- Recognize a stacking context.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| `z-index` | The level of an element. A higher number is nearer to you. |
| Stacking context | A group that is stacked as one unit. |

## 4.3 Rules
- `z-index` works on positioned elements, and on flex and grid items.
- A child cannot leave the stacking context of its parent.

These make a stacking context, for example:
- A positioned element with a `z-index` that is not `auto`.
- `position: fixed` or `sticky`.
- `opacity` less than 1.
- `transform` or `filter`.
- `isolation: isolate`.

## 4.4 Try It: The trapped child

```css
.parent-a { position: relative; z-index: 1; }
.parent-b { position: relative; z-index: 2; }
.child-a  { position: relative; z-index: 9999; }
```

`.parent-a` and `.parent-b` are siblings. `.child-a` stays below `.parent-b`.

## 4.5 Advanced Note: A small scale
```css
:root { --z-header: 10; --z-dialog: 20; }
```
Do not use very large random numbers. For dialogs, use the `<dialog>` element with `showModal()`. It opens in the top layer, above all `z-index` values.

## 4.6 Exercises
1. Stack 3 squares in a chosen order.

## 4.7 Check your understanding
- Why can `z-index: 9999` still be below a different element?

---

# Lesson 5: Floats

## 5.1 Learning objectives
After this lesson, you can:
- Wrap text around an image.
- Contain a float.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Float | An element moved to one side, with text around it. |
| Clear | Move below the floats. |

## 5.3 Code

```css
.photo {
    float: left;
    margin: 0 1rem 0.5rem 0;
    max-width: 40%;
}

.article { display: flow-root; }   /* The parent contains the float */
.next    { clear: both; }
```

Use floats for text wrapping. Do not use them for page layout.

## 5.4 Try It: Wrap text
Float an image left, then right. Remove `flow-root` and add a border to the parent.

## 5.5 Advanced Note: Shapes
`shape-outside: circle();` makes text follow a curve around a floated element.

## 5.6 Exercises
1. Make a pull quote on the right side.

## 5.7 Check your understanding
- Which value of `display` contains floats?

---

# Lesson 6: Module Project - Page with a Sticky Header

## 6.1 Project goal
Build a long page with a header that stays, and cards with badges.

## 6.2 Requirements

### Level 1: Beginner (required)
- A sticky header with links to 3 sections.
- One card with an absolute badge.

### Level 2: Intermediate (recommended)
- A "back to top" link with `fixed`.
- Link targets that the header does not cover.

### Level 3: Advanced (optional)
- A floated image with wrapped text.
- A `z-index` scale in custom properties.

## 6.3 Project folder
```
06-display-and-positioning/project/
├── index.html
├── style.css
└── assets/
```

## 6.4 Steps
1. Write the HTML with `header`, `nav`, and `main`.
2. Style normal flow first.
3. Add the sticky header.
4. Add the badge and the fixed link.
5. Test with the keyboard and at 320px.
6. Validate and commit.

## 6.5 Starter template

```css
html { scroll-padding-top: 5rem; }

header {
    position: sticky;
    top: 0;
    z-index: 10;
    padding: 1rem;
    background: white;
}

.card  { position: relative; padding: 2.5rem 1rem 1rem; }
.badge { position: absolute; top: 0.75rem; right: 0.75rem; }

.to-top { position: fixed; right: 1rem; bottom: 1rem; }
```

## 6.6 Self-check list
- [ ] The header does not cover headings after a link click.
- [ ] The fixed link does not cover text on a phone.
- [ ] The HTML order makes sense with no CSS.

## 6.7 Publish
Commit, push, and scroll the page on your phone.

## 6.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Sticky and fixed elements work |
| 2 | Keyboard and phone tests pass |
| 2 | Valid code and a clear commit |

---

# Module 06 Review

## Final quiz

1. What is the default `position`?
2. Which value moves an element but keeps its space?
3. What does `absolute` use as its reference?
4. What does `inset: 0` set?
5. Which value uses the viewport?
6. What does `sticky` need to work?
7. Does `z-index` work on a normal static block?
8. Name one thing that makes a stacking context.
9. Which property moves an element below floats?
10. What should you use first for rows and columns?

**Answers**

1. `static`.
2. `relative`.
3. The nearest positioned ancestor, or else the initial containing block.
4. All 4 offsets to 0.
5. `fixed`.
6. An offset, such as `top`.
7. No.
8. For example: `opacity` less than 1.
9. `clear`.
10. Flexbox or Grid.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Badge at the top of the page | Add `position: relative` to the parent. |
| Sticky does nothing | Add `top` and check ancestor `overflow`. |
| Larger and larger `z-index` | Find the stacking context. |
| Page layout with `absolute` | Use Flexbox or Grid. |

## Glossary

| Term | Definition |
|------|------------|
| Containing block | The reference box. |
| Normal flow | The default layout. |
| Stacking context | A group stacked together. |
| Float | A box at one side with text around it. |

## Module 06 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 06: Display and Positioning
- [ ] Lesson 1: Normal flow
- [ ] Lesson 2: Relative and absolute
- [ ] Lesson 3: Fixed and sticky
- [ ] Lesson 4: Stacking and z-index
- [ ] Lesson 5: Floats
- [ ] Lesson 6: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 06

```css
position: static | relative | absolute | fixed | sticky;
top: 0;   inset: 0;
z-index: 10;   isolation: isolate;
float: left;   clear: both;   display: flow-root;
scroll-padding-top: 5rem;
```

## Next module
Go to **Module 07: Flexbox**.
