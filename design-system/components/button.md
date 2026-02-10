# Button

> Toro Design System - Button Component

## Overview

Buttons are used to trigger actions. The design system provides a comprehensive button component with multiple variants for different use cases.

**Component Set ID**: `3724:93139`  
**Component Key**: `1150e1862b4140a1931ce208d5912d56721d4153`  
**Total Variants**: 120

---

## Variant Properties

| Property | Options | Default |
|----------|---------|---------|
| **Style** | Primary, Secondary, Minimal | Primary |
| **Size** | Default, Large | Default |
| **Icon Only** | No, Yes | No |
| **State** | Default, Hover, Focus, Click, Disabled | Default |
| **Background** | On Light, On Dark | On Light |

---

## Styles

### Primary
The main action button with high visual emphasis.
- **On Light**: Toro Red background (`#E11837`), white text
- **On Dark**: Toro Red background (`#E11837`), white text
- **Use for**: Main CTAs, form submissions, primary actions

### Secondary
A button with medium emphasis using an outline style.
- **On Light**: White background, Neutral/80 border, dark text
- **On Dark**: Transparent background, white border, white text
- **Use for**: Secondary actions, cancel buttons, alternative options

### Minimal
Low emphasis button with no visible container.
- **On Light**: No background, dark text
- **On Dark**: No background, white text
- **Use for**: Tertiary actions, links styled as buttons, toolbar actions

---

## Sizes

### Default
- **Height**: 40px
- **Padding**: 16px horizontal
- **Font**: Body/Small-Bold (14px)
- **Use for**: Most UI contexts, forms, cards

### Large
- **Height**: 48px
- **Padding**: 20px horizontal
- **Font**: Body/Medium-Bold (16px)
- **Use for**: Hero sections, prominent CTAs, mobile touch targets

---

## States

| State | Description | Visual Treatment |
|-------|-------------|------------------|
| **Default** | Idle state | Base colors |
| **Hover** | Mouse over | Slight color shift (lighter/darker) |
| **Focus** | Keyboard focus | Focus ring (2px offset) |
| **Click** | Pressed/active | Darker shade, slight scale |
| **Disabled** | Not interactive | 50% opacity, no pointer events |

---

## Icon Only Variant

When `Icon Only = Yes`, the button displays only an icon without text.
- Maintains square proportions
- **Default size**: 40×40px
- **Large size**: 48×48px
- Icon should be 20-24px depending on size

---

## Usage Guidelines

### Do's
- Use Primary for the main action on a page/section
- Use Secondary for alternative actions
- Use Minimal for less important actions
- Maintain consistent button hierarchy (1 Primary per section)
- Include loading states for async actions

### Don'ts
- Don't use multiple Primary buttons in close proximity
- Don't disable buttons without explanation (use tooltips)
- Don't mix button styles inconsistently
- Don't use Minimal for important actions

---

## Figma Usage

### Instantiation
```javascript
// Via component key (if published)
figma.importComponentByKeyAsync('1150e1862b4140a1931ce208d5912d56721d4153')

// Via node ID
figma.getNodeByIdAsync('3724:93139')
```

### Setting Variants
```javascript
// After instantiation, set variant properties
instance.setProperties({
  'Style': 'Primary',
  'Size': 'Large',
  'Icon Only': 'No',
  'State': 'Default',
  'Background': 'On Light'
});
```

### Common Variant Combinations

| Use Case | Style | Size | Background |
|----------|-------|------|------------|
| Primary CTA | Primary | Large | On Light |
| Form submit | Primary | Default | On Light |
| Cancel button | Secondary | Default | On Light |
| Dialog action | Secondary | Default | On Light |
| Toolbar action | Minimal | Default | On Light |
| Dark header action | Secondary | Default | On Dark |
| Icon button | Any | Default | On Light |

---

## Related Components

- **Dropdown Menu** - For buttons that open menus
- **Toggle** - For binary on/off actions
- **Tabs** - For navigation-style button groups
