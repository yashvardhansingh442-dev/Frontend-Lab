# Module 07: Flexbox

```mermaid
flowchart LR
  A[1 Flex basics] --> B[2 Direction and wrap] --> C[3 Alignment] --> D[4 Flexible sizes] --> E[5 Patterns and problems] --> F[6 Project]
```

[All modules](README.md) | [Previous](Module%2006%20-%20Display-and-Positioning.md) | [Next](Module%2008%20-%20Grid.md)

**Lessons**

- [Lesson 1: Flex Containers and Items](#lesson-1-flex-containers-and-items)
- [Lesson 2: Axes, Direction, and Wrapping](#lesson-2-axes-direction-and-wrapping)
- [Lesson 3: Alignment](#lesson-3-alignment)
- [Lesson 4: Grow, Shrink, and Basis](#lesson-4-grow-shrink-and-basis)
- [Lesson 5: Common Patterns and Problems](#lesson-5-common-patterns-and-problems)
- [Lesson 6: Module Project - Navigation and Card Row](#lesson-6-module-project---navigation-and-card-row)

**Folder:** `07-flexbox/`
**Level:** Intermediate
**Time:** 8 to 10 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Arrange items in one direction, and control how they share the space.

### Prerequisites
- CSS Modules 01 to 06.
- You know `padding` and `margin` from Module 03. This module adds `gap`.

### What you learn
After this module, you can:
1. Make a flex container.
2. Name the main axis and the cross axis.
3. Align items on both axes.
4. Calculate the size of flexible items.
5. Build a navigation bar, a card row, and a sticky footer.
6. Repair common flex problems.

### How to use this module
- Read each lesson in order.
- Turn on the flex overlay in Developer Tools (the `flex` label in the **Elements** tab).
- Guess the layout before you reload.
- Do the **Module Project** last.

### Folder structure for this module
```
07-flexbox/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: Flex Containers and Items

## 1.1 Learning objectives
After this lesson, you can:
- Create a flex layout.
- Say which elements are flex items.
- Name the default behavior.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Flex container | The element with `display: flex`. |
| Flex item | A direct child of a flex container. |
| Gap | The space between items. |

## 1.3 One line of CSS

```html
<div class="row">
    <div>One</div>
    <div>Two</div>
    <div>Three is a longer item</div>
</div>
```

```css
.row {
    display: flex;
    gap: 1rem;
}
```

Before: three blocks, one below the other.
After: three boxes side by side.

```
+--------------------------------------------------+
| [One]  [Two]  [Three is a longer item]           |
+--------------------------------------------------+
```

## 1.4 Only direct children

```html
<ul class="menu">          <!-- container -->
    <li>                   <!-- item -->
        <a href="#">Home</a>   <!-- NOT an item -->
    </li>
</ul>
```

To arrange what is inside an item, make that item a flex container too.

## 1.5 The defaults

| Property | Default | Result |
|----------|---------|--------|
| `flex-direction` | `row` | Items go in a row. |
| `flex-wrap` | `nowrap` | Items stay on one line. |
| `align-items` | `normal` (acts as `stretch`) | Items have equal height. |
| `flex` | `0 1 auto` | Items do not grow. They can shrink. |

## 1.6 `display: flex` or `inline-flex`

`flex` makes a block-level container. `inline-flex` makes a container that sits in a line of text. The items behave the same.

## 1.7 Try It: Equal height for free
1. Make 3 items with different amounts of text.
2. Give them a border.
3. Add `display: flex` to the parent.
4. All 3 boxes now have the height of the tallest one.

## 1.8 Advanced Note: What changes for items
Inside a flex container, `float` has no effect on items. Margins of items do not collapse. Loose text becomes an anonymous item.

## 1.9 Exercises
1. Put 4 buttons in a row with `0.5rem` between them.
2. Make an icon and a text label sit side by side with `inline-flex`.

## 1.10 Check your understanding
- Is a grandchild a flex item?
- Why do items have equal height by default?

---

# Lesson 2: Axes, Direction, and Wrapping

## 2.1 Learning objectives
After this lesson, you can:
- Find the main axis and the cross axis.
- Change the direction.
- Let items wrap.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Main axis | The direction in which items are placed. |
| Cross axis | The direction at 90 degrees to the main axis. |
| Flex line | One row or column of items. |

## 2.3 The two axes

```
flex-direction: row              flex-direction: column

  main axis ----->                 cross axis ----->
  [A] [B] [C]                    |  [A]
  |                              |  [B]   main axis
  v cross axis                   v  [C]
```

**This is the most important idea in Flexbox.** `justify-content` works on the main axis. `align-items` works on the cross axis. When the direction changes, the axes change.

| Value | Main axis goes |
|-------|----------------|
| `row` | Along the text direction |
| `row-reverse` | Against the text direction |
| `column` | From top to bottom |
| `column-reverse` | From bottom to top |

The words "text direction" assume a page with horizontal text, such as English.

## 2.4 Wrapping

```css
.tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem 1rem;   /* row-gap column-gap */
}
```

Each line is a separate flex layout. Items on line 2 do not line up with items on line 1. If you need columns that line up, use Grid (Module 08).

## 2.5 Shorthand

```css
flex-flow: row wrap;   /* flex-direction + flex-wrap */
```

## 2.6 Try It: A tag list
1. Make 12 short items with a border.
2. Add `display: flex; flex-wrap: wrap; gap: 0.5rem;`.
3. Make the window narrow. Watch the lines.
4. Remove `flex-wrap`. See the items get squeezed or overflow.

## 2.7 Advanced Note: Visual order and real order
`row-reverse`, `column-reverse`, and `order` change only what you see. The keyboard and the screen reader follow the HTML order. Put the HTML in the logical order.

## 2.8 Exercises
1. Make a vertical menu.
2. Make tags that wrap, with a larger row gap than column gap.

## 2.9 Check your understanding
- With `column`, which property centers items left to right?
- Why is `order` risky?

---

# Lesson 3: Alignment

## 3.1 Learning objectives
After this lesson, you can:
- Place items on the main axis and the cross axis.
- Center an element.
- Push one item away from the others.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Free space | The space that remains after the items and gaps. |

## 3.3 Main axis: `justify-content`

```
flex-start      [A][B][C]..........
center          .....[A][B][C].....
flex-end        ..........[A][B][C]
space-between   [A].....[B].....[C]
space-around    ..[A]....[B]....[C]..
space-evenly    ...[A]...[B]...[C]...
```

`justify-content` moves the free space. If items grow to fill the line, there is no free space and you see no change.

## 3.4 Cross axis: `align-items`

| Value | Result |
|-------|--------|
| `stretch` | Fill the line (default behavior). |
| `flex-start` | At the start. |
| `center` | In the middle. |
| `flex-end` | At the end. |
| `baseline` | Text baselines line up. |

`align-self` sets the value for one item:

```css
.row .special { align-self: flex-end; }
```

## 3.5 Perfect centering

```css
.stage {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100dvh;
}
```

The container needs a height. Without free vertical space, you cannot see vertical centering.

## 3.6 Auto margins

An auto margin takes all the free space on its side.

```css
.nav { display: flex; gap: 1rem; }
.nav .login { margin-left: auto; }
```

```
[Logo] [Home] [Courses]                    [Log in]
```

## 3.7 `align-content`

`align-content` places the **lines** of a wrapped container. It has no effect with `nowrap`. It needs free space on the cross axis.

There is no `justify-items` or `justify-self` in Flexbox. Use auto margins.

## 3.8 Try It: Six values
Change `justify-content` through all 6 values in the **Styles** panel. Then change the direction to `column` and repeat.

## 3.9 Advanced Note: Safe alignment
When content is larger than the container, `center` can push a part out of reach. `align-items: safe center;` falls back to the start. Check browser support before you use it.

## 3.10 Exercises
1. Center a card in the middle of the screen.
2. Make a header with a logo at the start and links at the end.
3. Line up the baselines of a large price and a small "per month" label.

## 3.11 Check your understanding
- Which property aligns on the cross axis?
- What does `margin-left: auto` do in a row?

---

# Lesson 4: Grow, Shrink, and Basis

## 4.1 Learning objectives
After this lesson, you can:
- Use `flex-grow`, `flex-shrink`, and `flex-basis`.
- Calculate the final width of items.
- Use the `flex` shorthand.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| `flex-basis` | The start size on the main axis. |
| `flex-grow` | The share of extra space that an item gets. |
| `flex-shrink` | How much an item gives up when space is too small. |

## 4.3 Three steps

1. Each item starts at its basis.
2. The browser adds the basis values and the gaps.
3. If there is extra space, items grow. If there is not enough, items shrink.

## 4.4 Worked example: grow

Container: 600px. No gap. Three items, each with `flex-basis: 100px`. The `flex-grow` values are 1, 1, and 2.

```
Free space = 600 - 300 = 300px
Shares     = 1 + 1 + 2 = 4
One share  = 75px

A = 100 + 75  = 175px
B = 100 + 75  = 175px
C = 100 + 150 = 250px
```

`flex-grow: 2` does not mean "two times as wide". It means "two shares of the **extra** space".

## 4.5 Worked example: shrink

Container: 300px. Item A has a basis of 100px. Item B has a basis of 300px. Both have `flex-shrink: 1`.

```
Too much = 400 - 300 = 100px
Weights  = shrink x basis = 100 and 300
A gives  = 100 x 100/400 = 25px   -> 75px
B gives  = 100 x 300/400 = 75px   -> 225px
```

Larger items give up more. This assumes that the content of each item fits in the new size.

## 4.6 The shorthand

| Shorthand | Same as | Meaning |
|-----------|---------|---------|
| `flex: initial` | `0 1 auto` | Content size. Can shrink. |
| `flex: auto` | `1 1 auto` | Start at content size, then share. |
| `flex: none` | `0 0 auto` | Never grow or shrink. |
| `flex: 1` | `1 1 0%` | Share the space equally. |

Use the shorthand. It sets safe values for the parts that you leave out.

## 4.7 `flex: 1` and `flex: auto`

With `flex: 1`, items start from zero, so they usually get equal widths. With `flex: auto`, items start from their content, so a long item stays wider.

## 4.8 Try It: Holy row
1. Make a sidebar with `flex: 0 0 12rem;`.
2. Make the main area with `flex: 1;`.
3. Resize the window. Only the main area changes.

## 4.9 Advanced Note: `flex-basis` and `width`
On the main axis, a basis other than `auto` wins over `width`. `min-width` and `max-width` still limit the result.

## 4.10 Exercises
1. Container 500px. Two items, basis 100px, grow 1 and 3. Find the widths.
2. Make one item never shrink.

**Answer for 1:** free space = 300px. One share = 75px. Widths = 175px and 325px.

## 4.11 Check your understanding
- What are the three values of `flex: 1`?
- Which item shrinks more: a large one or a small one, if both have `flex-shrink: 1`?

---

# Lesson 5: Common Patterns and Problems

## 5.1 Learning objectives
After this lesson, you can:
- Build common layouts.
- Repair overflow in flex items.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Pattern | A solution that you can use again. |

## 5.3 Pattern: navigation bar

```css
.nav {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 1rem;
}
.nav .actions { margin-left: auto; }
```

## 5.4 Pattern: cards that wrap

```css
.cards { display: flex; flex-wrap: wrap; gap: 1rem; }
.cards > * { flex: 1 1 16rem; }
```

Each card wants 16rem. Cards grow to fill their line. A single card on the last line becomes wide. If that is not correct for your design, use Grid.

## 5.5 Pattern: footer at the bottom

```css
body {
    display: flex;
    flex-direction: column;
    min-height: 100dvh;
    margin: 0;
}
main { flex: 1; }
```

## 5.6 Pattern: media object

```css
.comment { display: flex; gap: 1rem; align-items: flex-start; }
.comment img  { flex: none; width: 3rem; height: 3rem; }
.comment .body { flex: 1; min-width: 0; }
```

## 5.7 The long-content problem

A flex item does not shrink below its content by default, because its minimum width is `auto`. A long URL or a code block can push the layout out.

```css
.body { min-width: 0; }              /* Let the item shrink */
.body { overflow-wrap: anywhere; }   /* Let long words break */
```

For a column layout, the same rule applies to `min-height: 0`.

## 5.8 Problem list

| Problem | Cause | Fix |
|---------|-------|-----|
| Image is stretched | `stretch` is the default | `align-self: flex-start` |
| `justify-content` does nothing | No free space | Check `flex-grow` |
| Vertical center does nothing | Container has no extra height | Add `min-height` |
| Page scrolls sideways | Item cannot shrink | `min-width: 0` or `flex-wrap: wrap` |
| Icons get small | Items shrink | `flex: none` |

## 5.9 Try It: Break it, then repair it
1. Build the media object.
2. Put a very long word in the text.
3. Remove `min-width: 0` and `overflow-wrap`. See the overflow.
4. Add them again.

## 5.10 Advanced Note: One dimension
Flexbox solves one direction at a time. It is best when the content decides the size. Grid is best when the layout decides the size.

## 5.11 Exercises
1. Build the footer pattern with a short and a long page.
2. Build a comment with an avatar that stays round.

## 5.12 Check your understanding
- Why can a flex item overflow?
- When do you choose Grid?

---

# Lesson 6: Module Project - Navigation and Card Row

## 6.1 Project goal
Build a course page with a navigation bar, a row of cards, and a footer at the bottom.

## 6.2 Requirements

### Level 1: Beginner (required)
- A navigation bar with a logo and 3 links.
- Three cards that wrap.
- All space between items uses `gap`.

### Level 2: Intermediate (recommended)
- Card buttons that line up at the bottom of each card.
- A footer that stays at the bottom of short pages.

### Level 3: Advanced (optional)
- A sidebar layout that wraps on a narrow screen without a media query.

## 6.3 Project folder
```
07-flexbox/project/
├── index.html
└── style.css
```

## 6.4 Steps
1. Write the HTML with `header`, `nav`, `main`, and `footer`.
2. Style the text and colors.
3. Build the navigation.
4. Build the cards.
5. Add the footer pattern.
6. Test at 320px. Validate and commit.

## 6.5 Starter template

```css
.cards { display: flex; flex-wrap: wrap; gap: 1rem; }

.card {
    flex: 1 1 16rem;
    display: flex;
    flex-direction: column;
    padding: 1rem;
    border: 1px solid #cbd5e1;
    border-radius: 0.75rem;
}

.card a { margin-top: auto; }   /* Pushes the button down */

/* Level 3 */
.layout  { display: flex; flex-wrap: wrap; gap: 1.5rem; }
.sidebar { flex: 1 1 14rem; }
.content { flex: 999 1 30rem; min-width: 0; }
```

## 6.6 Self-check list
- [ ] No sideways scroll at 320px.
- [ ] The keyboard order matches the visual order.
- [ ] Text that is 3 times longer does not break a card.

## 6.7 Publish
Commit, push, and check the page on your phone.

## 6.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Works on narrow and wide screens |
| 2 | Logical HTML order |
| 2 | Valid code and a clear commit |

---

# Module 07 Review

## Final quiz

1. Which elements are flex items?
2. What is the default `flex-direction`?
3. Which property aligns on the main axis?
4. With `column`, is the main axis vertical?
5. What does `flex-wrap: wrap` do?
6. What is the long form of `flex: 1`?
7. Basis 100px each, container 400px, two items with grow 1. What is each width?
8. What does `margin-left: auto` do?
9. Which declaration lets an item shrink below its content?
10. Does `order` change the keyboard order?

**Answers**

1. The direct children of the container.
2. `row`.
3. `justify-content`.
4. Yes.
5. It lets items move to new lines.
6. `1 1 0%`.
7. 200px.
8. It takes the free space on the left.
9. `min-width: 0` (in a row).
10. No.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `display: flex` on the item, not the parent | Put it on the container. |
| Using margins for equal space | Use `gap`. |
| Confusing the two axes | Check `flex-direction` first. |
| Fixed widths on all items | Use `flex-basis` and `grow`. |

## Glossary

| Term | Definition |
|------|------------|
| Cross axis | At 90 degrees to the main axis. |
| Flex container | The parent with `display: flex`. |
| Flex item | A direct child of the container. |
| Free space | Space that is not used. |
| Main axis | The direction of the items. |

## Module 07 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 07: Flexbox
- [ ] Lesson 1: Containers and items
- [ ] Lesson 2: Axes, direction, wrapping
- [ ] Lesson 3: Alignment
- [ ] Lesson 4: Grow, shrink, basis
- [ ] Lesson 5: Patterns and problems
- [ ] Lesson 6: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 07

```css
/* container */
display: flex;
flex-flow: row wrap;
justify-content: space-between;   /* main axis */
align-items: center;              /* cross axis */
align-content: flex-start;        /* lines */
gap: 1rem;

/* item */
flex: 1 1 16rem;                  /* grow shrink basis */
align-self: flex-end;
margin-left: auto;
min-width: 0;
```

## Next module
Go to **Module 08: Grid**. You control rows and columns together.
