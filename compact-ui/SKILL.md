---
name: design-system
description: >
  Apply this design system whenever building, editing, or reviewing any UI component, HTML page, React artifact, dashboard, admin panel, form, modal, card layout, or any visual interface. This skill encodes the official token-based design language including colors, typography, spacing, shadows, radii, animation, and layout rules. Trigger this skill for ANY frontend task — even if the user just says "make a button", "build a card", "create a settings page", or "style this". Never hardcode colors or write UI without consulting this skill first. Also use when reviewing existing UI for design-system compliance.
---

# Design System Skill

This skill defines the complete token-based design language to apply consistently across all UI work. Read all sections before writing any HTML, CSS, or component code.

---

## 1. CSS Token Setup

Always declare these custom properties on `:root`. Replace `{token}` with the project prefix (default: `ds` if unspecified — ask the user if context is ambiguous).

```css
:root {
  /* Colors — Primary */
  --{token}-primary:        #2271b1;
  --{token}-primary-hover:  #135e96;
  --{token}-primary-tint:   rgba(34, 113, 177, 0.08);

  /* Colors — Status */
  --{token}-success:  #00a32a;
  --{token}-warning:  #dba617;
  --{token}-danger:   #d63638;
  --{token}-info:     #72aee6;

  /* Colors — Text (only these three grays, never others) */
  --{token}-text:         #2c3338;
  --{token}-text-light:   #50575e;
  --{token}-text-muted:   #787c82;

  /* Colors — Borders */
  --{token}-border:       #c3c4c7;
  --{token}-border-light: #e0e0e0;

  /* Colors — Surfaces */
  --{token}-bg-page:  #f0f0f1;
  --{token}-bg-panel: #ffffff;
  --{token}-bg-secondary: #f6f7f7;

  /* Radii */
  --{token}-radius-sm: 4px;
  --{token}-radius:    8px;
  --{token}-radius-lg: 12px;

  /* Shadows */
  --{token}-shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.10);
  --{token}-shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.10);
  --{token}-shadow-lg: 0 10px 24px -4px rgba(0, 0, 0, 0.14);
}
```

**Rule:** Never use a raw hex color or rgba() value in component styles — always reference a token.

---

## 2. Color Usage Rules

| Context | How to apply |
|---|---|
| Status backgrounds | 6–10% opacity tint of the status color — never solid fill |
| Primary action | `--{token}-primary`; hover → `--{token}-primary-hover` |
| Focus ring | `box-shadow: 0 0 0 3px rgba(34,113,177,.12)` + `border-color: var(--{token}-primary)` |
| Text | Only use the three text tokens; never introduce a 4th gray |
| Monospace | Only for keys, slugs, code, metadata — use `font-family: SFMono, Consolas, monospace` |

**Status tint example:**
```css
.badge--success {
  background: rgba(0, 163, 42, 0.08);
  color: var(--{token}-success);
}
```

---

## 3. Typography Scale

| Role | Size | Weight | Notes |
|---|---|---|---|
| Page title | 23px | 600 | |
| Panel title | 14px | 600 | |
| Body | 13px | 400 | Default |
| Helper / caption | 12px | 400 | |
| Table header | 11px | 700 | `text-transform: uppercase; letter-spacing: 0.04em` |

Never introduce font sizes outside this scale.

---

## 4. Border Radius

| Token | Value | Use case |
|---|---|---|
| `--{token}-radius-sm` | 4px | Small controls, badges, inputs |
| `--{token}-radius` | 8px | Cards, panels, dropdowns |
| `--{token}-radius-lg` | 12px | Modals, overlays, drawers |
| Pills | `100px` | Tags, status pills — hardcoded exception |

---

## 5. Shadows & Elevation

- **At rest:** `var(--{token}-shadow-sm)`
- **On hover (cards):** upgrade to `var(--{token}-shadow-md)` — **never** change the border on hover
- **Modals / toasts:** `var(--{token}-shadow-lg)`

---

## 6. Animation & Transitions

```css
/* Micro-interactions (color, shadow, opacity) */
transition: all 0.2s ease;

/* Accordion / collapsible */
transition: max-height 0.28s ease, opacity 0.22s ease;

/* Panel stagger on page load */
.panel:nth-child(1) { animation-delay: 0s; }
.panel:nth-child(2) { animation-delay: 0.05s; }
.panel:nth-child(3) { animation-delay: 0.10s; }
.panel:nth-child(4) { animation-delay: 0.15s; }
```

---

## 7. Component Patterns

### Buttons
```css
.btn {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.btn:hover {
  transform: translateY(-1px);      /* lift — always */
  box-shadow: var(--{token}-shadow-md);
}
.btn:focus-visible {
  outline: none;
  box-shadow: 0 0 0 3px rgba(34,113,177,.12);
  border-color: var(--{token}-primary);
}
```

### Cards
```css
.card {
  background: var(--{token}-bg-panel);
  border: 1px solid var(--{token}-border);
  border-radius: var(--{token}-radius);
  box-shadow: var(--{token}-shadow-sm);
  transition: box-shadow 0.2s ease;
}
.card:hover {
  box-shadow: var(--{token}-shadow-md);
  /* Never change border-color on hover */
}
```

### Panel Anatomy
```html
<div class="panel">
  <div class="panel__header">   <!-- bg: #fafafa -->
    <h2 class="panel__title">Title</h2>
  </div>
  <div class="panel__body">    <!-- bg: white, padding: 20px -->
    <!-- content -->
  </div>
  <div class="panel__footer">  <!-- bg: #fafafa, justify-content: flex-end -->
    <button>Cancel</button>
    <button>Save</button>
  </div>
</div>
```

```css
.panel__header,
.panel__footer { background: #fafafa; padding: 12px 20px; }
.panel__body    { background: var(--{token}-bg-panel); padding: 20px; }
.panel__footer  { display: flex; justify-content: flex-end; gap: 8px; }
```

### Modals / Overlays
```css
.modal {
  border-radius: var(--{token}-radius-lg);
  box-shadow: var(--{token}-shadow-lg);
}
```

---

## 8. Layout

### Edit Page Grid
```css
.edit-layout {
  display: grid;
  grid-template-columns: 1fr 300px;
  gap: 20px;
}
@media (max-width: 960px) {
  .edit-layout {
    grid-template-columns: 1fr;
  }
}
```

### General rules
- Page background: `var(--{token}-bg-page)`
- Panel/card background: `var(--{token}-bg-panel)`
- Buttons in footers: always `justify-content: flex-end`

---

## 9. Compliance Checklist

Before finalizing any UI output, verify:

- [ ] All colors reference `--{token}-*` tokens (no raw hex in component styles)
- [ ] Status backgrounds use 6–10% opacity tint, not solid fill
- [ ] Only three text grays used (`--text`, `--text-light`, `--text-muted`)
- [ ] Font sizes from the 5-step scale only (23/14/13/12/11px)
- [ ] Table headers: 11px/700/uppercase
- [ ] Cards: shadow upgrades on hover, border stays the same
- [ ] Buttons: `translateY(-1px)` lift on hover
- [ ] Focus ring: `0 0 0 3px rgba(34,113,177,.12)` + primary border-color
- [ ] Modals/overlays: `--radius-lg` (12px) + `--shadow-lg`
- [ ] Edit pages: `1fr 300px` grid, collapses at 960px
- [ ] Panel footers: right-aligned buttons
- [ ] Monospace only for keys, slugs, metadata
- [ ] Transitions: `0.2s ease` for micro-interactions