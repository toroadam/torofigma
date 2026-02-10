# Retrieve Flow - Design Handoff Specification
> LYN-242: Quality Assurance & Developer Handoff | Ready for Implementation

---

## 📍 Figma Location

| Item | ID | Name |
|------|-----|------|
| **Page** | `7102:77674` | 🟡 Retrieve Flow |
| **Main Design** | `7363:283070` | Retrieve Flow (1920×1080) |
| **Interactive States** | `7369:115200` | Interactive States (1200×1330) |

**File**: iCentral (`k0Xk4zfIhxEfBvnlzAVd7N`)

---

## 🎨 Design Tokens

### Colors

```css
/* Primary */
--color-primary: #2563EB;
--color-primary-hover: #1D4ED8;
--color-primary-active: #1E40AF;

/* Status */
--color-success: #059669;
--color-warning: #D97706;
--color-error: #DC2626;
--color-offline: #6B7280;

/* Neutral */
--color-text-primary: #1C2937;
--color-text-secondary: #6B7280;
--color-text-muted: #9CA3AF;
--color-border: #E5E7EB;
--color-background: #F8F9FA;
--color-surface: #FFFFFF;
```

### Typography

```css
/* Font Family */
--font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Scale */
--text-2xl: 28px / 1.2 / 600;  /* Page title */
--text-xl: 24px / 1.25 / 600;  /* Section headers */
--text-lg: 16px / 1.4 / 600;   /* Card titles */
--text-md: 14px / 1.5 / 400;   /* Body text */
--text-sm: 12px / 1.4 / 500;   /* Labels, badges */
--text-xs: 11px / 1.4 / 400;   /* Metadata */
```

### Spacing

```css
--space-1: 4px;
--space-2: 8px;
--space-3: 12px;
--space-4: 16px;
--space-5: 20px;
--space-6: 24px;
--space-8: 32px;
```

### Border Radius

```css
--radius-sm: 4px;   /* Badges, small elements */
--radius-md: 6px;   /* Buttons, inputs */
--radius-lg: 8px;   /* Cards */
--radius-full: 9999px; /* Pills */
```

---

## 📐 Layout Specifications

### Page Structure

```
┌─────────────────────────────────────────────────────────────┐
│ Navbar (64px height)                                        │
├────┬────────────────────────────────────────────────────────┤
│    │ Content Area                                           │
│ N  │ ┌─────────────────────────────────────────────────────┐│
│ a  │ │ Page Header (40px)                                  ││
│ v  │ ├─────────────────────────────────────────────────────┤│
│    │ │ KPI Cards Row (120px)                               ││
│ R  │ ├─────────────────────────────────────────────────────┤│
│ a  │ │ Chart Card (360px)                                  ││
│ i  │ ├─────────────────────────────────────────────────────┤│
│ l  │ │ Controller Table (~400px)                           ││
│    │ └─────────────────────────────────────────────────────┘│
│64px│                                                        │
└────┴────────────────────────────────────────────────────────┘
```

### Grid System

- **Content Width**: 1856px (1920 - 64px nav rail)
- **Content Padding**: 24px all sides
- **Component Gap**: 24px vertical
- **Card Padding**: 16-24px

---

## 🧩 Component Specifications

### 1. KPI Card

```
Dimensions: Flexible width (4 equal columns), ~120px height
Padding: 20px horizontal, 16px vertical
Border: 1px solid #E5E7EB
Border Radius: 8px
Background: #FFFFFF

Content:
├─ Label: 12px, Medium, #6B7280
├─ Value Row:
│   ├─ Value: 28px, Semi Bold, #1C2937
│   └─ Unit: 14px, Regular, #6B7280
└─ Trend: 12px, Medium, [status color]
    ├─ Up: #059669 with ↑
    └─ Down: #DC2626 with ↓
```

### 2. Chart Card

```
Dimensions: Full width, 360px height
Padding: 24px horizontal, 20px vertical
Border: 1px solid #E5E7EB
Border Radius: 8px

Header:
├─ Title: 16px, Semi Bold, #1C2937
└─ Period Toggle:
    ├─ Container: #F3F4F6, 6px radius, 4px padding
    └─ Options: Daily | Weekly | Monthly
        ├─ Active: #FFFFFF bg, Medium weight
        └─ Inactive: transparent, Regular weight

Chart Area:
├─ Background: #F9FAFB
├─ Line Color: #2563EB
└─ Fill: linear-gradient(180deg, rgba(37,99,235,0.2) 0%, transparent 100%)
```

### 3. Data Table

```
Container:
├─ Border: 1px solid #E5E7EB
├─ Border Radius: 8px
└─ Overflow: hidden (clips content to radius)

Header Section (56px):
├─ Padding: 24px horizontal, 16px vertical
├─ Title: 16px, Semi Bold, #1C2937
└─ Search: 240px wide, 36px height

Column Headers (44px):
├─ Background: #F9FAFB
├─ Text: 12px, Medium, #6B7280
└─ Padding: 24px horizontal, 12px vertical

Data Rows (56px):
├─ Padding: 24px horizontal, 16px vertical
├─ Alternating: transparent / #FDFEFF
├─ Hover: #F9FAFB + show actions
└─ Selected: #EFF6FF

Status Badge:
├─ Dot: 8px circle
├─ Text: 14px, Regular
├─ Gap: 6px
└─ Colors: Active=#059669, Warning=#D97706, Offline=#6B7280
```

### 4. Buttons

```
Primary Button:
├─ Height: 36px
├─ Padding: 0 16px
├─ Background: #2563EB
├─ Text: 14px, Medium, #FFFFFF
├─ Border Radius: 6px
├─ States:
│   ├─ Hover: #1D4ED8
│   ├─ Active: #1E40AF
│   ├─ Disabled: 50% opacity
│   └─ Loading: spinner + "Loading..."

Secondary Button:
├─ Background: #FFFFFF
├─ Border: 1px solid #E5E7EB
├─ Text: 14px, Medium, #374151
└─ Hover: #F9FAFB background
```

---

## ⚡ Interaction Specifications

### Animations

| Element | Trigger | Animation | Duration | Easing |
|---------|---------|-----------|----------|--------|
| Button | Hover | Background color | 150ms | ease-out |
| Button | Active | scale(0.98) | 100ms | ease |
| Card | Hover | Box shadow increase | 200ms | ease |
| Table Row | Hover | Background + actions | 100ms | ease |
| Modal | Open | Fade + scale from 0.95 | 200ms | ease-out |
| Toast | Enter | Slide up + fade | 250ms | ease-out |
| Skeleton | Loop | Opacity pulse | 1.5s | ease-in-out |

### Keyboard Navigation

```
Tab Order:
1. Skip link → 2. Nav rail → 3. Header controls → 4. KPI cards
→ 5. Chart controls → 6. Table search → 7. Table rows

Table Navigation:
- Arrow Up/Down: Move between rows
- Enter: Open detail panel
- Space: Toggle selection
- Escape: Close panel/modal
```

### Focus States

```css
:focus-visible {
  outline: 2px solid #2563EB;
  outline-offset: 2px;
}
```

---

## ♿ Accessibility Checklist

### Color Contrast (WCAG AA)
- [x] Body text (#1C2937 on white): 12.6:1 ✅
- [x] Secondary text (#6B7280 on white): 5.0:1 ✅
- [x] Primary button text (white on #2563EB): 4.5:1 ✅
- [x] Status colors meet 3:1 for UI components ✅

### Keyboard
- [x] All interactive elements focusable
- [x] Logical tab order
- [x] Focus visible on all elements
- [x] No keyboard traps

### Screen Reader
- [x] Page landmarks defined (main, nav, section)
- [x] Headings hierarchy (h1 → h2 → h3)
- [x] Table has caption and headers
- [x] Status changes announced via aria-live
- [x] Icons have aria-labels or are decorative

### Motion
- [x] Respects prefers-reduced-motion
- [x] No auto-playing animations >5s
- [x] Pause/stop controls for any motion

---

## 📁 Assets Required

### Icons (from iCentral design system)
- `icon-export.svg` - Export button
- `icon-calendar.svg` - Date picker
- `icon-search.svg` - Search input
- `icon-chevron-down.svg` - Dropdowns
- `icon-more-vertical.svg` - Actions menu

### Images
- Chart component (use Recharts or similar)
- Empty state illustration (if no data)
- Error state illustration

---

## 🔄 API Data Structure

```typescript
// GET /api/retrieve-flow/summary
interface FlowSummary {
  todayUsage: { value: number; unit: string; trend: number };
  monthUsage: { value: number; unit: string; trend: number };
  budgetStatus: { percent: number; status: 'on-track' | 'warning' | 'over' };
  activeMeters: { active: number; total: number; offline: number };
}

// GET /api/retrieve-flow/chart?period=weekly
interface ChartData {
  labels: string[];
  values: number[];
  comparison?: number[]; // Previous period
}

// GET /api/retrieve-flow/controllers
interface Controller {
  id: string;
  name: string;
  location: string;
  type: 'Eagle' | 'Eagle Plus';
  status: 'active' | 'warning' | 'offline';
  lastReading: { value: number; unit: string; timestamp: string };
}
```

---

## ✅ QA Checklist

### Visual
- [x] Matches Figma design (spacing, colors, typography)
- [x] Responsive at 1920px, 1440px breakpoints
- [x] Loading states implemented
- [x] Empty states implemented
- [x] Error states implemented

### Functional
- [ ] Date range picker filters data
- [ ] Chart period toggle works
- [ ] Table search filters results
- [ ] Table sorting works
- [ ] Row click opens detail panel
- [ ] Export downloads CSV

### Performance
- [ ] Initial load < 3s
- [ ] Chart renders < 500ms
- [ ] Table pagination if > 50 rows

---

## 📋 Implementation Notes

1. **Nav Rail**: Use existing iCentral nav component - "Drop" icon should be active state
2. **Chart Library**: Recommend Recharts for React compatibility
3. **Table**: Consider virtualization for large datasets
4. **Date Picker**: Use existing design system component or Radix UI
5. **Skeleton Loading**: Match exact component dimensions

---

*Handoff document created for LYN-242 | Design approved and ready for development*
