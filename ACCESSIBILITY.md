## Quick checklist for your library
* ✅ No fixed <h*> in reusable components
* ✅ Use as or level props
* ✅ Styling is independent of semantic tag
* ✅ Offer slot-based escape hatches
* ✅ Document accessibility responsibility

### “unstyled” or “headless” variants for maximum flexibility
```js
<template>
  <div class="card">
    <slot name="title" />
    <slot />
  </div>
</template>
```

### Usage
```js
<Card>
  <template #title>
    <h3>Accessible Title</h3>
  </template>
</Card>
```

---

### A semantic “as” prop
```vue
<script setup>
defineProps({
  title: String,
  as: {
    type: String,
    default: 'h2'
  }
})
</script>

<template>
  <component :is="as" class="card-title">
    {{ title }}
  </component>
</template>

### Usage
```vue
<Card title="Section" as="h3" />
```

---
---

## Rules for Links

## 🔗 Accessible Links — PR Review Checklist

### ✅ Semantics & Structure
- [ ] All links use proper `<a>` elements  
- [ ] Every link includes a valid `href` attribute  
- [ ] No “fake links” (e.g., `<span>`/`<div>` with click handlers)  

---

### ✅ Links vs Buttons
- [ ] Links are used **only for navigation**  
- [ ] Buttons are used **only for actions** (e.g., modals, toggles)  
- [ ] No links styled as buttons unless they navigate  

---

### ✅ Link Text Quality
- [ ] Link text is **descriptive and specific**  
- [ ] Link purpose is clear **out of context**  
- [ ] No vague text like “click here” or “learn more”  
- [ ] Link text does **not include the word “link”**  

---

### ✅ Accessible Naming
- [ ] Link has **programmatically determinable text** (inside `<a>`)  
- [ ] No raw URLs used as link text unless meaningful  
- [ ] Additional context provided via ARIA if visible text is unclear  

---

### ✅ Consistency
- [ ] Identical link text always goes to the **same destination**  
- [ ] Different destinations have **unique link text**  
- [ ] No duplicate labels pointing to different URLs  

---

### ✅ Behavior Disclosure
- [ ] Links opening new tabs/windows are clearly indicated  
- [ ] External links are identified (if applicable)  
- [ ] File downloads (PDF, Word, etc.) are labeled with file type  
- [ ] Icons (if used) include appropriate alt text or ARIA labels  

---

### ✅ Visual Design
- [ ] Links are visually distinguishable from surrounding text  
- [ ] Links are not identified by **color alone**  
- [ ] Contrast between link text and body text is ≥ 3:1 (if color-only distinction is used)  
- [ ] Underlines are present (or equivalent strong visual cue)  

---

### ✅ Focus & Interaction
- [ ] Links have a **visible focus indicator**  
- [ ] Focus state is clear and easy to see  
- [ ] Default focus is not removed without replacement  

---

### ✅ Keyboard Accessibility
- [ ] All links are reachable via keyboard (Tab key)  
- [ ] Links can be activated with keyboard (Enter key)  
- [ ] No keyboard traps or skipped elements  

---

### ✅ Screen Reader Experience
- [ ] Links make sense when read in a **list of links**  
- [ ] No ambiguity when navigating without surrounding content  

---

### 🚫 Common Anti-Patterns to Flag
- [ ] “Click here” / “Read more” without context  
- [ ] JavaScript-only links without `<a>`  
- [ ] Links that look like buttons but navigate (or vice versa)  
- [ ] Missing focus styles  
- [ ] Multiple identical links with different destinations  

---

**Reviewer Note:**  
If any item fails, request changes before approval—link accessibility directly impacts navigation, usability, and WCAG compliance.

---

## Focusable elements SHOULD have enhanced visual focus indicator styles.
https://dequeuniversity.com/class/semantic-structure-wcag-2.2/links/visual-focus-indicator

Although not typically required for minimum compliance with guidelines, users with low vision can benefit greatly from enhanced visual focus indicators on links, buttons, form elements, and other focusable items. Enhancements can include a different background color, different font color, outline, or border.

### When creating enhanced visual focus indicators, consider all of the following:

+ links — a:focus {...}
+ buttons — button:focus {...}
+ inputs — note that a single style may be sufficient for all inputs, depending on the design (e.g. input:focus {...}, but the styles can also be specified for individual inputs:
    + text inputs — input[type=text]:focus {...}
    + image inputs — input[type=image]:focus {...}
    + submit buttons — input[type=submit]:focus {...}
    + radio buttons — input[type=radio]:focus {...}
    + All other input types
+ checkboxes — input[type=checkbox]:focus {...}
+ drop-down selection inputs — select:focus {...}
+ textarea fields — textarea:focus {...}

#### ARIA controls:

+ ARIA links — [role=link]:focus {...}
+ ARIA buttons — [role=button]:focus {...}
+ ARIA inputs — [role=radio], [role=checkbox], etc.
+ ARIA tabs — [role=tab]:focus {...}
+ All other focusable custom ARIA controls
+ All other focusable items

---

Page Title
Title for Every Page
The page <title> MUST be present and MUST contain text.
The page <title> MUST be updated when the web address changes.
Meaningful Page Title
The page <title> MUST be accurate and informative.
If a page is the result of a user action or scripted change of context, the text of the <title> SHOULD describe the result or change of context to the user.
The <title> SHOULD be concise.
The page <title> SHOULD be unique, if possible.
Unique information SHOULD come first in the <title>.
The page <title> SHOULD match (or be very similar to) the top heading in the main content.
Language
Primary Language of Page
The primary language of the page MUST be identified accurately on the <html> element.
The primary language of the page MUST be identified with a valid value on the <html> element.
Language of Parts Within the Page
Inline language changes MUST be identified with a valid lang attribute.
Language Codes
The language code MUST be valid.
Landmarks
Creating Landmarks (HTML 5, ARIA)
Landmarks SHOULD be used to designate pre-defined parts of the layout (<header>, <nav>, <main>, <footer>, etc.).
Best Practices for Landmarks
All text SHOULD be contained within a landmark region.
Multiple instances of the same type of landmark SHOULD be distinguishable by different programmatically determinable labels (aria-label or aria-labelledby).
A page SHOULD NOT contain more than one instance of each of the following landmarks: banner, main, and contentinfo.
The total number of landmarks SHOULD be minimized to the extent appropriate for the content.
Backward Compatibility
Landmarks SHOULD be made backward compatible.
General UI Components
In content implemented using markup languages, the purpose of User Interface Components, icons, and regions MAY be programmatically determinable.
Headings
Real Headings
Text that acts as a heading visually or structurally MUST be designated as a true heading in the markup.
Text that does not act as a heading visually or structurally MUST NOT be marked as a heading.
Meaningful Text
Headings MUST be accurate and informative.
Heading text SHOULD be concise and relatively brief.
Outline/Hierarchy of Content
Headings SHOULD convey a clear and accurate structural outline of the sections of content of a web page.
Headings SHOULD NOT skip hierarchical levels.
Heading Level 1 Best Practices
The beginning of the main content SHOULD start with <h1>.
Most web pages SHOULD have only one <h1>.
Links
Designate Links Correctly
Links MUST be semantically designated as such.
Links and buttons SHOULD be designated semantically according to their functions.
Link Text
A link MUST have programmatically determinable text, as determined by the accessible name calculation algorithm.
The purpose of each link SHOULD be able to be determined from the link text alone.
The link text SHOULD NOT repeat the role ("link").
Features such as labels, names, and text alternatives for content that has the same functionality across multiple web pages MUST be consistently identified.
Links to External Sites, New Windows, Files
A link that opens in a new window or tab SHOULD indicate that it opens in a new window or tab.
A link to a file or destination in an alternative or non-web format SHOULD indicate the file or destination type.
A link to an external site MAY indicate that it leads to an external site.
Visually Distinguishable from Text
Links MUST be visually distinguishable from surrounding text.
Visual Focus Indicator
All focusable elements MUST have a visual focus indicator when in focus.
Focusable elements SHOULD have enhanced visual focus indicator styles.
Navigation Between Pages
Navigation Lists
A navigation list SHOULD be designated with the <nav> element or role="navigation".
A navigation list SHOULD include a visible method of informing users which page within the navigation list is the currently active/visible page.
A navigation list SHOULD include a method of informing blind users which page within the navigation list is the currently active/visible page.
Consistency
Navigation patterns that are repeated on web pages MUST be presented in the same relative order each time they appear and MUST NOT change order when navigating through the site.
[Added in WCAG 2.2] Certain help mechanisms that are repeated on multiple web pages MUST occur in the same relative order to other page content, unless a change is initiated by the user.
Navigation Within Pages
Skip Navigation Links
A keyboard-functional "skip" link SHOULD be provided to allow keyboard users to navigate directly to the main content.
The "skip link" SHOULD be the first focusable element on the page.
A skip link MUST be either visible at all times or visible on keyboard focus.
Table of Contents
A table of contents for the page MAY be included at the top of the content or in the header.
If a table of contents for the page is included, it SHOULD reflect the heading structure of the page.
Reading Order and Tab/Focus Order
The reading order MUST be logical and intuitive.
The navigation order of focusable elements MUST be logical and intuitive.
tabindex of positive values SHOULD NOT be used.
Paginated Views
A paginated view SHOULD include a visible method of informing users which view is the currently active/visible view.
A paginated view SHOULD include a method of informing blind users which view is the currently active/visible view.
Single-Key Shortcuts
If a single-character-key shortcut exists, then at least one of the following MUST be true: single-character-key shortcuts can be turned off, remapped, or are only active when the relevant user interface component is in focus.
Tables
Semantic Markup for Tabular Data
Tabular data SHOULD be represented in a <table>.
Table Caption/Name
Data tables SHOULD have a programmatically associated caption or name.
The name/caption of a data table SHOULD describe the identity or purpose of the table accurately, meaningfully, and succinctly.
The name/caption of each data table SHOULD be unique within the context of other tables on the same page.
Table Headers
Table headers MUST be designated with <th>.
Data table header text MUST accurately describe the category of the corresponding data cells.
Simple Header Associations
Table data cells MUST be associated with their corresponding header cells.
Grouped Header Associations
Table data group headers MUST be associated with their corresponding data cell groups.
Complex Header Associations
Header/data associations that cannot be designated with <th> and scope MUST be designated with headers plus id.
Nested or Split Tables
Data table headers and data associations MUST NOT be referenced across nested, merged, or separate tables.
Table Summary
A summary MAY be provided for data tables.
A data table summary, if provided, SHOULD make the table more understandable to screen reader users.
Layout Tables
Tables SHOULD NOT be used for the purpose of purely visual (non-data) layout.
Layout tables MUST NOT contain data table markup.
Lists
Semantic Markup for Lists
Lists MUST be constructed using the appropriate semantic markup.
Iframes
Frame Titles
Iframes that convey content to users MUST have a non-empty title attribute.
The iframe title MUST be accurate and descriptive.
Frames MUST have a unique title (in the context of the page).
Page Title Within an Iframe
The source page of an iframe MUST have a valid, meaningful <title>.
Semantic Structure Across Iframes
The heading hierarchy of an iframe SHOULD be designed to fit within the heading hierarchy of the parent document, if possible.
Hiding iframes that don't contain meaningful content
Hidden frames or frames that do not convey content to users SHOULD be hidden from assistive technologies using aria-hidden="true".
Other Semantic Elements
<strong> and <em>
Critical emphasis in the text SHOULD be conveyed through visual styling.
Critical emphasis in the text SHOULD be conveyed in a text-based format.
<blockquote> and <q>
The <blockquote> element SHOULD be used to designate long (block level) quotations.
The <blockquote> element SHOULD NOT be used for visual styling alone.
The <q> element (for inline quotations) SHOULD NOT be used as the only way to designate quotations.
<code>, <pre>
Code SHOULD be marked with the <code> element.
Blocks of code SHOULD be formatted with the <pre> element.
Strikethrough/Delete and Insert
Strikethrough text SHOULD be marked with the <del> element.
Critical strikethrough text MUST be supplemented with a text-based method to convey the meaning of the strikethrough.
Text designated for insertion SHOULD be marked with the <ins> element.
Critical text designated for insertion MUST be supplemented with a text-based method to convey the meaning of the insertion.
Highlighting (<mark>)
Highlighted text SHOULD be marked with the <mark> element.
Critical highlighted text SHOULD be supplemented with a text-based method to convey the meaning of the highlighting.