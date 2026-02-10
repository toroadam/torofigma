# Layout Patterns

> Guidelines for grids, spacing, hierarchy, and responsive design in iCentral.

---

## Table of Contents
1. [Grid System](#grid-system)
2. [Spacing System](#spacing-system)
3. [Visual Hierarchy](#visual-hierarchy)
4. [Page Templates](#page-templates)
5. [Component Layout](#component-layout)
6. [Responsive Design](#responsive-design)

---

## Grid System

### 12-Column Grid

```
Standard Desktop (1440px viewport):
┌──────────────────────────────────────────────────────────────────────┐
│                          1440px viewport                              │
│  ├─ 24px ─┤ ├────────────── 1392px content ──────────────┤ ├─ 24px ─┤│
│            │                                              │          │
│   margin    col col col col col col col col col col col col  margin  │
│             1   2   3   4   5   6   7   8   9  10  11  12            │
│                                                                       │
│   Column width: 89px                                                  │
│   Gutter: 24px                                                        │
│   (12 × 89) + (11 × 24) = 1068 + 264 = 1332px + 60px margin = 1392px │
└──────────────────────────────────────────────────────────────────────┘
```

### Grid Specifications

| Breakpoint | Columns | Gutter | Margin | Max Width |
|------------|---------|--------|--------|-----------|
| Mobile (<768px) | 4 | 16px | 16px | 100% |
| Tablet (768-1279px) | 8 | 24px | 24px | 100% |
| Desktop (1280-1439px) | 12 | 24px | 24px | 100% |
| Large (≥1440px) | 12 | 24px | 24px | 1392px |

### Column Spans

```
Full width (12 cols):
┌──────────────────────────────────────────────────────────────┐
│                                                              │
└──────────────────────────────────────────────────────────────┘

Two-thirds + One-third (8 + 4):
┌──────────────────────────────────────┐ ┌──────────────────┐
│                                      │ │                  │
└──────────────────────────────────────┘ └──────────────────┘

Half + Half (6 + 6):
┌────────────────────────────┐ ┌────────────────────────────┐
│                            │ │                            │
└────────────────────────────┘ └────────────────────────────┘

Thirds (4 + 4 + 4):
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│                  │ │                  │ │                  │
└──────────────────┘ └──────────────────┘ └──────────────────┘

Quarters (3 + 3 + 3 + 3):
┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
│            │ │            │ │            │ │            │
└────────────┘ └────────────┘ └────────────┘ └────────────┘
```

### Nav Rail + Content Layout

```
iCentral Standard Layout:
┌────────────────────────────────────────────────────────────────────┐
│                              1440px                                 │
├────────┬───────────────────────────────────────────────────────────┤
│        │                                                           │
│  Nav   │                    Content Area                           │
│  Rail  │                                                           │
│  64px  │                    1376px (12 cols)                       │
│        │                                                           │
│        │  ┌─────────────────────────────────────────────────────┐ │
│        │  │                  Page Content                        │ │
│        │  │                  Margin: 24px                        │ │
│        │  │                  Max-width: 1328px                   │ │
│        │  └─────────────────────────────────────────────────────┘ │
│        │                                                           │
└────────┴───────────────────────────────────────────────────────────┘

Note: Content area uses own 12-column grid within 1376px
```

---

## Spacing System

### Base Unit: 4px

All spacing derived from 4px base unit:

| Token | Value | Use Case |
|-------|-------|----------|
| `space-0` | 0px | Reset |
| `space-1` | 4px | Tight spacing, icon gaps |
| `space-2` | 8px | Related elements |
| `space-3` | 12px | List items, form gaps |
| `space-4` | 16px | Component padding (sm) |
| `space-5` | 20px | Medium spacing |
| `space-6` | 24px | Component padding (md), gutters |
| `space-8` | 32px | Section gaps |
| `space-10` | 40px | Large section gaps |
| `space-12` | 48px | Page sections |
| `space-16` | 64px | Major sections |

### Component Spacing

```
Card Component:
┌─────────────────────────────────────────┐
│ ← 24px padding →                        │
│ ┌─────────────────────────────────────┐ │
│ │        Content Area                 │ │
│ │                                     │ │
│ │        ↑ 24px ↑                     │ │
│ │                                     │ │
│ │        ↓ 24px ↓                     │ │
│ │                                     │ │
│ └─────────────────────────────────────┘ │
│ ← 24px padding →                        │
└─────────────────────────────────────────┘
```

### Section Spacing

```
┌──────────────────────────────────────────────────────┐
│ Page Header                                          │
│                                                      │
│ ← 32px gap ─────────────────────────────────────────→│
│                                                      │
├──────────────────────────────────────────────────────┤
│ Section 1: KPI Cards                                 │
│ ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐             │
│ │      │  │      │  │      │  │      │             │
│ └──────┘  └──────┘  └──────┘  └──────┘             │
│     ↕ 24px gap between cards                         │
├──────────────────────────────────────────────────────┤
│                                                      │
│ ← 32px gap ─────────────────────────────────────────→│
│                                                      │
├──────────────────────────────────────────────────────┤
│ Section 2: Data Table                                │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Spacing Rules

1. **Related elements**: 8-12px apart
2. **Grouped elements**: 16-24px apart  
3. **Separate sections**: 32-48px apart
4. **Component padding**: 16-24px
5. **Page margins**: 24px minimum

---

## Visual Hierarchy

### Typography Scale

```
Display (Hero):    48px / 56px line-height / Bold
Heading 1:         32px / 40px line-height / Bold
Heading 2:         24px / 32px line-height / Semi-bold
Heading 3:         20px / 28px line-height / Semi-bold
Heading 4:         16px / 24px line-height / Semi-bold
Body Large:        16px / 24px line-height / Regular
Body:              14px / 20px line-height / Regular
Body Small:        12px / 16px line-height / Regular
Caption:           11px / 16px line-height / Regular
```

### Heading Hierarchy

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  Retrieve Flow Dashboard          ← H1 (page title)     │
│                                                          │
│  ─────────────────────────────────────────────────────── │
│                                                          │
│  Active Zones                     ← H2 (section)        │
│                                                          │
│  Zone Configuration               ← H3 (subsection)     │
│                                                          │
│  Advanced Settings                ← H4 (group)          │
│                                                          │
│  Field label                      ← Body Semi-bold      │
│  Field value                      ← Body Regular        │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Visual Weight

| Element | Treatment |
|---------|-----------|
| Primary info | Large, bold, high contrast |
| Secondary info | Medium, regular, medium contrast |
| Tertiary info | Small, regular, low contrast |
| Disabled | Reduced opacity (40-60%) |
| Interactive | Brand color, underline on hover |

### Z-Index Layers

```
z-index scale:

1000+ │ Modal overlays, dialogs
 900  │ Dropdown menus, popovers
 800  │ Sticky headers, nav
 700  │ Tooltips
 600  │ Toast notifications
 500  │ Fixed sidebars
 100  │ Elevated cards, shadows
   0  │ Base content
 -1   │ Background elements
```

---

## Page Templates

### Dashboard Template

```
┌────────────────────────────────────────────────────────────────────┐
│ [Nav]│ [Header Bar: Logo | Title | Search | Actions | User]       │
│  64  │ 64px height                                                 │
├──────┼─────────────────────────────────────────────────────────────┤
│      │ ← 24px margin                                   24px →     │
│      │ ┌─────────────────────────────────────────────────────┐    │
│ Nav  │ │ Page Title                              [Actions]  │    │
│ Rail │ │ Subtitle / Breadcrumb                              │    │
│      │ └─────────────────────────────────────────────────────┘    │
│      │ ↓ 24px                                                      │
│      │ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│      │ │ KPI 1    │ │ KPI 2    │ │ KPI 3    │ │ KPI 4    │       │
│      │ │ 3 cols   │ │ 3 cols   │ │ 3 cols   │ │ 3 cols   │       │
│      │ └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
│      │ ↓ 24px                                                      │
│      │ ┌─────────────────────────────────┐ ┌────────────────┐     │
│      │ │                                 │ │ Widget         │     │
│      │ │       Primary Content          │ │ 4 cols         │     │
│      │ │       8 columns                │ │                │     │
│      │ │                                 │ │                │     │
│      │ └─────────────────────────────────┘ └────────────────┘     │
│      │                                                             │
└──────┴─────────────────────────────────────────────────────────────┘
```

### List/Table Template

```
┌────────────────────────────────────────────────────────────────────┐
│ [Nav]│ [Header]                                                    │
├──────┼─────────────────────────────────────────────────────────────┤
│      │                                                             │
│ Nav  │  Page Title                                [+ New] [⚙]    │
│ Rail │  ─────────────────────────────────────────────────────────  │
│      │                                                             │
│      │  ┌─────────────────────────────────────────────────────┐   │
│      │  │ 🔍 Search... │ [Filter ▼] [Status ▼] [Sort ▼]      │   │
│      │  └─────────────────────────────────────────────────────┘   │
│      │                                                             │
│      │  ┌─────────────────────────────────────────────────────┐   │
│      │  │ ☐ │ Name          │ Status │ Last Active │ Actions │   │
│      │  ├─────────────────────────────────────────────────────┤   │
│      │  │ ☐ │ Zone 1        │ ● On   │ 2 min ago   │ [⚙][✕] │   │
│      │  │ ☐ │ Zone 2        │ ○ Off  │ 1 hr ago    │ [⚙][✕] │   │
│      │  │ ☐ │ Zone 3        │ ● On   │ Just now    │ [⚙][✕] │   │
│      │  └─────────────────────────────────────────────────────┘   │
│      │                                                             │
│      │  Showing 1-10 of 25        [‹] [1] [2] [3] [›]            │
│      │                                                             │
└──────┴─────────────────────────────────────────────────────────────┘
```

### Detail/Form Template

```
┌────────────────────────────────────────────────────────────────────┐
│ [Nav]│ [Header]                                                    │
├──────┼─────────────────────────────────────────────────────────────┤
│      │                                                             │
│ Nav  │  ← Back to Zones                                           │
│ Rail │                                                             │
│      │  Zone 3 Configuration                    [Cancel] [Save]   │
│      │  ─────────────────────────────────────────────────────────  │
│      │                                                             │
│      │  ┌───────────────────────────────┐ ┌───────────────────┐   │
│      │  │ General Settings              │ │ Status            │   │
│      │  │ 8 columns                     │ │ 4 columns         │   │
│      │  │                               │ │                   │   │
│      │  │ Name                          │ │ ● Active          │   │
│      │  │ [Zone 3 - East Reservoir   ] │ │                   │   │
│      │  │                               │ │ Last Run          │   │
│      │  │ Description                   │ │ 2 hours ago       │   │
│      │  │ [                          ] │ │                   │   │
│      │  │ [                          ] │ │ Next Scheduled    │   │
│      │  │                               │ │ Today 2:30 PM     │   │
│      │  │ Flow Rate                     │ │                   │   │
│      │  │ [────●───────] 35%           │ │                   │   │
│      │  │                               │ │                   │   │
│      │  └───────────────────────────────┘ └───────────────────┘   │
│      │                                                             │
└──────┴─────────────────────────────────────────────────────────────┘
```

---

## Component Layout

### Card Anatomy

```
┌───────────────────────────────────────────────────┐
│ ┌───────────────────────────────────────────────┐ │ ← Border radius: 8-12px
│ │ Header                                    ⋮   │ │ ← Optional header
│ ├───────────────────────────────────────────────┤ │ ← Divider (optional)
│ │                                               │ │
│ │                 Content                       │ │ ← Padding: 24px
│ │                                               │ │
│ ├───────────────────────────────────────────────┤ │ ← Divider (optional)
│ │ Footer                          [Action]     │ │ ← Optional footer
│ └───────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────┘
  ↑
  Shadow: 0 1px 3px rgba(0,0,0,0.1)
```

### Table Layout

```
┌─────────────────────────────────────────────────────────────────┐
│ Column Header  │ Column Header  │ Column Header  │ Actions     │
│ [↕ sortable]   │ [↕ sortable]   │                │             │
├─────────────────────────────────────────────────────────────────┤
│ Cell content   │ Cell content   │ Cell content   │ [⚙] [✕]    │ ← Row height: 48-56px
├─────────────────────────────────────────────────────────────────┤
│ Cell content   │ Cell content   │ Cell content   │ [⚙] [✕]    │
├─────────────────────────────────────────────────────────────────┤
│ Cell content   │ Cell content   │ Cell content   │ [⚙] [✕]    │
└─────────────────────────────────────────────────────────────────┘

Specifications:
- Header: 14px, semi-bold, gray-600
- Cell: 14px, regular, gray-900
- Padding: 16px horizontal, 12px vertical
- Row hover: gray-50 background
- Selected row: blue-50 background
```

### Form Layout

```
Single Column (mobile/simple):
┌─────────────────────────────────────┐
│ Label                               │
│ [Input field                      ] │
│ Helper text                         │
│                                     │
│ Label                               │
│ [Input field                      ] │
│                                     │
│ Label                               │
│ [Input field                      ] │
│                                     │
│             [Cancel]  [Submit]      │
└─────────────────────────────────────┘

Two Column (desktop):
┌─────────────────────────────────────────────────────┐
│ Label                    │ Label                    │
│ [Input field           ] │ [Input field           ] │
│                          │                          │
│ Label                    │ Label                    │
│ [Input field           ] │ [Input field           ] │
│                          │                          │
│ Label (full width)                                  │
│ [Input field                                      ] │
│                                                     │
│                          [Cancel]  [Submit]         │
└─────────────────────────────────────────────────────┘

Field spacing: 24px vertical
Section spacing: 32px vertical
```

---

## Responsive Design

### Breakpoints

| Name | Range | Columns | Behavior |
|------|-------|---------|----------|
| Mobile | 0-767px | 4 | Stack, collapse nav |
| Tablet | 768-1279px | 8 | Partial stack |
| Desktop | 1280-1439px | 12 | Full layout |
| Large | 1440px+ | 12 | Max-width container |

### Responsive Patterns

#### Navigation
```
Desktop (≥768px):        Mobile (<768px):
┌────┬────────────┐      ┌────────────────┐
│Nav │            │      │ ☰ [Title]      │
│Rail│  Content   │      ├────────────────┤
│    │            │      │                │
│    │            │      │    Content     │
└────┴────────────┘      │                │
                         └────────────────┘
                              ↓ tap ☰
                         ┌────────────────┐
                         │ Nav Drawer     │
                         │ (overlay)      │
                         └────────────────┘
```

#### KPI Cards
```
Desktop (4 across):
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ KPI  │ │ KPI  │ │ KPI  │ │ KPI  │
└──────┘ └──────┘ └──────┘ └──────┘

Tablet (2 across):
┌──────────────┐ ┌──────────────┐
│     KPI      │ │     KPI      │
└──────────────┘ └──────────────┘
┌──────────────┐ ┌──────────────┐
│     KPI      │ │     KPI      │
└──────────────┘ └──────────────┘

Mobile (1 across or horizontal scroll):
┌────────────────────────────────┐
│             KPI                │
└────────────────────────────────┘
┌────────────────────────────────┐
│             KPI                │
└────────────────────────────────┘
```

#### Data Tables
```
Desktop: Full table
Tablet: Horizontal scroll, sticky first column
Mobile: Card view or responsive table

Mobile Card Alternative:
┌────────────────────────────────┐
│ Zone 1 - North Field           │
│ Status: ● Active               │
│ Last Active: 2 min ago         │
│ [View] [Edit]                  │
└────────────────────────────────┘
```

### Touch Targets

```
Minimum touch target: 44 × 44px

Even if visual element is smaller:
      ┌───┐
   ┌──┤ ● ├──┐    Visual: 24px
   │  └───┘  │
   │         │    Touch target: 44px
   └─────────┘

Apply to:
- Buttons
- Links
- Checkboxes
- Radio buttons
- Icons
- Table rows
- List items
```

---

## iCentral Layout Guidelines

### Page Structure Checklist

- [ ] Nav rail: 64px width, consistent icons
- [ ] Header: 64px height, page title, actions
- [ ] Content max-width: 1328px (within nav rail)
- [ ] Page margins: 24px minimum
- [ ] Section gaps: 32px
- [ ] Card gaps: 24px
- [ ] Consistent border radius: 8px (cards), 6px (inputs)

### Responsive Priorities

1. **Critical info visible** without horizontal scroll
2. **Primary actions** accessible on mobile
3. **Data tables** scroll horizontally, key column sticky
4. **Forms** single column on mobile
5. **Navigation** collapses to hamburger menu

### Performance Considerations

- Lazy load below-fold content
- Skeleton screens for perceived performance
- Virtualize long lists (>100 items)
- Compress images, use WebP where supported
- Defer non-critical CSS/JS
