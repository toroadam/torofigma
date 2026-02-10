# Alert Panel

> Toro Design System - Alert Panel Components

## Overview

Alert panels are persistent, page-level notifications that communicate important information to users. Unlike toasts, they remain visible until dismissed and are typically used for system-wide or section-level alerts.

**Note**: The Alert Panel page in the Figma library has no component sets currently defined. This documentation provides guidelines for building alert panels using existing components.

---

## Alert Types

### Information
- **Color**: Informative/Base (`#3079F0`)
- **Icon**: Info circle
- **Use**: Tips, updates, neutral notices

### Success
- **Color**: Positive/Base (`#32B832`)
- **Icon**: Check circle
- **Use**: Successful operations, confirmations

### Warning
- **Color**: Warning/Base (`#F5A623`)
- **Icon**: Warning triangle
- **Use**: Potential issues, cautions

### Error
- **Color**: Negative/Base (`#FF4019`)
- **Icon**: X circle or alert octagon
- **Use**: Errors, failures, critical issues

---

## Anatomy

### Standard Alert
```
┌─────────────────────────────────────────────────────────────────┐
│ [Icon]  Alert message with brief description of the issue    ✕  │
└─────────────────────────────────────────────────────────────────┘
```

### Alert with Action
```
┌─────────────────────────────────────────────────────────────────┐
│ [Icon]  Alert message here                    [Action]       ✕  │
└─────────────────────────────────────────────────────────────────┘
```

### Expanded Alert
```
┌─────────────────────────────────────────────────────────────────┐
│ [Icon]  Alert Title                                          ✕  │
│         Detailed description with more information about the    │
│         alert and what action the user should take.            │
│                                            [Learn More]         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Dimensions

### Standard
- **Width**: Full container width or max-width
- **Height**: Auto (content-based), min 48px
- **Padding**: 12px 16px
- **Border-radius**: 8px

### Icon
- **Size**: 20px
- **Margin-right**: 12px

### Text
- **Title**: Body/Small-Bold (14px)
- **Description**: Body/Small (14px)

---

## Visual Styling

### Background
Each type uses the corresponding color at 10% opacity:
- **Information**: `#3079F0` at 10% → `#E8F0FE`
- **Success**: `#32B832` at 10% → `#E8F5E8`
- **Warning**: `#F5A623` at 10% → `#FEF6E8`
- **Error**: `#FF4019` at 10% → `#FFEBE8`

### Border
Optional left border for emphasis:
- **Width**: 4px
- **Color**: Full color (100%)

### Icon Color
- Uses the base color at 100%

---

## Placement

### Page-Level
- Top of content area, below header
- Full width of content
- Pushes content down

### Section-Level
- Within a specific section/card
- Contained to that section's width
- Above section content

### Inline
- Within forms, next to specific fields
- Smaller size
- For field-specific validation

---

## Dismissibility

### Dismissible (Default)
- Close button (✕) visible
- User can hide alert
- Consider storing dismissed state

### Non-Dismissible
- No close button
- Alert persists until condition resolved
- Use sparingly for critical issues

### Auto-Dismiss
- Not recommended for alert panels
- Use Toast instead

---

## Content Guidelines

### Title (Optional)
- **Max**: 50 characters
- **Style**: Bold, action-oriented
- **Example**: "System Update Required"

### Message
- **Max**: 150 characters
- **Style**: Clear, concise, helpful
- **Example**: "Your software is out of date. Update now to access new features."

### Actions
- **Max**: 2 actions
- **Primary**: Main action (e.g., "Update Now")
- **Secondary**: Alternative (e.g., "Learn More")

---

## Examples

### System Update
```
┌────────────────────────────────────────────────────────────┐
│ ℹ️  System Update Available                                │
│     A new version is ready to install. Update to get      │
│     the latest features and security improvements.        │
│                              [Remind Later] [Update Now]   │
└────────────────────────────────────────────────────────────┘
```

### Error State
```
┌────────────────────────────────────────────────────────────┐
│ ⚠️  Unable to Connect to Controller                      ✕  │
│     Check your network connection and try again.          │
│                                          [Retry]           │
└────────────────────────────────────────────────────────────┘
```

### Warning
```
┌────────────────────────────────────────────────────────────┐
│ ⚠️  Scheduled maintenance on April 15, 2024 from 2-4 AM ✕  │
└────────────────────────────────────────────────────────────┘
```

### Success
```
┌────────────────────────────────────────────────────────────┐
│ ✓  All controllers synchronized successfully             ✕  │
└────────────────────────────────────────────────────────────┘
```

---

## Stacking

When multiple alerts need display:
1. Most critical (errors) at top
2. Stack in order: Error → Warning → Info → Success
3. Limit to 3 visible alerts
4. Older alerts collapse or move to notification center

---

## Accessibility

### Requirements
- `role="alert"` for errors/warnings
- `role="status"` for info/success
- Clear, descriptive text
- Color not the only indicator
- Close button keyboard accessible

### Screen Readers
- Announce alert content on appear
- Include type in announcement
- Action buttons properly labeled

---

## Responsive Behavior

### Desktop
- Full width with max-width constraint
- Horizontal layout

### Mobile
- Full width
- Stack elements vertically if needed
- Larger touch targets for dismiss

---

## Building Alert Panels

Since no pre-built component exists, construct using:

1. **Container**: Frame with auto-layout
   - Direction: Horizontal
   - Padding: 12px 16px
   - Gap: 12px
   - Background: Type-specific at 10%
   - Border-left: 4px solid type color
   - Border-radius: 8px

2. **Icon**: From icon library
   - 20×20px
   - Type-specific color

3. **Content**: Auto-layout (vertical)
   - Title: Body/Small-Bold
   - Message: Body/Small

4. **Actions**: Auto-layout (horizontal)
   - Button (Minimal) or link

5. **Close**: Icon button
   - 20×20px
   - Neutral/60

---

## Related Components

- **Toast** - For temporary, non-blocking feedback
- **Modal** - For critical actions requiring user response
- **Tooltip** - For brief contextual hints
