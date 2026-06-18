# Accessibility Testing Checklist

## Basic Accessibility Requirements

### Images
- Ensure **all images have an `alt` attribute**.
- Decorative images should use `alt=""`.
- Informative images should have meaningful alternative text.

### Forms
- Ensure **all form input elements have associated labels**.
- Use the `<label>` element with the `for` attribute matching the input's `id`.
- Verify labels are descriptive and clearly identify the purpose of each form control.

### Data Tables
- Ensure **header cells are marked using `<th>` elements**.
- Use appropriate row and column headers.
- Verify screen readers can correctly identify table relationships.

### Page Title
- Ensure **every page has a unique and descriptive `<title>` element**.
- The title should accurately reflect the page content.

### Color Usage
- Ensure **color is not the only visual means of conveying information**.
- Provide additional indicators such as:
  - Text labels
  - Icons
  - Patterns
  - Underlines
  - Shapes

---

## Navigation and Structure

### Skip Navigation Link
- Verify the site provides a **"Skip to Main Content"** link near the top of the page.
- Confirm the link is visible when focused via keyboard.
- Ensure it moves focus directly to the main content area.

### Heading Structure
- Verify content begins with a single **`<h1>`** heading.
- Ensure headings follow a logical hierarchy:
  - `<h1>`
  - `<h2>`
  - `<h3>`
  - etc.
- Avoid skipping heading levels.

### Landmark Structure
- Verify appropriate HTML landmarks are used:
  - `<header>`
  - `<nav>`
  - `<main>`
  - `<aside>`
  - `<footer>`
- Ensure the primary content is contained within a **`<main>`** landmark.

### Screen Reader Navigation
- Verify screen reader users can navigate the page using:
  - Headings
  - Landmarks
  - Lists
  - Tables (when applicable)

---

## Keyboard Accessibility

### Keyboard Navigation
- Navigate through the page using only the **Tab**, **Shift+Tab**, **Enter**, and **Space** keys.
- Verify all interactive elements are accessible.

### Focus Management
- Ensure keyboard focus is visible at all times.
- Verify focus order follows a logical sequence.

### Interactive Elements
- Confirm the following can be accessed and activated via keyboard:
  - Links
  - Buttons
  - Form controls
  - Menus
  - Dialogs
  - Accordions
  - Tabs

### Focusable Elements
- Ensure only actionable elements receive keyboard focus.
- Non-interactive elements should not be focusable unless necessary.

### Functionality Without a Mouse
- Verify all page features and workflows can be completed using only a keyboard.
- Ensure there are no keyboard traps.

---

## Pass/Fail Summary

| Check | Status | Notes |
|--------|--------|--------|
| All images have alt attributes | ☐ Pass ☐ Fail | |
| All form controls have labels | ☐ Pass ☐ Fail | |
| Data table headers use `<th>` | ☐ Pass ☐ Fail | |
| Page has a descriptive title | ☐ Pass ☐ Fail | |
| Information is not conveyed by color alone | ☐ Pass ☐ Fail | |
| Skip to main content link exists | ☐ Pass ☐ Fail | |
| Proper heading hierarchy | ☐ Pass ☐ Fail | |
| Appropriate landmark structure | ☐ Pass ☐ Fail | |
| Keyboard navigation works | ☐ Pass ☐ Fail | |
| Focus indicators are visible | ☐ Pass ☐ Fail | |
| All interactive elements are keyboard accessible | ☐ Pass ☐ Fail | |
| Site is fully usable without a mouse | ☐ Pass ☐ Fail | |


### Page Title

Good Example: Title with Search Text
The title includes the text of the search.
```
<title>"Warranty" - Search Results</title>
```
Bad Example: Generic Title
The title does not include the text of the search.
```
<title>Search Results</title>
```