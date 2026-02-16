# KodNest Premium Build System

A premium SaaS design system for serious B2C product companies. One mind. No visual drift.

---

## Design Philosophy

- **Calm** — No animation noise, no visual shouting
- **Intentional** — Every choice has a reason; no decoration for decoration’s sake
- **Coherent** — Same patterns everywhere; one system, one voice
- **Confident** — Clear hierarchy, generous space, no hedging

**Avoid:** Flashy, loud, playful, hackathon-style. No gradients, glassmorphism, neon colors, or decorative animation.

---

## Color System

Maximum **4 colors** across the entire system.

| Role        | Hex       | Usage                          |
|------------|-----------|---------------------------------|
| Background | `#F7F6F3` | Page and surface background     |
| Primary    | `#111111` | Headings, body text, borders    |
| Accent     | `#8B0000` | Primary actions, links, emphasis|
| Success    | Muted green | Success states, confirmations  |
| Warning    | Muted amber | Warnings, caution (counts as one “muted” variant) |

**Implementation:** Background + Primary + Accent = 3 core. Success and Warning are muted tints of green/amber that read as one family. No other palette additions.

---

## Typography

### Headings
- **Font:** Serif (e.g. Lora, Source Serif Pro, or system serif)
- **Style:** Large, confident, generous letter-spacing and line-height
- **Usage:** Context headers, section titles only
- No decorative or display fonts

### Body
- **Font:** Clean sans-serif (e.g. Inter, system-ui)
- **Size:** 16–18px
- **Line-height:** 1.6–1.8
- **Measure:** Max 720px for text blocks (readability)

### Rules
- No random sizes; use a defined scale (e.g. 14, 16, 18, 24, 32, 40px)
- No decorative fonts; serif for headings, sans for body only

---

## Spacing System

**Scale (px):** 8, 16, 24, 40, 64

Use only these values. No 13px, 27px, or other ad-hoc spacing. Whitespace is part of the design.

| Token   | Value |
|--------|-------|
| space-1 | 8px   |
| space-2 | 16px  |
| space-3 | 24px  |
| space-4 | 40px  |
| space-5 | 64px  |

---

## Global Layout Structure

Every page follows this structure, in order:

1. **Top Bar**
2. **Context Header**
3. **Primary Workspace + Secondary Panel** (main content row)
4. **Proof Footer**

---

### Top Bar
- **Left:** Project name
- **Center:** Progress indicator — “Step X / Y”
- **Right:** Status badge — one of: Not Started | In Progress | Shipped
- Full-width, single row; minimal decoration

---

### Context Header
- **Headline:** Large serif, one line
- **Subtext:** One line only; clear purpose
- No hype language; state what the section does

---

### Primary Workspace (70% width)
- Main product interaction area
- Clean cards, predictable components
- No crowding; use spacing scale
- Subtle borders; no heavy shadows

---

### Secondary Panel (30% width)
- Short step explanation
- Copyable prompt/code box
- **Actions:** Copy | Build in Lovable | It Worked | Error | Add Screenshot
- Calm styling; same borders and radius as rest of system

---

### Proof Footer (persistent, bottom)
Checklist format:
- □ UI Built
- □ Logic Working
- □ Test Passed
- □ Deployed

Each item requires user proof input. Stays visible; part of global layout.

---

## Component Rules

### Buttons
- **Primary:** Solid deep red (`#8B0000`); white text
- **Secondary:** Outlined; border same as primary; transparent fill
- **Hover:** Same treatment everywhere (e.g. slight darken or opacity)
- **Border radius:** Single value used globally (e.g. 6px)

### Inputs
- Clean borders; no heavy shadows
- Clear focus state (e.g. border color change, no glow)
- Same radius as buttons

### Cards
- Subtle border (e.g. 1px primary at low opacity)
- No drop shadows
- Padding from spacing scale (e.g. 24px)

### Consistency
- One hover effect across interactive elements
- One border radius across buttons, inputs, cards

---

## Interaction Rules

- **Transitions:** 150–200ms, ease-in-out
- **No:** Bounce, parallax, or decorative motion
- Use transitions only for hover, focus, and necessary state changes

---

## Error & Empty States

### Errors
- Explain what went wrong
- Explain how to fix it
- Never blame the user; neutral, helpful tone

### Empty States
- Provide a clear next action
- Never feel dead; minimal copy + one primary action

---

## Design Tokens Reference

Use these CSS custom properties only. Do not introduce new values.

| Token | Value | Use |
|-------|-------|-----|
| `--kn-background` | #F7F6F3 | Page and surface background |
| `--kn-text` | #111111 | Primary text |
| `--kn-accent` | #8B0000 | Primary actions, focus, links |
| `--kn-success` | #4A6B4A | Success states (muted green) |
| `--kn-warning` | #8B7355 | Warnings (muted amber) |
| `--kn-text-muted` | rgba(17,17,17,0.7) | Secondary text |
| `--kn-border` | rgba(17,17,17,0.12) | Borders |
| `--kn-border-focus` | accent | Focus ring |
| `--kn-font-serif` | Source Serif 4, Georgia, serif | Headings |
| `--kn-font-sans` | Inter, system-ui, sans-serif | Body |
| `--kn-text-size-sm` | 14px | Small copy |
| `--kn-text-size` | 16px | Body |
| `--kn-text-size-lg` | 18px | Lead / subtext |
| `--kn-heading-size` | 24px | Section titles |
| `--kn-heading-size-lg` | 32px | Context subhead |
| `--kn-heading-size-xl` | 40px | Context headline |
| `--kn-line-height` | 1.65 | Body |
| `--kn-line-height-loose` | 1.8 | Long copy |
| `--kn-text-measure` | 720px | Max width for text blocks |
| `--kn-space-1` … `--kn-space-5` | 8, 16, 24, 40, 64px | All spacing |
| `--kn-workspace-width` | 70% | Primary column |
| `--kn-panel-width` | 30% | Secondary column |
| `--kn-radius` | 6px | Buttons, inputs, cards |
| `--kn-transition` | 180ms ease-in-out | All transitions |

---

## Class Index

**Layout:** `.kn-page` → `.kn-top-bar` → `.kn-context-header` → `.kn-main` (`.kn-workspace` + `.kn-panel`) → `.kn-proof-footer`

**Top bar:** `.kn-top-bar__project`, `.kn-top-bar__progress`, `.kn-top-bar__status`

**Context header:** `.kn-heading-xl` / `.kn-heading-lg` / `.kn-heading`, `.kn-context-header__sub`

**Workspace / panel:** `.kn-workspace`, `.kn-panel`, `.kn-card`, `.kn-prompt-box`, `.kn-panel-actions`, `.kn-step-nav`

**Proof footer:** `.kn-proof-footer__list`, `.kn-proof-footer__item` (checkbox + label)

**Buttons:** `.kn-btn`, `.kn-btn--primary`, `.kn-btn--secondary`

**Form:** `.kn-label`, `.kn-input`, `.kn-textarea`

**Badges:** `.kn-badge`, `.kn-badge--not-started`, `.kn-badge--progress`, `.kn-badge--shipped`

**States:** `.kn-error-state`, `.kn-error-state__title`, `.kn-error-state__fix` · `.kn-empty-state`, `.kn-empty-state__title`, `.kn-empty-state__action`

---

## Summary

- **Colors:** 4 max (background, primary, accent, success/warning muted)
- **Spacing:** 8, 16, 24, 40, 64px only
- **Layout:** Top Bar → Context Header → Workspace + Panel → Proof Footer
- **Components:** Same radius, same hover, no shadows on cards
- **Motion:** 150–200ms ease-in-out only

Everything must feel like one mind designed it. No visual drift.
