# Metriquee design system

The visual language of the Metriquee dashboard, written down so the dashboard, the README banner and
the new marketing site look like one product. It documents **what the dashboard ships today**: every
value below is taken from `metriquee-self-hosted/front/src/index.css` (the CSS variables of plan item
4.3) and the component CSS modules. When this file and the code disagree, the code wins and this file
is fixed.

- Source of truth: [`front/src/index.css`](https://github.com/metriquee/metriquee-self-hosted/blob/main/front/src/index.css)
  (tokens, base, primitives), `front/src/fonts.css` (font files), `front/src/**/*.module.css` (components).
- New code uses the tokens, never raw hex values or pixel sizes off the scales.
- Open questions about where some values came from are listed at the end
  ([Brand provenance](#brand-provenance-open-questions)).

## Principles

1. **Data first, chrome quiet.** A telemetry tool is read for hours. Surfaces are white (or near-black)
   and flat, borders are hairlines, colour is spent on status and on the one primary action.
2. **Colour means something.** Green, amber, red and blue are reserved for status (ok, warning, error,
   info). Nothing decorative uses them.
3. **Dense but calm.** The base text size is 14 px, the small end of the scale, so tables and panels
   hold a lot; generous radii (16 px cards, pill buttons) keep it from feeling cramped.
4. **Accessible by default.** WCAG 2.2 AA: text colours keep 4.5:1, focus is always visible, every
   control is keyboard-reachable and named, motion respects `prefers-reduced-motion`.
5. **Light and dark are equals.** Light is the default; dark is a full theme (`[data-theme="dark"]` on
   `<html>`), not an inversion filter.

## Colour

### Semantic tokens (use these)

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#ffffff` | `#0a1317` | Page background |
| `--surface` | `#ffffff` | `#131c21` | Cards, panels, drawers |
| `--surface-2` | `#f1f4f7` | `#1b262c` | Table headers, inputs, hover rows, skeletons |
| `--surface-3` | `#e8edf2` | `#243138` | Pressed and selected fills, skeleton shimmer |
| `--border` | `#dee3e9` | `#1f2b32` | Hairlines, card borders, chart grid |
| `--border-2` | `#ced0d4` | `#2d3b44` | Stronger borders: buttons, inputs, scrollbar thumb |
| `--text` | `#0a1317` | `#f5f8fa` | Primary text |
| `--text-2` | `#4b4c4f` | `#aab5be` | Secondary text, labels |
| `--text-3` | `#5d6c7b` | `#8fa0ad` | Captions, axis labels, placeholders |
| `--accent` | `#0064e0` | `#2b82f0` | Primary action, links, selection |
| `--accent-2` | `#0457cb` | `#6cb2ff` | Hover of the accent, search highlights |
| `--accent-soft` | `rgba(0,145,255,.15)` | `rgba(43,130,240,.18)` | Selected backgrounds |

### Status

Each status has a **fill** (icons, chart series, dots, bars), a **soft** background (badges, banners)
and a **text** shade that keeps 4.5:1 on the canvas and on its soft fill. Small text always uses the
`-text` token; the fill is too pale for it on white.

| Status | Fill (light / dark) | Soft (light / dark) | Text (light / dark) |
|---|---|---|---|
| ok | `#31a24c` / `#42c463` | `rgba(49,162,76,.12)` / `rgba(66,196,99,.15)` | `#1e7b35` / same as fill |
| info | `#1876f2` / `#4a95f5` | `rgba(24,118,242,.10)` / `rgba(74,149,245,.15)` | `#1460c8` / same as fill |
| warn | `#f7b928` / `#ffcb4d` | `rgba(247,185,40,.18)` / `rgba(255,203,77,.16)` | `#8a5a00` / same as fill |
| err | `#e41e3f` / `#ff5c78` | `rgba(228,30,63,.10)` / `rgba(255,92,120,.15)` | `#c4122f` / same as fill |

Tokens: `--ok`, `--ok-soft`, `--ok-text`, and the same for `info`, `warn`, `err`.

Charts take their colours from these tokens at runtime (`cssVar()` in `lib/format.ts`): grid lines
`--border`, axis text `--text-3`, series by meaning (errors `--err-text`, warnings `--warn-text`,
requests `--info-text`, success `--ok-text`, the selected series `--accent-2`). There is no separate
categorical chart palette.

### Base palette (`--mq-*`)

The semantic tokens are views onto a raw palette, also exposed for new code:

| Token | Light | Dark |
|---|---|---|
| `--mq-primary` / `-deep` / `-soft` | `#0064e0` / `#0457cb` / `#0091ff` | `#2b82f0` / `#0064e0` / `#6cb2ff` |
| `--mq-on-primary` | `#ffffff` | `#ffffff` |
| `--mq-ink-button` / `--mq-on-ink-button` | `#000000` / `#ffffff` | `#ffffff` / `#0a1317` |
| `--mq-fb-blue` (focus ring) | `#1876f2` | `#4a95f5` |
| `--mq-canvas` | `#ffffff` | `#0a1317` |
| `--mq-surface-soft` | `#f1f4f7` | `#1b262c` |
| `--mq-ink-deep` / `--mq-ink` | `#0a1317` / `#1c1e21` | `#f5f8fa` / `#e4e9ee` |
| `--mq-charcoal` / `--mq-slate` / `--mq-steel` / `--mq-stone` | `#444950` / `#4b4c4f` / `#5d6c7b` / `#8595a4` | `#c2cbd3` / `#aab5be` / `#8fa0ad` / `#6d7f8d` |
| `--mq-hairline` / `--mq-hairline-soft` | `#ced0d4` / `#dee3e9` | `rgba(222,227,233,.22)` / `rgba(222,227,233,.12)` |
| `--mq-disabled-text` | `#bcc0c4` | `#55646f` |

## Typography

| Role | Family | Shipped files |
|---|---|---|
| Sans (everything) | `--font-sans`: `"Optimistic VF", "Montserrat", Helvetica, Arial, "Noto Sans", system-ui, sans-serif` | Montserrat (latin, latin-ext), self-hosted in `public/fonts/` |
| Mono (ids, paths, code, numbers in tables) | `--font-mono`: `"IBM Plex Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` | IBM Plex Mono 400, 600 |

Montserrat is what renders: the first name in `--font-sans` is not shipped (see
[Brand provenance](#brand-provenance-open-questions)). Fonts are self-hosted, never loaded from a CDN
(the dashboard's Content Security Policy allows only its own origin). Headings set
`font-feature-settings: "ss01", "ss02"` (`--ff-heading`), which has no effect with Montserrat.

| Token | Size | Line height | Use |
|---|---|---|---|
| `--fs-h1` | 36 px | 1.28 | Not used in the app (marketing) |
| `--fs-h2` | 28 px | 1.21 | Page title (`h1` in the app, weight 500) |
| `--fs-h3` | 24 px | 1.25 | Big numbers, empty states |
| `--fs-subtitle` | 18 px | 1.44 | Section titles, drawer titles |
| `--fs-body` | 16 px | 1.5 | Forms and longer text |
| `--fs-sm` | **14 px** | 1.43 | **Base text of the app** (`body`), tables |
| `--fs-caption` | 12 px | 1.33 | Captions, badges, axis labels |

Weights: `--fw-light` 300, `--fw-regular` 400, `--fw-medium` 500, `--fw-bold` 700 (buttons and links
are bold). Letter spacing: `--ls-body` −0.16 px, `--ls-sm` −0.14 px; headings 0.

## Spacing

A 4 px based scale; page and card padding come from it.

| Token | Value | Token | Value |
|---|---|---|---|
| `--sp-xxs` | 4 px | `--sp-lg` | 20 px |
| `--sp-xs` | 8 px | `--sp-xl` | 24 px |
| `--sp-sm` | 10 px | `--sp-xxl` | 32 px |
| `--sp-md` | 12 px | `--sp-xxxl` | 40 px |
| `--sp-base` | 16 px | | |

Page margins: `--page-pad-x`, 22 px, 14 px on phones. Pages use `18px var(--page-pad-x) 40px`.

## Shape and elevation

| Radius token | Value | Use |
|---|---|---|
| `--r-xs` | 2 px | Small bars and markers |
| `--r-sm` | 4 px | Small chips, inline code |
| `--r-md` | 6 px | Tooltips, skeletons, scrollbar thumb |
| `--r-lg` | 8 px | Inputs, blocks inside panels (headers, bodies) |
| `--r-xl` | **16 px** | **Cards and tiles** (the standard) |
| `--r-xxl` / `--r-xxxl` | 24 / 32 px | Defined, not used yet |
| `--r-full` | 100 px | **Every button** (pill) |
| `--r-circle` | 9999 px | Dots, avatars |

The dashboard is mostly flat: a card is a surface with a 1 px `--border`, no shadow.

| Elevation | Value | Use |
|---|---|---|
| `--elev-1` | `rgba(0,0,0,.2) 1px 1px 0 0` | Defined, not used yet |
| `--elev-2` | `rgba(20,22,26,.3) 0 1px 4px 0` | Chart tooltips |
| `--shadow` | `rgba(20,22,26,.24) 0 8px 28px 0` (dark: `rgba(0,0,0,.55)`) | Dialogs, the mobile sidebar, top bar menus |

## Components

- **Card** (`.card`): `--surface`, 1 px `--border`, radius `--r-xl`.
- **Button** (`.btn`): pill (`--r-full`), bold, `8px 18px`, 2 px `--border-2` outline on a transparent
  ground; hover darkens the border to `--text`. Squared buttons are not used.
- **Primary button** (`.btn-primary`): `--accent` fill, white text; hover `--accent-2`, pressed
  `--mq-primary-deep`, disabled `--mq-disabled-text`. One per view.
- **Ghost button** (`.btn-ghost`): accent-coloured bold text, no border or padding; for inline actions.
- **Inputs**: `--surface` ground, 1 px `--border-2` border, radius `--r-lg`; on focus the border
  becomes 2 px `--mq-fb-blue` (the border is the focus signal, no outline). Checkboxes and radios use `accent-color: var(--accent)`.
- **Status badge**: `--{status}-soft` background, `--{status}-text` text, caption size.
- **Skeleton** (`.mq-skel`): `--surface-2` → `--surface-3` shimmer, 1.3 s.
- **Dialog**: one native `<dialog>` with a focus trap and Esc to close, `--shadow`, radius `--r-xl`.
  The drawer variant (request details) fills the height on the right, without radius, and slides
  in (`mq-slidein`, 28 px, 0.18 s).
- **Search highlight** (`.mq-hl`): `--accent-2`, weight 600. A class, not an inline style (the CSP forbids
  inline style attributes).

## Layout and responsiveness

| Width | Layout |
|---|---|
| ≥ 1024 px | Sidebar + top bar + content |
| < 1024 px (tablet) | The sidebar becomes a menu; multi-column grids fold |
| ≤ 640 px (phone) | One column, tables scroll sideways, `--page-pad-x` 14 px |

Media queries cannot read custom properties, so the two breakpoints are written out in each module.

## Motion

Short and functional: 0.12 s colour transitions on buttons, `mq-fade` and `mq-slidein` for dialogs
and drawers, `mq-pulse` for live indicators, `mq-spin` for spinners. Anything that moves more than a
colour respects `prefers-reduced-motion: reduce`.

## Accessibility

- Keyboard focus is always visible: `:focus-visible` draws a 2 px `--mq-fb-blue` outline, offset 2 px;
  a mouse click draws none. Fields show focus with their border.
- A skip link is the first Tab stop and jumps past the sidebar and top bar.
- Status is never colour alone: every status has a label or an icon with a name.
- Icon-only buttons have an accessible name; `.sr-only` hides text for screen readers only.
- `jsx-a11y` lint rules are errors in CI.

## Code conventions

- One CSS module per component (`X.module.css`, imported as `css`). Global rules in `index.css` are
  wrapped in `:where()` so module classes always win. `index.css` is imported first in `main.tsx`.
- Use the semantic tokens (`--surface`, `--text-2`, `--err-text`…) in components; the `--mq-*`
  palette only where no semantic token fits.
- No inline `style` attributes (the CSP forbids them); compute classes instead.

## Where else the system is used

- **README banner** (`metriquee-self-hosted/docs/banner.svg`): same palette and font stack.
- **New marketing site** (not built yet): takes the tokens from this file (site requirement S7 of the
  fix plan). The HTML mockups in this folder (`Metriquee Site.dc.html` and its parts) predate this
  file and do **not** follow it; see below.

## Brand provenance (open questions)

The dashboard's values were not invented from scratch, and some still carry another company's names.
They are documented here as they are; changing them is a decision for the project owner.

1. **Dashboard: adapted from Meta's published design system.** The primary cobalt (`#0064e0`), the
   focus blue (`#1876f2`, token `--mq-fb-blue`), the neutral ramp, the type scale and the pill buttons
   come from it, and `--font-sans` names Meta's proprietary typeface "Optimistic VF" first (it is not
   shipped; Montserrat renders). Comments in `index.css`, `fonts.css` and `banner.svg` refer to Meta.
2. **Mockups in this folder: HashiCorp brand colours.** `Metriquee Site.dc.html` (and
   `FeatureRow.dc.html`, `ScreenFrame.dc.html`) use HashiCorp's product colours one to one as
   per-screen accents: Terraform purple `#7b42bc` (also the light-theme brand colour), Waypoint cyan
   `#14c6cb`, Vagrant blue `#1868f2`, Boundary coral `#f24c53`, Nomad green `#00ca8e`, Vault yellow
   `#ffcf25`, Consul red `#e62b1e`, plus HashiCorp's greys (`#656a76`, `#3b3d45`, `#15181e`) and
   accent blue `#2b89ff`. The code comment says so ("HashiCorp-style identity tokens"). None of these
   values is used in the dashboard or the current site.
