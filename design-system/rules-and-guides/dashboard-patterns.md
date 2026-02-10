# Dashboard & Control Panel UI Patterns

> Best practices for designing monitoring, control, and data-rich dashboards. Critical reference for iCentral.

---

## Table of Contents
1. [Information Architecture](#information-architecture)
2. [Layout Patterns](#layout-patterns)
3. [Data Visualization](#data-visualization)
4. [Status & Monitoring](#status--monitoring)
5. [Control Interfaces](#control-interfaces)
6. [Navigation Patterns](#navigation-patterns)
7. [Real-Time Updates](#real-time-updates)
8. [Empty, Loading & Error States](#empty-loading--error-states)
9. [iCentral Applications](#icentral-applications)

---

## Information Architecture

### Progressive Disclosure
**Principle:** Show summary first, details on demand.

```
┌─────────────────────────────────────────────────────────┐
│  Level 1: Overview (always visible)                     │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ KPI     │ │ KPI     │ │ KPI     │ │ KPI     │       │
│  │ Card    │ │ Card    │ │ Card    │ │ Card    │       │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘       │
├─────────────────────────────────────────────────────────┤
│  Level 2: Actionable (click to expand)                  │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Summary Table / List                             │   │
│  │ ▸ Item 1  ▸ Item 2  ▸ Item 3                    │   │
│  └─────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────┤
│  Level 3: Detail (in panel/modal)                       │
│  Full configuration, history, logs                      │
└─────────────────────────────────────────────────────────┘
```

### Information Hierarchy Priority
1. **Critical alerts** → Top of page, persistent
2. **Key metrics (KPIs)** → Above the fold, scannable
3. **Status overview** → Quick health check
4. **Actionable items** → What needs attention
5. **Historical data** → Trends and patterns
6. **Configuration** → Less frequent access

---

## Layout Patterns

### Standard Dashboard Grid (12-column)

```
┌────────────────────────────────────────────────────────────────┐
│ Nav Rail │              Header Bar                              │
│   64px   │ Logo | Page Title           | Search | Notif | User │
├──────────┼──────────────────────────────────────────────────────┤
│          │                                                      │
│   Nav    │    ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│   Items  │    │ KPI      │ │ KPI      │ │ KPI      │           │
│          │    │ 3 cols   │ │ 3 cols   │ │ 3 cols   │           │
│          │    └──────────┘ └──────────┘ └──────────┘           │
│          │                                                      │
│          │    ┌────────────────────────┐ ┌──────────┐          │
│          │    │                        │ │ Widget   │          │
│          │    │   Primary Content      │ │ 4 cols   │          │
│          │    │   8 columns            │ │          │          │
│          │    │                        │ │          │          │
│          │    └────────────────────────┘ └──────────┘          │
│          │                                                      │
└──────────┴──────────────────────────────────────────────────────┘
```

### Column Allocation Patterns

| Content Type | Recommended Width | Use Case |
|--------------|-------------------|----------|
| KPI Cards | 3 cols (4 across) | Status metrics |
| Data Tables | 8-12 cols | Lists, transactions |
| Charts | 6-8 cols | Trends, analytics |
| Side Widgets | 4 cols | Quick actions, filters |
| Forms | 6-8 cols | Configuration, input |

### Spacing System

```
Base unit: 8px

Component spacing:
- Card padding: 24px (3 units)
- Between cards: 24px (3 units)
- Section gap: 32px (4 units)
- Page margin: 24-32px

Content spacing:
- Heading to content: 16px
- Between list items: 12px
- Between form fields: 24px
- Icon to label: 8-12px
```

---

## Data Visualization

### KPI Card Anatomy

```
┌──────────────────────────────────┐
│ Icon  Label              ⋮ Menu │  ← Header: 16px text, muted
├──────────────────────────────────┤
│                                  │
│         1,247                    │  ← Value: 32-48px, bold
│                                  │
│  ↑ 12% vs last week             │  ← Trend: 14px, color-coded
│                                  │
│  ▂▄▆█▆▄▂▁▂▄▆ Sparkline          │  ← Visual: optional
└──────────────────────────────────┘
```

### Trend Indicators

| Indicator | Color | Meaning |
|-----------|-------|---------|
| ↑ +N% | Green (#22C55E) | Positive change |
| ↓ -N% | Red (#EF4444) | Negative change |
| → 0% | Gray (#6B7280) | No change |
| ⚠ Alert | Amber (#F59E0B) | Needs attention |

### Chart Selection Guide

| Data Type | Recommended Chart | Avoid |
|-----------|-------------------|-------|
| Trends over time | Line, Area | Pie |
| Part of whole | Donut, Stacked bar | 3D pie |
| Comparison | Horizontal bar | Vertical if >5 items |
| Distribution | Histogram, Box plot | Pie |
| Correlation | Scatter plot | Line |
| Real-time | Gauge, Sparkline | Complex charts |

### Chart Accessibility
- Provide data tables as alternative
- Use patterns + color (not color alone)
- Label directly on chart when possible
- Ensure 3:1 contrast between segments
- Support keyboard navigation for interactive charts

---

## Status & Monitoring

### Status Indicator System

```
┌─────────────────────────────────────────────────────────────┐
│ Status Dot + Label Pattern                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ● Online      ● Warning      ● Offline      ● Unknown     │
│  #22C55E       #F59E0B        #EF4444        #6B7280       │
│  Green         Amber          Red            Gray          │
│                                                             │
│ Requirements:                                               │
│ - Dot: 8-12px diameter                                      │
│ - Always pair with text label                               │
│ - Use pulse animation for active states (optional)          │
│ - Provide tooltip with details                              │
└─────────────────────────────────────────────────────────────┘
```

### Status Card Pattern

```
┌─────────────────────────────────────────┐
│ 🌡 Temperature Sensor                   │
│                                         │
│      ┌──────────────────────┐          │
│      │    72.4°F            │          │
│      │    ████████░░ 72%    │          │
│      └──────────────────────┘          │
│                                         │
│ ● Online    Updated 2 min ago          │
│                                         │
│ [View History]  [Configure]            │
└─────────────────────────────────────────┘
```

### Alert Hierarchy

| Level | Visual Treatment | Behavior |
|-------|------------------|----------|
| **Critical** | Red banner, top of page | Persistent, requires action |
| **Warning** | Amber inline alert | Dismissible after acknowledged |
| **Info** | Blue subtle alert | Auto-dismiss after 5s |
| **Success** | Green toast | Auto-dismiss after 3s |

### Alert Component Anatomy

```
┌──────────────────────────────────────────────────────────────┐
│ ⚠  Critical: Flow rate exceeds threshold                  ✕ │
│    Pump Station 3 reporting 150% capacity. Immediate        │
│    action required.                                          │
│                                                              │
│    [View Details]  [Acknowledge]  [Dismiss]                 │
└──────────────────────────────────────────────────────────────┘

Anatomy:
- Icon: Type indicator (⚠ ⓘ ✓ ✕)
- Title: Bold, concise
- Description: What + Where + Severity
- Actions: Primary right-aligned
- Dismiss: Top right (if dismissible)
```

---

## Control Interfaces

### Control Panel Patterns

#### Toggle Controls
```
┌─────────────────────────────────────────┐
│ Irrigation Zone 3                       │
│                                         │
│  Status: ● Active                       │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │   [OFF]     ███ ON ███         │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Duration: [▼ 30 min]                   │
│  Schedule: [Configure →]                │
│                                         │
└─────────────────────────────────────────┘
```

**Toggle Best Practices:**
- Show current state clearly (color + position + label)
- Provide feedback on state change (<300ms visual)
- Confirm destructive actions
- Show loading state during async operations

#### Slider Controls
```
Flow Rate Control
├────────────●────────────┤
0%          50%         100%

Requirements:
- Minimum touch target: 44px
- Show current value prominently
- Provide step increments
- Support keyboard: arrows, home, end
- Consider input field for precise values
```

#### Input with Units
```
┌──────────────────────────────────────┐
│ Set Temperature                      │
│                                      │
│  ┌────────────────────┬─────────┐   │
│  │         72         │   °F ▾  │   │
│  └────────────────────┴─────────┘   │
│                                      │
│  Range: 55°F - 85°F                  │
└──────────────────────────────────────┘

Requirements:
- Unit selector integrated
- Show valid range
- Validate on blur
- Increment/decrement buttons (optional)
```

### Action Button Hierarchy

| Priority | Style | Use Case |
|----------|-------|----------|
| Primary | Filled, brand color | Main action per section |
| Secondary | Outlined | Alternative actions |
| Tertiary | Text only | Cancel, minor actions |
| Destructive | Red filled/outlined | Delete, stop, emergency |

### Confirmation Patterns

**For reversible actions:**
```
Toast: "Zone 3 activated" [Undo]
```

**For irreversible actions:**
```
┌─────────────────────────────────────────┐
│ Stop All Pumps?                         │
│                                         │
│ This will immediately stop all 5 pumps  │
│ in the system. This action cannot be    │
│ undone remotely.                         │
│                                         │
│            [Cancel]  [Stop All Pumps]   │
└─────────────────────────────────────────┘
```

---

## Navigation Patterns

### Rail Navigation (iCentral Pattern)

```
┌────────┐
│  Logo  │  ← 64×64px
├────────┤
│        │
│  🏠    │  ← Active: filled + indicator
│  Home  │
│        │
│  📊    │  ← Default: outlined
│ Flows  │
│        │
│  💧    │
│Retrieve│  ← Current section
│        │
│  ⚙️    │
│Settings│
│        │
├────────┤
│  👤    │  ← User menu at bottom
│ Admin  │
└────────┘

Specifications:
- Width: 64-80px collapsed, 240px expanded
- Icon: 24px, centered
- Label: 12px, below icon
- Active indicator: 3px left border or filled bg
- Hover: Subtle background change
```

### Breadcrumb Navigation
```
Dashboard  /  Flows  /  Retrieve Flow  /  Zone 3

Requirements:
- Clickable except current page
- Truncate middle items on overflow
- Show full path in tooltip
- Max 4-5 levels visible
```

### Tab Navigation (within page)
```
┌─────────┬─────────┬─────────┬─────────┐
│ Overview│ History │ Config  │  Logs   │
└─────────┴─────────┴─────────┴─────────┘
    ▔▔▔▔▔

Requirements:
- Active: Bottom border (2-3px) + bold text
- Support keyboard navigation (arrows)
- Lazy load tab content
- Preserve state when switching
```

---

## Real-Time Updates

### Live Data Patterns

#### Polling vs WebSocket
| Method | Use When | Frequency |
|--------|----------|-----------|
| Polling | Non-critical data | 30-60s |
| WebSocket | Status, alerts | Real-time |
| SSE | Logs, events | Real-time |

#### Update Animation
```
Value change animation:
1. Fade out old value (100ms)
2. Update value
3. Fade in new value (100ms)
4. Brief highlight pulse (optional, 200ms)

Total: <400ms (Doherty threshold)
```

#### Last Updated Indicator
```
┌──────────────────────────────────┐
│ Pump Status                      │
│ ● Online                         │
│                                  │
│ ○ Live    Updated just now       │
│   ↻       or "Updated 2 min ago" │
└──────────────────────────────────┘

Patterns:
- "just now" - <1 min
- "X min ago" - 1-59 min  
- "X hr ago" - 1-23 hr
- "Yesterday" - 24-48 hr
- "Jan 15" - >48 hr
```

### Connection Status
```
┌────────────────────────────────────────────────┐
│ ⚠ Connection lost. Reconnecting...            │
│   Last data: 2 minutes ago                     │
│   [Reconnect Now]                              │
└────────────────────────────────────────────────┘
```

---

## Empty, Loading & Error States

### Loading States

#### Skeleton Screens (Preferred)
```
┌──────────────────────────────────┐
│ ████████░░░░░░  ░░░░             │  ← Header skeleton
├──────────────────────────────────┤
│ ┌──────────┐ ┌──────────┐       │
│ │ ░░░░░░░░ │ │ ░░░░░░░░ │       │  ← Card skeletons
│ │ ░░░░░    │ │ ░░░░░    │       │
│ └──────────┘ └──────────┘       │
│                                  │
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │  ← Table skeleton
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
└──────────────────────────────────┘

Use skeleton when:
- Initial page load
- Tab content loading
- Data refresh (keep old data visible + skeleton overlay)
```

#### Spinner Usage
```
Use spinner when:
- Button action processing
- Small widget loading
- Short operations (<2s expected)

Never use spinner when:
- Full page load (use skeleton)
- Operations >5s (add progress indicator)
```

### Empty States

```
┌──────────────────────────────────────────────────┐
│                                                  │
│              ┌────────────────┐                  │
│              │                │                  │
│              │    💧 📭       │                  │
│              │                │                  │
│              └────────────────┘                  │
│                                                  │
│         No Retrieve Events Yet                   │
│                                                  │
│    Start by creating your first retrieve zone    │
│    or configuring automatic retrieval.           │
│                                                  │
│            [+ Create Retrieve Zone]              │
│                                                  │
└──────────────────────────────────────────────────┘

Components:
1. Illustration (optional, simple)
2. Title: What's empty
3. Description: Why + what to do
4. CTA: Primary action to resolve
```

### Error States

#### Inline Error
```
┌──────────────────────────────────────────────────┐
│ ⚠ Failed to load pump status                    │
│                                                  │
│   We couldn't connect to Pump Station 3.        │
│   Check network connection or try again.         │
│                                                  │
│   [Retry]  [View Details]                        │
└──────────────────────────────────────────────────┘
```

#### Full Page Error (500, etc.)
```
┌──────────────────────────────────────────────────┐
│                                                  │
│              ┌────────────────┐                  │
│              │                │                  │
│              │    ⚠️ 500      │                  │
│              │                │                  │
│              └────────────────┘                  │
│                                                  │
│         Something Went Wrong                     │
│                                                  │
│    We're having trouble loading this page.       │
│    Our team has been notified.                   │
│                                                  │
│       [Try Again]  [Go to Dashboard]             │
│                                                  │
│    Error ID: ERR-2024-0115-001                   │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

## iCentral Applications

### Retrieve Flow Specific Patterns

Based on iCentral control dashboard requirements:

#### Retrieve Flow Dashboard Layout
```
┌────────────────────────────────────────────────────────────────┐
│ Nav │ Retrieve Flow                    🔔 2  👤 Admin          │
├─────┼──────────────────────────────────────────────────────────┤
│     │                                                          │
│ 💧  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐        │
│     │  │ Active  │ │ Total   │ │ Volume  │ │ Next    │        │
│ Ret │  │ Zones   │ │ Capacity│ │ Today   │ │ Schedule│        │
│     │  │   3     │ │  85%    │ │  1.2M   │ │  2:30pm │        │
│     │  └─────────┘ └─────────┘ └─────────┘ └─────────┘        │
│     │                                                          │
│     │  ┌──────────────────────────────────────────────────┐   │
│     │  │ Zone Status                              [+ Add] │   │
│     │  ├──────────────────────────────────────────────────┤   │
│     │  │ ● Zone 1 - North Field    Active    85%   [⚙]  │   │
│     │  │ ● Zone 2 - South Basin    Idle      0%    [⚙]  │   │
│     │  │ ● Zone 3 - East Reservoir Active    62%   [⚙]  │   │
│     │  │ ○ Zone 4 - West Canal     Offline   -     [⚙]  │   │
│     │  └──────────────────────────────────────────────────┘   │
│     │                                                          │
│     │  ┌──────────────────────┐ ┌─────────────────────────┐   │
│     │  │ Flow Rate Over Time  │ │ Quick Actions           │   │
│     │  │                      │ │                         │   │
│     │  │   ╭──╮    ╭──╮      │ │ [▶ Start All]          │   │
│     │  │ ──╯  ╰────╯  ╰──    │ │ [⏹ Stop All]           │   │
│     │  │                      │ │ [📋 View Schedule]     │   │
│     │  └──────────────────────┘ └─────────────────────────┘   │
│     │                                                          │
└─────┴──────────────────────────────────────────────────────────┘
```

#### Key Components for Retrieve Flow

| Component | Purpose | Priority |
|-----------|---------|----------|
| KPI Cards | Quick status overview | Critical |
| Zone List | Status and control | Critical |
| Flow Chart | Historical trends | High |
| Quick Actions | Emergency controls | High |
| Schedule Widget | Upcoming events | Medium |
| Alert Banner | System warnings | Critical |

### Design Checklist for iCentral Dashboards

#### Information Architecture
- [ ] Critical alerts visible without scrolling
- [ ] KPIs show current state at a glance
- [ ] Actions grouped by frequency of use
- [ ] Progressive disclosure for complex data

#### Visual Hierarchy
- [ ] Clear primary/secondary/tertiary typography
- [ ] Status colors consistent system-wide
- [ ] White space creates scannable sections
- [ ] Icons support (not replace) text labels

#### Interaction Design
- [ ] Primary action obvious per section
- [ ] Destructive actions require confirmation
- [ ] Feedback within 100ms of interaction
- [ ] Undo available for reversible actions

#### Accessibility
- [ ] All controls keyboard accessible
- [ ] Focus states visible (2px+ outline)
- [ ] Status not conveyed by color alone
- [ ] Screen reader announcements for updates

#### Responsive Behavior
- [ ] KPIs stack gracefully on tablet
- [ ] Data tables have horizontal scroll
- [ ] Touch targets 44px minimum
- [ ] Critical actions visible on mobile

---

## References

- Material Design 3: Dashboard patterns
- Nielsen Norman: Dashboard Usability
- Baymard Institute: Data Visualization
- WCAG 2.1: Status Messages (4.1.3)
- Mobbin: Attio, Plane, Shopify dashboards
