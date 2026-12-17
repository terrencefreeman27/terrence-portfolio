# DESIGN.md: terrence-portfolio

Design system for Terrence Freeman's portfolio. Written for coding agents. The repo is ground truth; the live site was captured to cross-check it.

## Sources and confidence

- Live site: https://terrence-portfolio-two.vercel.app/ (Vercel auto-deploy of `main`; any push to main publishes).
- Captured 2026-12-14 with Firecrawl (`branding` + `markdown` + full-page screenshot at 1920px wide, `maxAge: 0`) of `/` and `/projects/cloudmart`. Both screenshots were opened and inspected. Mobile (390px) and hover/focus states were NOT captured live; they come from the class names in source.
- Repo: ~/Projects/terrence-portfolio (Vite 8, React 19, react-router-dom 7, Tailwind 3.4, oxlint). Files read: `tailwind.config.js`, `src/index.css`, `index.html`, `src/components/*.jsx`, `src/pages/ProjectCaseStudy.jsx`, `src/layouts/RootLayout.jsx`, `PRODUCT.md`.
- Labels used below: **[exact]** = copied from repo config or class names. **[default]** = Tailwind v3 default scale value. **[observed]** = measured on the live capture. **[estimate]** = visual guess; do not treat as a token.
- Firecrawl's branding output claimed a "shadcn" component library. That is wrong: there is no shadcn in this repo. Ignore it.

## Register

Dark, drafting-table / architectural-schematic look. Square edges, hairline borders, mono coordinate labels, one decorative motif (the systems rail). No gradients, glows, blurred blobs, soft shadows, rounded cards or pill chips; the source comments call each of these out as deliberately avoided. Page is dark-only; there is no light theme and no theme toggle.

## Color tokens [exact: tailwind.config.js]

| Token | Hex | Role |
|---|---|---|
| `ink` | #0f172a | Base page background (`body` is `bg-ink`). Work section, header (at 80% alpha). |
| `ink-deep` | #0a0f1c | Bookend sections: Hero, Now, Footer. Secondary-button fill in Firecrawl capture. |
| `ink-raised` | #161f37 | Lifted content panels: What I Build, About. |
| `brand` | #4f46e5 | Primary CTA fill. `brand-light` #818cf8 for CTA hover, hero eyebrow, footer heading, focus ring in Hero/Footer. `brand-dark` #3730a3 is defined, unused in components. |
| `accent` | #38bdf8 | Section eyebrows, "Now" live dot, monogram/menu hover and corner ticks. `accent-light` #7dd3fc: text links, status badges, header focus ring. `accent-dark` #0284c7 defined, unused. |
| `muted` #64748b, `surface` #f8fafc | | Defined in config; no use found in `src/`. Do not build on them. |

Text and hairlines use Tailwind's default slate scale [default]: `white` headings; `slate-300` #cbd5e1 body on dark and nav; `slate-400` #94a3b8 secondary copy; `slate-500` #64748b labels; `slate-600` #475569 and `slate-700` #334155 faint metadata and separators.
Hairlines are white at low alpha [exact]: `border-white/5` section tops, `/10` header and dividers, `/15` list rules and secondary buttons, `/20` icon boxes. Hero secondary button uses `border-slate-600` (hover `slate-400`).

Section background rhythm (adjacent sections never share a value): Hero ink-deep, Work ink, What I Build ink-raised, Now ink-deep, About ink-raised, Footer ink-deep. Observed on the live screenshot.

## Typography [exact: tailwind.config.js, src/index.css]

Fonts load from Google Fonts via `@import` at the top of `src/index.css`. Do not add weights outside these.

| Family | Tailwind class | Weights loaded | Use |
|---|---|---|---|
| Syne | `font-display` (fallback IBM Plex Sans, system-ui) | 500-800 | All headings, wordmark, big section numerals |
| IBM Plex Sans | `font-sans` (default via `body`) | 400-700 | Body, nav, buttons |
| IBM Plex Mono | `font-mono` | 400-600 | Eyebrows, labels, tech lists, status badges, rail coordinates |

Scale in use [default Tailwind sizes, classes exact]:
- H1 (hero): `font-display text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white` (observed 60px at desktop).
- H2 (section): `font-display text-3xl sm:text-4xl font-bold tracking-tight text-white` (observed 36px).
- H3 (project): `font-display text-2xl sm:text-3xl font-bold tracking-tight`. Case-study H2: `text-xl font-bold` (20px observed).
- Lead: `text-lg sm:text-xl text-slate-300`. Body: `text-sm/text-base leading-relaxed text-slate-400`.
- Eyebrow: `font-mono text-xs uppercase tracking-[0.2em]` in accent (section) or brand-light (hero/footer).
- Micro-label: `font-mono text-[11px] uppercase tracking-widest text-slate-500/600`.
- Big section numeral: `font-display text-6xl sm:text-7xl lg:text-8xl font-extrabold text-white/10`, hidden below `sm`, `aria-hidden`.

## Layout and spacing [exact classes; 4px base]

- Container: `mx-auto max-w-6xl px-6 sm:px-8` (1152px max, 24px/32px gutters). Sections add `lg:pl-16` to clear the systems rail. Case study page: `max-w-3xl px-6 py-16 sm:py-20`. Prose width caps: `max-w-2xl`, `max-w-prose`.
- Section padding: `py-20 sm:py-28` (Work, Now); Footer `py-16 sm:py-20`; Hero `py-24 sm:py-32 lg:py-40`.
- Anchors: `scroll-mt-20` on sections (sticky header offset). Section ids: `work`, `build`, `now`, `contact`.
- Breakpoints [default]: `sm` 640px, `lg` 1024px. Hero is one column below `lg`, `grid-cols-[1.1fr_1fr]` at `lg`. Text is centered on mobile hero, left-aligned from `sm`.
- Shell: `RootLayout` = sticky Header, `main`, Footer in a `flex min-h-screen flex-col`.

## Shape, depth, motion

- Radius: none. Buttons, badges, panels, images are square. `rounded-sm` (2px) appears only on focus-ring links. A `rounded-card` (2px) token exists in config but is unused.
- Shadows: none. Depth comes from the three ink values and hairlines.
- Focus: `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent` (or `brand-light` in Hero/Footer) `ring-offset-2 ring-offset-ink`. Every interactive element carries it.
- Motion [exact: tailwind.config.js]: `animate-fade-up` 0.7s ease-out, translateY(0.75rem) to 0, staggered with `[animation-delay:100ms|200ms|300ms|400ms]` in hero; `animate-pulse-node` 3.2s, opacity 0.4-1, only the single "Now" live dot; `animate-draw-line` 1.4s for SVG diagram lines (`pathLength="1"`). Hover transitions use `transition-colors`; the arrow in text links nudges `group-hover:translate-x-1`. Animate only opacity and transform. `prefers-reduced-motion` disables all three animations in `src/index.css`; keep that.

## Components

All patterns below are [exact] classes from source unless marked.
- **Primary button:** `bg-brand px-6 py-3 text-sm font-semibold text-white hover:bg-brand-light` (project cards use `px-5 py-2.5`), square. Trailing `→` in a `span aria-hidden`.
- **Secondary button:** `border border-slate-600 px-6 py-3 text-sm font-semibold text-white hover:border-slate-400 hover:bg-white/5` (hero). In project cards: `border-white/15 px-5 py-2.5 hover:border-white/30 hover:bg-white/5`.
- **Text link:** `text-sm font-semibold text-accent-light hover:text-accent`, with arrow.
- **Status badge:** `border border-accent/30 px-2 py-0.5 font-mono text-[11px] uppercase tracking-widest text-accent-light`. Labels come from `STATUS_LABELS` in `src/data/projects.js` (live-demo, runs-locally, in-progress, archived).
- **SectionHeading:** big numeral + mono eyebrow + display H2 + short accent hairline (`mt-5 h-px w-12 bg-accent`, `aria-hidden`) + optional `text-slate-400` description (`src/components/SectionHeading.jsx`). Use it for every major section.
- **Featured project panel:** `border border-white/5 p-6 sm:p-8`, hover `border-white/15 bg-ink-raised` via `transition-colors`. No shadow, glow, or radius. Text in `lg:col-span-7` and screenshot in `lg:col-span-5` when `heroImage` is set; stacked below `lg`.
- **Footer mark:** decorative "TF" monogram (same classes as the header monogram) at the right of the copyright row, in page flow, `aria-hidden`, not a link. Hover `-translate-y-0.5`; `motion-reduce` keeps it still.
- **TechList:** mono, slash-separated plain text, never chips (`src/components/TechList.jsx`).
- **SystemRail:** vertical hairline with ticks and mono coordinates, left edge, `hidden lg:block`, decorative. The single recurring motif.
- **BackgroundGrid:** 64px grid of `rgba(148,163,184,0.6)` lines at `opacity-[0.05]`. No glows.
- **Header:** sticky, `border-b border-white/10 bg-ink/80 backdrop-blur-md`, monogram "TF" box with corner brackets, nav (Work, Build, Now, Resume, Contact), mobile menu toggle below `sm`.
- **Portrait:** `aspect-[3/4] border border-white/10 object-cover`, `max-w-[18rem] sm:max-w-sm`, with two 16px corner ticks (accent-light/70 top-left, white/25 bottom-right).
- **List item:** `border-t border-white/15 pt-5` with mono micro-label above text.
- **Case study:** back link, badge, display H1, tagline, TechList, link row, lead paragraph under a `border-t border-white/10`, then sections each `border-t border-white/10 pt-8`. Tables sit in `overflow-x-auto` with `min-w-[640px]`, header cells mono uppercase `text-slate-400`.

## Imagery

Real portrait at `/terrence-freeman.jpg` (900x1200). Favicon `/favicon.svg`. Resume PDF `/Terrence-Freeman-Resume.pdf`. Diagrams are inline SVG in the line-and-tick grammar.

Project screenshots are allowed only when they are real captures of that project's own demo or repo. They live in `public/projects/<slug>.jpg` (1440x900 captures), are set as `heroImage` in `src/data/projects.js`, and render in Featured Projects as `aspect-[16/10] border border-white/10 object-cover object-top` with the portrait's two corner ticks. A project without a real capture keeps `heroImage: null` and shows no image and no empty frame. No placeholders, mockups, stock photos, or illustrations.

## Content constraints

`PRODUCT.md` forbids invented facts, metrics, credentials or testimonials. Every claim must appear in its Evidence on Hand list. New projects go in `src/data/projects.js` and `PRODUCT.md`.

## Unresolved

- Mobile spacing is inferred from classes, not captured live. Hover states are from source only.
- Light-theme tokens (`surface`, `muted`) are defined but unused; no light mode exists.
- Spacing between hero elements (`mt-4`, `mt-5`, `mt-10`) is exact in source but not re-measured.

## Rules for agents

1. Use only the tokens above. Colors come from `tailwind.config.js` names (`ink`, `brand`, `accent`…) and Tailwind's slate scale. No raw hex in components.
2. Do not add colors, fonts, font weights, radii or shadows without updating this file and `tailwind.config.js` in the same change.
3. Keep it square and flat: no gradients, glows, rounded cards, pill chips, drop shadows, emoji, stock imagery, or illustrations. Real project screenshots are the only allowed project imagery (see Imagery).
4. Headings use Syne, labels and tech lists use IBM Plex Mono, everything else IBM Plex Sans.
5. Adjacent sections must not share a background value. Follow the Hero / Work / Build / Now / About / Footer rhythm.
6. Every interactive element gets the focus-visible ring. Keep `prefers-reduced-motion` handling for any new animation; animate only opacity and transform.
7. Reuse `SectionHeading`, `TechList`, `SystemRail` and `BackgroundGrid` before writing new patterns.
8. Before calling UI work done: run the dev server (`npm run dev`), take Playwright screenshots at 390px and 1440px wide, and compare them against this file (palette, fonts, section rhythm, no horizontal overflow at 390px). Run `npm run lint`.
9. Never push to `main` without explicit approval; it publishes the live site.
