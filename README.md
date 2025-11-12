# HTML Tables Tutorial — Element Reference Guide

An interactive tutorial that teaches students how to build semantic, accessible, and well-styled HTML tables by creating a reference guide of common HTML elements.

## 📋 Overview

This tutorial guides students through building a complete HTML table from scratch, covering:
- Basic table structure (`<table>`, `<tr>`, `<th>`, `<td>`)
- Semantic sections (`<thead>`, `<tbody>`, `<tfoot>`)
- Accessibility with `scope` attributes
- CSS styling for readability
- Advanced features like captions and responsive considerations

## 🎯 Learning Outcomes

By completing this tutorial, students will:
1. Understand when and why to use tables for data presentation
2. Master the core HTML table elements and structure
3. Apply semantic HTML for better accessibility
4. Style tables effectively with CSS
5. Create a usable reference artifact they can revisit

## 📁 Project Structure

```
tutorial-tables/
├── index.html              # Main tutorial interface (split-screen layout)
├── tutorial-styles.css     # Styles for the tutorial interface
├── tutorial.js             # Progress tracking and interactive features
├── sample-content.txt      # Sample HTML elements data for students
└── README.md              # This file
```

## 🚀 Setup Instructions

### For Instructors/Developers

1. **Clone or download this repository**

2. **Open `index.html` in a web browser**
   - The tutorial should load with the split-screen layout
   - Left side: Tutorial instructions
   - Right side: Embedded CodePen workspace

3. **Update the CodePen embed link**
   - In `index.html`, find the iframe src (line ~315)
   - Replace with your own CodePen template URL:
     ```html
     src="https://codepen.io/YOUR_USERNAME/pen/YOUR_PEN_ID"
     ```

### For Students

1. **Navigate to the tutorial URL** (provided by your instructor)

2. **Follow along in the CodePen workspace**
   - The right side contains an embedded CodePen
   - Code directly in the CodePen as you follow instructions
   - Your work auto-saves in CodePen

3. **Track your progress**
   - Check off sections as you complete them
   - Write reflections in the text areas
   - Progress is saved in your browser's localStorage

4. **Submit your work**
   - Click "Copy All Reflections" when finished
   - Paste reflections at the bottom of your CodePen HTML
   - Submit your CodePen link to Canvas

## 🎨 CodePen Starter Template

The CodePen template should contain:

### HTML (index.html in CodePen)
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
    <div class="workspace">
      <h2>Your Table</h2>

      <!-- START: Student work area -->
      <table>
        <!-- Build your table here -->
      </table>
      <!-- END: Student work area -->
    </div>
  </main>

  <footer>
    <p>Tutorial structure based on MDN Web Docs learning materials</p>
  </footer>
</body>
</html>
```

### CSS (style.css in CodePen)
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

## 📊 Tutorial Parts

### Part A: Table Skeleton (Required)
- Build basic table structure with `<table>`, `<tr>`, `<th>`, and `<td>`
- Create header row and 2+ data rows
- Understand the difference between header and data cells

### Part B: Semantic Sections (Required)
- Add `<thead>` and `<tbody>` wrappers
- Expand table to 7+ rows with sample HTML elements
- Learn why semantic structure matters for accessibility

### Part C: Scope and Context (Required)
- Add `scope="col"` attributes to column headers
- Understand how assistive technology uses scope information

### Part D: Visual Styling (Required)
- Apply CSS for borders, padding, and spacing
- Use `border-collapse: collapse` to remove double borders
- Add header styling and alternating row colors
- Implement hover effects for better UX

### Part E: Stretch Goals (Optional)
- Add a `<caption>` element
- Optionally add a `<tfoot>` with attribution
- Explore responsive table techniques
- Continue experimenting with styling and content

### Part F: Save Reflections
- Export reflections as HTML comment
- Paste into CodePen for submission

## 🎓 Grading Rubric (10 pts)

- **3 pts** — Table structure (correct use of table, thead, tbody, tr, th, td)
- **2 pts** — Semantic HTML (scope attributes, proper header/data distinction)
- **3 pts** — Visual styling (borders, padding, colors, readability)
- **1 pt** — Content completeness (at least 7 HTML elements with accurate descriptions)
- **1 pt** — Reflection quality (clear, specific, shows understanding)

## ✨ Features

### Progress Tracking
- Tracks completion of Parts A-D (E is stretch goals, not tracked)
- Visual progress bar at the top
- Saves progress to browser localStorage
- Resume where you left off

### Reflections
- Write and save reflections for each part
- Auto-saves as you type (debounced)
- Export all reflections as formatted HTML comment
- Paste directly into CodePen for submission

### Interactive Elements
- Expandable hints and solutions
- Sample content with copy functionality
- Checkpoints for self-assessment
- Keyboard shortcuts (Ctrl/Cmd + S to save)

### Responsive Design
- Split-screen layout on desktop (instructions left, workspace right)
- Stacked layout on mobile/tablet
- Sticky CodePen workspace on desktop
- Optimized for various screen sizes

## 🔧 Customization

### Change Color Scheme
Edit CSS variables in `tutorial-styles.css`:
```css
:root {
  --primary-color: #3b82f6;
  --primary-dark: #2563eb;
  --success-color: #10b981;
  --warning-color: #f59e0b;
  /* ... more variables */
}
```

### Update Progress Tracking
In `tutorial.js`, adjust the total steps:
```javascript
const Progress = {
  TOTAL_STEPS: 4, // Parts A-D (E is stretch goals)
  // ...
};
```

### Modify Sample Content
Edit `sample-content.txt` to provide different HTML elements or data structures for students to use.

## 📚 Resources

Students are directed to the following MDN resources throughout the tutorial:
- [HTML Table Basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
- [Table Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Table_accessibility)
- [Styling Tables](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Tables)

## 🐛 Troubleshooting

### CodePen not loading
- Check that the iframe src URL is correct
- Ensure the CodePen is set to "public" or "unlisted"
- Verify there are no CORS issues

### Progress not saving
- Check browser localStorage is enabled
- Clear localStorage and refresh if corrupted
- Use the "Reset Progress" button to start fresh

### Styles not applying
- Ensure `tutorial-styles.css` is linked correctly in `index.html`
- Check browser console for CSS loading errors
- Verify file paths are correct

## 📝 License

This tutorial is designed for educational purposes. Feel free to adapt and modify for your classroom needs.

## 🤝 Contributing

This tutorial follows the pattern established in the Flexbox tutorial. When making updates:
1. Keep the split-screen layout pattern
2. Maintain consistent styling and interaction patterns
3. Test on multiple screen sizes
4. Verify progress tracking works correctly
5. Ensure accessibility features remain intact

## 📧 Support

For questions or issues with this tutorial, contact your instructor or refer to the MDN Web Docs for HTML table documentation.
