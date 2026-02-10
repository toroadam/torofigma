# Typography Guidelines

> Type scale, readability, and text styling standards for iCentral.

---

## Table of Contents
1. [Type Scale](#type-scale)
2. [Font Families](#font-families)
3. [Line Height & Spacing](#line-height--spacing)
4. [Responsive Typography](#responsive-typography)
5. [Accessibility](#accessibility)
6. [Usage Guidelines](#usage-guidelines)

---

## Type Scale

### Scale Definition

| Token | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|-------|
| display | 48px | 56px (1.17) | Bold (700) | Hero sections |
| h1 | 32px | 40px (1.25) | Bold (700) | Page titles |
| h2 | 24px | 32px (1.33) | Semi-bold (600) | Section titles |
| h3 | 20px | 28px (1.4) | Semi-bold (600) | Subsections |
| h4 | 16px | 24px (1.5) | Semi-bold (600) | Group headings |
| body-lg | 16px | 24px (1.5) | Regular (400) | Prominent body |
| body | 14px | 20px (1.43) | Regular (400) | Default body |
| body-sm | 12px | 16px (1.33) | Regular (400) | Captions, help |
| caption | 11px | 16px (1.45) | Regular (400) | Metadata |

### Visual Scale

```
Display (48px)
━━━━━━━━━━━━━━━━━━━━━━━

Heading 1 (32px)
━━━━━━━━━━━━━━━━━━

Heading 2 (24px)
━━━━━━━━━━━━━━

Heading 3 (20px)
━━━━━━━━━━━

Heading 4 (16px)
━━━━━━━━

Body Large (16px)
Body text spans multiple lines and has
generous line height for readability.

Body (14px)
Body text spans multiple lines and has
generous line height for readability.

Body Small (12px)
Caption text for metadata and hints.

Caption (11px)
Smallest text size - use sparingly.
```

---

## Font Families

### Primary Font Stack

```css
/* System font stack (recommended) */
font-family: 
  -apple-system, 
  BlinkMacSystemFont, 
  'Segoe UI', 
  Roboto, 
  'Helvetica Neue', 
  Arial, 
  sans-serif;

/* Monospace (code, data) */
font-family:
  'SF Mono',
  SFMono-Regular,
  ui-monospace,
  Menlo,
  Monaco,
  'Cascadia Mono',
  'Courier New',
  monospace;
```

### Font Weights

| Weight | Value | Usage |
|--------|-------|-------|
| Regular | 400 | Body text, descriptions |
| Medium | 500 | Emphasized body, labels |
| Semi-bold | 600 | Headings, buttons |
| Bold | 700 | Display, strong emphasis |

### When to Use Monospace

```
Use monospace for:
✓ Code snippets
✓ API keys, IDs
✓ IP addresses
✓ File paths
✓ Technical values
✓ Data tables with numbers

Example:
  Serial: ABC-12345-XYZ
  IP: 192.168.1.100
  Path: /etc/config/zones.conf
```

---

## Line Height & Spacing

### Line Height Rules

```
Short text (headings, buttons):
- Line height: 1.2 - 1.3
- Tighter for visual impact

Body text (paragraphs):
- Line height: 1.4 - 1.5
- Optimal readability

Long-form content:
- Line height: 1.5 - 1.7
- Maximum comfort for reading
```

### Paragraph Spacing

```
Between paragraphs: 1em (size of current text)
Between sections: 2em

Example with 14px body:
┌────────────────────────────────────┐
│ Paragraph one text that continues  │
│ across multiple lines with proper  │
│ line height applied.               │
│                                    │
│ ← 14px gap (1em)                   │
│                                    │
│ Paragraph two starts here with    │
│ the same styling and spacing.      │
│                                    │
│                                    │
│ ← 28px gap (2em) before section   │
│                                    │
│ NEW SECTION                        │
│ Next section content here.         │
└────────────────────────────────────┘
```

### Letter Spacing

| Size | Letter Spacing | Notes |
|------|----------------|-------|
| Display (48px) | -0.02em | Tighten large text |
| H1 (32px) | -0.01em | Slight tightening |
| H2-H4 | 0 | Normal |
| Body | 0 | Normal |
| Small (12px) | 0.01em | Slight loosening |
| All caps | 0.05em | Always loosen caps |

---

## Responsive Typography

### Fluid Type Scale

```
Mobile (< 768px):
- Display: 32px
- H1: 24px
- H2: 20px
- H3: 18px
- Body: 14px (keep at 14px min)

Tablet (768px - 1279px):
- Display: 40px
- H1: 28px
- H2: 22px
- H3: 18px
- Body: 14px

Desktop (≥ 1280px):
- Display: 48px
- H1: 32px
- H2: 24px
- H3: 20px
- Body: 14px
```

### Line Length (Measure)

```
Optimal: 60-75 characters per line
Maximum: 80 characters
Minimum: 45 characters

At 14px body text:
- Optimal width: ~540-600px
- Max width: 680px

CSS implementation:
.prose {
  max-width: 65ch; /* ~65 characters */
}
```

---

## Accessibility

### Minimum Sizes

```
Absolute minimums (WCAG):
- Body text: 14px (ideally 16px)
- Secondary text: 12px
- Never below: 11px

Mobile considerations:
- Body: 16px prevents iOS auto-zoom
- Touch labels: 14px minimum
```

### Contrast with Text

| Text Type | Minimum Ratio | Background |
|-----------|---------------|------------|
| Body text | 4.5:1 | Any |
| Large text (18px+ bold, 24px+) | 3:1 | Any |
| Placeholder text | 4.5:1 | Input background |
| Disabled text | No requirement | But should be visible |

### Text Scaling

```
Support browser text scaling:
- Use rem/em units, not px
- Test at 200% zoom
- Content must reflow

CSS:
html { font-size: 100%; } /* 16px default */

h1 { font-size: 2rem; }   /* 32px */
body { font-size: 0.875rem; } /* 14px */
```

### Screen Reader Considerations

```
✓ Use semantic HTML (h1-h6, p, etc.)
✓ Maintain heading hierarchy (no skipping)
✓ Avoid "click here" link text
✓ Don't use text in images for content
✓ Provide context for abbreviations

❌ Bad:
<div class="heading">Title</div>

✓ Good:
<h2>Title</h2>
```

---

## Usage Guidelines

### Heading Hierarchy

```
Only one H1 per page (page title)
Don't skip levels (h1 → h3)
Use for structure, not styling

✓ Correct:
h1: Retrieve Flow Dashboard
  h2: Active Zones
    h3: Zone Configuration
  h2: Scheduled Tasks
    h3: Upcoming
    h3: Completed

❌ Wrong:
h1: Retrieve Flow Dashboard
  h3: Active Zones (skipped h2)
  h2: Scheduled Tasks
```

### Text Styles

```
Bold: Emphasis within paragraphs
      Use sparingly - not full sentences

Italic: Titles, technical terms, quotes
        Avoid for long passages

Underline: Links only (never for emphasis)

UPPERCASE: Labels, buttons, status badges
          Always add letter-spacing
          Never for body text

Strikethrough: Deleted/completed items only
```

### Truncation

```
Single line with ellipsis:
┌────────────────────────────────────┐
│ This is a very long title that...  │
└────────────────────────────────────┘
CSS: white-space: nowrap; overflow: hidden; 
     text-overflow: ellipsis;

Multi-line clamp (2 lines):
┌────────────────────────────────────┐
│ This is a longer description that  │
│ spans two lines and then...        │
└────────────────────────────────────┘
CSS: -webkit-line-clamp: 2;

Always provide full text on hover/focus.
```

### Data & Numbers

```
Tabular numbers for tables/data:
font-variant-numeric: tabular-nums;

Keeps columns aligned:
  1,234.56
  8,901.23
    567.89

Use monospace for:
- IDs: ABC-12345
- Codes: 2FA-8X7K
- Versions: v2.1.0
```

---

## iCentral Typography Tokens

### CSS Custom Properties

```css
:root {
  /* Font families */
  --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-mono: 'SF Mono', SFMono-Regular, ui-monospace, monospace;
  
  /* Font sizes */
  --text-display: 3rem;      /* 48px */
  --text-h1: 2rem;           /* 32px */
  --text-h2: 1.5rem;         /* 24px */
  --text-h3: 1.25rem;        /* 20px */
  --text-h4: 1rem;           /* 16px */
  --text-body-lg: 1rem;      /* 16px */
  --text-body: 0.875rem;     /* 14px */
  --text-body-sm: 0.75rem;   /* 12px */
  --text-caption: 0.6875rem; /* 11px */
  
  /* Line heights */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  
  /* Font weights */
  --font-regular: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
  
  /* Letter spacing */
  --tracking-tight: -0.02em;
  --tracking-normal: 0;
  --tracking-wide: 0.05em;
}
```

### Component Text Styles

| Component | Size | Weight | Color |
|-----------|------|--------|-------|
| Button | 14px | Semi-bold | White / Gray-900 |
| Input label | 14px | Semi-bold | Gray-700 |
| Input value | 16px | Regular | Gray-900 |
| Input placeholder | 16px | Regular | Gray-400 |
| Helper text | 12px | Regular | Gray-500 |
| Error text | 12px | Regular | Red-600 |
| Badge | 12px | Medium | Various |
| Nav item | 12px | Medium | Gray-300 / White |
| Table header | 14px | Semi-bold | Gray-600 |
| Table cell | 14px | Regular | Gray-900 |
| Tooltip | 12px | Regular | White |

---

## Quick Reference

### Type Pairings

```
Page Header:
  H1 (32px Bold) + Body (14px Regular)

Card:
  H3 (20px Semi-bold) + Body (14px Regular)

Form:
  Label (14px Semi-bold) + Input (16px Regular)

Table:
  Header (14px Semi-bold) + Cell (14px Regular)

Status:
  Badge (12px Medium, uppercase)
```

### Checklist

- [ ] Body text is minimum 14px
- [ ] Line height is 1.4-1.5 for body
- [ ] Line length is 60-75 characters
- [ ] Heading hierarchy is sequential
- [ ] Text contrast meets 4.5:1
- [ ] Font scales with browser zoom
- [ ] Truncated text has tooltip
- [ ] Numbers use tabular figures in tables
