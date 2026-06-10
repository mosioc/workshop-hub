# Frontend Development: HTML, CSS, and JavaScript

A complete course for beginners. No prior programming experience assumed.

## Table of Contents

1. [How to use this course](#how-to-use-this-course)
2. [Setting up your environment](#setting-up-your-environment)
3. [How the web works](#how-the-web-works)
4. [Module 1: HTML](#module-1-html)
5. [Module 2: CSS](#module-2-css)
6. [Module 3: JavaScript](#module-3-javascript)
7. [Capstone project](#capstone-project)
8. [Tools and resources](#tools-and-resources)
9. [What comes next](#what-comes-next)

## How to use this course

Work through each module in order. Each concept builds on the previous one. Type out every code example yourself - reading is not enough. After each section, do the exercise before moving on. At the end of each module, build the project. The projects are where the learning actually happens.

If you get stuck: reread the section, check MDN (developer.mozilla.org), and ask someone. Stuck is normal.

## Setting up your environment

You need three things:

**1. A text editor**

Download Visual Studio Code from code.visualstudio.com. It is free and runs on Windows, macOS, and Linux.

Install these extensions from the VS Code marketplace:

- Live Server (lets you preview HTML pages with auto-reload)
- Prettier (formats your code)
- HTML CSS Support

**2. A browser**

Chrome or Firefox. Both have excellent developer tools. We will use DevTools throughout the course, so install one of these if you do not already have it.

**3. A folder for your work**

Create a folder called `frontend-course` somewhere you can find it. Inside it, create subfolders for each module and project:

```
frontend-course/
  module-1-html/
  module-2-css/
  module-3-js/
  capstone/
```

Open the `frontend-course` folder in VS Code (File → Open Folder).

## How the web works

This is simplified, but you need the mental model.

When you type a URL into your browser and press Enter:

1. The browser sends a request to a server (another computer somewhere).
2. The server responds with files - usually an HTML file, plus CSS, JavaScript, images, and fonts.
3. The browser parses the HTML, builds a DOM tree (Document Object Model), loads CSS and applies styles, and executes JavaScript.
4. You see the rendered page. Every interaction (clicks, form submits, scrolling) can trigger more JavaScript or more network requests.

**Frontend** is everything that runs in the browser. **Backend** is everything that runs on the server.

This course covers the frontend: HTML for structure, CSS for appearance, JavaScript for behavior.

## Module 1: HTML

HTML (HyperText Markup Language) is the skeleton of every webpage. It is not a programming language. It is a markup language - it marks up content to give it meaning and structure.

### 1.1 Elements, tags, and attributes

An HTML **element** is a piece of content wrapped in **tags**:

```html
<p>This is a paragraph.</p>
```

- `<p>` is the opening tag
- `</p>` is the closing tag
- `This is a paragraph.` is the content
- The whole thing is a paragraph element

Some elements are self-closing (they have no content):

```html
<img src="photo.jpg" alt="A cat">
<br>
<hr>
<input type="text">
```

**Attributes** provide extra information about an element. They go inside the opening tag:

```html
<a href="https://example.com">Visit Example</a>
<img src="photo.jpg" alt="A cat sitting on a windowsill">
<input type="email" required placeholder="you@example.com">
```

Common attributes you will use constantly: `class`, `id`, `src`, `href`, `alt`, `type`, `placeholder`, `required`, `disabled`.

**Nesting** means putting elements inside other elements:

```html
<ul>
  <li>First item</li>
  <li>Second item</li>
</ul>
```

The `<ul>` contains two `<li>` children. Always close tags in the reverse order you opened them. This is wrong:

```html
<p><strong>Bold text</p></strong>  <!-- wrong -->
```

This is correct:

```html
<p><strong>Bold text</strong></p>  <!-- correct -->
```

### 1.2 The HTML document structure

Every HTML file needs this skeleton. Type it, do not copy-paste:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Page</title>
</head>
<body>
  <h1>Hello, world</h1>
  <p>This is my first webpage.</p>
</body>
</html>
```

Line by line:

- `<!DOCTYPE html>` - Tells the browser "this is modern HTML5, render it in standards mode." Without this, browsers fall back to quirks mode and your layout will break in subtle ways.
- `<html lang="en">` - The root element. The `lang` attribute helps screen readers and search engines.
- `<head>` - Metadata container. Nothing in here is visible on the page itself.
- `<meta charset="UTF-8">` - Character encoding. UTF-8 covers essentially every character in every language. Always include this.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` - Makes your page responsive on mobile devices. Without it, phones render the page at a desktop width and the user has to pinch-zoom.
- `<title>` - Shows in the browser tab, bookmarks, and search results. Every page needs a unique, descriptive title.
- `<body>` - Everything the user actually sees.

Save this as `index.html` in your module-1-html folder. Right-click the file in VS Code and select "Open with Live Server." You should see "Hello, world" in your browser.

### 1.3 Text elements

**Headings** create a document outline:

```html
<h1>Main page heading</h1>
<h2>Section heading</h2>
<h3>Subsection heading</h3>
<h4>Smaller heading</h4>
<h5>Even smaller</h5>
<h6>Smallest heading</h6>
```

Rules for headings:

- Use exactly one `<h1>` per page. It describes what the page is about.
- Do not skip levels. After `<h1>`, use `<h2>`. After `<h2>`, use `<h3>`. This creates a logical outline that screen readers can navigate.
- Headings are for structure, not for making text big. Use CSS for font sizes.

**Paragraphs:**

```html
<p>This is a paragraph of text. Browsers automatically add space between paragraphs.</p>
<p>This is a second paragraph.</p>
```

**Line breaks** inside a paragraph:

```html
<p>123 Main Street<br>Springfield, IL 62701</p>
```

Use `<br>` sparingly. It is for line breaks that are part of the content (addresses, poems), not for creating visual spacing.

**Text formatting:**

```html
<p>This is <strong>important</strong> and this is <em>emphasized</em>.</p>
<p>This is <b>bold</b> and this is <i>italic</i>.</p>
<p>The formula is H<sub>2</sub>O and x<sup>2</sup>.</p>
<p>This is <mark>highlighted</mark> text.</p>
<p><small>This is small print.</small></p>
<p><del>Deleted text</del> <ins>Inserted text</ins>.</p>
```

The difference between `<strong>` and `<b>` matters. `<strong>` means "this text has strong importance" (semantic). `<b>` means "make this bold" (presentation only). Use `<strong>` and `<em>` unless you specifically need visual styling without semantic weight.

**Blockquotes:**

```html
<blockquote cite="https://example.com/source">
  <p>The only way to do great work is to love what you do.</p>
</blockquote>
```

**Preformatted text and code:**

```html
<pre>
function hello() {
  console.log("Hello, world");
}
</pre>

<p>Use the <code>console.log()</code> function to print output.</p>
```

`<pre>` preserves whitespace and line breaks. `<code>` marks inline code. Use them together for code blocks.

### 1.4 Lists

**Unordered lists** (bullet points):

```html
<ul>
  <li>Apples</li>
  <li>Bananas</li>
  <li>Oranges</li>
</ul>
```

**Ordered lists** (numbered):

```html
<ol>
  <li>Preheat oven to 350°F</li>
  <li>Mix flour and sugar</li>
  <li>Bake for 30 minutes</li>
</ol>
```

You can change the numbering style with the `type` attribute or CSS `list-style-type`:

```html
<ol type="A">
  <li>First</li>
  <li>Second</li>
</ol>
```

**Description lists** (terms and definitions):

```html
<dl>
  <dt>HTML</dt>
  <dd>A markup language for structuring web content.</dd>
  <dt>CSS</dt>
  <dd>A stylesheet language for styling web content.</dd>
</dl>
```

**Nested lists** (lists inside lists):

```html
<ul>
  <li>Fruits
    <ul>
      <li>Apples</li>
      <li>Bananas</li>
    </ul>
  </li>
  <li>Vegetables
    <ul>
      <li>Carrots</li>
      <li>Spinach</li>
    </ul>
  </li>
</ul>
```

### 1.5 Links

Links are what make the web a web. The `<a>` element (anchor) creates a hyperlink:

```html
<a href="https://developer.mozilla.org">MDN Web Docs</a>
```

**Absolute vs. relative URLs:**

```html
<!-- Absolute: full URL, points to another site -->
<a href="https://example.com/about">About</a>

<!-- Relative: points to another page on your own site -->
<a href="about.html">About</a>
<a href="../index.html">Home</a>
<a href="/contact">Contact</a>
```

**Link targets:**

```html
<!-- Open in a new tab (use sparingly) -->
<a href="https://example.com" target="_blank" rel="noopener noreferrer">External link</a>
```

Always add `rel="noopener noreferrer"` when using `target="_blank"`. It prevents the new page from accessing `window.opener`, which is a security risk.

**Email and phone links:**

```html
<a href="mailto:hello@example.com">Send email</a>
<a href="mailto:hello@example.com?subject=Question&body=Hi">Email with subject</a>
<a href="tel:+15551234567">Call us</a>
```

**Anchor links** (jump to a section on the same page):

```html
<a href="#section-2">Jump to Section 2</a>

<!-- further down the page -->
<h2 id="section-2">Section 2</h2>
```

**Link states** (styled with CSS later):

- `:link` - unvisited link
- `:visited` - visited link
- `:hover` - mouse is over the link
- `:active` - link is being clicked
- `:focus` - link has keyboard focus

### 1.6 Images

```html
<img src="cat.jpg" alt="A gray cat sleeping on a stack of books" width="400" height="300">
```

**The `alt` attribute is not optional.** It serves three purposes:

1. Screen readers read it to blind users.
2. It displays if the image fails to load.
3. It helps search engines understand the image.

If the image is purely decorative (a background pattern, a divider), use an empty alt attribute:

```html
<img src="decoration.png" alt="">
```

This tells screen readers to skip it. Omitting `alt` entirely means screen readers may read the filename, which is worse.

**Image formats:**

- JPEG - photographs, complex images with many colors. Lossy compression.
- PNG - graphics with text, logos, transparency. Lossless.
- SVG - vector graphics, icons, illustrations. Scales to any size without pixelation.
- WebP - modern format, smaller files than JPEG and PNG. Good browser support.
- AVIF - even better compression. Newer, slightly less support.

**Responsive images:**

```html
<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1200.jpg 1200w"
  sizes="(max-width: 600px) 100vw, (max-width: 900px) 50vw, 800px"
  alt="A mountain landscape at sunset"
>
```

The browser picks the best image based on screen size and resolution. You do not need `srcset` for every image, but use it for large hero images or image-heavy pages.

**Figure and caption:**

```html
<figure>
  <img src="chart.png" alt="Bar chart showing quarterly revenue growth">
  <figcaption>Fig. 1: Revenue grew 12% year over year in Q3.</figcaption>
</figure>
```

### 1.7 Tables

Tables are for tabular data, not for page layout.

```html
<table>
  <caption>Monthly sales by product</caption>
  <thead>
    <tr>
      <th scope="col">Product</th>
      <th scope="col">January</th>
      <th scope="col">February</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Widgets</th>
      <td>120</td>
      <td>145</td>
    </tr>
    <tr>
      <th scope="row">Gadgets</th>
      <td>85</td>
      <td>92</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td>205</td>
      <td>237</td>
    </tr>
  </tfoot>
</table>
```

Key points:

- `<caption>` describes the table for screen readers. It goes right after the opening `<table>` tag.
- `<thead>`, `<tbody>`, `<tfoot>` group rows semantically. The browser can scroll `<tbody>` independently while keeping headers visible.
- Use `scope="col"` on header cells in `<thead>` and `scope="row"` on header cells in `<tbody>`. This tells screen readers which direction the header applies.
- Do not use tables for layout. That is a 1990s technique. Use CSS Grid or Flexbox.

**Spanning columns and rows:**

```html
<tr>
  <td colspan="2">This cell spans two columns</td>
</tr>
<tr>
  <td rowspan="2">This cell spans two rows</td>
  <td>Row 1, Column 2</td>
</tr>
<tr>
  <td>Row 2, Column 2</td>
</tr>
```

### 1.8 Forms

Forms are how users send data to your server. Even on the frontend, you need to understand them thoroughly.

**Basic form structure:**

```html
<form action="/submit" method="POST" novalidate>
  <!-- form controls go here -->
</form>
```

- `action` - the URL that receives the form data
- `method` - `GET` (data in URL, for searches) or `POST` (data in request body, for creating/updating)
- `novalidate` - disables browser's built-in validation (useful when you want JavaScript to handle it)

**Text inputs:**

```html
<label for="name">Full name</label>
<input type="text" id="name" name="name" required minlength="2" maxlength="100" placeholder="Jane Smith">
```

Always pair `<label>` with `<input>` using the `for` and `id` attributes. Clicking the label focuses the input. Screen readers read the label when the input is focused.

**All common input types:**

```html
<input type="email" name="email" placeholder="you@example.com">
<input type="password" name="password" minlength="8">
<input type="number" name="quantity" min="1" max="100" step="1">
<input type="date" name="birthdate">
<input type="tel" name="phone" pattern="[0-9]{3}-[0-9]{3}-[0-9]{4}">
<input type="url" name="website">
<input type="search" name="query">
<input type="color" name="favorite">
<input type="range" name="volume" min="0" max="100" value="50">
<input type="file" name="resume" accept=".pdf,.docx">
```

**Checkboxes and radio buttons:**

```html
<fieldset>
  <legend>Interests</legend>

  <input type="checkbox" id="coding" name="interests" value="coding" checked>
  <label for="coding">Coding</label>

  <input type="checkbox" id="design" name="interests" value="design">
  <label for="design">Design</label>
</fieldset>

<fieldset>
  <legend>Subscription plan</legend>

  <input type="radio" id="monthly" name="plan" value="monthly" checked>
  <label for="monthly">Monthly</label>

  <input type="radio" id="yearly" name="plan" value="yearly">
  <label for="yearly">Yearly</label>
</fieldset>
```

Checkboxes let you pick multiple options. Radio buttons let you pick exactly one (they share the same `name`). Always wrap related controls in a `<fieldset>` with a `<legend>`.

**Dropdowns:**

```html
<label for="country">Country</label>
<select id="country" name="country">
  <option value="">Select a country</option>
  <optgroup label="North America">
    <option value="us">United States</option>
    <option value="ca">Canada</option>
  </optgroup>
  <optgroup label="Europe">
    <option value="uk">United Kingdom</option>
    <option value="de">Germany</option>
  </optgroup>
</select>
```

**Textarea:**

```html
<label for="message">Message</label>
<textarea id="message" name="message" rows="5" maxlength="500"></textarea>
```

**Buttons:**

```html
<button type="submit">Submit form</button>
<button type="reset">Reset form</button>
<button type="button">Do something (JS handles it)</button>
```

Always specify `type`. A button without `type` inside a form defaults to `submit`, which can cause bugs.

**Grouping form fields:**

```html
<fieldset>
  <legend>Shipping address</legend>

  <div>
    <label for="street">Street</label>
    <input type="text" id="street" name="street">
  </div>

  <div>
    <label for="city">City</label>
    <input type="text" id="city" name="city">
  </div>

  <div>
    <label for="zip">ZIP code</label>
    <input type="text" id="zip" name="zip">
  </div>
</fieldset>
```

**HTML5 validation attributes:**

```html
<input type="text" required>
<input type="email" required>
<input type="password" minlength="8">
<input type="number" min="18" max="120">
<input type="text" pattern="[A-Z]{3}-[0-9]{4}">
```

The browser will prevent form submission and show an error message if validation fails. You can style these with the `:valid` and `:invalid` pseudo-classes in CSS.

### 1.9 Semantic HTML

Semantic elements describe what content is, not what it looks like. A `<nav>` could look like anything with CSS, but it tells browsers and assistive technology "this is navigation."

**Page structure elements:**

```html
<body>
  <header>
    <nav>
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h1>Article title</h1>
        <time datetime="2025-01-15">January 15, 2025</time>
      </header>

      <section>
        <h2>First section</h2>
        <p>Content...</p>
      </section>

      <section>
        <h2>Second section</h2>
        <p>More content...</p>
      </section>

      <footer>
        <p>Author: Jane Doe</p>
      </footer>
    </article>

    <aside>
      <h2>Related articles</h2>
      <ul>
        <li><a href="#">Article one</a></li>
        <li><a href="#">Article two</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2025 My Website</p>
  </footer>
</body>
```

What each means:

- `<header>` - Introductory content, usually contains a logo, navigation, and maybe a search bar. A page can have multiple headers (one for the page, one inside an article).
- `<nav>` - Major navigation blocks. Not every list of links needs `<nav>`, just the primary ones.
- `<main>` - The unique content of this page. Only one `<main>` per page.
- `<article>` - Self-contained content that makes sense on its own (a blog post, a news story, a product card).
- `<section>` - A thematic grouping of content, usually with its own heading. Use it when no more specific element fits.
- `<aside>` - Content tangentially related to the main content (sidebar, pullquote, related links).
- `<footer>` - Closing content for a page or section (copyright, contact info, related links).

**Why this matters:**

- Screen readers can jump directly to `<main>` or `<nav>`.
- Search engines understand your page structure better (better SEO).
- Other developers can read your markup and understand the page layout immediately.
- `<div>` and `<span>` still exist. They are generic containers with no semantic meaning. Use them when no semantic element fits.

**Other semantic elements:**

```html
<details>
  <summary>Click to expand</summary>
  <p>This content is hidden until the user clicks.</p>
</details>

<dialog open>
  <p>This is a modal dialog.</p>
  <button>Close</button>
</dialog>

<address>
  Contact the author at <a href="mailto:jane@example.com">jane@example.com</a>
</address>

<time datetime="2025-01-15T09:00:00">January 15, 2025 at 9:00 AM</time>

<p>The task is <progress value="70" max="100">70%</progress> complete.</p>

<p>Disk usage: <meter value="0.6" min="0" max="1">60%</meter></p>
```

### 1.10 Audio and video

```html
<video controls width="640" poster="thumbnail.jpg">
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  <track src="captions.vtt" kind="captions" srclang="en" label="English">
  <p>Your browser does not support HTML video. <a href="video.mp4">Download it</a>.</p>
</video>

<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
  <source src="audio.ogg" type="audio/ogg">
  <p>Your browser does not support HTML audio.</p>
</audio>
```

Attributes for `<video>`:

- `controls` - shows play/pause/volume controls
- `autoplay` - starts playing immediately (browsers block this unless muted)
- `muted` - mutes audio
- `loop` - replays when finished
- `poster` - image shown before the video plays

The `<track>` element adds captions or subtitles. The `.vtt` file (WebVTT format) contains timed text.

### 1.11 Iframes

An iframe embeds another HTML page inside your page:

```html
<iframe
  src="https://www.youtube.com/embed/video-id"
  width="560"
  height="315"
  title="Video tutorial: HTML basics"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope"
  allowfullscreen
></iframe>
```

Always include a `title` attribute on iframes for accessibility. Use `sandbox` attribute for security when embedding untrusted content:

```html
<iframe src="untrusted.html" sandbox="allow-scripts allow-same-origin"></iframe>
```

### 1.12 Meta tags and SEO

Meta tags in `<head>` affect how your page appears in search results and social media:

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Primary meta tags -->
  <title>Complete HTML Tutorial - Frontend Course</title>
  <meta name="description" content="A comprehensive HTML tutorial covering elements, forms, semantic markup, and accessibility. Part of the frontend development course.">

  <!-- Open Graph (Facebook, LinkedIn) -->
  <meta property="og:title" content="Complete HTML Tutorial">
  <meta property="og:description" content="A comprehensive HTML tutorial for beginners.">
  <meta property="og:image" content="https://example.com/og-image.jpg">
  <meta property="og:url" content="https://example.com/html-tutorial">
  <meta property="og:type" content="article">

  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Complete HTML Tutorial">
  <meta name="twitter:description" content="A comprehensive HTML tutorial for beginners.">
  <meta name="twitter:image" content="https://example.com/twitter-image.jpg">

  <!-- Favicon -->
  <link rel="icon" href="/favicon.ico" sizes="any">
  <link rel="icon" href="/icon.svg" type="image/svg+xml">
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">
</head>
```

### 1.13 Accessibility fundamentals

Accessibility (a11y) means making your site usable by people with disabilities. It is not optional - it is part of the job.

**Core principles (WCAG's POUR):**

- **Perceivable** - Users can perceive the content (text alternatives for images, captions for video, sufficient color contrast).
- **Operable** - Users can operate the interface (keyboard navigation, enough time to read, no seizure-inducing content).
- **Understandable** - Users can understand the content (readable text, predictable behavior, input assistance).
- **Robust** - Content works with assistive technologies (valid HTML, proper ARIA when needed).

**Practical checklist for every page:**

1. **Heading hierarchy** - One `<h1>`, logical nesting, no skipped levels.
2. **Alt text** - Every `<img>` has `alt` (descriptive or empty for decorative).
3. **Labels** - Every form input has a `<label>` connected with `for`/`id`.
4. **Keyboard** - Every interactive element is reachable and operable with Tab/Enter/Escape.
5. **Focus indicators** - Never remove the focus outline (`outline: none`) without replacing it with something visible.
6. **Color contrast** - Text meets WCAG AA minimum (4.5:1 for normal text, 3:1 for large text). Use a contrast checker.
7. **ARIA when needed** - Use ARIA attributes only when HTML semantics are not enough. Bad ARIA is worse than no ARIA.

**ARIA examples:**

```html
<!-- A button that is just an icon -->
<button aria-label="Close dialog">
  <svg><!-- X icon --></svg>
</button>

<!-- Dynamic content region -->
<div aria-live="polite" aria-atomic="true">
  <!-- Screen readers will announce changes here -->
</div>

<!-- Tab panel -->
<div role="tablist">
  <button role="tab" aria-selected="true" aria-controls="panel-1">Tab 1</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2">Tab 2</button>
</div>
<div role="tabpanel" id="panel-1">Content for tab 1</div>
<div role="tabpanel" id="panel-2" hidden>Content for tab 2</div>
```

**Skip navigation link:**

```html
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  <header>...</header>
  <main id="main-content">...</main>
</body>
```

With CSS:

```css
.skip-link {
  position: absolute;
  top: -100%;
  left: 0;
  background: #000;
  color: #fff;
  padding: 8px;
  z-index: 100;
}

.skip-link:focus {
  top: 0;
}
```

This lets keyboard users skip the navigation and jump straight to the content. It is invisible until focused.

### Exercise 1: Personal homepage

Create an `index.html` file with:

- Proper HTML5 document structure
- A header with your name and a navigation with links to sections on the page (Home, About, Contact)
- An "About" section with a paragraph about yourself and a list of your skills
- A "Projects" section with three project cards (use `<article>`), each with a title, description, and image
- A contact form with name, email, subject dropdown, message textarea, and submit button
- A footer with copyright and social links
- Semantic elements throughout (no `<div>` where a semantic element fits)
- All images have `alt` text
- All form inputs have labels
- Validates at validator.w3.org with no errors

### Project 1: Multi-page business site

Build a website for a fictional small business (coffee shop, bookstore, gym, whatever). Requirements:

**Pages (4 minimum):**

1. Home - hero section with tagline and call-to-action button, three feature/service cards, testimonial blockquote
2. About - company history, team member profiles with photos, timeline of milestones
3. Menu/Services - a table of offerings with descriptions and prices
4. Contact - address with embedded Google Map (iframe), contact form, hours of operation in a table

**Technical requirements:**

- Consistent navigation across all pages
- Semantic HTML throughout
- All images have appropriate `alt` text and `srcset` for responsive loading
- Forms have proper labels, fieldsets, legends, and HTML5 validation
- Footer with address, quick links, and social media links
- Each page has a unique, descriptive `<title>` and meta description
- Skip navigation link on every page
- Validates with zero errors

## Module 2: CSS

CSS (Cascading Style Sheets) controls the visual presentation of HTML. It handles layout, colors, typography, spacing, animation, and responsive behavior.

### 2.1 How CSS works

The browser processes CSS in three steps:

1. **Parse** - read the CSS and resolve any syntax errors
2. **Cascade** - determine which rules apply to each element based on origin, specificity, and source order
3. **Inherit** - pass down inheritable properties (like `color` and `font-family`) from parent to child

**The cascade** is the "C" in CSS. When multiple rules target the same element and property, the browser decides which wins based on:

1. **Origin and importance** - User-agent (browser default) < Author (your CSS) < Author `!important` < User `!important`
2. **Specificity** - More specific selectors override less specific ones
3. **Source order** - Later rules override earlier ones when specificity is equal

### 2.2 Adding CSS to a page

**External stylesheet (preferred for everything):**

```html
<link rel="stylesheet" href="styles.css">
```

In `styles.css`:

```css
body {
  font-family: system-ui, sans-serif;
  line-height: 1.6;
  color: #1a1a1a;
}
```

**Internal stylesheet (for single-page overrides or quick demos):**

```html
<style>
  .hero {
    background: linear-gradient(to right, #0066cc, #0099ff);
  }
</style>
```

**Inline style (avoid; only use when the style is truly dynamic and set by JavaScript):**

```html
<p style="color: red;">Emergency notice</p>
```

### 2.3 Selectors

Selectors are how you target elements. Understanding them is the foundation of CSS.

**Basic selectors:**

```css
/* Universal selector (use sparingly) */
* {
  box-sizing: border-box;
}

/* Type selector */
p {
  margin-bottom: 1rem;
}

/* Class selector (most common) */
.card {
  border: 1px solid #ddd;
  border-radius: 8px;
}

/* ID selector (avoid for styling; use for JS targets and fragment links) */
#main-navigation {
  position: sticky;
  top: 0;
}

/* Attribute selector */
input[type="email"] {
  border-color: #0066cc;
}

a[href^="https"]::after {
  content: " ↗";
}

a[href$=".pdf"]::before {
  content: "📄 ";
}

/* Grouping selector */
h1, h2, h3 {
  font-family: 'Georgia', serif;
}
```

**Combinators:**

```css
/* Descendant: any <p> inside <article>, at any depth */
article p {
  line-height: 1.8;
}

/* Child: <a> that is a direct child of <nav> */
nav > a {
  padding: 8px 16px;
}

/* Adjacent sibling: <p> immediately after <h2> */
h2 + p {
  margin-top: 0;
}

/* General sibling: any <p> after <h2> */
h2 ~ p {
  color: #555;
}
```

**Pseudo-classes:**

```css
/* Link states */
a:link { color: #0066cc; }
a:visited { color: #551a8b; }
a:hover { text-decoration: underline; }
a:active { color: #cc0000; }
a:focus { outline: 2px solid #0066cc; outline-offset: 2px; }

/* Form states */
input:focus { border-color: #0066cc; box-shadow: 0 0 0 3px rgba(0,102,204,0.2); }
input:disabled { background: #f5f5f5; cursor: not-allowed; }
input:invalid { border-color: #cc0000; }
input:valid { border-color: #00cc66; }
input:required { border-left: 3px solid #0066cc; }
input:optional { border-left: 3px solid #ccc; }
input:checked + label { font-weight: bold; }

/* Structural pseudo-classes */
li:first-child { margin-top: 0; }
li:last-child { margin-bottom: 0; }
li:nth-child(odd) { background: #f9f9f9; }
li:nth-child(even) { background: #fff; }
li:nth-child(3n) { border-bottom: 2px solid #0066cc; }

/* :not() pseudo-class */
button:not(.primary) {
  background: transparent;
  border: 1px solid #ccc;
}

/* :has() (modern, check support) */
.card:has(img) {
  padding-top: 0;
}

label:has(+ input:invalid) {
  color: #cc0000;
}
```

**Pseudo-elements:**

```css
/* Before and after (content injection) */
.quote::before {
  content: "“";
  font-size: 2em;
  color: #ccc;
}

.quote::after {
  content: "”";
}

a[target="_blank"]::after {
  content: " (external)";
  font-size: 0.8em;
  color: #666;
}

/* First line and first letter */
p::first-line {
  font-weight: bold;
}

p::first-letter {
  font-size: 3em;
  float: left;
  line-height: 0.8;
  margin-right: 4px;
}

/* Selection */
::selection {
  background: #0066cc;
  color: #fff;
}

/* Placeholder */
input::placeholder {
  color: #999;
  font-style: italic;
}

/* Marker (list bullets) */
li::marker {
  color: #0066cc;
}
```

### 2.4 Specificity in detail

Specificity is a point system:

```
inline styles:   1,0,0,0
ID selectors:    0,1,0,0
class/attr/psuedo: 0,0,1,0
type/element:    0,0,0,1
```

Examples:

```css
p                        /* 0,0,0,1 */
.card                    /* 0,0,1,0 */
nav > a                  /* 0,0,0,2 */
#header .nav a           /* 0,1,1,1 */
<p style="color: red">   /* 1,0,0,0 (inline) */
```

Higher number wins. When tied, later rule wins.

**Managing specificity:**

- Prefer classes for styling. IDs create unnecessarily high specificity.
- Avoid `!important` unless you are overriding third-party styles and have no other option.
- Avoid deep nesting (`.header .nav .list .item a`). It is fragile and hard to override.
- Use BEM or a similar naming convention to keep specificity flat.

### 2.5 Inheritance and default values

Some properties inherit from parent elements. Others do not.

**Inherited properties:**
`color`, `font-family`, `font-size`, `font-weight`, `line-height`, `text-align`, `visibility`, `cursor`

**Non-inherited properties:**
`margin`, `padding`, `border`, `background`, `width`, `height`, `position`, `display`

You can force inheritance:

```css
a {
  color: inherit;  /* Links will use the parent's text color */
}
```

You can reset to defaults:

```css
button {
  all: unset;         /* Strips all styles */
  cursor: pointer;    /* Then add back what you want */
}
```

Three reset keywords:

- `initial` - the property's initial value as defined in the CSS spec
- `inherit` - the parent's computed value
- `unset` - `inherit` for inherited properties, `initial` for non-inherited
- `revert` - the browser's default stylesheet value

### 2.6 The box model

Every element is a rectangular box. From outside in:

```
margin
  border
    padding
      content
```

```css
.box {
  /* Content dimensions */
  width: 300px;
  height: 200px;

  /* Padding (inside the border) */
  padding: 20px;              /* all sides */
  padding: 10px 20px;         /* top/bottom, left/right */
  padding: 10px 20px 15px;    /* top, left/right, bottom */
  padding: 10px 15px 20px 25px; /* top, right, bottom, left (clockwise) */

  /* Border */
  border: 2px solid #333;
  border-width: 2px;
  border-style: solid;
  border-color: #333;
  border-radius: 8px;          /* rounded corners */
  border-radius: 50%;          /* circle (if width = height) */

  /* Margin (outside the border) */
  margin: 20px;
  margin: 0 auto;              /* center block elements horizontally */
}
```

**box-sizing:**

By default, `width` only sets the content width. Padding and border add to it:

```css
/* Default: total width = 300px + 40px padding + 4px border = 344px */
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
}

/* border-box: total width = 300px (includes padding and border) */
.box {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
}
```

Almost every project starts with:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

This makes layout math predictable.

**Margin collapsing:**

Vertical margins of adjacent elements collapse into the larger margin, not sum:

```css
p { margin-bottom: 20px; }
h2 { margin-top: 30px; }
/* Space between them is 30px, not 50px */
```

Margins only collapse vertically, not horizontally. Padding never collapses. This only affects block elements in normal flow (not flex or grid children).

**Display types and the box model:**

- `display: block` - Takes full width, respects `width`/`height`/`margin`/`padding` on all sides. Creates line break before and after. (Examples: `<div>`, `<p>`, `<h1>`, `<section>`)
- `display: inline` - Flows with text. `width`/`height` are ignored. `margin` and `padding` only affect horizontal spacing (vertical padding shows visually but does not affect layout). (Examples: `<span>`, `<a>`, `<strong>`)
- `display: inline-block` - Flows inline but respects `width`/`height` and vertical margins. Useful for buttons and card-like items in a row.

### 2.7 Units

**Absolute units:**

- `px` - Pixels. Your most-used unit. Not actually a physical pixel on high-DPI screens, but a reference pixel.
- `pt`, `cm`, `mm`, `in` - Physical units. Avoid on screen, useful in print stylesheets.

**Relative units:**

- `rem` - Relative to the root element's font size. If `<html>` font-size is 16px, `2rem` = 32px. Use this for typography and spacing.
- `em` - Relative to the *current* element's font size. Compounds when nested. Use for spacing that should scale with the element's own text size (like `padding` on a button).
- `%` - Relative to the parent. `width: 50%` is half the parent's width. `line-height: 150%` sets line height relative to the element's font size (but percentages inherit differently than unitless values).
- `vw` / `vh` - 1% of viewport width/height. `100vw` is full viewport width. Useful for full-screen sections. Watch out for mobile browsers where the address bar changes `vh`.
- `vmin` / `vmax` - 1% of the smaller/larger viewport dimension.
- `ch` - Width of the `0` character in the current font. Useful for setting max-width on text content (`max-width: 65ch` for readable line length).
- `fr` - Fractional unit, only in CSS Grid. `1fr` takes one share of available space.

**Unit recommendations:**

- Typography: `rem`
- Spacing: `rem` or `px` (preference, be consistent)
- Layout widths: `%`, `vw`, or `ch`
- Media queries: `em` (most consistent across browsers)
- Never use `px` for font-size (overrides user preferences)

### 2.8 Colors

**Formats:**

```css
/* Named colors (use only for quick prototypes) */
color: red;
color: rebeccapurple;

/* Hex (most common) */
color: #333333;
color: #333;           /* shorthand: each digit is doubled */
color: #333333ff;      /* with alpha channel */
color: #333f;

/* RGB and RGBA */
color: rgb(51, 51, 51);
color: rgba(51, 51, 51, 0.5);

/* HSL and HSLA (more intuitive for adjustments) */
color: hsl(0, 0%, 20%);
color: hsla(0, 0%, 20%, 0.5);

/* Modern syntax (no commas, optional alpha) */
color: rgb(51 51 51 / 0.5);
color: hsl(0 0% 20% / 0.5);
```

HSL is often easier to reason about:

- Hue: 0-360 (0=red, 120=green, 240=blue)
- Saturation: 0% (gray) to 100% (full color)
- Lightness: 0% (black) to 100% (white), 50% is the pure color

**CurrentColor:**

```css
.icon {
  fill: currentColor;  /* Matches the element's text color */
}
```

**System colors (respect dark mode automatically):**

```css
.card {
  background: Canvas;
  color: CanvasText;
  border: 1px solid ButtonBorder;
}
```

### 2.9 Typography

**Font family:**

```css
body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, sans-serif;
}
```

The browser tries fonts left to right. The last value is a generic family (`serif`, `sans-serif`, `monospace`, `cursive`, `system-ui`). Always include a generic fallback.

**Web fonts:**

```html
<!-- Google Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
```

For performance, preconnect to the font origins. Use `font-display: swap` so text shows immediately in a fallback font while the web font loads.

**Font properties:**

```css
body {
  font-family: 'Inter', sans-serif;
  font-size: 1rem;           /* base size, usually 16px */
  font-weight: 400;          /* 400=normal, 700=bold */
  font-style: normal;        /* normal, italic, oblique */
  line-height: 1.6;          /* unitless is best: multiplies font-size */
  letter-spacing: 0.01em;
  word-spacing: 0.05em;
  text-align: left;          /* left, center, right, justify */
  text-decoration: none;     /* none, underline, line-through */
  text-transform: none;      /* uppercase, lowercase, capitalize */
}
```

**Why use unitless line-height:**

```css
/* Good: line height scales with font size */
body { line-height: 1.6; }

/* Bad: line height is fixed, can overlap at larger sizes */
h1 { line-height: 26px; }
```

**Responsive typography with clamp():**

```css
h1 {
  font-size: clamp(1.5rem, 4vw, 3rem);
  /* Minimum 1.5rem, scales with viewport, maximum 3rem */
}
```

### 2.10 Backgrounds

```css
.hero {
  /* Solid color */
  background-color: #0066cc;

  /* Image */
  background-image: url('hero.jpg');

  /* Gradient */
  background-image: linear-gradient(to right, #0066cc, #0099ff);
  background-image: radial-gradient(circle, #0066cc, #003399);
  background-image: conic-gradient(from 45deg, red, yellow, green, blue, red);

  /* Multiple backgrounds (layered, first on top) */
  background-image:
    url('overlay.png'),
    linear-gradient(to bottom, rgba(0,0,0,0.3), rgba(0,0,0,0.7)),
    url('hero.jpg');

  /* Positioning and sizing */
  background-position: center;
  background-size: cover;         /* cover, contain, or specific size */
  background-repeat: no-repeat;
  background-attachment: fixed;   /* parallax effect */

  /* Shorthand */
  background: #0066cc url('hero.jpg') center / cover no-repeat;
}
```

### 2.11 Styling text and content

**Text overflow:**

```css
.ellipsis {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.multiline-ellipsis {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

**Columns:**

```css
article {
  column-count: 2;
  column-gap: 2rem;
  column-rule: 1px solid #ddd;
}
```

**Lists:**

```css
ul {
  list-style-type: square;
  list-style-position: inside;   /* or outside */
  list-style-image: url('bullet.svg');
}

/* Remove bullets entirely */
nav ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
```

### 2.12 Flexbox

Flexbox is for one-dimensional layouts. You choose a direction (row or column) and distribute items along it.

**Flex container properties:**

```css
.container {
  display: flex;

  /* Direction */
  flex-direction: row;              /* row (default) | row-reverse | column | column-reverse */

  /* Wrapping */
  flex-wrap: nowrap;                /* nowrap (default) | wrap | wrap-reverse */

  /* Shorthand for direction + wrap */
  flex-flow: row wrap;

  /* Alignment along main axis */
  justify-content: flex-start;      /* flex-start | flex-end | center | space-between | space-around | space-evenly */

  /* Alignment along cross axis */
  align-items: stretch;             /* stretch (default) | flex-start | flex-end | center | baseline */

  /* Alignment of wrapped lines */
  align-content: stretch;           /* stretch | flex-start | flex-end | center | space-between | space-around */

  /* Gap between items */
  gap: 16px;                        /* row-gap column-gap */
  row-gap: 16px;
  column-gap: 24px;
}
```

**Flex item properties:**

```css
.item {
  /* Growth factor (how much of available space to take) */
  flex-grow: 0;       /* default: don't grow */

  /* Shrink factor (how much to shrink when space is tight) */
  flex-shrink: 1;     /* default: shrink if needed */

  /* Base size before growing/shrinking */
  flex-basis: auto;   /* default: natural size */

  /* Shorthand: grow shrink basis */
  flex: 0 1 auto;     /* default */
  flex: 1;            /* grow and shrink equally (equivalent to 1 1 0) */
  flex: 1 0 200px;    /* start at 200px, grow, don't shrink */

  /* Override container's align-items for this item */
  align-self: auto;   /* auto | flex-start | flex-end | center | baseline | stretch */

  /* Control visual order (use sparingly; affects tab order) */
  order: 0;
}
```

**Common Flexbox patterns:**

```css
/* Centered content */
.centered {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Sticky footer */
body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

main {
  flex: 1;  /* pushes footer to bottom */
}

/* Navigation with logo left, items right */
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Card grid with equal height columns */
.card-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
}

.card {
  flex: 1 1 300px;  /* minimum 300px, grow and shrink */
}

/* Media object (image left, text right) */
.media {
  display: flex;
  align-items: flex-start;
  gap: 16px;
}

.media-body {
  flex: 1;
}
```

### 2.13 CSS Grid

Grid is for two-dimensional layouts. Define rows and columns, then place items into them.

**Grid container properties:**

```css
.container {
  display: grid;

  /* Define columns */
  grid-template-columns: 200px 1fr 1fr;     /* three columns */
  grid-template-columns: repeat(3, 1fr);    /* three equal columns */
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));  /* responsive grid */

  /* Define rows */
  grid-template-rows: auto 1fr auto;        /* header, content, footer */
  grid-template-rows: repeat(4, 200px);

  /* Gap */
  gap: 24px;
  row-gap: 24px;
  column-gap: 16px;

  /* Alignment */
  justify-items: stretch;     /* horizontal alignment of items within their cells */
  align-items: stretch;       /* vertical alignment */
  place-items: center;        /* shorthand: align-items justify-items */

  justify-content: start;     /* horizontal alignment of the whole grid */
  align-content: start;       /* vertical alignment of the whole grid */
  place-content: center;

  /* Auto-sizing for implicit rows/columns */
  grid-auto-rows: minmax(100px, auto);
  grid-auto-columns: 200px;

  /* Flow direction for auto-placed items */
  grid-auto-flow: row;        /* row (default) | column | dense */
}
```

**Grid item properties:**

```css
.item {
  /* Placement by line numbers */
  grid-column-start: 1;
  grid-column-end: 3;         /* spans two columns */
  grid-column: 1 / 3;         /* shorthand */
  grid-column: 1 / span 2;    /* span syntax */

  grid-row-start: 2;
  grid-row-end: 4;
  grid-row: 2 / 4;

  /* Shorthand for both */
  grid-area: 2 / 1 / 4 / 3;   /* row-start / col-start / row-end / col-end */

  /* Override container alignment */
  justify-self: stretch;
  align-self: stretch;
  place-self: center;
}
```

**Named grid areas:**

```css
.page {
  display: grid;
  grid-template-areas:
    "header  header  header"
    "sidebar content content"
    "sidebar footer  footer";
  grid-template-columns: 250px 1fr 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}

header  { grid-area: header; }
aside   { grid-area: sidebar; }
main    { grid-area: content; }
footer  { grid-area: footer; }
```

**Common Grid patterns:**

```css
/* Auto-fit responsive cards (no media query needed) */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24px;
}

/* Holy grail layout */
.holy-grail {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}

/* Overlapping elements */
.overlap {
  display: grid;
  grid-template-areas: "stack";
}

.overlap > * {
  grid-area: stack;
}

/* The second child will overlay the first */
```

**Flexbox vs. Grid: when to use which:**

- Flexbox: one-dimensional (a row of buttons, a navbar, centering a single item)
- Grid: two-dimensional (a full page layout, a card grid with aligned rows and columns)
- They work together. A grid item can itself be a flex container.

### 2.14 Positioning

```css
/* Static (default, normal document flow) */
position: static;

/* Relative: offset from normal position, leaves a gap */
position: relative;
top: 10px;
left: 20px;

/* Absolute: removed from flow, positioned relative to nearest positioned ancestor */
position: absolute;
top: 0;
right: 0;

/* Fixed: removed from flow, positioned relative to viewport */
position: fixed;
bottom: 20px;
right: 20px;

/* Sticky: behaves like relative until it hits a scroll threshold, then becomes fixed */
position: sticky;
top: 0;
z-index: 10;
```

**z-index:**

Controls stacking order of positioned elements. Higher values appear on top. Only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`) and flex/grid children.

```css
.modal-overlay {
  position: fixed;
  inset: 0;              /* shorthand: top: 0; right: 0; bottom: 0; left: 0; */
  background: rgba(0, 0, 0, 0.5);
  z-index: 100;
}

.modal-content {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 101;
}
```

### 2.15 Transforms

Transforms move, rotate, scale, and skew elements without affecting document flow:

```css
.element {
  /* Translate (move) */
  transform: translateX(20px);
  transform: translateY(-10px);
  transform: translate(20px, -10px);

  /* Scale */
  transform: scale(1.2);            /* 120% size */
  transform: scale(1.2, 0.8);      /* horizontal, vertical */

  /* Rotate */
  transform: rotate(45deg);
  transform: rotate(0.25turn);

  /* Skew */
  transform: skewX(10deg);
  transform: skew(10deg, 5deg);

  /* Multiple transforms (read right-to-left) */
  transform: translateX(20px) rotate(45deg) scale(1.2);

  /* Transform origin (the point it transforms around) */
  transform-origin: center;         /* default */
  transform-origin: top left;
  transform-origin: 50% 50%;
}
```

Transforms are GPU-accelerated. For animations, prefer `transform` and `opacity` - they only trigger compositing, not layout or paint.

### 2.16 Transitions

Transitions animate between two states:

```css
.button {
  background: #0066cc;
  transform: scale(1);
  transition-property: background, transform;
  transition-duration: 0.2s, 0.1s;
  transition-timing-function: ease, ease-out;
  transition-delay: 0s;

  /* Shorthand: property duration timing-function delay */
  transition: background 0.2s ease, transform 0.1s ease-out;
}

.button:hover {
  background: #0052a3;
  transform: scale(1.05);
}
```

**Timing functions:**

- `ease` - slow start, fast middle, slow end (default)
- `linear` - constant speed
- `ease-in` - slow start
- `ease-out` - slow end
- `ease-in-out` - slow start and end
- `cubic-bezier(0.1, 0.7, 0.3, 1.0)` - custom curve

**What can be transitioned:**

- `opacity`, `color`, `background-color`, `transform`, `width`, `height`, `margin`, `padding`, `border`, `box-shadow`, `filter`
- Cannot transition: `display`, `position`, `font-family`, `background-image` (use `opacity` crossfade instead)

### 2.17 Animations

For anything more complex than a simple hover transition:

```css
/* Define the animation */
@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Or with percentage keyframes */
@keyframes pulse {
  0%   { transform: scale(1); }
  50%  { transform: scale(1.05); }
  100% { transform: scale(1); }
}

/* Apply it */
.element {
  animation-name: slideIn;
  animation-duration: 0.4s;
  animation-timing-function: ease-out;
  animation-delay: 0.1s;
  animation-iteration-count: 1;       /* or infinite */
  animation-direction: normal;        /* normal, reverse, alternate, alternate-reverse */
  animation-fill-mode: backwards;     /* none, forwards, backwards, both */
  animation-play-state: running;      /* running, paused */

  /* Shorthand: name duration timing-function delay iteration-count direction fill-mode */
  animation: slideIn 0.4s ease-out 0.1s 1 normal backwards;
}

.element:hover {
  animation-play-state: paused;
}
```

**Performance rules:**

- Animate `transform` and `opacity` only (they skip layout and paint)
- Avoid animating `width`, `height`, `top`, `left`, `margin`, `padding` (trigger layout recalculations)
- Use `will-change` to hint to the browser (but sparingly):

```css
.slide-element {
  will-change: transform;
}
```

- Respect `prefers-reduced-motion`:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### 2.18 Responsive design

Responsive design makes your site work on any screen size.

**Viewport meta tag (required):**

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Media queries:**

```css
/* Mobile-first approach: base styles are for small screens */

/* Tablet: 768px and up */
@media (min-width: 768px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop: 1024px and up */
@media (min-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(3, 1fr);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
  }
}

/* Large desktop */
@media (min-width: 1440px) {
  .container {
    max-width: 1320px;
  }
}
```

Always use `min-width` (mobile-first), not `max-width` (desktop-first). Mobile-first means your base CSS handles phones, and media queries add complexity for larger screens. It produces less code and is easier to maintain.

**Media query features:**

```css
/* Width and height */
@media (min-width: 768px) { }
@media (max-width: 767px) { }
@media (min-height: 600px) { }

/* Orientation */
@media (orientation: landscape) { }
@media (orientation: portrait) { }

/* Resolution (high-DPI screens) */
@media (min-resolution: 2dppx) { }

/* Hover capability */
@media (hover: hover) {
  /* Device has a hover-capable pointer (mouse) */
  .card:hover { transform: translateY(-4px); }
}

@media (hover: none) {
  /* Device has no hover (touchscreen) */
  .card:active { transform: scale(0.98); }
}

/* Pointer accuracy */
@media (pointer: fine) {
  /* Precise pointer (mouse, stylus) */
}

@media (pointer: coarse) {
  /* Touchscreen: make hit targets bigger */
  button { min-height: 44px; min-width: 44px; }
}

/* Color scheme */
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1a1a1a;
    --text: #f0f0f0;
  }
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) { }

/* Combine queries */
@media (min-width: 768px) and (hover: hover) { }
@media (min-width: 768px), (orientation: landscape) { }
```

**Responsive images (revisited):**

```html
<!-- Resolution switching (different sizes, same crop) -->
<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1200.jpg 1200w"
  sizes="(max-width: 600px) 100vw, (max-width: 900px) 50vw, 800px"
  alt="Description"
>

<!-- Art direction (different crops at different sizes) -->
<picture>
  <source media="(max-width: 600px)" srcset="photo-cropped-400.jpg">
  <source media="(max-width: 900px)" srcset="photo-medium-800.jpg">
  <img src="photo-full-1200.jpg" alt="Description">
</picture>
```

**Responsive typography:**

```css
html {
  font-size: clamp(16px, 1vw + 14px, 20px);
}

h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}
```

**Container queries (modern, check browser support):**

```css
.card-container {
  container-type: inline-size;
  container-name: card;
}

@container card (min-width: 400px) {
  .card {
    display: flex;
    flex-direction: row;
  }
}
```

Container queries style elements based on their container's size, not the viewport. This makes reusable components truly self-contained.

### 2.19 Custom properties (CSS variables)

```css
/* Define in :root for global scope */
:root {
  --color-primary: #0066cc;
  --color-primary-hover: #0052a3;
  --color-text: #1a1a1a;
  --color-text-light: #666666;
  --color-bg: #ffffff;
  --color-bg-offset: #f5f5f5;
  --color-border: #e0e0e0;
  --color-error: #cc0000;
  --color-success: #00aa55;

  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 48px;
  --spacing-2xl: 96px;

  --font-sans: 'Inter', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.1);
  --shadow-lg: 0 10px 15px rgba(0,0,0,0.1);
}

/* Use them everywhere */
.button {
  background: var(--color-primary);
  color: white;
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--radius-md);
  font-family: var(--font-sans);
}

.button:hover {
  background: var(--color-primary-hover);
}

/* Override for a section */
.dark-section {
  --color-bg: #1a1a1a;
  --color-text: #f0f0f0;
  background: var(--color-bg);
  color: var(--color-text);
}

/* Fallback values */
color: var(--custom-color, #0066cc);

/* Computed values */
padding: calc(var(--spacing-md) * 2);
```

Custom properties cascade. You can override them at any level of the DOM, and everything inside that element gets the new value. This is how theming works.

### 2.20 CSS methodologies

**BEM (Block Element Modifier):**

```css
/* Block */
.card { }

/* Element */
.card__title { }
.card__image { }
.card__body { }

/* Modifier */
.card--featured { }
.card__title--large { }
```

```html
<div class="card card--featured">
  <img class="card__image" src="..." alt="...">
  <h3 class="card__title card__title--large">Title</h3>
  <p class="card__body">Content</p>
</div>
```

BEM keeps specificity flat (all single classes) and makes it obvious what depends on what.

**Utility-first (Tailwind approach):**

```html
<button class="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-4 rounded-lg shadow-md">
  Submit
</button>
```

You do not need Tailwind to use this approach; you can write your own utilities.

**When to use which:**

- BEM: component libraries, large teams, projects where HTML and CSS are maintained separately
- Utility-first: rapid prototyping, projects where HTML and styling are colocated (React/Vue components)
- Most real projects use a mix

### 2.21 CSS organization

A typical project structure:

```
styles/
  reset.css          /* Box-sizing, margin/padding reset */
  variables.css      /* Custom properties */
  base.css           /* Body, typography defaults */
  layout.css         /* Header, footer, grid containers */
  components/
    button.css
    card.css
    form.css
    modal.css
    navigation.css
  utilities.css      /* .visually-hidden, .text-center, etc. */
  main.css           /* @import all the above (or use a build tool) */
```

**Reset/base styles:**

```css
/* Minimal reset */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

img,
picture,
video,
canvas,
svg {
  display: block;
  max-width: 100%;
}

input,
button,
textarea,
select {
  font: inherit;
}

/* Base typography */
html {
  font-size: 100%;  /* respect user's browser font size setting */
  -webkit-text-size-adjust: 100%;
  scroll-behavior: smooth;
}

body {
  min-height: 100vh;
  line-height: 1.6;
  text-rendering: optimizeSpeed;
}

/* Utility for screen-reader-only content */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

### 2.22 Print styles

```css
@media print {
  /* Hide non-essential elements */
  nav, footer, .advertisement, .no-print {
    display: none;
  }

  /* Ensure text is readable on paper */
  body {
    font-size: 12pt;
    line-height: 1.5;
    color: #000;
    background: #fff;
  }

  /* Show full URLs for links */
  a[href]::after {
    content: " (" attr(href) ")";
    font-size: 0.8em;
    color: #666;
  }

  /* Don't show URL for internal links or javascript */
  a[href^="#"]::after,
  a[href^="javascript:"]::after {
    content: none;
  }

  /* Avoid page breaks inside important elements */
  h2, h3, figure, table {
    break-inside: avoid;
  }

  /* Start new page before major sections */
  section {
    break-before: page;
  }

  /* Ensure images fit */
  img {
    max-width: 100% !important;
  }
}
```

Add print stylesheets with `media="print"`:

```html
<link rel="stylesheet" href="print.css" media="print">
```

### Exercise 2: Style the personal homepage

Take the HTML from Exercise 1 and create a stylesheet. Requirements:

- Mobile-first responsive layout (works on 375px phones through 1440px desktops)
- Custom properties for colors, spacing, and typography
- Flexbox or Grid for the main layout
- Card grid for the project cards (responsive, auto-fit)
- Styled form with visible focus states, hover effects, and validation states
- Sticky navigation
- Smooth hover transitions on interactive elements
- Proper print stylesheet
- No layout breakpoints below 375px
- Use BEM naming for all custom classes

### Project 2: Landing page

Build a complete landing page for a product or service.

**Requirements:**

- Hero section with heading, subheading, call-to-action button, and background image/gradient
- Feature section with 3-6 cards in a responsive grid
- Testimonial section with quotes
- Pricing section (3 tiers, side by side on desktop, stacked on mobile)
- Contact form with validation styles
- Footer with links and newsletter signup
- Smooth scroll between sections
- Fully responsive (mobile, tablet, desktop)
- Custom properties for consistent theming
- Hover and focus states on all interactive elements
- Reduced motion support
- Print stylesheet
- CSS validates with no errors

## Module 3: JavaScript

JavaScript is a programming language that runs in the browser. It lets you respond to user actions, modify the page after it loads, fetch data from servers, and build complex interactive applications.

### 3.1 Programming fundamentals

Before DOM manipulation, you need the language itself.

#### 3.1.1 Variables and constants

```javascript
// let: can be reassigned
let score = 0;
score = 10;
score += 5;

// const: cannot be reassigned
const name = "Ada";
// name = "Grace";  // Error!

// NEVER use var. It has function scope and hoists in unexpected ways.
```

Use `const` by default. Use `let` only when you know the value will change. This makes your code easier to reason about.

#### 3.1.2 Data types

```javascript
// String
const message = "Hello, world";
const name = 'Ada';
const template = `Hello, ${name}`;   // template literal (backticks)
const multiline = `Line 1
Line 2
Line 3`;

// Number
const integer = 42;
const float = 3.14;
const negative = -10;
const notANumber = NaN;              // typeof NaN === "number" (weird but true)
const infinity = Infinity;

// Boolean
const isActive = true;
const isComplete = false;

// Null (intentionally empty)
const data = null;

// Undefined (not assigned)
let thing;
console.log(thing);  // undefined

// Object
const person = {
  name: "Ada",
  age: 28,
  isAdmin: true,
};

// Array
const fruits = ["apple", "banana", "orange"];

// Check types
typeof "hello";     // "string"
typeof 42;          // "number"
typeof true;        // "boolean"
typeof null;        // "object" (historical bug)
typeof undefined;   // "undefined"
typeof [];          // "object"
typeof {};          // "object"
```

#### 3.1.3 Operators

```javascript
// Arithmetic
2 + 2;        // 4
5 - 3;        // 2
4 * 3;        // 12
10 / 3;       // 3.333...
10 % 3;       // 1 (remainder/modulo)
2 ** 3;       // 8 (exponent)

// Assignment
let x = 5;
x += 2;       // x = x + 2 (7)
x -= 1;       // x = x - 1 (6)
x *= 3;       // x = x * 3 (18)
x /= 2;       // x = x / 2 (9)
x++;          // x = x + 1 (10)
x--;          // x = x - 1 (9)

// Comparison
5 === 5;      // true (strict equality)
5 === "5";    // false (different types)
5 == "5";     // true (loose equality, avoid)
5 !== "5";    // true (strict inequality)
5 > 3;        // true
5 >= 5;       // true

// Logical
true && true;   // true (AND)
true || false;  // true (OR)
!true;          // false (NOT)

// Ternary (shorthand if/else)
const status = score > 50 ? "Pass" : "Fail";

// Nullish coalescing
const displayName = username ?? "Anonymous";  // uses "Anonymous" only if username is null or undefined

// Optional chaining
const city = user?.address?.city;  // undefined if user or address is null/undefined, no error
```

#### 3.1.4 Conditionals

```javascript
// if/else if/else
if (score >= 90) {
  grade = "A";
} else if (score >= 80) {
  grade = "B";
} else if (score >= 70) {
  grade = "C";
} else {
  grade = "F";
}

// switch (good for many discrete values)
switch (day) {
  case "Monday":
    schedule = "Gym";
    break;
  case "Tuesday":
    schedule = "Study";
    break;
  default:
    schedule = "Free";
}
```

#### 3.1.5 Loops

```javascript
// for (when you know how many iterations)
for (let i = 0; i < 5; i++) {
  console.log(i);  // 0, 1, 2, 3, 4
}

// for...of (iterate arrays and other iterables)
const fruits = ["apple", "banana", "orange"];
for (const fruit of fruits) {
  console.log(fruit);
}

// for...in (iterate object keys; avoid on arrays)
const person = { name: "Ada", age: 28 };
for (const key in person) {
  console.log(key, person[key]);
}

// while (when you don't know how many iterations)
let attempts = 0;
while (attempts < 3 && !success) {
  attempts++;
}

// Array methods (preferred in most cases)
fruits.forEach(fruit => console.log(fruit));
```

#### 3.1.6 Functions

```javascript
// Function declaration (hoisted, can be called before definition)
function greet(name) {
  return `Hello, ${name}`;
}

// Function expression (not hoisted)
const greet = function(name) {
  return `Hello, ${name}`;
};

// Arrow function (not hoisted, no own 'this')
const greet = (name) => {
  return `Hello, ${name}`;
};

// Arrow function with implicit return
const greet = name => `Hello, ${name}`;

// Default parameters
function createUser(name, role = "user", active = true) {
  return { name, role, active };
}

// Rest parameters
function sum(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}

sum(1, 2, 3, 4);  // 10

// Callback functions
function processUser(name, callback) {
  const user = { name };
  callback(user);
}

processUser("Ada", (user) => {
  console.log(`Processing ${user.name}`);
});
```

#### 3.1.7 Scope

```javascript
// Global scope
const globalVar = "I'm global";

function example() {
  // Function scope
  const functionVar = "I'm in the function";

  if (true) {
    // Block scope (let and const are block-scoped)
    const blockVar = "I'm in the block";
    let blockLet = "Me too";
    var functionScoped = "I'm NOT block-scoped";  // var ignores blocks
  }

  console.log(functionScoped);  // works
  // console.log(blockVar);     // Error: not defined
}
```

**Closures** - a function that remembers its outer scope even after the outer function has returned:

```javascript
function createCounter() {
  let count = 0;
  return function() {
    count++;
    return count;
  };
}

const counter = createCounter();
counter();  // 1
counter();  // 2
counter();  // 3
```

#### 3.1.8 Template literals

```javascript
const name = "Ada";
const age = 28;

// Interpolation
const intro = `My name is ${name} and I am ${age} years old.`;

// Expressions inside
const nextYear = `Next year I will be ${age + 1}.`;

// Multiline
const html = `
  <div class="card">
    <h2>${name}</h2>
    <p>Age: ${age}</p>
  </div>
`;

// Tagged templates (advanced)
function highlight(strings, ...values) {
  return strings.reduce((result, str, i) => {
    return `${result}${str}<strong>${values[i] || ""}</strong>`;
  }, "");
}

highlight`Hello ${name}, you are ${age}`;
// "Hello <strong>Ada</strong>, you are <strong>28</strong>"
```

#### 3.1.9 Error handling

```javascript
try {
  const data = JSON.parse(invalidJSON);
} catch (error) {
  console.error("Failed to parse:", error.message);
} finally {
  console.log("This runs regardless");
}

// Throwing errors
function validateEmail(email) {
  if (!email.includes("@")) {
    throw new Error("Invalid email address");
  }
  return email.toLowerCase();
}
```

### 3.2 Working with the DOM

The DOM is the browser's live representation of the page as a tree of objects.

#### 3.2.1 Selecting elements

```javascript
// Single elements
const header = document.querySelector("header");
const submitBtn = document.querySelector("#submit");
const firstCard = document.querySelector(".card");

// Multiple elements (returns a NodeList, not an array)
const allCards = document.querySelectorAll(".card");
const allLinks = document.querySelectorAll("a[href]");

// Older methods (still work, but querySelector is usually better)
const form = document.getElementById("contact-form");
const paragraphs = document.getElementsByTagName("p");
const items = document.getElementsByClassName("item");
```

`querySelector` and `querySelectorAll` accept any CSS selector. This is why learning CSS selectors thoroughly matters.

#### 3.2.2 Reading and modifying content

```javascript
const element = document.querySelector(".content");

// Text content (only text, ignores HTML)
element.textContent = "New text content";
const text = element.textContent;

// HTML content (parses HTML; security risk if content comes from users)
element.innerHTML = "<strong>Bold text</strong>";

// Input values
const input = document.querySelector("#email");
const value = input.value;
input.value = "new@example.com";

// Attributes
const link = document.querySelector("a");
const href = link.getAttribute("href");
link.setAttribute("href", "/new-url");
link.setAttribute("target", "_blank");
link.setAttribute("rel", "noopener noreferrer");
link.removeAttribute("target");
const hasTarget = link.hasAttribute("target");

// Data attributes
const card = document.querySelector(".card");
const id = card.dataset.id;        // <div class="card" data-id="42">
const type = card.dataset.cardType; // data-card-type → cardType
card.dataset.status = "active";    // sets data-status="active"
```

#### 3.2.3 Modifying classes

```javascript
const element = document.querySelector(".box");

// classList API
element.classList.add("active");
element.classList.remove("hidden");
element.classList.toggle("dark-mode");
element.classList.toggle("dark-mode", isDark);  // force add (true) or remove (false)
const isHidden = element.classList.contains("hidden");
element.classList.replace("old-class", "new-class");
```

Always use `classList` for class manipulation. Do not directly set `element.className` unless you are clearing all classes.

#### 3.2.4 Modifying styles

```javascript
// Inline styles (set one at a time)
element.style.color = "red";
element.style.backgroundColor = "#f0f0f0";
element.style.transform = "translateX(20px)";

// Reading computed styles
const computed = getComputedStyle(element);
const fontSize = computed.fontSize;  // includes units, e.g. "16px"

// CSS custom properties
element.style.setProperty("--color-primary", "#ff0000");
const primary = getComputedStyle(element).getPropertyValue("--color-primary");
```

Use `classList` to add/remove classes instead of setting inline styles directly. Inline styles are for values that truly need to be computed in JavaScript (like position from mouse coordinates).

#### 3.2.5 Creating and removing elements

```javascript
// Create
const div = document.createElement("div");
div.textContent = "New element";
div.classList.add("card");

// Append (add as last child)
parent.appendChild(div);

// Prepend (add as first child)
parent.prepend(div);

// Insert before a specific element
parent.insertBefore(div, referenceElement);

// Modern: insert relative to an element
referenceElement.before(div);     // before referenceElement
referenceElement.after(div);      // after referenceElement
referenceElement.prepend(div);    // first child
referenceElement.append(div);     // last child

// Replace
oldElement.replaceWith(newElement);

// Remove
element.remove();
// or
element.parentNode.removeChild(element);

// Clone
const clone = element.cloneNode(true);   // true = deep clone (includes children)
const shallow = element.cloneNode(false); // only the element itself
```

#### 3.2.6 Working with fragments (performance)

When adding many elements, batch them in a DocumentFragment to avoid repeated reflows:

```javascript
const fragment = document.createDocumentFragment();
const items = ["Apple", "Banana", "Orange", "Mango", "Grape"];

items.forEach(name => {
  const li = document.createElement("li");
  li.textContent = name;
  fragment.appendChild(li);
});

// Single DOM update
document.querySelector("ul").appendChild(fragment);
```

Or use `insertAdjacentHTML` for injecting HTML strings efficiently:

```javascript
element.insertAdjacentHTML("beforeend", "<li>New item</li>");
// Positions: beforebegin, afterbegin, beforeend, afterend
```

### 3.3 Events

#### 3.3.1 Adding event listeners

```javascript
const button = document.querySelector("#submit");

button.addEventListener("click", (event) => {
  console.log("Button clicked");
  console.log(event);  // the Event object
});

// Named function (can be removed later)
function handleClick(event) {
  console.log("Clicked");
}

button.addEventListener("click", handleClick);
button.removeEventListener("click", handleClick);

// Options
button.addEventListener("click", handler, {
  once: true,       // auto-remove after first trigger
  passive: true,    // won't call preventDefault() (better scroll performance)
  capture: false,   // fire during capture phase instead of bubble
});
```

#### 3.3.2 Common events

```javascript
// Mouse
element.addEventListener("click", handler);
element.addEventListener("dblclick", handler);
element.addEventListener("mousedown", handler);
element.addEventListener("mouseup", handler);
element.addEventListener("mousemove", handler);
element.addEventListener("mouseenter", handler);   // doesn't bubble
element.addEventListener("mouseleave", handler);   // doesn't bubble
element.addEventListener("mouseover", handler);     // bubbles
element.addEventListener("mouseout", handler);      // bubbles

// Keyboard
document.addEventListener("keydown", (event) => {
  console.log(event.key);        // "a", "Enter", "Escape", "ArrowLeft"
  console.log(event.code);       // "KeyA", "Enter", "Escape", "ArrowLeft"
  console.log(event.ctrlKey);    // true if Ctrl held
  console.log(event.shiftKey);   // true if Shift held

  if (event.key === "Escape") {
    closeModal();
  }
});
document.addEventListener("keyup", handler);

// Form
form.addEventListener("submit", handler);
input.addEventListener("input", handler);     // fires on every change
input.addEventListener("change", handler);    // fires on blur after change
input.addEventListener("focus", handler);
input.addEventListener("blur", handler);

// Document/Window
document.addEventListener("DOMContentLoaded", () => {
  // DOM is ready, but images/CSS may still be loading
});

window.addEventListener("load", () => {
  // Everything (including images) has loaded
});

window.addEventListener("scroll", handler);
window.addEventListener("resize", handler);

// Touch
element.addEventListener("touchstart", handler);
element.addEventListener("touchmove", handler);
element.addEventListener("touchend", handler);
```

#### 3.3.3 The Event object

```javascript
element.addEventListener("click", (event) => {
  // The element that was clicked
  event.target;

  // The element the listener is attached to
  event.currentTarget;

  // Prevent default browser behavior
  event.preventDefault();  // stop link navigation, form submission, etc.

  // Stop the event from bubbling up
  event.stopPropagation();

  // Mouse position
  event.clientX;  // relative to viewport
  event.clientY;
  event.pageX;    // relative to document (includes scroll)
  event.pageY;
});
```

#### 3.3.4 Event delegation

Instead of adding listeners to every child, add one listener to the parent:

```javascript
// Without delegation (adds many listeners, doesn't work for new items)
document.querySelectorAll(".delete-btn").forEach(btn => {
  btn.addEventListener("click", handleDelete);
});

// With delegation (one listener, works for dynamically added items)
document.querySelector("#list").addEventListener("click", (event) => {
  const deleteBtn = event.target.closest(".delete-btn");
  if (deleteBtn) {
    const item = deleteBtn.closest(".list-item");
    item.remove();
  }
});
```

`closest()` walks up the DOM tree and finds the nearest matching ancestor (or the element itself). It is the key to event delegation.

#### 3.3.5 Custom events

```javascript
// Create
const customEvent = new CustomEvent("userUpdated", {
  detail: { userId: 42, name: "Ada" },
  bubbles: true,
});

// Dispatch
element.dispatchEvent(customEvent);

// Listen
document.addEventListener("userUpdated", (event) => {
  console.log(event.detail.userId);  // 42
});
```

### 3.4 Forms and validation

```javascript
const form = document.querySelector("#contact-form");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  // Get all form data
  const formData = new FormData(form);
  const data = Object.fromEntries(formData);
  console.log(data);  // { name: "Ada", email: "ada@example.com", ... }

  // Validate
  const errors = validateForm(data);

  if (Object.keys(errors).length > 0) {
    showErrors(errors);
    return;
  }

  // Submit to server
  submitData(data);
});
```

**Validation example:**

```javascript
function validateForm(data) {
  const errors = {};

  if (!data.name || data.name.trim().length < 2) {
    errors.name = "Name must be at least 2 characters";
  }

  if (!data.email || !data.email.includes("@")) {
    errors.email = "Please enter a valid email";
  }

  if (!data.password || data.password.length < 8) {
    errors.password = "Password must be at least 8 characters";
  }

  if (data.password !== data.confirmPassword) {
    errors.confirmPassword = "Passwords do not match";
  }

  return errors;
}

function showErrors(errors) {
  // Clear previous errors
  document.querySelectorAll(".error-message").forEach(el => el.textContent = "");
  document.querySelectorAll(".error").forEach(el => el.classList.remove("error"));

  // Show new errors
  for (const [field, message] of Object.entries(errors)) {
    const input = document.querySelector(`[name="${field}"]`);
    const errorEl = document.querySelector(`[data-error="${field}"]`);

    if (input) input.classList.add("error");
    if (errorEl) errorEl.textContent = message;
  }
}
```

**Real-time validation (validate as user types):**

```javascript
form.addEventListener("input", (event) => {
  const field = event.target;
  const error = validateField(field.name, field.value);

  const errorEl = document.querySelector(`[data-error="${field.name}"]`);

  if (error) {
    field.classList.add("error");
    errorEl.textContent = error;
  } else {
    field.classList.remove("error");
    errorEl.textContent = "";
  }
});

function validateField(name, value) {
  switch (name) {
    case "email":
      return value.includes("@") ? "" : "Invalid email";
    case "password":
      return value.length >= 8 ? "" : "At least 8 characters";
    default:
      return "";
  }
}
```

### 3.5 Arrays and array methods

Arrays are the most common data structure in JavaScript. You will use these methods constantly.

```javascript
const numbers = [1, 2, 3, 4, 5];
const users = [
  { id: 1, name: "Ada", active: true },
  { id: 2, name: "Grace", active: false },
  { id: 3, name: "Alan", active: true },
];

// forEach: do something for each item (no return value)
users.forEach(user => console.log(user.name));

// map: transform each item, returns new array
const names = users.map(user => user.name);           // ["Ada", "Grace", "Alan"]
const withStatus = users.map(user => ({
  ...user,
  status: user.active ? "Active" : "Inactive",
}));

// filter: keep items that pass a test
const activeUsers = users.filter(user => user.active);

// find: get the first item that passes a test
const ada = users.find(user => user.name === "Ada");

// findIndex: get the index of the first match
const index = users.findIndex(user => user.id === 2);

// some: does at least one item pass?
const hasActive = users.some(user => user.active);  // true

// every: do all items pass?
const allActive = users.every(user => user.active); // false

// reduce: combine all items into a single value
const sum = numbers.reduce((total, n) => total + n, 0);  // 15

const grouped = users.reduce((acc, user) => {
  const key = user.active ? "active" : "inactive";
  acc[key].push(user);
  return acc;
}, { active: [], inactive: [] });

// sort (mutates original; copy first if needed)
const sorted = [...users].sort((a, b) => a.name.localeCompare(b.name));

// slice: get a portion (doesn't mutate)
const firstTwo = numbers.slice(0, 2);  // [1, 2]

// splice: remove/replace items (mutates)
numbers.splice(2, 1);        // remove 1 item at index 2
numbers.splice(2, 0, 99);    // insert 99 at index 2

// includes: check if value exists
numbers.includes(3);  // true

// flat and flatMap
const nested = [[1, 2], [3, 4]];
nested.flat();  // [1, 2, 3, 4]

const withDuplicates = users.flatMap(user => [user, user]);
// Creates two entries per user
```

### 3.6 Objects

```javascript
// Creating objects
const user = {
  name: "Ada",
  age: 28,
  address: {
    city: "San Francisco",
    state: "CA",
  },
  hobbies: ["coding", "hiking"],

  // Method
  greet() {
    return `Hi, I'm ${this.name}`;
  },
};

// Accessing properties
user.name;                 // "Ada"
user["name"];              // "Ada" (bracket notation, useful for dynamic keys)
user.address.city;         // "San Francisco"
user.address?.zip;         // undefined (optional chaining, no error)

// Adding/modifying
user.email = "ada@example.com";
user.age = 29;

// Deleting
delete user.hobbies;

// Checking properties
"name" in user;                    // true
user.hasOwnProperty("name");       // true
Object.hasOwn(user, "name");       // true (modern)

// Getting keys, values, entries
Object.keys(user);     // ["name", "age", "address", "greet"]
Object.values(user);   // ["Ada", 29, { city: "SF", state: "CA" }, f]
Object.entries(user);  // [["name", "Ada"], ["age", 29], ...]

// Merging objects
const defaults = { theme: "light", fontSize: 16 };
const prefs = { theme: "dark" };
const merged = { ...defaults, ...prefs };   // { theme: "dark", fontSize: 16 }

// Destructuring
const { name, age, address: { city } } = user;
console.log(name, age, city);  // "Ada", 29, "San Francisco"

// Destructuring with defaults
const { role = "user" } = user;

// Destructuring in function parameters
function displayUser({ name, age, email = "N/A" }) {
  console.log(`${name} (${age}): ${email}`);
}

// Object shorthand
const name2 = "Grace";
const age2 = 30;
const user2 = { name2, age2 };  // { name2: "Grace", age2: 30 }
```

### 3.7 Asynchronous JavaScript

JavaScript is single-threaded. Asynchronous operations (network requests, timers, file reads) do not block the main thread. They use the event loop.

#### 3.7.1 Callbacks

```javascript
// The old way (callback hell)
getUser(userId, (user) => {
  getPosts(user.id, (posts) => {
    getComments(posts[0].id, (comments) => {
      console.log(comments);
    });
  });
});
```

#### 3.7.2 Promises

```javascript
// Creating a promise
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    const success = Math.random() > 0.5;
    if (success) {
      resolve("Data loaded");
    } else {
      reject(new Error("Failed to load"));
    }
  }, 1000);
});

// Using a promise
promise
  .then(result => console.log(result))
  .catch(error => console.error(error))
  .finally(() => console.log("Done"));

// Promise chaining
fetchUser(userId)
  .then(user => fetchPosts(user.id))
  .then(posts => fetchComments(posts[0].id))
  .then(comments => console.log(comments))
  .catch(error => console.error("Something failed:", error));

// Running promises in parallel
Promise.all([fetchUsers(), fetchPosts(), fetchComments()])
  .then(([users, posts, comments]) => {
    console.log(users, posts, comments);
  })
  .catch(error => {
    // Fails if ANY of them fail
  });

// Wait for all, get individual results (never fails overall)
Promise.allSettled([fetchUsers(), fetchPosts()])
  .then(results => {
    results.forEach(result => {
      if (result.status === "fulfilled") {
        console.log("Success:", result.value);
      } else {
        console.log("Failed:", result.reason);
      }
    });
  });

// First one to resolve wins
Promise.race([fetchFromCache(), fetchFromNetwork()])
  .then(result => console.log(result));

// First one to fulfill wins (ignores rejections)
Promise.any([fetchFromServer1(), fetchFromServer2()])
  .then(result => console.log(result));
```

#### 3.7.3 Async/await

`async/await` is syntactic sugar over promises. It makes asynchronous code read like synchronous code:

```javascript
async function loadDashboard() {
  try {
    const user = await fetchUser(userId);
    const [posts, notifications] = await Promise.all([
      fetchPosts(user.id),
      fetchNotifications(user.id),
    ]);

    return { user, posts, notifications };
  } catch (error) {
    console.error("Dashboard load failed:", error);
    throw error;  // re-throw so caller can handle it
  }
}

// Top-level await (ES modules only)
const data = await fetch("/api/data").then(r => r.json());
```

**Error handling pattern:**

```javascript
async function fetchJSON(url) {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }

  return response.json();
}
```

Always check `response.ok`. `fetch()` only rejects on network errors, not on HTTP error status codes like 404 or 500.

#### 3.7.4 The Fetch API

```javascript
// GET request
const response = await fetch("https://api.example.com/users");
const users = await response.json();

// POST request
const response = await fetch("https://api.example.com/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ name: "Ada", email: "ada@example.com" }),
});
const newUser = await response.json();

// Form data (for file uploads)
const formData = new FormData();
formData.append("name", "Ada");
formData.append("avatar", fileInput.files[0]);

const response = await fetch("/upload", {
  method: "POST",
  body: formData,
  // Don't set Content-Type; browser sets it with boundary
});

// Timeout (fetch doesn't have native timeout)
const controller = new AbortController();
const timeout = setTimeout(() => controller.abort(), 5000);

try {
  const response = await fetch(url, { signal: controller.signal });
  const data = await response.json();
} catch (error) {
  if (error.name === "AbortError") {
    console.log("Request timed out");
  }
} finally {
  clearTimeout(timeout);
}
```

### 3.8 Working with data

#### 3.8.1 JSON

```javascript
// Parse JSON string to object
const data = JSON.parse('{"name":"Ada","age":28}');

// Stringify object to JSON string
const json = JSON.stringify({ name: "Ada", age: 28 });
// '{"name":"Ada","age":28}'

// Pretty print
const pretty = JSON.stringify(data, null, 2);

// Filter keys
const filtered = JSON.stringify(data, ["name", "email"]);

// Custom transform
const custom = JSON.stringify(data, (key, value) => {
  if (key === "password") return undefined;  // remove
  if (key === "date") return new Date(value).toISOString();
  return value;
});
```

#### 3.8.2 localStorage and sessionStorage

```javascript
// localStorage: persists across browser sessions
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme");

// Store objects (must serialize)
const user = { name: "Ada", preferences: { theme: "dark" } };
localStorage.setItem("user", JSON.stringify(user));

const stored = JSON.parse(localStorage.getItem("user"));

// Remove
localStorage.removeItem("theme");

// Clear all
localStorage.clear();

// sessionStorage: same API, clears when tab closes
sessionStorage.setItem("temp", "value");

// Storage events (fires in OTHER tabs/windows)
window.addEventListener("storage", (event) => {
  console.log(event.key, event.oldValue, event.newValue);
});
```

Storage limits are about 5-10MB per domain. Do not store sensitive data (passwords, tokens). Storage is synchronous, so don't store huge datasets.

#### 3.8.3 Dates

```javascript
const now = new Date();
const specific = new Date("2025-01-15T09:00:00");
const fromParts = new Date(2025, 0, 15, 9, 0, 0);  // month is 0-indexed

// Getters
now.getFullYear();       // 2025
now.getMonth();          // 0-11
now.getDate();           // 1-31
now.getDay();            // 0-6 (0=Sunday)
now.getHours();
now.getMinutes();

// Formatting
now.toISOString();        // "2025-01-15T09:00:00.000Z"
now.toLocaleDateString(); // "1/15/2025" (locale-dependent)
now.toLocaleString("en-US", {
  weekday: "long",
  year: "numeric",
  month: "long",
  day: "numeric",
});                       // "Wednesday, January 15, 2025"

// Relative time formatting
const formatter = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
formatter.format(-3, "day");  // "3 days ago"

// Duration calculations
const diff = date2 - date1;                    // milliseconds
const days = diff / (1000 * 60 * 60 * 24);
```

#### 3.8.4 Timers

```javascript
// setTimeout: run once after delay
const timeoutId = setTimeout(() => {
  console.log("3 seconds have passed");
}, 3000);

clearTimeout(timeoutId);  // cancel

// setInterval: run repeatedly
const intervalId = setInterval(() => {
  console.log("Tick");
}, 1000);

clearInterval(intervalId);  // stop

// requestAnimationFrame: run before next repaint (for animations)
function animate() {
  // update animation
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

Use `requestAnimationFrame` for visual animations, not `setInterval`. It syncs with the display refresh rate and pauses when the tab is hidden.

### 3.9 Modules

Modules let you split code across files.

```javascript
// utils.js
export function formatDate(date) {
  return date.toLocaleDateString();
}

export function debounce(fn, delay) {
  let timeout;
  return (...args) => {
    clearTimeout(timeout);
    timeout = setTimeout(() => fn(...args), delay);
  };
}

export const API_URL = "https://api.example.com";

// Default export (one per module)
export default class User {
  constructor(name) {
    this.name = name;
  }
}
```

```javascript
// main.js
import User, { formatDate, debounce, API_URL } from "./utils.js";
import * as utils from "./utils.js";  // namespace import

const user = new User("Ada");
console.log(formatDate(new Date()));
console.log(utils.API_URL);
```

In HTML:

```html
<script type="module" src="main.js"></script>
```

Modules are deferred by default (no need for `defer`). They are strict-mode by default. They have their own scope (no global pollution).

**Dynamic imports** (load code on demand):

```javascript
button.addEventListener("click", async () => {
  const { default: Chart } = await import("./chart.js");
  Chart.render(data);
});
```

### 3.10 Error handling patterns

```javascript
// Always wrap fetch calls
async function apiCall(url, options = {}) {
  try {
    const response = await fetch(url, options);

    if (!response.ok) {
      const errorBody = await response.text();
      throw new Error(`API error ${response.status}: ${errorBody}`);
    }

    return await response.json();
  } catch (error) {
    if (error.name === "TypeError" && error.message === "Failed to fetch") {
      throw new Error("Network error: please check your connection");
    }
    throw error;  // re-throw if it's not a network error
  }
}

// Global error handling
window.addEventListener("error", (event) => {
  console.error("Unhandled error:", event.error);
  // Send to error tracking service
});

window.addEventListener("unhandledrejection", (event) => {
  console.error("Unhandled promise rejection:", event.reason);
  event.preventDefault();  // prevent console error
});

// Custom error classes
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}

throw new ValidationError("Invalid email", "email");
```

### 3.11 Browser APIs you should know

**History API** (SPA navigation):

```javascript
// Navigate without page reload
history.pushState({ page: 1 }, "", "/page/1");

// Listen for back/forward
window.addEventListener("popstate", (event) => {
  console.log(event.state);  // { page: 1 }
});
```

**Clipboard API:**

```javascript
await navigator.clipboard.writeText("Text to copy");

const text = await navigator.clipboard.readText();
```

**Geolocation API:**

```javascript
navigator.geolocation.getCurrentPosition(
  (position) => {
    console.log(position.coords.latitude, position.coords.longitude);
  },
  (error) => {
    console.error(error.message);
  }
);
```

**Intersection Observer** (detect when elements enter viewport):

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("visible");
      observer.unobserve(entry.target);  // animate only once
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll(".animate").forEach(el => observer.observe(el));
```

**Mutation Observer** (detect DOM changes):

```javascript
const observer = new MutationObserver((mutations) => {
  mutations.forEach(mutation => {
    console.log(mutation.type, mutation.target);
  });
});

observer.observe(document.querySelector("#app"), {
  childList: true,
  subtree: true,
  attributes: true,
});
```

**Resize Observer** (detect element size changes):

```javascript
const observer = new ResizeObserver((entries) => {
  entries.forEach(entry => {
    console.log(entry.contentRect.width, entry.contentRect.height);
  });
});

observer.observe(document.querySelector(".sidebar"));
```

### 3.12 Debugging

```javascript
// Console methods beyond log
console.log("Basic log");
console.info("Info message");
console.warn("Warning");
console.error("Error");
console.table([{ name: "Ada", age: 28 }, { name: "Grace", age: 30 }]);
console.group("User Details");
console.log("Name: Ada");
console.log("Age: 28");
console.groupEnd();
console.time("operation");
// ... code ...
console.timeEnd("operation");  // "operation: 23.4ms"
console.assert(x > 0, "x must be positive");

// Debugger statement
function buggyFunction(data) {
  debugger;  // browser will pause here if DevTools is open
  return process(data);
}
```

**DevTools debugging workflow:**

1. Open DevTools (F12)
2. Go to Sources tab
3. Find your file in the file navigator
4. Click line numbers to set breakpoints
5. Reload or trigger the action
6. Step through code (F10: step over, F11: step into, Shift+F11: step out)
7. Inspect variables in the Scope panel
8. Use the Console to test expressions with current scope

### Exercise 3: Interactive todo list

Build a todo application:

**Features:**

- Add new todo items via a form (text input + submit)
- Display items in a list
- Mark items as complete (toggle a CSS class, strikethrough text)
- Delete individual items
- Show count of remaining incomplete items
- Filter: All, Active, Completed
- Clear all completed items at once
- Persist todos to localStorage (load on page open, save on every change)

**Technical requirements:**

- No framework or library. Vanilla JavaScript only.
- Use event delegation for list interactions
- Separate your code into functions with clear responsibilities
- Handle empty state (message when no todos)
- Handle edge cases: empty input, duplicate prevention (optional)

### Project 3: Weather dashboard

Build a weather dashboard using a public API.

**Requirements:**

- Search for a city by name
- Display current weather: temperature, conditions, humidity, wind speed, icon
- Display 5-day forecast
- Show loading state while fetching
- Show error state if city not found or network fails
- Save recent searches to localStorage (max 5)
- Click a recent search to reload that city
- Responsive design (CSS from Module 2)
- Use async/await with proper error handling
- Add a request timeout

**API:** Use OpenWeatherMap (free tier requires signup) or any public weather API.

## Capstone project

Build a complete frontend application: **an issue tracker or kanban board.**

This is a simplified version of tools like Jira or Trello.

**Core features:**

- Create columns (e.g., To Do, In Progress, Done)
- Create cards with title and description
- Move cards between columns (drag-and-drop or button click)
- Edit and delete cards
- Persist the full board state to localStorage
- Responsive design

**Technical requirements:**

- Semantic, accessible HTML
- CSS with Grid or Flexbox layout
- Responsive (mobile shows one column at a time with horizontal swipe or tabs)
- Vanilla JavaScript (no framework)
- Modules (at least separate files for data management, UI rendering, and event handling)
- Error and edge case handling (empty board, empty columns, duplicate moves)
- Keyboard accessible

**Stretch goals (do after the core is working):**

- Dark mode toggle
- Card search/filter
- Due dates on cards
- Undo last action
- Export board as JSON
- Unit tests for data functions (Vitest or Jest)

## Tools and resources

**Editors:**

- Visual Studio Code (recommended)
- Sublime Text, WebStorm, Zed

**Browser DevTools:**

- F12 or Ctrl+Shift+I (Cmd+Opt+I on Mac) in Chrome, Firefox, or Edge
- Elements: inspect and edit HTML/CSS
- Console: run JavaScript, see logs and errors
- Sources: debug JavaScript with breakpoints
- Network: inspect all requests (timing, headers, responses)
- Application: localStorage, sessionStorage, cookies, IndexedDB
- Lighthouse: audit performance, accessibility, SEO, best practices

**Validation:**

- W3C HTML Validator: validator.w3.org
- W3C CSS Validator: jigsaw.w3.org/css-validator
- axe DevTools: browser extension for accessibility testing
- Wave: wave.webaim.org (accessibility)

**References:**

- MDN Web Docs: developer.mozilla.org (the definitive reference)
- CSS-Tricks: css-tricks.com (Flexbox and Grid guides are excellent)
- javascript.info: modern JavaScript tutorial
- Can I Use: caniuse.com (browser support data)
- WebAIM: webaim.org (accessibility resources)

**Design inspiration:**

- Dribbble, Behance, Awwwards
- Collect screenshots of interfaces you like and try to recreate them

## What comes next

After finishing this course, you can build interactive websites from scratch. Here is where to go next based on what interests you:

**If you want to build complex UIs:**

- React (react.dev), Vue (vuejs.org), or Svelte (svelte.dev)
- These are component-based frameworks. They make managing complex state and reusing UI pieces easier.

**If you want to go full-stack:**

- Node.js with Express (nodejs.org)
- Learn to build APIs and work with databases (PostgreSQL, MongoDB)
- Next.js or Nuxt for full-stack frameworks that combine frontend and backend

**If you want to specialize in CSS:**

- Tailwind CSS (utility-first framework)
- CSS-in-JS libraries (styled-components, Panda CSS)
- Animation libraries (GSAP, Framer Motion)

**If you want to improve code quality:**

- TypeScript (typed JavaScript) - catch bugs before they happen
- Testing: Vitest (unit tests), Playwright or Cypress (end-to-end tests)
- Git and GitHub for version control

**If you want to get hired:**

- Build 3-4 real projects and deploy them
- Put them on GitHub with good READMEs
- Learn to write about what you built and why you made the choices you did
- Contribute to open source

You do not need to learn everything. Pick one direction and go deep.
