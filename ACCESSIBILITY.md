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

