# Accessibility Standards (WCAG 2.1 AA)

> Requirements and patterns for creating accessible interfaces that work for all users.

---

## Overview

**Target Compliance:** WCAG 2.1 Level AA

WCAG is organized around 4 principles (POUR):
1. **Perceivable** - Users must be able to perceive the information
2. **Operable** - Users must be able to operate the interface
3. **Understandable** - Users must be able to understand the information and operation
4. **Robust** - Content must be robust enough to work with assistive technologies

---

## 1. Perceivable

### 1.1 Text Alternatives

#### 1.1.1 Non-text Content (Level A)
All non-text content must have text alternatives.

```html
<!-- Images with meaning -->
<img src="status-active.svg" alt="Status: Active">

<!-- Decorative images -->
<img src="decoration.svg" alt="" role="presentation">

<!-- Icons with labels -->
<button aria-label="Close dialog">
  <svg>...</svg>
</button>

<!-- Complex images -->
<figure>
  <img src="flow-diagram.png" alt="Irrigation flow diagram">
  <figcaption>Detailed description of flow stages...</figcaption>
</figure>
```

**iCentral Application:**
- All status icons need alt text or aria-labels
- Map markers need descriptive labels
- Charts need text summaries

---

### 1.3 Adaptable

#### 1.3.1 Info and Relationships (Level A)
Information and relationships conveyed through presentation must be programmatically determinable.

```html
<!-- Use semantic HTML -->
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/dashboard">Dashboard</a></li>
  </ul>
</nav>

<!-- Form structure -->
<fieldset>
  <legend>Retrieve Options</legend>
  <label for="zone">Zone</label>
  <select id="zone">...</select>
</fieldset>

<!-- Tables with headers -->
<table>
  <caption>Irrigation Schedule</caption>
  <thead>
    <tr>
      <th scope="col">Zone</th>
      <th scope="col">Start Time</th>
    </tr>
  </thead>
</table>
```

#### 1.3.4 Orientation (Level AA)
Content must not restrict view to single orientation unless essential.
- Allow both portrait and landscape
- Don't lock orientation unless necessary (e.g., full-screen maps)

#### 1.3.5 Identify Input Purpose (Level AA)
Input fields collecting user info must have programmatic purpose.

```html
<input type="email" autocomplete="email" name="email">
<input type="tel" autocomplete="tel" name="phone">
```

---

### 1.4 Distinguishable

#### 1.4.1 Use of Color (Level A)
Color cannot be the only means of conveying information.

```html
<!-- Bad: Color only -->
<span class="status-red">Offline</span>

<!-- Good: Color + icon + text -->
<span class="status-red">
  <svg aria-hidden="true"><!-- error icon --></svg>
  Offline
</span>
```

**iCentral Application:**
- Status indicators need icons + text, not just color
- Form errors need icons, not just red borders
- Charts need patterns, not just colors

#### 1.4.3 Contrast (Minimum) (Level AA)

| Element Type | Minimum Ratio | Examples |
|--------------|---------------|----------|
| Normal text (<18px/14px bold) | 4.5:1 | Body text, labels |
| Large text (≥18px/14px bold) | 3:1 | Headings, buttons |
| UI Components & Graphics | 3:1 | Icons, borders, focus rings |

**Tools:** WebAIM Contrast Checker, Stark plugin for Figma

#### 1.4.4 Resize Text (Level AA)
Text must be resizable up to 200% without loss of content or functionality.
- Use relative units (rem, em) not fixed px for text
- Test at 200% browser zoom

#### 1.4.10 Reflow (Level AA)
Content must reflow at 320px width (mobile) without horizontal scrolling.
- Responsive layouts
- No fixed-width containers for text content

#### 1.4.11 Non-text Contrast (Level AA)
UI components and graphics must have 3:1 contrast.
- Button borders, form field borders
- Icons and graphical indicators
- Focus indicators

#### 1.4.12 Text Spacing (Level AA)
No loss of content when text spacing is adjusted:
- Line height: 1.5× font size
- Paragraph spacing: 2× font size
- Letter spacing: 0.12× font size
- Word spacing: 0.16× font size

#### 1.4.13 Content on Hover or Focus (Level AA)
Content appearing on hover/focus must be:
- **Dismissible** - Can close without moving pointer
- **Hoverable** - Can move pointer to new content
- **Persistent** - Stays until dismissed or invalid

---

## 2. Operable

### 2.1 Keyboard Accessible

#### 2.1.1 Keyboard (Level A)
All functionality must be operable via keyboard.

**Required keyboard interactions:**
| Key | Action |
|-----|--------|
| Tab | Move to next focusable element |
| Shift+Tab | Move to previous focusable element |
| Enter/Space | Activate buttons, links |
| Arrow keys | Navigate within components (tabs, menus, radio groups) |
| Escape | Close modals, menus, cancel actions |

```html
<!-- Custom interactive elements need tabindex -->
<div role="button" tabindex="0" 
     onkeydown="handleKeyDown(event)" 
     onclick="handleClick()">
  Custom Button
</div>
```

#### 2.1.2 No Keyboard Trap (Level A)
Users must be able to navigate away from any component using keyboard.
- Modals trap focus but allow Escape to close
- Autocomplete lists allow Tab to exit

#### 2.1.4 Character Key Shortcuts (Level A)
Single-character shortcuts must be:
- Able to be turned off, or
- Able to be remapped, or
- Only active when component is focused

### 2.4 Navigable

#### 2.4.1 Bypass Blocks (Level A)
Provide skip links to bypass repeated content.

```html
<a href="#main-content" class="skip-link">Skip to main content</a>
```

#### 2.4.3 Focus Order (Level A)
Focus order must be logical and meaningful.
- Left-to-right, top-to-bottom in LTR languages
- Modal focus stays within modal
- Don't use positive tabindex values

#### 2.4.4 Link Purpose (Level A)
Link purpose must be determinable from link text or context.

```html
<!-- Bad -->
<a href="/details">Click here</a>

<!-- Good -->
<a href="/details">View zone details</a>
```

#### 2.4.6 Headings and Labels (Level AA)
Headings and labels must describe topic or purpose.

```html
<h1>Retrieve Flow</h1>
<h2>Active Zones</h2>
<h3>Zone Configuration</h3>
```

#### 2.4.7 Focus Visible (Level AA)
Keyboard focus must be visible.

```css
/* Ensure visible focus */
:focus {
  outline: 2px solid #005fcc;
  outline-offset: 2px;
}

/* Don't remove focus for keyboard users */
:focus:not(:focus-visible) {
  outline: none;
}
:focus-visible {
  outline: 2px solid #005fcc;
}
```

### 2.5 Input Modalities

#### 2.5.1 Pointer Gestures (Level A)
Multipoint/path-based gestures must have single-pointer alternatives.
- Pinch-zoom needs +/- buttons
- Swipe needs arrow buttons

#### 2.5.2 Pointer Cancellation (Level A)
- Down-event shouldn't trigger action (use up-event)
- Actions can be aborted or undone
- Exception: Essential down-event actions

#### 2.5.3 Label in Name (Level A)
Visual labels must be included in accessible names.

```html
<!-- Visual label matches accessible name -->
<button aria-label="Submit form">Submit</button> <!-- Good: includes "Submit" -->
<button aria-label="Send data">Submit</button> <!-- Bad: doesn't include "Submit" -->
```

#### 2.5.4 Motion Actuation (Level A)
Motion-triggered functions must have UI alternatives.
- "Shake to undo" needs an undo button

---

## 3. Understandable

### 3.1 Readable

#### 3.1.1 Language of Page (Level A)
```html
<html lang="en">
```

#### 3.1.2 Language of Parts (Level AA)
```html
<p>The French word for water is <span lang="fr">eau</span>.</p>
```

### 3.2 Predictable

#### 3.2.1 On Focus (Level A)
Focus alone should not trigger context changes.
- Don't auto-submit on field focus
- Don't auto-navigate on focus

#### 3.2.2 On Input (Level A)
Input changes shouldn't cause unexpected context changes.
- Don't auto-submit forms on input
- Warn before auto-saving

#### 3.2.3 Consistent Navigation (Level AA)
Navigation must appear in same relative order across pages.

#### 3.2.4 Consistent Identification (Level AA)
Components with same function must be identified consistently.
- Same icon for same function everywhere
- Same label text for same actions

### 3.3 Input Assistance

#### 3.3.1 Error Identification (Level A)
Errors must be identified and described in text.

```html
<div role="alert" aria-live="assertive">
  <p>Please correct the following errors:</p>
  <ul>
    <li>Zone name is required</li>
    <li>Start time must be in the future</li>
  </ul>
</div>
```

#### 3.3.2 Labels or Instructions (Level A)
Input fields need labels or instructions.

```html
<label for="zone-name">Zone Name</label>
<input id="zone-name" type="text" required>
<span class="hint">Enter a unique name for this zone</span>
```

#### 3.3.3 Error Suggestion (Level AA)
Provide suggestions for correcting errors.

```html
<span class="error">
  Invalid time format. Use HH:MM (e.g., 14:30)
</span>
```

#### 3.3.4 Error Prevention (Legal, Financial, Data) (Level AA)
For submissions that are legal/financial or modify/delete user data:
- Reversible, OR
- Checked for errors and user can correct, OR
- Confirmed before submission

---

## 4. Robust

### 4.1 Compatible

#### 4.1.1 Parsing (Level A)
HTML must be well-formed.
- No duplicate IDs
- Complete start/end tags
- Nested according to spec

#### 4.1.2 Name, Role, Value (Level A)
Custom components must expose name, role, value to assistive tech.

```html
<!-- Custom checkbox -->
<div role="checkbox" 
     aria-checked="false" 
     aria-labelledby="label1"
     tabindex="0">
</div>
<span id="label1">Enable notifications</span>
```

#### 4.1.3 Status Messages (Level AA)
Status messages must be announced without receiving focus.

```html
<!-- Success message -->
<div role="status" aria-live="polite">
  Settings saved successfully
</div>

<!-- Error message -->
<div role="alert" aria-live="assertive">
  Connection failed. Retrying...
</div>
```

---

## ARIA Patterns for iCentral

### Navigation Rail
```html
<nav aria-label="Main navigation">
  <ul role="menubar" aria-orientation="vertical">
    <li role="none">
      <a role="menuitem" href="/dashboard" aria-current="page">
        Dashboard
      </a>
    </li>
    <li role="none">
      <a role="menuitem" href="/retrieve">
        Retrieve Flow
      </a>
    </li>
  </ul>
</nav>
```

### Modal Dialog
```html
<div role="dialog" 
     aria-modal="true" 
     aria-labelledby="modal-title"
     aria-describedby="modal-desc">
  <h2 id="modal-title">Confirm Retrieve</h2>
  <p id="modal-desc">Are you sure you want to start the retrieve operation?</p>
  <button>Cancel</button>
  <button>Confirm</button>
</div>
```

### Status Indicator
```html
<div role="status" aria-live="polite" aria-atomic="true">
  <span class="status-badge status-active">
    <svg aria-hidden="true"><!-- icon --></svg>
    Zone Active
  </span>
</div>
```

### Data Table
```html
<table aria-label="Zone status">
  <thead>
    <tr>
      <th scope="col" aria-sort="ascending">Zone Name</th>
      <th scope="col">Status</th>
      <th scope="col">Actions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Zone A</th>
      <td>Active</td>
      <td>
        <button aria-label="Edit Zone A">Edit</button>
        <button aria-label="Delete Zone A">Delete</button>
      </td>
    </tr>
  </tbody>
</table>
```

---

## Testing Checklist

### Automated Testing
- [ ] axe DevTools audit passes
- [ ] WAVE evaluation passes
- [ ] Lighthouse accessibility score ≥90

### Manual Testing
- [ ] Keyboard-only navigation (Tab, Enter, Escape, Arrows)
- [ ] Screen reader testing (VoiceOver, NVDA)
- [ ] 200% zoom test
- [ ] Color contrast verification
- [ ] Focus visibility check

### Real Device Testing
- [ ] iOS VoiceOver
- [ ] Android TalkBack
- [ ] Desktop screen readers

---

## Quick Reference

| Requirement | Standard | Check |
|-------------|----------|-------|
| Text contrast | 4.5:1 (normal), 3:1 (large) | Contrast checker |
| UI contrast | 3:1 | Contrast checker |
| Touch targets | 44×44px minimum | Measure |
| Focus visible | 2px outline minimum | Visual inspection |
| Alt text | All meaningful images | Code review |
| Labels | All form inputs | Code review |
| Headings | Logical hierarchy | Code review |
| Keyboard | All functions accessible | Manual test |
