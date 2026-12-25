# IONITY OFFICIAL — SPLITZ v0.5 · Device Fitment & Uniform Scale Map

**Policy 986 AED · License AED 900 · text.ionity.co.za**

## Layout tokens (CSS custom properties in `assets/ionity-final.css`)
| Token | Value | Purpose |
|---|---|---|
| `--maxw` | `1200px` | content column |
| `--pad-x` | `clamp(16px, 4vw, 32px)` | horizontal gutter (mobile-safe) |
| `--radius` / `--radius-s` / `--radius-xs` | `18 / 12 / 9 px` | card / stat / button radius |
| font scale | `clamp(14px, 1.02vw, 15.5px)` | body |
| h1 scale | `clamp(30px, 5.4vw, 58px)` desktop · `clamp(26px, 8.2vw, 38px)` ≤760px | headline |
| `.btn` | `min-height: 46px`, padding `12px 18px` | primary action |
| `.onav a` | `min-height: 36px`, `padding: 8px 10px` | touch target |
| `.mini` | `min-height: 36px; min-width: 36px` | copy / chips (≥ AA 44px on mobile via `min-height:40px` in `.chiprow`) |
| `.glyph` | `min-height: 58px`, grid `minmax(56px,1fr)` | glyph buttons |

## Breakpoints
| Range | Target | Behaviour |
|---|---|---|
| `≤ 420px` | iPhone SE / iPhone 14 / Pixel 7 | header stacks (relative), nav wraps, hero 26–38px, 2-col stats, single-col tools, glyphs 48px |
| `421–760px` | large phones / landscape | nav wraps, CTA buttons `flex:1 1 auto; min-width:140px` |
| `761–980px` | iPad Mini / tablets | `.grid` collapses to 1 column, stats 4-col remain |
| `≥ 1280px` | laptop / desktop | 2-col playground, 4-col stats, maxw 1200px |
| `≥ 1920px` | wide | centred at 1200px, backdrop fills viewport |

## Safe areas (iOS notch / Android gesture bar)
- `viewport-fit=cover` in `<meta name="viewport">`.
- `header.official { padding-top: env(safe-area-inset-top) }`.
- `footer { padding-bottom: calc(36px + env(safe-area-inset-bottom)) }`.

## Icons & textures
| Asset | Size | Use |
|---|---|---|
| `unified-icon-pack/icons/ionity-splitz-icon-192.png` | 192×192 | PWA / Android |
| `unified-icon-pack/icons/ionity-splitz-icon-512.png` | 512×512 | PWA splash |
| `unified-icon-pack/icons/ionity-splitz-maskable-512.png` | 512×512 | Android maskable |
| `unified-icon-pack/icons/ionity-splitz-icon.svg` | any | favicon / crisp |
| `manifest.json` | — | standalone display, theme `#07080D` |
| `index.ionity.co.za/assets/official/*` | SVG | official node mark + wordmark + favicon |

## Verified device matrix (CDP `Emulation.setDeviceMetricsOverride`)
| Device | Viewport | DPR | overflowX | small targets | broken imgs |
|---|---|---|---|---|---|
| iPhone SE | 375×667 | 2 | 0 | 0 | 0 |
| iPhone 14 | 390×844 | 3 | 0 | 0 | 0 |
| Pixel 7 | 412×915 | 2.625 | 0 | 0 | 0 |
| iPad mini | 768×1024 | 2 | 0 | 0 | 0 |
| Laptop | 1280×720 | 1 | 0 | 0 | 0 |
| Desktop | 1440×900 | 1 | 0 | 0 | 0 |
| Wide | 1920×1080 | 1 | 0 | 0 | 0 |

*Automated test: `final/cdp-smoke.mjs` (Chrome DevTools Protocol) → `SMOKE: ALL PASS`.*

## Motion / 3D
- **Global pointer parallax**: `--px/--py` drive `.backdrop`, `.grid-bg` (perspective rotateX), `.stars`, `.orbs`, and a subtle tilt on `header.official`.
- **Per-element 3D tilt + glare**: `.card`, `.stat`, `.tool`, `.wcard`, `.setcard`, `.hero h1` tilt with pointer; `.card::before` radial glare follows `--mx/--my`.
- **Respects `prefers-reduced-motion`** (all transforms off) and **`hover:none`** (no tilt on touch).
