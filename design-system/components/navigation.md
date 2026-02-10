# Navigation

> Toro Design System - Navigation Components

## Overview

Navigation components provide consistent wayfinding across the application. The system supports both desktop sidebar navigation and mobile navigation patterns.

---

## Central Control

**Component ID**: `4271:35107`  
**Component Key**: `a1c30e1cf3abef76cb87a5b3b5c90a5c79cead6e`  
**Variants**: 21

The main navigation sidebar component used in iCentral and related apps.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Notification** | True, False | False |
| **Active** | Controllers, Watering Plans, Irrigation Tracking, Manual Zones, Sensors, System Health, Help | Controllers |
| **Expanded** | True, False | True |

### Navigation Items
1. **Controllers** - Device management
2. **Watering Plans** - Irrigation schedules
3. **Irrigation Tracking** - Water usage analytics
4. **Manual Zones** - Zone control
5. **Sensors** - Sensor monitoring
6. **System Health** - System status
7. **Help** - Help & support

### States
- **Expanded**: Full width with icons + labels (240px)
- **Collapsed**: Icons only (64px)
- **Active**: Highlighted item with indicator
- **Notification**: Badge indicator on item

---

## Nav Item

**Component ID**: `4297:25379`  
**Component Key**: `c34a4a3b46ae3ef6f8de45a6b9f3af8f88e8dcc9`  
**Variants**: 28

Individual navigation item component.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Hover, Active, Focus | Default |
| **Size** | Default, Compact | Default |
| **Notification** | True, False | False |
| **Icon Position** | Left, None | Left |

### Anatomy
- Icon (24px, left-aligned)
- Label text
- Optional notification badge
- Active indicator (left border or background)

### Sizes
- **Default**: 48px height, full padding
- **Compact**: 40px height, reduced padding

---

## Mobile Navigation

**Component ID**: `4297:25474`  
**Component Key**: `8093b8ad4e5f71ce6aa34bedf23db2b76a2ea4c7`  
**Variants**: 2

Bottom navigation bar for mobile screens.

### Properties
| Property | Options |
|----------|---------|
| **Property 1** | Default, Variant2 |

### Anatomy
- Fixed to bottom of viewport
- Icon + label for each item
- Maximum 5 items
- Active item highlighted

### Mobile Navigation Items
Mirrors desktop navigation but optimized for thumb reach:
- Controllers
- Watering
- Manual
- Sensors
- More (overflow menu)

---

## Mobile View Toggle

**Component ID**: `4297:25503`  
**Component Key**: `8cfe1cb83d71f40eefbb23ad93f2f91c87b0ca2a`  
**Variants**: 8

Toggle for switching between Map and List views on mobile.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Active View** | Map, List | Map |
| **State** | Default, Hover, Focus, Active | Default |

### Anatomy
- Two-segment toggle
- Map icon + List icon
- Active segment highlighted

---

## Tabs

**Component ID**: `4341:13695`  
**Component Key**: `003d3389b4807421408238f3ce76e7ee3a32b7e1`  
**Variants**: 2

Horizontal tab navigation for content sections.

### Properties
| Property | Options |
|----------|---------|
| **Size** | Default, Mobile |

---

## Tab (Individual)

**Component ID**: `4341:13941`  
**Component Key**: `4b1826350a6382bc516e71fe48da6dc91da731cb`  
**Variants**: 7

Individual tab item component.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Active, Hover, Focus | Default |
| **Size** | Default, Mobile | Default |

### States
- **Default**: Neutral text, no underline
- **Hover**: Slight highlight
- **Active**: Bold text, underline indicator
- **Focus**: Focus ring

---

## Filter Tab

**Component ID**: `4663:5064`  
**Component Key**: `5cd78bc0b0954225e59d52dd77030babfbe65be9`  
**Variants**: 8

Specialized tabs for filtering content (e.g., All, Active, Scheduled).

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Default, Hover, Active, Focus | Default |
| **Size** | Large, Small | Large |

---

## Filter Tabs (Group)

**Component ID**: `4681:10814`  
**Component Key**: `2794ed03aefc1e4f3a33a3f75c18d6dc28291119`  
**Variants**: 2

Grouped filter tabs container.

### Properties
| Property | Options |
|----------|---------|
| **Property 1** | Default, Mobile |

---

## Responsive Navigation Pattern

### Desktop (≥1024px)
- Sidebar navigation (Central Control)
- Expandable/collapsible
- Persistent visibility

### Tablet (768-1023px)
- Collapsed sidebar (icons only) or
- Hidden sidebar with hamburger toggle
- Tabs for secondary navigation

### Mobile (<768px)
- Bottom navigation bar (Mobile Navigation)
- 4-5 primary items
- "More" overflow for additional items
- View toggle for Map/List

---

## Usage Guidelines

### Hierarchy
1. **Primary**: Central Control sidebar (app sections)
2. **Secondary**: Tabs (content sections within a page)
3. **Tertiary**: Filter Tabs (filtering within content)

### Active States
- Only one item active at a time
- Clear visual distinction for active item
- Preserve active state during navigation

### Notifications
- Use sparingly for important updates
- Number badge for counts
- Dot indicator for binary state

### Accessibility
- All items keyboard navigable
- Clear focus indicators
- ARIA labels for icon-only items

---

## Figma Component Keys

```javascript
// Main Navigation
'Central Control': 'a1c30e1cf3abef76cb87a5b3b5c90a5c79cead6e'
'Nav Item': 'c34a4a3b46ae3ef6f8de45a6b9f3af8f88e8dcc9'

// Mobile Navigation
'Mobile Navigation': '8093b8ad4e5f71ce6aa34bedf23db2b76a2ea4c7'
'Mobile View Toggle': '8cfe1cb83d71f40eefbb23ad93f2f91c87b0ca2a'

// Tabs
'Tabs': '003d3389b4807421408238f3ce76e7ee3a32b7e1'
'Tab': '4b1826350a6382bc516e71fe48da6dc91da731cb'
'Filter Tab': '5cd78bc0b0954225e59d52dd77030babfbe65be9'
'Filter Tabs': '2794ed03aefc1e4f3a33a3f75c18d6dc28291119'
```
