# Map Pin

> Toro Design System - Map Pin Components

## Overview

Map pins are location markers used on map interfaces to indicate controllers, zones, and other georeferenced objects. They support various status states, sizes, and interactive features.

---

## Map Pin Component

**Component ID**: `4485:2882`  
**Component Key**: `3ca9c19902cbffe3aa733cb3cd8222f6c94ac822`  
**Variants**: 146

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Status** | Active, Available, Running, Disabled, Color, Selectable, Selected | Available |
| **Size** | Default, Small, Group | Default |
| **Alert** | No, Yes | No |
| **Note** | No, Yes | No |
| **Highlighted** | No, Yes | No |
| **Flag** | No, Yes | No |

---

## Status Types

### Active
- **Color**: Informative/Base (`#3079F0`)
- **Use**: Currently selected/focused item
- **Visual**: Blue fill

### Available
- **Color**: Neutral/60
- **Use**: Default idle state
- **Visual**: Gray outline

### Running
- **Color**: Positive/Base (`#32B832`)
- **Use**: Actively irrigating
- **Visual**: Green fill + animation

### Disabled
- **Color**: Neutral/30
- **Use**: Offline or disabled items
- **Visual**: Faded, no interaction

### Color
- **Color**: Varies (program colors)
- **Use**: Color-coded by program/zone
- **Visual**: Program-specific color

### Selectable
- **Color**: Neutral/60 with outline
- **Use**: Can be selected
- **Visual**: Slightly enhanced visibility

### Selected
- **Color**: Informative/Base (`#3079F0`)
- **Use**: Currently selected in multi-select
- **Visual**: Blue fill + selection ring

---

## Sizes

### Default
- **Dimensions**: 32×40px (including point)
- **Icon area**: 32×32px
- **Use**: Standard map zoom levels

### Small
- **Dimensions**: 20×26px
- **Icon area**: 20×20px
- **Use**: Zoomed out views, dense areas

### Group
- **Dimensions**: 40×48px
- **Content**: Number indicating count
- **Use**: Clustered pins at low zoom

---

## Indicator Badges

### Alert
- **Position**: Top-right corner
- **Color**: Negative/Base (`#FF4019`)
- **Visual**: Small red dot or icon
- **Animation**: Pulse (optional)
- **Use**: Requires attention

### Note
- **Position**: Top-right corner
- **Color**: Warning/Base (`#F5A623`)
- **Visual**: Small yellow dot
- **Use**: Has attached note

### Flag
- **Position**: Top-left corner or beside
- **Color**: Various
- **Visual**: Flag icon
- **Use**: Marked/flagged items

### Highlighted
- **Visual**: Glow or ring around pin
- **Color**: Informative/Light
- **Use**: Search result, hover emphasis

---

## Animation Components

### Watering Animation
**Component ID**: `4498:2818`  
**Component Key**: `bf206c5828a09ca236aa5b1a28a42c45f38d08d9`  
**Variants**: 4

| Property | Options |
|----------|---------|
| **Frame** | 1, 2, Frame3, 4 |

Water droplet animation for running state.

### Alert Animation
**Component ID**: `4637:3433`  
**Component Key**: `15aca6aa304c73b00b366630e9f28247c8bb4bc2`  
**Variants**: 8

| Property | Options |
|----------|---------|
| **Frame** | 1, 2, 3, 4 |
| **Size** | Small, Default |

Pulsing/flashing animation for alert state.

---

## Map-You Marker

**Component ID**: `4663:5126`  
**Component Key**: `8ded9b39afb095fc18fc4cf49cabe2234d7f70da`  
**Variants**: 2

User location marker (different from object pins).

| Property | Options |
|----------|---------|
| **Size** | Default, Small |

### Visual
- Distinctive shape (not a pin)
- User's current location
- May have accuracy ring

---

## Interaction States

### Default
- Base appearance per status
- No additional styling

### Hover
- Scale: 110%
- Shadow: Elevation/2
- Cursor: pointer

### Selected
- Blue fill
- Selection ring
- May show popover

### Dragging (if reorderable)
- Elevated (Elevation/4)
- Reduced opacity
- Cursor: grabbing

---

## Clustering

When pins overlap at low zoom:
1. Group into cluster pin
2. Show count number
3. Different visual (Group size)
4. Click expands cluster

### Cluster Levels
| Count | Display |
|-------|---------|
| 2-9 | Show number |
| 10-99 | "10+" or "99" |
| 100+ | "99+" |

---

## Popover Integration

On click, pins typically show a popover with:
- Item name
- Status details
- Quick actions
- "View Details" link

Uses the Popover component (see `tooltips-popovers.md`).

---

## Usage on Map

### Z-Index Order
| Layer | Z-Index |
|-------|---------|
| Selected pin | 10 |
| Hovered pin | 9 |
| Alert pins | 8 |
| Running pins | 7 |
| Active pins | 6 |
| Available pins | 5 |
| Disabled pins | 4 |
| User location | 3 |

### Density Considerations
- Use clustering when pins overlap
- Reduce pin size at lower zoom
- Prioritize visibility of running/alert states

---

## Accessibility

### Requirements
- Keyboard navigable (arrow keys on map)
- Focus ring visible
- Alt text/ARIA label with status
- Color not the only indicator

### Labels
```html
<div role="button" aria-label="North Field Controller - Running">
```

---

## Program Colors for "Color" Status

When Status="Color", use program colors:

| Program | Color |
|---------|-------|
| Program 1 | `#3079F0` (Informative) |
| Program 2 | `#32B832` (Positive) |
| Program 3 | `#F5A623` (Warning) |
| Program 4 | `#00BCD4` (Water) |
| Program 5 | `#9C27B0` (Custom) |
| Program 6 | `#FF9800` (Custom) |

(See colors.md for full program color palette)

---

## Figma Component Keys

```javascript
// Map Pin
'Map Pin': '3ca9c19902cbffe3aa733cb3cd8222f6c94ac822'

// Animation components
'Watering-animation': 'bf206c5828a09ca236aa5b1a28a42c45f38d08d9'
'Alert-animation': '15aca6aa304c73b00b366630e9f28247c8bb4bc2'

// User location
'Map-You': '8ded9b39afb095fc18fc4cf49cabe2234d7f70da'
```

---

## Related Components

- **Popover** - Detail overlay on pin click
- **Activity Dot** - Status indicator (shared status colors)
- **Tooltip** - Hover hints
