---
name: anti-ai-slop-design
description: Build frontend UI that doesn't look AI-generated. Covers landing pages, ecommerce, dashboards, and marketing pages — with image generation as a complementary tool when the UI needs visuals to feel alive during development.
version: 1.2.0
license: MIT
---

# Anti AI Slop Design

Design and ship frontend interfaces that look intentional, not templated. The primary focus is UI code; image generation is a complementary tool for placeholder imagery that keeps pages feeling alive during development.

> Adapted from [refero_skill](https://github.com/referodesign/refero_skill) (MIT).

## Core Philosophy

Aim for **~80% proven patterns + ~20% distinctive choice**. The 20% should live in:

- One bold visual move — a typography choice, a single color decision, an unexpected proportion.
- Voice and microcopy — a button that says "Start tracking" beats "Get started".
- One micro-interaction the user will remember — a button press that moves 2px, a number that counts up.
- One detail that could only have been put there by someone who used the product (a subtle `kbd` shortcut hint, a status badge with product-specific phrasing).

If someone outside the project can identify which product the UI is for from a screenshot — you have soul. If not, you shipped a template.

## The Seven Cardinal Sins (P0 — must fix)

1. **Default Tailwind indigo as accent** — `#6366f1`, `#4f46e5`, `#4338ca`, `#3730a3`, `#8b5cf6`, `#7c3aed`, `#a855f7`. Use the project's `--accent` token. Indigo is the textbook AI tell.
2. **Two-stop "trust" gradient on the hero** — purple→blue, blue→cyan, indigo→pink. A flat surface + intentional type beats this every time.
3. **Emoji as feature icons** — `✨`, `🚀`, `🎯`, `⚡`, `🔥`, `💡` inside `<h*>`, `<button>`, `<li>`, or `class*="icon"`. Use monoline SVG with `currentColor` (Lucide, Heroicons Outline, Radix Icons, or Tabler Icons — any is fine, just not emoji). Install via:

```bash
npx skills add https://github.com/better-auth/better-icons --skill better-icons --global
```

Search & retrieve: `better-icons search <query>`, `better-icons get <prefix:name>`.
4. **Sans-serif on display text when the project binds a serif** — h1/h2 must use `var(--font-display)`, not hardcoded Inter / Roboto / `system-ui`.
5. **Rounded card with a colored left-border accent** — the canonical "AI dashboard tile" shape. Drop either the radius or the left border.
6. **Invented metrics** — "10× faster", "99.9% uptime", "3× more productive". Pull from a real source or use a labelled placeholder.
7. **Filler copy** — `lorem ipsum`, `feature one / two / three`, `placeholder text`, `sample content`. An empty section is a design problem to solve with composition, not by inventing words.

## Soft Tells (P1 — should fix)

- **Standard "Hero → Features → Pricing → FAQ → CTA" sequence with no variation.** This is the AI-template skeleton. Introduce at least one unconventional section (testimonial wall as full-bleed quote, pricing as comparison-against-status-quo, an inline mini-product-demo).
- **External placeholder image CDNs** (`unsplash.com`, `placehold.co`, `placekitten.com`, `picsum.photos`). Fragile and obvious. Use local placeholders or generate on-the-fly (see Image Generation below).
- **More than ~12 raw hex values outside `:root`.** Tokens were not honoured.
- **`var(--accent)` used 6+ times in the rendered body.** Cap at 2 visible uses per screen.

## Polish Tells (P2 — nice to fix)

- **Sections without identifiable anchors or hooks** — can't target them for review or interaction.
- **Decorative blob / wave SVG backgrounds** — meaningless geometry. If a shape has no reason to exist, remove it.
- **Perfect symmetric layout with no visual tension** — alternating density (one tight section, one breathing section) reads as intentional.

---

## Image Generation (Complementary Tool)

When the UI needs imagery — hero backgrounds, product shots, lifestyle photos, mockups — to feel alive during development, generate or source images that are intentional and specific instead of generic AI output.

Uses a two-source workflow:

1. **Custom image generation API** — primary source for original, art-directed imagery.
2. **Unsplash** — fallback for real photography, or when generation fails.

### Decision Flow

1. Understand what the image is for and where it will be used in the layout.
2. Decide: generated imagery or real photography?
3. Build a strong anti-slop prompt, or an Unsplash search query.
4. Try the custom API first (unless stock photography is a better fit).
5. On failure → fall back to Unsplash.
6. If both fail → report clearly, don't fabricate.

### Custom API Usage

```bash
./scripts/generate.sh "PROMPT" [model] [n] [size] [quality] [format]
```

| Param | Default | Notes |
|-------|---------|-------|
| `PROMPT` | *(required)* | Art-direction prose, not keyword piles |
| `model` | `chatgpt-web` | Model identifier |
| `n` | `1` | Number of images, 1–10 |
| `size` | `auto` | `auto`, `1024x1024`, `1024x1536`, `1536x1024` |
| `quality` | `auto` | `auto`, `low`, `medium`, `high` |
| `format` | `png` | `png`, `jpg`, `jpeg`, `webp` |

The endpoint must be OpenAI-compatible (`POST /v1/images/generations`).

### Anti-Slop Prompt Pattern

Structure prompts as art-direction prose:

```
[Medium] of [specific subject] in [specific environment], [composition], [lighting], [material detail], [mood], [anti-slop constraints]
```

**Good:**
```
Editorial photograph of a matte black desk lamp beside stacked wireframes on a warm oak table, eye-level 50mm lens, soft window light, quiet design-studio mood, no text overlays
```

**Weak:**
```
Amazing futuristic product, cinematic, ultra detailed, 8k, masterpiece, trending
```

### Unsplash Fallback

When the API fails or the brief calls for real photography, use the companion `unsplash` skill to search for and attribute photos. Always include attribution.

### When to Use Image Generation

Typical scenarios in frontend projects:

- **Hero / background** — editorial photo or generated scene that sets the page's visual tone.
- **Product mockup** — generated shot of the product in context when no real photo exists.
- **Lifestyle filler** — Unsplash photography for testimonials, team, or ambient sections.
- **UI dummy content** — generated image that looks intentional rather than a grey box or placeholder CDN.

## Response Format

When generating an image:
- **Source:** `custom-api` or `unsplash`
- **Image URL** or file path.
- **Attribution** (if Unsplash).
- **Caveats** (aspect ratio, quality, missing references).

When both sources fail:
- **Source:** `none`
- Which sources were tried and why each failed.
- Suggested next steps.

## When To Ask First

Ask one short clarification before generating if the request is missing a decision that materially changes the result:

- Required placement: hero, card, poster, avatar, mobile background.
- Style: photorealistic, illustration, 3D, editorial, or abstract.
- Whether a specific brand/product/person likeness must be preserved.

Do not ask when a reasonable default is obvious. Landscape for hero images, portrait for social stories, squarish for avatars/cards.
