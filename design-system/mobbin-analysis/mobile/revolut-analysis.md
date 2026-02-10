# Revolut Mobile App Analysis

> **Source:** Mobbin iOS Screenshots (May 2025)  
> **Screens Analyzed:** 330+ of 656 (50%+ coverage)  
> **App Category:** Fintech Super-App (Banking, Crypto, Investments, Travel)

---

## Executive Summary

Revolut exemplifies modern fintech design—clean dark interfaces with strategic color accents, progressive disclosure for complex financial products, and gamified learning experiences. The app successfully manages extraordinary feature density (banking, crypto, stocks, travel, shopping) while maintaining navigation clarity through consistent patterns.

---

## 1. Core Design System

### Color Palette
| Usage | Color | Notes |
|-------|-------|-------|
| Background | Pure Black `#000000` | Premium feel, OLED-optimized |
| Surfaces | Dark Gray `#1C1C1E` | Card containers, modals |
| Primary CTA | White `#FFFFFF` | High contrast buttons |
| Accent - Purple | `#7B61FF` | Premium/upgrade features |
| Accent - Teal | `#00D9C5` | Success, positive values |
| Destructive | Red `#FF3B30` | Errors, warnings, negative |
| Crypto - Orange | `#F7931A` | Bitcoin branding |
| Child Theme | Purple `#8B5CF6` | <18 accounts |

### Typography
- **Large Titles:** 34px bold, left-aligned
- **Section Headers:** 22px semibold
- **Body Text:** 17px regular
- **Supporting Text:** 15px, muted gray
- **Numeric Data:** Tabular figures, right-aligned

### Spacing System
- Screen padding: 16px
- Card padding: 16px internal
- Section gaps: 24px
- List item height: 56px minimum
- Bottom sheet handle: Centered pill indicator

---

## 2. Navigation Patterns

### Bottom Tab Bar
```
[ Home ] [ Crypto ] [ Payments ] [ Hub ] [ Cards ]
   •                                         
```
- 5 persistent tabs with icons + labels
- Active state: White fill
- Inactive: Gray outline
- Badge support for notifications

### Screen Headers
- Back arrow (left) + Title (center) + Actions (right)
- Contextual actions: Bell, Star, Settings, Close
- Large titles collapse on scroll
- Transparent/blurred backgrounds common

### Modal Patterns
- **Bottom Sheet:** Draggable with pill indicator
- **Full Screen:** X button top-left
- **Confirmation:** Centered with icon + text + CTA

---

## 3. Onboarding & Authentication

### First-Run Experience
1. **Splash:** Logo + "Get Started" CTA
2. **Value Props:** Animated feature highlights
3. **Phone Input:** Country picker + number field
4. **Verification:** SMS code auto-read
5. **Profile Setup:** Name, DOB, address
6. **Revtag Creation:** Unique @username
7. **Biometric Setup:** Face ID prompt
8. **PIN Creation:** 6-digit with "Easy PIN" warning

### Login Patterns
- **Welcome Back:** Profile photo + name + passcode
- **Multi-Method:** Phone, Email, Google, Apple buttons
- **Biometric First:** Face ID prompt with passcode fallback
- **Device Verification:** Push notification to existing devices

### Identity Verification (KYC)
- Step-by-step wizard with progress indicator
- Photo capture with real-time feedback
- Error states: "Move closer," "Better lighting needed"
- Upload progress: Circular spinner with percentage
- Verification pending: Timeline of steps

---

## 4. Home Screen & Dashboard

### Account Balance Display
```
┌─────────────────────────────────────┐
│  Total                              │
│  £12,345.67              [Eye Icon] │
│  ▲ £234.12 today                    │
└─────────────────────────────────────┘
```
- Balance visibility toggle (privacy mode)
- Daily change with trend indicator
- Currency conversion on tap

### Cards Carousel
- Horizontal scroll with pagination dots
- Physical card representation (3D angle)
- Card type indicator (Metal, Virtual)
- Quick actions: Details, Freeze, Settings

### Product Grid
- Icon + Label + Optional badge
- "New" indicator for features
- Onboarding prompts for unused products
- Personalized based on usage

### Widget Customization
- Drag-to-reorder sections
- Add/remove widgets
- Reset to default option

---

## 5. Money Transfer & Payments

### Send Money Flow
1. **Recipient Selection:** Recent/Contacts/Search
2. **Amount Entry:** Large numeric display + currency
3. **Fee Breakdown:** Transparent pricing
4. **Review:** Summary with edit options
5. **Confirmation:** Biometric/PIN
6. **Success:** Animated checkmark + share option

### Recipient Bank Details Form
```
BIC / SWIFT Code  [____________]
Full Name         [____________]
```
- Field validation with inline errors
- Automatic BIC lookup from IBAN
- Save recipient toggle

### Scheduled Transfers
- Start date picker (calendar modal)
- Repeat frequency selector
- Fee preview for scheduled date
- Edit/Cancel options on confirmation

### Transaction List
- Grouped by date
- Merchant logo + name + amount
- Status indicators (Pending, Completed, Failed)
- Tap for full details

---

## 6. Card Management

### Card Types
| Type | Features | Visual |
|------|----------|--------|
| Standard | Basic banking | White/Black plastic |
| Plus | Priority support | Silver metal |
| Premium | Lounge access | Black metal |
| Metal | Concierge | Rose gold/Space gray |
| Virtual | Online only | Digital-only display |
| Disposable | Single use | Temporary card image |

### Card Customization
- Color picker with preview
- Label/nickname field
- Design tools (physical cards)
- Delivery address selection

### Card Controls
- **Freeze Toggle:** Instant lock/unlock
- **Spending Limits:** Daily/monthly caps
- **Security Settings:** Contactless, online, ATM
- **Location-Based:** Smart enable/disable

### CVV Security
- Hidden by default
- Reveal with biometric
- Auto-hide after 30 seconds

---

## 7. Crypto & Investments

### Crypto Dashboard
- Portfolio value with 24h change
- Holdings list with sparkline charts
- Quick buy/sell buttons
- Price alerts badge

### Asset Detail Page
```
┌─────────────────────────────────────┐
│          BTC                        │
│      $129,373.75                    │
│                                     │
│  [Price Chart with timeframe tabs]  │
│                                     │
│  Stats                              │
│  Market cap         US$1.94T        │
│  24h volume         US$26.83B       │
│                                     │
│  News        [See all →]            │
│  [Card] [Card]                      │
│                                     │
│  [ Buy ]                [•••]       │
└─────────────────────────────────────┘
```

### Trading Flow
1. **Asset Selection:** Search with filters
2. **Order Type:** Market/Limit
3. **Amount:** Slider or numeric input
4. **Recurring Option:** Schedule toggle
5. **Review:** Fees + total
6. **Execute:** Confirmation screen

### Investment Strategies
- **Spare Change:** Round-up purchases to invest
- **Recurring Buy:** Automated DCA
- **Take Profit/Stop Loss:** Automated exits
- **Multiplier Selection:** x1, x2, x3, x4, x5, x10 chips

### Learn & Earn
- Quiz-based education
- Multiple choice questions
- Progress indicators
- Crypto rewards for completion
- Retry encouragement modals

---

## 8. Shopping & Cashback

### Shops Marketplace
- Category tabs (Top Deals, Health, Electronics)
- Featured carousel with brand cards
- Cashback percentage badges
- Search with filters

### Cashback Flow
```
┌─────────────────────────────────────┐
│  [Logo]                   Samsung   │
│                                     │
│  2% cashback                        │
│                                     │
│  ① Accept cookies if prompted       │
│  ② Purchase within 30 minutes       │
│  ③ Pay with your Revolut Card       │
│                                     │
│  [Shops T&Cs apply]                 │
│                                     │
│  [ Shop with 2% cashback ]          │
└─────────────────────────────────────┘
```

### Subscription Management
- Merchant list with subscription detection
- Block/Unblock toggle
- Toast confirmation for actions
- Payment history per merchant

---

## 9. Travel Features

### eSIM
- Country/region selection
- Data package options
- Purchase flow
- Activation instructions

### Hotel Booking
- Search with dates
- Property cards
- Booking confirmation
- In-app management

### Lounge Access
- Airport search
- Pass display
- QR code for entry
- Visit history

### Multi-Currency
- Real-time exchange rates
- Currency conversion calculator
- Automatic spend currency detection
- Manual override option

---

## 10. Security & Settings

### Settings Architecture
```
Profile Section
├── Account (Verify your email)
├── Documents & statements
├── Learn
└── Inbox [1]

App Settings
├── Security
├── Notification settings
├── Appearance
└── New features

Footer
├── About us
└── Log out

Version 10.67
```

### Security Features
- Biometric authentication
- PIN/Passcode management
- Session management (active devices)
- 2FA configuration
- Privacy mode toggle

### Notification Controls
- Granular category toggles
- Push/Email/SMS options
- Marketing opt-out

---

## 11. Child Accounts (<18)

### Visual Differentiation
- Purple theme throughout
- "Junior" branding
- Age-appropriate illustrations

### Parental Features
- Allowance scheduling
- Spending challenges
- Real-time notifications
- Spending limits

### Educational
- Money lessons
- Savings goals
- Task-based rewards

---

## 12. Modal & Overlay Patterns

### Bottom Sheet Types
| Type | Usage | Features |
|------|-------|----------|
| Info | Feature explanation | Icon + text + CTA |
| Selection | Options list | Radio/checkbox items |
| Input | Forms | Fields + keyboard |
| Confirmation | Actions | Icon + message + buttons |

### Toast Notifications
- Bottom-positioned
- Auto-dismiss (3-5s)
- Action button optional
- Icon + message format

### Full-Screen Modals
- X button top-left corner
- Content centered
- Primary CTA bottom
- Back gesture supported

---

## 13. Loading & Progress States

### Skeleton Screens
- Gray shimmer rectangles
- Match expected layout
- Animate left-to-right

### Progress Indicators
- **Circular:** Upload/verification (with %)
- **Linear:** Multi-step processes
- **Spinner:** Quick operations
- **Pull-to-Refresh:** Native iOS style

### Empty States
- Centered illustration
- Explanatory headline
- Secondary description
- Action button if applicable

---

## 14. Error Handling

### Inline Errors
- Red text below field
- Icon indicator
- Clear error on edit

### Banner Errors
- Top of content area
- Red background
- Dismiss button
- Retry action

### Full-Screen Errors
- Illustration
- Error message
- Troubleshooting steps
- Contact support link

---

## 15. Gamification Elements

### Rewards System
- Total earned display
- Transaction history
- Reward breakdown
- Referral bonuses

### Challenges
- Progress bars
- Milestone indicators
- Completion animations
- Streak tracking

### Learning Incentives
- Quiz progress
- Correct answer feedback
- Retry encouragement
- Reward preview

---

## Key UX Patterns Summary

### What Works Exceptionally Well

1. **Progressive Disclosure**
   - Complex features revealed step-by-step
   - Information hierarchy respects user attention
   - Details available on demand

2. **Dark Mode Excellence**
   - True black saves battery on OLED
   - Strategic color use for hierarchy
   - High contrast for accessibility

3. **Trust Signals**
   - Fee transparency before actions
   - Confirmation for all transactions
   - Clear success/failure states

4. **Feature Density Management**
   - Tabbed navigation for categories
   - Search across all features
   - Personalized home screen

5. **Micro-Interactions**
   - Card flip animations
   - Balance reveal transitions
   - Success celebrations

### Areas for Consideration

1. **Feature Overload**
   - 50+ features can overwhelm new users
   - Discovery relies on exploration
   - Some features buried deep

2. **Legal Complexity**
   - Multiple T&C agreements
   - Regulatory disclosures
   - Risk warnings frequent

3. **Premium Upselling**
   - Upgrade prompts throughout
   - Feature gating visible
   - May feel aggressive

---

## Patterns to Adopt

| Pattern | Revolut Implementation | Design System Application |
|---------|----------------------|---------------------------|
| Bottom Sheets | Draggable, multi-purpose | Standardize sheet types |
| Numeric Entry | Large display, currency toggle | Financial input component |
| Verification | Step progress, error recovery | Identity flow patterns |
| Card Carousel | 3D representation, quick actions | Visual card components |
| Stats Display | Key-value with aligned numbers | Data table patterns |
| Quiz Interface | Multiple choice, progress, rewards | Gamified learning |
| Cashback Modal | Numbered instructions | Instructional overlays |
| Settings Groups | Categorized sections | Preference architecture |

---

## Metrics & Stats Observed

- **656** total screenshots captured
- **330+** analyzed (50%+ coverage)
- **50+** distinct feature flows
- **5** card tiers documented
- **20+** crypto currencies shown
- **3** travel feature categories
- **6** authentication methods

---

*Analysis completed: Mobile fintech patterns for super-app design with extensive feature coverage.*
