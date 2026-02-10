# Modal

> Toro Design System - Modal Dialog Components

## Overview

Modals are overlay dialogs that focus user attention on a specific task or information. They interrupt the current workflow and require user action to dismiss.

---

## Modal (Main)

**Component ID**: `4341:11639`  
**Component Key**: `3523ac9cc676be229e63356cef5ff0d62cab30d5`  
**Variants**: 2

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Size** | Default, Small | Default |

### Sizes
| Size | Width | Use Case |
|------|-------|----------|
| **Default** | 560px | Forms, detailed content |
| **Small** | 400px | Confirmations, simple dialogs |

---

## Anatomy

### Structure
```
┌─────────────────────────────────────┐
│ Header                           ✕  │ ← Close button
├─────────────────────────────────────┤
│                                     │
│ Body Content                        │
│                                     │
├─────────────────────────────────────┤
│            [Cancel] [Primary]       │ ← Footer actions
└─────────────────────────────────────┘
```

### Header
- **Height**: 64px
- **Padding**: 24px
- **Title**: Heading/H5 (20px, Bold)
- **Close button**: Icon button, top-right

### Body
- **Padding**: 24px
- **Max-height**: 60vh (scrollable)
- **Content**: Any component/text

### Footer
- **Height**: 72px
- **Padding**: 24px
- **Alignment**: Right-aligned buttons
- **Spacing**: 12px between buttons

---

## Backdrop

- **Color**: Neutral/90 at 60% opacity
- **Interaction**: Click to close (optional)
- **Animation**: Fade in 200ms

---

## Animation

### Open
- Backdrop: Fade in 200ms
- Modal: Scale from 95% + fade in 200ms
- Timing: ease-out

### Close
- Modal: Scale to 95% + fade out 150ms
- Backdrop: Fade out 150ms
- Timing: ease-in

---

## Modal Types

### Confirmation Dialog
For destructive or important actions.
- Small size
- Clear question
- Two buttons: Cancel (Secondary) + Confirm (Primary or Negative)

### Form Dialog
For data entry within a modal.
- Default size
- Form fields in body
- Validation before submit

### Information Dialog
For displaying information or alerts.
- Either size
- Content in body
- Single button to dismiss

### Multi-Step Dialog
For wizards or multi-page flows.
- Default size
- Step indicator in header
- Back/Next navigation
- Progress indication

---

## Base Card

**Component ID**: `6602:2662`  
**Component Key**: `87c09aae399b93fc37398449d4a0a54eb3d889bc`  
**Variants**: 2

Base card container used within modals for grouped content.

---

## Countdown

**Component ID**: `6602:2665`  
**Component Key**: `d4fdf69dce66c40bea2ae264b1d77bdd2d4f2461`  
**Variants**: 6

Countdown animation component for timed actions.

### Properties
| Property | Options |
|----------|---------|
| **Countdown** | 1, 2, 3, 4, 5, Spinner |

---

## Usage Guidelines

### When to Use
- Confirmation of destructive actions
- Forms that shouldn't leave the page
- Important information requiring acknowledgment
- Tasks that should be completed before continuing

### When NOT to Use
- Non-critical information (use Toast instead)
- Long, complex forms (use a dedicated page)
- Frequent or repetitive tasks
- Content that should be easily dismissed

### Content Guidelines
- **Title**: Clear, action-oriented
- **Body**: Concise, necessary information only
- **Buttons**: Clear action labels (not just "OK/Cancel")

### Accessibility
- Focus trapped within modal
- Escape key closes modal
- Return focus to trigger on close
- Announce modal to screen readers
- Semantic role="dialog"

---

## Button Patterns

### Standard
```
[Cancel (Secondary)] [Primary Action (Primary)]
```

### Destructive
```
[Cancel (Secondary)] [Delete (Primary/Negative)]
```

### Single Action
```
                              [Got it (Primary)]
```

### Multi-step
```
[Back (Minimal)]              [Next (Primary)]
```

---

## Z-Index

| Layer | Z-Index |
|-------|---------|
| Modal Backdrop | 1000 |
| Modal Container | 1001 |
| Modal Content | 1002 |
| Dropdowns in Modal | 1003 |
| Tooltips in Modal | 1004 |

---

## Responsive Behavior

### Desktop (≥768px)
- Centered in viewport
- Fixed width (400px or 560px)
- Max-height: 80vh

### Mobile (<768px)
- Full width with 16px margin
- Bottom-aligned (slide up)
- Max-height: 90vh
- Larger touch targets

---

## Figma Component Keys

```javascript
// Modal components
'Modal': '3523ac9cc676be229e63356cef5ff0d62cab30d5'
'Base Card': '87c09aae399b93fc37398449d4a0a54eb3d889bc'
'Countdown': 'd4fdf69dce66c40bea2ae264b1d77bdd2d4f2461'

// Used within modals
'Button': '1150e1862b4140a1931ce208d5912d56721d4153'
```

---

## Related Components

- **Button** - Modal actions
- **Form Fields** - Modal forms
- **Toast** - For non-blocking feedback after modal action
