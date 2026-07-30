<p align="center">
  <img src="https://raw.githubusercontent.com/aacassandra/anti-ai-slop-design/refs/heads/main/assets/banner.png" alt="Anti AI Slop Design banner">
</p>

Design and ship frontend UI that doesn't look AI-generated — with image generation as a complementary tool when pages need visuals to feel alive during development.

Covers landing pages, ecommerce, dashboards, and marketing pages. Actively avoids "AI slop" (default Tailwind indigo, two-stop hero gradients, emoji icons, filler copy, fake metrics, rounded left-border cards).

---

## Installation

### Prerequisites

Install required companion skills globally:

```bash
# Icons — 200+ packs (Lucide, Heroicons, Tabler, etc.)
npx skills add --global https://github.com/better-auth/better-icons --skill better-icons

# Unsplash fallback for images
npx skills add --global https://github.com/cevatkerim/skills --skill unsplash
```

### Install anti-ai-slop-design

```bash
npx skills add https://github.com/aacassandra/anti-ai-slop-design --skill anti-ai-slop-design
```

You can also install manually by copying the files to your agent's skill folder:

#### Per-project

```
project/
├── .env # your API keys
└── .claude/
    └── skills/
        └── anti-ai-slop-design/
            ├── SKILL.md
            └── scripts/
                └── generate.sh
```

### Global

```
~/.agents/
└── skills/
    └── anti-ai-slop-design/
        ├── .env # your API keys
        ├── SKILL.md
        └── scripts/
            └── generate.sh
```

You don't need to choose exclusively — the script checks project-level `.env` first, then falls back to the global one. See [Environment Configuration](#environment-configuration) below.

---

## Environment Configuration

Create a `.env` file with the following variables:

```env
MY_IMAGE_API_KEY=sk-xxxxx-xxx-xxx
MY_IMAGE_API_URL=https://xxxxx.my.id/v1/images/generations
UNSPLASH_ACCESS_KEY=your-unsplash-access-key
```

| Variable | Required | Description |
|---|---|---|
| `MY_IMAGE_API_KEY` | Yes, for custom API | API key for your custom image generation service. |
| `MY_IMAGE_API_URL` | No | Full endpoint URL. Defaults to `https://xxxxx.my.id/v1/images/generations` if not set. API harus OpenAI-compatible (`/v1/images/generations`). |
| `MY_IMAGE_API_TIMEOUT` | No | Request timeout in seconds. Defaults to `60`. |
| `UNSPLASH_ACCESS_KEY` | Yes, for fallback | Access key from [unsplash.com/developers](https://unsplash.com/developers). Required for the Unsplash fallback (search, random, track download). |
| `SKILL_ENV_FILE` | No | Absolute path to a specific `.env` file, overrides all auto-detection below. |

If you only plan to use the Unsplash fallback (no custom generation API yet), you can omit `MY_IMAGE_API_KEY` — the skill will simply skip straight to Unsplash.

### Getting your `UNSPLASH_ACCESS_KEY`

1. Go to [unsplash.com/developers](https://unsplash.com/developers) and click **"Register as a developer"**.
2. Log in or create an Unsplash account if you don't have one.
3. Once logged in, open [unsplash.com/oauth/applications](https://unsplash.com/oauth/applications).
4. Click **"New Application"** — read and accept the terms.
5. Name your application (e.g. `anti-ai-slop-design`).
6. After creation, you'll see two keys:
   - **Access Key** → this is your `UNSPLASH_ACCESS_KEY`.
   - **Secret Key** → not needed for this skill.
7. Copy the **Access Key** and add it to your `.env` file:

   ```env
   UNSPLASH_ACCESS_KEY=abc123def456...
   ```

> Free tier includes 1,000 requests/hour and access to all endpoints — no credit card required.

### Where to put `.env`

The script looks for `.env` in this order, and stops at the first one found:

1. **`SKILL_ENV_FILE`** — if set, used directly regardless of location.
2. **Project root** — `.env` next to your project's `.claude/` (or equivalent) folder. This takes priority so different projects can use different keys.
3. **Global install** — `.env` sitting directly inside the skill's own folder (e.g. `~/.agents/skills/anti-ai-slop-design/.env`).

If none are found, the script fails with a clear error indicating which locations were checked (see [Troubleshooting](#troubleshooting)).

### Security

Add `.env` to `.gitignore` in any project where you create one, so keys are never committed:

```gitignore
.env
```

---

## Core Rules (from SKILL.md)

### The Seven Cardinal Sins (P0 — must fix)

| # | Sin | Fix |
|---|-----|-----|
| 1 | Default Tailwind indigo accent (`#6366f1` etc.) | Use project `--accent` token |
| 2 | Two-stop "trust" hero gradient (purple→blue) | Flat surface + intentional type |
| 3 | Emoji as feature icons (`✨`, `🚀`, `🔥`) | Monoline SVG (Lucide, Heroicons, Radix, Tabler) |
| 4 | Sans-serif display text when project has a serif | Use `var(--font-display)` |
| 5 | Rounded card with colored left-border accent | Drop radius or left border |
| 6 | Invented metrics ("10× faster") | Real source or labelled placeholder |
| 7 | Filler copy ("lorem ipsum", "feature one") | Solve with composition, not invented words |

Full details, P1/P2 rules, and the ~80/20 philosophy in [`SKILL.md`](./SKILL.md).

---

## Image Generation (Complementary)

When landing pages or ecommerce sections need visuals, generate intentional imagery instead of grey boxes or placeholder CDNs.

### Generate with custom API

```bash
./scripts/generate.sh "Wide editorial photo of a Nordic living room with minimalist furniture, sage green accents, wood floors, soft window light, calm atmosphere, no text" chatgpt-web 1 1024x1024 high jpg
```

Parameters: `PROMPT` (art-direction prose), `[model]` (default `chatgpt-web`), `[n]` (1–10), `[size]`, `[quality]`, `[format]`. See `SKILL.md` for full table.

### Unsplash fallback

When the API fails or real photography fits better, the companion `unsplash` skill handles search and attribution automatically.

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `MY_IMAGE_API_KEY not set` | `.env` not found | Check file exists in project root or `~/.agents/skills/anti-ai-slop-design/` |
| API returns error/timeout | Key missing, wrong endpoint, or network | Verify `MY_IMAGE_API_KEY` and `MY_IMAGE_API_URL` in `.env` |
| Unsplash fails | `UNSPLASH_ACCESS_KEY` missing | Generate one at [unsplash.com/developers](https://unsplash.com/developers) |
| Script validation error | Wrong param value | Check param table in `SKILL.md` |

---

## LICENSE

```
MIT License

Copyright (c) 2026 Alauddin Afif Cassandra

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
```

See [more](https://github.com/aacassandra/anti-ai-slop-design/blob/main/LICENSE) about LICENSE
