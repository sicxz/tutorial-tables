# PROMPT: Tutorial -- HTML Tables — Element Reference Guide

## Meta Info

- **Goal:** Build a reference table of common HTML elements while learning table structure, semantics, and styling
- **Parts:** A through E (A-D required, E optional)
- **Outcome:** Students create a usable reference artifact and understand when/why to use tables

------

### Part A: Table Skeleton

**Instructional Text:**

> **Goal:** Build the basic structure of your HTML element reference table.
>
> Tables organize information into rows and columns. Before you start coding, think about what you're organizing: element names, their purposes, and example contexts.
>
> **Your task:**
>
> 1. Create a `<table>` element
> 2. Add three rows using `<tr>` (table row)
> 3. In the first row, create three header cells using `<th>` for: "Element", "Purpose", "Example Use"
> 4. In the next two rows, create three data cells using `<td>` for two HTML elements of your choice
>
> Example first data row:
>
> html
>
> ```html
> <tr>
>   <td>&lt;p&gt;</td>
>   <td>Paragraph text</td>
>   <td>Body copy, descriptions</td>
> </tr>
> ```
>
> **📚 Research checkpoint:**
>
> - Read MDN: [HTML Table Basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics) through the "Adding headers" section
> - Notice: What's the difference between `<th>` and `<td>`?

**Checkpoint validation:**

-  Table has at least 3 rows
-  First row uses `<th>` tags
-  Following rows use `<td>` tags
-  Table displays in preview

**Reflection prompt:**

> In your own words: Why does HTML distinguish between header cells and data cells? What would happen if you used only `<td>` for everything?

------

### Part B: Semantic Sections

**Instructional Text:**

> **Goal:** Add semantic structure with `<thead>` and `<tbody>` to help browsers and assistive technology understand your table.
>
> Right now your table works, but it's just a flat list of rows. Let's give it meaningful sections.
>
> **Your task:**
>
> 1. Wrap your header row in `<thead>` tags
> 2. Wrap your data rows in `<tbody>` tags
> 3. Add 5-8 more rows to your `<tbody>` with additional HTML elements (think: `<h1>`-`<h6>`, `<a>`, `<img>`, `<ul>`, `<ol>`, `<div>`, `<section>`, `<article>`, `<nav>`, `<header>`, `<footer>`, `<span>`, `<strong>`, `<em>`)
>
> Your structure should now look like:
>
> html
>
> ```html
> <table>
>   <thead>
>     <!-- header row with <th> -->
>   </thead>
>   <tbody>
>     <!-- data rows with <td> -->
>   </tbody>
> </table>
> ```
>
> **📚 Research checkpoint:**
>
> - Read MDN: Continue through "Allowing columns and rows to span multiple rows and columns" (stop before that section)
> - Notice: What do `<thead>` and `<tbody>` tell the browser about your data?

**Checkpoint validation:**

-  Table has `<thead>` wrapper around header row
-  Table has `<tbody>` wrapper around data rows
-  At least 7 total data rows in `<tbody>`

**Reflection prompt:**

> Why might separating headers from data matter for accessibility or printing? What does a screen reader gain from this structure?

------

### Part C: Scope and Context

**Instructional Text:**

> **Goal:** Use the `scope` attribute to explicitly tell assistive technology what each header describes.
>
> Your headers are in `<th>` tags, which is good. But we can be even more explicit about what they describe.
>
> **Your task:**
>
> 1. Add `scope="col"` to each `<th>` in your header row
> 2. Optional: Add a row header using `<th scope="row">` if you want to categorize your elements (e.g., "Text Elements", "Structure Elements", "Media Elements")
>
> Example:
>
> html
>
> ```html
> <thead>
>   <tr>
>     <th scope="col">Element</th>
>     <th scope="col">Purpose</th>
>     <th scope="col">Example Use</th>
>   </tr>
> </thead>
> ```
>
> **📚 Research checkpoint:**
>
> - Read MDN: [Advanced features and accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Table_accessibility)
> - Notice: When would you use `scope="row"` vs `scope="col"`?

**Checkpoint validation:**

-  All column headers have `scope="col"`
-  (Optional) Row headers use `scope="row"`

**Reflection prompt:**

> How does `scope` help someone using a screen reader navigate your table? Try to imagine hearing this table read aloud.

------

### Part D: Visual Styling

**Instructional Text:**

> **Goal:** Make your table readable and professional with CSS.
>
> Unstyled tables are hard to scan. Let's add visual structure: borders, spacing, and alternating row colors.
>
> **Your task:**
>
> 1. Add borders to your table, `th`, and `td` elements
> 2. Add padding to cells for breathing room
> 3. Add `border-collapse: collapse;` to your table to remove double borders
> 4. Add alternating row colors (zebra striping) using `tbody tr:nth-child(even)` or `tbody tr:nth-child(odd)`
> 5. Make your header row stand out with background color and bold text
>
> **CSS hints:**
>
> css
>
> ```css
> table {
>   border-collapse: collapse;
>   width: 100%;
> }
> 
> th, td {
>   border: 1px solid #ddd;
>   padding: 12px;
>   text-align: left;
> }
> 
> thead th {
>   background-color: /* your choice */;
>   color: /* your choice */;
> }
> 
> tbody tr:nth-child(even) {
>   background-color: /* subtle color */;
> }
> ```
>
> **📚 Research checkpoint:**
>
> - Read MDN: [Styling tables](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Tables)
> - Notice: Why does `border-collapse` matter? What changes?

**Checkpoint validation:**

-  Table has visible borders
-  Cells have padding
-  Header row has distinct styling
-  Rows have alternating colors
-  No double borders (border-collapse working)

**Reflection prompt:**

> What makes a table easy to scan? Which styling choices had the biggest impact on readability?

------

### Part E (Optional): Advanced Features

**Instructional Text:**

> **Goal:** Add a caption and consider responsive behavior.
>
> **Your task:**
>
> 1. Add a `<caption>` element as the first child of your `<table>` (right after the opening `<table>` tag)
> 2. Optional: Research responsive table techniques—what happens when your table is wider than a mobile screen?
> 3. Optional: Add a `<tfoot>` with a note about your sources or last updated date
>
> Example:
>
> html
>
> ```html
> <table>
>   <caption>Common HTML Elements Reference</caption>
>   <thead>...</thead>
>   <tbody>...</tbody>
>   <tfoot>
>     <tr>
>       <td colspan="3">Source: MDN Web Docs, 2024</td>
>     </tr>
>   </tfoot>
> </table>
> ```

**Checkpoint validation:**

-  Table has a caption
-  (Optional) Footer added with colspan

**Reflection prompt:**

> When should you use a table vs. a list? What kinds of data belong in tables?

------

## Starter Files: Table Tutorial

**index.html** (mostly empty):

html

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML Tables Tutorial</title>
  <link rel="stylesheet" href="tutorial-styles.css">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>HTML Tables — Element Reference</h1>
    <p>Build a reference table of common HTML elements while learning table structure, semantics, and styling.</p>
  </header>

  <main class="container">
    <nav class="sidebar">
      <div class="progress-container">
        <h3>Progress</h3>
        <div class="progress-bar"><div class="progress-fill"></div></div>
        <p class="progress-text">0% complete</p>
      </div>
      <!-- Tutorial navigation accordion goes here -->
    </nav>

    <div class="content">
      <div class="workspace">
        <!-- Students write their table here -->
        <h2>Your Table</h2>
        
        <!-- START: Student work area -->
        <table>
          <!-- Build your table here -->
        </table>
        <!-- END: Student work area -->
      </div>
    </div>
  </main>

  <footer>
    <p>Tutorial structure based on MDN Web Docs learning materials</p>
  </footer>

  <script src="tutorial.js"></script>
</body>
</html>
```

**style.css** (starter for student table):

css

```css
/* Student table styles */
table {
  /* Add your styles here */
}

th, td {
  /* Add your styles here */
}

thead th {
  /* Add your styles here */
}

tbody tr:nth-child(even) {
  /* Add your styles here */
}
```