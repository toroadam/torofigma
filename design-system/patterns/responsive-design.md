# Responsive Design Patterns

> Toro Design System - Responsive Design Guidelines

## Overview

The Toro Design System uses a mobile-first responsive approach with four main breakpoints. This document outlines the patterns for building screens that adapt seamlessly across Desktop, Tablet, and Mobile viewports.

---

## Breakpoints

| Name | Range | Columns | Container | Target |
|------|-------|---------|-----------|--------|
| **Small** | <768px | 4 | Full width | Mobile phones |
| **Medium** | 768-1023px | 12 | Full width | Tablets (portrait) |
| **Large** | 1024-1439px | 12 | Full width | Tablets (landscape), small laptops |
| **Extra Large** | ≥1440px | 12 | 1440px max | Desktops |

### CSS Media Queries
```css
/* Mobile first (default styles) */

/* Medium (Tablet) */
@media (min-width: 768px) { }

/* Large (Laptop) */
@media (min-width: 1024px) { }

/* Extra Large (Desktop) */
@media (min-width: 1440px) { }
```

---

## Grid System

### Column Configuration

| Breakpoint | Columns | Gutter | Margin |
|------------|---------|--------|--------|
| Small | 4 | 16px | 16px |
| Medium | 12 | 24px | 32px |
| Large | 12 | 24px | 48px |
| Extra Large | 12 | 24px | 64px |

### Column Spans (Common Patterns)

| Content Width | Small | Medium | Large | Extra Large |
|---------------|-------|--------|-------|-------------|
| Full width | 4 | 12 | 12 | 12 |
| Half width | 4 | 6 | 6 | 6 |
| Third width | 4 | 4 | 4 | 4 |
| Quarter width | 2 | 3 | 3 | 3 |
| Sidebar | 4 | 4 | 3 | 3 |
| Main content | 4 | 8 | 9 | 9 |

---

## Figma Page Structure

iCentral uses a standardized page structure for responsive design:

```
📄 Page Name
├── 📁 FMI/AIM Desktop
│   └── [Desktop frames @ 1920×1080]
├── 📁 FMI/AIM Tablet
│   └── [Tablet frames @ 1024×768]
├── 📁 FMI/AIM Mobile
│   └── [Mobile frames @ 390×844]
└── (Additional sections as needed)
```

### Section Naming Convention
- **FMI/AIM Desktop** - Full desktop experience
- **FMI/AIM Tablet** - Tablet-optimized layouts
- **FMI/AIM Mobile** - Mobile-first designs

---

## Layout Patterns

### Desktop Layout (≥1024px)
```
┌─────────────────────────────────────────────────────────────┐
│                    Global Header (64px)                      │
├──────────┬──────────────────────────────────────────────────┤
│          │                                                   │
│ Sidebar  │              Main Content Area                    │
│  (240px) │                                                   │
│          │                                                   │
│          │                                                   │
└──────────┴──────────────────────────────────────────────────┘
```

### Tablet Layout (768-1023px)
```
┌─────────────────────────────────────────────────────────────┐
│            Global Header (56px)                   [≡]       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                   Main Content Area                         │
│                  (Full width - margins)                     │
│                                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
         (Sidebar accessible via hamburger menu)
```

### Mobile Layout (<768px)
```
┌────────────────────────────────┐
│     Header (56px)        [≡]   │
├────────────────────────────────┤
│                                │
│      Main Content Area         │
│       (Full width)             │
│                                │
│                                │
├────────────────────────────────┤
│    Bottom Navigation (64px)    │
└────────────────────────────────┘
```

---

## Navigation Transitions

### Sidebar Navigation
| Breakpoint | Behavior |
|------------|----------|
| Extra Large | Expanded (240px) - icons + labels |
| Large | Expandable - can toggle expanded/collapsed |
| Medium | Collapsed (64px) - icons only, or hamburger |
| Small | Hidden - hamburger opens full overlay |

### Bottom Navigation (Mobile)
- Appears at Small breakpoint only
- 4-5 primary navigation items
- "More" menu for additional items

---

## Component Adaptations

### Cards
| Breakpoint | Layout |
|------------|--------|
| Small | Full width, stacked |
| Medium | 2 columns |
| Large+ | 3-4 columns |

### Tables
| Breakpoint | Layout |
|------------|--------|
| Small | Card layout or horizontal scroll |
| Medium | Reduced columns, horizontal scroll |
| Large+ | Full table with all columns |

### Forms
| Breakpoint | Layout |
|------------|--------|
| Small | Single column, stacked labels |
| Medium | Two columns for short fields |
| Large+ | Multi-column, inline labels option |

### Modals
| Breakpoint | Layout |
|------------|--------|
| Small | Full screen or 95% width |
| Medium | Fixed width (560px), centered |
| Large+ | Fixed width (560px), centered |

---

## Auto-Layout Patterns

### Responsive Container
```javascript
// Figma auto-layout settings
{
  layoutMode: 'VERTICAL', // or 'HORIZONTAL'
  primaryAxisSizingMode: 'AUTO', // Hug contents
  counterAxisSizingMode: 'FILL', // Fill container
  layoutWrap: 'WRAP', // For grid-like responsive layouts
  itemSpacing: 24,
  paddingTop: 24,
  paddingRight: 24,
  paddingBottom: 24,
  paddingLeft: 24
}
```

### Responsive Children
```javascript
// Child frame settings for responsive behavior
{
  layoutSizingHorizontal: 'FILL', // Fill available width
  layoutSizingVertical: 'HUG', // Hug content height
  minWidth: 280, // Minimum width before wrapping
}
```

---

## Content Prioritization

### Progressive Disclosure by Breakpoint

| Breakpoint | Content Strategy |
|------------|-----------------|
| Small | Essential content only, progressive disclosure |
| Medium | Primary + secondary content |
| Large+ | Full content, all features visible |

### What to Hide on Mobile
- Secondary navigation items
- Non-essential columns in tables
- Detailed metadata
- Side panels (move to new screens)
- Complex filters (simplify or move behind button)

### What to Reorganize
- Stack horizontal layouts vertically
- Convert multi-column to single column
- Move inline actions to overflow menus
- Collapse expanded sections by default

---

## Touch Targets

### Minimum Sizes
| Element | Mobile | Desktop |
|---------|--------|---------|
| Buttons | 48×48px | 40×40px |
| Links in lists | 48px height | 40px height |
| Form inputs | 48px height | 40px height |
| Icons (tappable) | 44×44px | 32×32px |

### Spacing Between Targets
- Minimum 8px between touch targets
- Prefer 12-16px for better accuracy

---

## Testing Checklist

### Each Breakpoint
- [ ] All content accessible
- [ ] No horizontal overflow
- [ ] Touch targets adequate size
- [ ] Text readable (min 14px mobile)
- [ ] Images scale appropriately
- [ ] Forms functional
- [ ] Navigation accessible

### Transitions
- [ ] Smooth between breakpoints
- [ ] No content jumps
- [ ] Animations respect reduced motion

### Specific Devices
- [ ] iPhone SE (375×667)
- [ ] iPhone 14/15 Pro (393×852)
- [ ] iPad Mini (768×1024)
- [ ] iPad Pro (1024×1366)
- [ ] MacBook Air (1440×900)
- [ ] Desktop 1080p (1920×1080)

---

## Figma Frame Sizes

### Recommended Artboard Sizes

| Device | Width | Height |
|--------|-------|--------|
| Mobile | 390px | 844px |
| Mobile (small) | 375px | 667px |
| Tablet | 768px | 1024px |
| Tablet (landscape) | 1024px | 768px |
| Laptop | 1440px | 900px |
| Desktop | 1920px | 1080px |

### Creating New Responsive Screens
1. Start with Desktop (1920×1080)
2. Create Tablet variant (1024×768)
3. Create Mobile variant (390×844)
4. Place in appropriate section folders
