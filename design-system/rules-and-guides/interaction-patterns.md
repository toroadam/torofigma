# Interaction Patterns

> Guidelines for buttons, forms, navigation, and user interactions in iCentral.

---

## Table of Contents
1. [Buttons](#buttons)
2. [Form Controls](#form-controls)
3. [Selection Controls](#selection-controls)
4. [Navigation](#navigation)
5. [Feedback & Notifications](#feedback--notifications)
6. [Gestures & Shortcuts](#gestures--shortcuts)

---

## Buttons

### Button Hierarchy

| Type | Usage | Visual |
|------|-------|--------|
| **Primary** | Main action per view (1 max) | Filled, brand color |
| **Secondary** | Alternative actions | Outlined |
| **Tertiary** | Cancel, back, minor actions | Text only |
| **Destructive** | Delete, stop, remove | Red filled/outlined |
| **Ghost** | Toolbar, icon-only | Transparent bg |

### Button Anatomy

```
┌─────────────────────────────────┐
│  [Icon]  Label  [Icon]          │
│                                 │
│  ├─ 12px padding ─┤            │
│  Height: 40px (default)         │
│  Min width: 64px                │
└─────────────────────────────────┘

Sizes:
- Small: 32px height, 12px font
- Medium: 40px height, 14px font (default)
- Large: 48px height, 16px font
```

### Button States

| State | Visual Treatment |
|-------|------------------|
| Default | Base colors |
| Hover | 8% darker/lighter |
| Focus | 2px outline offset 2px |
| Active/Pressed | 12% darker |
| Loading | Spinner replaces icon, disabled |
| Disabled | 40% opacity, cursor: not-allowed |

```
Default    Hover      Focus      Active     Loading    Disabled
┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐
│ Save │ → │ Save │ → │ Save │ → │ Save │ → │ ○... │ → │ Save │
└──────┘   └──────┘   └──────┘   └──────┘   └──────┘   └──────┘
  Blue     Dk Blue    +Outline   Dkr Blue   +Spinner   Faded
```

### Icon Buttons

```
┌─────┐    Icon only buttons:
│  ⚙  │    - 40x40px minimum (touch target)
└─────┘    - Always include aria-label
           - Tooltip on hover (desktop)
           - Consider adding visible label on mobile
```

### Button Groups

```
Segmented Control:
┌─────────┬─────────┬─────────┐
│  Day    │  Week   │  Month  │
└─────────┴─────────┴─────────┘
     ▔▔▔▔▔▔
     Active

Split Button:
┌────────────────┬───┐
│    Export      │ ▼ │
└────────────────┴───┘
```

---

## Form Controls

### Text Input

```
Default:
┌─────────────────────────────────────────┐
│ Label                                   │
│ ┌─────────────────────────────────────┐ │
│ │ Placeholder text                    │ │
│ └─────────────────────────────────────┘ │
│ Helper text                             │
└─────────────────────────────────────────┘

Focused:
┌─────────────────────────────────────────┐
│ Label                                   │
│ ┌─────────────────────────────────────┐ │
│ │ User input                          │ │
│ └─────────────────────────────────────┘ │
│         2px border, brand color         │
└─────────────────────────────────────────┘

Error:
┌─────────────────────────────────────────┐
│ Label                                   │
│ ┌─────────────────────────────────────┐ │
│ │ Invalid input                       │ │
│ └─────────────────────────────────────┘ │
│ ⚠ Error message (red)                  │
└─────────────────────────────────────────┘
```

### Input Specifications

| Property | Value |
|----------|-------|
| Height | 40px (default), 48px (large) |
| Padding | 12px horizontal |
| Border | 1px solid gray-300 |
| Border (focus) | 2px solid brand |
| Border (error) | 2px solid red-500 |
| Border radius | 6-8px |
| Label size | 14px, semi-bold |
| Input size | 16px (prevents iOS zoom) |
| Helper/Error | 12px |

### Input Types

| Type | Features |
|------|----------|
| Text | Standard, optional icon left/right |
| Password | Toggle visibility, strength indicator |
| Number | Increment/decrement, min/max validation |
| Search | Search icon, clear button, autocomplete |
| Textarea | Resizable, character count |
| Date/Time | Calendar picker, format mask |

### Input with Addons

```
With Prefix:
┌─────────────────────────────────────────┐
│ ┌──────┬────────────────────────────┐  │
│ │  $   │  Amount                    │  │
│ └──────┴────────────────────────────┘  │
└─────────────────────────────────────────┘

With Suffix:
┌─────────────────────────────────────────┐
│ ┌────────────────────────────┬──────┐  │
│ │  Volume                    │  gal │  │
│ └────────────────────────────┴──────┘  │
└─────────────────────────────────────────┘

With Button:
┌─────────────────────────────────────────┐
│ ┌────────────────────────┬──────────┐  │
│ │  Email address         │ Subscribe│  │
│ └────────────────────────┴──────────┘  │
└─────────────────────────────────────────┘
```

### Select / Dropdown

```
Closed:
┌────────────────────────────────────┐
│ Select an option                 ▼ │
└────────────────────────────────────┘

Open:
┌────────────────────────────────────┐
│ Select an option                 ▲ │
├────────────────────────────────────┤
│   Option 1                         │
│ ● Option 2 (selected)              │
│   Option 3                         │
│   ─────────────                    │
│   Option Group                     │
│     Option 4                       │
│     Option 5                       │
└────────────────────────────────────┘

Max height: 300px (scroll beyond)
Item height: 40px
Support: Keyboard nav, typeahead search
```

### Combobox (Select + Search)

```
┌────────────────────────────────────┐
│ 🔍 Search zones...                 │
├────────────────────────────────────┤
│   ✓ Zone 1 - North Field          │
│   ✓ Zone 2 - South Basin          │
│     Zone 3 - East Reservoir       │
│     Zone 4 - West Canal           │
├────────────────────────────────────┤
│ 2 selected                [Clear] │
└────────────────────────────────────┘

Use when:
- >7 options
- Multi-select needed
- Options need filtering
```

---

## Selection Controls

### Checkbox

```
┌─────────────────────────────────────┐
│ ☐  Unchecked label                  │
│ ☑  Checked label                    │
│ ☒  Indeterminate (parent)           │
│ ☐  Disabled label (muted)           │
└─────────────────────────────────────┘

Specifications:
- Box size: 18-20px
- Touch target: 44px (with label)
- Spacing: 12px between box and label
- Group spacing: 12px between items
```

### Radio Button

```
┌─────────────────────────────────────┐
│ ○  Option A                         │
│ ●  Option B (selected)              │
│ ○  Option C                         │
└─────────────────────────────────────┘

Use radio when:
- 2-5 mutually exclusive options
- User must see all options
- Selection is required
```

### Toggle / Switch

```
OFF:                    ON:
┌──────────────┐        ┌──────────────┐
│ ○          │        │          ● │
└──────────────┘        └──────────────┘
 Gray                    Brand color

Size: 44px × 24px (track)
Knob: 20px diameter

Always pair with label:
┌────────────────────────────────────────┐
│ Enable notifications   ┌───────────┐  │
│                        │       ●  │  │
│                        └───────────┘  │
└────────────────────────────────────────┘
```

### Toggle vs Checkbox

| Use Toggle | Use Checkbox |
|------------|--------------|
| On/off settings | Multi-select lists |
| Immediate effect | Requires form submit |
| Binary choice | Part of a group |
| Prominent control | Compact display |

---

## Navigation

### Link Styles

```
Default:     Brand color, underline on hover
Visited:     Purple variant (optional)
Active:      Darker shade
Disabled:    Gray, cursor: not-allowed

Inline link:   This is a [text link] in a sentence.
Standalone:    [View all zones →]
Navigation:    Dashboard | Flows | Settings
```

### Breadcrumbs

```
┌─────────────────────────────────────────────────┐
│ Dashboard  /  Flows  /  Retrieve  /  Zone 3    │
└─────────────────────────────────────────────────┘
                                    ↑ Current (not linked)

- Max 4-5 levels visible
- Truncate with "..." if needed
- Show full path in tooltip
- Separator: "/" or "›"
```

### Tabs

```
┌─────────────────────────────────────────────────┐
│  Overview     History     Settings     Logs    │
│  ▔▔▔▔▔▔▔▔                                      │
│  (active)                                       │
└─────────────────────────────────────────────────┘

Active: Bold + underline (2-3px)
Hover: Background highlight
Focus: Outline
Keyboard: Arrow keys to switch

Tab Panel:
- aria-labelledby points to tab
- Hidden tabs: display: none or inert
- Preserve scroll position when switching
```

### Pagination

```
Standard:
┌─────────────────────────────────────────────────┐
│  ‹ Previous    1  2  [3]  4  5  ...  20  Next › │
└─────────────────────────────────────────────────┘

Compact:
┌─────────────────────────────────────────────────┐
│  ‹  Page 3 of 20  ›                             │
└─────────────────────────────────────────────────┘

Load More:
┌─────────────────────────────────────────────────┐
│  Showing 30 of 150 results                      │
│           [Load More]                           │
└─────────────────────────────────────────────────┘
```

---

## Feedback & Notifications

### Toast Notifications

```
┌──────────────────────────────────────────┐
│ ✓  Zone activated successfully    [✕]   │
└──────────────────────────────────────────┘

Position: Top-right or bottom-center
Duration: 3-5 seconds (auto-dismiss)
Actions: Undo, Dismiss
Max visible: 3 stacked

Types:
- Success (green): ✓ Completed action
- Error (red): ✕ Failed action
- Warning (amber): ⚠ Needs attention
- Info (blue): ℹ Informational
```

### Inline Alerts

```
┌──────────────────────────────────────────────────┐
│ ℹ  Scheduled maintenance tonight 10pm-12am      │
│    Some features may be unavailable.     [✕]    │
└──────────────────────────────────────────────────┘

Use for:
- Page-level messages
- Form validation summaries
- Feature announcements
- System status
```

### Progress Indicators

```
Linear (determinate):
┌────────────────────────────────────────────┐
│ Uploading... 65%                           │
│ ████████████████████░░░░░░░░░░░░           │
└────────────────────────────────────────────┘

Linear (indeterminate):
┌────────────────────────────────────────────┐
│ Processing...                              │
│ ░░░████░░░░░░░░░████░░░░ (animated)        │
└────────────────────────────────────────────┘

Circular:
   ╭───╮
  ╱     ╲   Use for:
 │   ○   │  - Button loading
  ╲     ╱   - Small areas
   ╰───╯    - Unknown duration

Steps:
  ●─────●─────○─────○
  1     2     3     4
Done  Active Upcoming
```

### Confirmation Dialogs

```
┌──────────────────────────────────────────────────┐
│                                              ✕   │
│    Delete Zone 3?                               │
│                                                  │
│    This will permanently remove Zone 3 and all  │
│    associated history. This cannot be undone.    │
│                                                  │
│              [Cancel]    [Delete Zone]          │
└──────────────────────────────────────────────────┘

Requirements:
- Clear title stating action
- Description of consequences
- Cancel always available
- Destructive action styled red
- Focus trap when open
- Escape to close (cancel)
```

---

## Gestures & Shortcuts

### Keyboard Shortcuts

| Context | Shortcut | Action |
|---------|----------|--------|
| Global | `?` | Show shortcuts help |
| Global | `/` | Focus search |
| Global | `Esc` | Close modal/dropdown |
| Navigation | `G then H` | Go to Home |
| Navigation | `G then F` | Go to Flows |
| Table | `J` / `K` | Next/previous row |
| Table | `Enter` | Open selected |
| Form | `Ctrl+Enter` | Submit form |
| Form | `Tab` | Next field |
| Form | `Shift+Tab` | Previous field |

### Focus Management

```
Tab Order:
1. Skip to main content link
2. Navigation
3. Main content (top to bottom, left to right)
4. Modals trap focus

Focus Visible:
- 2px outline minimum
- Offset 2px from element
- High contrast color
- Never rely on color alone

Focus Trap (Modals):
- Tab cycles within modal
- First focusable element on open
- Return focus on close
```

### Touch Gestures (Mobile)

| Gesture | Action |
|---------|--------|
| Tap | Select, activate |
| Long press | Context menu |
| Swipe left | Delete/archive |
| Swipe right | Quick action |
| Pull down | Refresh |
| Pinch | Zoom (maps/charts) |

---

## iCentral Specific Patterns

### Control Panel Interactions

```
Zone Control:
┌────────────────────────────────────────────────┐
│ Zone 3 - East Reservoir                        │
│ ● Active                                       │
│                                                │
│  ┌──────────────────────────────────┐         │
│  │   OFF         ███ ON ███        │         │
│  └──────────────────────────────────┘         │
│                                                │
│  Flow Rate: [────────●───] 75%                │
│                                                │
│  [View History]  [Configure]  [⏹ Stop]       │
└────────────────────────────────────────────────┘

Interaction flow:
1. Toggle → Instant visual feedback
2. Confirm if destructive (Stop)
3. Show loading state
4. Success/error toast
5. Update all related data
```

### Quick Actions Pattern

```
┌────────────────────────────────────┐
│ Quick Actions                      │
├────────────────────────────────────┤
│ [▶ Start All Zones]               │
│ [⏹ Stop All Zones]                │  ← Requires confirm
│ [📋 View Schedule]                │
│ [📊 Export Report]                │
└────────────────────────────────────┘
```

### Interaction Checklist

- [ ] All interactive elements have visible focus states
- [ ] Buttons show loading state during async operations
- [ ] Destructive actions require confirmation
- [ ] Form validation shows inline errors
- [ ] Success/error feedback appears within 300ms
- [ ] Keyboard shortcuts documented and consistent
- [ ] Touch targets are minimum 44×44px
- [ ] Tab order follows visual order
