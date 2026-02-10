# Toro Design System

> Comprehensive design documentation for iCentral and related Toro irrigation applications.

## Overview

This design system documents the visual language, components, and patterns used across Toro's iCentral platform. It serves as the source of truth for building consistent, high-quality user interfaces.

**Source Files:**
- Toro Lynx Component Library (`LmGfiG7j53UgKg8ryf3HYH`)
- Toro SMRTscape Component Library (`1zWIsu87MdDtSeZwU2OWvi`)

---

## Quick Start

### Foundations
Start here for basic visual design tokens:

| Foundation | Description |
|------------|-------------|
| [Colors](./foundations/colors.md) | 75 color styles including brand, semantic, and program colors |
| [Typography](./foundations/typography.md) | 24 text styles using Golos UI font |
| [Layout Grids](./foundations/layout-grids.md) | Responsive grid system with 4 breakpoints |
| [Elevation](./foundations/elevation.md) | Shadow styles for depth and hierarchy |

### Components
Building blocks for UI construction:

| Category | Components |
|----------|------------|
| **Actions** | [Button](./components/button.md), [Dropdown Menu](./components/dropdown-menu.md) |
| **Forms** | [Form Fields](./components/form-fields.md) (Text, Select, Checkbox, Radio, Toggle, etc.) |
| **Navigation** | [Navigation](./components/navigation.md) (Sidebar, Tabs, Mobile Nav) |
| **Data Display** | [Tables](./components/tables.md), [Activity](./components/activity.md) |
| **Feedback** | [Toast](./components/toast.md), [Modal](./components/modal.md), [Alert Panel](./components/alert-panel.md) |
| **Overlays** | [Tooltips & Popovers](./components/tooltips-popovers.md) |
| **Layout** | [Global Header](./components/global-header.md), [Details Panel](./components/details-panel.md) |
| **Map** | [Map Pin](./components/map-pin.md) |

### Patterns
Guidelines for building screens and layouts:

| Pattern | Description |
|---------|-------------|
| [Responsive Design](./patterns/responsive-design.md) | Breakpoints, grid system, adaptive layouts |
| [Screen Templates](./patterns/screen-templates.md) | Common screen layouts (Dashboard, List, Detail, Form) |
| [Iconography](./patterns/iconography.md) | Icon usage, sizing, and accessibility |

---

## Design Tokens Summary

### Colors (75 styles)

| Category | Count | Primary Colors |
|----------|-------|----------------|
| Brand | 1 | Toro Red `#E11837` |
| Neutral | 11 | `#080D12` → `#FFFFFF` |
| Informative | 6 | `#3079F0` (Blue) |
| Warning | 6 | `#F5A623` (Orange) |
| Negative | 6 | `#FF4019` (Red) |
| Positive | 6 | `#32B832` (Green) |
| Secondary/Water | 6 | `#00BCD4` (Cyan) |
| Program Colors | ~30 | Various |

### Typography (24 styles)

| Category | Styles |
|----------|--------|
| Display | Large, Medium, Small |
| Numbers | Large, Medium, Small |
| Heading | H1, H2, H3, H4, H5, H6 |
| Eyebrow | Large, Small |
| Body | Large, Medium, Small, Extra Small (Regular/Bold) |

**Font Family:** Golos UI (Regular, Medium, Bold)

### Breakpoints

| Name | Range | Columns |
|------|-------|---------|
| Small | <768px | 4 |
| Medium | 768-1023px | 12 |
| Large | 1024-1439px | 12 |
| Extra Large | ≥1440px | 12 |

### Elevation

| Level | Use Case |
|-------|----------|
| 1 | Cards, subtle separation |
| 2 | Dropdowns, popovers |
| 3 | Modal backgrounds |
| 4 | Sticky headers, floating elements |
| 5 | Drag previews |
| 6 | Maximum elevation |

---

## Component Quick Reference

### Button
```
Styles: Primary, Secondary, Minimal
Sizes: Default (40px), Large (48px)
States: Default, Hover, Focus, Click, Disabled
```

### Form Fields
```
Types: Text Field, Select, Textarea, Toggle, Checkbox, Radio, Slider
States: Default, Focus, Hover, Disabled, Error
Sizes: Default, Mobile
```

### Navigation
```
Desktop: Central Control sidebar (240px expanded, 64px collapsed)
Mobile: Bottom navigation (64px height)
Tabs: Filter Tabs, Standard Tabs
```

### Feedback
```
Modal: 400px (small), 560px (default)
Toast: Auto-dismiss 5s, positioned top-right
Alert: Persistent, dismissible, page-level
```

---

## Figma Usage

### Finding Components
1. Open Toro Lynx Component Library
2. Navigate to relevant page (e.g., "Button", "Form Fields")
3. Copy component set or drag to design

### Instantiating via API
```javascript
// By component key (for published components)
const component = await figma.importComponentByKeyAsync('component-key-here');
const instance = component.createInstance();

// Set variant properties
instance.setProperties({
  'Style': 'Primary',
  'Size': 'Large',
  'State': 'Default'
});
```

### Component Keys
Each component documentation includes its Figma component key for programmatic access. Example:
- Button: `1150e1862b4140a1931ce208d5912d56721d4153`
- Text Field: `a88f8416daf495d1ba8fb049ac4a167784d21ee0`

---

## Screen Structure Convention

iCentral uses a standardized Figma page structure:

```
📄 Page Name
├── 📁 FMI/AIM Desktop (1920×1080 frames)
├── 📁 FMI/AIM Tablet (1024×768 frames)
└── 📁 FMI/AIM Mobile (390×844 frames)
```

Each section contains responsive variants of the same screens.

---

## Creating a New Screen

1. **Choose template** from [Screen Templates](./patterns/screen-templates.md)
2. **Set up structure** with Global Header + appropriate navigation
3. **Apply grid** from [Layout Grids](./foundations/layout-grids.md)
4. **Use components** from component library
5. **Follow responsive patterns** from [Responsive Design](./patterns/responsive-design.md)
6. **Create all breakpoint variants** (Desktop, Tablet, Mobile)

---

## File Index

```
design-system/
├── README.md                       ← You are here
├── foundations/
│   ├── colors.md                   (6.8KB)
│   ├── typography.md               (5.6KB)
│   ├── layout-grids.md             (5.5KB)
│   └── elevation.md                (4.2KB)
├── components/
│   ├── button.md                   (3.9KB)
│   ├── form-fields.md              (6.6KB)
│   ├── navigation.md               (5.9KB)
│   ├── tables.md                   (6.1KB)
│   ├── dropdown-menu.md            (4.7KB)
│   ├── modal.md                    (4.8KB)
│   ├── toast.md                    (5.0KB)
│   ├── tooltips-popovers.md        (5.9KB)
│   ├── alert-panel.md              (6.4KB)
│   ├── global-header.md            (5.3KB)
│   ├── map-pin.md                  (5.8KB)
│   ├── activity.md                 (6.1KB)
│   └── details-panel.md            (7.2KB)
└── patterns/
    ├── responsive-design.md        (7.7KB)
    ├── screen-templates.md         (13KB)
    └── iconography.md              (6.6KB)
```

**Total Documentation:** ~107KB across 17 files

---

## Version

- **Documentation Version:** 1.0
- **Last Updated:** Generated from Figma libraries
- **Primary Library:** Toro Lynx Component Library
- **Secondary Library:** Toro SMRTscape Component Library
