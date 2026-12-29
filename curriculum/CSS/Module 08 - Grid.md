# Module 08: Grid

```mermaid
flowchart LR
  A[1 Grid basics] --> B[2 Tracks] --> C[3 Placing items] --> D[4 Named areas] --> E[5 Auto layout and alignment] --> F[6 Project]
```

[All modules](README.md) | [Previous](Module%2007%20-%20Flexbox.md) | [Next](Module%2009%20-%20Responsive-Design.md)

**Lessons**

- [Lesson 1: Grid Basics](#lesson-1-grid-basics)
- [Lesson 2: Track Sizes](#lesson-2-track-sizes)
- [Lesson 3: Placing Items](#lesson-3-placing-items)
- [Lesson 4: Named Areas](#lesson-4-named-areas)
- [Lesson 5: Automatic Layout and Alignment](#lesson-5-automatic-layout-and-alignment)
- [Lesson 6: Module Project - Dashboard Layout](#lesson-6-module-project---dashboard-layout)

**Folder:** `08-grid/`
**Level:** Intermediate
**Time:** 8 to 10 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Control rows and columns at the same time.

### Prerequisites
- CSS Modules 01 to 07.

### What you learn
After this module, you can:
1. Create a grid.
2. Size columns and rows with `fr`, `minmax()`, and `repeat()`.
3. Place items by line number and by name.
4. Make a grid that changes its number of columns.
5. Align items and tracks.
6. Choose between Grid and Flexbox.

### How to use this module
- Read each lesson in order.
- Turn on the grid overlay in Developer Tools (the `grid` label in the **Elements** tab).
- Show the line numbers in the **Layout** panel.
- Do the **Module Project** last.

### Folder structure for this module
```
08-grid/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: Grid Basics

## 1.1 Learning objectives
After this lesson, you can:
- Create columns and rows.
- Name the parts of a grid.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Grid container | The element with `display: grid`. |
| Grid item | A direct child of the container. |
| Track | A column or a row. |
| Line | The border between tracks. Lines have numbers. |
| Cell | One row and one column together. |
| Area | A rectangle of one or more cells. |

## 1.3 Your first grid

```html
<div class="grid">
    <div>1</div><div>2</div><div>3</div>
    <div>4</div><div>5</div><div>6</div>
</div>
```

```css
.grid {
    display: grid;
    grid-template-columns: 200px 200px 200px;
    gap: 1rem;
}
```

```
line 1     line 2     line 3     line 4
  |   [1]    |   [2]    |   [3]    |
  |   [4]    |   [5]    |   [6]    |
```

Three columns have 4 lines. You define the columns. The browser makes the rows that it needs.

## 1.4 Grid or Flexbox

| Question | Use |
|----------|-----|
| One row or one column? | Flexbox |
| Rows and columns that line up? | Grid |
| Content decides the size? | Flexbox |
| Layout decides the size? | Grid |

You can use both. A page can be a grid, and a menu in that page can be flex.

## 1.5 Try It: Add items
1. Build the grid above.
2. Add a seventh item. Where does it go?
3. Add a fourth column. Watch the items move.

## 1.6 Advanced Note: Source order
Grid can show items in any place. The keyboard still follows the HTML. Keep the HTML in a logical order.

## 1.7 Exercises
1. Make a 2-column grid of 6 items.
2. Count the lines in a grid with 5 columns.

**Answer for 2:** 6 column lines.

## 1.8 Check your understanding
- How many lines do 3 columns have?
- Which elements are grid items?

---

# Lesson 2: Track Sizes

## 2.1 Learning objectives
After this lesson, you can:
- Use `fr`, `auto`, `repeat()`, and `minmax()`.
- Calculate the width of `fr` columns.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| `fr` | A fraction of the free space. |
| `auto` | A size that depends on the content and the space. |

## 2.3 The `fr` unit

```css
grid-template-columns: 100px 1fr 2fr;
gap: 20px;
```

Container: 440px.

```
Fixed column = 100px
Gaps         = 2 x 20 = 40px
Free space   = 440 - 100 - 40 = 300px
1fr          = 100px
2fr          = 200px
```

The browser takes the fixed sizes and the gaps away first. Then it shares the rest. This assumes that the content fits.

## 2.4 `repeat()`

```css
grid-template-columns: repeat(4, 1fr);            /* 4 equal columns */
grid-template-columns: repeat(3, 1fr 2fr);        /* 6 columns */
grid-template-columns: 16rem repeat(2, 1fr);      /* mix */
```

## 2.5 `minmax()`

```css
grid-template-columns: minmax(12rem, 1fr) 3fr;
```

The first column is never smaller than 12rem.

## 2.6 Content sizes

| Value | Width |
|-------|-------|
| `min-content` | As narrow as possible, such as the longest word |
| `max-content` | No line breaks |
| `fit-content(20rem)` | Follows the content, up to about 20rem |

## 2.7 Rows

```css
grid-template-rows: auto 1fr auto;   /* header, main, footer */
grid-auto-rows: minmax(8rem, auto);  /* all rows that the browser adds */
```

## 2.8 The wide-content problem

`1fr` means `minmax(auto, 1fr)`. A large image or a long line can make one column wider than the others.

```css
grid-template-columns: repeat(3, minmax(0, 1fr));
```

The columns are now equal. Make sure that the content can wrap or scroll.

## 2.9 Try It: Break equal columns
1. Make `repeat(3, 1fr)`.
2. Put a very long word in item 2.
3. See the column grow.
4. Use `minmax(0, 1fr)` and `overflow-wrap: anywhere`.

## 2.10 Advanced Note: Percent and `gap`
`repeat(3, 33.33%)` plus `gap` is wider than the container. Use `fr`. It includes the gaps.

## 2.11 Exercises
1. Make a column of 15rem and a column that takes the rest.
2. Container 640px, columns `1fr 3fr`, gap 40px. Find the widths.

**Answer for 2:** 150px and 450px.

## 2.12 Check your understanding
- What does `fr` share?
- Why use `minmax(0, 1fr)`?

---

# Lesson 3: Placing Items

## 3.1 Learning objectives
After this lesson, you can:
- Place an item with line numbers.
- Make an item cover several tracks.
- Put items on top of each other.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Span | The number of tracks that an item covers. |
| Explicit grid | The tracks that you define. |

## 3.3 Line numbers

```css
.hero {
    grid-column: 1 / 4;   /* from line 1 to line 4 */
    grid-row: 1 / 3;
}
```

| Code | Meaning |
|------|---------|
| `grid-column: 1 / 3` | Columns 1 and 2 |
| `grid-column: 2 / span 2` | Start at line 2, cover 2 columns |
| `grid-column: span 2` | Cover 2 columns, position is automatic |
| `grid-column: 1 / -1` | All explicit columns |

Negative numbers count from the end. `-1` is the last line of the explicit grid.

## 3.4 A 12-column grid

```css
.page    { display: grid; grid-template-columns: repeat(12, minmax(0, 1fr)); gap: 1rem; }
.header  { grid-column: 1 / -1; }
.main    { grid-column: 1 / 9; }    /* 8 columns */
.sidebar { grid-column: 9 / -1; }   /* 4 columns */
```

## 3.5 Overlap

Two items can use the same cell. No `position: absolute` is necessary.

```css
.photo-card { display: grid; }
.photo-card > * { grid-area: 1 / 1; }
.photo-card figcaption {
    align-self: end;
    padding: 0.5rem 1rem;
    color: white;
    background: rgb(0 0 0 / 60%);
}
```

The later item in HTML is on top. `z-index` also works.

## 3.6 Try It: Bento layout
1. Make 4 equal columns and 6 items.
2. Give item 1 `grid-column: span 2; grid-row: span 2;`.
3. Watch how the other items fill the space.

## 3.7 Advanced Note: Named lines

```css
grid-template-columns: [full-start] 1rem [content-start] 1fr [content-end] 1rem [full-end];
.text  { grid-column: content; }
.image { grid-column: full; }
```

Lines named `x-start` and `x-end` make an area name `x`.

## 3.8 Exercises
1. Make a header that covers all columns.
2. Put a label on the corner of an image with one grid cell.

## 3.9 Check your understanding
- What does `1 / -1` mean?
- How do you overlap two items?

---

# Lesson 4: Named Areas

## 4.1 Learning objectives
After this lesson, you can:
- Draw a layout with `grid-template-areas`.
- Change the layout with one property.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Template area | A name for a rectangle of cells. |

## 4.3 Draw the page

```css
.layout {
    display: grid;
    grid-template-columns: 15rem 1fr;
    grid-template-rows: auto 1fr auto;
    grid-template-areas:
        "header header"
        "nav    main"
        "footer footer";
    min-height: 100dvh;
}

header { grid-area: header; }
nav    { grid-area: nav; }
main   { grid-area: main; }
footer { grid-area: footer; }
```

```
+------------------------------+
|            header            |
+---------+--------------------+
|   nav   |        main        |
+---------+--------------------+
|            footer            |
+------------------------------+
```

## 4.4 Rules
- Each string is one row.
- Each string has the same number of cells.
- An area must be a rectangle. An L shape is not valid.
- A dot `.` is an empty cell.

One error makes the whole declaration invalid.

## 4.5 Change the layout

```css
@media (width < 40rem) {
    .layout {
        grid-template-columns: 1fr;
        grid-template-rows: auto auto 1fr auto;
        grid-template-areas:
            "header"
            "nav"
            "main"
            "footer";
    }
}
```

You learn media queries in Module 09.

## 4.6 Try It: Move the sidebar
Change the strings so that the sidebar is on the right. Do not change the HTML.

## 4.7 Advanced Note: The `grid-template` shorthand

```css
grid-template:
    "header header" auto
    "nav    main"   1fr
    "footer footer" auto
    / 15rem 1fr;
```

## 4.8 Exercises
1. Draw a layout with a sidebar on both sides.
2. Leave one cell empty with `.`.

## 4.9 Check your understanding
- What happens if one row has fewer cells?

---

# Lesson 5: Automatic Layout and Alignment

## 5.1 Learning objectives
After this lesson, you can:
- Make a responsive grid with no media query.
- Control implicit tracks.
- Align items and tracks.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Implicit grid | Tracks that the browser adds. |
| `auto-fit` | Make as many columns as fit, then collapse the empty ones. |
| `auto-fill` | Make as many columns as fit, and keep the empty ones. |

## 5.3 The responsive card grid

```css
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
    gap: 1rem;
}
```

Read it from the inside:
1. `min(16rem, 100%)`: at least 16rem, but never wider than the container.
2. `minmax(..., 1fr)`: each column can grow.
3. `auto-fit`: the browser counts the columns.

## 5.4 `auto-fit` and `auto-fill`

Container: 1000px. Minimum column: 200px. No gap. Two items.

```
auto-fill:  [ 1 ][ 2 ][   ][   ][   ]   5 columns of 200px
auto-fit:   [     1      ][     2     ]   2 columns of 500px
```

The difference shows only when the items do not fill one row.

## 5.5 Implicit tracks

```css
grid-auto-rows: 10rem;
grid-auto-flow: row;    /* default */
grid-auto-flow: dense;  /* fills holes */
```

`dense` can change the visual order. Do not use it for content with a reading order.

## 5.6 Alignment

| Property | Moves | Direction |
|----------|-------|-----------|
| `justify-items` | Items in their cells | Inline (left to right in English) |
| `align-items` | Items in their cells | Block (top to bottom) |
| `justify-content` | All columns in the container | Inline |
| `align-content` | All rows in the container | Block |
| `place-self` | One item | Both |

```css
.center { display: grid; place-items: center; min-height: 100dvh; }
```

`justify-content` and `align-content` have an effect only when the tracks are smaller than the container.

## 5.7 Subgrid

A card can use the rows of its parent, so titles and buttons line up across cards.

```css
.card {
    display: grid;
    grid-row: span 3;
    grid-template-rows: subgrid;
}
```

## 5.8 Try It: fit and fill
Use the card grid with 2 cards on a wide screen. Change `auto-fit` to `auto-fill`.

## 5.9 Advanced Note: Full-bleed layout

```css
.article {
    display: grid;
    grid-template-columns: 1fr min(65ch, 100% - 2rem) 1fr;
}
.article > *        { grid-column: 2; }
.article > .banner  { grid-column: 1 / -1; }
```

## 5.10 Exercises
1. Build a photo gallery with `auto-fill`.
2. Make 3 cards with `subgrid` and titles of different length.

## 5.11 Check your understanding
- What is the difference between `auto-fit` and `auto-fill`?
- What is an implicit track?

---

# Lesson 6: Module Project - Dashboard Layout

## 6.1 Project goal
Build a dashboard with a header, a side menu, and a grid of panels.

## 6.2 Requirements

### Level 1: Beginner (required)
- A page layout with named areas.
- Six panels in a grid with `gap`.

### Level 2: Intermediate (recommended)
- The panel columns change with the width, with `auto-fit`.
- One wide panel with `span 2` on large screens.

### Level 3: Advanced (optional)
- Panel titles that line up with `subgrid`.

## 6.3 Project folder
```
08-grid/project/
├── index.html
└── style.css
```

## 6.4 Steps
1. Write the HTML with landmarks.
2. Make the page areas.
3. Make the panel grid.
4. Add the narrow layout.
5. Test with long text.
6. Validate and commit.

## 6.5 Starter template

```css
body {
    display: grid;
    grid-template-columns: 14rem minmax(0, 1fr);
    grid-template-rows: auto 1fr;
    grid-template-areas:
        "header header"
        "menu   main";
    min-height: 100dvh;
    margin: 0;
}

header { grid-area: header; }
nav    { grid-area: menu; }
main   {
    grid-area: main;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
    align-content: start;
    gap: 1rem;
    padding: 1rem;
}

@media (width >= 60rem) {
    .wide { grid-column: span 2; }
}

@media (width < 40rem) {
    body {
        grid-template-columns: minmax(0, 1fr);
        grid-template-rows: auto auto 1fr;
        grid-template-areas: "header" "menu" "main";
    }
}
```

## 6.6 Self-check list
- [ ] No sideways scroll at 320px.
- [ ] A long title does not break a panel.
- [ ] The HTML order is logical.

## 6.7 Publish
Commit, push, and check the page on GitHub Pages.

## 6.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Layout adapts to the width |
| 2 | Logical HTML |
| 2 | Valid code and a clear commit |

---

# Module 08 Review

## Final quiz

1. Which property makes columns?
2. How many lines do 4 columns have?
3. What does `1fr` share?
4. What does `repeat(3, 1fr)` make?
5. What does `grid-column: 2 / span 2` cover?
6. What does `-1` mean as a line number?
7. Can a template area have an L shape?
8. Which keyword collapses empty columns?
9. Which property sets the size of rows that the browser adds?
10. Which shorthand centers items on both axes?

**Answers**

1. `grid-template-columns`.
2. 5.
3. The free space.
4. Three equal columns, if the content fits.
5. Two columns, from line 2 to line 4.
6. The last line of the explicit grid.
7. No.
8. `auto-fit`.
9. `grid-auto-rows`.
10. `place-items: center`.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Confusing lines and columns | 3 columns have 4 lines. |
| `%` columns with `gap` | Use `fr`. |
| Unequal `1fr` columns | Use `minmax(0, 1fr)`. |
| Area strings of different length | Make all rows equal. |

## Glossary

| Term | Definition |
|------|------------|
| Area | A rectangle of cells. |
| Explicit grid | Tracks that you define. |
| Implicit grid | Tracks that the browser adds. |
| Line | A numbered border between tracks. |
| Track | A row or a column. |

## Module 08 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 08: Grid
- [ ] Lesson 1: Grid basics
- [ ] Lesson 2: Track sizes
- [ ] Lesson 3: Placing items
- [ ] Lesson 4: Named areas
- [ ] Lesson 5: Automatic layout and alignment
- [ ] Lesson 6: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 08

```css
display: grid;
grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
grid-template-areas: "header" "main";
grid-auto-rows: minmax(8rem, auto);
gap: 1rem;
place-items: center;

grid-column: 1 / -1;
grid-row: span 2;
grid-area: main;
```

## Next module
Go to **Module 09: Responsive Design**.
