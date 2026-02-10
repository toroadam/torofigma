# Global Header

> Toro Design System - Global Header Component

## Overview

The Global Header is the top navigation bar that appears across all screens in iCentral applications. It provides branding, system status, and primary navigation.

---

## Global Header Component

**Component ID**: `4559:3476`  
**Component Key**: `a98e805ae7cb144582ef3920201d275f856acd72`  
**Variants**: 3

### Properties
| Property | Options | Default |
|----------|---------|---------|
| **State** | Running, Not Running, Synchronizing | Not Running |

### States
| State | Description | Visual Indicator |
|-------|-------------|------------------|
| **Running** | System actively running irrigation | Green status dot/indicator |
| **Not Running** | System idle, no active programs | No indicator or gray |
| **Synchronizing** | System syncing with controllers | Animated sync icon |

---

## Anatomy

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ [Logo]  |  [Site Selector ▼]  |  [Search]   |  [Status] [Notifications] [User] │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Sections

#### Logo Area
- **Width**: 240px (matches sidebar)
- **Content**: Toro logo
- **Click**: Returns to home/dashboard

#### Site Selector
- **Type**: Dropdown
- **Content**: Current site name + chevron
- **Function**: Switch between managed sites

#### Search (Optional)
- **Type**: Search input or icon trigger
- **Expands**: Full search on click
- **Function**: Global search

#### Status Area
- **System status**: Running indicator
- **Sync status**: When applicable

#### Actions
- **Notifications**: Bell icon + badge
- **User menu**: Avatar/initials + dropdown

---

## Dimensions

### Desktop (≥1024px)
- **Height**: 64px
- **Width**: 100% viewport
- **Position**: Fixed top
- **Z-index**: 100

### Mobile (<1024px)
- **Height**: 56px
- **Simplified**: Logo + hamburger + user

---

## Visual Styling

### Background
- **Color**: Neutral/90 (`#1B232C`)
- **Alternative**: Dark theme uses Neutral/95

### Content
- **Logo**: White or inverted
- **Text**: White
- **Icons**: White at 80% opacity, 100% on hover

### Dividers
- **Color**: Neutral/70
- **Width**: 1px
- **Between**: Major sections

---

## Responsive Behavior

### Desktop (≥1440px)
```
[Logo] | [Site Selector ▼] |      [Search]      | [Status] [Notif] [User]
```

### Laptop (1024-1439px)
```
[Logo] | [Site ▼] |  [Search]  | [Status] [N] [U]
```

### Tablet (768-1023px)
```
[☰] | [Logo] | [Search] | [N] [U]
```

### Mobile (<768px)
```
[☰] | [Logo] | [U]
```
- Hamburger opens full navigation
- Search moves to hamburger menu
- Notifications accessible via user menu or hamburger

---

## Interactions

### Logo
- Click: Navigate to home/dashboard
- No other interactions

### Site Selector
- Click: Open dropdown
- Dropdown: List of available sites
- Selection: Switch context, reload data

### Search
- **Desktop**: Always visible or click to expand
- **Mobile**: Icon triggers full-screen search
- Enter: Execute search
- Escape: Close/clear

### Notifications
- Click: Open notifications panel
- Badge: Shows unread count
- Red badge: Critical alerts

### User Menu
- Click: Open user dropdown
- Contents: Profile, Settings, Sign Out
- Avatar: User initials or photo

---

## Status Indicators

### Running Status
Visual feedback showing system state:

| State | Color | Animation |
|-------|-------|-----------|
| Running | Positive/Base (`#32B832`) | Pulse or static |
| Not Running | Neutral/40 | None |
| Synchronizing | Informative/Base (`#3079F0`) | Rotating |
| Error | Negative/Base (`#FF4019`) | None |

### Position
- Before notifications
- Visible at all screen sizes (icon on mobile)

---

## Accessibility

### Keyboard Navigation
- Tab through all interactive elements
- Enter/Space to activate
- Escape to close dropdowns
- Arrow keys in dropdowns

### ARIA
- `role="banner"` on header
- Proper labels for all icons
- `aria-expanded` for dropdowns
- `aria-label` for icon-only buttons

### Skip Link
- "Skip to main content" as first focusable element
- Visually hidden until focused

---

## Usage Guidelines

### Do's
- Keep header consistent across all pages
- Show meaningful status information
- Provide clear navigation hierarchy
- Indicate current location (site name)

### Don'ts
- Don't add too many items (max 5-6)
- Don't hide critical navigation on desktop
- Don't change header height dynamically
- Don't use for page-specific actions

---

## Implementation Notes

### Fixed Positioning
```css
.global-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
}
```

### Content Offset
Main content needs top padding/margin equal to header height:
```css
.main-content {
  padding-top: 64px; /* Desktop */
}
@media (max-width: 1023px) {
  .main-content {
    padding-top: 56px; /* Mobile */
  }
}
```

---

## Figma Component Keys

```javascript
// Global Header
'Global Header': 'a98e805ae7cb144582ef3920201d275f856acd72'

// Components used within header
'Dropdown Menu': '4fb81a3336503d924b58b78a49cb2a8e89196bc1'
'Button': '1150e1862b4140a1931ce208d5912d56721d4153'
```

---

## Related Components

- **Central Control** - Sidebar navigation below header
- **Mobile Navigation** - Bottom nav on mobile
- **Dropdown Menu** - For user menu and site selector
