<!-- source: design-systems/skills/design-system/brands/cognition.md v0.1 -->
---
version: 0.1
name: Cognition-Devin-design-system
description: "Cognition's brand: a warm off-white canvas (#F7F6F5), near-black ink (#141414), and one electric blue (#2600FF) used only on the single most important action. Display type is NB International Pro at weight 400 only. Labels are small uppercase IBM Plex Mono. Corners are square, borders are thin hairlines, and the page feels like a precise technical blueprint, not a glossy SaaS site. Two variants share it: Cognition corporate (cognition.ai, devinlinks.com) and Devin product marketing (devin.ai)."
sources: "cognition.ai, devin.ai, devinlinks.com (mattbergland/devin-links). Tokens read from their live CSS on 2026-10-19."

colors:
  canvas: "#F7F6F5"          # Cognition page background (warm off-white)
  surface: "#FCFCFC"         # cards, buttons, raised panels
  surface-white: "#FFFFFF"
  surface-alt: "#F2F5FA"     # cool tinted panel (logo walls, callouts)
  ink: "#141414"             # primary text (cognition.ai also uses pure #000)
  ink-secondary: "rgba(20,20,20,0.62)"
  ink-tertiary: "rgba(25,25,25,0.40)"
  button-ink: "#191919"      # filled neutral button background
  hairline: "rgba(20,20,20,0.18)"
  hairline-subtle: "rgba(0,0,0,0.06)"
  hairline-hover: "rgba(20,20,20,0.42)"
  accent: "#2600FF"          # Cognition electric blue (#20f). ONE CTA / active indicator per view.
  link-blue: "#005FCC"       # devin.ai inline accent text, light mode
  error: "#FA5050"
  # Devin product variant (devin.ai)
  devin-canvas: "#FCFCFC"
  devin-ink: "#191919"
  devin-ink-secondary: "rgba(25,25,25,0.56)"
  devin-wash: "#F8F8F8"
  devin-border: "rgba(0,0,0,0.08)"
  devin-tint-blue: "#E2EFFF"
  # Dark mode (devin.ai)
  dark-canvas: "#141414"
  dark-surface: "#1F1F1F"
  dark-ink: "#FFFFFF"
  dark-ink-secondary: "rgba(255,255,255,0.52)"
  dark-border: "rgba(255,255,255,0.08)"
  dark-link-blue: "#78BFFF"

typography:
  display-xl:   { fontFamily: NB International Pro, fontSize: 64px, fontWeight: 400, lineHeight: 1.0,  letterSpacing: -0.03em }  # devin.ai hero
  display-lg:   { fontFamily: NB International Pro, fontSize: 40px, fontWeight: 400, lineHeight: 1.04, letterSpacing: -0.03em }
  headline:     { fontFamily: NB International Pro, fontSize: 36px, fontWeight: 400, lineHeight: 1.1,  letterSpacing: -0.02em }  # cognition.ai h1 (24px/1.2 on mobile)
  title:        { fontFamily: NB International Pro, fontSize: 22px, fontWeight: 400, lineHeight: 1.25, letterSpacing: -0.01em }
  body:         { fontFamily: NB International Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.5 }
  body-serif:   { fontFamily: STK Bureau Serif,     fontSize: 16px, fontWeight: 400, lineHeight: 1.45 }  # cognition.ai long-form only
  button:       { fontFamily: NB International Pro, fontSize: 14-16px, fontWeight: 400, lineHeight: 1.2 }
  eyebrow:      { fontFamily: IBM Plex Mono, fontSize: 10-12px, fontWeight: 400, lineHeight: 1.5, letterSpacing: 0.15em, textTransform: uppercase }
  code:         { fontFamily: Geist Mono, fontSize: 13px, fontWeight: 400, lineHeight: 1.5 }

rounded:
  cognition: 0px         # buttons, link rows, social tiles, inputs on cognition.ai / devinlinks
  devin-button: 9999px   # devin.ai CTAs are pills
  devin-card: 8-16px     # devin.ai product screenshot frames and cards

spacing:
  base: 4px
  scale: [4, 8, 10, 14, 18, 24, 28, 36, 48, 56, 72, 96]
  content-max: 560px (link pages), ~760px (text column), 1200px (marketing)

motion:
  entrance: "fadeUp 0.7s cubic-bezier(0.16,1,0.3,1), staggered 0.1s / 0.25s / 0.45s"
  hover: "translateY(-2px) + background/border shift, 0.2s ease"
  reduced-motion: "honor prefers-reduced-motion (durations to 0.01ms)"
---

## Overview

Cognition makes Devin, the AI software engineer. The brand reads as **calm engineering precision**: a warm paper-like canvas, black ink, thin rules, square corners, and almost no color. The single splash of color is **Cognition electric blue `#2600FF`**, and its scarcity is what makes it work. Use it for the one primary action on a screen, the active nav marker, or focus rings, and nowhere else.

There are two closely related variants:

- **Cognition corporate** (cognition.ai, devinlinks.com, internal and event pages): `{colors.canvas}` #F7F6F5 background, square corners everywhere, outlined 1px buttons, a black filled "Try Devin" button, and visible vertical hairline grid lines with tiny numbered section markers (`01`, `02`) in mono. Long-form body text on cognition.ai is set in STK Bureau Serif.
- **Devin product** (devin.ai, product launches, feature pages): cooler `{colors.devin-canvas}` #FCFCFC, black **pill** primary CTA plus white outlined pill secondary, large product UI screenshots in 8–16px rounded frames, light and dark modes.

Default to **Cognition corporate** for anything Matt builds for Cognition (event pages, field/community tools, link hubs, internal dashboards). Use **Devin product** only for pages that sell or demo Devin itself.

**Key characteristics:**
- Warm off-white canvas, near-black ink, no gradients, no drop shadows on chrome.
- One electric blue element per view, max.
- NB International Pro at **weight 400 only**. Hierarchy comes from size and tracking, never bold. Do not let the browser synthesize bold.
- Small uppercase IBM Plex Mono eyebrows and labels with wide (0.15em) tracking.
- Square corners (corporate) and 1px hairline borders.
- Generous whitespace and a narrow, left-aligned column.

## Colors

### Brand and accent
- **Electric Blue** `{colors.accent}` #2600FF: primary CTA fill (with #FCFCFC text), active-nav tick, focus outline (2px, 3px offset), the accent-colored icon in one highlighted row. Never for large backgrounds, headlines, or decoration.
- **Button Ink** `{colors.button-ink}` #191919: filled neutral buttons ("Try Devin"). On hover, primary blue buttons turn to ink.

### Surfaces
- **Canvas** #F7F6F5: page background (corporate).
- **Surface** #FCFCFC: buttons, cards, rows. Translucent version `rgba(252,252,252,0.78)` over motif backgrounds.
- **Surface Alt** #F2F5FA: cool panel for logo walls and callouts.
- **Devin Canvas** #FCFCFC / **Wash** #F8F8F8: devin.ai page and section washes.

### Text
- **Ink** #141414: headlines and body.
- **Ink Secondary** `rgba(20,20,20,0.62)`: subheads, eyebrows, meta.
- **Ink Tertiary** `rgba(25,25,25,0.40)`: disabled, footnotes, section numbers.

### Lines
- **Hairline** `rgba(20,20,20,0.18)`: default 1px border on buttons, rows, tiles.
- **Hairline Hover** `rgba(20,20,20,0.42)`: hovered border.
- **Hairline Subtle** `rgba(0,0,0,0.06)`: page grid lines and dividers.

### Semantic
- **Error** #FA5050. Success and warning are not part of the marketing palette; use ink plus an icon, or borrow devin.ai product UI greens/reds only inside product mockups.

## Typography

### Font families
- **NB International Pro** (Neubau, licensed). Headings, body, buttons. The Regular cut is bundled at `cognition-assets/fonts/NBInternationalPro-Reg.woff2`; self-host it with `@font-face` + `font-display: swap` and `<link rel="preload">`. Fallback: `Arial, sans-serif`.
- **IBM Plex Mono** (OFL). Eyebrows, labels, section numbers, taglines. Bundled at `cognition-assets/fonts/IBMPlexMono-Regular.woff2`.
- **STK Bureau Serif** (licensed, not bundled). cognition.ai long-form body only. Fallback: `Georgia, serif`. Leave it out unless writing a long editorial page.
- **Geist Mono** (OFL, on Google Fonts / npm `geist`). Code snippets.

Only weight 400 is available. Never use `font-weight: 600/700` on NB International. If emphasis is needed, use size, ink vs. secondary ink, or an underline.

### Hierarchy
| Token | Size | Line height | Tracking | Use |
|---|---|---|---|---|
| display-xl | 64px | 1.0 | -0.03em | Devin product hero |
| display-lg | 40px | 1.04 | -0.03em | Section openers |
| headline | 36px (24px mobile) | 1.1 (1.2) | -0.02em | Cognition corporate h1 |
| title | 22px | 1.25 | -0.01em | Card titles |
| body | 16px | 1.5 | 0 | Default text, link rows |
| button | 14–16px | 1.2 | 0 | Button labels |
| eyebrow | 10–12px mono, uppercase | 1.5 | +0.15em | Taglines, section labels, `01`/`02` markers |

### Principles
- Negative tracking on display sizes, positive tracking on mono eyebrows. The contrast is the signature.
- Headlines are short and declarative ("Cognition operates Devin, the first autonomous software engineer."). Inline links in headlines get a thin underline, not color.

## Layout
- 4px base grid. Common steps: 8, 10, 18, 24, 36, 48, 56, 72, 96.
- **Link hub / single-purpose page:** one 560px left-aligned column, 72–96px top padding, stacked full-width rows with a 10px gap.
- **Corporate page:** left nav column + content column, with faint vertical hairline grid lines running the page height and mono section numbers in the gutter.
- **Product page:** 1200px container, hero text left, large product screenshot below.
- Mobile (<600px): 20px side padding, rows 52px tall, motif backgrounds removed.

## Elevation and depth
Flat. Depth comes from 1px hairlines and surface steps (#F7F6F5 → #FCFCFC), not shadows. The only "lift" is a 2px upward translate on hover. Product screenshots on devin.ai may carry a soft shadow inside their frame.

### Decorative depth
The **Cognition motif** (`cognition-assets/patterns/cognition-motif-left.png` / `-right.png`) can sit behind a hero at ~0.42 opacity, masked to fade out by 60% of the viewport height, with the center column kept clear. Hide it on mobile.

## Shapes
- Corporate: `border-radius: 0` on everything (buttons, rows, social tiles, inputs).
- Devin product: pill CTAs (`9999px`), 8–16px cards and screenshot frames.
- Never mix the two on one page.

## Components

### Buttons and link rows (corporate)
- **Primary:** fill `{colors.accent}`, text #FCFCFC, 1px border same color, square, 58px min height, 17px×18px padding, 16px NB International. Hover: fill and border go to ink, lift 2px. One per view.
- **Neutral filled:** fill #191919, text #FCFCFC, square. ("Try Devin")
- **Secondary:** fill `rgba(252,252,252,0.78)`, 1px hairline border, ink text. Hover: #FCFCFC fill, hairline-hover border, lift 2px.
- Optional leading 18px icon and a trailing arrow that fades in and slides 6px on hover.
- Focus-visible: 2px `{colors.accent}` outline, 3px offset.

### Buttons (Devin product)
- **Primary pill:** black fill, white text, ~44px tall, 20px horizontal padding.
- **Secondary pill:** white fill, 1px `{colors.devin-border}` border, ink text.

### Social / icon tiles
40×40 square, 1px hairline border, secondary-ink icon at 18px. Hover: ink icon, #FCFCFC fill, lift 2px.

### Navigation
Corporate: vertical text list in the left column, 16px NB International. The active item gets a 1px electric-blue tick to its left and blue text. The "Devin" link sits below as a small outlined square button.
Product: horizontal top bar with the Devin lockup left, text links, "Get a demo" text link, "Login" outlined pill, "Get started" black pill.

### Eyebrows and taglines
IBM Plex Mono, 10px, uppercase, 0.15em tracking, secondary ink. Placed above section lists ("PRODUCTS") or under the logo ("THE AI SOFTWARE ENGINEER").

### Logos
- `cognition-assets/logos/devin-lockup.svg`: "Devin by Cognition" lockup. Hero logo at ~226px wide.
- `cognition-assets/logos/cognition-lockup.svg`: Cognition wordmark. Footer at ~136px, 0.72 opacity, 1.0 on hover.
- `cognition-assets/favicon/`: animated Cognition-mark GIF favicon, 64px PNG fallback, 180px apple-touch-icon.
Never recolor, stretch, or add effects to the logos.

### Footer
Left-aligned: social tile row, then the Cognition lockup. 56px+ top margin.

## Do's and Don'ts

### Do
- Use #F7F6F5 + #141414 + exactly one #2600FF element.
- Self-host the bundled woff2 files and preload them.
- Use mono uppercase eyebrows to label sections.
- Keep corners square on corporate pages and borders 1px.
- Use real Cognition/Devin copy. Product name is "Devin"; the company is "Cognition". Devin is "the AI software engineer" / "your team's autonomous software engineer".
- Honor `prefers-reduced-motion`.

### Don't
- Don't use bold or semibold NB International, or let the browser fake it.
- Don't use the blue for headlines, backgrounds, gradients, or more than one CTA.
- Don't add drop shadows, glassmorphism, neon, or purple-to-blue gradients. It is not a generic AI-startup look.
- Don't round corners on corporate pages.
- Don't invent customer logos, metrics, testimonials, or features. Use only facts provided or published on cognition.ai / devin.ai.
- Don't use emojis in brand UI.

## Responsive behavior
- Breakpoints: 380px (compact), 600px (mobile), 700px+ (adds top padding).
- Touch targets ≥ 40px; link rows ≥ 52px on mobile.
- On mobile, drop decorative motifs and reduce the hero logo to ~210px.

## Starter CSS
```css
@font-face { font-family: 'NB International'; src: url('fonts/NBInternationalPro-Reg.woff2') format('woff2'); font-weight: 400; font-display: swap; }
@font-face { font-family: 'IBM Plex Mono'; src: url('fonts/IBMPlexMono-Regular.woff2') format('woff2'); font-weight: 400; font-display: swap; }
:root {
  --canvas: #F7F6F5; --surface: #FCFCFC; --ink: #141414;
  --ink-secondary: rgba(20,20,20,.62); --hairline: rgba(20,20,20,.18);
  --hairline-hover: rgba(20,20,20,.42); --accent: #2600FF;
  --font-display: 'NB International', Arial, sans-serif;
  --font-mono: 'IBM Plex Mono', ui-monospace, monospace;
}
body { background: var(--canvas); color: var(--ink); font: 400 16px/1.5 var(--font-display); -webkit-font-smoothing: antialiased; font-synthesis: none; }
.eyebrow { font: 400 10px/1.5 var(--font-mono); letter-spacing: .15em; text-transform: uppercase; color: var(--ink-secondary); }
```

## Known gaps
- Exact type scale for cognition.ai's research/blog pages and the Windsurf sub-brand isn't documented here.
- STK Bureau Serif and the bold NB International cuts aren't bundled. Ask before using an official file you don't have.
- Official brand guidelines from Cognition's design team, if Matt can share them, should override anything here.
