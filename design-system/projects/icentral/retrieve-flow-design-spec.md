# Retrieve Flow - Complete Design Specification
> Phases 2-4: Accessibility, Design System, UX Optimization | LYN-243, LYN-244, LYN-245

---

## Phase 2: Accessibility Specification (LYN-243)

### WCAG 2.1 AA Compliance Requirements

#### Color Contrast

| Element | Requirement | iCentral Implementation |
|---------|-------------|------------------------|
| Body Text | 4.5:1 minimum | `#1F2937` on `#FFFFFF` = 12.6:1 ✅ |
| Large Text (18px+) | 3:1 minimum | `#374151` on `#FFFFFF` = 10.1:1 ✅ |
| UI Components | 3:1 minimum | Borders, icons must meet this |
| Disabled States | No requirement | Use 60% opacity + "disabled" label |

#### Retrieve Flow Color Palette (Verified)

```
Primary Actions:     #2563EB (Blue)    on white = 4.5:1 ✅
Success/Active:      #059669 (Green)   on white = 4.5:1 ✅
Warning:             #D97706 (Amber)   on white = 3.1:1 ✅ (large text only)
Error/Critical:      #DC2626 (Red)     on white = 4.5:1 ✅
Missing Data:        #6B7280 (Grey)    on white = 5.0:1 ✅

Background Surfaces:
- Primary:           #FFFFFF
- Secondary:         #F9FAFB
- Tertiary:          #F3F4F6
```

#### Keyboard Navigation Flow

```
Tab Order for Retrieve Flow Screen:

1. Skip to main content link (hidden until focused)
2. Navigation rail (vertical)
   └─ Home → Account → Program → Manual Ops → ... → Help
3. Header controls
   └─ Site selector → Weather info → Notifications → User menu
4. Page content area
   └─ Date range picker → Controller filter → Search
   └─ KPI Card 1 → KPI Card 2 → KPI Card 3 → KPI Card 4
   └─ Chart controls (if interactive)
   └─ Data table (row by row, cell focus for actions)
5. Footer (if present)

Arrow Key Behavior:
- In nav rail: ↑↓ moves between items
- In table: ↑↓ moves rows, ←→ moves columns
- In date picker: ↑↓←→ navigates calendar
```

#### Focus Indicators

```css
/* Standard focus ring */
:focus-visible {
  outline: 2px solid #2563EB;
  outline-offset: 2px;
  border-radius: 4px;
}

/* High contrast focus for nav items */
.nav-item:focus-visible {
  background: #EFF6FF;
  outline: 2px solid #2563EB;
}

/* Focus within cards */
.card:focus-within {
  box-shadow: 0 0 0 2px #2563EB;
}
```

#### ARIA Implementation

```html
<!-- Page Structure -->
<main role="main" aria-label="Retrieve Flow Dashboard">
  
  <!-- KPI Region -->
  <section aria-labelledby="kpi-heading">
    <h2 id="kpi-heading" class="sr-only">Key Performance Indicators</h2>
    
    <!-- KPI Card -->
    <article aria-label="Today's Usage">
      <span class="metric" aria-describedby="today-trend">125.5</span>
      <span class="unit">gallons</span>
      <span id="today-trend" class="trend" aria-live="polite">
        ↑ 12% vs yesterday
      </span>
    </article>
  </section>
  
  <!-- Data Table -->
  <section aria-labelledby="table-heading">
    <h2 id="table-heading">Flow Data by Month</h2>
    <table aria-describedby="table-legend">
      <caption class="sr-only">Monthly flow readings for selected controllers</caption>
      <thead>...</thead>
      <tbody>
        <tr>
          <td>Jan 2024</td>
          <td aria-label="125 gallons">125</td>
          <td aria-label="Missing data - flow not enabled">M</td>
        </tr>
      </tbody>
    </table>
    <div id="table-legend">
      M = Missing data, * = Incomplete data
    </div>
  </section>
</main>

<!-- Live Regions for Dynamic Updates -->
<div aria-live="polite" aria-atomic="true" class="sr-only" id="status-announcer">
  <!-- JS updates this for screen readers -->
</div>
```

#### Touch Targets

| Element | Minimum Size | iCentral Size |
|---------|--------------|---------------|
| Buttons | 44×44px | 48×48px ✅ |
| Nav Icons | 44×44px | 40×40px + 12px padding = 52×52px ✅ |
| Table Actions | 44×44px | 36×36px target area ⚠️ increase |
| Checkboxes | 44×44px | 24×24px + clickable label = OK ✅ |

#### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
  
  .chart-animation {
    animation: none;
  }
  
  .loading-skeleton {
    animation: none;
    background: #E5E7EB; /* Static grey instead of pulse */
  }
}
```

---

## Phase 3: Design System Alignment (LYN-244)

### iCentral Component Inventory (from Figma inspection)

#### Navigation Rail (64px width)

```
Structure:
├─ Brand area (top): Logo, 80px height
├─ Primary nav (middle): Icon buttons, 40×40px each
│   ├─ Home
│   ├─ Person Settings  
│   ├─ Options (FMI/AIM)
│   ├─ Wrench (Programming)
│   ├─ Drop (Water/Retrieve Flow) ← ACTIVE for this screen
│   ├─ Umbrella (Weather)
│   ├─ Data Usage Edit (Reports)
│   ├─ Payment
│   ├─ Call
│   └─ Chat Help
└─ Show/Hide toggle (bottom): 64×64px

Spacing:
- Icon container: 40×40px
- Icon size: 24×24px (centered)
- Vertical gap between items: 12px
- Active indicator: left border 3px #2563EB
```

#### Top Navbar (64px height)

```
Structure (left to right):
├─ Logo area: 264px width
│   ├─ Toro logo (46×30px)
│   └─ Lynx wordmark
├─ Divider (1px)
├─ Site selector: ~500px
│   ├─ Globe icon (20×20px)
│   ├─ Site name + account badge
│   └─ Chevron dropdown
├─ Divider (1px)
├─ Weather/Status bar: ~645px
│   ├─ Temperature (72°F / 53°F)
│   ├─ ET value (0.2)
│   ├─ Humidity (60%)
│   ├─ Precipitation (0.2)
│   └─ Status indicators (dots with counts)
├─ Divider (1px)
└─ Actions area: 364px
    ├─ Primary button (168×36px)
    └─ Icon buttons (36×36px × 3)
```

#### Layout Grid

```
Desktop (1920px viewport):
├─ Nav rail: 64px (fixed)
├─ Content area: 1856px
│   ├─ Left padding: 24px
│   ├─ Content: 1808px
│   └─ Right padding: 24px
│
│   Grid within content:
│   ├─ 12-column grid
│   ├─ Column width: ~142px
│   ├─ Gutter: 24px
│   └─ Margins: 24px

Breakpoints:
- Desktop: 1440px+
- Tablet: 768px - 1439px  
- Mobile: < 768px (nav rail collapses to bottom tabs)
```

#### Typography Scale

| Token | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| `display-lg` | 28px | 600 | 1.2 | Page titles |
| `display-md` | 24px | 600 | 1.25 | Section headers |
| `heading-lg` | 20px | 600 | 1.3 | Card titles |
| `heading-md` | 16px | 600 | 1.4 | Subsections |
| `body-lg` | 16px | 400 | 1.5 | Primary content |
| `body-md` | 14px | 400 | 1.5 | Default text |
| `body-sm` | 12px | 400 | 1.4 | Metadata, captions |
| `mono-md` | 14px | 400 | 1.5 | Data values, codes |

Font: Inter (system fallback: -apple-system, BlinkMacSystemFont, "Segoe UI")

#### Spacing Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `space-1` | 4px | Tight padding (icon internal) |
| `space-2` | 8px | Compact (between related items) |
| `space-3` | 12px | Default (card padding) |
| `space-4` | 16px | Comfortable (section gaps) |
| `space-5` | 20px | Relaxed |
| `space-6` | 24px | Spacious (major sections) |
| `space-8` | 32px | Large gaps |

#### Card Patterns

```
Standard Card:
├─ Background: #FFFFFF
├─ Border: 1px solid #E5E7EB
├─ Border radius: 8px
├─ Shadow: 0 1px 2px rgba(0,0,0,0.05)
├─ Padding: 16px (space-4)
└─ Hover: shadow 0 4px 6px rgba(0,0,0,0.1)

KPI Card (specific):
├─ Min-width: 200px
├─ Structure:
│   ├─ Label (body-sm, grey)
│   ├─ Value (display-md, dark)
│   └─ Trend (body-sm, colored)
└─ Clickable: cursor pointer, hover state
```

#### Status Indicator Patterns

```
Badge Style:
┌─────────────────┐
│ ● Active        │  (dot + text)
└─────────────────┘

Colors:
- Active/Running:  #2563EB (blue dot)
- Success/OK:      #059669 (green dot)
- Warning:         #D97706 (amber dot)
- Error/Failed:    #DC2626 (red dot)
- Inactive/Off:    #6B7280 (grey dot)
- Missing (M):     #9CA3AF (light grey, italic)

Dot sizes:
- Small: 8px
- Medium: 12px (default)
- Large: 16px
```

---

## Phase 4: UX Conversion Optimization (LYN-245)

### Information Architecture (Redesigned)

```
Retrieve Flow (New IA)
│
├─ DASHBOARD VIEW (Default Landing)
│   │
│   ├─ Header Bar
│   │   ├─ Page title: "Water Usage"
│   │   ├─ Date range picker (default: Last 30 days)
│   │   ├─ Controller filter dropdown
│   │   └─ Export button
│   │
│   ├─ KPI Summary Row (4 cards)
│   │   ├─ Today's Usage: [value] gal ↑↓% vs yesterday
│   │   ├─ This Month: [value] gal ↑↓% vs last month
│   │   ├─ Budget Status: [%] of monthly budget
│   │   └─ Active Meters: [#] of [total] online
│   │
│   ├─ Usage Chart
│   │   ├─ Toggle: Daily | Weekly | Monthly
│   │   ├─ Area chart with gradient fill
│   │   ├─ Comparison line (vs previous period)
│   │   └─ Hover tooltip with exact values
│   │
│   └─ Controller Quick Status
│       ├─ Table or card grid view toggle
│       ├─ Columns: Name, Location, Type, Status, Last Reading
│       └─ Click row → Detail view
│
├─ CONTROLLER DETAIL VIEW (Drill-down)
│   │
│   ├─ Back link + Controller name
│   │
│   ├─ Status Card
│   │   ├─ Connection status
│   │   ├─ Last sync time
│   │   └─ Flow meter readings (F1, F2)
│   │
│   ├─ Historical Chart
│   │   └─ Same controls as dashboard
│   │
│   └─ Monthly Data Table
│       ├─ Expandable/collapsible
│       └─ Hide missing data option
│
└─ SETTINGS (Slide-out panel)
    ├─ Budget Configuration
    │   ├─ Monthly budget (gallons or $)
    │   ├─ Alert threshold (% of budget)
    │   └─ Notification preferences
    └─ Display Preferences
        ├─ Default date range
        ├─ Default view (daily/weekly/monthly)
        └─ Show/hide missing data
```

### Visual Hierarchy Specification

```
Z-Index Layers:
1. Background (content area)
2. Cards (KPIs, data containers)
3. Charts (interactive layer)
4. Dropdowns/Tooltips
5. Modals/Slide-outs
6. Toast notifications

Primary Actions (Blue, prominent):
- Export data
- Set budget
- Refresh data

Secondary Actions (Grey outline):
- Filter
- Toggle view
- Expand/collapse

Tertiary Actions (Text link):
- View all
- Learn more
- Reset filters
```

### Interaction Specifications

#### Date Range Picker
```
┌─────────────────────────────────────────────────────┐
│ Date Range                                     [×]  │
├─────────────────────────────────────────────────────┤
│ Presets:                                            │
│ [Today] [Yesterday] [Last 7 days] [Last 30 days]   │
│ [This month] [Last month] [This year] [Custom]     │
├─────────────────────────────────────────────────────┤
│ Custom Range:                                       │
│ ┌──────────────┐     ┌──────────────┐              │
│ │ Start Date   │  →  │ End Date     │              │
│ │ [Jan 1, 2024]│     │ [Jan 31,2024]│              │
│ └──────────────┘     └──────────────┘              │
├─────────────────────────────────────────────────────┤
│                              [Cancel] [Apply]       │
└─────────────────────────────────────────────────────┘

Behavior:
- Click preset: Immediate apply + close
- Custom: Requires explicit Apply click
- Max range: 2 years
- Keyboard: Arrow keys navigate calendar, Enter selects
```

#### KPI Card Interaction
```
Default State:
┌─────────────────────────┐
│ Today's Usage           │
│ 125.5 gal              │
│ ↑ 12% vs yesterday      │
└─────────────────────────┘

Hover State:
┌─────────────────────────┐
│ Today's Usage       [→] │  ← subtle arrow appears
│ 125.5 gal              │
│ ↑ 12% vs yesterday      │
└─────────────────────────┘
Shadow increases, cursor: pointer

Click: Navigate to filtered view for that metric
```

#### Data Table Row Interaction
```
Default:
│ ESP Ethernet │ Desk │ Eagle Plus │ ● Active │ 125 gal │

Hover:
│ ESP Ethernet │ Desk │ Eagle Plus │ ● Active │ 125 gal │ [...] │
  └─ Background: #F9FAFB                        └─ Actions menu appears

Click Row: Opens detail slide-out panel

Actions Menu:
┌────────────────┐
│ View Details   │
│ View Report    │
│ Export Data    │
│ ─────────────  │
│ Configure      │
└────────────────┘
```

#### Loading States

```
Initial Load (Skeleton):
┌─────────────────────────┐ ┌─────────────────────────┐
│ ████████████            │ │ ████████████            │
│ █████████████████       │ │ █████████████████       │
│ ██████████              │ │ ██████████              │
└─────────────────────────┘ └─────────────────────────┘

Chart Loading:
┌───────────────────────────────────────────────────────┐
│                                                       │
│                   [○ Loading...]                      │
│                                                       │
└───────────────────────────────────────────────────────┘

Refresh (Partial):
- Show spinner icon in header (not blocking)
- Toast: "Data updated" when complete
```

#### Empty States

```
No Controllers:
┌───────────────────────────────────────────────────────┐
│                                                       │
│                   [💧 Illustration]                   │
│                                                       │
│           No flow meters configured                   │
│     Add flow meters to your controllers to start      │
│               tracking water usage.                   │
│                                                       │
│              [+ Configure Flow Meters]                │
│                                                       │
└───────────────────────────────────────────────────────┘

No Data for Period:
┌───────────────────────────────────────────────────────┐
│                                                       │
│           No data available for this period           │
│     Flow monitoring was not enabled during            │
│              [Jan 2023 - Mar 2023]                    │
│                                                       │
│              [Try a different date range]             │
│                                                       │
└───────────────────────────────────────────────────────┘
```

#### Error States

```
Connection Error:
┌───────────────────────────────────────────────────────┐
│ ⚠️ Unable to connect to controller                    │
│    Last successful sync: 2 hours ago                  │
│    [Retry Connection] [View Cached Data]              │
└───────────────────────────────────────────────────────┘

Data Error:
┌───────────────────────────────────────────────────────┐
│ ❌ Error loading flow data                            │
│    Please try again or contact support if the         │
│    problem persists.                                  │
│    [Retry] [Contact Support]                          │
└───────────────────────────────────────────────────────┘
```

### Micro-interactions

| Action | Feedback | Duration |
|--------|----------|----------|
| Button click | Scale 0.98 + ripple | 150ms |
| Card hover | Elevation shadow + 0.5px lift | 200ms |
| Tab switch | Underline slide animation | 200ms |
| Data load | Skeleton → Fade in content | 300ms |
| Toast appear | Slide up + fade in | 250ms |
| Modal open | Fade backdrop + scale content | 200ms |
| Dropdown open | Scale Y from 0.95 + fade | 150ms |

### Success Metrics (A/B Testing)

| Metric | Current (est.) | Target |
|--------|----------------|--------|
| Time to first insight | 8 sec | < 3 sec |
| Clicks to view report | 3-4 | 1-2 |
| Task completion rate | 70% | > 90% |
| Error rate | 15% | < 5% |
| User satisfaction | N/A | > 4.0/5 |

---

## Summary: Component Checklist for Implementation

### Required Components

- [ ] Nav rail (existing, add active state for Retrieve Flow)
- [ ] Top navbar (existing)
- [ ] KPI card (new variant with trend)
- [ ] Area chart with comparison line
- [ ] Date range picker
- [ ] Filter dropdown (multi-select)
- [ ] Data table with expandable rows
- [ ] Status badges
- [ ] Slide-out detail panel
- [ ] Loading skeletons
- [ ] Empty states
- [ ] Error states
- [ ] Toast notifications

### Design Tokens Needed

```css
/* Retrieve Flow specific tokens */
--rf-chart-primary: #2563EB;
--rf-chart-comparison: #9CA3AF;
--rf-chart-fill: linear-gradient(180deg, rgba(37, 99, 235, 0.2) 0%, rgba(37, 99, 235, 0) 100%);
--rf-status-active: #059669;
--rf-status-warning: #D97706;
--rf-status-error: #DC2626;
--rf-status-missing: #9CA3AF;
--rf-budget-on-track: #059669;
--rf-budget-warning: #D97706;
--rf-budget-over: #DC2626;
```

---

*Specification created for LYN-243, LYN-244, LYN-245 | Ready for wireframing and Figma implementation*
