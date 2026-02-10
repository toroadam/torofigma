# Retrieve Flow - Legacy System Analysis
> LYN-247: Phase 1 Analysis | Source: 6 Figma screenshots + User Story requirements

## Executive Summary

The Retrieve Flow feature is a **water usage monitoring and reporting system** within iCentral that allows users to:
1. View flow meter status for irrigation controllers
2. Generate historical flow reports (monthly granularity)
3. Track water consumption and compare against targets

The current implementation is functional but has significant UX issues that need addressing in the redesign.

---

## Current System Architecture

### Access Path
```
iCentral → Manual Ops → Retrieve Flow
```

### URL Structure
- List View: `/manual-ops/retrieve-flow`
- Reports: `/iCentral/ReportsFlow.aspx?C1=...&C2=...&SM=9&SY=2004&EM=12&EY=2025&disp=Controller`

---

## Screen 1: Controller List View

### Layout
```
┌─────────────────────────────────────────────────────────────────────────┐
│ CENTRAL (Logo)                                                          │
├─────────────────────────────────────────────────────────────────────────┤
│ [Home] [Account] [Program] [Manual Ops▼] [Shutdown] [Weather] [Reports] │
│ [Payments] [Contact] [Help]                                             │
├─────────────────────────────────────────────────────────────────────────┤
│ Manual Ops > Retrieve Flow                                              │
├─────────────────────────────────────────────────────────────────────────┤
│ Account: [MaintTesting ▼]        Filter: [___________]                  │
│                                  □ Hide Controllers Without Flow Meters │
├─────────────────────────────────────────────────────────────────────────┤
│                                               Flow Meter: ○ F1  ○ F2    │
├─────────────────────────────────────────────────────────────────────────┤
│ □ │ # │ Name              │ Location │ Type       │ Flow Meter Statuses │
├───┼───┼───────────────────┼──────────┼────────────┼─────────────────────┤
│ □ │ 1 │ ESP Ethernet      │ Desk     │ Eagle Plus │ ▼ (expandable)      │
│   │   │                   │          │            │ Value 1: Sep 21...  │
│   │   │                   │          │            │ Value 2: Jan 10...  │
│   │   │                   │          │            │ Diff: 844 days...   │
├───┼───┼───────────────────┼──────────┼────────────┼─────────────────────┤
│ □ │ 2 │ Eagle-CAT4-2770.. │ Desk     │ Eagle      │ No Flow Meters      │
├───┼───┼───────────────────┼──────────┼────────────┼─────────────────────┤
│ □ │ 3 │ ESP-GAF1-1703..   │ N/A      │ Eagle Plus │ No Flow Meters      │
├───┼───┼───────────────────┼──────────┼────────────┼─────────────────────┤
│ □ │ 4 │ Eagle-GAF1-4030.. │ Desk     │ Eagle      │ No Flow Meters      │
└─────────────────────────────────────────────────────────────────────────┘
```

### UI Elements Inventory

| Element | Type | Function |
|---------|------|----------|
| Account Dropdown | Select | Filter controllers by account |
| Filter Input | Text field | Search/filter controllers |
| Hide Controllers Checkbox | Checkbox | Toggle to hide controllers without flow meters |
| Flow Meter Radio (F1/F2) | Radio group | Select which flow meter to display |
| Row Checkbox | Checkbox | Select controller for bulk actions |
| Row Expander | Accordion | Expand to show flow meter values |
| Controller Name | Link | Navigate to controller details or report |

### Data Displayed

**Controller Table Columns:**
1. Selection checkbox
2. Row number (#)
3. Controller Name
4. Location
5. Controller Type (Eagle, Eagle Plus)
6. Flow Meter Statuses (expandable)

**Expanded Flow Meter Data:**
- Value 1: Reading + Timestamp
- Value 2: Reading + Timestamp  
- Diff: Time difference + Volume calculation (gallons)

---

## Screen 2: Flow Reports View

### Layout
```
┌─────────────────────────────────────────────────────────────────────────┐
│ URL: /iCentral/ReportsFlow.aspx?C1=...&SM=9&SY=2004&EM=12&EY=2025      │
├─────────────────────────────────────────────────────────────────────────┤
│           │ [Col 1]  │ [Col 2]  │ [Col 3]  │ [Col 4]  │               │
├───────────┼──────────┼──────────┼──────────┼──────────┤               │
│ Mar. 2022 │    M     │    M     │    M     │    M     │               │
│ Apr. 2022 │    M     │    M     │    M     │    M     │               │
│ ...       │   ...    │   ...    │   ...    │   ...    │               │
│ Mar. 2023 │    0     │  0.000   │ 0.000000 │          │               │
│ Apr. 2023 │    2*    │  0.003*  │ 0.000006*│          │               │
│ May. 2023 │    1     │  0.001   │ 0.000003 │          │               │
│ Jun. 2023 │    0     │  0.000   │ 0.000000 │          │               │
│ Jul. 2023 │    0     │  0.000   │ 0.000000 │          │               │
│ Aug. 2023 │    0     │  0.000   │ 0.000000 │          │               │
│ Sep. 2023 │    M     │    M     │    M     │          │               │
│ ...       │   ...    │   ...    │   ...    │          │               │
├───────────┼──────────┼──────────┼──────────┼──────────┤               │
│ TOTAL:    │    3*    │  0.004*  │ 0.000009*│          │               │
├───────────────────────────────────────────────────────────────────────┤
│ M  = Missing data (flow was not enabled during this time period)      │
│ *  = Incomplete data                                                  │
├───────────────────────────────────────────────────────────────────────┤
│ 2. Eagle-CAT4-2770-MK64 - Desk                                        │
└─────────────────────────────────────────────────────────────────────────┘
```

### Data Characteristics

**Time Range:**
- Supports up to 2 years of historical data
- Monthly granularity
- Data shown from earliest available to current month

**Value Types:**
- Numeric values (0, 1, 2, etc.) - Count/readings
- Decimal values (0.000, 0.003, etc.) - Volume measurements
- Cumulative calculations

**Data States:**
| State | Display | Meaning |
|-------|---------|---------|
| Normal | `0.003` | Valid data for complete period |
| Missing | `M` | Flow not enabled during period |
| Incomplete | `*` | Partial data (e.g., `0.003*`) |

---

## User Requirements (From Story)

### Primary Requirement
> "As a iCentral user, I would like a simple design to retrieve flow data and display the information as a report."

### Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Display historical flow data at monthly scale | Must Have |
| FR-2 | Show current month cumulative values (up to yesterday) | Must Have |
| FR-3 | Compare flow difference from yesterday and today | Should Have |
| FR-4 | Track water usage against budget bill (gpm or $) | Should Have |
| FR-5 | Support user-inputted upper limits | Could Have |
| FR-6 | Integrate government water data by zip code | Could Have |

### Acceptance Criteria
1. ✅ Retrieve flow data and display as water usage report
2. ✅ Compare flow difference from yesterday vs today
3. ⚠️ Add budget tracking (gpm or dollars)
4. ⚠️ User-inputted limits OR government data integration

---

## UX Issues Identified

### Critical Issues 🔴

| Issue | Impact | Recommendation |
|-------|--------|----------------|
| Dense monthly table | Hard to scan large date ranges | Add data visualization (charts) |
| "M" values dominate | Visual noise, obscures real data | Hide/collapse missing periods |
| No date range picker | Can't easily filter time periods | Add date range selector |
| No visual trends | Can't see patterns at a glance | Add sparklines or charts |

### Major Issues 🟠

| Issue | Impact | Recommendation |
|-------|--------|----------------|
| Raw numbers only | No context for what values mean | Add units, labels, comparisons |
| No budget tracking | Can't meet requirement FR-4 | Add budget vs actual display |
| Separate list/report views | Disjointed navigation | Combine into unified view |
| No export capability | Can't share/analyze externally | Add CSV/PDF export |

### Minor Issues 🟡

| Issue | Impact | Recommendation |
|-------|--------|----------------|
| Asterisk footnotes | Requires reading legend | Use inline tooltips |
| Controller name truncation | Can't identify controllers | Show full names or tooltips |
| No search within reports | Hard to find specific data | Add search/filter |

---

## Data Requirements

### Input Data (from API/Backend)

```typescript
interface FlowController {
  id: string;
  name: string;
  location: string;
  type: 'Eagle' | 'Eagle Plus';
  flowMeters: FlowMeter[];
}

interface FlowMeter {
  id: string;
  label: string; // "F1", "F2"
  currentValue: number;
  lastReadingTimestamp: Date;
  previousValue: number;
  previousReadingTimestamp: Date;
}

interface FlowReport {
  controllerId: string;
  controllerName: string;
  location: string;
  monthlyData: MonthlyFlowData[];
  total: FlowTotal;
}

interface MonthlyFlowData {
  month: string; // "Jan. 2024"
  values: FlowValue[];
}

interface FlowValue {
  value: number | null;
  status: 'normal' | 'missing' | 'incomplete';
  unit: string; // "gal", "count"
}

interface FlowTotal {
  values: FlowValue[];
  isIncomplete: boolean;
}
```

### Display Calculations

| Metric | Formula | Display |
|--------|---------|---------|
| Daily Diff | `today - yesterday` | "+2.3 gal" or "-1.2 gal" |
| Period Diff | `endReading - startReading` | "Total: 125.5 gal" |
| Days Elapsed | `timestamp2 - timestamp1` | "844 days, 3 hours..." |
| Budget % | `(actual / budget) * 100` | "67% of monthly budget" |

---

## User Flows

### Flow 1: View Controller Flow Status
```
1. User navigates to Manual Ops > Retrieve Flow
2. System displays controller list with flow meter status
3. User can:
   a. Filter by account
   b. Search/filter controllers
   c. Toggle "Hide controllers without flow meters"
   d. Select flow meter (F1 or F2)
4. User expands a controller row
5. System shows Value 1, Value 2, and Diff
```

### Flow 2: View Historical Flow Report
```
1. User clicks on controller name (or action)
2. System navigates to ReportsFlow.aspx with parameters
3. System displays monthly data table
4. User views:
   - Monthly readings
   - Missing data indicators
   - Totals
5. User can scroll to view all months
```

### Flow 3: Compare Flow Data (New Requirement)
```
1. User views current day's flow reading
2. System shows yesterday's reading alongside
3. System calculates and displays difference
4. User sees trend indicator (up/down/same)
```

---

## Comparison with Other iCentral Screens

### Consistent Patterns to Maintain
- Top navigation bar structure
- Account dropdown filtering
- Data table with expandable rows
- Footer with copyright info

### Patterns to Align With
- FMI/AIM: Status indicators, real-time data display
- Programming: Date/time selectors, schedule views
- Weather: Data visualization, trend displays

---

## Recommendations for Redesign

### Information Architecture
```
Retrieve Flow (Redesigned)
├── Dashboard View (default)
│   ├── KPI Summary Cards
│   │   ├── Today's Usage
│   │   ├── Yesterday Comparison
│   │   ├── Month-to-Date
│   │   └── Budget Status
│   ├── Usage Chart (daily/weekly/monthly)
│   └── Controller Quick Status
│
├── Controller Detail View
│   ├── Flow Meter Status
│   ├── Historical Chart
│   └── Data Table (monthly)
│
└── Settings/Configuration
    ├── Budget Limits
    ├── Alert Thresholds
    └── Report Preferences
```

### Key Design Principles

1. **Lead with insights, not raw data** - Show charts and trends before tables
2. **Progressive disclosure** - Summary → Detail → Raw data
3. **Status at a glance** - Use KPI cards with trend indicators
4. **Actionable information** - Highlight when action is needed (over budget, etc.)
5. **Reduce noise** - Hide/collapse missing data periods by default

---

## Next Steps

1. **Phase 2 (LYN-245)**: Wireframe the new dashboard layout
2. **Phase 3 (LYN-244)**: Design high-fidelity mockups
3. **Phase 4 (LYN-243)**: Create interactive prototype
4. **Phase 5 (LYN-242)**: Conduct usability testing
5. **Phase 6 (LYN-241)**: Design system integration

---

*Analysis completed as part of LYN-247 | Last updated: 2026-02-05*
