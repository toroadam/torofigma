# Form Fields

> Toro Design System - Form Input Components

## Overview

Form field components provide consistent input styling across the application. All form components support light and dark backgrounds, multiple states, and accessibility requirements.

---

## Text Field

**Component Key**: `a88f8416daf495d1ba8fb049ac4a167784d21ee0`  
**Variants**: 20

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Focus, Hover, Disabled, Error | Default |
| **Background** | On Light, On Dark | On Light |
| **Size** | Default, Mobile | Default |

### Anatomy
- Label (top)
- Input container with border
- Placeholder/value text
- Optional helper text (bottom)
- Optional error message (bottom, red)

### Sizes
- **Default**: 40px height, 14px font
- **Mobile**: 48px height, 16px font (larger touch target)

---

## Select Field

**Component Key**: `cb9438cd0ffe61f91ffad661c4c2bce487dbfa82`  
**Variants**: 20

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Focus, Hover, Disabled, Error | Default |
| **Background** | On Light, On Dark | On Light |
| **Size** | Default, Mobile | Default |

### Anatomy
- Label (top)
- Select container with dropdown chevron
- Selected value text
- Dropdown indicator (right)

---

## Textarea

**Component Key**: `8a7cf21958bfa45ce21c8effa9fbab913bec8208`  
**Variants**: 20

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Active, Disabled, Hover, Error | Default |
| **Background** | On Light, On Dark | On Light |
| **Size** | Default, Mobile | Default |

### Anatomy
- Label (top)
- Multi-line input area
- Optional character count
- Resize handle (optional)

---

## Toggle

**Component Key**: `1ab23444ad985ee5b1c78fc83eb57d20c82ca3bf`  
**Variants**: 15

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Hover, Focus, Disabled | Default |
| **On or Off** | On, Off | Off |
| **Background** | On Light, On Dark | On Light |

### Visual States
- **Off**: Neutral track, left-aligned thumb
- **On**: Positive/colored track, right-aligned thumb
- **Disabled**: Reduced opacity, no interaction

---

## Checkbox

**Component Key**: `30c2d7e50785f3345e81ef2a24fcc033ba350a20`  
**Variants**: 24

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Focus, Hover, Selected, Disabled, Error | Default |
| **Background** | On Light, On Dark | On Light |
| **Size** | Default, Mobile | Default |

### Visual States
- **Default**: Empty box with border
- **Selected**: Filled box with checkmark
- **Indeterminate**: Filled box with minus (for partial selection)

---

## Checkbox Group

**Component Key**: `ccc53a87ed84cdb3e9e0de24137cc70d266f02c9`  
**Variants**: 2

### Properties
| Property | Options |
|----------|---------|
| **Background** | On Light, On Dark |

### Layout
- Vertical stack of checkbox items
- 8px spacing between items
- Shared label at top (optional)

---

## Radio Button

**Component Key**: `3ce3599d1d7ec014556f383af67b19e561406626`  
**Variants**: 24

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Focus, Hover, Selected, Disabled, Error | Default |
| **Background** | On Light, On Dark | On Light |
| **Size** | Default, Mobile | Default |

### Visual States
- **Default**: Empty circle with border
- **Selected**: Circle with filled center dot

---

## Radio Button Group

**Component Key**: `1ab9f4dc2f6fc5b3ea004ef2445d8948bc7125cb`  
**Variants**: 4

### Properties
| Property | Options |
|----------|---------|
| **Background** | On Light, On Dark |
| **Orientation** | Vertical, Horizontal |

---

## Slider

**Component Key**: `c8be37ee2edef0b124bd0147ad1571092e148530`  
**Variants**: 4

### Properties
| Property | Options |
|----------|---------|
| **State** | Default, Variant2 |
| **Background** | On Light, On Dark |

### Anatomy
- Track (full width)
- Filled portion (left of thumb)
- Thumb/handle (draggable)
- Optional value labels

---

## Adjustment Row

**Component Key**: `1a731b0b45bb50a98027a29c318cb6f38b9c70be`  
**Variants**: 12

Specialized row component for settings/adjustment screens.

### Properties
| Property | Options |
|----------|---------|
| **Type** | Toggle, Text Field, Select Field, Select Plus Minus, Text + Icon, Text |
| **Size** | Default, Mobile |

### Types
- **Toggle**: Label + toggle switch
- **Text Field**: Label + text input
- **Select Field**: Label + dropdown select
- **Select Plus Minus**: Label + value with +/- buttons
- **Text + Icon**: Label + text + icon action
- **Text**: Label + static text value

---

## State Guidelines

### Default
Base appearance, awaiting interaction.

### Hover
Subtle visual feedback on mouse over.
- Slightly darker/lighter border
- Cursor change to pointer (selects) or text (inputs)

### Focus
Clear keyboard focus indication.
- Focus ring: 2px Informative/Base (`#3079F0`)
- Offset: 2px from element

### Disabled
Non-interactive, reduced opacity.
- 50% opacity
- `cursor: not-allowed`
- No hover/focus states

### Error
Validation failure indication.
- Border: Negative/Base (`#FF4019`)
- Error message: Negative/Base text
- Error icon (optional)

---

## Usage Guidelines

### Labels
- Always include visible labels (accessibility)
- Use sentence case
- Keep labels concise

### Helper Text
- Provide additional context when needed
- Place below the input
- Use Body/Extra Small

### Validation
- Show error state immediately on blur or submit
- Provide clear error messages
- Don't disable submit buttons; show errors instead

### Mobile
- Use Mobile size variant for touch interfaces
- Ensure 48px minimum touch target
- Increase spacing between fields

---

## Figma Component Keys

```javascript
// Text Field
'Text Field': 'a88f8416daf495d1ba8fb049ac4a167784d21ee0'

// Select Field  
'Select Field': 'cb9438cd0ffe61f91ffad661c4c2bce487dbfa82'

// Textarea
'Textarea': '8a7cf21958bfa45ce21c8effa9fbab913bec8208'

// Toggle
'Toggle': '1ab23444ad985ee5b1c78fc83eb57d20c82ca3bf'

// Checkbox
'Checkbox': '30c2d7e50785f3345e81ef2a24fcc033ba350a20'
'Checkbox Group': 'ccc53a87ed84cdb3e9e0de24137cc70d266f02c9'

// Radio Button
'Radio Button': '3ce3599d1d7ec014556f383af67b19e561406626'
'Radio Button Group': '1ab9f4dc2f6fc5b3ea004ef2445d8948bc7125cb'

// Slider
'Slider': 'c8be37ee2edef0b124bd0147ad1571092e148530'

// Adjustment Row
'Adjustment Row': '1a731b0b45bb50a98027a29c318cb6f38b9c70be'
```
