---
name: anti-ai-slop-design
description: Generate or source non-generic, high-quality images for design work. Use when users ask to create, pick, or improve visuals, hero images, mockups, campaign art, posters, thumbnails, or UI imagery while avoiding AI slop. Try the custom image API first, then fall back to Unsplash with attribution when generation fails or stock photography is a better fit.
version: 1.1.0
license: MIT
---

# Anti AI Slop Design

Generate or source images that feel intentional, specific, and production-ready instead of generic AI output.

This skill uses a two-source workflow:

1. Custom image generation API as the primary source.
2. Unsplash as the fallback source when generation fails, times out, lacks credentials, or the user needs real photography.

## Core Rules

- Prefer specific art direction over vague quality tags.
- Use references when the user provides them or when visual consistency matters.
- Write prompts as concise art-direction prose, not keyword piles.
- Preserve the user's intent, medium, audience, and usage context.
- If using Unsplash, always include visible photographer attribution.
- Do not claim an Unsplash photo was AI-generated.

## Setup

Create a `.env` file in the active project root:

```env
MY_IMAGE_API_KEY=sk-xxxxx-xxx-xxx
UNSPLASH_ACCESS_KEY=your-unsplash-access-key
```

`MY_IMAGE_API_KEY` is required for the custom image API.

`UNSPLASH_ACCESS_KEY` is only required for fallback photo search. The local Unsplash scripts load this value from the project root `.env`. You can get one at https://unsplash.com/developers.

> **Security:** add `.env` to the project's `.gitignore` so API keys are never committed to the repo.

## Decision Flow

1. Understand the user's requested image and where it will be used.
2. Decide whether generated imagery or real photography is more appropriate.
3. Build a strong anti-slop prompt or Unsplash search query.
4. Try the custom image API first unless the user explicitly asks for stock photography.
5. If the API fails, times out, returns unusable output, or credentials are missing, use Unsplash fallback.
6. If Unsplash also fails or is unavailable, follow "When Both Sources Fail" below.
7. Return the image URL or file path, explain the source, and include attribution when needed.

## Primary Source: Custom Image API

Use the custom API for original generated images, stylized concepts, impossible scenes, product mockups, illustrations, poster-like art, and visual directions that should not look like stock photography.

### Usage

```bash
./scripts/generate.sh "An editorial photograph of a ceramic coffee cup on a walnut desk beside annotated product sketches, morning window light from the left, shallow depth of field, calm premium workspace atmosphere, realistic proportions, restrained color palette"
```

Returns JSON with `source`, `http_code`, `prompt`, and image `data`.

**Parameters:**

```text
./scripts/generate.sh PROMPT [model] [n] [size] [quality] [format]
```

| Param | Default | Description |
|-------|---------|-------------|
| PROMPT | (required) | Art-direction prose, not keyword piles |
| model | `chatgpt-web` | Model identifier |
| n | `1` | Number of images (integer, 1-10) |
| size | `auto` | Output dimensions (`auto`, `1024x1024`, `1024x1536`, `1536x1024`) |
| quality | `auto` | Quality level (`auto`, `low`, `medium`, `high`) |
| format | `png` | Output format (`png`, `jpg`, `jpeg`, `webp`) |

Invalid values for `n`, `size`, `quality`, or `format` are rejected by the script before any request is made.

### API Failure Conditions

Treat any of these as a reason to fall back to Unsplash:

- Missing `MY_IMAGE_API_KEY`.
- HTTP error response.
- Timeout or connection failure.
- Empty response, malformed JSON, or missing image URL/data.
- Output is visibly generic, distorted, off-brief, or unusable.
- User asks for realistic stock photography or real-world editorial photos.

## Fallback Source: Unsplash

Use Unsplash for real photography, editorial images, backgrounds, hero photos, lifestyle imagery, portraits, landscapes, architecture, textures, and cases where authenticity matters more than generated novelty.

Reference the `unsplash` skill directly for all Unsplash operations:

- Use `unsplash` skill's **Search Photos** to find images by keyword.
- Use `unsplash` skill's **Random Photos** to discover images.
- Use `unsplash` skill's **Track Download** when user saves an image.
- Follow all attribution and output format rules from the `unsplash` skill.

The unsplash skill loads `UNSPLASH_ACCESS_KEY` from the project root `.env` automatically.

### Unsplash Query Rules

- Convert the generation prompt into 2-5 concrete search terms.
- Prefer nouns and visual context over style words.
- Include layout needs through filters such as `landscape`, `portrait`, or `squarish`.
- Search for the closest real-world equivalent, not the entire generated scene.
- If the first results are generic, refine with more concrete terms.

Examples:

```text
Generated prompt: Futuristic SaaS dashboard floating over a city at night
Unsplash query: city night office technology

Generated prompt: Warm handmade bakery brand hero with rustic table styling
Unsplash query: artisan bakery table

Generated prompt: Minimal architectural landing page background, pale stone, shadows
Unsplash query: minimal concrete architecture shadows
```

### Unsplash Attribution Requirements

When presenting Unsplash photos, always include attribution near the image.

Use plain text when the output is not HTML:

```text
Photo by Jane Smith on Unsplash
```

Use HTML when placing the photo in a web page:

```html
Photo by <a href="PHOTOGRAPHER_URL">Jane Smith</a> on <a href="https://unsplash.com/?utm_source=anti_ai_slop_design&utm_medium=referral">Unsplash</a>
```

Use `urls.regular` for most web content. Use `urls.full` only when the user needs a high-resolution source asset.

Call `track.sh PHOTO_ID` only when the user actually downloads or saves the photo, not when previewing options.

### Unsplash License Note

The Unsplash License permits commercial and non-commercial use without further permission, but does not allow:

- Selling unmodified photos as stock photography on a platform that competes with Unsplash.
- Implying endorsement by the people or brands depicted without their permission.

Always include attribution even when not legally required — it's part of the responsible use of the Unsplash API.

## When Both Sources Fail

If the custom image API fails or is unavailable **and** `UNSPLASH_ACCESS_KEY` is missing or the Unsplash search returns no usable results:

- Do not silently return an error.
- Tell the user explicitly which sources were tried and why each failed (e.g. "custom API returned 500, Unsplash key not configured").
- Offer next steps: check `.env` configuration, retry, or describe the image so it can be searched manually on Unsplash's website.
- Never fabricate an image URL or attribution.

## Retry Policy

This skill does not automatically retry a failed API call. A single failure is treated as a fallback trigger, not a transient error to retry. If retries are desired, that should be an explicit user request (e.g. "try again").

## Anti-Slop Prompt Pattern

Use this structure for generated images:

```text
[Medium] of [specific subject] in [specific environment], [composition/camera], [lighting], [material or texture details], [mood], [constraints that prevent common AI errors]
```

Good prompt:

```text
Editorial product photograph of a matte black desk lamp beside a stack of marked-up wireframes on a warm oak table, photographed at eye level with a 50mm lens, soft afternoon window light, subtle dust and paper texture, quiet design-studio mood, realistic scale, clean hands-free composition, no text overlays
```

Weak prompt:

```text
Amazing futuristic product, cinematic, ultra detailed, 8k, masterpiece, trending, beautiful lighting
```

## Prompt Checklist

Before calling the API, make sure the prompt covers:

- Subject: what must appear.
- Context: where it exists and why.
- Composition: framing, camera angle, crop, focal distance, or layout need.
- Lighting: natural, studio, overcast, neon, window light, flash, etc.
- Material detail: texture, surface, scale, wear, imperfections.
- Mood: calm, tense, playful, premium, documentary, editorial, etc.
- Constraints: no text, no extra limbs, no logos, no distorted UI, no fake brand marks, if relevant.

## Design Quality Filters

Avoid these common AI-slop traits:

- Generic glossy gradients with no concept.
- Overloaded neon cyberpunk look unless explicitly requested.
- Fake interface text, unreadable labels, malformed typography, and random logos.
- Plastic skin, distorted hands, melted objects, impossible reflections, or inconsistent lighting.
- Stock-photo cliches such as handshake closeups, smiling laptop people, and anonymous corporate glass buildings unless the user asks for them.

Prefer these qualities:

- A clear visual reason for every object in the frame.
- Realistic imperfections and material behavior.
- Negative space that supports the final layout.
- One strong focal point instead of many competing details.
- A palette that matches the product, brand, or page context.

## Response Format

When the custom API succeeds, return:

- Source: `custom-api`.
- Image URL or saved file path.
- Final prompt used.
- Any important caveats, such as aspect ratio or missing references.

When falling back to Unsplash, return:

- Source: `unsplash`.
- Selected image URL, preferably `urls.regular`.
- Photographer attribution text or HTML.
- Photo page URL.
- Short reason the image fits the user's request.

When both sources fail, return:

- Source: `none`.
- Which sources were attempted and the reason each failed.
- Suggested next steps for the user.

## When To Ask First

Ask one short clarification before generating if the request is missing a decision that materially changes the result:

- Required aspect ratio or placement, such as hero, card, poster, avatar, or mobile background.
- Whether the image must be photorealistic, illustration, 3D, editorial, or abstract.
- Whether a specific brand/product/person likeness must be preserved.

Do not ask for clarification when a reasonable default is obvious. Use landscape for website hero images, portrait for social stories, and squarish for avatars/cards.

## Workflow Examples

### Web Hero Image

```bash
# Attempt custom API first
./scripts/generate.sh "Wide editorial photograph of a sunlit Nordic living room with minimalist furniture, sage green accents, wood floors, soft window light, calm atmosphere, clean lines, no text" 1 1 auto auto jpg

# If API fails, fall back to unsplash skill
./scripts/search.sh "minimalist Nordic interior sunlit" 1 5 relevant landscape
```

### Product Mockup

```bash
./scripts/generate.sh "Close-up product photograph of a matte ceramic candle jar on a raw stone surface, warm candlelight glow, shallow depth of field, earthy tones, soft shadows, premium texture, realistic materials"
```

### Poster / Campaign Art

```bash
./scripts/generate.sh "Bold editorial composition of abstract geometric shapes in muted earth tones overlapping on cream paper, textured print finish, high contrast, strong focal center, typography negative space, no text"
```

### Editorial Stock Photo (always go straight to Unsplash)

Use the `unsplash` skill's Search Photos with: `"diverse team meeting in modern office natural light"`.

### Avatar / Profile Headshot

```bash
./scripts/generate.sh "Tight headshot of a smiling person in a soft cream turtleneck, neutral gray background, natural window light from the side, warm skin tones, professional yet approachable, no shadows under eyes"
```

### Gallery of Random Images

Use the `unsplash` skill's Random Photos with: `"travel" 10`.
