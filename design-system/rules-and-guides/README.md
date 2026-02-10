# Design System Rules & Guides

> Comprehensive UI/UX guidelines for iCentral design and development.

---

## Quick Links

| Guide | Description |
|-------|-------------|
| [UX Principles](./ux-principles.md) | 31 Laws of UX + Nielsen 10 Heuristics |
| [Accessibility Standards](./accessibility-standards.md) | WCAG 2.1 AA requirements & ARIA patterns |
| [Dashboard Patterns](./dashboard-patterns.md) | Monitoring, control, and data-rich UI |
| [Interaction Patterns](./interaction-patterns.md) | Buttons, forms, navigation |
| [Layout Patterns](./layout-patterns.md) | Grids, spacing, hierarchy |
| [Color & Contrast](./color-and-contrast.md) | Color usage & accessibility |
| [Typography Guidelines](./typography-guidelines.md) | Type scale, readability |
| [Motion & Animation](./motion-and-animation.md) | Transitions, micro-interactions |

---

## Design Principles Summary

### 1. Clarity Over Cleverness
- Use established patterns (Jakob's Law)
- Clear visual hierarchy
- Obvious interactive elements

### 2. Minimize Cognitive Load
- Limit choices (Hick's Law: 3-5 options)
- Chunk information (Miller's Law: 5-9 items)
- Progressive disclosure

### 3. Speed & Responsiveness
- Response under 400ms (Doherty Threshold)
- Skeleton screens for loading
- Optimistic UI updates

### 4. Accessibility First
- WCAG 2.1 AA minimum
- 4.5:1 text contrast
- 44px touch targets
- Keyboard navigable

### 5. Consistency
- Use design tokens
- Follow component patterns
- Maintain spacing system

---

## Critical Numbers

| Metric | Value | Source |
|--------|-------|--------|
| Touch target | 44×44px minimum | Apple HIG |
| Text contrast | 4.5:1 minimum | WCAG 2.1 |
| UI contrast | 3:1 minimum | WCAG 2.1 |
| Response time | <400ms | Doherty Threshold |
| Choices per screen | 3-5 | Hick's Law |
| Items to remember | 5-9 | Miller's Law |
| Body text size | 14px minimum | Accessibility |
| Line length | 60-75 characters | Readability |
| Animation duration | <400ms | UX research |
| Focus outline | 2px minimum | WCAG 2.1 |

---

## iCentral Specific Guidelines

### Navigation Structure
- Nav rail: 64px width
- Header: 64px height
- Content area: 12-column grid

### Status Colors
| Status | Color | Usage |
|--------|-------|-------|
| Active/Online | Green #22C55E | Running zones, connected |
| Warning | Amber #F59E0B | Attention needed |
| Error/Offline | Red #EF4444 | Failed, disconnected |
| Idle | Gray #9CA3AF | Standby, inactive |
| Scheduled | Blue #3B82F6 | Upcoming events |

### Spacing Scale
- Base unit: 4px
- Component padding: 24px
- Card gaps: 24px
- Section gaps: 32px

---

## Design Checklist

Before shipping any design:

### Information Architecture
- [ ] Critical information above the fold
- [ ] Clear hierarchy (primary → secondary → tertiary)
- [ ] Progressive disclosure for complex data
- [ ] Consistent navigation patterns

### Visual Design
- [ ] Uses design system components
- [ ] Consistent spacing (4px grid)
- [ ] Clear typographic hierarchy
- [ ] Status colors used correctly

### Interaction Design
- [ ] Primary action obvious
- [ ] Destructive actions require confirmation
- [ ] Loading states for async operations
- [ ] Error states with recovery actions
- [ ] Empty states with CTAs

### Accessibility
- [ ] Text contrast ≥4.5:1
- [ ] UI component contrast ≥3:1
- [ ] Touch targets ≥44px
- [ ] Keyboard navigation works
- [ ] Focus states visible
- [ ] Screen reader tested
- [ ] Reduced motion supported

### Responsive Design
- [ ] Works on mobile (320px+)
- [ ] Critical actions visible on small screens
- [ ] Tables scroll or transform to cards
- [ ] Forms single-column on mobile

---

## Resources

### Research References
- Nielsen Norman Group: nngroup.com
- Laws of UX: lawsofux.com
- Baymard Institute: baymard.com
- A11y Project: a11yproject.com

### Design Systems
- Material Design 3: m3.material.io
- Apple HIG: developer.apple.com/design
- Microsoft Fluent: fluent2.microsoft.design

### Accessibility
- WCAG Quick Reference: w3.org/WAI/WCAG21/quickref
- Contrast Checker: webaim.org/resources/contrastchecker
- Color Blind Simulator: color-blindness.com/coblis-color-blindness-simulator

### Pattern Libraries
- Mobbin Analysis: ../mobbin-analysis/
- Component Patterns: ../patterns/

---

## Maintenance

This documentation should be updated when:
1. New components are added to the design system
2. Accessibility requirements change
3. New patterns emerge from user research
4. Platform guidelines are updated

Last updated: January 2025
Maintained by: Design Systems Team
