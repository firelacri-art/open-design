# AI Optimize extraction notes

**Pass:** 1.1.0 · in-place optimize of `user:product` / `product-8d92b9`  
**Date:** 2026-08-05

## Ground truth

- Primary evidence: `assets/ChatGPT-Image-Aug-4_-2026_-11_30_23-AM.png`
- Initial programmatic paste (`context/input-DESIGN.md`) used wrong accent `#1677ff` and name “Product” — **rejected** in favor of screenshot-measured Alfa red `#e30613` and name «Альфа-Дело».

## Measured

| Item | Value |
| --- | --- |
| Accent (active nav, send) | `#e30613` |
| Canvas / sidebar | white `#ffffff` |
| Body text | near-black `#111111` |
| Secondary text | gray ~`#6b7280` |
| Borders | light gray ~`#e5e7eb` |
| Critical card | red ink + soft red fill |
| Meeting card | violet ink + soft violet fill |
| Finance card | green ink + soft green fill |
| Report card | blue ink + soft blue fill |
| Radius | ~10–12px controls/cards; composer more rounded |
| Type | geometric sans (Inter family) |
| Shell | left nav ~220px + main week + bottom composer |

## Derived (labeled in DESIGN.md)

- Accent hover/active steps
- Full dark theme (no dark screenshot)
- Focus ring alpha
- text-secondary `#4b5563` between fg and muted
- Badge fills slightly stronger than card fills

## Not available

- Live site CSS / computed styles
- Figma
- GitHub / local app source
- Logo SVG / font files
- Motion specs beyond observed static UI

## Package actions this pass

1. Restored full DESIGN.md (context, components, motion, a11y, responsive, anti-patterns)
2. Added BRAND.md + strengthened brand.json (semanticColors, evidence, version)
3. Hardened colors_and_type.css (hex fallbacks, `.theme-dark`)
4. Added dark preview + shadows preview + interaction states preview
5. Polished component kit hover hex; synced README/SKILL
6. brand finalize + package audit

## Caveat

`od brand finalize` regenerates a thin DESIGN.md from brand.json. After finalize, restore from `context/DESIGN.full.md`.
