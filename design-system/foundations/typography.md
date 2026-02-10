# Typography

> Toro Design System - Type Scale & Styles

## Font Family

**Primary Font**: Golos UI

Golos UI is used across all text styles in the design system. It provides clear, modern readability for both UI elements and data-dense displays.

---

## Type Scale

### Display
Large, impactful text for major headings and hero sections.

| Style | Size | Line Height | Weight | Letter Spacing | Usage |
|-------|------|-------------|--------|----------------|-------|
| `Display/1` | 96px | 96px | Bold | -1.5px | Hero headings |
| `Display/3` | 72px | 72px | Bold | -1px | Section heroes |
| `Display/4` | 48px | 48px | Bold | -0.5px | Page titles |

### Numbers
Specialized styles for numerical displays and data visualization.

| Style | Size | Line Height | Weight | Letter Spacing | Usage |
|-------|------|-------------|--------|----------------|-------|
| `Numbers/1` | 160px | 160px | Regular | -3px | Dashboard KPIs, large stats |
| `Numbers/2` | 72px | 72px | Regular | -2px | Medium stats |
| `Numbers/3` | 40px | 40px | Regular | -1px | Card numbers |
| `Numbers/4` | 24px | 24px | Regular | -0.25px | Inline numbers |

### Headings
Page and section headings, organized hierarchically.

| Style | Size | Line Height | Weight | Letter Spacing | Usage |
|-------|------|-------------|--------|----------------|-------|
| `Heading/1` | 32px | 32px | Medium | -0.25px | Page titles |
| `Heading/2` | 24px | 24px | Bold | -0.25px | Section headers |
| `Heading/3` | 18px | 24px | Bold | 0px | Card titles, subsections |
| `Heading/4` | 16px | 24px | Bold | 0px | Component headers |
| `Heading/5` | 14px | 20px | Bold | 0px | Small headers |
| `Heading/6` | 12px | 16px | Bold | 0px | Micro headers |

### Eyebrow
Uppercase labels for categorization and tagging.

| Style | Size | Line Height | Weight | Letter Spacing | Text Case | Usage |
|-------|------|-------------|--------|----------------|-----------|-------|
| `Eyebrow/1` | 20px | 24px | Bold | 0.5px | UPPERCASE | Large labels |
| `Eyebrow/2` | 14px | 20px | Bold | 0.5px | UPPERCASE | Standard labels |
| `Eyebrow/3` | 12px | 16px | Bold | 0.5px | UPPERCASE | Small labels, tags |

### Body
General purpose text for content and UI.

| Style | Size | Line Height | Weight | Letter Spacing | Usage |
|-------|------|-------------|--------|----------------|-------|
| `Body/Large` | 18px | 24px | Regular | 0px | Lead paragraphs |
| `Body/Large-Bold` | 18px | 24px | Bold | 0px | Emphasized lead text |
| `Body/Medium` | 16px | 24px | Regular | 0px | Standard body text |
| `Body/Medium-Bold` | 16px | 24px | Bold | 0.25px | Emphasized body |
| `Body/Small` | 14px | 20px | Regular | 0px | Secondary text, descriptions |
| `Body/Small-Bold` | 14px | 20px | Bold | 0px | Emphasized secondary |
| `Body/Extra Small` | 12px | 16px | Regular | 0px | Captions, helper text |
| `Body/Extra Small-Bold` | 12px | 16px | Bold | 0px | Small labels |

---

## Usage Guidelines

### Page Structure
```
Display/4 or Heading/1  → Page title
Heading/2               → Section headers
Heading/3               → Card/panel titles
Body/Medium             → Main content
Body/Small              → Secondary content
Body/Extra Small        → Captions, timestamps
```

### Data & Dashboards
```
Numbers/1-4             → KPI values, stats
Heading/4-6             → Metric labels
Body/Extra Small        → Units, change indicators
```

### Forms & UI
```
Body/Small-Bold         → Input labels
Body/Small              → Input values
Body/Extra Small        → Helper text, validation
Eyebrow/3               → Field group labels
```

### Navigation
```
Body/Small-Bold         → Active nav item
Body/Small              → Inactive nav item
Eyebrow/2-3             → Category labels
```

---

## Common Pairings

### Dashboard Card
- **Value**: Numbers/3 or Numbers/4
- **Label**: Eyebrow/3 or Body/Extra Small

### Table
- **Header**: Body/Small-Bold or Heading/6
- **Cell**: Body/Small or Body/Extra Small

### Form Field
- **Label**: Body/Small-Bold
- **Input**: Body/Small
- **Helper**: Body/Extra Small

### Button
- **Primary/Secondary**: Body/Small-Bold
- **Small**: Body/Extra Small-Bold

---

## Figma Style Keys

```javascript
// Headings
'Heading/1': 'f48746b43daf7a51bcae2a637c1c15a38a691d23'
'Heading/2': 'f83b79ea4623094be241f546ab20459277eac0bc'
'Heading/3': '8bf9ab549457ca6105c70fcb8fdb3ff0e86d6cc4'
'Heading/4': '0b14ac0d60df13a01cd487b224e009ccb5e9bb50'
'Heading/5': '99c17bf8db30e382414e68df36b177fc9e377f0a'
'Heading/6': 'd0c86f1e3f05874155d1d377a83fe0a00526400c'

// Body
'Body/Large': '0c37af3db29645e0f726a7bd32dbe018ee67a581'
'Body/Medium': 'e99b258c5985c6cdf29066487f13d63b012f9d95'
'Body/Small': '959bbbb3067ac11d723270146fc1895b0c5e8b5c'
'Body/Extra Small': '483381071828ad42a541e43b0a4c1091702b8e70'
'Body/Large-Bold': '59d34e77849f46d94c2bca7d36fc2b5f9a4b60d6'
'Body/Medium-Bold': '90414374bbc6da739b3434f46a2cee0e3f2fa831'
'Body/Small-Bold': 'e1aa2a38b84faf00d1ccbcd0718be5be1be8c6ed'
'Body/Extra Small-Bold': '8cd87b1e70d7ab31887f2ac915a2d29448b8ec4f'

// Numbers
'Numbers/1': '4188e1580a81dd71e2859ffed8cf718e5cda5bb9'
'Numbers/2': '48a1e3a592d31bb4e0291ba8cbfbcdb841434db9'
'Numbers/3': 'b7e1578a4a70c1e22fcf9042d09579964f007e70'
'Numbers/4': 'ddd46d45777af14eec94fbca3d7f2d56a2e94ca4'

// Display
'Display/1': 'cdb43b968a587591322952e26a199b906eb8534a'
'Display/3': '678cab4f072bd0e31cad4de0c228052b92609751'
'Display/4': '1b82bcf1cfb31b1187d5ee7d8652feec3dc6f277'

// Eyebrow
'Eyebrow/1': 'db636b454989b95fdb2f1218d0865b5ee915c3c6'
'Eyebrow/2': 'd29dc1cddd86266f9f83a3ff16408eeac849c158'
'Eyebrow/3': '0951b3ba89d843559fb9b1d58f6022266aa5aa93'
```
