# Dropdown Menu

> Toro Design System - Dropdown Menu Components

## Overview

Dropdown menus provide a list of actions or options that appear on user interaction. They're used for overflow menus, action menus, and select dropdowns.

---

## Dropdown Menu (Container)

**Component ID**: `4245:34429`  
**Component Key**: `4fb81a3336503d924b58b78a49cb2a8e89196bc1`  
**Variants**: 2

The container component that holds menu items.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Property 1** | Default, Variant2 | Default |

### Anatomy
- Container with shadow (Elevation/2)
- Border radius: 8px
- Background: White (On Light) or Neutral/90 (On Dark)
- Padding: 8px vertical
- Min-width: 200px

---

## Dropdown Menu Item

**Component ID**: `4245:34729`  
**Component Key**: `cb12316b70720d77a9e878de052eab301e0b5bb0`  
**Variants**: 12

Individual menu item within a dropdown.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Hover, Focus, Click, Disabled, Selected | Default |
| **Background** | On Light, On Dark | On Light |

### States

| State | Background | Text Color | Icon |
|-------|------------|------------|------|
| **Default** | Transparent | Neutral/80 | Neutral/60 |
| **Hover** | Neutral/10 | Neutral/80 | Neutral/80 |
| **Focus** | Neutral/10 + ring | Neutral/80 | Neutral/80 |
| **Click** | Neutral/20 | Neutral/80 | Neutral/80 |
| **Disabled** | Transparent | Neutral/40 | Neutral/40 |
| **Selected** | Informative/10 | Informative/Base | Informative/Base |

### Anatomy
- Height: 40px
- Padding: 12px horizontal
- Icon (optional, left): 20px
- Label: Body/Small
- Shortcut (optional, right): Body/Extra Small, Neutral/40
- Chevron (if submenu): Right-aligned

---

## Menu Item Types

### Standard Item
- Icon (optional) + Label
- Click triggers action

### Item with Shortcut
- Icon + Label + Keyboard shortcut
- Shows command hint (e.g., "⌘D")

### Item with Submenu
- Icon + Label + Chevron (→)
- Hover opens nested menu

### Destructive Item
- Uses Negative color for text/icon
- For delete, remove actions
- Usually at bottom with separator

### Separator
- Horizontal line between groups
- Height: 1px
- Color: Neutral/20
- Margin: 8px vertical

---

## Positioning

### Trigger Alignment
- **Left-aligned**: Menu left edge aligns with trigger left
- **Right-aligned**: Menu right edge aligns with trigger right

### Vertical Position
- **Below**: Opens below trigger (default)
- **Above**: Opens above when near bottom of viewport

### Overflow Handling
- Menu stays within viewport
- Scrollable if too many items
- Max-height: 400px

---

## Interaction Patterns

### Opening
- **Click**: Single click on trigger
- **Keyboard**: Enter or Space on focused trigger

### Closing
- Click outside menu
- Press Escape
- Select an item
- Press Tab to move focus away

### Navigation
- **Arrow keys**: Move through items
- **Enter/Space**: Select item
- **Home/End**: Jump to first/last
- **Type-ahead**: Focus item starting with typed letter

---

## Usage Guidelines

### Menu Content
- Group related items together
- Use separators between groups
- Limit to 7±2 items per group
- Most common actions at top

### Destructive Actions
- Place at bottom of menu
- Use Negative color
- Confirm before executing (if irreversible)

### Icons
- Use consistently (all items or none)
- 20px icon size
- Meaningful icons only

### Accessibility
- Role: menu, menuitem
- aria-expanded on trigger
- Focus management on open/close
- Screen reader announcements

---

## Common Menu Patterns

### Row Actions Menu
```
┌─────────────────────────┐
│ 📝 Edit                 │
│ 📋 Duplicate            │
│ ─────────────────────── │
│ 🗑️ Delete               │ (Negative)
└─────────────────────────┘
```

### Profile Menu
```
┌─────────────────────────┐
│ 👤 Profile              │
│ ⚙️ Settings             │
│ ─────────────────────── │
│ ❓ Help                  │
│ 🚪 Sign Out             │
└─────────────────────────┘
```

### Sort Menu
```
┌─────────────────────────┐
│ ✓ Name (A-Z)            │ (Selected)
│   Name (Z-A)            │
│   Date (Newest)         │
│   Date (Oldest)         │
└─────────────────────────┘
```

---

## Figma Component Keys

```javascript
// Dropdown Menu components
'Dropdown Menu': '4fb81a3336503d924b58b78a49cb2a8e89196bc1'
'Dropdown Menu Item': 'cb12316b70720d77a9e878de052eab301e0b5bb0'

// Related components
'Button': '1150e1862b4140a1931ce208d5912d56721d4153' // Trigger
```

---

## Related Components

- **Button** - Trigger for opening menus
- **Select Field** - For form selection (not actions)
- **Popover** - For more complex overlay content
