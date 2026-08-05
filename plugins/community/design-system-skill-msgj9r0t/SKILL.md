---
name: alfa-delo-design-system
description: Design system for Альфа-Дело — AI operations director UI with red accent, tinted event cards, sidebar, and AI composer. Use for ops calendar / B2B AI-director product screens.
user-invocable: true
---

# Альфа-Дело Design System Skill

## What is inside

| Path | Role |
| --- | --- |
| `DESIGN.md` | Full visual + component contract |
| `BRAND.md` | Identity short form |
| `brand.json` | Machine-readable brand + seed |
| `colors_and_type.css` | Tokens light/dark |
| `component-kit.html` | Component gallery |
| `ui_kits/app/` | React shell (Sidebar, WeekGrid, EventCard, Composer…) |
| `preview/*` | Focused review cards |
| `source_examples/` | Portable patterns |
| `assets/` | Source screenshot |
| `system/` | Finalize-generated kit + artifacts |
| `context/extraction-notes.md` | Provenance of measured vs derived |

## Source context

Screenshot-grounded extraction of «Альфа-Дело» week calendar. Initial paste named “Product” with blue `#1677ff` was wrong; system is Alfa red `#e30613`.

## When to use this skill

Designing or prototyping Альфа-Дело (or similar ops-calendar + AI command bar) screens that must match this visual language.

## How to use

1. Read `README.md` and `DESIGN.md` first.  
2. Load `colors_and_type.css`.  
3. Prefer `ui_kits/app/components/*` and `component-kit.html` over inventing new patterns.  
4. Keep Russian product copy unless the brief changes locale.  
5. Do not reintroduce blue primary or purple gradient “AI gloss”.

## Design system highlights

- **Accent:** `#e30613` — active nav, send, primary CTA only  
- **Hover:** `#bd0011` (darken); label stays white on primary  
- **Event cards:** critical / meeting / finance / report tinted fills  
- **Shell:** ~220px sidebar + main week + bottom AI composer  
- **Type:** Inter; greeting 28–32 / body 14 / meta 12  
- **Radius:** chips 8 · controls 10 · cards 12 · composer 16  
- **Dark:** `.theme-dark` derived — no dark screenshot evidence  

## Checklist before shipping a screen

- [ ] Only one solid red primary in the viewport for the main action  
- [ ] Event kind = fill + border + icon + badge  
- [ ] Hover does not set text to muted  
- [ ] Focus-visible ring on interactive controls  
- [ ] No horizontal scroll at 360px

## Provenance

Formalized by Open Design from candidate dc8acc9e-5ab2-449f-9a67-e410ef0e953a.
