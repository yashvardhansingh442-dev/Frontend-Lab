# Module 12: Validate, Test, and Publish

![Map of the lessons in this module](../../assets/module-12.svg)

[Previous](Module%2011%20-%20Web-component-%26-HTML-API.md) | [All modules](README.md)

**Lessons**

- [Lesson 1: Validate Your Code](#lesson-1-validate-your-code)
- [Lesson 2: Test Like a User](#lesson-2-test-like-a-user)
- [Lesson 3: Performance Basics](#lesson-3-performance-basics)
- [Lesson 4: Publish with GitHub Pages](#lesson-4-publish-with-github-pages)
- [Lesson 5: Automatic Checks with GitHub Actions](#lesson-5-automatic-checks-with-github-actions)
- [Lesson 6: Module Project - Publish Your Portfolio](#lesson-6-module-project---publish-your-portfolio)

**Project folder:** `12-portfolio/` (you make it in Lesson 6)
**Level:** Beginner (with Advanced notes)
**Time:** 8 to 10 hours
**Writing style:** ASD-STE100 (Simplified Technical English)
**Prerequisites:** Modules 01 to 11

---

## Module Overview

### Goal
Check a site and put it on the web.

### What you learn
After this module, you can:
1. Validate HTML and understand the errors.
2. Test with different screens, browsers, and input methods.
3. Improve loading speed.
4. Publish a site with GitHub Pages.
5. Run checks automatically.

### The main idea of this module
A page that works on your computer is not complete. **Check it, publish it, then check it again.**

---

# Lesson 1: Validate Your Code

## 1.1 Learning objectives
After this lesson, you can:
- Use the W3C validator.
- Fix common errors.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Validator | A tool that checks code against the rules. |
| Linter | A tool that finds errors and style problems. |

## 1.3 The W3C validator

Open `https://validator.w3.org`. You can give it an address, upload a file, or paste code.

Fix the **first** error, then check again. One error can cause many others.

| Message about | Usual cause |
|---------------|-------------|
| Unclosed element | A missing end tag |
| Duplicate ID | The same `id` two times |
| Element not allowed as child | Wrong nesting |
| Missing `alt` | An image with no `alt` |

## 1.4 Validator and linter

A linter such as `html-validate` also checks style choices:

```bash
npx html-validate "**/*.html"
```

A linter rule can report valid HTML. Read the rule before you change the code. This command needs Node.js.

## 1.5 Try It
1. Validate a page from Module 03.
2. Remove one end tag. Validate again.

## 1.6 Advanced Note
- A valid page can still be hard to use. Validation does not replace testing.
- You can set linter rules in a file named `.htmlvalidate.json`.

## 1.7 Exercises
1. Validate three of your pages. Write each error and its fix.
2. Find one linter rule that you want to turn off. Write the reason.

## 1.8 Check your understanding
- Why do you fix the first error first?
- What is the difference between a validator and a linter?

---

# Lesson 2: Test Like a User

## 2.1 Learning objectives
After this lesson, you can:
- Test screen sizes, keyboard, and zoom.
- Test in more than one browser.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Responsive | The layout fits different screen sizes. |
| Regression | Something that worked before and does not work now. |

## 2.3 The test list

| Test | How | Pass |
|------|-----|------|
| Narrow screen | DevTools device mode, 320 px wide | No sideways scroll of the page |
| Zoom | Browser zoom 200% | All content is usable |
| Keyboard | `Tab`, `Shift + Tab`, `Enter`, `Space`, `Esc` | All tasks work, focus is visible |
| Browsers | Two different browser engines, such as Chrome and Firefox | Same tasks work |
| Real phone | Open the published site | Text is readable, targets are easy to touch |
| Links | Open each link | No `404` |
| Console | DevTools > Console | No errors |

## 2.4 Lighthouse

Open DevTools > Lighthouse. Run it in a private window, so that extensions do not change the result. Read the list of problems, not only the score.

## 2.5 Try It
1. Test one page with the list.
2. Write each problem as one line: page, steps, result, expected result.

## 2.6 Advanced Note
- DevTools device mode does not copy all behavior of a real phone.
- Check a feature on `https://caniuse.com` or MDN before you use it.

## 2.7 Exercises
1. Find one sideways scroll problem and fix it.
2. Complete one form with only the keyboard.

## 2.8 Check your understanding
- Which width is a good narrow test?
- Why do you test with two browser engines?

---

# Lesson 3: Performance Basics

## 3.1 Learning objectives
After this lesson, you can:
- Name the Core Web Vitals.
- Reduce the size of images and files.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| LCP | Largest Contentful Paint. The time until the largest content shows. |
| INP | Interaction to Next Paint. How fast the page responds to input. |
| CLS | Cumulative Layout Shift. How much the content moves unexpectedly. |

## 3.3 Good values

| Measure | Good |
|---------|------|
| LCP | 2.5 seconds or less |
| INP | 200 milliseconds or less |
| CLS | 0.1 or less |

These limits apply to the 75th percentile of real page visits. A test on your computer is only an estimate.

## 3.4 Actions that help most

| Problem | Action |
|---------|--------|
| Large images | Resize them. Use WebP or AVIF. |
| Images that move the text | Set `width` and `height`. |
| Many images below the screen | Use `loading="lazy"`. |
| Scripts that block | Use `defer`. |
| Large video | Use `preload="metadata"` or `preload="none"`. |

```html
<picture>
  <source srcset="photo.avif" type="image/avif" />
  <source srcset="photo.webp" type="image/webp" />
  <img src="photo.jpg" alt="A boat on a lake" width="800" height="533" />
</picture>
```

## 3.5 Try It
1. Open DevTools > Network. Reload. Sort by size.
2. Make the largest image smaller. Compare.

## 3.6 Advanced Note
- `<link rel="preconnect">` starts a connection early. Use it for few origins.
- `fetchpriority="high"` helps the main image. Do not use it on many files.

## 3.7 Exercises
1. Convert one image to WebP and write both sizes.
2. Find the LCP element of a page.

## 3.8 Check your understanding
- What does CLS measure?
- Why must you not lazy-load the main image?

---

# Lesson 4: Publish with GitHub Pages

## 4.1 Learning objectives
After this lesson, you can:
- Publish a static site.
- Fix common path errors.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Static site | Files that the server sends without change. |
| Deploy | To put a new version online. |

## 4.3 Publish

1. Put `index.html` in the root of the repository.
2. Commit and push.
3. On GitHub, open **Settings > Pages**.
4. Under **Source**, select **Deploy from a branch**.
5. Select `main` and `/ (root)`. Save.
6. Wait some minutes. GitHub shows the address.

The address of a project site is `https://USERNAME.github.io/REPOSITORY/`.

**Warning:** A published site is public. Do not commit passwords, keys, or private data.

## 4.4 Path errors

| Works on your computer | Breaks online because | Fix |
|------------------------|------------------------|-----|
| `Photo.JPG` as `photo.jpg` | The server is case-sensitive. | Use lowercase names. |
| `/images/a.jpg` | `/` means the host root, not your project folder. | Use `images/a.jpg`. |
| `C:\Users\...` | The file is only on your computer. | Use a relative path. |

## 4.5 A page for errors

Add `404.html` in the root. GitHub Pages shows it for an address that does not exist. This page can open at any depth, so use paths that start with the project name, such as `/REPOSITORY/style.css`.

## 4.6 Try It
1. Publish one page.
2. Open it on your phone.
3. Type a wrong address. Look at the result.

## 4.7 Advanced Note
- GitHub Pages runs Jekyll for branch publishing. An empty file named `.nojekyll` turns it off.
- You can use your own domain in the Pages settings.
- GitHub Pages cannot run server code such as PHP.

## 4.8 Exercises
1. Publish your Module 09 recipe page.
2. Change the canonical and Open Graph URLs to the real address.

## 4.9 Check your understanding
- Why can an image work locally and fail online?
- Can GitHub Pages process a PHP form?

---

# Lesson 5: Automatic Checks with GitHub Actions

## 5.1 Learning objectives
After this lesson, you can:
- Add a workflow that checks HTML.
- Read a failed run.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Workflow | A list of automatic steps. |
| Run | One execution of a workflow. |

## 5.3 A workflow

Make the file `.github/workflows/check-html.yml`:

```yaml
name: Check HTML
on: [push, pull_request]

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
      - run: npx --yes html-validate@11 "**/*.html"
```

Add a file named `.htmlvalidate.json` in the root:

```json
{ "extends": ["html-validate:standard"] }
```

This setting checks the HTML standard. It does not apply the extra style rules, such as the rule against `<br />`.

Push both files. Open the **Actions** tab. A red mark means that a step failed. Open the step and read the message.

## 5.4 Try It
1. Push a page with an error.
2. Fix it and push again.

## 5.5 Advanced Note
- This workflow reports errors. It does not stop a branch deploy of GitHub Pages.
- A branch rule can require the check before a merge.
- New major versions of actions appear. Check their release pages.

## 5.6 Exercises
1. Add the workflow to one repository.
2. Add one more rule to `.htmlvalidate.json`.

## 5.7 Check your understanding
- When does this workflow run?
- Where do you read the error?

---

# Lesson 6: Module Project - Publish Your Portfolio

## 6.1 Project goal
Build, check, and publish a small portfolio. This project uses all 12 modules.

## 6.2 Project folder

Use a new repository:

```
12-portfolio/
├── index.html
├── projects.html
├── contact.html
├── 404.html
├── style.css
├── images/
├── .github/workflows/check-html.yml
├── .htmlvalidate.json
└── README.md
```

## 6.3 Requirements

**Level 1: Beginner (required)**
- Three pages with the same navigation.
- Semantic structure, one `<h1>` on each page.
- Published address that works.

**Level 2: Intermediate (recommended)**
- Unique titles, descriptions, and Open Graph tags.
- A table or list of projects with real links.
- Automatic HTML check.

**Level 3: Advanced (optional)**
- A custom element for project cards.
- Lighthouse scores of 90 or more in Performance, Accessibility, and SEO.

A static host cannot process a contact form. Use an email link, or a form service that you trust.

## 6.4 Steps
1. Write the content.
2. Draw the layout.
3. Write the HTML. Then add CSS. Then add JavaScript only if you need it.
4. Validate and test.
5. Publish.
6. Test the published site.
7. Write `README.md`: what the site is, the address, and the image sources.

## 6.5 Starter template

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Asha Rao | Portfolio</title>
    <meta name="description" content="Projects and contact details of Asha Rao, web developer." />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <a href="#main">Skip to main content</a>
    <header>
      <nav aria-label="Main">
        <ul>
          <li><a href="index.html" aria-current="page">Home</a></li>
          <li><a href="projects.html">Projects</a></li>
          <li><a href="contact.html">Contact</a></li>
        </ul>
      </nav>
    </header>
    <main id="main">
      <h1>Asha Rao</h1>
      <p>I build accessible web pages.</p>
    </main>
    <footer>
      <p><small>&copy; 2026 Asha Rao</small></p>
    </footer>
  </body>
</html>
```

## 6.6 Self-check list
1. Do all links work on the published site?
2. Is there no sideways scroll at 320 px?
3. Can you use the site with only the keyboard?
4. Does the validator show 0 errors?
5. Do you have the right to share each file?

## 6.7 Grading guide (self-assessment)

| Area | Points |
|------|--------|
| Structure and content | 25 |
| Accessibility | 20 |
| Responsive layout | 15 |
| Valid code | 15 |
| Publishing and links | 15 |
| README and Git commits | 10 |
| **Total** | **100** |

A score of 80 or more means you completed the HTML track.

---

# Module 12 Review

## Final quiz

**Questions**

1. Which error do you fix first?
2. Does valid HTML mean that the page is accessible?
3. What is a good narrow test width?
4. What is a good LCP value?
5. What does INP measure?
6. Why set `width` and `height` on images?
7. What is the address form of a project site?
8. Is `photo.JPG` the same as `photo.jpg` online?
9. Can GitHub Pages run PHP?
10. Where do workflow files go?

**Answers**

1. The first one in the list.
2. No.
3. 320 px.
4. 2.5 seconds or less.
5. How fast the page responds to input.
6. To prevent layout shifts.
7. `https://USERNAME.github.io/REPOSITORY/`.
8. No.
9. No.
10. In `.github/workflows/`.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Paths that start with `/` on a project site | Use relative paths. |
| Capital letters in file names | Use lowercase. |
| Test only on your own screen | Test narrow screens and a real phone. |
| Secrets in the repository | Remove them and make new keys. |
| Only the Lighthouse score | Read and test each problem. |

## Module 12 progress checklist (copy to `PROGRESS.md`)

```markdown
## Module 12: Validate, Test, and Publish
- [ ] Lesson 1: Validate
- [ ] Lesson 2: Test like a user
- [ ] Lesson 3: Performance
- [ ] Lesson 4: GitHub Pages
- [ ] Lesson 5: GitHub Actions
- [ ] Lesson 6: Portfolio project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 12

```bash
npx html-validate "**/*.html"
python -m http.server 8000
git add .
git commit -m "feat: publish portfolio"
git push
```

| Check | Target |
|-------|--------|
| Validator | 0 errors |
| Narrow screen | 320 px, no sideways scroll |
| LCP / INP / CLS | 2.5 s / 200 ms / 0.1 or less |

## End of the HTML track
You can now build, check, and publish a website. Continue with CSS and JavaScript.
