# Setup Guide for HTML Tables Tutorial

## 📦 Files Created

✅ **Main Tutorial Files:**
- `index.html` - Main tutorial interface with split-screen layout
- `tutorial-styles.css` - Styling for the tutorial interface
- `tutorial.js` - Progress tracking and interactivity
- `sample-content.txt` - Sample HTML elements for students

✅ **CodePen Starter Files:**
- `codepen-starter-html.html` - HTML to paste into CodePen
- `codepen-starter-css.css` - CSS to paste into CodePen

✅ **Documentation:**
- `README.md` - Full documentation
- `SETUP-GUIDE.md` - This file

---

## 🚀 Quick Setup (5 Steps)

### Step 1: Update Your CodePen
1. Go to your CodePen: https://codepen.io/tmasingale/pen/dPMorOy
2. **In the HTML panel:** Copy everything from `codepen-starter-html.html` and paste it
3. **In the CSS panel:** Copy everything from `codepen-starter-css.css` and paste it
4. Save your CodePen (make sure it's public or unlisted)

### Step 2: Verify the CodePen Link
The tutorial is already configured to use your CodePen:
```
https://codepen.io/tmasingale/pen/dPMorOy
```

If you need to change it, edit line 315 in `index.html`:
```html
src="https://codepen.io/tmasingale/pen/dPMorOy"
```

### Step 3: Test Locally
1. Open `index.html` in a web browser
2. Verify the split-screen layout appears
3. Check that the CodePen loads on the right side
4. Test the interactive features (checkboxes, hints, reflections)

### Step 4: Deploy (Optional)
Upload these files to your web server or GitHub Pages:
- `index.html`
- `tutorial-styles.css`
- `tutorial.js`
- `sample-content.txt`

### Step 5: Share with Students
Send students the URL to your deployed `index.html` file.

---

## 📋 What Students Will Do

1. **Navigate to the tutorial URL** you provide
2. **Work in the embedded CodePen** on the right side
3. **Follow the instructions** on the left side
4. **Check off sections** as they complete them (Parts A-D)
5. **Write reflections** in the text areas
6. **Export reflections** and paste into their CodePen HTML
7. **Submit their CodePen link** to Canvas

---

## 🎯 Tutorial Structure

### Required Parts (Tracked in Progress)
- **Part A:** Table Skeleton - Basic `<table>`, `<tr>`, `<th>`, `<td>` structure
- **Part B:** Semantic Sections - Add `<thead>` and `<tbody>`, expand to 7+ rows
- **Part C:** Scope and Context - Add `scope="col"` attributes
- **Part D:** Visual Styling - CSS for borders, padding, colors

### Stretch Goals (Not Tracked)
- **Part E:** Advanced Features - Caption, footer, explore responsive design

### Submission
- **Part F:** Save and submit reflections

---

## 🧪 Testing Checklist

Before sharing with students, verify:

- [ ] CodePen loads in the iframe
- [ ] Progress bar updates when checking sections
- [ ] Hints/solutions toggle correctly
- [ ] Reflection text areas save properly
- [ ] "Copy All Reflections" button works
- [ ] Sample content is visible in Part B
- [ ] CSS solution displays correctly in Part D
- [ ] All MDN links work
- [ ] Responsive design works on mobile
- [ ] Reset Progress button functions

---

## 🎨 Customization Options

### Change Colors
Edit `:root` variables in `tutorial-styles.css`:
```css
:root {
  --primary-color: #3b82f6;    /* Main blue */
  --success-color: #10b981;    /* Green for completed */
  --warning-color: #f59e0b;    /* Orange for hints */
}
```

### Change Progress Tracking
Edit `tutorial.js` line 61:
```javascript
TOTAL_STEPS: 4, // Parts A-D (E is stretch goals)
```

### Update Sample Content
Edit `sample-content.txt` to add/remove HTML elements

---

## 🐛 Common Issues

### Issue: CodePen doesn't load
**Solution:**
- Check the pen is public/unlisted (not private)
- Verify the URL is correct in `index.html`
- Check browser console for CORS errors

### Issue: Progress doesn't save
**Solution:**
- Ensure localStorage is enabled in browser
- Try the "Reset Progress" button
- Clear browser cache and reload

### Issue: Reflections don't copy
**Solution:**
- Check that students have written reflections first
- Try the fallback method (prompt will show if clipboard fails)
- Verify navigator.clipboard is supported in browser

---

## 📊 Grading Guide

The tutorial uses this rubric (10 points total):

| Category | Points | What to Check |
|----------|--------|---------------|
| Table Structure | 3 pts | Correct use of table, thead, tbody, tr, th, td |
| Semantic HTML | 2 pts | scope attributes, proper header/data distinction |
| Visual Styling | 3 pts | Borders, padding, colors, readability |
| Content Completeness | 1 pt | At least 7 HTML elements with descriptions |
| Reflection Quality | 1 pt | Clear, specific, shows understanding |

### Where to Find Student Work:
1. Open their submitted CodePen link
2. Check the HTML panel for table structure
3. Check the CSS panel for styling
4. Scroll to bottom of HTML for reflections (in comment)

---

## 🔄 Pattern Match with Flexbox Tutorial

This tutorial follows the same patterns as your flexbox tutorial:

✅ Split-screen layout (instructions left, workspace right)
✅ Progress tracking with localStorage
✅ Expandable hints and solutions
✅ Reflection capture and export
✅ Same visual styling and color scheme
✅ Responsive design for mobile
✅ Keyboard shortcuts (Cmd/Ctrl + S)

---

## 📝 Next Steps

1. ✅ Copy HTML and CSS into your CodePen
2. ✅ Test the tutorial by opening `index.html`
3. ✅ Deploy to your web server (if needed)
4. ✅ Share the URL with students
5. ✅ Update your course materials with the new tutorial link

---

## ❓ Questions?

- Check the full `README.md` for detailed documentation
- Review the original prompt in `PROMPT Tutorial -- HTML Tables — Element Reference Guide.md`
- Look at the flexbox tutorial reference for comparison

---

## 🎉 You're Ready!

All files are created and ready to use. The tutorial is fully functional and follows the same pattern as your flexbox tutorial. Students can start using it as soon as you update the CodePen with the starter code.
