# Iconography

> Toro Design System - Icon Guidelines

## Overview

Icons in the Toro Design System provide visual communication, enhance usability, and maintain brand consistency. This document covers icon usage, sizing, and implementation guidelines.

---

## Icon Sizes

### Standard Sizes

| Size | Dimensions | Use Case |
|------|------------|----------|
| **Extra Small** | 16×16px | Inline with small text, badges |
| **Small** | 20×20px | Form field icons, compact UI |
| **Default** | 24×24px | Navigation, buttons, general UI |
| **Large** | 32×32px | Feature highlights, empty states |
| **Extra Large** | 48×48px | Hero sections, large touch targets |

### Size by Context

| Context | Size |
|---------|------|
| Navigation items | 24px |
| Button with text | 20px |
| Icon-only button | 24px |
| Form field prefix/suffix | 20px |
| Table cell | 20px |
| Card header | 24px |
| Empty state | 48px |
| Mobile bottom nav | 24px |
| Tooltip trigger | 16px |

---

## Icon Colors

### Color Application

Icons typically inherit text color or use semantic colors:

| Context | Color | Hex |
|---------|-------|-----|
| **Default** | Neutral/60 | `#6C7680` |
| **On dark background** | White | `#FFFFFF` |
| **Hover/Active** | Neutral/80 | `#3D464F` |
| **Disabled** | Neutral/30 | `#AEB6BE` |
| **Success** | Positive/Base | `#32B832` |
| **Error** | Negative/Base | `#FF4019` |
| **Warning** | Warning/Base | `#F5A623` |
| **Information** | Informative/Base | `#3079F0` |
| **Brand** | Toro Red | `#E11837` |

### Icon Opacity

For subtle icons (decorative or secondary):
- 80% opacity on default
- 100% opacity on hover

---

## Icon Style

### Stroke Style
- **Weight**: 1.5px - 2px
- **Corners**: Rounded (2px radius)
- **Line caps**: Round
- **Consistency**: Match weight across all icons

### Visual Characteristics
- Simple, geometric shapes
- Clear silhouettes
- Recognizable at small sizes
- Consistent optical weight

---

## Common Icons

### Navigation
| Icon | Name | Usage |
|------|------|-------|
| 🏠 | Home | Dashboard/home navigation |
| 📊 | Chart | Analytics/reporting |
| 📋 | List | List views |
| 🗺️ | Map | Map views |
| ⚙️ | Settings | Settings/configuration |
| 👤 | User | Profile/account |
| 🔔 | Bell | Notifications |
| ❓ | Help | Help/support |

### Actions
| Icon | Name | Usage |
|------|------|-------|
| ➕ | Plus | Add/create |
| ✏️ | Edit | Edit/modify |
| 🗑️ | Trash | Delete/remove |
| 🔍 | Search | Search/find |
| ⬇️ | Download | Download/export |
| ⬆️ | Upload | Upload/import |
| 🔄 | Refresh | Refresh/sync |
| ✓ | Check | Confirm/success |
| ✕ | Close | Close/cancel |

### Status
| Icon | Name | Usage |
|------|------|-------|
| ✓ | Check Circle | Success |
| ⚠️ | Warning | Warning/caution |
| ❌ | X Circle | Error/failure |
| ℹ️ | Info | Information |
| 💧 | Water Drop | Water/irrigation |
| ⏱️ | Clock | Time/schedule |
| 📍 | Pin | Location |
| ⚡ | Bolt | Active/running |

### Irrigation-Specific
| Icon | Name | Usage |
|------|------|-------|
| 💧 | Water Drop | Irrigation/watering |
| 🌱 | Plant | Zone/vegetation |
| ☀️ | Sun | Weather/daylight |
| 🌧️ | Rain | Precipitation |
| 📡 | Sensor | Sensors/monitoring |
| ⚙️ | Controller | Controller device |
| 📅 | Calendar | Schedule/planning |
| 🔧 | Tool | Maintenance |

---

## Icon with Text

### Alignment
- Vertically center icon with text
- Icon typically left of text
- 8px spacing between icon and text

### Button with Icon
```
┌─────────────────────────┐
│  [+]  Add Controller    │
└─────────────────────────┘
     ↑    ↑
   20px  8px gap
```

### Icon-only Button
```
┌───────┐
│  [+]  │
└───────┘
  24px icon
  40px button
```

---

## Interactive Icons

### States

| State | Treatment |
|-------|-----------|
| **Default** | Neutral/60 |
| **Hover** | Neutral/80, cursor: pointer |
| **Focus** | Focus ring (2px Informative) |
| **Active** | Neutral/90 or semantic color |
| **Disabled** | Neutral/30, no pointer events |

### Touch Targets
- Minimum 44×44px touch area
- Icon can be smaller, tap area extends
- Adequate spacing between targets

---

## Accessibility

### Requirements
- Always provide text alternative
- Don't rely solely on color
- Ensure sufficient contrast
- Support reduced motion

### Implementation

**Decorative Icons** (next to text label):
```html
<button>
  <svg aria-hidden="true">...</svg>
  Delete
</button>
```

**Functional Icons** (standalone):
```html
<button aria-label="Delete item">
  <svg aria-hidden="true">...</svg>
</button>
```

**Informational Icons**:
```html
<svg role="img" aria-label="Warning: Low battery">
  ...
</svg>
```

---

## Icon Sources

### Recommended Libraries
1. **Heroicons** - Primary recommendation
   - Outline and solid variants
   - MIT license
   - https://heroicons.com

2. **Lucide** - Alternative
   - Fork of Feather Icons
   - Consistent 24px grid
   - https://lucide.dev

3. **Custom Icons** - For brand-specific needs
   - Match style of primary library
   - Use consistent stroke weight

### Using Custom Icons
- Design on 24×24px grid
- Use 2px stroke weight
- Round corners (2px radius)
- Export as SVG
- Optimize with SVGO

---

## Implementation

### SVG Sprite (Recommended)
```html
<!-- Sprite definition -->
<svg style="display: none;">
  <symbol id="icon-plus" viewBox="0 0 24 24">
    <path d="M12 4v16m8-8H4"/>
  </symbol>
</svg>

<!-- Usage -->
<svg class="icon" aria-hidden="true">
  <use href="#icon-plus"/>
</svg>
```

### Inline SVG
```html
<svg class="icon" aria-hidden="true" viewBox="0 0 24 24">
  <path d="M12 4v16m8-8H4"/>
</svg>
```

### CSS Icon Component
```css
.icon {
  width: 24px;
  height: 24px;
  stroke: currentColor;
  stroke-width: 2;
  fill: none;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.icon--small { width: 20px; height: 20px; }
.icon--large { width: 32px; height: 32px; }
```

---

## Figma Icon Usage

### Icon Component
Icons in Figma library are available as:
- Individual components
- Organized in "Icons" page
- Named semantically (icon/action/plus)

### Swapping Icons
1. Select icon instance
2. Use component swap (Ctrl/Cmd + Option + O)
3. Search by name
4. Select replacement

### Creating Icon Buttons
1. Use Button component with `Icon Only = Yes`
2. Swap icon layer inside to desired icon
3. Ensure 24px icon size

---

## Icon Checklist

When using icons:

- [ ] Appropriate size for context
- [ ] Correct color for meaning
- [ ] Accessible (label or hidden)
- [ ] Sufficient touch target (44px min)
- [ ] Consistent style with other icons
- [ ] Visible against background
- [ ] Recognizable at size used
