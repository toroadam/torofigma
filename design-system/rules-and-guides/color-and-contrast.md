# Color & Contrast Guidelines

> Color usage, accessibility, and theming standards for iCentral.

---

## Table of Contents
1. [Color System](#color-system)
2. [Semantic Colors](#semantic-colors)
3. [Contrast Requirements](#contrast-requirements)
4. [Color Accessibility](#color-accessibility)
5. [Dark Mode](#dark-mode)

---

## Color System

### Core Palette

```
Brand Colors:
┌─────────────────────────────────────────────────────────────────┐
│ Primary (Blue)                                                  │
│ ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
│ │  50  │ 100  │ 200  │ 300  │ 400  │ 500  │ 600  │ 700  │ 800  │
│ │ #EFF │ #DBE │ #BFD │ #93C │ #60A │ #3B8 │ #2563│ #1D4 │ #1E4 │
│ │ 6FF  │ AFE  │ BFE  │ 5FD  │ 5FA  │ 2CF  │ EB   │ ED8  │ 0A5  │
│ └──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
│           Light backgrounds          │ Primary │ Dark text     │
└─────────────────────────────────────────────────────────────────┘
```

### Neutral Palette

| Token | Hex | Usage |
|-------|-----|-------|
| gray-50 | #F9FAFB | Backgrounds, hover |
| gray-100 | #F3F4F6 | Disabled backgrounds |
| gray-200 | #E5E7EB | Borders, dividers |
| gray-300 | #D1D5DB | Input borders |
| gray-400 | #9CA3AF | Placeholder text |
| gray-500 | #6B7280 | Secondary text |
| gray-600 | #4B5563 | Muted text |
| gray-700 | #374151 | Body text |
| gray-800 | #1F2937 | Headings |
| gray-900 | #111827 | Primary text |

---

## Semantic Colors

### Status Colors

| Status | Color | Hex | Usage |
|--------|-------|-----|-------|
| Success | Green | #22C55E | Completed, active, online |
| Warning | Amber | #F59E0B | Attention needed, caution |
| Error | Red | #EF4444 | Failed, offline, critical |
| Info | Blue | #3B82F6 | Informational, neutral |

### Status Color Variants

```
Each status color has full scale:

Success (Green):
50: #F0FDF4  - Success backgrounds
100: #DCFCE7 - Success hover
500: #22C55E - Success primary ← Main
600: #16A34A - Success pressed
700: #15803D - Success text on light

Error (Red):
50: #FEF2F2  - Error backgrounds
100: #FEE2E2 - Error hover
500: #EF4444 - Error primary ← Main
600: #DC2626 - Error pressed
700: #B91C1C - Error text on light

Warning (Amber):
50: #FFFBEB  - Warning backgrounds
100: #FEF3C7 - Warning hover
500: #F59E0B - Warning primary ← Main
600: #D97706 - Warning pressed
700: #B45309 - Warning text on light
```

### Interactive Colors

| State | Light Mode | Dark Mode |
|-------|------------|-----------|
| Link default | blue-600 | blue-400 |
| Link hover | blue-700 | blue-300 |
| Link visited | purple-600 | purple-400 |
| Focus ring | blue-500 | blue-400 |

---

## Contrast Requirements

### WCAG 2.1 AA Standards

| Element | Minimum Ratio | Requirement |
|---------|---------------|-------------|
| Normal text (<18px) | 4.5:1 | Required |
| Large text (≥18px bold, ≥24px) | 3:1 | Required |
| UI components | 3:1 | Required |
| Non-text (icons, borders) | 3:1 | Required |
| Decorative only | No minimum | N/A |

### Contrast Reference Table

```
Background: White (#FFFFFF)
┌─────────────────────────────────────────────────────────────┐
│ Text Color       │ Hex       │ Ratio  │ Pass (AA)         │
├─────────────────────────────────────────────────────────────┤
│ gray-900         │ #111827   │ 17.4:1 │ ✓ All sizes       │
│ gray-800         │ #1F2937   │ 14.5:1 │ ✓ All sizes       │
│ gray-700         │ #374151   │ 10.4:1 │ ✓ All sizes       │
│ gray-600         │ #4B5563   │  7.0:1 │ ✓ All sizes       │
│ gray-500         │ #6B7280   │  4.6:1 │ ✓ All sizes       │
│ gray-400         │ #9CA3AF   │  2.9:1 │ ✗ Fail            │
│ blue-600         │ #2563EB   │  4.7:1 │ ✓ All sizes       │
│ blue-500         │ #3B82F6   │  3.6:1 │ ✓ Large only      │
│ green-600        │ #16A34A   │  4.5:1 │ ✓ All sizes       │
│ red-600          │ #DC2626   │  4.6:1 │ ✓ All sizes       │
└─────────────────────────────────────────────────────────────┘
```

### Safe Color Pairings

```
✓ High contrast (use freely):
- gray-900 on white (17.4:1)
- gray-800 on gray-50 (12.8:1)
- white on blue-600 (6.5:1)
- white on gray-800 (14.5:1)

⚠ Moderate contrast (large text only):
- blue-500 on white (3.6:1)
- gray-500 on gray-50 (4.1:1)

✗ Insufficient contrast (avoid):
- gray-400 on white (2.9:1)
- blue-300 on white (1.9:1)
- yellow-500 on white (1.5:1)
```

---

## Color Accessibility

### Never Use Color Alone

```
❌ Bad: Status indicated only by color
┌─────────────────────────────────────────┐
│ ●  Server 1                             │
│ ●  Server 2                             │  Color-blind users
│ ●  Server 3                             │  cannot distinguish
└─────────────────────────────────────────┘

✓ Good: Color + icon + text
┌─────────────────────────────────────────┐
│ ● ✓ Server 1   Online                   │
│ ● ⚠ Server 2   Warning                  │  Multiple cues
│ ● ✕ Server 3   Offline                  │
└─────────────────────────────────────────┘
```

### Color Blindness Considerations

```
8% of men, 0.5% of women have color vision deficiency

Most common: Red-Green (Deuteranopia/Protanopia)

Problem combinations:
- Red vs Green (indistinguishable)
- Blue vs Purple (similar)
- Green vs Brown (similar)
- Light green vs Yellow (similar)

Solutions:
1. Add icons/shapes to colors
2. Use patterns in charts
3. Provide text labels
4. Test with simulation tools
```

### Charts & Data Visualization

```
❌ Bad: Color-only differentiation
   ███ Revenue    ███ Costs    ███ Profit

✓ Good: Pattern + color
   ███ Revenue    ▓▓▓ Costs    ░░░ Profit

Or use direct labeling:
   Revenue ───────────────────────── $1.2M
   Costs   ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  $800K
   Profit  ·····················     $400K
```

---

## Dark Mode

### Dark Mode Palette

| Role | Light Mode | Dark Mode |
|------|------------|-----------|
| Background | white | gray-900 |
| Surface | gray-50 | gray-800 |
| Surface elevated | white | gray-700 |
| Border | gray-200 | gray-700 |
| Text primary | gray-900 | gray-100 |
| Text secondary | gray-600 | gray-400 |
| Text muted | gray-500 | gray-500 |

### Dark Mode Color Shifts

```
Status colors need adjustment for dark backgrounds:

Light Mode (on white):     Dark Mode (on gray-900):
green-600 (#16A34A)   →    green-400 (#4ADE80)
red-600 (#DC2626)     →    red-400 (#F87171)
amber-600 (#D97706)   →    amber-400 (#FBBF24)
blue-600 (#2563EB)    →    blue-400 (#60A5FA)
```

### Dark Mode Shadows

```
Light mode: Drop shadows for elevation
  box-shadow: 0 1px 3px rgba(0,0,0,0.1)

Dark mode: Lighter surfaces for elevation
  No shadow, use lighter background:
  Surface: gray-800
  Elevated: gray-700
  High elevated: gray-600
```

### Dark Mode Checklist

- [ ] All text meets 4.5:1 contrast on dark backgrounds
- [ ] Status colors adjusted for visibility
- [ ] Images have appropriate backgrounds
- [ ] Borders visible against surfaces
- [ ] No pure black (#000) backgrounds (use gray-900)
- [ ] Focus states visible on dark surfaces
- [ ] Test with reduced motion preference

---

## iCentral Color Usage

### Component Colors

| Component | Default | Hover | Active | Disabled |
|-----------|---------|-------|--------|----------|
| Primary button | blue-600 | blue-700 | blue-800 | blue-300 |
| Secondary button | white | gray-50 | gray-100 | gray-100 |
| Destructive button | red-600 | red-700 | red-800 | red-300 |
| Input border | gray-300 | gray-400 | blue-500 | gray-200 |
| Card background | white | - | - | gray-50 |
| Nav rail | gray-900 | - | - | - |
| Nav item active | blue-600 | - | - | - |

### Zone Status Colors

```
iCentral specific status mapping:

┌─────────────────────────────────────────────────────────────┐
│ ● Active/Running    │ green-500  │ #22C55E │ + checkmark  │
│ ● Idle/Standby      │ gray-400   │ #9CA3AF │ + dash       │
│ ● Warning/Attention │ amber-500  │ #F59E0B │ + exclamation│
│ ● Error/Offline     │ red-500    │ #EF4444 │ + X icon     │
│ ● Scheduled         │ blue-500   │ #3B82F6 │ + clock      │
│ ○ Disconnected      │ gray-300   │ #D1D5DB │ hollow       │
└─────────────────────────────────────────────────────────────┘
```

### Color Tokens (CSS Variables)

```css
:root {
  /* Brand */
  --color-primary: #2563EB;
  --color-primary-hover: #1D4ED8;
  
  /* Surfaces */
  --color-background: #FFFFFF;
  --color-surface: #F9FAFB;
  --color-surface-elevated: #FFFFFF;
  
  /* Text */
  --color-text-primary: #111827;
  --color-text-secondary: #4B5563;
  --color-text-muted: #6B7280;
  
  /* Borders */
  --color-border: #E5E7EB;
  --color-border-strong: #D1D5DB;
  
  /* Status */
  --color-success: #22C55E;
  --color-warning: #F59E0B;
  --color-error: #EF4444;
  --color-info: #3B82F6;
}
```

---

## References

- WCAG 2.1 Contrast Requirements
- WebAIM Contrast Checker
- Color Blind Simulator (Coblis)
- Material Design Color System
- Tailwind CSS Color Palette
