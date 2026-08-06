# ftsintensive.com

Single-page marketing site for the **Facing the Shadow Intensive for Men**, an event run by
Charis Counseling Center. Deployed free via GitHub Pages to the apex domain `ftsintensive.com`.
DNS is managed at Hover. No build step, no framework, no dependencies.

## Why this project exists

`ftsintensive.com` was previously configured as a Hover domain forward pointing to a page on the
Webflow-hosted counseling center site. Hover's forwarding is HTTP-only — it does not support HTTPS
— so Chrome's HTTPS-First behavior blocked the redirect with a "site doesn't support a secure
connection" interstitial, most visibly in Incognito windows.

Adding the domain to the existing Webflow site was ruled out: Webflow's multi-domain feature is
host-blind, so a secondary domain's root can only ever land on the default domain's root, not on a
deep path. A second Webflow site was ruled out on cost.

GitHub Pages solves it: free hosting, free auto-renewing SSL on a custom apex domain, and the bare
domain lands on real content rather than redirecting.

## Technical constraints

- Single self-contained `index.html`. Plain HTML and CSS.
- **No external requests of any kind** — no CDN fonts, no third-party scripts, no remote images.
  Everything ships in the repo.
- No npm, no build step, no framework. If a suggestion requires either, it's the wrong suggestion
  for this project.
- Must render correctly with JavaScript disabled.
- Mobile-first CSS. Base styles for the smallest viewport, then `min-width` media queries upward.
  Responsive down to 375px.
- Semantic HTML: one `h1`, no skipped heading levels, real landmark elements (`main`, `section`).
- WCAG AA contrast minimum. Visible keyboard focus on every interactive element — never
  `outline: none` without a replacement.
- All motion disabled under `@media (prefers-reduced-motion: reduce)`.
- Repo is **public** (GitHub Pages requires this on a free GitHub account). Never put credentials,
  API keys, or private information in this folder.

## Design governance

**`DESIGN.md` is the single source of truth for every visual decision.** Do not introduce any
color, font size, weight, spacing value, or radius that isn't defined there. If a needed value is
missing, stop and ask — do not improvise one.

Reference images live in `design/`. Where a reference image and `DESIGN.md` disagree, `DESIGN.md`
wins; flag the discrepancy rather than silently picking one.

## Content rule

**Never invent event details.** Dates, times, location, pricing, facilitator names, credentials,
bios, and the registration URL come from the user only. If any are missing, leave an obvious
`TODO` placeholder and say so — do not generate plausible-looking substitutes.

## Working style

- The user is new to code, git, and the terminal. Explain what each file does and why, in plain
  language, without jargon. When running a command, say what it does before running it.
- Before committing, confirm the page renders correctly in a browser.
- Prefer showing a short plan and getting approval over making sweeping unrequested changes.
- When presenting options, lead with the top two ranked by fit, not an open-ended list.

## Out of scope for Claude Code

These are done by the user outside this tool. Do not attempt them, and do not report them as
complete:

- Hover DNS record changes (web UI)
- GitHub Pages repository settings, custom domain, Enforce HTTPS (web UI)
- GitHub account-level domain verification (web UI)
- Figma design work and exporting reference PNGs
- Extracting brand tokens from the Webflow Designer
- Webflow 301 redirect configuration

Claude Code's scope: the contents of this folder, git operations, and `gh` CLI operations.

## Definition of done

`https://ftsintensive.com` loads the page with a valid certificate and no browser warning,
including in a Chrome Incognito window and on iOS Safari.
