# ABC brand summary (sourced)

This file records the brand rules used to build this visual bible. Values are copied from the Notion ABC Branding Guide and its child pages. Nothing here is invented. Items the guide does not specify are listed as gaps.

The guide itself notes that much of the November 4 draft was observed from [agenticbusinessschooled.com](https://agenticbusinessschooled.com) or inferred from the site, and that some approval labels are preserved. Those source labels are kept below.

## Notion pages used

Parent:

- [ABC Branding Guide](https://app.notion.com/p/40f9d41b8dd78130afa0fd220a71687e) (under SBS). Last fetched 30 November 2026.

Children, all linked from that parent:

- [Voice, Audience & Messaging](https://app.notion.com/p/4129d41b8dd7810e9a19fa4316868737)
- [Visual System](https://app.notion.com/p/4129d41b8dd781e7bff8ef2b31dcec1a)
- [Logos & Usage](https://app.notion.com/p/4129d41b8dd781c79637e65f2ad9dbba)
- [Ad Creative, Examples & Specs](https://app.notion.com/p/4129d41b8dd781f4b82af816aa356de4)
- [Editorial Bio Portraits](https://app.notion.com/p/4129d41b8dd78195afc7cf18e6a7632b)
- [People & Character Illustrations](https://app.notion.com/p/4269d41b8dd781afb327ce4af043871d)
- [WHAT Workflow Diagrams](https://app.notion.com/p/4279d41b8dd78143ac54f66b1e710a57)
- [Article & Explainer Images](https://app.notion.com/p/4289d41b8dd78168b8bed16e45452a92)

Related (not used as a source of palette or type values):

- [How to Create a New Visual Bible (LLM Guide)](https://app.notion.com/p/4199d41b8dd781e299a1cdd9ce26bfa5)
- [How to Build an HTML Review Page (Stills and Clips)](https://app.notion.com/p/4289d41b8dd781039d2cef29fc032468)

A local copy of the November branding package (HTML guide, logo, swatches, type, UI and example creative) was already on the box at `/workspace/art-director/brand-guide/`. Official files in `sources/branding/` were copied from there, except the character illustrations, bio-portrait reference and WHAT GIF, which were downloaded from the Notion pages above.

The parent page also points at a [Drive folder](https://drive.google.com/drive/folders/18gqM_lLvDdPvbL7Far7cQAVASiysgJnD) and an earlier [Google Doc draft](https://docs.google.com/document/d/1VJrPDQeaPj1IVk2ZseWF2mzjcIWj-G7MHn3Mky7-CUU/edit). This bible uses the Notion pages as the current written source.

## Brand in one line

Dark, neon-pink, “terminal meets neon sign” look. Plain-spoken, builder-first, no hype. The site's own description: “A plain-spoken guide to agentic AI for builders, operators, and business leaders.” (Voice, Audience & Messaging, §1.)

The current name is **The ABC of Agentic AI**. The official logo wordmark is still “agentic business schooled.”

## Color palette

All values in the first table come from the site's CSS variables (`:root`) unless marked otherwise. Source: Visual System, §9.

| Role | Name | Hex | RGB | Notes |
| --- | --- | --- | --- | --- |
| Background / paper | Void | `#07070D` | 7, 7, 13 | Page background; also the default ad canvas. Used as `paper.rgb` in `style.json`. |
| Surface | Surface | `#0D0D1A` | 13, 13, 26 | Raised panels, table headers, diagram stage chips |
| Card | Card | `#0E0E18` | 14, 14, 24 | Cards, blockquotes, agent and tool cards |
| Code | Code | `#111120` | 17, 17, 32 | Code blocks |
| Border | Border | `#1C1C2E` | 28, 28, 46 | Card and divider lines (dim variant `#141420`) |
| Primary accent | ABC Pink | `#E319CF` | 227, 25, 207 | Buttons, eyebrows, emphasis words, bullets, glows, character brackets. sRGB called out on the character page. |
| Accent dark | Pink Dim | `#6F0A65` | 111, 10, 101 | Defined in CSS; use sparingly (shadows, shapes, agent pills, dim connectors) |
| Link | Link Pink | `#F06AE4` | 240, 106, 228 | Inline links (lighter pink) |
| Heading / on-dark | White | `#FFFFFF` | 255, 255, 255 | Headlines, logo text, primary art. Used as `ink.color`. |
| Body text | Text | `#DCDCE8` | 220, 220, 232 | Body copy on dark. Never pure white for body. |
| Muted | Muted | `#58586E` | 88, 88, 110 | Secondary labels, footer. Low contrast: fine for small labels, not for ad claims. |

Additional colours specified only on the WHAT Workflow Diagrams page (§4):

| Role | Hex | Notes |
| --- | --- | --- |
| Human-lane card | `#220A24` | Pink-tinted card with a pink border |
| Tool pill outline | `#9696AC` | Outlined grey pill, white text |

Effects (Visual System §9; not solid swatches):

- Pink glow: pink at 40% opacity, `rgba(227,25,207,0.4)`, used as a soft outer glow on buttons and card hovers. (Buttons also mention 0 0 24px at 45% pink.)
- Page background wash: a faint purple radial wash, about `rgba(120,0,200,0.12)`, at the top, and a 60px grid of `#1C1C2E` lines at about 35% opacity.

Usage ratio (guideline): about 80% near-black, 15% white and light grey text, 5% pink.

Imagery colours observed on hero art, not in CSS: near-black `#050009`, white pixel shapes, and neon pink strokes that look slightly warmer and more rose than `#E319CF`. Exact values were not sampled reliably. For ads, use `#E319CF` as the single pink.

Do not use: the favicon's purple `#7C6AF7` on `#0D0F14`. It is not part of the main site palette.

## Typography

Site fonts, from CSS (Visual System §10):

- Sans: system stack, `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", sans-serif`. No web font files are loaded.
- Mono: `"JetBrains Mono", "Fira Code", "Cascadia Code", Menlo, monospace` for code only.
- The logo wordmark is a rounded geometric lowercase face, converted to outlines. No font name is available.

For ads (recommendation, not site-confirmed): a clean grotesque close to the system sans. Inter (free) or the Helvetica Neue / Arial equivalent is a safe match. JetBrains Mono (free) for small eyebrow labels or code-style accents.

Hierarchy on the site (Visual System §10):

| Level | Size | Weight | Tracking / line height | Color |
| --- | --- | --- | --- | --- |
| Home H1 | 2.2 to 3.6rem (about 35 to 58px) | 800 | -0.035em / 1.1 | White, with pink key words (one italic) |
| Page H1 | 2 to 3rem | 800 | -0.04em / 1.1 | White |
| Section H2 | 1.6 to 2.2rem | 800 | -0.03em / 1.1 to 1.2 | White |
| H3 / card title | 1.1 to 1.15rem | 700 | -0.01 to -0.02em | White |
| Body | 0.95 to 1rem | 400 | normal / 1.7 | `#DCDCE8` |
| Eyebrow label | 0.72rem | 600 to 700 | +0.18em, UPPERCASE | `#E319CF` |
| Small / footer | 0.78 to 0.9rem | 400 to 600 | normal / 1.65 | `#58586E` |

Rules: headlines are heavy (800), tight, and white. Highlight 1 to 2 key words in pink (and optionally italic) per headline. Eyebrows are small, wide-tracked caps in pink. Body is never pure white on dark.

Ad text sizes (Ad Creative §16): headline at least 64px on 1080 square, at least 56px on 1200×627.

WHAT diagram type (WHAT §3–4): pink mono eyebrows; title in Inter 800, white, with one key word in pink; stage headers in JetBrains Mono bold caps in pink; card text Inter 700 at 15px; pills Inter 600 at 12.5px.

## Logo usage

Source: Logos & Usage, §14. Daryl approved the ABC logo for ad creative (relayed; the Logos page marks this as not seen directly). The site publishes no formal logo guidelines. Observations are from the site unless marked as inference.

Primary horizontal lockup: a pink (`#E319CF`) right-angle triangle mark at left, then the wordmark “agentic business schooled” in lowercase, with “business” in pink and “agentic” and “schooled” in white. File `/images/abs-logo.svg` (viewBox 750 × 112.5, about 6.7:1), transparent, designed for dark backgrounds only. Shown 44px tall in the site header and 30px tall in the footer, always left-aligned.

Favicon: a purple “A” in a circle. Browser-tab icon only, not the brand logo. Do not use it in ads.

Placement: once per creative. Top-left or bottom-left. Not centered over artwork and not in the same row as the CTA button [Inference]. Clear space [Inference]: empty space on all sides equal to the height of the lowercase “o” (roughly 25% of the logo height). Minimum size: 30px tall on screen; 48 to 64px tall on 1080×1080 or 1200×627 [Inference].

Don'ts [Inference: standard logo practice; the site publishes none]: do not recolor; do not add glow, shadow, outline, gradient or any other effect; do not place it on light backgrounds, photos or busy artwork; do not stretch, squash, rotate, skew or crop; do not retype the wordmark or change its case; do not separate the triangle from the wordmark or use the triangle alone until Daryl supplies an official standalone mark; do not put the logo inside a button, card or badge, or next to partner logos; do not use a low-resolution raster or a website screenshot; do not add taglines or other text to the lockup.

Not found, and therefore unverified: a light-background version, a standalone mark, a one-color version, a stacked version.

Article & Explainer Images treats the ABC logo as optional on article images because the page already carries it [Inference]. If used, follow the rules above.

## Imagery and illustration style

Sources: Visual System §13; People & Character Illustrations; Editorial Bio Portraits; Article & Explainer Images; WHAT Workflow Diagrams.

Overall: flat, dark, high-contrast, retro-terminal, with pink glow as the only effect (and not on character or bio plates). No stock photography. No photos of people on the pages reviewed. Illustrated people are an accepted option alongside metaphor objects (added 28 November 2026).

Shared character treatment: square canvas, Void `#07070D`; crisp square-cell pixel / dot-matrix on a regular grid; white and cool gray forms with dark gaps; ABC Pink used sparingly; two matching solid pink right-angle brackets (upper right and lower left; arm 18%, stroke 2.7%, inset 3.4%); no embedded text, logos, glow, gradients or paper texture. Generated raster colours can vary; the palette remains the target.

Editorial bio portraits: head-and-shoulders, about 120 cells across, clothing simplified to dark grayscale, same brackets, likeness from a source photo. Excluded from ads.

Hero art: square or 1200×627, near-black background, optional double rounded pink neon border with corner brackets, 1 to 3 simple metaphor objects as white pixel/dot-matrix blocks with pink accents.

Diagrams: WHAT layout for business processes; concept diagrams use dashed pink containers, all-caps mono titles and arrows.

## Voice and tone

Source: Voice, Audience & Messaging, §§1–8.

Audience for ads: non-technical business people; assume no coding, no AI vocabulary, and little time. The site also names business students, early-career operators, builders, operators, founders and business leaders. Whether paid targeting includes senior leaders is unconfirmed.

Voice traits [Inference, from site copy]: direct, plain-spoken, confident but not hyped, a touch of dry humor, builder-first, human (“you” and “we”).

Use: build, ship, agent, workflow, outcome, completed task, goal, context, tools, guardrails, human in the loop, plain language, start small, one workflow, “what's real, what's still aspirational.”

Avoid: hype words (revolutionary, game-changing, unleash, supercharge, 10x); empty corporate jargon; “fully autonomous company” or “replace your team”; fear or doom about jobs; “guaranteed”, “proven”, “#1”, “certified”, “best” and similar unless a verifiable source is approved.

On-image claims only from copy Daryl has approved, or from a statement still true on the live site the day the ad runs. Third-party logos are never used. Check with Daryl before naming a third party in paid copy.

No ad may include “Coming November 5.”

## Formats

| Use | Size | Source |
| --- | --- | --- |
| LinkedIn single image / link share / article hero | 1200 × 627 | Ad Creative §16; Article & Explainer Images §3 [hero size for the site is an inference] |
| Square social | 1080 × 1080, ~80px safe margin | Ad Creative §16; Article & Explainer Images §3 |
| In-article / WHAT diagram | 1440 × 900 | WHAT §3; Article & Explainer Images §3 |
| Animated diagram | GIF, 20 fps, 12–16 s loop, under 5 MB | WHAT §6 (example is 14 s, 1.8 MB) |
| Character and bio plates | Square | People & Character Illustrations; Editorial Bio Portraits |
| Optional, not requested | 1080 × 1350 (4:5), 1080 × 1920 (9:16) | Ad Creative §16 |

Film or episode aspect ratios are not specified in the branding guide.

## Gaps and unverified items

Recorded from the guide's own open items and from what this bible still needs:

1. Logo variants (light-background, one-color, stacked, standalone mark) were not found. Ask Daryl for these files.
2. The official wordmark still reads “agentic business schooled,” while the product name is The ABC of Agentic AI. No replacement lockup was in the guide.
3. Inter and JetBrains Mono are recommendations for ads, not the fonts loaded on the site. The logo font is unidentified.
4. Messaging pillars (P1–P5) were grouped from site themes; they are not the M-code list, which has not been supplied. No approved ad copy was in the guide. Illustrative headlines are not approved.
5. The site gives conflicting build-time claims (about 15 minutes vs under 30 minutes) and an unsourced “hallucinate less” claim. Do not use either without Daryl's sign-off.
6. Audience for paid targeting versus the site's student / early-career lean is unconfirmed.
7. Hero-art pinks were not sampled reliably. Use `#E319CF`.
8. Whether article images should carry the ABC logo is still an open question on the Article & Explainer Images page (it assumes optional).
9. Whether 1200 × 627 is the right hero size for the site template is also an open question on that page.
10. This bible's stills (1200:627) and clips (1440×900, 20 fps, 14 s) follow the marketing and diagram specs. The guide does not define a film/episode format.
11. The two style boards are provisional copies of official examples (café character; first frame of the accounts-payable WHAT GIF). They have not been commissioned as formal boards, and the hackathon hero is marked draft, not approved.
12. The three character examples are style references. They have not been added as library entities.
