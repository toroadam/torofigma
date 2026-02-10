# Screen Templates

> Toro Design System - Common Screen Layouts

## Overview

This document provides templates for common screen types in iCentral applications. Each template includes structure, components used, and responsive considerations.

---

## Dashboard Screen

A high-level overview screen with cards, stats, and quick actions.

### Desktop Layout (1920×1080)
```
┌──────────────────────────────────────────────────────────────────────┐
│                         Global Header                                 │
├────────────┬─────────────────────────────────────────────────────────┤
│            │  Page Title                                    [Actions] │
│            ├─────────────────────────────────────────────────────────┤
│   Central  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│   Control  │  │  Stat    │ │  Stat    │ │  Stat    │ │  Stat    │   │
│            │  │  Card    │ │  Card    │ │  Card    │ │  Card    │   │
│            │  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
│            ├─────────────────────────────────────────────────────────┤
│            │  ┌────────────────────────────┐ ┌────────────────────┐  │
│            │  │                            │ │                    │  │
│            │  │      Activity Feed         │ │     Map View       │  │
│            │  │                            │ │                    │  │
│            │  └────────────────────────────┘ └────────────────────┘  │
└────────────┴─────────────────────────────────────────────────────────┘
```

### Components Used
- Global Header
- Central Control (sidebar)
- Stat Cards (custom)
- Activity Feed (Activity Items)
- Map with Pins

### Responsive Behavior
- **Tablet**: Stat cards 2×2 grid, activity/map stack vertically
- **Mobile**: Stat cards full width, single column

---

## List Screen

Display a collection of items with filtering and actions.

### Desktop Layout (1920×1080)
```
┌──────────────────────────────────────────────────────────────────────┐
│                         Global Header                                 │
├────────────┬─────────────────────────────────────────────────────────┤
│            │  Page Title                               [+ Add New]    │
│            ├─────────────────────────────────────────────────────────┤
│   Central  │  [Filter Tabs]        [Search]   [Sort ▼]   [Filter]    │
│   Control  ├─────────────────────────────────────────────────────────┤
│            │  ┌─────────────────────────────────────────────────────┐│
│            │  │  Name        Status      Date         Actions       ││
│            │  ├─────────────────────────────────────────────────────┤│
│            │  │  Item 1      ● Active    Apr 12       [⋮]           ││
│            │  │  Item 2      ○ Idle      Apr 11       [⋮]           ││
│            │  │  Item 3      ● Running   Apr 10       [⋮]           ││
│            │  │  Item 4      ⊘ Disabled  Apr 9        [⋮]           ││
│            │  └─────────────────────────────────────────────────────┘│
│            │                     [Pagination]                         │
└────────────┴─────────────────────────────────────────────────────────┘
```

### Components Used
- Global Header
- Central Control
- Filter Tabs
- Text Field (search)
- Dropdown Menu (sort/filter)
- Button (Add New)
- Table Rows
- Pagination

### Responsive Behavior
- **Tablet**: Reduce table columns, horizontal scroll
- **Mobile**: Convert to card list, stacked layout

---

## Detail Screen

View and edit details of a single item.

### Desktop Layout (1920×1080)
```
┌──────────────────────────────────────────────────────────────────────┐
│                         Global Header                                 │
├────────────┬─────────────────────────────────────────────────────────┤
│            │  [← Back]  Item Name                      [Edit] [⋮]    │
│            ├─────────────────────────────────────────────────────────┤
│   Central  │  [Overview] [Schedule] [History] [Settings]             │
│   Control  ├─────────────────────────────────────────────────────────┤
│            │  ┌────────────────────────────────┐ ┌──────────────────┐│
│            │  │                                │ │                  ││
│            │  │      Main Content              │ │  Side Panel      ││
│            │  │      (Details, Forms)          │ │  (Related info)  ││
│            │  │                                │ │                  ││
│            │  │                                │ │                  ││
│            │  │                                │ │                  ││
│            │  └────────────────────────────────┘ └──────────────────┘│
└────────────┴─────────────────────────────────────────────────────────┘
```

### Components Used
- Global Header
- Central Control
- Button (Back, Edit)
- Tabs
- Form Fields
- Details Panel (side)
- Activity Items (for history)

### Responsive Behavior
- **Tablet**: Side panel below main content
- **Mobile**: Tabs become scrollable, full width content

---

## Map Screen

Geographic view with interactive map pins.

### Desktop Layout (1920×1080)
```
┌──────────────────────────────────────────────────────────────────────┐
│                         Global Header                                 │
├────────────┬─────────────────────────────────────────────────────────┤
│            │  [Filter Tabs]              [Layers] [Zoom] [Location]  │
│   Central  ├─────────────────────────────────────────────────────────┤
│   Control  │  ┌─────────────────────────────────────────────────────┐│
│            │  │                                                     ││
│            │  │              Interactive Map                        ││
│            │  │                                                     ││
│            │  │         📍 📍     📍                                ││
│            │  │              📍         📍                          ││
│            │  │                    📍                               ││
│            │  │         📍              📍                          ││
│            │  │                                                     ││
│            │  └─────────────────────────────────────────────────────┘│
│            │                              [Map Pin Popover]           │
└────────────┴─────────────────────────────────────────────────────────┘
```

### Components Used
- Global Header
- Central Control
- Filter Tabs
- Button (Map controls)
- Map Pin (all variants)
- Popover (pin details)
- Tooltip (hover info)

### Responsive Behavior
- **Tablet**: Full-width map, bottom sheet for details
- **Mobile**: Full-screen map, Map/List toggle, bottom sheet

---

## Form Screen

Data entry screen for creating or editing items.

### Desktop Layout (1920×1080)
```
┌──────────────────────────────────────────────────────────────────────┐
│                         Global Header                                 │
├────────────┬─────────────────────────────────────────────────────────┤
│            │  [← Cancel]  Form Title                                  │
│            ├─────────────────────────────────────────────────────────┤
│   Central  │  ┌─────────────────────────────────────────────────────┐│
│   Control  │  │  SECTION TITLE                                      ││
│            │  │  ┌───────────────────┐ ┌───────────────────┐        ││
│            │  │  │  Text Field       │ │  Text Field       │        ││
│            │  │  └───────────────────┘ └───────────────────┘        ││
│            │  │  ┌───────────────────────────────────────────┐      ││
│            │  │  │  Select Field                              │      ││
│            │  │  └───────────────────────────────────────────┘      ││
│            │  ├─────────────────────────────────────────────────────┤│
│            │  │  ANOTHER SECTION                                    ││
│            │  │  ┌───────────────────────────────────────────┐      ││
│            │  │  │  Textarea                                  │      ││
│            │  │  └───────────────────────────────────────────┘      ││
│            │  └─────────────────────────────────────────────────────┘│
│            ├─────────────────────────────────────────────────────────┤
│            │                           [Cancel]  [Save]               │
└────────────┴─────────────────────────────────────────────────────────┘
```

### Components Used
- Global Header
- Central Control
- Button (Cancel, Save)
- Text Field
- Select Field
- Textarea
- Checkbox / Radio Groups
- Toggle

### Responsive Behavior
- **Tablet**: Narrower form, still two columns where appropriate
- **Mobile**: Single column, stacked fields, sticky footer

---

## Modal Flow

Multi-step process in a modal dialog.

### Modal Structure
```
┌─────────────────────────────────────────────────────────────┐
│  Step 1 of 3: Select Type                                ✕  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ○ Option One                                              │
│     Description of this option                              │
│                                                             │
│   ● Option Two (Selected)                                   │
│     Description of this option                              │
│                                                             │
│   ○ Option Three                                            │
│     Description of this option                              │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                    [Cancel]  [Next →]       │
└─────────────────────────────────────────────────────────────┘
```

### Components Used
- Modal
- Radio Button Group
- Button
- Progress indicator (in header)

---

## Empty States

Screens with no content yet.

### Empty State Template
```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│                         [Illustration]                          │
│                                                                 │
│                    No items found                               │
│                                                                 │
│         You haven't created any watering plans yet.             │
│         Get started by creating your first plan.                │
│                                                                 │
│                    [+ Create Plan]                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Empty State Variants
1. **First-time user**: Encouraging, instructional
2. **Filtered to empty**: Suggest adjusting filters
3. **Error loading**: Show error + retry option
4. **No search results**: Suggest different search

---

## Loading States

Screen loading patterns.

### Skeleton Loading
```
┌─────────────────────────────────────────────────────────────────┐
│  ████████████████                              ████████         │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐               │
│  │ ██████  │ │ ██████  │ │ ██████  │ │ ██████  │               │
│  │ ████    │ │ ████    │ │ ████    │ │ ████    │               │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘               │
├─────────────────────────────────────────────────────────────────┤
│  ██████████████████████████████████████████████████████████     │
│  ██████████████████████████████████████████████████████████     │
│  ██████████████████████████████████████████████████████████     │
└─────────────────────────────────────────────────────────────────┘
```

- Match skeleton to actual content structure
- Use subtle animation (shimmer)
- Show skeletons immediately, don't wait

---

## Screen Template Checklist

When creating a new screen:

### Structure
- [ ] Uses correct page structure (Desktop/Tablet/Mobile sections)
- [ ] Follows grid system
- [ ] Includes Global Header
- [ ] Has appropriate navigation (sidebar/bottom)

### Content
- [ ] Page title is clear and actionable
- [ ] Primary action is prominent
- [ ] Content hierarchy is clear
- [ ] Empty states designed
- [ ] Loading states considered

### Components
- [ ] Uses existing design system components
- [ ] Component variants match context
- [ ] States covered (default, hover, focus, disabled)
- [ ] Mobile component sizes used where appropriate

### Accessibility
- [ ] Color contrast meets WCAG 2.1 AA
- [ ] Focus states visible
- [ ] Touch targets meet minimum size
- [ ] Screen reader considerations

### Responsive
- [ ] Desktop layout works at 1920×1080
- [ ] Tablet layout works at 1024×768
- [ ] Mobile layout works at 390×844
- [ ] Content prioritized appropriately per breakpoint
