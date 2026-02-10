# Toast

> Toro Design System - Toast Notification Components

## Overview

Toasts are brief, non-blocking notifications that provide feedback about an action. They appear temporarily and auto-dismiss, allowing users to continue their work without interruption.

---

## Toast Component

**Component ID**: `4495:3058`  
**Component Key**: `a223cbcedf9672d3e0dc7be712d17700d62b2cb2`  
**Variants**: 2

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **CTA** | True, False | False |

### Variants
- **Without CTA**: Message only, auto-dismiss
- **With CTA**: Message + action button, may require interaction

---

## Anatomy

### Basic Toast
```
┌─────────────────────────────────────────────┐
│ [Icon]  Message text here                 ✕ │
└─────────────────────────────────────────────┘
```

### Toast with CTA
```
┌─────────────────────────────────────────────┐
│ [Icon]  Message text here     [Action]    ✕ │
└─────────────────────────────────────────────┘
```

### Dimensions
- **Min-width**: 300px
- **Max-width**: 500px
- **Height**: Auto (content-based)
- **Padding**: 16px
- **Border-radius**: 8px

---

## Toast Types

### Success
- **Icon**: Checkmark circle
- **Color**: Positive/Base (`#32B832`)
- **Use**: Action completed successfully

### Error
- **Icon**: X circle or alert
- **Color**: Negative/Base (`#FF4019`)
- **Use**: Action failed, error occurred

### Warning
- **Icon**: Warning triangle
- **Color**: Warning/Base (`#F5A623`)
- **Use**: Action succeeded with caveats

### Information
- **Icon**: Info circle
- **Color**: Informative/Base (`#3079F0`)
- **Use**: Neutral information, tips

---

## Position

### Placement Options
- **Top-right** (default): Best for desktop
- **Top-center**: High visibility
- **Bottom-right**: Less intrusive
- **Bottom-center**: Mobile-friendly

### Offset
- **From edge**: 24px
- **From other toasts**: 12px (stack)

---

## Timing

### Auto-dismiss
- **Default**: 5 seconds
- **Error toasts**: 8 seconds (more time to read)
- **With CTA**: No auto-dismiss (user must interact)

### Animation
- **Enter**: Slide in + fade (300ms)
- **Exit**: Slide out + fade (200ms)
- **Timing**: ease-out

---

## Stacking

When multiple toasts appear:
1. New toasts appear at top of stack
2. Older toasts shift down
3. Max visible: 3 toasts
4. Older toasts dismissed when limit reached

```
┌─────────────────────────────────────────┐
│ Newest toast                            │
└─────────────────────────────────────────┘
         ↓ 12px gap
┌─────────────────────────────────────────┐
│ Middle toast                            │
└─────────────────────────────────────────┘
         ↓ 12px gap
┌─────────────────────────────────────────┐
│ Oldest toast                            │
└─────────────────────────────────────────┘
```

---

## Interaction

### Dismissal
- **Auto-dismiss**: After timeout
- **Close button**: Manual dismiss (✕)
- **Swipe**: Swipe away on touch devices
- **Hover**: Pause auto-dismiss timer

### CTA Interaction
- Click CTA triggers action
- Toast dismisses after action
- Action should be single-click (no forms)

---

## Content Guidelines

### Message Length
- **Max characters**: 100
- **Single line** preferred
- **Two lines** acceptable for complex messages

### Message Style
- Start with result ("Settings saved")
- Be specific ("3 controllers updated")
- Avoid jargon
- Use sentence case

### Examples
| Type | Good | Avoid |
|------|------|-------|
| Success | "Watering plan saved" | "Operation completed successfully" |
| Error | "Couldn't connect to controller" | "Error code 500" |
| Warning | "Plan will start in 5 minutes" | "Warning: check your settings" |
| Info | "3 new sensors available" | "FYI: Information update" |

---

## CTA Patterns

### Undo Actions
```
"Watering plan deleted" [Undo]
```

### View Details
```
"Report generated" [View]
```

### Retry Failed Actions
```
"Sync failed" [Retry]
```

---

## Accessibility

### Requirements
- `role="status"` or `role="alert"` (for errors)
- `aria-live="polite"` (info/success) or `aria-live="assertive"` (errors)
- Focus not moved to toast
- Close button keyboard accessible
- Screen reader announces message

### Color Independence
- Don't rely on color alone
- Icon indicates type
- Text describes status

---

## Usage Guidelines

### Do's
- Use for brief, contextual feedback
- Auto-dismiss informational toasts
- Provide undo for reversible actions
- Stack multiple toasts orderly

### Don'ts
- Don't use for critical errors (use Modal instead)
- Don't include forms or complex interactions
- Don't show more than 3 toasts at once
- Don't use for persistent information

---

## Figma Component Keys

```javascript
// Toast component
'Toast': 'a223cbcedf9672d3e0dc7be712d17700d62b2cb2'

// Used within toasts
'Button': '1150e1862b4140a1931ce208d5912d56721d4153' // For CTA variant
```

---

## Related Components

- **Modal** - For critical feedback requiring action
- **Alert Panel** - For persistent page-level alerts
- **Tooltip** - For hover-triggered hints
