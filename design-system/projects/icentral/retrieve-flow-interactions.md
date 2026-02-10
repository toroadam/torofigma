# Retrieve Flow - Interaction Specification

## Overview

This document defines all interactions, states, and user flows for the Retrieve Flow screen in iCentral.

**Figma Page:** 🟡 Retrieve Flow (7102:77674)  
**Total Variants:** 11 frames

---

## Variant Inventory

| # | Variant Name | Frame ID | Purpose |
|---|-------------|----------|---------|
| 1 | Retrieve Flow | 7363:283070 | Default state |
| 2 | Row Hover | 7372:116183 | Table row hover feedback |
| 3 | Row Selected | 7372:116431 | Multi-select with checkboxes |
| 4 | Row Expanded | 7372:116679 | Expanded row details |
| 5 | Empty State | 7372:116927 | No controllers connected |
| 6 | Loading State | 7372:117175 | Data loading skeleton |
| 7 | Error State | 7372:117639 | Connection error |
| 8 | Alarms Filter | 7372:117970 | Filter by alarm status |
| 9 | Warnings Filter | 7372:118261 | Filter by warning status |
| 10 | Confirm Modal | 7372:118614 | Retrieve confirmation dialog |
| 11 | Success Toast | 7372:118947 | Operation success feedback |

---

## Page Layout

```
┌─────────────────────────────────────────────────────────────┐
│ Navigation Bar                                              │
├────┬────────────────────────────────────────────────────────┤
│    │ Page Header                                            │
│ S  │ ┌─────────────────────────────────────────────────────┐│
│ I  │ │ "Retrieve Flow"  [↓ Retrieve All] [Last 30d] [Export]│
│ D  │ └─────────────────────────────────────────────────────┘│
│ E  │                                                        │
│    │ KPI Status Cards (6 cards)                            │
│ R  │ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ...      │
│ A  │ │Alarms 3│ │ET Fail │ │Sync  1 │ │Rain  0 │          │
│ I  │ └────────┘ └────────┘ └────────┘ └────────┘          │
│ L  │                                                        │
│    │ Chart Card                                             │
│    │ ┌─────────────────────────────────────────────────────┐│
│    │ │ "Retrieve Activity Over Time" [Daily|Weekly|Monthly]││
│    │ │ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~            ││
│    │ │        Line chart visualization                     ││
│    │ └─────────────────────────────────────────────────────┘│
│    │                                                        │
│    │ Filter Pills                                           │
│    │ [118 All Controllers] [● 3 Alarms] [● 7 Warnings] ... │
│    │                                                        │
│    │ Controller Status Table                                │
│    │ ┌─────────────────────────────────────────────────────┐│
│    │ │ ☐ │ Name            │ Location │ Type │ Status │ ...││
│    │ │ ☐ │ ESP Controller  │ Main Bld │ Plus │ ● Active│   ││
│    │ │ ☐ │ Eagle-CAT4-2770 │ North    │ Eagle│ ● Active│   ││
│    │ └─────────────────────────────────────────────────────┘│
└────┴────────────────────────────────────────────────────────┘
```

---

## Interaction Definitions

### 1. Page Header Actions

#### "Retrieve All" Button
- **Trigger:** Click
- **Action:** Opens Confirm Retrieve Modal for ALL controllers
- **States:** Default → Hover → Pressed → Disabled (during operation)
- **Keyboard:** Accessible via Tab, activated with Enter/Space

#### "Last 30 Days" Dropdown
- **Trigger:** Click
- **Action:** Opens date range selector
- **Options:** Last 7 days, Last 30 days, Last 90 days, Custom range
- **Behavior:** Updates chart and KPI data on selection

#### "Export" Button
- **Trigger:** Click
- **Action:** Opens export menu
- **Options:** Export CSV, Export PDF, Export to Email
- **Feedback:** Toast notification on success

---

### 2. KPI Status Cards

#### Interactions
- **Hover:** Subtle lift effect (translateY: -2px, shadow increase)
- **Click:** Filters table to show only that status
- **Active State:** Card gets highlighted border
- **Keyboard:** Tab-focusable, Enter to activate filter

#### Status Types
| Status | Color | Dot | Meaning |
|--------|-------|-----|---------|
| Alarms | #DC2626 | 🔴 | Critical issues requiring attention |
| ET Failures | #DC2626 | 🔴 | Evapotranspiration calculation failures |
| Out of Sync | #3B82F6 | 🔵 | Controllers needing data sync |
| Rain Shutdown | #14B8A6 | 🔵 | Controllers in rain delay mode |
| Offline | #6B7280 | ⚫ | Disconnected controllers |
| Pending | #22C55E | 🟢 | Awaiting scheduled operation |

---

### 3. Chart Card

#### Time Toggle
- **Options:** Daily / Weekly / Monthly
- **Default:** Weekly
- **Behavior:** 
  - Smooth transition animation (300ms ease)
  - Data re-aggregates to selected interval
  - Y-axis scale adjusts automatically

#### Chart Interactions
- **Hover on Data Point:** Tooltip with exact value
  ```
  ┌─────────────────┐
  │ Jan 15, 2024    │
  │ 342 gallons     │
  │ +12% vs avg     │
  └─────────────────┘
  ```
- **Click on Data Point:** Filters table to that day's data
- **Drag to Select:** Range selection for detailed view

---

### 4. Filter Pills Bar

#### Pill States
| State | Background | Text | Border |
|-------|------------|------|--------|
| Default | White | Gray-700 | Gray-200 |
| Hover | Gray-50 | Gray-800 | Gray-300 |
| Active | Status Color | White | None |
| Disabled | Gray-100 | Gray-400 | None |

#### Interactions
- **Click:** Toggle filter on/off
- **Multiple Selection:** Allowed (additive filtering)
- **Clear All:** Implicit by clicking "All Controllers"
- **Keyboard:** Arrow keys navigate pills, Space toggles

#### Status Dot Colors
- "All Controllers" - No dot (count only)
- "Alarms" - Red (#DC2626)
- "Warnings" - Orange (#F59E0B)
- "Offline" - Gray (#6B7280)

---

### 5. Controller Status Table

#### Row States
| State | Background | Trigger |
|-------|------------|---------|
| Default | White | None |
| Hover | #F7F7F7 | Mouse over |
| Selected | #EFF4FF | Checkbox checked |
| Expanded | White + Details | Chevron click |
| Disabled | 50% opacity | Loading/Error |

#### Checkbox Column
- **Header Checkbox:** Select/deselect all visible rows
- **Row Checkbox:** Toggle individual selection
- **Indeterminate:** Header shows "−" when partial selection
- **Bulk Actions:** Appear when 1+ rows selected
  - "Retrieve Selected" button replaces "Retrieve All"
  - "Clear Selection" link

#### Row Expansion
- **Trigger:** Click row or chevron (›)
- **Chevron Animation:** Rotates 90° to (˅)
- **Expanded Content:**
  - Controller Details section
  - Info grid: MAC Address, IP Address, Firmware, Last Retrieve
  - Quick Actions: "Retrieve Now", "View History", "Edit Settings"
- **Collapse:** Click row again or chevron

#### Action Icons
| Icon | Action | Tooltip |
|------|--------|---------|
| ↓ | Retrieve | "Retrieve data from this controller" |
| ✎ | Edit | "Edit controller settings" |

#### Sorting
- **Click Column Header:** Sort by that column
- **Indicators:** ▲ ascending, ▼ descending
- **Default Sort:** Last Reading (descending)

---

### 6. Empty State

**Displayed When:** No controllers connected to account

**Content:**
- Icon: 📡 (antenna/signal)
- Title: "No Controllers Found"
- Description: "There are no controllers connected to your account. Add a controller to start monitoring your irrigation system."
- CTA Button: "+ Add Controller" (primary blue)

**Button Action:** Navigate to Controller Setup flow

---

### 7. Loading State

**Displayed When:** Initial page load, filter change, data refresh

**Implementation:**
- Skeleton loaders for all data elements
- KPI cards: Gray rectangles replacing text
- Table rows: Animated pulse effect
- Text indicator: "Loading controllers..."

**Duration:** 
- Minimum display: 300ms (prevent flash)
- Timeout: 30 seconds (then show error)

---

### 8. Error State

**Displayed When:** API failure, network error, timeout

**Error Banner:**
- Position: Top of content area (below page header)
- Background: #FEF2F2 (light red)
- Border: 1px solid #DC2626 (red)
- Icon: ⚠️ Warning
- Title: "Connection Error"
- Message: "Unable to retrieve data from controllers. Please check your network connection and try again."
- Action: "Retry" button

**Table State:** Dimmed at 50% opacity

**Auto-Retry:** 3 attempts with exponential backoff

---

### 9. Confirm Retrieve Modal

**Triggered By:**
- "Retrieve All" button
- "Retrieve Selected" button (bulk action)
- Single row "Retrieve" action

**Modal Content:**
- Title: "Confirm Retrieve"
- Body: Lists controllers to be retrieved
- Estimated time notice
- Actions: "Cancel" (secondary), "Retrieve Now" (primary)

**Animations:**
- Open: Fade in + scale from 95% (200ms ease-out)
- Close: Fade out (150ms ease-in)
- Overlay: Fade to 50% black

**Keyboard:**
- Escape: Close modal
- Tab: Cycle through focusable elements
- Enter: Activate focused button

---

### 10. Success Toast

**Triggered By:** Successful retrieve operation

**Position:** Top right, 80px from top, 24px from right

**Content:**
- Icon: ✓ (green checkmark)
- Title: "Retrieve Complete"
- Message: "Successfully retrieved data from X controllers."
- Dismiss: ✕ button

**Behavior:**
- Auto-dismiss: 5 seconds
- Hover: Pause auto-dismiss timer
- Stack: Multiple toasts stack vertically

**Animation:**
- Enter: Slide in from right (300ms ease-out)
- Exit: Fade out + slide right (200ms ease-in)

---

## User Flows

### Flow 1: Retrieve All Controllers

```
[Page Load] → [Default State]
     │
     ↓
[Click "Retrieve All"]
     │
     ↓
[Confirm Modal Opens]
     │
     ├─→ [Click "Cancel"] → [Modal Closes] → [Default State]
     │
     └─→ [Click "Retrieve Now"]
              │
              ↓
         [Loading State] (on affected rows)
              │
              ↓
         [Success Toast] → [Updated Data Display]
```

### Flow 2: Filter by Status

```
[Default State] (All Controllers active)
     │
     ↓
[Click "Alarms" pill]
     │
     ↓
[Alarms pill becomes active]
[Table filters to show only alarm controllers]
[Chart updates to show alarm frequency]
     │
     ↓
[Click "All Controllers"]
     │
     ↓
[Returns to Default State]
```

### Flow 3: Select and Retrieve Multiple

```
[Default State]
     │
     ↓
[Check row 1 checkbox]
     │
     ↓
[Row 1 highlighted, "1 Selected" shown]
     │
     ↓
[Check row 2 checkbox]
     │
     ↓
[Row 2 highlighted, "2 Selected" shown]
["Retrieve All" becomes "Retrieve Selected (2)"]
     │
     ↓
[Click "Retrieve Selected"]
     │
     ↓
[Confirm Modal with 2 controllers listed]
     │
     ↓
[Continue flow as Flow 1...]
```

### Flow 4: Expand Row for Details

```
[Default State]
     │
     ↓
[Click row or chevron]
     │
     ↓
[Chevron rotates to ˅]
[Expanded details panel slides open]
     │
     ├─→ [Click "Retrieve Now"] → [Confirm Modal]
     │
     ├─→ [Click "View History"] → [Navigate to History]
     │
     ├─→ [Click "Edit Settings"] → [Navigate to Settings]
     │
     └─→ [Click row again] → [Panel collapses] → [Default State]
```

---

## Accessibility Requirements

### Keyboard Navigation
- All interactive elements reachable via Tab
- Logical tab order: Header → KPI Cards → Chart → Filters → Table
- Skip link to main content
- Escape closes modals/dropdowns

### Screen Reader Support
- ARIA labels on all interactive elements
- Live regions for dynamic content updates
- Table markup with proper headers and scope
- Status announcements for loading/error/success

### Color & Contrast
- All text meets WCAG AA (4.5:1 for normal text)
- Status colors have text labels, not color-only
- Focus indicators visible (3:1 contrast minimum)
- Reduced motion option respected for animations

### Touch Targets
- Minimum 44x44px for all interactive elements
- Adequate spacing between adjacent targets
- Touch-friendly on tablet (1024px+ responsive)

---

## Animation Specifications

| Element | Trigger | Duration | Easing | Properties |
|---------|---------|----------|--------|------------|
| Row hover | Mouse enter | 150ms | ease-out | background-color |
| Row selection | Click | 200ms | ease | background-color, checkbox |
| Row expansion | Click | 300ms | ease-in-out | height, opacity |
| Filter pill | Click | 200ms | ease | background, color |
| Modal open | Action | 200ms | ease-out | opacity, scale |
| Modal close | Action | 150ms | ease-in | opacity |
| Toast enter | Trigger | 300ms | ease-out | translateX, opacity |
| Toast exit | Auto/click | 200ms | ease-in | translateX, opacity |
| Chart data | Hover | 150ms | ease | tooltip opacity |
| Skeleton pulse | Loop | 1.5s | ease-in-out | opacity (0.6→1→0.6) |

---

## Error Handling

| Error Type | Display | Recovery Action |
|------------|---------|-----------------|
| Network error | Error banner | Retry button |
| Timeout (30s) | Error banner | Retry button |
| Partial failure | Toast warning | List failed controllers |
| Auth expired | Redirect | Login page |
| Rate limited | Toast warning | Auto-retry after delay |

---

## Performance Considerations

- **Initial Load:** Show skeleton within 100ms
- **Data Fetch:** Target < 2s for full table
- **Filter Change:** < 500ms visual update
- **Retrieve Action:** Show progress within 1s
- **Pagination:** Virtual scrolling for 100+ rows

---

## Developer Notes

### State Management
```javascript
// Page state shape
{
  filters: {
    status: ['all'] | ['alarm', 'warning', ...],
    dateRange: { start: Date, end: Date },
    search: string
  },
  selection: Set<controllerId>,
  expandedRows: Set<controllerId>,
  loading: boolean,
  error: Error | null,
  data: {
    controllers: Controller[],
    kpiStats: KPIStats,
    chartData: ChartData[]
  }
}
```

### API Endpoints
- `GET /api/controllers` - List controllers with status
- `GET /api/controllers/stats` - KPI card data
- `GET /api/controllers/activity` - Chart time series
- `POST /api/controllers/retrieve` - Trigger retrieve
- `GET /api/controllers/{id}` - Single controller details

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-02-05 | Initial specification |

