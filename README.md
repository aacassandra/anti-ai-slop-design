<p align="center">
  <img src="https://raw.githubusercontent.com/aacassandra/anti-ai-slop-design/refs/heads/main/assets/banner.png" alt="Anti AI Slop Design banner">
</p>

A skill for generating or sourcing non-generic, high-quality images for design work — hero images, mockups, campaign art, posters, thumbnails, and UI imagery — while actively avoiding "AI slop" (generic gradients, fake interface text, stock-photo cliches, distorted details).

Uses a two-source workflow:

1. **Custom image generation API** — primary source for original, art-directed imagery.
2. **Unsplash** — fallback for real photography, or when generation fails/is unavailable.

---

## Installation

### Prerequisites

Install the companion Unsplash skill globally (required for image search/fallback):

```bash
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

## Usage

### Generate an image (custom API, primary source)

```bash
./scripts/generate.sh "PROMPT" [model] [n] [size] [quality] [format]
```

| Param | Default | Notes |
|---|---|---|
| `PROMPT` | *(required)* | Art-direction prose — not a keyword pile. |
| `model` | `chatgpt-web` | Model identifier for the API. |
| `n` | `1` | Number of images, integer 1–10. |
| `size` | `auto` | One of `auto`, `1024x1024`, `1024x1536`, `1536x1024`. |
| `quality` | `auto` | One of `auto`, `low`, `medium`, `high`. |
| `format` | `png` | One of `png`, `jpg`, `jpeg`, `webp`. |

Example:

```bash
./scripts/generate.sh "Editorial photograph of a ceramic coffee cup on a walnut desk, morning window light, shallow depth of field, calm premium workspace mood" chatgpt-web 1 1024x1024 high jpg
```

Returns JSON with `source`, `http_code`, `prompt`, `model`, and `data` on success.

### Search / random photos (Unsplash, fallback source)

Handled via the companion `unsplash` skill — see its own docs for `search.sh`, `random.sh`, and `track.sh` usage. This skill calls into it automatically when generation fails or when real photography fits the brief better.

---

## Decision Flow

1. Understand what the image is for and where it will be used.
2. Decide: generated imagery or real photography?
3. Build a strong anti-slop prompt, or an Unsplash search query.
4. Try the custom API first (unless the user explicitly wants stock photography).
5. On failure (missing key, error, timeout, unusable output) → fall back to Unsplash.
6. If Unsplash also fails or is unconfigured → report clearly, don't fabricate a result.
7. Return the image with source, attribution (if Unsplash), and any caveats.

Full prompt patterns, quality checklists, and anti-slop guidelines live in [`SKILL.md`](./SKILL.md).

---

## Troubleshooting

**`{"error": "MY_IMAGE_API_KEY not set", ..., "env_checked": "none"}`**
No `.env` was found in any of the three locations. Confirm the file exists in your project root or global skill folder, and that the filename is exactly `.env`.

**`env_checked` shows a path, but the key is still missing**
The `.env` file was found, but doesn't contain `MY_IMAGE_API_KEY` (or it's empty). Check the file contents and formatting — no extra quotes needed, e.g. `MY_IMAGE_API_KEY=sk-abc123`.

**Both custom API and Unsplash fail**
The skill will explicitly report both failures and their reasons rather than guessing or returning a placeholder. Check both `MY_IMAGE_API_KEY` and `UNSPLASH_ACCESS_KEY` are set correctly.

**Script validation errors (`n must be...`, `format must be one of...`)**
These are intentional — the script validates inputs before making any API call to avoid malformed or costly requests. Adjust the parameter to a valid value from the tables above.

---

# LICENSE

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
