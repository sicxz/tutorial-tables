# CodePen Setup Instructions

## 🎯 What You Need to Do

Copy and paste the starter code into your CodePen: https://codepen.io/tmasingale/pen/dPMorOy

---

## 📝 Step-by-Step Instructions

### 1. Open Your CodePen
Go to: https://codepen.io/tmasingale/pen/dPMorOy

### 2. Add HTML
1. Click on the **HTML** panel in CodePen
2. Open the file `codepen-starter-html.html` from this folder
3. **Copy ALL the content** from that file
4. **Paste it into the HTML panel** in CodePen
5. The HTML panel should now have the header, main, and footer structure

### 3. Add CSS
1. Click on the **CSS** panel in CodePen
2. Open the file `codepen-starter-css.css` from this folder
3. **Copy ALL the content** from that file
4. **Paste it into the CSS panel** in CodePen
5. The CSS panel should now have base styles and empty table style sections

### 4. Settings (IMPORTANT)
1. Click the **Settings** button in CodePen (gear icon)
2. Under the **Behavior** tab:
   - Make sure "Auto-Updating Preview" is **ON** (checked)
   - Make sure "Format on Save" is **ON** (checked)
3. Under the **Editor** tab:
   - Set Tab Size to **2 spaces** (optional but recommended)
4. Click **Save & Close**

### 5. Save Your Pen
1. Click **Save** at the top right
2. Make sure the pen is set to **Public** or **Unlisted** (not Private)
   - Click the pen name at the top to access visibility settings
   - Choose "Public" or "Unlisted"
   - Private pens won't load in the tutorial iframe!

### 6. Test It
1. Open `index.html` from this folder in a web browser
2. You should see:
   - Tutorial instructions on the left
   - Your CodePen embedded on the right
   - A styled header with "HTML Tables — Element Reference"
3. Try writing some code in the CodePen to verify it works

---

## ✅ What the CodePen Should Look Like

### HTML Panel Should Have:
```html
<header>
  <h1>HTML Tables — Element Reference</h1>
  <p>Build a reference table...</p>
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
  <p>Tutorial structure based on MDN Web Docs...</p>
</footer>
```

### CSS Panel Should Have:
```css
/* Base styles for the page */
* { box-sizing: border-box; ... }
body { ... }
header { ... }

/* Empty sections for students */
table {
  /* Add your styles here */
}

th, td {
  /* Add your styles here */
}
```

### Preview Should Show:
- Purple gradient header with title
- White content area with "Your Table" heading
- Empty space where the table will go
- Footer at the bottom

---

## 🚨 Common Mistakes to Avoid

❌ **Don't add** `<!DOCTYPE html>`, `<html>`, `<head>`, or `<body>` tags
   - CodePen adds these automatically!
   - Only paste the content between body tags

❌ **Don't make the pen Private**
   - Private pens won't load in the tutorial iframe
   - Set to Public or Unlisted

❌ **Don't forget to save**
   - Click the Save button after pasting code
   - Unsaved changes won't show in the tutorial

---

## 🔗 Link Already Configured

The tutorial's `index.html` is already configured with your CodePen URL:
```html
src="https://codepen.io/tmasingale/pen/dPMorOy"
```

No need to change anything in the tutorial files - just update the CodePen content!

---

## 🧪 Quick Test

After setting up the CodePen:

1. In the CodePen HTML panel, add this inside the `<table>` tags:
```html
<tr>
  <td>Test</td>
  <td>This works!</td>
</tr>
```

2. You should see the text appear in the preview immediately

3. If it works, delete that test code and save

---

## 🎉 You're Done!

Once your CodePen has the starter code:
1. ✅ The tutorial will load it automatically
2. ✅ Students can code along in the embedded CodePen
3. ✅ Their work saves automatically in CodePen
4. ✅ They just need to submit their CodePen link when done

---

## 📞 Need Help?

If the CodePen isn't loading in the tutorial:
- Check that it's Public or Unlisted (not Private)
- Verify the URL matches in `index.html` line 315
- Open browser console (F12) and look for errors
- Try opening the tutorial in an incognito/private window
