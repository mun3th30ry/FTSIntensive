# DESIGN.md — ftsintensive.com

Source: Charis Counseling Center's live Webflow style guide
(`https://charis-counseling.webflow.io/style-guide`), extracted 2026-08-05. Raw extraction notes
are in [`tokens-raw.md`](tokens-raw.md) in the repo root if you ever want to see exactly where a
number came from.

This file is the single source of truth for every visual value used in `index.html`, per the rule
in `CLAUDE.md`. Nothing gets built with a color, size, spacing, or radius that isn't written down
here.

**This site is mobile-first.** Every value below is written base-first for the smallest phone
(down to 375px wide), then gets *larger* as the screen widens, using `min-width` media queries.
That's the opposite direction from how Webflow's own CSS is written (Webflow starts at desktop and
shrinks down), so every number below has already been flipped around for you — you shouldn't need
to re-derive anything from the raw file.

---

## Decisions log

Four things were flagged after the first token pull. All four are now resolved:

1. **Fonts** — self-hosted. Karla and Spectral `.ttf` files are saved in the `Fonts/` folder at
   the repo root. See the Fonts section below for which specific weight files this project
   actually uses.
2. **Heading scale regression (h1–h3 smaller on desktop than tablet)** — smoothed out. Desktop
   now holds at the tablet size instead of shrinking back down; see the heading table below.
3. **Small spacing tokens (heading-to-paragraph gaps, etc.)** — not defining these now. We'll
   handle small gaps case-by-case once we're actually laying out the page.
4. **Radius scale** — accepted as-is (5px / 10px, see Radius section).

---

## Colors

Named colors, straight from Charis's design system. Names are theirs; I haven't renamed anything.

| Token | Value | Used for (on source site) |
|---|---|---|
| `black` | `#000000` | link/border defaults |
| `white` | `#ffffff` | button text on colored backgrounds |
| `blue` (a.k.a. "charis blue") | `#5a6b7d` | primary button background, links |
| `dark-blue` | `#333d47` | h2 and h5 heading color |
| `dark` | `#23282f` | h3, h4, h6 heading color; body text color |
| `purple` | `#433943` | h1 heading color |
| `sand` | `#efebe6` | background tint |
| `green` | `#98a594` | accent |
| `rust` | `#9a6852` | accent |
| `light-purple` | `#c7bdc7` | tint/border |
| `light-blue` | `#dce0e5` | tint/border |
| `light-rust` | `#dcc6bc` | tint/border, error background |
| `light-green` | `#d4dad3` | tint |
| `dark-rust` | `#5e3f31` | accent (dark variant) |
| `dark-green` | `#4e594a` | accent (dark variant) |
| `charis-blue-darker` | `#242a32` | dark accent |
| `neutral-dark` | `#52504f` | secondary text |
| `neutral-darkest` | `#080504` | primary text (alt system) |
| `navy` | `#465462` | **new in v2 Figma mockup** (`design/Figma Exports/FTS Intensive Wirefreame Landing Page - Desktop.png`) — hero section background, inverted section background, solid button fill on light backgrounds. Sampled directly from the export; distinct from `dark-blue` (#333d47), not a substitute for it. |

**Page background/text scheme** (a separate small set used for whole-section theming):

| Token | Value |
|---|---|
| `scheme-background` | `#ffffff` |
| `scheme-text` | `#080504` |
| `scheme-border` | `#08050426` (black at 15% opacity) |
| `scheme-foreground` | `#f2f2f2` |

**Opacity variants of black**, used for subtle borders/tints rather than solid grays:

| Token | Value |
|---|---|
| `neutral-darkest @ 5%` | `#0805040d` |
| `neutral-darkest @ 15%` | `#08050426` |
| `neutral-darkest @ 60%` | `#08050499` |
| `rust @ 25%` | `#9a685240` — sampled from the boxed-card border in the v2 mockup (rust at reduced opacity over `sand`, rather than the neutral `scheme-border` used elsewhere) |
| `transparent` | `#fff0` (fully transparent white) |

**Before using any color pairing** (text on a background), check it against WCAG AA contrast —
per `CLAUDE.md` this is a hard requirement, not optional polish.

---

## Typography

### Fonts

Self-hosted from `Fonts/` at the repo root (no external requests). The folder has the full Karla
and Spectral families (every weight, plus italics), but this page only needs a handful of those
files — the rest can stay in the folder unused, or be deleted later if we're sure nothing else
will need them.

- **Headings:** `"Spectral", Georgia, "Times New Roman", serif` — needs `Fonts/Spectral-SemiBold.ttf`
  (weight 600, the only heading weight used)
- **Body, buttons, links:** `"Karla", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif` —
  needs:
  - `Fonts/Karla-Light.ttf` (300 — default paragraph/body text)
  - `Fonts/Karla-Regular.ttf` (400 — links)
  - `Fonts/Karla-Medium.ttf` (500 — buttons)

If the actual page copy ends up needing bold emphasis, italics, or another weight, pull the
matching file from `Fonts/` at that point rather than converting the whole family up front.

The `.ttf` files are larger than they need to be for the web (a proper `@font-face` setup usually
uses `.woff2`, which is roughly 30–50% smaller). Since this is a small, short page, shipping the
four `.ttf` files above as-is is a reasonable start — we can convert them to `.woff2` later if page
load speed becomes a concern, but that's a nice-to-have, not a blocker.

### Headings — h1 through h6

Weight is **600** for every level. Colors and sizes per level below. All values are `rem` (1rem =
16px browser default). Mobile-first: read left to right as the screen gets wider.

| Level | Color | Mobile (< 480px) | ≥ 480px | ≥ 768px | ≥ 992px (desktop) | Line-height |
|---|---|---|---|---|---|---|
| h1 | purple | 2.1rem (33.6px) | 2.5rem (40px) | 3.25rem (52px) | 3.25rem (52px) | 1.2 |
| h2 | dark-blue | 1.8rem (28.8px) | 2rem (32px) | 2.75rem (44px) | 2.75rem (44px) | 1.2 |
| h3 | dark | 1.5rem (24px) | 2rem (32px) | 2.25rem (36px) | 2.25rem (36px) | 1.2 |
| h4 | dark | 1.5rem (24px) | 1.5rem (24px) | 1.75rem (28px) | 1.8rem (28.8px) | 1.4 → 1.3 at ≥992px |
| h5 | dark-blue | 1.25rem (20px) | 1.25rem (20px) | 1.5rem (24px) | 1.5rem (24px) | 1.4 |
| h6 | dark | 1.125rem (18px) | 1.125rem (18px) | 1.25rem (20px) | 1.25rem (20px) | 1.4 |

h1–h3 hold at their tablet size on desktop rather than shrinking back down (the source site's
desktop values were smaller than tablet — smoothed out here so the scale never goes backwards).

No letter-spacing on any heading level (source doesn't set one).

### Body text

| Style | Font size (all breakpoints unless noted) | Weight | Line-height | Notes |
|---|---|---|---|---|
| Paragraph (default) | 1.3rem (20.8px) | 300 | 1.4 below 992px, 1.6 at ≥992px | The base "paragraph" style |
| Paragraph — small variant | 1.2rem (19.2px) | 300 | 1.3 | Centered text |
| Paragraph — large variant | 1.7rem (27.2px) | 300 | 2.3rem (36.8px) | For a lead/intro paragraph |
| Text — tiny | 0.85rem (13.6px) | 300 | — | Fine print |
| Text — small | 1rem (16px) | 300 (or 500/600/700 with a weight modifier) | — | |
| Text — regular | 1.2rem (19.2px) | 300 | — | Color: `dark` |
| Text — medium | below 768px: 1.3rem (20.8px); ≥768px: 1.4rem (22.4px) | 300 | — | |
| Text — large | below 768px: 1.5rem (24px); ≥768px: 1.6rem (25.6px) | 300 | — | |

Font weights available as modifiers on any body text: **300** (light/default), **400** (normal),
**500** (medium), **600** (semibold), **700** (bold), **800** (extra bold).

### Buttons

One button style, Karla font:

| Property | Value |
|---|---|
| Font size | 1.2rem (19.2px) |
| Font weight | 500 |
| Background | `navy` (updated in v2 — was `blue`; see Colors and Buttons v2 below) |
| Text color | `white` |
| Border radius | 5px (see Radius section) |
| Padding | 0.75rem 1.5rem (12px 24px) |

**Small variant:** padding 0.5rem 1.25rem (8px 20px), font size 1rem (16px), same radius/colors.

**Secondary variant** (outline style): 2px `blue` border, `black` text, transparent background. For
dark backgrounds, see the **light-outline** modifier under Buttons v2 instead — it uses white,
not blue/black, for contrast.

### Links

| Style | Font | Size | Weight | Decoration |
|---|---|---|---|---|
| Inline text link | Karla | 1.2rem (19.2px) | 400 | underline, color `blue` |
| Plain `.link` (size inherited from context) | Karla | — | — | underline, color `blue` |

---

## Spacing

Only three named spacing values exist as real tokens on the source site. There's no equivalent
named value for smaller gaps (e.g. between a headline and the paragraph under it) — we'll decide
those case-by-case once we're laying out the actual page.

| Token | Value | Use |
|---|---|---|
| `page-padding` | 64px | Left/right breathing room at the page edge |
| `section-padding-medium` | 80px | Vertical space around a typical section |
| `section-padding-large` | 112px | Vertical space around a major/hero section |

These are desktop values. On the source site they shrink at narrower widths — mobile-first
version:

| Token | Mobile (< 768px) | ≥ 768px (desktop) |
|---|---|---|
| `section-padding-medium` | 32px (2rem) | 80px (5rem) |
| `section-padding-large` | 48px (3rem)* | 112px (7rem) |

\* The source site doesn't shrink `section-padding-large`'s vertical padding on the smallest
screens — it only adds horizontal margin instead. I picked 48px as a reasonable mobile value to
keep the scale proportional; flag it if you'd rather match the source exactly (which would mean
no reduction at all below 992px, only at 768–991px it drops to 64px/4rem).

`page-padding` on the source site is actually a percentage (5% of viewport width, dropping to 2%
on the smallest phones) rather than a fixed 64px — worth keeping as a percentage here too, so the
gutter scales with the screen instead of staying a fixed size.

### Section rhythm modifiers

Two situations come up often enough to name, both built from `section-padding-large` rather than
a new value:

1. **Tightening the gap between two adjacent sections.** Default section-to-section spacing is
   `section-padding-large` on both sides of the boundary (each section's own top/bottom padding).
   To pull two sections closer, halve one or both sides:
   - `tight-top` — halves a section's top padding only
   - `tight-bottom` — halves a section's bottom padding only
   - Halve *both* adjoining sides (bottom of the section above + top of the section below) to cut
     the total visual gap by 50% while keeping the reduction symmetric. Halve just one side if you
     want the boundary to read as "belonging" to one section more than the other.
2. **Gap between flowing body copy and a boxed card that follows it in the same section.** Use the
   full `section-padding-large` value (not the smaller default rhythm between ordinary paragraphs)
   — this matches the weight of the hero → first-section transition, so a boxed callout gets the
   same sense of a "new beat" starting.

---

## Radius

No single consistent scale existed on the source site — corner rounding varied component to
component with no clear scale connecting them. Using the two values that show up most on real,
visible elements:

| Token | Value | Use |
|---|---|---|
| `radius-small` | 5px | Buttons (default) |
| `radius-medium` | 10px | Images, cards, secondary small buttons |
| `radius-pill` | 100px | Pill-shaped elements, if needed |
| `radius-circle` | 50% | Perfectly circular elements (e.g. an avatar), if needed |

---

## Container / max-width scale

Used to keep text and content from stretching too wide on large screens. All values below are
consistent whether you reach them through Webflow's "container" naming or its "max-width" naming
— they're the same numbers under two different class-name schemes on the source site.

| Value (rem) | Value (px) |
|---|---|
| 20rem | 320px |
| 25rem | 400px |
| 30rem | 480px |
| 35rem | 560px |
| 48rem | 768px |
| 64rem | 1024px |
| 80rem | 1280px |

For a single-page site like this one, we'll likely only need one or two of these (probably 48rem
or 64rem for the main content column) — I'll confirm the exact one once we're laying out the page.

## Section variants
- default:  transparent background, body text color
- boxed:    bordered card, subtle tint background (#efebe6),
            radius + padding from spacing scale
  - **wide modifier** (opt-in, not the boxed default): uses the standard `container` width
    (64rem) instead of the narrower `container--narrow` (48rem) reading width that regular
    body-copy sections use. Apply case-by-case, when a specific boxed instance should visually
    stand apart from the column width of the sections above/below it — most boxed cards should
    stay at the narrow width to match the surrounding text measure.
- inverted: **navy background (#465462, updated in v2 — see Colors)**, white text (#ffffff),
            CTA button uses the light/outline variant (see Buttons v2 below)
  - The hero section also uses this navy/white theming, even though it isn't wrapped in
    `.section--inverted` — it's a bespoke split layout, not a plain content section.

## Buttons v2 (mockup addition)

The original single primary button style is now differentiated by what it sits on:

- **On a light background** (boxed card, sand): solid `navy` fill, white text — same shape/size
  as the original primary button, just a new fill color.
- **On a dark/navy background** (hero, inverted section): outline style, but with a **white**
  border and white text rather than the existing secondary variant's blue border/black text. This
  is a new light-outline modifier, not a replacement for the existing (light-background) secondary
  variant.

## Two-column body-copy layout (mockup addition)

"You don't have to keep fighting the same battle alone" and "Wondering if you're in the right
place?" no longer use a single centered narrow column. Heading sits in its own left column (~40%
width), body paragraphs in a right column (~60% width), both top-aligned, with a generous gap
between them. Collapses to a single stacked column (heading, then paragraphs) below the desktop
breakpoint — no tablet/mobile version exists in the Figma export, so the stacking behavior is
inferred to fit this project's existing mobile-first methodology, not extracted pixel-for-pixel.

## Boxed card v2 — centered content

The boxed variant's content (heading, paragraph, button) is now center-aligned rather than
left-aligned. Border color changes from `scheme-border` to `rust @ 25%` (see Colors) — this is
specific to the boxed card, not a global border-color change. The closing-CTA section is now
itself a boxed card (previously plain/unboxed), with its reassurance line upgraded from the h4
type style to a large serif heading (h2/h3 scale) inside the box.

## Wide-20 container modifier

`container--wide-20`: 20% wider than the standard `container` (64rem → 76.8rem). A one-off
multiplier, not a new step in the general container scale — apply case-by-case, not by default.
Currently used on three sections: both two-column split sections ("You don't have to keep
fighting..." and "Wondering if you're in the right place?") and the "why commit" trio. In the
two split-column sections, widening the container gives both columns 20% more room to expand
into evenly — the column ratio/structure itself doesn't change. In the trio, it widens all three
columns evenly the same way.

## "Why commit" trio — corrected sub-heading sizing

After the first build (which used the page's default h3 scale — too large compared to the
mockup): the three sub-headings (e.g. "We cover a lot of ground in a condensed period of time")
use the **h5** size scale (1.25rem, 1.5rem at ≥768px) and `dark-blue` color, not the full h3
scale — kept as real `<h3>` elements for correct heading hierarchy under the section's h2, just
sized down.

## Checklist icon v2

Replaces the circle-outline checkmark with a filled `light-rust` circle badge containing a
heart-shaped cutout in the section's own background color (navy, since this only appears in the
inverted "Recovery isn't just about stopping a behavior" section).

## Section image v2 — full-bleed, square corners

The group-room photo in "What the three days will feel like" drops the contained/rounded-corner
treatment (`radius-medium`) in favor of sharp corners at the same width as the surrounding text
column (page-padding gutters, no extra narrowing).

## Supporting / reassurance text

A short line styled like a heading but not structurally one — e.g. a reassurance sentence above
a closing CTA where the section has no visible h2/h3 of its own. Real headings still can't skip a
level (CLAUDE.md), so this reuses a heading type style (color `dark`, sizes per the heading
table) on a `<p>`, not a literal heading element. **Updated in v2:** now sized at the h3 scale
(previously h4), since the closing CTA's reassurance line reads as a large statement inside its
boxed card, not a small aside. Leave 3em of space between this line and the button
that follows it.