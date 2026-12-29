# Module 05: Colors, Backgrounds, and Effects

```mermaid
flowchart LR
  A[1 Color systems] --> B[2 Opacity and contrast] --> C[3 Backgrounds] --> D[4 Gradients] --> E[5 Shadows and filters] --> F[6 Project]
```

[All modules](README.md) | [Previous](Module%2004%20-%20Typography.md) | [Next](Module%2006%20-%20Display-and-Positioning.md)

**Lessons**

- [Lesson 1: Color Systems](#lesson-1-color-systems)
- [Lesson 2: Opacity and Contrast](#lesson-2-opacity-and-contrast)
- [Lesson 3: Backgrounds](#lesson-3-backgrounds)
- [Lesson 4: Gradients](#lesson-4-gradients)
- [Lesson 5: Shadows and Filters](#lesson-5-shadows-and-filters)
- [Lesson 6: Module Project - Hero Section](#lesson-6-module-project---hero-section)

**Folder:** `05-colors-and-effects/`
**Level:** Beginner to Intermediate
**Time:** 6 to 8 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Use color and depth with a clear purpose, and keep the text readable.

### Prerequisites
- CSS Modules 01 to 04.

### What you learn
After this module, you can:
1. Choose a color format.
2. Build a small palette.
3. Check contrast.
4. Place background images and gradients.
5. Add shadows and filters.

### How to use this module
- Read each lesson in order.
- Use the color picker in Developer Tools.
- Check contrast each time you change a color.
- Do the **Module Project** last.

### Folder structure for this module
```
05-colors-and-effects/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: Color Systems

## 1.1 Learning objectives
After this lesson, you can:
- Read hex, `rgb()`, `hsl()`, and `oklch()`.
- Store a palette in custom properties.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Hue | The color family, as an angle. |
| Saturation | How strong the color is. |
| Lightness | How light or dark the color is. |
| Custom property | A CSS variable. Its name starts with `--`. |

## 1.3 One color, several formats

```css
color: #ff0000;
color: rgb(255 0 0);
color: hsl(0 100% 50%);
color: oklch(62.8% 0.258 29.2);   /* lightness chroma hue */
```

`hsl()` is easy to adjust by hand. In `oklch()`, equal lightness values look more equally light to the eye.

## 1.4 A palette

```css
:root {
    --brand: #0b4f6c;
    --surface: #f8fafc;
    --text: #1f2933;
}

body { color: var(--text); background: var(--surface); }
a    { color: var(--brand); }
```

Change one value, and all the page changes.

## 1.5 Try It: Change the hue
1. Use `--hue: 200;` and `color: hsl(var(--hue) 70% 30%);`.
2. Change the hue to 0, 120, and 280.

## 1.6 Advanced Note: Mix colors
```css
.button:hover {
    background: color-mix(in oklab, var(--brand) 80%, black);
}
```

## 1.7 Exercises
1. Make a palette of 3 colors.
2. Write one color in 3 formats.

## 1.8 Check your understanding
- What does the first number in `hsl()` mean?

---

# Lesson 2: Opacity and Contrast

## 2.1 Learning objectives
After this lesson, you can:
- Choose between alpha and `opacity`.
- Meet contrast limits.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Alpha | The opacity of one color. |
| WCAG | Web Content Accessibility Guidelines. |

## 2.3 Alpha or opacity

```css
.panel { background: rgb(0 0 0 / 60%); }  /* Only the background */
.faded { opacity: 0.6; }                  /* The element and its children */
```

A child cannot be more opaque than a parent with `opacity`.

## 2.4 Contrast limits (WCAG AA)

| Item | Minimum ratio |
|------|---------------|
| Normal text | 4.5:1 |
| Large text (24px, or 18.66px bold) | 3:1 |
| Important icons and control edges | 3:1 |

Do not use color as the only signal. Add text or an icon:

```html
<p class="error">Error: Enter your email address.</p>
```

## 2.5 Try It: Check contrast
Inspect a text element. Click its color square. Read the contrast ratio.

## 2.6 Advanced Note: Dark theme
```css
:root { color-scheme: light dark; }

@media (prefers-color-scheme: dark) {
    :root {
        --surface: #111827;
        --text: #e5e7eb;
        --brand: #7dd3fc;
    }
}
```
Check contrast in both themes.

## 2.7 Exercises
1. Find a color pair that fails. Repair it.
2. Make a dark theme for your palette.

## 2.8 Check your understanding
- What is the difference between alpha and `opacity`?

---

# Lesson 3: Backgrounds

## 3.1 Learning objectives
After this lesson, you can:
- Set and place a background image.
- Use the shorthand.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| `cover` | Fill the box. The image can be cut. |
| `contain` | Show the full image. There can be empty space. |

## 3.3 Properties

```css
.hero {
    background-color: #0f172a;          /* Shows while the image loads */
    background-image: url("assets/hill.jpg");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}
```

`hill.jpg` is an example name. The shorthand is:

```css
.hero { background: url("assets/hill.jpg") center / cover no-repeat #0f172a; }
```

The path starts from the CSS file.

A background image has no `alt` text. If the image gives information, use `<img>` in HTML.

## 3.4 Several layers

```css
.hero {
    background:
        linear-gradient(rgb(0 0 0 / 60%), rgb(0 0 0 / 60%)),
        url("assets/hill.jpg") center / cover,
        #0f172a;
}
```

The first layer is on top. Only the last layer can have a color.

## 3.5 Try It: cover and contain
Use a wide box and a tall image. Change between `cover` and `contain`.

## 3.6 Advanced Note: Large images
A large background image makes the page slow. Resize and compress it. Keep it under 1 MB, as in the contribution guide.

## 3.7 Exercises
1. Make a repeating pattern with a small image.
2. Put dark text protection over a photo.

## 3.8 Check your understanding
- When do you use `<img>` and not a background?

---

# Lesson 4: Gradients

## 4.1 Learning objectives
After this lesson, you can:
- Make linear, radial, and conic gradients.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Color stop | A color and its position in a gradient. |

## 4.3 Three types

```css
.a { background: linear-gradient(to right, #0b4f6c, #01baef); }
.b { background: linear-gradient(135deg, gold 0% 50%, teal 50% 100%); }  /* hard edge */
.c { background: radial-gradient(circle at top left, white, steelblue); }
.d { background: conic-gradient(tomato 0 25%, gold 0 60%, teal 0); }     /* pie */
```

A gradient is an image. Use it in `background-image` or `background`, not in `background-color`.

## 4.4 Try It: A progress circle
```css
.ring {
    width: 6rem;
    height: 6rem;
    border-radius: 50%;
    background: conic-gradient(seagreen 0 70%, #ddd 0);
}
```
Add the number as text, so all users get it.

## 4.5 Advanced Note: Color space
```css
.smooth { background: linear-gradient(in oklab, blue, yellow); }
```
This can avoid a dull middle color.

## 4.6 Exercises
1. Make stripes with `repeating-linear-gradient()`.
2. Make a soft page background.

## 4.7 Check your understanding
- Why does `background-color: linear-gradient(...)` not work?

---

# Lesson 5: Shadows and Filters

## 5.1 Learning objectives
After this lesson, you can:
- Write box and text shadows.
- Apply filters.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Blur radius | How soft a shadow edge is. |
| Filter | A visual effect on an element. |

## 5.3 Shadows

```css
.card    { box-shadow: 0 4px 12px rgb(0 0 0 / 15%); }  /* x y blur color */
.pressed { box-shadow: inset 0 2px 4px rgb(0 0 0 / 30%); }
.title   { text-shadow: 0 1px 3px rgb(0 0 0 / 60%); }
```

## 5.4 Filters

```css
.thumb       { filter: grayscale(1); }
.thumb:hover { filter: none; }
.icon        { filter: drop-shadow(0 2px 2px rgb(0 0 0 / 40%)); }
.glass {
    background: rgb(255 255 255 / 40%);
    backdrop-filter: blur(8px);
}
```

`box-shadow` follows the box. `drop-shadow()` follows the visible shape, such as a transparent PNG.

## 5.5 Try It: Depth levels
Make 3 cards with small, medium, and large shadows.

## 5.6 Advanced Note: Cost
Large blurs on many moving elements can make a page slow. Test on a phone.

## 5.7 Exercises
1. Add a shadow on hover and on keyboard focus.
2. Compare `box-shadow` and `drop-shadow()` on a PNG.

## 5.8 Check your understanding
- Which shadow follows a transparent shape?

---

# Lesson 6: Module Project - Hero Section

## 6.1 Project goal
Build the top section of a landing page.

## 6.2 Requirements

### Level 1: Beginner (required)
- A title, a short text, and a link that looks like a button.
- A palette in custom properties.
- A background with a fallback color.

### Level 2: Intermediate (recommended)
- A gradient layer over an image.
- Hover and focus styles.

### Level 3: Advanced (optional)
- A dark theme.

## 6.3 Project folder
```
05-colors-and-effects/project/
├── index.html
├── style.css
└── assets/
```

## 6.4 Steps
1. Write the HTML.
2. Add the palette.
3. Build the background.
4. Style the text and the link.
5. Check contrast. Validate and commit.

## 6.5 Starter template

```css
:root {
    --brand: #0b4f6c;
    --on-brand: #ffffff;
}

.hero {
    padding: 4rem 1.5rem;
    text-align: center;
    color: var(--on-brand);
    background: linear-gradient(135deg, var(--brand), #083344);
}

.hero a {
    display: inline-block;
    padding: 0.75rem 1.5rem;
    border-radius: 999px;
    color: var(--brand);
    background: var(--on-brand);
}

.hero a:focus-visible { outline: 3px solid #fbbf24; outline-offset: 3px; }
```

## 6.6 Self-check list
- [ ] All text meets the contrast limit.
- [ ] The page is readable if the image does not load.
- [ ] You have the right to use the image.

## 6.7 Publish
Commit, push, and check the page on GitHub Pages.

## 6.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Good contrast |
| 2 | Consistent palette |
| 2 | Valid code and a clear commit |

---

# Module 05 Review

## Final quiz

1. What sign starts a custom property?
2. Which function reads a custom property?
3. What is the AA ratio for normal text?
4. Does `opacity` affect children?
5. Which `background-size` fills the box?
6. Which background layer is on top?
7. Is a gradient a color or an image?
8. Which keyword makes a shadow inside the box?
9. Which filter blurs what is behind an element?
10. Should color be the only signal?

**Answers**

1. `--`.
2. `var()`.
3. 4.5:1.
4. Yes.
5. `cover`.
6. The first one.
7. An image.
8. `inset`.
9. `backdrop-filter: blur()`.
10. No.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Text on a busy photo | Add a dark layer. |
| No fallback color | Set `background-color`. |
| Wrong image path | Start from the CSS file. |
| `opacity` to fade a background | Use an alpha color. |

## Glossary

| Term | Definition |
|------|------------|
| Alpha | Opacity of a color. |
| Contrast ratio | The difference between two colors in light. |
| Gradient | A smooth or hard change between colors. |
| Palette | A small set of colors. |

## Module 05 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 05: Colors, Backgrounds, and Effects
- [ ] Lesson 1: Color systems
- [ ] Lesson 2: Opacity and contrast
- [ ] Lesson 3: Backgrounds
- [ ] Lesson 4: Gradients
- [ ] Lesson 5: Shadows and filters
- [ ] Lesson 6: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 05

```css
--brand: #0b4f6c;            color: var(--brand);
rgb(0 0 0 / 50%)             hsl(200 70% 30%)
background: url(a.jpg) center / cover no-repeat #111;
linear-gradient(to right, a, b)
box-shadow: 0 4px 12px rgb(0 0 0 / 15%);
filter: grayscale(1);        backdrop-filter: blur(8px);
```

## Next module
Go to **Module 06: Display and Positioning**.
