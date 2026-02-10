# Tables

> Toro Design System - Table Components

## Overview

Table components display structured data in rows and columns. The system provides specialized table rows for different data types (Course Reports, Watering Plans) with support for selection, sorting, and responsive layouts.

---

## Course Report Row

**Component Key**: `d3a25b1b8bf98ebe68ae8607e9a85ecf6e82fc3f`  
**Variants**: 10

Displays course/controller data with status information.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Hover, Focus, Selected | Default |
| **Type** | Header, Body, Loading | Body |
| **Size** | Default, Mobile | Default |

### Columns (Course Report)
1. **Name** - Controller/course name
2. **Status** - Running, Available, Disabled
3. **Last Watered** - Date/time
4. **Total Runtime** - Duration
5. **Actions** - Overflow menu

---

## Course Report Cell

**Component Key**: `3bbe0e3bc1a28c2d6a0e89ca86b09dfc86679b9c`  
**Variants**: 24

Individual cell component for Course Report tables.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Hover, Focus | Default |
| **Type** | Text, Status, Date, Duration, Action | Text |
| **Background** | On Light, On Dark | On Light |
| **Alignment** | Left, Center, Right | Left |

---

## Watering Plan Row

**Component Key**: `1a1bc7dcfc4ff5f8d2a33dfa79a3b67c88e4ca4f`  
**Variants**: 15

Displays watering plan data with schedule information.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Hover, Focus, Selected, Active | Default |
| **Type** | Header, Body, Loading | Body |
| **Size** | Default, Mobile | Default |

### Columns (Watering Plan)
1. **Name** - Plan name
2. **Schedule** - Days/frequency
3. **Next Run** - Scheduled time
4. **Zones** - Number of zones
5. **Status** - Active, Paused, Disabled
6. **Actions** - Edit, Delete, Toggle

---

## Watering Plan Cell

**Component Key**: `1cde5f57b53e96ac7ee8423c4d70c738aa3ab7f2`  
**Variants**: 30

Individual cell component for Watering Plan tables.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Hover, Focus | Default |
| **Type** | Text, Status, Schedule, Count, Toggle, Action | Text |
| **Background** | On Light, On Dark | On Light |

---

## Table Structure

### Header Row
- **Background**: Neutral/10 (`#F4F5F5`)
- **Text**: Body/Small-Bold, Neutral/60
- **Height**: 48px
- **Sortable columns**: Display sort indicator
- **Sticky**: Fixed during scroll (optional)

### Body Rows
- **Background**: Alternating Neutral/0 and Neutral/5
- **Text**: Body/Small, Neutral/80
- **Height**: 56px (Default), 64px (Mobile)
- **Border**: 1px bottom, Neutral/20

### Loading State
- Skeleton placeholder animation
- Same dimensions as content rows

---

## Row States

| State | Visual Treatment | Interaction |
|-------|------------------|-------------|
| **Default** | Base colors | Clickable |
| **Hover** | Neutral/10 background | Pointer cursor |
| **Focus** | Focus ring, Neutral/10 | Keyboard navigation |
| **Selected** | Informative/10 background, left border | Checkbox checked |
| **Active** | Informative/5 background | Currently viewing |

---

## Selection Patterns

### Single Selection
- Clicking row selects it
- Previous selection cleared
- Use for drill-down navigation

### Multi-Selection
- Checkbox column (first)
- Header checkbox for select all
- Shift+click for range selection
- Count display in header

### Selection Actions
- Bulk actions toolbar appears when items selected
- Actions: Delete, Export, Edit, etc.

---

## Sorting

### Sort Indicators
- **None**: No indicator
- **Ascending**: Up arrow (↑)
- **Descending**: Down arrow (↓)

### Sort Interaction
1. Click header to sort ascending
2. Click again for descending
3. Click third time to clear sort

### Multi-Column Sort
- Hold Shift + click for secondary sort
- Display sort priority (1, 2, etc.)

---

## Responsive Behavior

### Desktop (≥1024px)
- Full table with all columns
- Horizontal scroll if needed
- Fixed header on scroll

### Tablet (768-1023px)
- Prioritize essential columns
- Hide secondary columns
- Expandable row detail

### Mobile (<768px)
- Card-based layout (stack rows vertically)
- Or horizontal scroll table
- Touch-friendly row height (64px min)

---

## Empty State

When no data is available:
- Center-aligned message
- Illustration (optional)
- Call-to-action button
- Minimum height: 200px

### Empty State Messages
- **No results**: "No controllers found. Try adjusting your filters."
- **No data**: "No watering plans yet. Create your first plan."

---

## Pagination

### Controls
- Items per page selector (10, 25, 50, 100)
- Page navigation (Previous, 1, 2, 3, ..., Next)
- Showing X-Y of Z items

### Position
- Below table
- Right-aligned controls
- Consistent padding

---

## Usage Guidelines

### Column Width
- Use auto-width based on content
- Set min-width for narrow columns
- Allow text truncation with ellipsis

### Data Formatting
- **Dates**: "Apr 12, 2024" or relative ("2 days ago")
- **Duration**: "2h 15m" or "02:15:00"
- **Numbers**: Thousand separators (1,234)
- **Status**: Color-coded badges

### Accessibility
- Use proper `<table>` semantics
- Column headers linked to cells
- Keyboard navigation support
- Screen reader announcements for sort changes

---

## Figma Component Keys

```javascript
// Course Report Table
'Course Report Row': 'd3a25b1b8bf98ebe68ae8607e9a85ecf6e82fc3f'
'Course Report Cell': '3bbe0e3bc1a28c2d6a0e89ca86b09dfc86679b9c'

// Watering Plan Table
'Watering Plan Row': '1a1bc7dcfc4ff5f8d2a33dfa79a3b67c88e4ca4f'  
'Watering Plan Cell': '1cde5f57b53e96ac7ee8423c4d70c738aa3ab7f2'

// Table-related components (from other pages)
// Headers, sorting indicators, selection checkboxes
// inherit from Form Fields and Button components
```

---

## Related Components

- **Checkbox** - For row selection
- **Dropdown Menu** - For row actions
- **Button** - For table actions (Add, Export)
- **Filter Tabs** - For table filtering
