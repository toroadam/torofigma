# Attio CRM - UI/UX Analysis
> Source: Mobbin Export (693 screens) | App Type: B2B CRM | Platform: Web

## Executive Summary

Attio is a modern CRM with exceptional data visualization and relationship management. Its clean, minimalist design prioritizes information density without sacrificing usability. **Highly relevant for iCentral** due to similar data-heavy dashboard requirements.

---

## Navigation Architecture

### Primary Navigation (Left Rail)
- **Width**: ~56px collapsed, ~240px expanded
- **Pattern**: Icon-only by default, text on hover/expand
- **Sections**:
  - Home/Dashboard (top)
  - Objects (Companies, People, Deals)
  - Lists & Collections
  - Reports & Analytics
  - Settings (bottom-anchored)

### Secondary Navigation
- **Breadcrumbs**: Object > List > Record pattern
- **Tabs**: Within record detail views
- **Quick Switcher**: Cmd+K global search

### What Works ✅
- Consistent nav rail across all views
- Clear visual hierarchy (primary → secondary → tertiary)
- Persistent context (always know where you are)
- Keyboard shortcuts for power users

### What Could Improve ⚠️
- Deep nesting can lose context
- Some icons ambiguous without labels

---

## Data Table Patterns

### Table Structure
```
┌─────────────────────────────────────────────────────────┐
│ [Checkbox] │ Name (Sortable)      │ Custom Fields...    │
├─────────────────────────────────────────────────────────┤
│ [□]        │ Acme Corp            │ Status │ Owner │ $  │
│ [□]        │ Beta Inc             │ Status │ Owner │ $  │
└─────────────────────────────────────────────────────────┘
```

### Column Features
- **Resizable**: Drag handles between columns
- **Reorderable**: Drag to rearrange
- **Hideable**: Column picker dropdown
- **Sortable**: Click header, visual indicator (↑↓)
- **Filterable**: Per-column filter dropdowns

### Row Interactions
- **Hover State**: Subtle background highlight (#F9FAFB)
- **Selection**: Checkbox + row highlight
- **Inline Edit**: Click cell to edit (not all fields)
- **Quick Actions**: Hover reveals action icons (right side)
- **Click to Open**: Opens detail panel (not new page)

### Bulk Actions
- Selection count badge
- Action bar appears at top
- Common actions: Edit, Delete, Export, Assign

### What Works ✅
- Excellent information density
- Inline editing reduces friction
- Bulk actions are discoverable
- Column customization is intuitive

### What Could Improve ⚠️
- Some inline edits require too many clicks
- Scroll position can be lost on save

---

## Detail Panel (Slide-Out)

### Layout Structure
```
┌──────────────────────────────────────────┐
│ [←] Company Name                    [✕]  │
├──────────────────────────────────────────┤
│ ┌──────────────────────────────────────┐ │
│ │ Avatar │ Company Name                │ │
│ │        │ Website • Industry          │ │
│ └──────────────────────────────────────┘ │
├──────────────────────────────────────────┤
│ [Overview] [Activity] [Notes] [Files]    │
├──────────────────────────────────────────┤
│ DETAILS                                  │
│ ┌────────────────┬────────────────────┐  │
│ │ Status         │ [Active ▼]         │  │
│ │ Owner          │ [@John]            │  │
│ │ Revenue        │ [$1.2M]            │  │
│ │ Last Contact   │ [3 days ago]       │  │
│ └────────────────┴────────────────────┘  │
├──────────────────────────────────────────┤
│ RELATED                                  │
│ • 5 People                               │
│ • 3 Deals                                │
│ • 12 Activities                          │
└──────────────────────────────────────────┘
```

### Key Characteristics
- **Width**: ~480px (fixed)
- **Animation**: Slide from right (200ms ease-out)
- **Backdrop**: Dim background, click to close
- **Scroll**: Independent scroll within panel
- **Sticky Header**: Company name + close always visible

### What Works ✅
- Maintains table context while viewing details
- Tab organization reduces overwhelm
- Related items provide quick navigation
- Edit-in-place for most fields

### What Could Improve ⚠️
- Panel can feel cramped for complex records
- No resize option

---

## Kanban/Pipeline Views

### Board Structure
```
┌─────────────┬─────────────┬─────────────┬─────────────┐
│ Lead (12)   │ Contact (8) │ Proposal(5) │ Won (23)    │
├─────────────┼─────────────┼─────────────┼─────────────┤
│ ┌─────────┐ │ ┌─────────┐ │ ┌─────────┐ │ ┌─────────┐ │
│ │ Card    │ │ │ Card    │ │ │ Card    │ │ │ Card    │ │
│ │ $10k    │ │ │ $25k    │ │ │ $50k    │ │ │ $100k   │ │
│ └─────────┘ │ └─────────┘ │ └─────────┘ │ └─────────┘ │
│ ┌─────────┐ │ ┌─────────┐ │             │ ┌─────────┐ │
│ │ Card    │ │ │ Card    │ │             │ │ Card    │ │
└─────────────┴─────────────┴─────────────┴─────────────┘
```

### Column Features
- **Header**: Stage name + count + aggregate value
- **Color coding**: Subtle left border per stage
- **Collapse**: Minimize less-used columns
- **Add Card**: + button at bottom of each column

### Card Design
- **Height**: ~100px (compact)
- **Content**: Name, key metric, owner avatar, due date
- **Hover**: Elevation shadow, quick action icons
- **Drag**: Smooth animation, insertion indicator

### What Works ✅
- Clear stage progression
- Aggregated metrics per stage
- Smooth drag-and-drop
- Visual density is good

### What Could Improve ⚠️
- Limited card customization
- Hard to see all stages on narrow screens

---

## Filter & Search Patterns

### Filter Bar
```
┌─────────────────────────────────────────────────────────┐
│ [🔍 Search...] [+ Filter] [Status ▼] [Owner ▼] [Clear]  │
└─────────────────────────────────────────────────────────┘
```

### Filter Types
- **Text Search**: Global across visible columns
- **Dropdown Filters**: Single/multi-select
- **Date Filters**: Presets + custom range
- **Number Filters**: Range, greater/less than
- **Advanced**: Compound AND/OR logic

### Active Filter Display
- Chips showing applied filters
- X to remove individual filter
- "Clear all" link
- Filter count badge

### What Works ✅
- Quick access to common filters
- Clear indication of active filters
- Saved filter views
- Real-time filtering

### What Could Improve ⚠️
- Advanced filters buried in UI
- Learning curve for compound filters

---

## Settings & Configuration

### Settings Structure
```
┌─────────────────────────────────────────────────────────┐
│ Settings                                                │
├──────────────┬──────────────────────────────────────────┤
│ General      │ ┌──────────────────────────────────────┐ │
│ Workspace    │ │ Organization Name                    │ │
│ Users        │ │ [Attio Inc                        ]  │ │
│ Billing      │ │                                      │ │
│ Integrations │ │ Timezone                             │ │
│ API          │ │ [UTC-8 Pacific ▼]                    │ │
│              │ │                                      │ │
│              │ │ [Save Changes]                       │ │
│              │ └──────────────────────────────────────┘ │
└──────────────┴──────────────────────────────────────────┘
```

### Key Patterns
- **Two-column layout**: Nav left, content right
- **Section headers**: Clear grouping of related settings
- **Form labels**: Above inputs (not floating)
- **Save behavior**: Explicit save button (not auto-save)
- **Destructive actions**: Red text/button, confirmation required

### What Works ✅
- Logical grouping of settings
- Clear hierarchy
- Confirmation for dangerous actions
- Good use of whitespace

---

## Visual Design System

### Color Palette
| Usage | Color | Notes |
|-------|-------|-------|
| Primary | `#4F46E5` | Indigo - actions, links |
| Background | `#FFFFFF` | Clean white base |
| Surface | `#F9FAFB` | Subtle grey for cards |
| Border | `#E5E7EB` | Light grey dividers |
| Text Primary | `#111827` | Near black |
| Text Secondary | `#6B7280` | Medium grey |
| Success | `#10B981` | Green |
| Warning | `#F59E0B` | Amber |
| Error | `#EF4444` | Red |

### Typography
- **Headings**: Inter, Semi-bold
- **Body**: Inter, Regular, 14px
- **Small**: Inter, Regular, 12px
- **Mono**: For IDs, codes

### Spacing Scale
- `4px` - Tight (icon padding)
- `8px` - Compact (input padding)
- `12px` - Default (card padding)
- `16px` - Relaxed (section gaps)
- `24px` - Spacious (major sections)

### Shadows
- **Card**: `0 1px 3px rgba(0,0,0,0.1)`
- **Dropdown**: `0 4px 6px rgba(0,0,0,0.1)`
- **Modal**: `0 10px 25px rgba(0,0,0,0.15)`

---

## Patterns to Apply to iCentral

### Highly Relevant ⭐⭐⭐
1. **Nav Rail Design**: Collapsible, icon + text, bottom-anchored settings
2. **Data Table**: Sortable, filterable, bulk actions, inline edit
3. **Detail Panel**: Slide-out, tabbed sections, edit-in-place
4. **Filter Bar**: Search + dropdown filters + active filter chips
5. **Color System**: Muted palette with accent for actions

### Moderately Relevant ⭐⭐
1. **Kanban View**: If iCentral needs status-based workflows
2. **Settings Layout**: Two-column pattern
3. **Empty States**: Helpful illustrations + CTAs

### Less Relevant ⭐
1. **CRM-specific features**: Relationship mapping, email integration
2. **Advanced reporting**: May not match iCentral's needs

---

## Key Takeaways for iCentral Retrieve Flow

1. **Information Density**: Attio packs a lot of data without feeling cramped - use similar spacing ratios
2. **Progressive Disclosure**: Summary in table → details in panel → full view if needed
3. **Consistent Interaction**: Same patterns (click, hover, drag) throughout
4. **Clear Visual Hierarchy**: Primary actions are obvious, secondary are discoverable
5. **Keyboard Accessibility**: Power users can navigate without mouse
6. **Contextual Actions**: Show relevant actions based on selection/context
