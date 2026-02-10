# Motion & Animation Guidelines

> Transitions, micro-interactions, and animation standards for iCentral.

---

## Table of Contents
1. [Principles](#principles)
2. [Timing & Easing](#timing--easing)
3. [Common Patterns](#common-patterns)
4. [Micro-interactions](#micro-interactions)
5. [Loading States](#loading-states)
6. [Accessibility](#accessibility)

---

## Principles

### Why Motion Matters

1. **Provides feedback** - Confirms user actions
2. **Shows relationships** - Connects cause and effect
3. **Guides attention** - Directs focus to important changes
4. **Creates continuity** - Smooths transitions between states
5. **Adds personality** - Makes interface feel alive

### Motion Principles

| Principle | Description | Example |
|-----------|-------------|---------|
| **Purposeful** | Every animation has a reason | Button loading state |
| **Fast** | Users shouldn't wait for animations | <400ms for most |
| **Natural** | Mimics real-world physics | Easing, not linear |
| **Consistent** | Same actions = same animations | All modals fade in |

### What NOT to Animate

```
❌ Don't animate:
- Text content changes (jarring)
- Critical error messages (must be instant)
- High-frequency updates (performance)
- User's content/work (distracting)

✓ Do animate:
- State changes (hover, active)
- Revealing new content
- Navigation transitions
- Feedback indicators
```

---

## Timing & Easing

### Duration Scale

| Token | Duration | Use Case |
|-------|----------|----------|
| instant | 0ms | Immediate state change |
| fast | 100ms | Hover states, highlights |
| normal | 200ms | Most transitions |
| moderate | 300ms | Expanding content |
| slow | 400ms | Complex transitions |
| deliberate | 500ms | Page transitions |

### The 400ms Rule

```
Doherty Threshold: Response time < 400ms
keeps users in "flow state"

┌──────────────────────────────────────────────────┐
│ 0-100ms    │ Instant. Feels like direct control │
│ 100-300ms  │ Optimal. Smooth and responsive     │
│ 300-400ms  │ Acceptable. Still feels connected  │
│ 400-1000ms │ Noticeable delay. Show feedback    │
│ >1000ms    │ Show progress indicator            │
└──────────────────────────────────────────────────┘
```

### Easing Functions

```
Standard Easing Curves:

ease-out (Decelerate) ─── Default for entrances
╭───────────╮
│    ╱──────│  Fast start, slow end
│   ╱       │  Use: Elements appearing
│  ╱        │
│ ╱         │
╰───────────╯

ease-in (Accelerate) ─── Default for exits
╭───────────╮
│         ╱ │  Slow start, fast end
│        ╱  │  Use: Elements disappearing
│    ───╱   │
│           │
╰───────────╯

ease-in-out (Standard) ─── For moving elements
╭───────────╮
│     ╱─╲   │  Slow start and end
│    ╱   ╲  │  Use: Position changes
│   ╱     ╲ │
│           │
╰───────────╯

linear ─── Avoid for UI animations
╭───────────╮
│       ╱   │  Constant speed
│     ╱     │  Use: Only for progress bars,
│   ╱       │  opacity fades on loaders
│ ╱         │
╰───────────╯
```

### CSS Timing Functions

```css
:root {
  /* Durations */
  --duration-instant: 0ms;
  --duration-fast: 100ms;
  --duration-normal: 200ms;
  --duration-moderate: 300ms;
  --duration-slow: 400ms;
  
  /* Easing */
  --ease-out: cubic-bezier(0.0, 0.0, 0.2, 1);
  --ease-in: cubic-bezier(0.4, 0.0, 1, 1);
  --ease-in-out: cubic-bezier(0.4, 0.0, 0.2, 1);
  --ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

---

## Common Patterns

### Fade

```
Fade In (Entrance):
Duration: 200ms
Easing: ease-out
Properties: opacity 0 → 1

Fade Out (Exit):
Duration: 150ms (faster exit)
Easing: ease-in
Properties: opacity 1 → 0

CSS:
.fade-enter { 
  opacity: 0;
  transition: opacity 200ms ease-out;
}
.fade-enter-active { opacity: 1; }
.fade-exit { 
  opacity: 1;
  transition: opacity 150ms ease-in;
}
.fade-exit-active { opacity: 0; }
```

### Slide

```
Slide In from Right (Drawer/Panel):
┌────────────────────────────┐
│                       ┌────│──┐
│                       │ Pan│el│
│                       │    │  │
│                       └────│──┘
└────────────────────────────┘
   ────────────────────────→

Duration: 300ms
Easing: ease-out
Properties: transform translateX(100%) → translateX(0)

Slide In from Bottom (Sheet):
Duration: 300ms
Easing: ease-out
Properties: transform translateY(100%) → translateY(0)
```

### Scale

```
Scale In (Modal, Dropdown):
Duration: 200ms
Easing: ease-out
Properties: 
  - opacity 0 → 1
  - transform scale(0.95) → scale(1)

Origin: Center for modals, top-left for dropdowns

CSS:
.modal-enter {
  opacity: 0;
  transform: scale(0.95);
  transition: opacity 200ms ease-out, 
              transform 200ms ease-out;
}
.modal-enter-active {
  opacity: 1;
  transform: scale(1);
}
```

### Expand/Collapse

```
Accordion Expand:
┌────────────────────────┐
│ Header                ▼│
└────────────────────────┘
          ↓
┌────────────────────────┐
│ Header                ▲│
├────────────────────────┤
│                        │
│ Content                │
│                        │
└────────────────────────┘

Duration: 300ms
Easing: ease-in-out
Properties: 
  - height 0 → auto (or max-height)
  - opacity 0 → 1 (content)

CSS:
.expand-content {
  overflow: hidden;
  transition: max-height 300ms ease-in-out;
}
.collapsed { max-height: 0; }
.expanded { max-height: 500px; }
```

---

## Micro-interactions

### Button States

```
Hover:
┌──────────┐    ┌──────────┐
│  Button  │ →  │  Button  │  Background darkens
└──────────┘    └──────────┘  Duration: 100ms
                              Easing: ease-out

Press (Active):
┌──────────┐    ┌──────────┐
│  Button  │ →  │  Button  │  Slight scale down
└──────────┘    └──────────┘  transform: scale(0.98)
                              Duration: 50ms

Loading:
┌──────────┐    ┌──────────┐
│  Button  │ →  │  ○ ...   │  Replace label with spinner
└──────────┘    └──────────┘  Duration: 100ms
```

### Toggle Switch

```
Off → On:
┌──────────────┐    ┌──────────────┐
│ ○          │ →  │          ● │
└──────────────┘    └──────────────┘

Knob movement: 200ms ease-out
Color change: 200ms ease-out
Subtle bounce: cubic-bezier(0.34, 1.56, 0.64, 1)
```

### Input Focus

```
Default → Focused:
┌────────────────────────┐    ┌────────────────────────┐
│                        │ →  │                        │
└────────────────────────┘    └────────────────────────┘
 Gray border                   Blue border (2px)

Duration: 100ms
Properties: border-color, box-shadow (ring)
```

### Checkbox

```
Unchecked → Checked:
☐ → ☑

Animation sequence:
1. Box fill (50ms)
2. Checkmark draw (150ms, ease-out)
   Path animation: stroke-dashoffset

SVG checkmark path animation for "drawn" effect.
```

### Toast Notification

```
Entry (from top-right):
Duration: 300ms
Easing: ease-out
Properties: 
  - transform translateY(-100%) → translateY(0)
  - opacity 0 → 1

Exit:
Duration: 200ms
Easing: ease-in
Properties:
  - opacity 1 → 0
  - transform translateX(100%)
```

---

## Loading States

### Spinner

```
     ╭───╮
    ╱ ●   ╲
   │       │
    ╲     ╱
     ╰───╯

Animation: rotate 360deg
Duration: 1000ms
Easing: linear (constant speed)
Iteration: infinite
```

### Skeleton Pulse

```
┌─────────────────────────────────────┐
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│
│ ░░░░░░░░░░░░░░░░░░░                │
└─────────────────────────────────────┘

Animation: opacity pulse
Keyframes:
  0%: opacity 0.6
  50%: opacity 0.3
  100%: opacity 0.6
Duration: 1500ms
Easing: ease-in-out
Iteration: infinite
```

### Progress Bar

```
Determinate:
┌────────────────────────────────────┐
│ ████████████░░░░░░░░░░░░░░░░░░░░░ │ 40%
└────────────────────────────────────┘

Bar width: transition 300ms ease-out

Indeterminate:
┌────────────────────────────────────┐
│ ░░░░████░░░░░░░░░░████░░░░░░░░░░░│
└────────────────────────────────────┘

Animation: sliding gradient
Duration: 1500ms
Iteration: infinite
```

### Staggered Loading

```
Cards loading in sequence:

┌───────┐ ┌───────┐ ┌───────┐
│ ░░░░░ │ │       │ │       │  t=0ms
└───────┘ └───────┘ └───────┘

┌───────┐ ┌───────┐ ┌───────┐
│ Card 1│ │ ░░░░░ │ │       │  t=100ms
└───────┘ └───────┘ └───────┘

┌───────┐ ┌───────┐ ┌───────┐
│ Card 1│ │ Card 2│ │ ░░░░░ │  t=200ms
└───────┘ └───────┘ └───────┘

Stagger delay: 100ms per item
Max stagger: 5 items (then load together)
```

---

## Accessibility

### Reduced Motion

```css
/* Always provide reduced motion alternative */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Or selectively disable */
@media (prefers-reduced-motion: reduce) {
  .animated-element {
    animation: none;
    transition: none;
  }
}
```

### Animation Accessibility Rules

| Rule | Description |
|------|-------------|
| **No flashing** | Never flash >3 times/second |
| **Pause control** | Auto-playing animations must be pausable |
| **Reduce motion** | Respect user preference |
| **No parallax** | Avoid or provide alternative |
| **Short duration** | Keep under 500ms generally |

### Focus Transitions

```
Focus must be visible immediately.
Don't delay or animate focus appearance.

✓ OK: 
outline: 2px solid blue;
transition: outline-offset 100ms; /* Position, not visibility */

❌ Bad:
outline: 2px solid blue;
transition: opacity 300ms; /* Delays visibility */
```

---

## iCentral Animation Tokens

### CSS Variables

```css
:root {
  /* Durations */
  --motion-fast: 100ms;
  --motion-normal: 200ms;
  --motion-moderate: 300ms;
  --motion-slow: 400ms;
  
  /* Easings */
  --motion-ease-out: cubic-bezier(0.0, 0.0, 0.2, 1);
  --motion-ease-in: cubic-bezier(0.4, 0.0, 1, 1);
  --motion-ease-in-out: cubic-bezier(0.4, 0.0, 0.2, 1);
  --motion-bounce: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

### Component Animations

| Component | Property | Duration | Easing |
|-----------|----------|----------|--------|
| Button hover | background | 100ms | ease-out |
| Button press | transform | 50ms | ease-out |
| Input focus | border, shadow | 100ms | ease-out |
| Toggle | all | 200ms | ease-out |
| Dropdown | opacity, transform | 200ms | ease-out |
| Modal enter | opacity, transform | 200ms | ease-out |
| Modal exit | opacity | 150ms | ease-in |
| Toast enter | transform, opacity | 300ms | ease-out |
| Toast exit | opacity, transform | 200ms | ease-in |
| Accordion | max-height | 300ms | ease-in-out |
| Skeleton pulse | opacity | 1500ms | ease-in-out |
| Spinner | rotate | 1000ms | linear |

### Animation Checklist

- [ ] All animations under 400ms (Doherty threshold)
- [ ] Entrances use ease-out
- [ ] Exits use ease-in (and are faster)
- [ ] No animation flashes >3 times/second
- [ ] Reduced motion preference respected
- [ ] Loading states for operations >300ms
- [ ] Focus indicators appear immediately
- [ ] Consistent timing across similar components
