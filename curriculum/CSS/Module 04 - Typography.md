# Module 04: Typography

```mermaid
flowchart LR
  A[1 Font families] --> B[2 Web fonts] --> C[3 Size and weight] --> D[4 Spacing] --> E[5 Wrapping and lists] --> F[6 Project]
```

[All modules](README.md) | [Previous](Module%2003%20-%20Box-Model-and-Units.md) | [Next](Module%2005%20-%20Colors-Backgrounds-Effects.md)

**Lessons**

- [Lesson 1: Font Families](#lesson-1-font-families)
- [Lesson 2: Web Fonts](#lesson-2-web-fonts)
- [Lesson 3: Size, Weight, and Line Height](#lesson-3-size-weight-and-line-height)
- [Lesson 4: Spacing and Alignment](#lesson-4-spacing-and-alignment)
- [Lesson 5: Decoration, Wrapping, and Lists](#lesson-5-decoration-wrapping-and-lists)
- [Lesson 6: Module Project - Readable Article](#lesson-6-module-project---readable-article)

**Folder:** `04-typography/`
**Level:** Beginner to Intermediate
**Time:** 6 to 8 hours
**Writing style:** ASD-STE100 (Simplified Technical English)

---

## Module Overview

### Goal
Make text that is easy and pleasant to read.

### Prerequisites
- CSS Modules 01 to 03.

### What you learn
After this module, you can:
1. Write a safe font stack.
2. Load a web font.
3. Build a type scale.
4. Control spacing, alignment, and wrapping.
5. Style links and lists.

### How to use this module
- Read each lesson in order.
- Test with real paragraphs, not one word.
- Check each page on a narrow screen.
- Do the **Module Project** last.

### Folder structure for this module
```
04-typography/
├── examples/
├── exercises/
└── project/
```

---

# Lesson 1: Font Families

## 1.1 Learning objectives
After this lesson, you can:
- Name the generic font families.
- Write a font stack.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Typeface | A design of letters. |
| Serif | Small strokes at the ends of letters. |
| Monospace | All characters have the same width. |
| Fallback | The next font in the list. |

## 1.3 Generic families

| Name | Look | Use it for |
|------|------|------------|
| `serif` | With strokes | Long reading, titles |
| `sans-serif` | Without strokes | Interfaces |
| `monospace` | Equal width | Code |
| `system-ui` | The font of the device | Fast, familiar pages |

```css
body { font-family: Inter, system-ui, sans-serif; }
code { font-family: Consolas, "Courier New", monospace; }
```

The browser reads the list from left to right. It can also use a later font for one missing character. Put quotes around names with spaces.

## 1.4 Try It: Test the fallback
1. Set `font-family: NoSuchFont, serif;`.
2. The page uses a serif font.
3. In Developer Tools, open **Computed** and find **Rendered Fonts**.

## 1.5 Advanced Note: A system stack
A system font needs no download. The result is different on each operating system. Test your layout with more than one.

## 1.6 Exercises
1. Write one stack for text and one for code.
2. Compare `serif` and `sans-serif` with the same paragraph.

## 1.7 Check your understanding
- Why is the last item in a stack a generic family?

---

# Lesson 2: Web Fonts

## 2.1 Learning objectives
After this lesson, you can:
- Load a font file with `@font-face`.
- Use `font-display`.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Web font | A font file that the browser downloads. |
| WOFF2 | A small, compressed font format for the web. |

## 2.3 Your own file

```css
@font-face {
    font-family: "Lesson Sans";
    src: url("assets/lesson-sans.woff2") format("woff2");
    font-weight: 400;
    font-style: normal;
    font-display: swap;
}

body { font-family: "Lesson Sans", system-ui, sans-serif; }
```

`lesson-sans.woff2` is an example name. Use a font that its license lets you share.

`font-display: swap` shows the fallback text at once, then changes to the web font.

## 2.4 A font service

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap">
```

A service is quick to use. But the browser of each visitor connects to a different company. Self-hosting avoids this.

## 2.5 Try It: Watch the swap
1. Add a web font.
2. In the **Network** tab, set a slow connection.
3. Reload. See the text change.

## 2.6 Advanced Note: Variable fonts
One variable font file can contain many weights:

```css
@font-face {
    font-family: "Lesson Variable";
    src: url("assets/lesson-variable.woff2") format("woff2");
    font-weight: 100 900;
}
```

## 2.7 Exercises
1. Load only the weights that you use. Count the requests.
2. Delete the font file name from `src`. Check that the fallback works.

## 2.8 Check your understanding
- What does `font-display: swap` do?
- Why load only 2 or 3 weights?

---

# Lesson 3: Size, Weight, and Line Height

## 3.1 Learning objectives
After this lesson, you can:
- Build a type scale.
- Use weight, style, and line height.
- Read the `font` shorthand.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Type scale | A small set of sizes that you use again. |
| Weight | How thick the letters are. |
| Line height | The height of each line of text. |

## 3.3 A scale

```css
:root { line-height: 1.5; }

h1 { font-size: 2rem;    line-height: 1.2; }
h2 { font-size: 1.5rem;  line-height: 1.3; }
h3 { font-size: 1.25rem; }
small { font-size: 0.875rem; }
```

Write `line-height` with no unit. Each child then multiplies its own font size.

## 3.4 Weight and style

```css
.label { font-weight: 600; }   /* 400 = normal, 700 = bold */
.term  { font-style: italic; }
```

If the font does not have a weight, the browser uses a near weight or makes a false bold.

## 3.5 The shorthand

```css
h2 { font: italic 700 1.5rem/1.3 Georgia, serif; }
/*         style weight size/line-height family */
```

Size and family are necessary. The shorthand resets the parts that you leave out.

## 3.6 Try It: Compare line heights
Set one paragraph to 1, one to 1.5, and one to 2. Read all three.

## 3.7 Advanced Note: Fluid type
```css
h1 { font-size: clamp(2rem, 1.5rem + 2vw, 3rem); }
```
The `rem` part keeps the text able to grow when the user zooms.

## 3.8 Exercises
1. Make a scale with 4 sizes.
2. Rewrite 3 font properties as one `font` shorthand.

## 3.9 Check your understanding
- Why is a unitless line height better?

---

# Lesson 4: Spacing and Alignment

## 4.1 Learning objectives
After this lesson, you can:
- Set letter and word spacing.
- Align text.
- Limit line length.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Line length | The number of characters on a line. |
| Justify | Make both edges of a paragraph straight. |

## 4.3 Properties

```css
.eyebrow {
    text-transform: uppercase;
    letter-spacing: 0.08em;
}

article p {
    max-width: 65ch;
    text-align: start;
}

.price { text-align: end; }
```

- A line of 45 to 75 characters is easy to read.
- Avoid `justify` for web text. It can make large gaps.
- Type normal capitals in HTML. Change the case with CSS.

`vertical-align` works on inline boxes and table cells. It does not center a block.

## 4.4 Try It: Change the width
Set a paragraph to `30ch`, `65ch`, and `120ch`. Read each one.

## 4.5 Advanced Note: User spacing
Some readers increase line, letter, and word spacing with their own settings. Do not use fixed heights, so the text does not get cut.

## 4.6 Exercises
1. Style a small label above a title.
2. Align the numbers in a table to the end.

## 4.7 Check your understanding
- Why use `start` instead of `left`?

---

# Lesson 5: Decoration, Wrapping, and Lists

## 5.1 Learning objectives
After this lesson, you can:
- Style underlines.
- Control line breaks.
- Style list markers.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Marker | The bullet or number of a list item. |
| Hyphenation | Breaking a word with a hyphen. |

## 5.3 Underlines

```css
a {
    text-decoration-color: #94a3b8;
    text-decoration-thickness: 2px;
    text-underline-offset: 0.2em;
}
```

Keep links in body text underlined. Color alone is not sufficient for all users.

## 5.4 Wrapping

```css
h1, h2 { text-wrap: balance; }   /* Lines of similar length */
p      { text-wrap: pretty; }    /* Fewer single last words */
.prose { hyphens: auto; overflow-wrap: break-word; }
```

A browser that does not know a value ignores it. `hyphens: auto` needs a correct `lang` attribute.

## 5.5 Lists

```css
ul { list-style-type: square; }
li::marker { color: #0b4f6c; }
ol.steps { list-style-type: upper-roman; }
```

## 5.6 Try It: Balance a title
Write a long `h1`. Add and remove `text-wrap: balance`. Change the window width.

## 5.7 Advanced Note: Lists without bullets
`list-style: none` can make Safari stop announcing the list as a list. Add `role="list"` if the meaning is important.

## 5.8 Exercises
1. Style links with a thicker underline on hover.
2. Make a numbered list with colored numbers.

## 5.9 Check your understanding
- What does `text-wrap: balance` do?

---

# Lesson 6: Module Project - Readable Article

## 6.1 Project goal
Set the type for one long article.

## 6.2 Requirements

### Level 1: Beginner (required)
- A font stack, a scale, and unitless line heights.
- A line length of 65ch or less.
- Visible links.

### Level 2: Intermediate (recommended)
- One web font with `font-display: swap`.
- Balanced headings and styled lists.

### Level 3: Advanced (optional)
- A fluid title with `clamp()`.
- A print style with a serif font.

## 6.3 Project folder
```
04-typography/project/
├── index.html
├── style.css
└── assets/
```

## 6.4 Steps
1. Write the article in HTML.
2. Set the body font and line height.
3. Add the scale.
4. Set the line length.
5. Style links and lists.
6. Zoom to 200%. Validate and commit.

## 6.5 Starter template

```css
body {
    margin: 0 auto;
    max-width: 65ch;
    padding: 1rem;
    font: 1.0625rem/1.6 system-ui, sans-serif;
}

h1, h2 { line-height: 1.2; text-wrap: balance; }
h1 { font-size: clamp(2rem, 1.5rem + 2vw, 2.75rem); }
a { text-underline-offset: 0.2em; }
```

## 6.6 Self-check list
- [ ] No text is smaller than 0.875rem.
- [ ] No sideways scroll at 320px.
- [ ] You have the right to use each font.

## 6.7 Publish
Commit, push, and read the page on your phone.

## 6.8 Grading guide (self-assessment)

| Points | Item |
|--------|------|
| 3 | All Level 1 requirements |
| 3 | Easy to read on phone and desktop |
| 2 | Clear hierarchy |
| 2 | Valid code and a clear commit |

---

# Module 04 Review

## Final quiz

1. Name 3 generic families.
2. Which format is best for web fonts?
3. What is normal font weight as a number?
4. Which 2 parts are necessary in `font`?
5. What unit fits line length?
6. Which property sets space between letters?
7. What does `font-display: swap` show first?
8. Which pseudo-element styles a list bullet?
9. What must the page have for `hyphens: auto`?
10. Should body links have only a color difference?

**Answers**

1. For example: serif, sans-serif, monospace.
2. WOFF2.
3. 400.
4. Size and family.
5. `ch`.
6. `letter-spacing`.
7. The fallback font.
8. `::marker`.
9. A correct `lang`.
10. No. Keep the underline.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| No fallback font | End with a generic family. |
| Too many weights | Load only what you use. |
| Very long lines | Set `max-width` in `ch`. |
| All capitals typed in HTML | Use `text-transform`. |

## Glossary

| Term | Definition |
|------|------------|
| Font stack | Fonts in order of choice. |
| Line height | The height of a text line. |
| Type scale | A set of related sizes. |
| Web font | A downloaded font. |

## Module 04 progress checklist (copy to `PROGRESS.md`)

```markdown
## CSS Module 04: Typography
- [ ] Lesson 1: Font families
- [ ] Lesson 2: Web fonts
- [ ] Lesson 3: Size, weight, line height
- [ ] Lesson 4: Spacing and alignment
- [ ] Lesson 5: Decoration, wrapping, lists
- [ ] Lesson 6: Project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 04

```css
font-family: Inter, system-ui, sans-serif;
font: italic 700 1.5rem/1.3 Georgia, serif;
letter-spacing: 0.05em;
text-align: start | center | end;
text-wrap: balance | pretty;
text-underline-offset: 0.2em;
list-style-type: square;
```

## Next module
Go to **Module 05: Colors, Backgrounds, and Effects**.
