# Elevation

> Toro Design System - Shadow & Depth Styles

## Elevation Scale

The elevation system provides 6 levels of depth through layered drop shadows. Each level uses two shadows for a more natural, realistic appearance.

### Elevation/1 (Subtle)
Lowest elevation for subtle lift on interactive elements.

```css
/* Shadow 1 */
box-shadow: 0px 2px 4px -2px rgba(8, 13, 18, 0.06);
/* Shadow 2 */
box-shadow: 0px 2px 8px 0px rgba(8, 13, 18, 0.06);
```

**Use for**: Buttons on hover, subtle card borders, input focus states

---

### Elevation/2 (Low)
Low elevation for cards and floating elements.

```css
/* Shadow 1 */
box-shadow: 0px 4px 16px 0px rgba(8, 13, 18, 0.06);
/* Shadow 2 */
box-shadow: 0px 4px 8px -2px rgba(8, 13, 18, 0.06);
```

**Use for**: Cards, dropdown menus, popovers

---

### Elevation/3 (Medium)
Medium elevation for prominent floating UI.

```css
/* Shadow 1 */
box-shadow: 0px 8px 20px 0px rgba(8, 13, 18, 0.06);
/* Shadow 2 */
box-shadow: 0px 8px 16px -4px rgba(8, 13, 18, 0.06);
```

**Use for**: Tooltips, floating action buttons, raised cards

---

### Elevation/4 (High)
High elevation for dialogs and panels.

```css
/* Shadow 1 */
box-shadow: 0px 12px 36px 0px rgba(8, 13, 18, 0.08);
/* Shadow 2 */
box-shadow: 0px 12px 24px -6px rgba(8, 13, 18, 0.08);
```

**Use for**: Side panels, drawers, dialog boxes

---

### Elevation/5 (Higher)
Higher elevation for prominent modals.

```css
/* Shadow 1 */
box-shadow: 0px 16px 32px -8px rgba(8, 13, 18, 0.08);
/* Shadow 2 */
box-shadow: 0px 16px 48px 0px rgba(8, 13, 18, 0.08);
```

**Use for**: Modal windows, important dialogs

---

### Elevation/6 (Highest)
Highest elevation for full-screen overlays.

```css
/* Shadow 1 */
box-shadow: 0px 20px 60px 0px rgba(8, 13, 18, 0.10);
/* Shadow 2 */
box-shadow: 0px 20px 40px -12px rgba(8, 13, 18, 0.10);
```

**Use for**: Full-screen modals, image lightboxes, critical alerts

---

## Special Elevation Styles

### Map Button
Custom shadow for map control buttons.

```css
/* Shadow 1 */
box-shadow: 0px 4px 8px -2px rgba(8, 13, 18, 0.12);
/* Shadow 2 */
box-shadow: 0px 4px 16px 0px rgba(8, 13, 18, 0.06);
```

**Use for**: Map zoom controls, floating map actions

---

### Map Card
Custom shadow for cards overlaying maps.

```css
/* Shadow 1 */
box-shadow: 0px 0px 32px 0px rgba(8, 13, 18, 0.12);
/* Shadow 2 */
box-shadow: 0px 4px 8px -2px rgba(8, 13, 18, 0.12);
```

**Use for**: Info windows on maps, location detail cards

---

## Elevation Hierarchy

| Level | Use Case | Examples |
|-------|----------|----------|
| **0** (None) | Flat, in-context | Table rows, list items |
| **1** | Subtle raise | Button hover, input focus |
| **2** | Low floating | Cards, menus |
| **3** | Medium floating | Tooltips, FABs |
| **4** | High floating | Side panels, drawers |
| **5** | Modal | Standard modals |
| **6** | Overlay | Full-screen overlays |

---

## Usage Guidelines

### Do's
- Use elevation to create visual hierarchy
- Apply higher elevation to elements that need user attention
- Combine with backdrop (Neutral-Alpha) for modals
- Use consistent elevation for similar UI patterns

### Don'ts
- Don't apply elevation to inline elements
- Don't mix elevation levels randomly
- Don't use high elevation for static content
- Don't stack multiple elevated elements without visual separation

---

## Combining with Backdrops

For modals and overlays, pair elevation with backdrop colors:

| Modal Type | Elevation | Backdrop |
|------------|-----------|----------|
| Info dialog | Elevation/4 | Neutral-Alpha/30 |
| Standard modal | Elevation/5 | Neutral-Alpha/50 |
| Critical modal | Elevation/6 | Neutral-Alpha/60 |

---

## Figma Style Keys

```javascript
// Elevation
'Elevation/1': '5cc1a8b89e6b6af07eb8dc343e986246e6a8aa45'
'Elevation/2': '90b647897952f47b15ea59f378fdf1868548b853'
'Elevation/3': '16f9d76a47024d710203494b173b4b93c8f64c7b'
'Elevation/4': '9391bc1e68fa45b4888345bf29027bb1ba8b1e06'
'Elevation/5': '132d40f35f607494289cdcc71b447103b9909a14'
'Elevation/6': '664ff51c7197a4b91622c06b8efd1b625d86f48b'

// Special
'Map Button': 'a5353efd3afd65779c4f890f72b9796618f33b2e'
'Map Card': 'f3dbdb84cdaf4af41c542d07c7a8934ee088542e'
```
