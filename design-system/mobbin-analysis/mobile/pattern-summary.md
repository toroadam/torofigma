# Mobile App Pattern Summary

> **Cross-App Synthesis:** 6 iOS Apps, 1,673+ Screens Analyzed (50%+ coverage each)  
> **Apps:** GO Club, Apple Maps, Fuse, Upwork, Airbnb, Revolut  
> **Categories:** Transportation, Navigation, Social, Freelance, Travel, Fintech

---

## Executive Summary

This analysis synthesizes patterns from 6 top-rated mobile applications spanning diverse categories. Despite vastly different purposes, consistent UX patterns emerge around navigation, information hierarchy, user trust, and conversion optimization. These patterns form a foundation for mobile-first design decisions.

---

## 1. Navigation Architecture

### Bottom Tab Bar (Universal)

All 6 apps use a bottom tab bar with 4-5 items:

| App | Tab Count | Pattern |
|-----|-----------|---------|
| GO Club | 4 | Home, Trips, Wallet, Account |
| Apple Maps | 5 | Explore, Guides, Transit, Me, Settings |
| Fuse | 4 | Home, Connect, Messages, Profile |
| Upwork | 5 | Search, Proposals, Messages, Contracts, Profile |
| Airbnb | 5 | Explore, Wishlists, Trips, Inbox, Profile |
| Revolut | 5 | Home, Crypto, Payments, Hub, Cards |

**Best Practices:**
- **Maximum 5 tabs** (thumb reachability)
- **Icon + Label** always (never icon-only)
- **Active State:** Filled icon + tint color
- **Badges** for notifications/counts
- **Safe area padding** at bottom

### Header Patterns

```
[Back] ─────── Title ─────── [Action]
```

| Element | Pattern | Notes |
|---------|---------|-------|
| Back | Arrow or X | Arrow for push, X for modal |
| Title | Centered | Collapses to small on scroll |
| Actions | 1-2 icons | Context-specific |
| Background | Transparent/Blur | Scrolls under content |

### Search Placement

| App | Search Position | Behavior |
|-----|-----------------|----------|
| GO Club | Top of home | Always visible |
| Apple Maps | Top, large | Expanding on focus |
| Airbnb | Top sticky bar | Filters alongside |
| Upwork | Below tabs | With filter chips |
| Revolut | Section-specific | In-context search |

---

## 2. Onboarding & Authentication

### Value Proposition Screens

All apps use 3-5 onboarding screens with:
- **Illustration/Animation** (top 60%)
- **Headline** (2-4 words, bold)
- **Description** (1-2 lines)
- **Pagination dots** (bottom)
- **Skip option** (top-right)

### Authentication Methods

| Method | GO Club | Apple Maps | Fuse | Upwork | Airbnb | Revolut |
|--------|---------|------------|------|--------|--------|---------|
| Email | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| Phone | ✓ | - | ✓ | - | ✓ | ✓ |
| Apple | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Google | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| Facebook | - | - | ✓ | - | ✓ | - |

**Best Practice:** Offer 2-3 social options + email/phone fallback

### Verification Patterns

1. **SMS OTP:** Auto-read capability, 4-6 digit codes
2. **Email Magic Link:** "Check your inbox" with resend option
3. **Biometric:** Face ID prompt with passcode fallback
4. **Identity (KYC):** Document upload with camera guidance

---

## 3. List & Card Patterns

### List Item Anatomy

```
┌────────────────────────────────────────┐
│ [Avatar] Title             [Accessory] │
│          Subtitle               Detail │
└────────────────────────────────────────┘
```

| Element | Size | Notes |
|---------|------|-------|
| Row Height | 56-72px | Touch target minimum |
| Avatar | 40-48px | Round or rounded square |
| Title | 17px semibold | 1 line, truncate |
| Subtitle | 15px regular | 1-2 lines, muted |
| Accessory | Arrow/Switch/Badge | Right-aligned |

### Card Types Observed

| Type | Apps Using | Purpose |
|------|------------|---------|
| Media Card | All 6 | Image + content overlay |
| Data Card | Revolut, Upwork | Stats/metrics display |
| Action Card | GO Club, Revolut | CTA-focused |
| Collection Card | Airbnb, Apple Maps | Grouped items |
| Profile Card | Fuse, Upwork | Person/entity summary |

### Card Best Practices

- **16px corner radius** (consistent)
- **16px internal padding**
- **Shadow or border** (light mode)
- **Elevated surface** (dark mode)
- **Tap feedback** (scale or highlight)

---

## 4. Forms & Input Patterns

### Text Input Fields

```
Label
┌─────────────────────────────────┐
│ Placeholder text...             │
└─────────────────────────────────┘
Helper text or error message
```

| State | Border | Label | Helper |
|-------|--------|-------|--------|
| Default | Gray | Gray | Hidden |
| Focused | Brand | Brand | Optional |
| Filled | Gray | Small/floating | Hidden |
| Error | Red | Red | Red text |
| Disabled | Light gray | Gray | N/A |

### Input Types by Category

| Input | Pattern | Apps |
|-------|---------|------|
| Phone | Country picker + number | All except Apple Maps |
| Date | Calendar modal | All 6 |
| Amount | Large numeric + currency | GO Club, Revolut, Airbnb |
| Location | Map + search | Apple Maps, Airbnb, Upwork |
| Selection | Radio/Checkbox list | All 6 |
| Multi-select | Chips/tags | Upwork, Airbnb |

### Keyboard Optimization

- **Numeric pad** for amounts, codes
- **Email keyboard** with @ and .com
- **Phone keyboard** with +
- **Return key** contextual (Next, Go, Done)

---

## 5. Filtering & Sorting

### Filter Architecture

| Pattern | Example Apps | Best For |
|---------|--------------|----------|
| Top Bar Chips | Airbnb, Upwork | Quick toggles |
| Bottom Sheet | All 6 | Multiple criteria |
| Full Screen | Airbnb | Complex filters |
| Inline Dropdowns | Upwork | Per-column sorting |

### Filter Chip States

```
[ Category ▼ ]  [ Active Filter ✕ ]  [ + More ]
   Default          Applied            Expand
```

- **Default:** Outline style
- **Active:** Filled + close icon
- **Expandable:** Shows filter count

### Sort Options

Common sort orders across apps:
1. Relevance / Best Match
2. Date (Newest/Oldest)
3. Price (Low-High/High-Low)
4. Rating (Highest first)
5. Distance (Nearest first)

---

## 6. Map Integration

### Map Usage by App

| App | Map Purpose | Interaction Level |
|-----|-------------|-------------------|
| Apple Maps | Primary | Full featured |
| Airbnb | Listing discovery | Search + browse |
| GO Club | Booking pickup | Location selection |
| Fuse | Profile discovery | Proximity view |
| Upwork | Freelancer location | Display only |
| Revolut | ATM/Lounge finder | Points of interest |

### Map UI Patterns

- **Floating search bar** (top)
- **Map controls** (right side: compass, zoom, location)
- **Bottom sheet** for details (draggable)
- **Clustered markers** at zoom out
- **Custom markers** with brand styling
- **Route overlay** for directions

---

## 7. Booking & Transaction Flows

### Multi-Step Process Pattern

```
Step 1 → Step 2 → Step 3 → Review → Confirm → Success
```

| App | Flow | Steps |
|-----|------|-------|
| GO Club | Ride booking | 4 steps |
| Airbnb | Reservation | 5 steps |
| Upwork | Proposal | 6 steps |
| Revolut | Transfer | 5 steps |

### Progress Indication

| Type | Usage | Visual |
|------|-------|--------|
| Step dots | 3-5 steps | ● ○ ○ ○ ○ |
| Progress bar | Linear flow | █████░░░░░ |
| Numbered steps | Complex flow | 1 → 2 → 3 |
| Checklist | Requirements | ✓ ✓ ○ ○ |

### Review Screen Pattern

```
┌─────────────────────────────────────┐
│  Order Summary                      │
│  ─────────────────────────────────  │
│  Item 1                    $XX.XX   │
│  Item 2                    $XX.XX   │
│  ─────────────────────────────────  │
│  Subtotal                  $XX.XX   │
│  Fees                       $X.XX   │
│  ─────────────────────────────────  │
│  Total                     $XX.XX   │
│                                     │
│  [ Confirm & Pay ]                  │
└─────────────────────────────────────┘
```

### Success States

All apps use:
- **Animated checkmark** or celebration
- **Summary of completed action**
- **Share option** if applicable
- **Next steps** or related actions
- **Return to home** CTA

---

## 8. Messaging & Communication

### Inbox Architecture

| App | Thread Style | Features |
|-----|--------------|----------|
| Airbnb | Host-Guest | Booking context |
| Upwork | Client-Freelancer | Proposal integration |
| Fuse | Match-based | Ice breakers |
| Revolut | Support | Bot + human |

### Message Bubble Patterns

```
          ┌──────────────────┐
          │ Their message    │ ← Gray/Light
          └──────────────────┘
                        12:34

┌──────────────────┐
│ Your message     │ ← Brand color
└──────────────────┘
12:35 ✓✓
```

| Element | Sent | Received |
|---------|------|----------|
| Background | Brand color | Gray |
| Alignment | Right | Left |
| Timestamp | Below, right | Below, left |
| Read receipt | Checkmarks | None |

### Rich Message Types

- **Image attachments** with preview
- **Document files** with icon + name
- **Location pins** with mini-map
- **Quick replies** as chips
- **System messages** centered, muted

---

## 9. Profile & Settings

### Profile Structure

```
┌─────────────────────────────────────┐
│        [ Avatar ]                   │
│        Name                         │
│        @username or email           │
│        [ Edit Profile ]             │
│─────────────────────────────────────│
│  Account Settings                   │
│  ├── Personal Info                  │
│  ├── Security                       │
│  └── Notifications                  │
│─────────────────────────────────────│
│  Preferences                        │
│  ├── Language                       │
│  ├── Currency                       │
│  └── Appearance                     │
│─────────────────────────────────────│
│  Support                            │
│  ├── Help Center                    │
│  ├── Contact Us                     │
│  └── About                          │
│─────────────────────────────────────│
│  [ Log Out ]                        │
│                                     │
│  Version 1.2.3                      │
└─────────────────────────────────────┘
```

### Settings Grouping

| Group | Common Items |
|-------|--------------|
| Account | Profile, verification, payment |
| Security | Password, 2FA, biometrics |
| Notifications | Push, email, marketing |
| Preferences | Language, currency, theme |
| Privacy | Data, permissions, visibility |
| Support | Help, contact, legal |

### Toggle Patterns

- **Switch** for on/off states
- **Checkmark list** for multi-select
- **Radio list** for single select
- **Inline value** for display-only

---

## 10. Empty & Error States

### Empty State Pattern

```
┌─────────────────────────────────────┐
│                                     │
│        [Illustration]               │
│                                     │
│        No items yet                 │
│                                     │
│   Start by adding your first item   │
│                                     │
│        [ Add Item ]                 │
│                                     │
└─────────────────────────────────────┘
```

### Empty State Variations

| Type | Illustration | Message | CTA |
|------|--------------|---------|-----|
| First use | Welcoming | "Get started..." | Add/Create |
| No results | Search-related | "Try different..." | Clear filters |
| No access | Lock/permission | "You need to..." | Enable/Upgrade |
| Offline | Cloud/connection | "Connect to..." | Retry |

### Error State Patterns

| Severity | Visual | Behavior |
|----------|--------|----------|
| Inline | Red text below field | On blur/submit |
| Banner | Top of content | Dismissible |
| Toast | Bottom overlay | Auto-dismiss |
| Modal | Centered dialog | Requires action |
| Full screen | Illustration + message | Retry CTA |

---

## 11. Loading Patterns

### Skeleton Screens (Preferred)

All 6 apps use skeleton loading over spinners:

```
┌─────────────────────────────────────┐
│ ████████████████████████████  ████  │
│ ██████████████████  ████████████    │
│                                     │
│ ┌───────┐ ████████████████████████  │
│ │░░░░░░░│ ██████████████            │
│ └───────┘                           │
└─────────────────────────────────────┘
```

### Loading State Types

| Type | Usage | Duration |
|------|-------|----------|
| Skeleton | Initial load | 1-3s |
| Spinner | Actions | <1s |
| Progress bar | Uploads | Variable |
| Pull-to-refresh | List refresh | 1-2s |
| Infinite scroll | Pagination | 0.5-1s |

### Best Practices

- **Match expected layout** with skeletons
- **Animate shimmer** left-to-right
- **Show progress** for uploads >3s
- **Cancel option** for long operations

---

## 12. Accessibility Patterns

### Common Implementations

| Pattern | Apps Using | Implementation |
|---------|------------|----------------|
| Dynamic Type | All 6 | System font scaling |
| VoiceOver | All 6 | Semantic labels |
| Reduce Motion | All 6 | Simplified animations |
| High Contrast | Revolut, Apple | Increased borders |
| Haptic Feedback | All 6 | Success/error vibrations |

### Touch Targets

- **Minimum 44x44pt** (Apple HIG)
- **48x48dp equivalent** (Material)
- **Generous spacing** between targets
- **Expanded hit areas** for icons

### Color & Contrast

| Use | Ratio Required | Apps Meeting |
|-----|----------------|--------------|
| Body text | 4.5:1 | All 6 |
| Large text | 3:1 | All 6 |
| UI controls | 3:1 | 5/6 |
| Graphics | 3:1 | 4/6 |

---

## 13. Micro-Interactions

### Animation Timing

| Interaction | Duration | Easing |
|-------------|----------|--------|
| Button tap | 100ms | ease-out |
| Screen transition | 300ms | ease-in-out |
| Modal open | 250ms | spring |
| Toast appear | 200ms | ease-out |
| Pull-to-refresh | 400ms | spring |

### Haptic Patterns

| Event | Haptic Type | Apps Using |
|-------|-------------|------------|
| Button tap | Light impact | All 6 |
| Success | Success notification | All 6 |
| Error | Error notification | All 6 |
| Selection | Selection changed | 5/6 |
| Warning | Warning notification | 4/6 |

### Gesture Support

| Gesture | Usage | Apps |
|---------|-------|------|
| Pull-to-refresh | List refresh | All 6 |
| Swipe-to-dismiss | Modals | All 6 |
| Swipe actions | List items | 5/6 |
| Pinch-to-zoom | Maps, images | 4/6 |
| Long press | Context menu | All 6 |

---

## 14. Dark Mode Implementation

### Apps with Dark Mode

| App | Default | Dark Mode | System Match |
|-----|---------|-----------|--------------|
| GO Club | Light | Yes | Yes |
| Apple Maps | Light | Yes | Yes |
| Fuse | Light | Yes | Yes |
| Upwork | Light | Yes | Yes |
| Airbnb | Light | Yes | Yes |
| Revolut | Dark | N/A (always dark) | No |

### Dark Mode Color Shifts

| Element | Light | Dark |
|---------|-------|------|
| Background | White | #000000 or #1C1C1E |
| Surface | Gray-50 | #2C2C2E |
| Primary Text | Gray-900 | White |
| Secondary Text | Gray-600 | Gray-400 |
| Borders | Gray-200 | Gray-700 |
| Elevation | Shadow | Lighter surface |

---

## 15. Conversion Optimization

### CTA Patterns

| Position | Usage | Effectiveness |
|----------|-------|---------------|
| Sticky bottom | Primary action | Highest |
| Inline | Secondary actions | Medium |
| Floating | Context-specific | High for FAB |
| Header | Quick actions | Medium |

### Trust Signals

All high-conversion apps include:
- **Reviews/ratings** visible
- **Verification badges** for users
- **Price transparency** before commit
- **Cancellation policies** upfront
- **Secure payment** indicators
- **Support availability** shown

### Friction Reduction

| Technique | Apps Using | Impact |
|-----------|------------|--------|
| Apple Pay | All 6 | Checkout speed |
| Saved cards | 5/6 | Repeat purchase |
| Auto-fill | All 6 | Form completion |
| Remember me | All 6 | Return visits |
| Guest checkout | 4/6 | New user conversion |

---

## Pattern Adoption Matrix

### High Priority (All 6 apps use)

| Pattern | Implementation |
|---------|----------------|
| Bottom tab navigation | 4-5 tabs, icon + label |
| Skeleton loading | Shape-matched placeholders |
| Pull-to-refresh | Native iOS style |
| Bottom sheet modals | Draggable with handle |
| System font scaling | Dynamic Type support |

### Medium Priority (4-5 apps use)

| Pattern | Implementation |
|---------|----------------|
| Swipe actions | Delete, archive, etc. |
| Filter chips | Quick toggles |
| Progress indicators | Multi-step flows |
| Haptic feedback | Success/error |
| Floating CTAs | Primary actions |

### Consider (2-3 apps use)

| Pattern | Implementation |
|---------|----------------|
| Gamification | Points, badges |
| Social features | Sharing, following |
| Personalization | Home customization |
| Voice input | Search enhancement |

---

## Key Takeaways

1. **Navigation is standardized** - Bottom tabs are universal; don't reinvent

2. **Skeleton > Spinner** - Every app uses skeleton loading for perceived speed

3. **Bottom sheets dominate** - Primary pattern for contextual UI

4. **Accessibility is baseline** - All apps support VoiceOver, Dynamic Type

5. **Dark mode expected** - Either default (Revolut) or system-matched

6. **Progressive disclosure** - Complex features revealed step-by-step

7. **Trust through transparency** - Fees, policies, reviews always visible

8. **Micro-interactions matter** - Haptics and animations are universal

---

*Summary compiled from 1,673+ screenshots across 6 iOS applications, 50%+ coverage per app.*
