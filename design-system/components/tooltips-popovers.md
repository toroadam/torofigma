# Tooltips & Popovers

> Toro Design System - Tooltip and Popover Components

## Overview

Tooltips and popovers provide contextual information on hover or focus. Tooltips are brief text hints, while popovers can contain richer content including images and actions.

---

## Tooltip

**Component ID**: `4563:3629`  
**Component Key**: `77f7c89af227cd537a6f0d635747cfdce59d01a0`  
**Variants**: 6

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Type** | Default, Timestamp, Stacked | Default |
| **Caret Position** | Bottom, Top | Bottom |

### Types

#### Default
- Simple text tooltip
- Single line preferred
- Max 2 lines

#### Timestamp
- Shows time information
- Format: "Apr 12, 2024 at 2:30 PM"
- Used for dates, last updated, etc.

#### Stacked
- Multiple lines of information
- Label + value pairs
- Used for data details

---

## Tooltip Anatomy

```
Caret Top:
       ▲
┌──────────────────┐
│  Tooltip text    │
└──────────────────┘

Caret Bottom:
┌──────────────────┐
│  Tooltip text    │
└──────────────────┘
       ▼
```

### Dimensions
- **Padding**: 8px 12px
- **Border-radius**: 4px
- **Max-width**: 280px
- **Background**: Neutral/90 (`#1B232C`)
- **Text**: Body/Extra Small, white

---

## Popover

**Component ID**: `2338:90832`  
**Component Key**: `e5ea37392e993da30b1051159b62509dc9cfaf49`  
**Variants**: 6

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Arrow Position** | Bottom Center, Bottom Left, Bottom Right | Bottom Center |
| **Image** | Yes, No | No |

### Variants
- **Without Image**: Text content only
- **With Image**: Image + text content

---

## Popover Anatomy

```
Arrow at Bottom Center:
┌────────────────────────────────┐
│ [Image (optional)]             │
│                                │
│ Title                          │
│ Description text here with    │
│ more details about the item.  │
│                                │
│ [Action Button (optional)]     │
└────────────────────────────────┘
              ▼
```

### Dimensions
- **Width**: 280px - 360px
- **Padding**: 16px
- **Border-radius**: 8px
- **Background**: White (On Light) or Neutral/80 (On Dark)
- **Shadow**: Elevation/3

### Sections
- **Image**: Optional, 16:9 or 4:3 ratio
- **Title**: Heading/H6 (16px, Bold)
- **Description**: Body/Small, Neutral/60
- **Actions**: Optional buttons

---

## Positioning

### Tooltip Positions
1. **Top** (preferred): Above trigger, caret at bottom
2. **Bottom**: Below trigger, caret at top
3. **Left/Right**: Side positions for cramped spaces

### Popover Positions
1. **Above**: Arrow at bottom (Bottom Center/Left/Right)
2. **Below**: Arrow at top (not in current variants)

### Collision Detection
- Reposition if outside viewport
- Maintain 8px minimum from edges
- Prefer vertical flip over horizontal

---

## Interaction

### Tooltip Trigger
- **Hover**: Show after 300ms delay
- **Focus**: Show immediately
- **Touch**: Show on long-press (500ms)

### Tooltip Dismiss
- **Mouse leave**: Hide after 200ms
- **Focus out**: Hide immediately
- **Scroll**: Hide immediately

### Popover Trigger
- **Click**: Toggle visibility
- **Hover** (optional): For information popovers

### Popover Dismiss
- **Click outside**: Close
- **Escape key**: Close
- **Click trigger again**: Close

---

## Animation

### Tooltip
- **Enter**: Fade in + slight scale (150ms)
- **Exit**: Fade out (100ms)
- **Delay**: 300ms before show

### Popover
- **Enter**: Fade in + slide (200ms)
- **Exit**: Fade out + slide (150ms)
- **Origin**: From arrow position

---

## Content Guidelines

### Tooltip Content
- **Max length**: 60 characters
- **No interaction**: Pure information
- **No required reading**: Users may miss it
- **Supplementary**: Enhances, doesn't replace, visible UI

### Popover Content
- **Structured**: Title + description
- **Scannable**: Key information visible
- **Optional action**: Single CTA maximum
- **Self-contained**: Complete without context

---

## Tooltip Examples

### Icon Hint
```
┌────────────┐
│  Settings  │
└────────────┘
```

### Truncated Text
```
┌──────────────────────────────────┐
│  North Field Controller - Site A │
└──────────────────────────────────┘
```

### Timestamp
```
┌─────────────────────────┐
│  Last updated:          │
│  Apr 12, 2024 at 2:30 PM│
└─────────────────────────┘
```

### Stacked Data
```
┌────────────────────┐
│  Runtime: 2h 15m   │
│  Zones: 12         │
│  Status: Active    │
└────────────────────┘
```

---

## Popover Examples

### Map Pin Detail
```
┌────────────────────────────┐
│ [Controller Image]         │
│                            │
│ North Field Controller     │
│ Status: Running            │
│ Runtime: 1h 23m remaining  │
│                            │
│      [View Details]        │
└────────────────────────────┘
```

### Feature Hint
```
┌────────────────────────────┐
│ Smart Scheduling           │
│                            │
│ Automatically adjusts      │
│ watering based on weather  │
│ forecasts and soil sensors.│
│                            │
│      [Learn More]          │
└────────────────────────────┘
```

---

## Accessibility

### Tooltip
- `role="tooltip"`
- `aria-describedby` linking trigger to tooltip
- Keyboard accessible (focus trigger shows tooltip)
- Not for essential information

### Popover
- `role="dialog"` or `role="menu"` depending on content
- `aria-expanded` on trigger
- Focus management (trap if interactive)
- Escape closes popover

---

## Z-Index

| Layer | Z-Index |
|-------|---------|
| Tooltip | 1100 |
| Popover | 1050 |
| Dropdown | 1000 |

---

## Figma Component Keys

```javascript
// Tooltip & Popover
'Tooltip': '77f7c89af227cd537a6f0d635747cfdce59d01a0'
'Popover': 'e5ea37392e993da30b1051159b62509dc9cfaf49'
```

---

## Related Components

- **Dropdown Menu** - For action menus
- **Modal** - For complex interactions
- **Toast** - For status feedback
