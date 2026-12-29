# Module 09: Responsive Design

```mermaid
flowchart LR
  A[1 Foundations] --> B[2 Media queries] --> C[3 Container queries] --> D[4 Images and media] --> E[5 Preferences and testing] --> F[6 Project]
```

[All modules](README.md) | [Previous](Module%2008%20-%20Grid.md)

**Lessons**

- [Lesson 1: Responsive Foundations](#lesson-1-responsive-foundations)
- [Lesson 2: Media Queries](#lesson-2-media-queries)
- [Lesson 3: Container Queries](#lesson-3-container-queries)
- [Lesson 4: Responsive Images and Media](#lesson-4-responsive-images-and-media)
- [Lesson 5: User Preferences and Testing](#lesson-5-user-preferences-and-testing)
- [Lesson 6: Module Project - Responsive Landing Page](#lesson-6-module-project---responsive-landing-page)

**Folder:** `09-responsive-design/`
**Level:** Intermediate
**Time:** 8 to 10 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Make one page that works well on phones, tablets, and desktops, and for different users.

### Prerequisites
- CSS Modules 01 to 08.

### What you learn
After this module, you can:
1. Build layouts that are flexible before you add breakpoints.
2. Write media queries with a mobile-first order.
3. Style a component from the width of its container.
4. Send images of the correct size.
5. Respect user preferences.
6. Test a responsive page.

### How to use this module
- Read each lesson in order.
- Use the device toolbar in Developer Tools (`Ctrl + Shift + M` or `Cmd + Shift + M`).
- Also test on a real phone.
- Do the **Module Project** last.

### Folder structure for this module
```
09-responsive-design/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: Responsive Foundations

## 1.1 Learning objectives
After this lesson, you can:
- Explain the viewport meta element.
- Build a fluid layout.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Responsive design | One page that adapts to its conditions. |
| Fluid | Sizes that change smoothly. |
| Breakpoint | A width where the layout changes. |

## 1.3 The viewport meta element

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Without it, a phone usually draws the page as a wide desktop page and makes it small. Do not add `user-scalable=no`. Users must be able to zoom.

## 1.4 Flexible first

Many layouts need no breakpoint:

```css
img, video { max-width: 100%; height: auto; }

.page  { width: min(70rem, 100% - 2rem); margin-inline: auto; }
h1     { font-size: clamp(2rem, 1.25rem + 3vw, 3.5rem); }
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
    gap: clamp(1rem, 3vw, 2rem);
}
```

## 1.5 Common causes of sideways scroll

| Cause | Fix |
|-------|-----|
| Fixed `width: 900px` | `max-width` |
| Large image | `max-width: 100%` |
| Long word or URL | `overflow-wrap: anywhere` |
| `100vw` next to a scrollbar | Use `100%` |
| Wide table | Put it in a box with `overflow-x: auto` |

## 1.6 Try It: Find the wide element
1. Open a page at 320px.
2. If it scrolls sideways, run this in the **Console**:

```js
document.querySelectorAll("*").forEach(el => {
    if (el.getBoundingClientRect().right > document.documentElement.clientWidth) {
        console.log(el);
    }
});
```

## 1.7 Advanced Note: Reflow
WCAG asks that most content works at a width of 320 CSS pixels with no scroll in two directions. A 1280px window at 400% zoom has this width.

## 1.8 Exercises
1. Change a fixed-width page into a fluid page.
2. Make a wide table scroll inside its box.

## 1.9 Check your understanding
- What does `width=device-width` do?
- Why is `max-width` safer than `width`?

---

# Lesson 2: Media Queries

## 2.1 Learning objectives
After this lesson, you can:
- Write a media query.
- Work mobile-first.
- Choose breakpoints from the content.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Media query | A condition for a group of rules. |
| Mobile-first | Base styles are for narrow screens. Queries add wider layouts. |

## 2.3 Syntax

```css
@media (min-width: 48em) { }      /* 48em and wider */
@media (width >= 48em) { }        /* same, newer range form */
@media (30em <= width < 60em) { } /* between */
```

In a media query, `em` uses the browser's default font size, usually 16px. So `48em` is usually 768px. The `font-size` on `html` does not change it.

## 2.4 Mobile-first

```css
/* Base: one column, all screens */
.layout { display: grid; gap: 1rem; }

/* Wider: two columns */
@media (width >= 48em) {
    .layout { grid-template-columns: 2fr 1fr; }
}
```

Benefits:
- The base CSS is simple.
- Each query adds only what changes.

Put queries **after** the base rules. A media query adds no specificity, so the order decides.

## 2.5 Where to break

Do not choose breakpoints from device names. Make the window wider and narrower. When the design looks bad, add a breakpoint there.

| A common starting point | About |
|-------------------------|-------|
| `40em` | 640px |
| `64em` | 1024px |

## 2.6 Other features

```css
@media (orientation: landscape) { }
@media (hover: hover) { .card:hover { translate: 0 -4px; } }
@media (pointer: coarse) { button { min-height: 2.75rem; } }
@media print { nav { display: none; } }
```

`pointer: coarse` usually means touch. Never hide important content behind hover only.

## 2.7 Try It: Two breakpoints
1. Start with one column.
2. Add two columns at `40em`.
3. Add three columns at `64em`.
4. Drag the window edge and watch.

## 2.8 Advanced Note: Custom properties and queries
You cannot use `var()` inside a media query condition. You can change a custom property inside the query:

```css
:root { --space: 1rem; }
@media (width >= 48em) { :root { --space: 2rem; } }
```

## 2.9 Exercises
1. Make a menu that is vertical on phones and horizontal on wide screens.
2. Write a print style for an article.

## 2.10 Check your understanding
- What is mobile-first?
- Why does the order of queries matter?

---

# Lesson 3: Container Queries

## 3.1 Learning objectives
After this lesson, you can:
- Make a query container.
- Style a component from the space that it has.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Container query | A condition on the size of an ancestor. |
| Query container | An element that other elements can query. |

## 3.3 The problem

A card can be wide in the main column and narrow in a sidebar, on the **same** screen. A media query sees only the screen.

## 3.4 The solution

```html
<div class="card-slot">
    <article class="card">
        <img src="assets/course.jpg" alt="">
        <div><h2>Course</h2><p>Learn layout.</p></div>
    </article>
</div>
```

```css
.card-slot { container: card / inline-size; }   /* name / type */

.card { display: grid; gap: 1rem; }

@container card (width >= 30rem) {
    .card { grid-template-columns: 12rem 1fr; }
}
```

An element cannot query itself. That is why the card has a wrapper.

`course.jpg` is an example name.

## 3.5 Container units

| Unit | Meaning |
|------|---------|
| `cqi` | 1% of the container's inline size |

```css
.card h2 { font-size: clamp(1.25rem, 5cqi, 2rem); }
```

## 3.6 Media or container

| Use | For |
|-----|-----|
| Media query | Page layout, user preferences, print |
| Container query | Parts that you use in several places |

## 3.7 Try It: One card, two places
Put the same card in a wide column and in a narrow sidebar. See two layouts at the same time.

## 3.8 Advanced Note: Size containment
A container with `inline-size` cannot take its width from its children. If it becomes very narrow, give it a width from the layout, such as a grid column.

## 3.9 Exercises
1. Make a product card that changes at `24rem`.
2. Add a `cqi` heading size.

## 3.10 Check your understanding
- Why can a container query be better than a media query for a card?

---

# Lesson 4: Responsive Images and Media

## 4.1 Learning objectives
After this lesson, you can:
- Use `srcset`, `sizes`, and `<picture>`.
- Stop layout shift.
- Make embedded video fluid.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Art direction | A different crop for a different layout. |
| Layout shift | Content moves while the page loads. |

## 4.3 Sizes of one image

```html
<img
    src="assets/hill-800.jpg"
    srcset="assets/hill-400.jpg 400w,
            assets/hill-800.jpg 800w,
            assets/hill-1600.jpg 1600w"
    sizes="(min-width: 48em) 50vw, 100vw"
    width="800" height="500"
    alt="A green hill under a cloudy sky">
```

- `srcset` lists the files and their real widths.
- `sizes` tells the browser how wide the image is on the page.
- The browser chooses the file.

The file names are examples.

## 4.4 A different crop

```html
<picture>
    <source media="(min-width: 48em)" srcset="assets/team-wide.jpg">
    <img src="assets/team-square.jpg" alt="Our team at a table">
</picture>
```

## 4.5 Stop layout shift

Write `width` and `height` on images. The browser then knows the shape before the file arrives.

```css
img { max-width: 100%; height: auto; }

.video { width: 100%; aspect-ratio: 16 / 9; }
.thumb { width: 100%; aspect-ratio: 1; object-fit: cover; }
```

## 4.6 Lazy loading

```html
<img src="assets/far-down.jpg" width="800" height="500" loading="lazy" alt="...">
```

Do not use `lazy` on the main image at the top of the page.

## 4.7 Try It: Watch the choice
1. Open the **Network** tab and filter by images.
2. Turn off the cache.
3. Load the page at 375px, then at 1440px.
4. Compare the file that the browser got. Screen density also affects the choice.

## 4.8 Advanced Note: Modern formats

```html
<picture>
    <source type="image/avif" srcset="assets/photo.avif">
    <source type="image/webp" srcset="assets/photo.webp">
    <img src="assets/photo.jpg" alt="..." width="800" height="500">
</picture>
```

## 4.9 Exercises
1. Make 3 sizes of your own photo. Add `srcset`.
2. Make an embedded video that keeps a 16:9 shape.

## 4.10 Check your understanding
- When do you use `<picture>`?
- Why write `width` and `height`?

---

# Lesson 5: User Preferences and Testing

## 5.1 Learning objectives
After this lesson, you can:
- Respect motion and color preferences.
- Make touch targets large enough.
- Test a page with a plan.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Preference query | A media query for a user setting. |
| Touch target | The area that a finger can press. |

## 5.3 Preferences

```css
@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
    }
}

:root { color-scheme: light dark; --bg: #fff; --fg: #111; }

@media (prefers-color-scheme: dark) {
    :root { --bg: #111827; --fg: #e5e7eb; }
}

body { background: var(--bg); color: var(--fg); }
```

This is one of the few good uses of `!important`.

## 5.4 Touch targets

WCAG 2.2 level AA asks for targets of at least 24 by 24 CSS pixels, or enough space around them. A size near 44 by 44 is more comfortable.

```css
nav a { display: inline-block; padding: 0.75rem 1rem; }
```

## 5.5 Test plan

| Test | What to check |
|------|---------------|
| 320px width | No sideways scroll |
| Widths between breakpoints | No broken layout |
| 200% zoom | All text and controls work |
| Keyboard only | Order and visible focus |
| Dark theme | Contrast |
| Reduced motion | No large movement |
| Real phone | Touch, speed, landscape |

## 5.6 Try It: Emulate preferences
1. Open the command menu in Developer Tools (`Ctrl + Shift + P` or `Cmd + Shift + P`).
2. Type `Rendering` and open the panel.
3. Emulate `prefers-color-scheme` and `prefers-reduced-motion`.

## 5.7 Advanced Note: Safe areas
Some phones have rounded corners and system bars. If you use `viewport-fit=cover`, add space with `env()`:

```css
footer { padding-bottom: max(1rem, env(safe-area-inset-bottom)); }
```

## 5.8 Exercises
1. Do the full test plan on your Module 07 project. Write 3 problems and repair them.

## 5.9 Check your understanding
- What does `prefers-reduced-motion` tell you?
- What is the AA minimum target size?

---

# Lesson 6: Module Project - Responsive Landing Page

## 6.1 Project goal
Build a landing page that works from 320px to a wide desktop.

## 6.2 Requirements

### Level 1: Beginner (required)
- A header, a hero, 3 feature cards, and a footer.
- Mobile-first CSS with at least one media query.
- Fluid images. No sideways scroll.

### Level 2: Intermediate (recommended)
- Fluid type with `clamp()`.
- One image with `srcset`.
- A dark theme.

### Level 3: Advanced (optional)
- One component with a container query.
- A reduced-motion rule.

## 6.3 Project folder
```
09-responsive-design/project/
├── index.html
├── style.css
└── assets/
```

## 6.4 Steps
1. Plan the narrow layout first, on paper.
2. Write the HTML.
3. Style the narrow layout.
4. Make the window wider. Add queries where the design needs them.
5. Add images.
6. Do the test plan. Validate and commit.

## 6.5 Starter template

```css
*, *::before, *::after { box-sizing: border-box; }
img { max-width: 100%; height: auto; display: block; }

body { margin: 0; font-family: system-ui, sans-serif; line-height: 1.5; }

.wrap { width: min(70rem, 100% - 2rem); margin-inline: auto; }

h1 { font-size: clamp(2rem, 1.25rem + 3vw, 3.5rem); line-height: 1.1; }

.features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
    gap: 1rem;
}

.hero { display: grid; gap: 2rem; padding-block: 3rem; }

@media (width >= 48em) {
    .hero { grid-template-columns: 1fr 1fr; align-items: center; }
}
```

## 6.6 Self-check list
- [ ] Viewport meta is present, and zoom is allowed.
- [ ] All rows of the test plan pass.
- [ ] Each image has `alt`, `width`, and `height`.
- [ ] No image file is larger than 1 MB.

## 6.7 Publish
Commit, push, turn on GitHub Pages, and open the page on your phone.

## 6.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Good layout at all widths |
| 2 | Accessibility and preferences |
| 2 | Valid code and a clear commit |

---

# Module 09 Review

## Final quiz

1. Which element must be in `<head>` for phones?
2. What does mobile-first mean?
3. About how many pixels is `48em` in a media query?
4. Does a media query add specificity?
5. What must an element be before you can query its size?
6. What is `1cqi`?
7. Which attribute tells the browser the real width of each file?
8. Which element gives a different crop?
9. Which query detects a wish for less motion?
10. Should you lazy-load the top image?

**Answers**

1. The viewport meta element.
2. Base styles for narrow screens, then queries for wider screens.
3. 768.
4. No.
5. A query container, with `container-type`.
6. 1% of the container's inline size.
7. `srcset` with `w` values.
8. `<picture>`.
9. `prefers-reduced-motion`.
10. No.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| No viewport meta | Add it. |
| Breakpoints for each device | Break where the content needs it. |
| Query before the base rule | Put queries after. |
| Container queries itself | Add a wrapper. |
| Zoom turned off | Remove `user-scalable=no`. |

## Glossary

| Term | Definition |
|------|------------|
| Breakpoint | A width where the layout changes. |
| Container query | A query on an ancestor's size. |
| Fluid | Changes smoothly. |
| Media query | A condition on the device or user setting. |
| Mobile-first | Narrow styles first. |

## Module 09 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 09: Responsive Design
- [ ] Lesson 1: Foundations
- [ ] Lesson 2: Media queries
- [ ] Lesson 3: Container queries
- [ ] Lesson 4: Images and media
- [ ] Lesson 5: Preferences and testing
- [ ] Lesson 6: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 09

```css
@media (width >= 48em) { }
@media (prefers-color-scheme: dark) { }
@media (prefers-reduced-motion: reduce) { }

.slot { container-type: inline-size; }
@container (width >= 30rem) { }

img { max-width: 100%; height: auto; }
width: min(70rem, 100% - 2rem);
font-size: clamp(2rem, 1.25rem + 3vw, 3.5rem);
```

## Next module
**Module 10: Transforms, Transitions, and Animation** is planned. Until then, see the [track plan](README.md).
