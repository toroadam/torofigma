# Details Panel

> Toro Design System - Details Panel Components

## Overview

Details panels are side panels or overlays that display detailed information about a selected item. They're used for viewing and editing item properties without leaving the current view.

**Note**: The Details Panel page in the Figma library currently has no component sets defined. This documentation provides guidelines for building details panels using existing components.

---

## Panel Types

### Slide-Over Panel
- Slides in from the right
- Overlays content (doesn't push)
- Fixed width (360px - 480px)
- Has backdrop

### Inline Panel
- Expands within the layout
- Pushes content aside
- Takes percentage of width
- No backdrop

### Full Panel (Mobile)
- Full screen overlay
- Bottom sheet or right slide
- Back button to close

---

## Anatomy

### Standard Layout
```
┌──────────────────────────────────────────────┐
│ Header                                    ✕  │
├──────────────────────────────────────────────┤
│                                              │
│ ┌──────────────────────────────────────────┐ │
│ │ Section Title                            │ │
│ │ ─────────────────────────────────────────│ │
│ │ Label              Value                 │ │
│ │ Label              Value                 │ │
│ │ Label              Value                 │ │
│ └──────────────────────────────────────────┘ │
│                                              │
│ ┌──────────────────────────────────────────┐ │
│ │ Section Title                            │ │
│ │ ─────────────────────────────────────────│ │
│ │ Content area                             │ │
│ └──────────────────────────────────────────┘ │
│                                              │
├──────────────────────────────────────────────┤
│               [Secondary] [Primary]          │
└──────────────────────────────────────────────┘
```

---

## Components

### Header
- **Height**: 64px
- **Title**: Heading/H5 (item name)
- **Subtitle**: Body/Small, Neutral/60 (optional)
- **Close button**: Right-aligned
- **Border**: Bottom, Neutral/20

### Body
- **Padding**: 24px
- **Scrollable**: Yes, with fade indicators
- **Background**: Neutral/0 (White)

### Section
- **Title**: Eyebrow/Small, Neutral/60
- **Border**: Bottom, Neutral/20
- **Spacing**: 24px between sections

### Detail Row
- **Label**: Body/Small, Neutral/60
- **Value**: Body/Small, Neutral/80
- **Layout**: Two columns or stacked

### Footer
- **Height**: 72px
- **Padding**: 16px 24px
- **Border**: Top, Neutral/20
- **Actions**: Right-aligned buttons

---

## Dimensions

### Desktop
- **Width**: 400px (default), 480px (wide)
- **Min-width**: 320px
- **Max-height**: 100vh
- **Position**: Fixed right

### Tablet
- **Width**: 360px or 50% of screen
- **Full height**: Yes

### Mobile
- **Width**: 100%
- **Style**: Full screen or bottom sheet
- **Height**: 90vh for bottom sheet

---

## Header Variants

### Simple Header
```
┌───────────────────────────────────────────┐
│ Item Name                              ✕  │
└───────────────────────────────────────────┘
```

### Header with Status
```
┌───────────────────────────────────────────┐
│ Item Name                 [● Running]  ✕  │
│ Secondary info                            │
└───────────────────────────────────────────┘
```

### Header with Tabs
```
┌───────────────────────────────────────────┐
│ Item Name                              ✕  │
├───────────────────────────────────────────┤
│ [Details] [Activity] [Settings]           │
└───────────────────────────────────────────┘
```

### Header with Actions
```
┌───────────────────────────────────────────┐
│ Item Name            [Edit] [⋮ More]   ✕  │
└───────────────────────────────────────────┘
```

---

## Content Patterns

### Key-Value List
```
Status              Running
Last Watered        Apr 12, 2024
Runtime             2h 15m
Zones               12
```

### Grouped Information
```
LOCATION
─────────────────────────────
Course              North Field
Zone                A-12
GPS                 38.8951° N, 77.0364° W

SCHEDULE
─────────────────────────────
Program             Main Watering
Days                Mon, Wed, Fri
Start Time          6:00 AM
```

### Editable Fields
Use Form Fields components within sections:
- Text Field
- Select Field
- Toggle
- Adjustment Row

---

## Interactions

### Opening
- Click item in list/table
- Click marker on map
- Select from search
- Animation: Slide in from right (300ms)

### Closing
- Click ✕ button
- Press Escape
- Click outside (if backdrop)
- Animation: Slide out to right (200ms)

### Switching Items
- Click different item
- Crossfade content (200ms)
- Don't close and reopen

### Editing
- Edit button enables edit mode
- Save/Cancel in footer
- Confirm discard unsaved changes

---

## View vs Edit Mode

### View Mode
- Read-only display
- Key-value pairs
- Edit button visible

### Edit Mode
- Form fields replace values
- Save/Cancel in footer
- Unsaved changes warning

### Mode Transition
- Smooth transition (200ms)
- Maintain scroll position
- Clear validation on mode switch

---

## Footer Patterns

### View Mode
```
                              [Edit]
```

### Edit Mode
```
              [Cancel]        [Save]
```

### Confirmation
```
              [No, Go Back]   [Yes, Delete]
```

### Multi-Action
```
[Delete]      [Cancel]        [Save]
```

---

## Loading States

### Initial Load
- Skeleton placeholders
- Match content structure
- Animate shimmer

### Content Update
- Subtle loading indicator
- Don't show skeleton for updates
- Maintain layout

---

## Empty/Error States

### No Selection
```
┌───────────────────────────┐
│                           │
│   Select an item to       │
│   view details            │
│                           │
└───────────────────────────┘
```

### Error Loading
```
┌───────────────────────────┐
│                           │
│   Unable to load details  │
│   [Try Again]             │
│                           │
└───────────────────────────┘
```

---

## Accessibility

### Keyboard Navigation
- Escape closes panel
- Tab through content
- Focus trapped while open
- Return focus on close

### Screen Readers
- `role="dialog"` or `role="complementary"`
- `aria-labelledby` for title
- Announce open/close

### Focus Management
- Focus first element on open
- Return focus to trigger on close

---

## Building a Details Panel

Construct using existing components:

1. **Container**: Frame
   - Width: 400px
   - Height: Fill
   - Background: White
   - Shadow: Elevation/4

2. **Header**: Frame with auto-layout
   - Use Heading/H5 for title
   - Button (Icon Only) for close

3. **Body**: Frame with auto-layout
   - Vertical direction
   - 24px padding
   - Scroll overflow

4. **Section**: Frame with auto-layout
   - Eyebrow text for title
   - Divider (1px Neutral/20)
   - Content stack

5. **Footer**: Frame with auto-layout
   - Horizontal direction
   - Button components

---

## Related Components

- **Modal** - For focused tasks (vs. contextual viewing)
- **Tables** - Trigger for opening details
- **Form Fields** - For edit mode
- **Button** - For actions
- **Tabs** - For section switching within panel
