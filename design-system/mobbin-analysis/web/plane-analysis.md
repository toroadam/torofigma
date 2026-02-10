# Plane - UI/UX Analysis
> Source: Mobbin Export (403 screens) | App Type: Project Management | Platform: Web

## Executive Summary

Plane is an open-source project management tool with clean, modern design. Its issue tracking and board views offer excellent patterns for task-based workflows. **Relevant for iCentral** for workflow states, issue-like item management, and settings patterns.

---

## Navigation Architecture

### Primary Navigation (Sidebar)
- **Width**: ~240px fixed
- **Structure**:
  ```
  ┌──────────────────────────┐
  │ Logo + Workspace Name    │
  ├──────────────────────────┤
  │ 🏠 Home                  │
  │ 📋 Issues                │
  │ 📊 Cycles                │
  │ 📁 Modules               │
  │ 📈 Views                 │
  │ 📄 Pages                 │
  ├──────────────────────────┤
  │ PROJECTS                 │
  │ ▸ Project Alpha          │
  │ ▸ Project Beta           │
  ├──────────────────────────┤
  │ ⚙️ Settings              │
  └──────────────────────────┘
  ```

### Navigation Patterns
- **Expandable sections**: Projects can be collapsed
- **Active state**: Background highlight + left border accent
- **Icons**: Consistent 20px size, 8px gap from text
- **Hover**: Subtle background change

### What Works ✅
- Clear workspace/project hierarchy
- Quick access to core features
- Settings always accessible
- Collapsible for focus

### What Could Improve ⚠️
- No collapsed/icon-only mode
- Many projects = lots of scrolling

---

## Issue List View

### List Structure
```
┌─────────────────────────────────────────────────────────────────┐
│ Issues                                      [+ New Issue] [⋮]   │
├─────────────────────────────────────────────────────────────────┤
│ [Filters] [Group by ▼] [Order by ▼] [Display ▼]    🔍 Search    │
├─────────────────────────────────────────────────────────────────┤
│ ▸ Backlog (23)                                                  │
├─────────────────────────────────────────────────────────────────┤
│ □ PROJ-123  Fix login bug           [@John] [🔴High] [Apr 15]   │
│ □ PROJ-124  Add dark mode           [@Jane] [🟡Med]  [Apr 20]   │
│ □ PROJ-125  Update docs             [@Bob]  [🟢Low]  [Apr 25]   │
├─────────────────────────────────────────────────────────────────┤
│ ▸ In Progress (8)                                               │
├─────────────────────────────────────────────────────────────────┤
│ □ PROJ-120  API integration         [@John] [🔴High] [Apr 10]   │
└─────────────────────────────────────────────────────────────────┘
```

### Key Features
- **Grouping**: By status, assignee, priority, label
- **Sorting**: Created, updated, priority, due date
- **Bulk Selection**: Checkbox + shift-click range
- **Inline Properties**: Priority, assignee, due date visible
- **Collapsible Groups**: Click header to collapse

### Row Interactions
- **Hover**: Background highlight, action icons appear
- **Click**: Opens issue detail modal
- **Right-click**: Context menu with actions
- **Drag**: Reorder within group

### What Works ✅
- Grouping reduces cognitive load
- Key properties visible without clicking
- Keyboard navigation (j/k for up/down)
- Quick issue creation

### What Could Improve ⚠️
- No inline editing (must open modal)
- Limited visible metadata

---

## Issue Detail Modal

### Modal Structure
```
┌─────────────────────────────────────────────────────────────────┐
│ PROJ-123                                              [✕] [⋮]   │
├───────────────────────────────────────┬─────────────────────────┤
│                                       │ PROPERTIES              │
│ # Fix login bug                       │ ┌───────────────────┐   │
│                                       │ │ Status: Backlog   │   │
│ [Edit Description...]                 │ │ Priority: High    │   │
│                                       │ │ Assignee: @John   │   │
│ Description text goes here with       │ │ Due: Apr 15       │   │
│ markdown formatting support.          │ │ Labels: Bug, Auth │   │
│                                       │ │ Module: Core      │   │
│ ─────────────────────────────────     │ │ Cycle: Sprint 5   │   │
│                                       │ └───────────────────┘   │
│ 💬 Activity                           │                         │
│ ┌───────────────────────────────────┐ │ LINKS                   │
│ │ @Jane commented 2h ago            │ │ • PR #456               │
│ │ "Looking into this now"           │ │ • Related: PROJ-100     │
│ └───────────────────────────────────┘ │                         │
│                                       │ SUB-ISSUES              │
│ [Add comment...]                      │ □ PROJ-126 (Done)       │
│                                       │ □ PROJ-127 (Todo)       │
└───────────────────────────────────────┴─────────────────────────┘
```

### Key Characteristics
- **Width**: ~800px (large modal)
- **Layout**: Two-column (content 60%, properties 40%)
- **Animation**: Fade in + slight scale (150ms)
- **Backdrop**: Dark overlay, click to close
- **Escape**: Keyboard dismiss

### Content Area (Left)
- **Title**: Large, editable inline
- **Description**: Rich text (Markdown)
- **Activity Feed**: Comments, changes, timeline
- **Comment Input**: At bottom, always visible

### Properties Panel (Right)
- **Sticky**: Doesn't scroll with content
- **Dropdowns**: Click property to edit
- **Links Section**: Related issues, PRs
- **Sub-issues**: Nested tasks

### What Works ✅
- All context in one view
- Properties panel is efficient
- Activity feed shows collaboration
- Markdown support for rich content

### What Could Improve ⚠️
- Modal can feel cramped for long descriptions
- No split-view option

---

## Board View (Kanban)

### Board Layout
```
┌─────────────────────────────────────────────────────────────────┐
│ Board View                                   [+ Column] [⋮]     │
├─────────────────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│ │ Backlog     │ │ Todo        │ │ In Progress │ │ Done        │ │
│ │ (23)        │ │ (12)        │ │ (5)         │ │ (45)        │ │
│ ├─────────────┤ ├─────────────┤ ├─────────────┤ ├─────────────┤ │
│ │ ┌─────────┐ │ │ ┌─────────┐ │ │ ┌─────────┐ │ │ ┌─────────┐ │ │
│ │ │ Issue   │ │ │ │ Issue   │ │ │ │ Issue   │ │ │ │ Issue   │ │ │
│ │ │ Card    │ │ │ │ Card    │ │ │ │ Card    │ │ │ │ Card    │ │ │
│ │ └─────────┘ │ │ └─────────┘ │ │ └─────────┘ │ │ └─────────┘ │ │
│ │ ┌─────────┐ │ │ ┌─────────┐ │ │             │ │ ┌─────────┐ │ │
│ │ │ Issue   │ │ │ │ Issue   │ │ │             │ │ │ Issue   │ │ │
│ │ └─────────┘ │ │ └─────────┘ │ │             │ │ └─────────┘ │ │
│ │ [+ Issue]   │ │ [+ Issue]   │ │ [+ Issue]   │ │ [+ Issue]   │ │
│ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Card Design
```
┌───────────────────────────────┐
│ 🔴 PROJ-123                   │
│ Fix login authentication bug  │
│                               │
│ 🏷️ Bug  🏷️ Auth              │
│ 👤 @John      📅 Apr 15       │
└───────────────────────────────┘
```

### Interactions
- **Drag & Drop**: Smooth 200ms transition
- **Drop Zone**: Highlight on hover
- **Quick Add**: + button at column bottom
- **Card Click**: Opens detail modal

### What Works ✅
- Visual workflow representation
- Easy status changes via drag
- Card shows essential info
- Quick add reduces friction

### What Could Improve ⚠️
- Horizontal scroll on many columns
- Cards could show more metadata

---

## Settings Architecture

### Settings Navigation
```
┌────────────────────────────────────────────────────────────────┐
│ ← Settings                                                     │
├────────────────┬───────────────────────────────────────────────┤
│ WORKSPACE      │                                               │
│ General        │ General Settings                              │
│ Members        │ ─────────────────────────────────────────     │
│ Billing        │                                               │
│                │ Workspace Name                                │
│ PROJECT        │ ┌─────────────────────────────────────────┐   │
│ General        │ │ My Workspace                            │   │
│ Features       │ └─────────────────────────────────────────┘   │
│ Members        │                                               │
│ Labels         │ Workspace URL                                 │
│ States         │ plane.so/my-workspace                         │
│ Estimates      │                                               │
│                │ ┌─────────────────────────────────────────┐   │
│ ACCOUNT        │ │                                         │   │
│ Profile        │ │            Danger Zone                  │   │
│ Security       │ │  [Delete Workspace]                     │   │
│ Preferences    │ │                                         │   │
│                │ └─────────────────────────────────────────┘   │
└────────────────┴───────────────────────────────────────────────┘
```

### Key Patterns
- **Grouped Navigation**: Workspace → Project → Account
- **Back Button**: Clear exit from settings
- **Section Headers**: ALL CAPS, muted color
- **Danger Zone**: Visual separation, red button
- **Form Layout**: Label above, full-width inputs

### What Works ✅
- Logical grouping
- Clear hierarchy
- Danger zone is obvious
- Consistent form patterns

### What Could Improve ⚠️
- Deep navigation (many levels)
- Some settings hard to find

---

## Visual Design Tokens

### Colors
| Usage | Color | Hex |
|-------|-------|-----|
| Primary | Indigo | `#6366F1` |
| Background | White | `#FFFFFF` |
| Surface | Light Grey | `#F4F5F7` |
| Border | Grey | `#E4E4E7` |
| Text Primary | Dark | `#18181B` |
| Text Secondary | Medium | `#71717A` |
| Success | Green | `#22C55E` |
| Warning | Amber | `#EAB308` |
| Error | Red | `#EF4444` |

### Priority Colors
- 🔴 Urgent: `#EF4444`
- 🟠 High: `#F97316`
- 🟡 Medium: `#EAB308`
- 🟢 Low: `#22C55E`
- ⚪ None: `#71717A`

### Status Colors
- Backlog: `#71717A` (Grey)
- Todo: `#3B82F6` (Blue)
- In Progress: `#EAB308` (Amber)
- Done: `#22C55E` (Green)
- Cancelled: `#EF4444` (Red)

### Typography
- **Font**: Inter
- **H1**: 24px, Semi-bold
- **H2**: 18px, Semi-bold
- **Body**: 14px, Regular
- **Small**: 12px, Regular
- **Mono**: JetBrains Mono (IDs)

### Spacing
- `4px` - Micro spacing
- `8px` - Component internal
- `16px` - Component gap
- `24px` - Section gap
- `32px` - Major sections

---

## Patterns Relevant to iCentral

### Highly Relevant ⭐⭐⭐
1. **Status-based Grouping**: Items grouped by workflow state
2. **Detail Modal**: Two-column layout with properties sidebar
3. **Settings Structure**: Grouped navigation, danger zones
4. **Priority System**: Color-coded visual hierarchy
5. **Keyboard Shortcuts**: Power user efficiency

### Moderately Relevant ⭐⭐
1. **Board View**: If Retrieve Flow has status-based items
2. **Activity Feed**: For audit trail/history
3. **Filter/Group Controls**: Toolbar pattern

### Less Relevant ⭐
1. **Sprint/Cycle Management**: Time-boxed planning
2. **Module Organization**: Code-based grouping

---

## Key Takeaways for iCentral Retrieve Flow

1. **Status Grouping**: Group items by state (Pending, Active, Complete, Error) - reduces scanning
2. **Property Panel**: Right sidebar for item details is efficient for data-heavy views
3. **Quick Actions**: Bulk operations accessible but not overwhelming
4. **Visual Priority**: Use color consistently for importance/urgency
5. **Keyboard First**: Support j/k navigation, shortcuts for power users
6. **Progressive Detail**: List → Modal → Full page (if needed)
