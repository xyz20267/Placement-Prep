# KodNest Premium Build System

A premium SaaS design system for serious B2C product companies. Calm, intentional, coherent, confident.

---

## Contents

| File | Purpose |
|------|---------|
| **DESIGN-SYSTEM.md** | Full design philosophy, color, typography, spacing, layout, components, interaction rules, token reference, and class index |
| **tokens.css** | CSS custom properties (colors, typography, spacing, radius, transition) |
| **base.css** | Base styles, global layout structure, and component classes |

---

## Layout Structure

Every page follows:

1. **Top Bar** — Project name (left) · Step X / Y (center) · Status badge (right)
2. **Context Header** — Large serif headline + one-line subtext
3. **Primary Workspace (70%)** + **Secondary Panel (30%)** — Main content + step explanation, prompt box, actions
4. **Proof Footer** — Checklist: UI Built · Logic Working · Test Passed · Deployed

---

## Usage

1. Import **tokens.css** first, then **base.css**.
2. Use the class names and structure defined in DESIGN-SYSTEM.md and base.css.
3. Do not introduce new colors, spacing values, or decorative effects outside the system.

---

## Rules

- **Colors:** 4 max (background, primary text, accent, success/warning muted)
- **Spacing:** 8, 16, 24, 40, 64px only
- **Transitions:** 150–200ms ease-in-out; no bounce or parallax
- **No:** Gradients, glassmorphism, neon, animation noise

Everything must feel like one mind designed it. No visual drift.
