# Mobbin Pattern Synthesis - Cross-App Analysis
> Synthesized from 11 apps (4,514 screens) across mobile and web platforms

## Executive Summary

This document synthesizes UI/UX patterns observed across all analyzed Mobbin apps to identify **universal best practices** and **platform-specific patterns**. These patterns form the foundation for iCentral's Retrieve Flow design.

---

## Universal Navigation Patterns

### 1. Persistent Primary Navigation

**Pattern**: Primary navigation is always accessible and maintains context.

| App | Implementation | Position |
|-----|---------------|----------|
| Attio | Collapsible rail | Left |
| Plane | Fixed sidebar | Left |
| Shopify | Fixed sidebar | Left |
| Mobile apps | Tab bar | Bottom |

**Best Practices**:
- ✅ Left rail for desktop (56-240px width)
- ✅ Bottom tabs for mobile (max 5 items)
- ✅ Icon + text labels (not icon-only)
- ✅ Visual indicator for active state
- ✅ Consistent across all pages

**Anti-Patterns**:
- ❌ Hamburger menus hiding critical navigation
- ❌ Icon-only without hover labels
- ❌ Changing navigation between sections

### 2. Breadcrumb Context

**Pattern**: Show user's location in hierarchy.

```
Dashboard > Orders > Order #1234
```

**Best Practices**:
- ✅ Clickable intermediate levels
- ✅ Current page is not a link
- ✅ Max 3-4 levels visible
- ✅ Truncate middle if too long

---

## Data Table Excellence

### Observed Across: Attio, Plane, Shopify

### Column Features (Ranked by Usefulness)

| Feature | Attio | Plane | Shopify | Recommendation |
|---------|-------|-------|---------|----------------|
| Sortable | ✅ | ✅ | ✅ | **Required** |
| Filterable | ✅ | ✅ | ✅ | **Required** |
| Resizable | ✅ | ❌ | ❌ | Nice to have |
| Reorderable | ✅ | ❌ | ❌ | Nice to have |
| Hideable | ✅ | ❌ | ❌ | Nice to have |

### Row Interactions

**Standard Pattern**:
```
┌──────────────────────────────────────────────────────────────┐
│ [□] │ ID      │ Name          │ Status    │ Actions   │
├──────────────────────────────────────────────────────────────┤
│ [□] │ RET-001 │ Retrieval Job │ ● Active  │ [⋮]       │
│     │         │               │           │  (hover)  │
└──────────────────────────────────────────────────────────────┘
```

**Best Practices**:
- ✅ Hover reveals row actions
- ✅ Click row opens detail (not action menu)
- ✅ Checkbox for bulk selection
- ✅ Status badges with color coding
- ✅ Relative timestamps ("2 min ago")

### Bulk Actions Pattern

```
┌──────────────────────────────────────────────────────────────┐
│ ✓ 3 selected    [Edit] [Delete] [Export]    [Clear selection]│
└──────────────────────────────────────────────────────────────┘
```

**Best Practices**:
- ✅ Action bar appears on selection
- ✅ Count shown prominently
- ✅ Clear selection option
- ✅ Destructive actions require confirmation

---

## Detail View Patterns

### Pattern A: Slide-Out Panel (Attio)

**Best For**: Quick reference while maintaining list context

```
┌────────────────────────────┬─────────────────────┐
│ Table View                 │ Detail Panel        │
│ (dimmed)                   │ ────────────────    │
│                            │ Item Details        │
│                            │ [Tab] [Tab] [Tab]   │
│                            │ Properties...       │
└────────────────────────────┴─────────────────────┘
```

**Characteristics**:
- Width: 400-500px
- Slide from right
- Click backdrop to close
- Independent scroll

### Pattern B: Modal (Plane)

**Best For**: Focused editing with full context

```
┌────────────────────────────────────────────────────┐
│                    Modal (800px)                   │
│ ┌─────────────────────────┬──────────────────────┐│
│ │ Content                 │ Properties Sidebar   ││
│ │ - Title                 │ - Status             ││
│ │ - Description           │ - Priority           ││
│ │ - Activity              │ - Assignee           ││
│ └─────────────────────────┴──────────────────────┘│
└────────────────────────────────────────────────────┘
```

**Characteristics**:
- Width: 700-900px
- Centered with backdrop
- Escape to close
- Two-column internal layout

### Pattern C: Full Page (Shopify)

**Best For**: Complex items with many sections

```
┌────────────────────────────────────────────────────┐
│ ← Back    Item Title              [Actions]        │
├────────────────────────────────────────────────────┤
│ ┌──────────────────────────┐ ┌──────────────────┐ │
│ │ Main Content Card        │ │ Sidebar          │ │
│ │                          │ │ - Quick Info     │ │
│ │                          │ │ - Related Items  │ │
│ └──────────────────────────┘ └──────────────────┘ │
│ ┌──────────────────────────────────────────────┐   │
│ │ Timeline / Activity                          │   │
│ └──────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────┘
```

**Characteristics**:
- Full viewport
- Two-column layout (65/35 split)
- Cards for grouping
- Sticky header with back navigation

### Recommendation for iCentral

| Scenario | Recommended Pattern |
|----------|---------------------|
| Quick status check | Slide-out panel |
| Edit item properties | Modal |
| Complex item with history | Full page |

---

## Status Indicator Patterns

### Color Coding (Universal)

| Status Type | Color | Hex | Usage |
|------------|-------|-----|-------|
| Active/In Progress | Blue/Amber | `#3B82F6`/`#F59E0B` | Currently running |
| Success/Complete | Green | `#22C55E` | Finished successfully |
| Warning/Pending | Yellow/Amber | `#EAB308` | Needs attention |
| Error/Failed | Red | `#EF4444` | Requires action |
| Inactive/Disabled | Grey | `#6B7280` | Not in use |

### Badge Patterns

**Dot + Label (Recommended)**:
```
● Active    ○ Pending    ✓ Complete    ✕ Failed
```

**Pill Badge (Alternative)**:
```
[Active]  [Pending]  [Complete]  [Failed]
```

**Best Practices**:
- ✅ Color + icon/shape (not color alone)
- ✅ Text label for clarity
- ✅ Consistent across entire app
- ✅ Tooltip for additional detail

---

## Filter & Search Patterns

### Filter Bar Structure

```
┌────────────────────────────────────────────────────────────────┐
│ 🔍 [Search...        ] [Status ▼] [Date ▼] [+ Filter] [Clear] │
└────────────────────────────────────────────────────────────────┘
```

### Active Filters Display

```
┌────────────────────────────────────────────────────────────────┐
│ Filters: [Status: Active ✕] [Date: Last 7 days ✕]   Clear all │
└────────────────────────────────────────────────────────────────┘
```

**Best Practices**:
- ✅ Search is prominent and always visible
- ✅ Common filters as dropdowns
- ✅ Active filters shown as removable chips
- ✅ "Clear all" option
- ✅ Real-time filtering (no submit button)

---

## Settings Architecture

### Navigation Patterns

**Pattern A: Card Grid (Shopify)**
```
┌────────┐ ┌────────┐ ┌────────┐
│ 🏠     │ │ 👤     │ │ 🔔     │
│ General│ │ Users  │ │ Notifs │
└────────┘ └────────┘ └────────┘
```

**Pattern B: Sidebar List (Attio, Plane)**
```
┌────────────────┬─────────────────────────┐
│ General        │ Settings Content        │
│ Users          │                         │
│ Notifications  │                         │
│ Security       │                         │
│ ─────────────  │                         │
│ Danger Zone    │                         │
└────────────────┴─────────────────────────┘
```

**Recommendation**: Sidebar list for complex settings, card grid for simple settings index.

### Danger Zone Pattern

```
┌────────────────────────────────────────────────────────────────┐
│ ⚠️ Danger Zone                                                 │
├────────────────────────────────────────────────────────────────┤
│ Delete this item                                               │
│ This action cannot be undone.                                  │
│                                              [Delete Item]     │
└────────────────────────────────────────────────────────────────┘
```

**Best Practices**:
- ✅ Visual separation (border or background)
- ✅ Clear warning text
- ✅ Red button for destructive action
- ✅ Confirmation dialog required

---

## Dashboard KPI Patterns

### KPI Card Structure

```
┌─────────────────────────────┐
│ Metric Label                │
│ 1,234                       │
│ ↑ 12.5% vs last week        │
└─────────────────────────────┘
```

### Grid Layouts

**3-Column (Shopify style)**:
```
┌───────────────┬───────────────┬───────────────┐
│ KPI 1         │ KPI 2         │ KPI 3         │
└───────────────┴───────────────┴───────────────┘
```

**4-Column (Data-heavy)**:
```
┌──────────┬──────────┬──────────┬──────────┐
│ KPI 1    │ KPI 2    │ KPI 3    │ KPI 4    │
└──────────┴──────────┴──────────┴──────────┘
```

**Best Practices**:
- ✅ Primary metric large and bold
- ✅ Trend indicator with direction arrow
- ✅ Comparison period stated
- ✅ Click to drill down
- ✅ 3-5 KPIs max (Miller's Law)

---

## Empty States

### Structure

```
┌─────────────────────────────────────────────────┐
│                                                 │
│              [Illustration]                     │
│                                                 │
│           No items found                        │
│    Create your first item to get started        │
│                                                 │
│              [+ Create Item]                    │
│                                                 │
└─────────────────────────────────────────────────┘
```

**Best Practices**:
- ✅ Friendly illustration (not just icon)
- ✅ Clear headline
- ✅ Helpful subtitle
- ✅ Primary action button
- ✅ Link to documentation (if complex)

---

## Loading States

### Skeleton Pattern (Preferred)

```
┌─────────────────────────────────────────────────┐
│ ████████████████                                │
│ ██████████                                      │
│ ┌──────────────────────────────────────────────┐│
│ │ ████  ███████████  ████████  ████            ││
│ │ ████  ███████████  ████████  ████            ││
│ │ ████  ███████████  ████████  ████            ││
│ └──────────────────────────────────────────────┘│
└─────────────────────────────────────────────────┘
```

**Best Practices**:
- ✅ Match layout of loaded content
- ✅ Subtle pulse animation
- ✅ Grey placeholder shapes
- ✅ No spinner blocking content

### Progress Indicator (For Known Duration)

```
┌─────────────────────────────────────────────────┐
│ Loading retrieval data...                       │
│ ████████████████████░░░░░░░░░░░░░  65%         │
└─────────────────────────────────────────────────┘
```

---

## Typography Hierarchy

### Consistent Across All Apps

| Level | Size | Weight | Usage |
|-------|------|--------|-------|
| H1 | 24-28px | Semi-bold | Page titles |
| H2 | 18-20px | Semi-bold | Section headers |
| H3 | 16px | Medium | Card titles |
| Body | 14px | Regular | Content |
| Small | 12px | Regular | Metadata, captions |

### Line Height
- Headings: 1.2-1.3
- Body: 1.5
- Small: 1.4

---

## Spacing System

### Consistent Scale

| Token | Value | Usage |
|-------|-------|-------|
| `space-xs` | 4px | Icon padding |
| `space-sm` | 8px | Input padding |
| `space-md` | 12-16px | Card padding |
| `space-lg` | 20-24px | Section gap |
| `space-xl` | 32px | Page sections |

---

## Key Patterns for iCentral Retrieve Flow

### Must Have (From All Apps) ⭐⭐⭐

1. **Nav Rail**: Consistent left sidebar navigation (56-240px)
2. **Status Badges**: Color + icon + label for all states
3. **Data Table**: Sortable, filterable, bulk actions
4. **Detail Panel/Modal**: Two-column layout with properties sidebar
5. **Filter Bar**: Search + dropdown filters + active filter chips
6. **KPI Cards**: Metric + trend + comparison period
7. **Loading Skeletons**: Maintain layout during load
8. **Empty States**: Illustration + CTA

### Should Have ⭐⭐

1. **Keyboard Navigation**: j/k for rows, Cmd+K for search
2. **Breadcrumbs**: Context for deep navigation
3. **Timeline/Activity**: Audit trail for items
4. **Settings Structure**: Grouped, with danger zone

### Nice to Have ⭐

1. **Column Customization**: Resize, reorder, hide
2. **Saved Views/Filters**: Persist common filter combinations
3. **Kanban View**: Alternative to table for status workflows

---

## Anti-Patterns to Avoid

1. ❌ **Color-only status indicators** - Always pair with icon/text
2. ❌ **Hidden navigation** - Keep primary nav visible
3. ❌ **Auto-save without confirmation** - For important actions
4. ❌ **Icon-only buttons** - Add labels or tooltips
5. ❌ **Infinite scroll without position** - Show item count/position
6. ❌ **Modal inside modal** - Use slide-out or replace
7. ❌ **Blocking spinners** - Use skeleton loading
8. ❌ **Ambiguous destructive actions** - Require confirmation

---

## Implementation Priority for Retrieve Flow

### Phase 1: Foundation
- Nav rail with iCentral menu
- Basic data table with sorting
- Status badge system
- Detail panel (slide-out)

### Phase 2: Enhancement
- Advanced filtering
- Bulk actions
- KPI summary cards
- Loading states

### Phase 3: Polish
- Keyboard shortcuts
- Saved filters/views
- Timeline/activity
- Empty states with illustrations
