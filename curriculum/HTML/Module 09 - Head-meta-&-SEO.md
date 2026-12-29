# Module 09: Head, Meta, and SEO

![Map of the lessons in this module](../../assets/module-09.svg)

[Previous](Module%2008%20-%20Accessibility.md) | [All modules](README.md) | [Next](Module%2010%20-%20Connecting-CSS-%26-javascript.md)

**Lessons**

- [Lesson 1: The Head and the Title](#lesson-1-the-head-and-the-title)
- [Lesson 2: Meta Tags](#lesson-2-meta-tags)
- [Lesson 3: Favicons and Social Previews](#lesson-3-favicons-and-social-previews)
- [Lesson 4: Canonical URLs, Robots, and Sitemaps](#lesson-4-canonical-urls-robots-and-sitemaps)
- [Lesson 5: Structured Data with JSON-LD](#lesson-5-structured-data-with-json-ld)
- [Lesson 6: Module Project - Search-Ready Recipe Page](#lesson-6-module-project---search-ready-recipe-page)

**Project folder:** `09-head-meta-seo/` (you make it in Lesson 6)
**Level:** Beginner (with Advanced notes)
**Time:** 6 to 8 hours
**Writing style:** ASD-STE100 (Simplified Technical English)
**Prerequisites:** Modules 01 to 08

---

## Module Overview

### Goal
Describe your page to browsers, search engines, and social networks.

### What you learn
After this module, you can:
1. Write a clear and unique `<title>` for each page.
2. Use the important `<meta>` tags.
3. Add favicons and social preview data.
4. Control which pages search engines index.
5. Add structured data with JSON-LD.
6. Check your work with browser and search tools.

### The main idea of this module
The `<body>` is for people who read the page. The `<head>` is for programs that **describe, list, and share** the page.

SEO means **Search Engine Optimization**. It helps a search engine find and understand a page. No tag can promise a high position. Useful content is the most important part.

---

# Lesson 1: The Head and the Title

## 1.1 Learning objectives
After this lesson, you can:
- Explain the job of `<head>`.
- List the elements that `<head>` can contain.
- Write a good `<title>`.

## 1.2 Key terms

| Term | Meaning |
|------|---------|
| Metadata | Data about the page. |
| Title | The name of the page. |
| Index | The list of pages that a search engine knows. |
| Crawler | A program that visits pages and reads them. |
| Snippet | The short text under a search result. |

## 1.3 What goes in the head?

| Element | Job |
|---------|-----|
| `<title>` | The page name. Required. |
| `<meta>` | Settings and descriptions. |
| `<link>` | Connects files and related URLs. |
| `<style>` | CSS in the page. |
| `<script>` | JavaScript. |
| `<base>` | The base address for relative URLs. Use it rarely. |

## 1.4 A good order

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Lentil Soup Recipe | Home Kitchen</title>
  <meta name="description" content="A simple lentil soup for four people. Ready in 40 minutes." />
  <link rel="stylesheet" href="style.css" />
</head>
```

Put `charset` first. The browser must find it in the first 1024 bytes.

## 1.5 Where the title appears
- The browser tab.
- Bookmarks and history.
- Search results (the search engine can change the text).
- The first words that a screen reader says for the page.

## 1.6 Rules for a good title

| Rule | Bad | Good |
|------|-----|------|
| Be specific | `Page` | `Lentil Soup Recipe` |
| Be unique on the site | `My Website` on each page | A different title on each page |
| Put the topic first | `Home Kitchen - Recipes - Soup` | `Lentil Soup Recipe \| Home Kitchen` |
| Do not repeat keywords | `Soup, Best Soup, Soup Recipe` | `Lentil Soup Recipe` |

About 50 to 60 characters usually fit in a search result. This is a guide, not a limit in HTML.

## 1.7 Try It
1. Open five websites. Read the title in each tab.
2. Point the mouse at a tab to see the full title.
3. Decide which title is the clearest. Write the reason.

## 1.8 Advanced Note
- **`<base>`:** It changes all relative URLs in the page, and also links such as `#section`. This causes surprising errors.
- **Implied head:** The browser makes a `<head>` if you do not write one. Always write it.
- **Title in SVG:** `<title>` inside `<svg>` names the graphic. It is not the page title.

## 1.9 Exercises
1. Write titles for a home page, a contact page, and a product page of a bicycle shop.
2. Rewrite this title: `Welcome!!! Best Best Website Home Page`.
3. Put these in a good order: `description`, `charset`, stylesheet, `title`, `viewport`.

## 1.10 Check your understanding
- Who reads the data in `<head>`?
- Why must each page have a different title?
- Why is `charset` first?

---

# Lesson 2: Meta Tags

## 2.1 Learning objectives
After this lesson, you can:
- Set the character encoding and the viewport.
- Write a description.
- Control indexing with the robots meta tag.

## 2.2 Key terms

| Term | Meaning |
|------|---------|
| Encoding | The rule that changes bytes into characters. |
| Viewport | The visible area of the page. |
| Directive | An instruction to a crawler. |

## 2.3 The two tags that each page needs

```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

- `charset="UTF-8"` shows all languages and symbols correctly.
- The viewport tag makes the layout fit a phone screen.

Do not add `user-scalable=no` or `maximum-scale=1`. They can stop users who must zoom.

## 2.4 The description

```html
<meta name="description" content="Make a lentil soup for four people in 40 minutes with common ingredients." />
```

- A search engine can use it as the snippet. It can also choose other text from the page.
- Write one or two clear sentences. About 150 to 160 characters usually fit.
- Write a different description for each page.

## 2.5 The robots meta tag

```html
<meta name="robots" content="noindex, nofollow" />
```

| Value | Meaning |
|-------|---------|
| `index` | You can list this page. This is the default. |
| `noindex` | Do not list this page. |
| `follow` | You can follow the links. This is the default. |
| `nofollow` | Do not follow the links. |

Do not add `index, follow`. It is already the default.

## 2.6 Other useful meta tags

```html
<meta name="author" content="Asha Rao" />
<meta name="color-scheme" content="light dark" />
<meta name="theme-color" content="#1f6f4a" />
```

- `color-scheme` tells the browser that the page supports light and dark colors.
- `theme-color` suggests a color for the browser interface. Some browsers ignore it.

## 2.7 Tags that you do not need
- `<meta name="keywords">`: Google does not use it for ranking.
- `<meta http-equiv="refresh" content="30">`: It reloads the page without a request from the user. It causes accessibility problems.
- `<meta http-equiv="X-UA-Compatible">`: It was for Internet Explorer.

## 2.8 Try It
1. View the source of a news article. Find all `<meta>` tags.
2. Put each tag in one group: encoding, layout, search, social, or other.

## 2.9 Advanced Note
- **HTTP headers:** A server can send `X-Robots-Tag: noindex`. This works for files such as PDFs, which have no `<head>`.
- **`http-equiv`:** It acts like an HTTP header. A real header from the server is usually better.
- **Referrer policy:** `<meta name="referrer" content="strict-origin-when-cross-origin">` controls which address other sites receive. This value is the default in current browsers.

## 2.10 Exercises
1. Write the head of a "Thank you" page that search engines must not list.
2. Write descriptions for three pages of one site.
3. Explain why `user-scalable=no` is a problem.

## 2.11 Check your understanding
- What does the viewport tag do?
- Is the description always the snippet?
- What does `noindex` do?

---

# Lesson 3: Favicons and Social Previews

## 3.1 Learning objectives
After this lesson, you can:
- Add a favicon.
- Add Open Graph tags.
- Prepare a social preview image.

## 3.2 Key terms

| Term | Meaning |
|------|---------|
| Favicon | The small icon of a site. |
| Open Graph | Meta tags that describe a shared link. |
| Absolute URL | A full address that starts with `https://`. |

## 3.3 Favicons

```html
<link rel="icon" href="favicon.ico" sizes="32x32" />
<link rel="icon" href="icon.svg" type="image/svg+xml" />
<link rel="apple-touch-icon" href="apple-touch-icon.png" />
```

| File | Use |
|------|-----|
| `favicon.ico` | Older browsers. |
| `icon.svg` | Sharp at all sizes. |
| `apple-touch-icon.png` (180 by 180 px) | The home screen of an iPhone or iPad. |

## 3.4 Open Graph

When you share a link, many apps show a title, a description, and an image. They read these tags.

```html
<meta property="og:type" content="article" />
<meta property="og:title" content="Lentil Soup Recipe" />
<meta property="og:description" content="Ready in 40 minutes. Serves four." />
<meta property="og:url" content="https://example.com/recipes/lentil-soup.html" />
<meta property="og:image" content="https://example.com/images/soup-share.jpg" />
<meta property="og:image:alt" content="A bowl of yellow lentil soup with coriander" />
<meta name="twitter:card" content="summary_large_image" />
```

- Open Graph uses `property`, not `name`.
- Use **absolute URLs** for `og:url` and `og:image`.
- A size of 1200 by 630 px is a good choice for the image.

## 3.5 Try It
1. Share a link to a news article in a private chat with yourself.
2. Look at the preview. Then find the matching `og:` tags in the source.

## 3.6 Advanced Note
- **Cache:** Social apps keep old previews. Some give a debug tool that reads the page again.
- **Web app manifest:** `<link rel="manifest" href="site.webmanifest">` gives the name and icons for an installed web app.
- **No JavaScript:** Many preview programs do not run JavaScript. Put the tags in the HTML file.

## 3.7 Exercises
1. Add a favicon to a page from an earlier module.
2. Write Open Graph tags for your portfolio.
3. Make a 1200 by 630 px preview image that you own.

## 3.8 Check your understanding
- Which tags control a link preview?
- Why does `og:image` need an absolute URL?
- What is the size of an Apple touch icon?

---

# Lesson 4: Canonical URLs, Robots, and Sitemaps

## 4.1 Learning objectives
After this lesson, you can:
- Set a canonical URL.
- Write `robots.txt` and `sitemap.xml`.
- Explain the difference between crawling and indexing.

## 4.2 Key terms

| Term | Meaning |
|------|---------|
| Canonical URL | The main address of a page. |
| Crawling | A program visits and reads a page. |
| Indexing | A search engine stores a page in its list. |
| Sitemap | A file that lists the pages of a site. |

## 4.3 Canonical URL

One page can have many addresses:

```
https://example.com/soup.html
https://example.com/soup.html?from=email
```

Tell the search engine which one is the main address:

```html
<link rel="canonical" href="https://example.com/soup.html" />
```

The canonical URL is a strong hint. It is not a command.

## 4.4 `robots.txt`

Put this file at the **root of the host**: `https://example.com/robots.txt`.

```
User-agent: *
Disallow: /drafts/

Sitemap: https://example.com/sitemap.xml
```

**Warning:** `robots.txt` is not security. Each person can read it. Protect private pages with a login.

## 4.5 Crawling is not indexing

| Goal | Tool |
|------|------|
| Stop a crawler from reading a folder | `Disallow` in `robots.txt` |
| Keep a page out of search results | `noindex` |

A crawler must **read** the page to see `noindex`. If `robots.txt` blocks the page, the crawler cannot see the tag. The address can still appear in results if other pages link to it.

## 4.6 `sitemap.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-12-01</lastmod>
  </url>
  <url>
    <loc>https://example.com/soup.html</loc>
    <lastmod>2026-12-15</lastmod>
  </url>
</urlset>
```

- Use absolute URLs.
- List only canonical pages that you want in results.
- Change `lastmod` only when the content changes.

## 4.7 Good links help SEO
- Use real links with `href`. A crawler may not find a page that only a script opens.
- Use clear link text. Do not use "click here".
- Use one `<h1>` and a correct heading order.

## 4.8 Try It
1. Open `/robots.txt` on three large websites.
2. Find a `Sitemap:` line. Open that address.

## 4.9 Advanced Note
- **Project sites:** A GitHub Pages project site has an address such as `https://user.github.io/project/`. A `robots.txt` inside `/project/` has **no effect**, because it is not at the root of the host.
- **Status codes:** A page that does not exist must return `404`. A page that moved must use a permanent redirect (`301` or `308`).
- **Languages:** Use `<link rel="alternate" hreflang="hi" href="...">` for translated pages.

## 4.10 Exercises
1. Write a `robots.txt` that blocks `/test/`.
2. Write a sitemap for a site with four pages.
3. A page must not appear in search. Which tool do you use?

## 4.11 Check your understanding
- What problem does a canonical URL solve?
- Is `robots.txt` a way to hide secret data?
- Where must `robots.txt` be?

---

# Lesson 5: Structured Data with JSON-LD

## 5.1 Learning objectives
After this lesson, you can:
- Explain structured data.
- Write a JSON-LD block.
- Test the block.

## 5.2 Key terms

| Term | Meaning |
|------|---------|
| Structured data | Facts about a page in a format that a program can read. |
| Schema.org | A shared list of types and properties. |
| JSON-LD | A way to write structured data as JSON. |
| Rich result | A search result with extra details. |

## 5.3 A first block

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "How to Cook Lentils",
  "author": { "@type": "Person", "name": "Asha Rao" },
  "datePublished": "2026-12-01",
  "image": "https://example.com/images/lentils.jpg"
}
</script>
```

The browser does not run this as JavaScript. It is data only.

## 5.4 JSON rules
- Put names and text in **double quotes**.
- Do not put a comma after the last item.
- Do not write comments.

## 5.5 Rules for honest data
1. The data must match the content that the user can see.
2. Do not invent ratings or reviews.
3. Use the most specific type that fits.
4. Correct data does **not** promise a rich result.

## 5.6 Common types

| Type | Use |
|------|-----|
| `Article` | News and blog posts. |
| `Recipe` | Cooking instructions. |
| `Product` | An item for sale. |
| `BreadcrumbList` | The path to a page. |
| `Organization` | A company or group. |

## 5.7 Test it
- Schema Markup Validator: `https://validator.schema.org`
- Google Rich Results Test: `https://search.google.com/test/rich-results`

## 5.8 Try It
1. Copy the block in 5.3 into the validator.
2. Remove one quote mark. Read the error.

## 5.9 Advanced Note
- **Many items:** One block can hold an array, or a `@graph` with several items.
- **Other formats:** Microdata and RDFa put the data in HTML attributes. JSON-LD keeps it in one place.
- **User content:** If a server builds JSON-LD from user text, it must escape `<`. Without this, the text `</script>` can end the block.

## 5.10 Exercises
1. Write `Article` data for a blog post.
2. Write a `BreadcrumbList` for Home > Recipes > Soup.
3. Find the JSON-LD on a recipe site. List five properties.

## 5.11 Check your understanding
- What is Schema.org?
- Does JSON-LD change how the page looks?
- Why must the data match the visible content?

---

# Lesson 6: Module Project - Search-Ready Recipe Page

## 6.1 Project goal
Build one recipe page with a complete head, social preview data, and structured data.

## 6.2 Project folder

```
09-head-meta-seo/
├── index.html
├── style.css
├── images/
│   └── soup.jpg        (your own photo, or a free-license photo)
├── icon.svg
├── robots.txt
├── sitemap.xml
└── README.md
```

## 6.3 Requirements

**Level 1: Beginner (required)**
- `charset`, viewport, unique title, description.
- A favicon.
- One `<h1>`, an ingredient list, and numbered steps.

**Level 2: Intermediate (recommended)**
- Canonical URL and Open Graph tags.
- `Recipe` JSON-LD that matches the page.

**Level 3: Advanced (optional)**
- `BreadcrumbList` data, `robots.txt`, and `sitemap.xml`.

## 6.4 Steps
1. Write the visible content first.
2. Add the required head tags.
3. Add the social tags.
4. Add JSON-LD. Copy the facts from your visible content.
5. Validate the HTML and the structured data.
6. Write `README.md`. Say where each image came from.

## 6.5 Starter template

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Lentil Soup Recipe | Home Kitchen</title>
    <meta name="description" content="A simple lentil soup for four people. Ready in 40 minutes." />
    <link rel="canonical" href="https://example.com/soup.html" />
    <link rel="icon" href="icon.svg" type="image/svg+xml" />

    <meta property="og:type" content="article" />
    <meta property="og:title" content="Lentil Soup Recipe" />
    <meta property="og:description" content="Ready in 40 minutes. Serves four." />
    <meta property="og:url" content="https://example.com/soup.html" />
    <meta property="og:image" content="https://example.com/images/soup.jpg" />

    <script type="application/ld+json">
      {
        "@context": "https://schema.org",
        "@type": "Recipe",
        "name": "Lentil Soup",
        "image": "https://example.com/images/soup.jpg",
        "recipeYield": "4 servings",
        "totalTime": "PT40M",
        "recipeIngredient": ["200 g red lentils", "1 onion", "1 litre water"],
        "recipeInstructions": [
          { "@type": "HowToStep", "text": "Wash the lentils." },
          { "@type": "HowToStep", "text": "Fry the onion." },
          { "@type": "HowToStep", "text": "Add the lentils and water. Simmer for 30 minutes." }
        ]
      }
    </script>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <main>
      <h1>Lentil Soup</h1>
      <p>Serves 4. Total time: <time datetime="PT40M">40 minutes</time>.</p>
      <img src="images/soup.jpg" alt="A bowl of yellow lentil soup" width="800" height="533" />

      <h2>Ingredients</h2>
      <ul>
        <li>200 g red lentils</li>
        <li>1 onion</li>
        <li>1 litre water</li>
      </ul>

      <h2>Method</h2>
      <ol>
        <li>Wash the lentils.</li>
        <li>Fry the onion.</li>
        <li>Add the lentils and water. Simmer for 30 minutes.</li>
      </ol>
    </main>
  </body>
</html>
```

## 6.6 Self-check list
1. Is the title specific?
2. Does the description match the page?
3. Are `og:url` and `og:image` absolute URLs?
4. Does the JSON-LD match the visible text?
5. Do both validators show no errors?
6. Do you have the right to use each image?

## 6.7 Grading guide (self-assessment)

| Area | Points |
|------|--------|
| Required head tags | 25 |
| Title and description quality | 15 |
| Social preview tags | 15 |
| Correct JSON-LD | 20 |
| Page content and accessibility | 15 |
| README and Git commits | 10 |
| **Total** | **100** |

A score of 80 or more means you are ready for Module 10.

---

# Module 09 Review

## Final quiz

**Questions**

1. Where must `charset` be?
2. Does a `keywords` meta tag improve Google ranking?
3. Which attribute do Open Graph tags use?
4. What does a canonical URL do?
5. What is the difference between `Disallow` and `noindex`?
6. Is `robots.txt` secure?
7. Which `type` does a JSON-LD script use?
8. Does structured data promise a rich result?
9. Why is `maximum-scale=1` bad?
10. Where do screen readers use the title?

**Answers**

1. In the first 1024 bytes of the file.
2. No.
3. `property`.
4. It names the main address of a page.
5. `Disallow` asks a crawler not to read. `noindex` asks a search engine not to list.
6. No. Each person can read it.
7. `application/ld+json`.
8. No.
9. It can stop users from zooming.
10. They say it when the page opens.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| The same title on each page | Write unique titles. |
| Relative `og:image` | Use an absolute URL. |
| `noindex` left in a live site | Remove it before you publish. |
| Blocking a page and also using `noindex` | Let the crawler read the page. |
| Invented ratings in JSON-LD | Describe only real content. |

## Module 09 progress checklist (copy to `PROGRESS.md`)

```markdown
## Module 09: Head, Meta, and SEO
- [ ] Lesson 1: Head and title
- [ ] Lesson 2: Meta tags
- [ ] Lesson 3: Favicons and social previews
- [ ] Lesson 4: Canonical, robots, sitemaps
- [ ] Lesson 5: JSON-LD
- [ ] Lesson 6: Recipe page project
- [ ] Final quiz (8/10 or more)
```

## Cheat sheet: Module 09

```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Topic | Site</title>
<meta name="description" content="One or two clear sentences." />
<link rel="canonical" href="https://example.com/page.html" />
<link rel="icon" href="icon.svg" type="image/svg+xml" />
<meta property="og:title" content="Topic" />
<meta property="og:image" content="https://example.com/share.jpg" />
<meta name="robots" content="noindex" /> <!-- only to hide a page from search -->
```

## Next module
Go to **Module 10: Connecting CSS and JavaScript**. You learn stylesheets, script loading, the DOM, events, and form data.
