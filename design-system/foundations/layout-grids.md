# Layout Grids

> Toro Design System - Responsive Grid System

## Breakpoints

| Name | Width | Columns | Gutter | Margin | Usage |
|------|-------|---------|--------|--------|-------|
| **Small** | < 768px | 4 | 16px | 16px | Mobile phones |
| **Medium** | 768px - 1023px | 12 | 32px | 16px | Tablets |
| **Large** | 1024px - 1439px | 12 | 32px | 24px | Laptops, small desktops |
| **Extra Large** | ≥ 1440px | 12 | 40px | 300px | Large desktops, 1920px screens |

---

## Grid Specifications

### Grid/Small (Mobile)
- **Pattern**: Columns
- **Columns**: 4
- **Gutter**: 16px
- **Margin**: 16px (stretch alignment)
- **Use for**: Mobile layouts, narrow viewports

### Grid/Medium (Tablet)
- **Pattern**: Columns
- **Columns**: 12
- **Gutter**: 32px
- **Margin**: 16px (stretch alignment)
- **Use for**: Tablet layouts (768px - 1023px)

### Grid/Large (Desktop)
- **Pattern**: Columns
- **Columns**: 12
- **Gutter**: 32px
- **Margin**: 24px (stretch alignment)
- **Use for**: Standard desktop layouts (1024px - 1439px)

### Grid/Extra Large (Large Desktop)
- **Pattern**: Columns
- **Columns**: 12
- **Column Width**: 61px fixed
- **Gutter**: 40px
- **Margin**: 300px (left-aligned)
- **Use for**: Wide desktop layouts (1440px+, typically 1920px)

---

## Responsive Patterns

### iCentral Screen Structure

```
Desktop (1920px)
┌──────────────────────────────────────────────────┐
│  Navbar (64px height, full width)                │
├────┬─────────────────────────────────────────────┤
│    │                                             │
│ S  │          Content Area                       │
│ i  │     (uses 12-column grid)                   │
│ d  │                                             │
│ e  │                                             │
│ b  │                                             │
│ a  │                                             │
│ r  │                                             │
│    │                                             │
│64px│                                             │
└────┴─────────────────────────────────────────────┘

Tablet (768px - 1023px)
┌──────────────────────────────────────────────────┐
│  Navbar (collapsed, hamburger menu)              │
├──────────────────────────────────────────────────┤
│                                                  │
│              Content Area                        │
│         (uses 12-column grid)                    │
│         Sidebar collapses                        │
│                                                  │
└──────────────────────────────────────────────────┘

Mobile (< 768px)
┌─────────────────┐
│  Navbar (cond.) │
├─────────────────┤
│                 │
│   Content Area  │
│  (4-col grid)   │
│                 │
│   Single column │
│   layout        │
│                 │
└─────────────────┘
```

---

## Figma Page Organization

Each screen/feature in Figma is organized with sections:

```
📄 Page Name (e.g., "🟢 Home")
├── Section (divider frame)
├── Desktop (Section container)
│   ├── Screen_Name (1920×1080 frame)
│   ├── Screen_Name_Variant (1920×1080 frame)
│   └── ...
├── Tablet (Section container)
│   ├── Screen_Name (768×1024 frame)
│   └── ...
├── Mobile (Section container)
│   ├── Screen_Name (375×812 frame)
│   └── ...
└── Assets (optional, for page-specific components)
```

---

## Common Widths

### Fixed Elements
| Element | Width | Notes |
|---------|-------|-------|
| Sidebar (collapsed) | 64px | Icon-only navigation |
| Sidebar (expanded) | 240px | Full navigation with labels |
| Side panel | 400-480px | Detail/form panels |
| Modal (small) | 400px | Confirmation dialogs |
| Modal (medium) | 600px | Forms, detailed content |
| Modal (large) | 800px | Complex content, tables |

### Content Areas
| Layout | Width | Notes |
|--------|-------|-------|
| Full content (with collapsed sidebar) | 1856px | 1920 - 64 |
| Full content (with expanded sidebar) | 1680px | 1920 - 240 |
| Split view (left panel) | 896px | ~50% of content area |
| Split view (right panel) | 960px | ~50% of content area |

---

## Auto Layout Patterns

### Responsive Containers
```
Main Frame
├── layoutMode: HORIZONTAL
├── layoutSizingHorizontal: FIXED (1920px)
├── layoutSizingVertical: FIXED (1080px)
└── itemSpacing: 0

Content Wrapper
├── layoutMode: VERTICAL
├── layoutSizingHorizontal: FILL
├── layoutSizingVertical: FILL
└── itemSpacing: 0

Content Row (split view)
├── layoutMode: HORIZONTAL
├── layoutSizingHorizontal: FILL
├── layoutSizingVertical: FILL
└── itemSpacing: 0
    ├── Left Panel
    │   ├── layoutSizingHorizontal: FIXED (896px)
    │   └── layoutSizingVertical: FILL
    └── Right Panel
        ├── layoutSizingHorizontal: FILL
        └── layoutSizingVertical: FILL
```

---

## Spacing Scale

Common spacing values used in layouts:

| Token | Value | Usage |
|-------|-------|-------|
| `spacing-xs` | 4px | Tight spacing, inline elements |
| `spacing-sm` | 8px | Compact spacing, icon gaps |
| `spacing-md` | 12px | Standard gap between elements |
| `spacing-lg` | 16px | Section padding, card gaps |
| `spacing-xl` | 24px | Major section spacing |
| `spacing-2xl` | 32px | Large section breaks |
| `spacing-3xl` | 40px | Hero sections, major divides |
| `spacing-4xl` | 48px | Full section separations |

---

## Figma Style Keys

```javascript
// Grid Styles
'Grid/Small': '86331c63ca2655b944989cd5a45f6955e252748a'
'Grid/Medium': '3812188372a328245eb31c5b8849bd0444811257'
'Grid/Large': 'acb8a934319fe3b26944af0552627d6c63bf14ad'
'Grid/Extra Large': 'cf1928399ed9fb3d82ece8ab846f50d238c6d30c'
```
