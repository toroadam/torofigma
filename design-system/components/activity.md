# Activity

> Toro Design System - Activity Feed Components

## Overview

Activity components display timeline events, status updates, and station information. They're used in activity feeds, history views, and status displays.

---

## Activity Dot

**Component ID**: `4445:13436`  
**Component Key**: `ff0eb900930c38f2b3ddde247d6f1a109c1118f0`  
**Variants**: 10

Small status indicator dots used in timelines and lists.

### Properties
| Property | Options |
|----------|---------|
| **Status** | Available, Positive, Negative, Disabled, Running, Information, Note, Adjustment, Flag, Under or Over |

### Status Colors

| Status | Color | Hex | Use Case |
|--------|-------|-----|----------|
| **Available** | Neutral/60 | `#6C7680` | Default, idle |
| **Positive** | Positive/Base | `#32B832` | Success, complete |
| **Negative** | Negative/Base | `#FF4019` | Error, failure |
| **Disabled** | Neutral/30 | `#AEB6BE` | Inactive |
| **Running** | Positive/Base | `#32B832` | Active process |
| **Information** | Informative/Base | `#3079F0` | Info events |
| **Note** | Warning/Base | `#F5A623` | Has note |
| **Adjustment** | Secondary/Base | `#00BCD4` | Manual change |
| **Flag** | Various | - | Flagged item |
| **Under or Over** | Warning/Base | `#F5A623` | Out of range |

### Dimensions
- **Size**: 8×8px (small) or 12×12px (default)
- **Shape**: Circle

---

## Station Tag

**Component ID**: `4445:14093`  
**Component Key**: `d209e43e24a8f7ed3637358a8d3a0571074084f3`  
**Variants**: 8

Label component for identifying stations/zones.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Size** | Desktop, Mobile | Desktop |
| **State** | Default, Hover, Focus, Click | Default |

### Sizes
- **Desktop**: 24px height, Body/Extra Small
- **Mobile**: 32px height, Body/Small (larger touch target)

### Anatomy
```
┌────────────────┐
│ Station 1A     │
└────────────────┘
```
- Background: Neutral/10
- Border-radius: 4px
- Padding: 4px 8px

---

## Activity Item

**Component ID**: `4537:3407`  
**Component Key**: `813ae895d7f90830c61f322046b4c70fba383b92`  
**Variants**: 2

Individual activity/event item in a timeline.

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **Size** | Default, Mobile | Default |

### Anatomy
```
┌─────────────────────────────────────────────────────────────┐
│ [●]  Event Title                              12:34 PM      │
│      Description or details about the event                 │
│      [Station Tag] [Station Tag]                            │
└─────────────────────────────────────────────────────────────┘
```

### Components
- **Activity Dot**: Status indicator
- **Title**: Body/Small-Bold
- **Timestamp**: Body/Extra Small, Neutral/40
- **Description**: Body/Small, Neutral/60
- **Station Tags**: Optional, related zones

---

## Activity Feed Structure

### Timeline Layout
```
Today
─────────────────────────
│ ● Controller connected          2:34 PM
│   North Field Controller
│
│ ● Program started               1:15 PM
│   Main Lawn - Zone 1, Zone 2
│
│ ● Schedule modified            11:30 AM
│   Changed by John Smith
│
Yesterday
─────────────────────────
│ ● Watering completed           11:45 PM
│   Runtime: 2h 15m
│
│ ● Sensor alert                  8:20 PM
│   Low pressure detected
```

### Date Headers
- **Style**: Body/Small-Bold
- **Color**: Neutral/60
- **Groupings**: Today, Yesterday, then dates

---

## Event Types

### System Events
- Controller connected/disconnected
- Sync completed
- Update installed

### Program Events
- Program started/completed
- Schedule modified
- Manual override

### Alert Events
- Sensor alerts
- Weather delays
- Error conditions

### User Events
- Settings changed
- Items created/deleted
- Login/logout

---

## Responsive Behavior

### Desktop
- Full width layout
- Timestamp right-aligned
- Multi-column option for wide views

### Mobile
- Stacked layout
- Timestamp below title or inline
- Touch-friendly tap targets

---

## Activity Item States

| State | Visual Treatment |
|-------|------------------|
| **Default** | Standard appearance |
| **New/Unread** | Bold text or highlight |
| **Selected** | Background highlight |
| **Expanded** | Shows additional details |

---

## Filtering & Loading

### Filters
- By event type
- By date range
- By station/zone
- By status

### Loading States
- Skeleton placeholders
- Loading spinner for more
- "Load more" button or infinite scroll

### Empty State
```
┌─────────────────────────────────────┐
│                                     │
│   📋                                │
│   No activity yet                   │
│   Events will appear here when      │
│   controllers are connected.        │
│                                     │
└─────────────────────────────────────┘
```

---

## Usage Guidelines

### Content
- Use past tense for completed events
- Include relevant details
- Link to related items when helpful
- Keep descriptions under 100 characters

### Timing
- Show relative time for recent events ("2 min ago")
- Show time for today's events
- Show date + time for older events

### Prioritization
- Errors and alerts at top
- Newest events first (default)
- Option to sort by type

---

## Accessibility

### Requirements
- Semantic list structure
- Clear time references
- Status communicated via text (not just color)
- Screen reader friendly

### ARIA
```html
<ul role="feed" aria-label="Activity feed">
  <li role="article" aria-labelledby="event-1-title">
    <span id="event-1-title">Controller connected</span>
    <time datetime="2024-04-12T14:34:00">2:34 PM</time>
  </li>
</ul>
```

---

## Figma Component Keys

```javascript
// Activity components
'Activity Dot': 'ff0eb900930c38f2b3ddde247d6f1a109c1118f0'
'Station Tag': 'd209e43e24a8f7ed3637358a8d3a0571074084f3'
'Activity Item': '813ae895d7f90830c61f322046b4c70fba383b92'
```

---

## Related Components

- **Map Pin** - Uses same status color system
- **Toast** - For real-time event notifications
- **Tables** - Alternative view for activity data
