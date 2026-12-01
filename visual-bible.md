# The ABC of Agentic AI Visual Bible

Flat, dark, high-contrast, retro-terminal pictures on a near-black Void canvas (`#07070D`). White pixel or line art, one ABC Pink accent (`#E319CF`), and generous empty dark space. The look is “terminal meets neon sign.” Sourced values and gaps are recorded in [brand-summary.md](brand-summary.md). Do not fall back to DSE cream paper or black-ink rules.

The drawing language is locked by two provisional style boards in `sources/style-boards/`. Those boards are official brand examples used as style input only, pending Daryl's confirmation. Everything later filed in `characters/`, `wardrobe/`, `locations/`, `props/`, and `style/` will be an original plate. Do not copy the café, reader or farmer figures, the bio-portrait likeness, or the accounts-payable diagram as a new subject.

No library plates have been commissioned yet.

## How the library is organized

Each character, wardrobe look, location, and prop will have its own folder. The folder holds a `spec.md` and the approved plates. The spec is the source of truth for that entity's identity, required marks, and forbidden marks. This file only holds the rules that apply to everyone.

```text
abc-visual-bible/
  visual-bible.md      global rules (this file)
  brand-summary.md     sourced brand rules and citations
  style.json           style contract (required at the bible root)
  registry.json        generated index of every entity and plate
  marks.md             generated table of who owns which identity mark
  index.html           generated page for browsing every plate
  review-manifest.json assets for the HTML styleguide review
  characters/<id>/     spec.md, front.png (anchor), other angles
  wardrobe/<id>/       spec.md, look.png (anchor)
  locations/<id>/      spec.md, establishing.png (anchor)
  props/<id>/          spec.md, insert.png (anchor)
  style/               style plates and their spec, when added
  sources/branding/    official styleguide artwork copied from the brand guide
  sources/style-boards/  style input only
  review/              HTML review page (to be built by MD Showrunner)
  _drafts/<id>/        work in progress, never referenced by an episode
```

`registry.json`, `marks.md`, and `index.html` are built by `python3 scripts/library.py registry`. Do not edit them by hand. Open `index.html` to review plates once any exist.

## Illustration rules

- Canvas is Void `#07070D` (RGB 7, 7, 13). This is the page background and the default ad canvas.
- Primary art and headlines are white `#FFFFFF`. Body text, when it appears on a designed page or ad, is `#DCDCE8`, never pure white.
- The only accent is ABC Pink `#E319CF` (sRGB 227, 25, 207). Use it sparingly: about 80% near-black, 15% white and light grey, 5% pink. Pink is never a large fill except on a single button, badge, or diagram pill.
- Supporting palette (from the site CSS, and from the WHAT diagram page where noted): Surface `#0D0D1A`, Card `#0E0E18`, Code `#111120`, Border `#1C1C2E` (dim variant `#141420`), Pink Dim `#6F0A65`, Link Pink `#F06AE4`, Muted `#58586E`. Human-lane cards in WHAT diagrams use `#220A24`. Tool pills are outlined in `#9696AC`.
- Do not use the favicon purple `#7C6AF7`. Do not use Muted `#58586E` for claims or anything that must be read in a feed.
- Two drawing modes:

  | Mode | Use | Board |
  | --- | --- | --- |
  | Dot-matrix | Characters, bio portraits, metaphor objects, pixel icons, hero art | `sources/style-boards/dot-matrix.png` |
  | Diagram | WHAT workflow diagrams and concept diagrams | `sources/style-boards/diagram.png` |

- Dot-matrix: crisp square cells on a regular grid, white and cool gray forms, dark gaps between cells. Hero art may add a double rounded pink neon border with corner brackets (the “neon-sign” frame) and 1 to 3 simple metaphor objects.
- Character and bio-portrait plates keep two matching solid pink right-angle brackets (upper right and lower left; arm length 18% of canvas width, stroke 2.7%, inset 3.4%). Check small props and clothing accents so the pink does not drift from `#E319CF`. These plates have no embedded text, logos, glow, gradients, or paper texture.
- Diagrams may use pink glow as the only effect, plus the faint purple radial wash (about `rgba(120,0,200,0.12)`) and a 60px grid of `#1C1C2E` lines at about 35% opacity. No other gradients, textures, or 3D.
- Typography for on-image text (ads and diagrams): Inter (recommendation; the site itself uses the system sans stack) at weight 800 for headlines, tight tracking, white, with 1 or 2 key words in pink and optionally italic. Eyebrows and small labels in JetBrains Mono, uppercase, wide-tracked, in ABC Pink. The logo wordmark is outlined artwork, not a live font, and must not be retyped.

## Cast

There are no approved library characters yet. The branding guide gives three full-body pixel examples, selected by Daryl on 28 November 2026, as the character style — not as a named series cast:

- Café: curly-haired woman in a striped turtleneck, seated with crossed legs and a steaming mug; chair, side table, books and flowers; restrained pink on the mug and flowers.
- Reader: bearded man with round glasses, an open book, long coat and flowing striped scarf; upward gaze, relaxed crossed-leg stance; pink on the book and selected scarf stripes.
- Farmer: brimmed hat, rolled sleeves, suspenders, cuffed trousers and work boots, holding a crate of produce; bent posture, simplified fence and crop rows; plant leaves, crate accents and brackets share the same ABC Pink (use the corrected version only).

Treat those pictures as style references. If they later enter the library as characters, give each two or three unique required marks and run them through the usual review and promote path. Background people in a scene still get no marks and no plates. Photos of real people, and AI-generated faces of real or identifiable people, are not used. Identifiable likenesses in the editorial bio treatment are for bios only, never for ads.

## Wardrobe

No wardrobe entities yet. When a character needs a costume change, add a wardrobe look with a `wearer` that is an approved character id. Keep clothing as simplified pixel shapes. Use ABC Pink only as a restrained accent, consistent with `#E319CF`.

## Environments

No location entities yet. Character scenes simplify contextual objects and keep the full figure on Void. Process pictures use the WHAT layout (see below), not a photographed place. Ad and article heroes stay on a plain very dark area (`#07070D` or similar), with generous empty space for type.

## Props

No prop entities yet. Hero art uses 1 to 3 simple everyday metaphor objects in pixel or line style (the site hero has used a question mark, a milk bottle, an abacus, and a hand writing). Product names may appear as plain text in diagrams; never as third-party logos. Pixel-art icons on cards are 48 to 64px and rendered crisp, with no smoothing.

## Logos

The official lockup is the pink `#E319CF` right-angle triangle plus the lowercase wordmark “agentic business schooled”, with “business” in pink and “agentic” and “schooled” in white. It is designed for dark backgrounds only. Use it once per creative, top-left or bottom-left, on `#07070D` or another plain very dark area. Keep clear space on every side equal to the height of the lowercase “o” (about 25% of the logo height). Minimum 30px tall on screen; 48 to 64px tall on 1200×627 and 1080×1080 creative.

Do not recolor, stretch, rotate, crop, or add glow, shadow, outline or gradient. Do not place it on light backgrounds, photos, or busy artwork. Do not separate the triangle from the wordmark until Daryl supplies an official standalone mark. Do not use the purple “A” favicon as a logo. Do not put partner or third-party logos on ads or article images.

A light-background version, a one-color version, a stacked version, and a standalone mark were not found. Until they are supplied, use only the primary lockup on dark backgrounds.

## WHAT workflow diagrams

Process diagrams follow the WHAT framework (Workflows, Humans, Agents, Tools). The workflow is not a lane; it is the whole diagram, drawn inside a dashed pink rounded frame labelled `W · WORKFLOW`. Lanes run Humans, Agents, Tools from top to bottom. Put each step in exactly one lane. Include at least one human decision where a mistake would hurt, and one loop-back. Canvas 1440×900, Void background, faint grid and purple wash. Agent, human, tool and decision nodes use the card, border and pill colours recorded in the brand summary. Product names as text are fine; product logos are not.

## Extending the library

Do not commission new plates until Daryl settles which starter assets to lock (style boards, whether the three example figures become library characters, and which metaphor objects to plate first). When an entity is added: write a `spec.md`, show candidates for review, promote only after approval, then run `python3 scripts/library.py registry` and `check`. A character needs two or three required marks that nobody else already owns. Keep anything in `style.json` `forbidden` out of the identity and the marks.

## Formats

Plates stay 1:1 (square, 1K), matching the plate generators, the character examples, and the bio portraits.

Marketing and article stills in the branding guide are primarily 1200×627 (LinkedIn / article hero and link preview; keep key content in the central 90%). Square social cut-downs are 1080×1080, with about 80px safe margin on each side. Optional 4:5 (1080×1350) and 9:16 (1080×1920) are listed as later formats and were not requested.

WHAT diagrams and their animations are 1440×900. Animated diagrams: 20 fps, a 12 to 16 second loop, under 5 MB. The accounts-payable example is 14 seconds.

`style.json` therefore sets stills to 1200:627, plates to 1:1, and clips to 1440×900 at 20 fps and 14 seconds. Confirm with Daryl if this bible will also be used for film or episode work, which the branding guide does not specify.

Export PNG masters (sRGB, under 5 MB) and keep an editable source. Article images may also have a WebP copy for the site.

## Motion

Keep motion simple and physical. In a WHAT GIF, a small white work-item token moves along the path at a steady speed (about 640 px a second), pauses about 0.75 seconds at each step, and longer at a decision. The active node gets a pink outer glow and a thin pink progress bar. Visited nodes keep a pink-tinted border. The path behind the token stays pink. End with a pulse on the loop-back, then fade the trail. Pink glow is the only effect. Preserve registration, grid, marks and the palette through movement.

## Prompt language

Every generation starts with the style lock in `style.json` (`prompt_preamble` plus `prompts.plate_style_lock`), then names the subject and attaches the relevant style board and any approved plates. After generating, check the pink against `#E319CF`. Generated images tend to drift warmer and rosier.

The short form:

```text
Flat near-black Void background (#07070D). Crisp white square-cell pixel / dot-matrix art on a regular grid, or white and pink line diagrams. ABC Pink (#E319CF) used sparingly as the only accent. Generous empty dark space. Flat, high-contrast, retro-terminal. No photographs, no real or identifiable people in ads or article scenes, no third-party logos, no stock robot art, no favicon purple, no paper texture, no gradients other than the specified pink glow or faint purple wash.
```

On-image claims, headlines and CTAs belong in the script, not in a plate prompt, unless Daryl has approved that exact text for that image. `script_picture_rules` is for the script tool only and must not be copied into image prompts.

## Prohibited

- Photographs of people; lookalikes; AI-generated faces of real, named, or identifiable people in ads and article scenes
- Identifiable likenesses used in ads (the editorial bio treatment is for bios only)
- Third-party logos and marks, including the partner ticker
- The favicon, and the favicon purple `#7C6AF7`
- Recoloring, stretching, rotating, cropping, or adding effects to the ABC logo; placing it on a light or busy background; separating the triangle from the wordmark
- Stock photography and stock robot art
- Photorealism, 3D, and gradients other than the specified pink glow or faint purple wash
- Paper texture on character, portrait, or object plates
- Muted `#58586E` for claims or other text that must be read
- Invented on-image numbers, results, testimonials, or other claims; on-image text only from approved copy
- The line “Coming November 5” on any ad
- A second design for a locked character, wardrobe, or prop
- Copying the style-board subjects as if they were new plates

## Video bible: E01 cast and scenes (draft)

This bible also guides narrated 9:16 microdrama video. Episode E01 reuses the cast and scenes of the DSE website-crew episode ("The Crew", `dse-episode-kit/story/episode-05`): the lead runs a small studio, one overloaded assistant fails her client's website, and she builds a crew of four sub-agents to make it.

- **Mode:** `pixel-scene` — the official square-cell pixel art on Void #07070D, white and cool gray forms, one small ABC Pink accent per frame, **no corner brackets** and no words on screen (names go in post). Brackets stay for standalone marketing illustrations.
- **Formats:** stills and clips 9:16 (clips 720×1280, 5 s, 24 fps, same as the DSE pipeline); plates 1:1. The old marketing sizes (1200:627 hero, 1440×900 ad clip) are kept under `marketing_aspects` in `style.json`.
- **Pink rule:** the lead's only pink is her teardrop pendant. Each agent has exactly one pink identity detail. The single assistant has none. The DSE agent colours (blue, red, purple, green) are not used here.

| Id | Who | Marks (pink detail in bold) |
| --- | --- | --- |
| lead | the lead | shoulder-length wavy hair mass with two or three curls at the jaw; one spiral earring; thin chain with a **teardrop pendant**; everyday collarless shirt and short vest |
| architect | the Architect | short hair tucked behind both ears; **fine grid lines across one rolled sleeve** |
| copywriter | the Copywriter | high ponytail; **fingertips of the writing hand** |
| designer | the Designer (man) | hair swept straight back; shirt collar split down the middle, **one half filled** |
| evaluator | the Evaluator (E05 hat look) | narrow-brim hat with a **band**; one eye in shadow under the brim; open jacket with white piping |
| man-cowlick | the single overloaded assistant | very short hair with one tuft at the front hairline; plain crew-neck; empty neck; no pink |
| apartment | her apartment | tall window on the left wall; small table, one chair, closed laptop with a **small dot**; bare floor line |
| web-page | the client's page | browser outline; circle and menu dashes; two-hill picture; heading bar and ruled lines; three cards; **one rounded button** |
| laptop | her laptop | open laptop, dark screen with a faint page layout, **one small dot** |
| crew-folders | the four folders | exactly four blank folders fanned, **one tab edge** |
| site-map | the Architect's map | six to eight open-line rooms; **one unbroken path** to a small button |

Candidates live in `candidates/<id>/` (spec.md draft, zip, bible-report) with a contact sheet at `candidates/contact-sheet.png`. None is promoted. To file a winner: unzip into `_drafts/<id>/`, add the spec, rename the chosen file to the plate name, run `python3 scripts/library.py promote <id>`, then `registry` and `check`.
