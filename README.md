<h1 align="center">Image Prompt Registry</h1>

<p align="center">
  <strong>Normalized, Schema-Validated Multi-Source AI Image Prompt Registry &amp; Static JSON Feed</strong><br/>
  Curated prompts for GPT-Image-2, GPT-4o, and Nano Banana — ready for Infinite Canvas, Klong Studio, Agent Skills, and web apps.
</p>

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="./docs/prompt-format.md">Prompt Spec</a> &nbsp;|&nbsp; <a href="./schema/prompt.schema.json">JSON Schema</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/schema-v1-111827" alt="Schema v1" />
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/CDN-jsDelivr%20Ready-E84D3D?logo=jsdelivr&logoColor=white" alt="jsDelivr Ready" />
  <img src="https://img.shields.io/badge/Sync-Daily%20GitHub%20Actions-2088FF?logo=githubactions&logoColor=white" alt="Daily Sync" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="https://studio.klong.lat">Live Gallery (Klong Studio)</a>
  &nbsp;|&nbsp; <a href="https://space.klong.lat">Infinite Canvas (space.klong.lat)</a>
  &nbsp;|&nbsp; <a href="https://cdn.jsdelivr.net/gh/yukkcat/image-prompts@main/dist/manifest.json">Live Manifest JSON</a>
</p>

---

Image Prompt Registry collects public image-prompt sources, normalizes their records, validates them against a strict JSON Schema, and publishes static JSON feeds for downstream applications. Consumers such as Infinite Canvas, Codex / Claude Agent Skills, websites, and local tools can read one stable contract instead of maintaining custom scrapers for every upstream source.

## Quick Start (Zero-Backend CDN)

Fetch the manifest or full prompt catalog directly via jsDelivr CDN or GitHub Raw:

```bash
# Inspect version, item counts, and SHA-256 checksums
curl -fsSL https://cdn.jsdelivr.net/gh/yukkcat/image-prompts@main/dist/manifest.json

# Fetch the combined normalized prompt array
curl -fsSL https://cdn.jsdelivr.net/gh/yukkcat/image-prompts@main/dist/prompts.json
```

```ts
const res = await fetch(
  'https://cdn.jsdelivr.net/gh/yukkcat/image-prompts@main/dist/prompts.json'
)
const prompts = await res.json()
```

## Published Data

Each successful sync writes the following files:

- `dist/manifest.json`: registry version, generation time, item count, source metadata, paths, and SHA-256 checksums.
- `dist/prompts.json`: every normalized prompt record in one JSON array.
- `dist/sources/<source-id>.json`: one JSON array for each configured source.

Start with `dist/manifest.json`. Use `promptsPath` for the combined registry or select a source entry and fetch its `path`. Verify a source payload with its `sha256` value when integrity matters.

## Prompt Record Schema

Every record follows schema version 1 and is validated against [`schema/prompt.schema.json`](./schema/prompt.schema.json) before any generated file is replaced:

```json
{
  "id": "example-source:0123456789abcdef",
  "sourceId": "example-source",
  "title": "Editorial product portrait",
  "prompt": "Create an editorial product portrait with soft window light.",
  "description": "",
  "coverUrl": "https://example.com/cover.jpg",
  "referenceImageUrls": [],
  "tags": ["editorial", "portrait"],
  "author": "Example Author",
  "sourceUrl": "https://example.com/original-prompt",
  "createdAt": "2026-08-11",
  "imageMode": "generate",
  "imageModel": "gpt-image-2"
}
```

The full contract, including field semantics, empty-value rules, normalization, stable ID generation, and compatibility requirements, is documented in [Prompt Record Format](./docs/prompt-format.md).

## Included Sources

Source definitions live in `sources.json`:

| Source ID | Source | Default Model |
| :--- | :--- | :--- |
| `banana-prompt-quicker` | Banana Prompt Quicker | Unspecified |
| `davidwu-gpt-image2-prompts` | DavidWu GPT Image 2 Prompts | Set by adapter |
| `freestylefly-gpt-image-2` | Freestylefly GPT Image 2 | `gpt-image-2` |
| `awesome-gpt-image` | Awesome GPT Image | Set by adapter |
| `awesome-gpt4o-image-prompts` | Awesome GPT-4o Image Prompts | Set by adapter |
| `youmind-gpt-image-2` | YouMind GPT Image 2 | `gpt-image-2` |
| `youmind-nano-banana-pro` | YouMind Nano Banana Pro | `nano-banana-pro` |

Each source declares a minimum expected item count. A failed request, parse error, schema violation, or unexpectedly small result aborts the sync and preserves the last valid `dist` output.

## Local Development

Requirements: Python 3.11 or later.

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
python -m prompt_registry
pytest
```

Validate all sources without writing generated files:

```bash
python -m prompt_registry --check
```

## Automated Updates

`.github/workflows/sync.yml` runs daily and supports manual dispatch. A sync commits generated files only when normalized prompt content or source metadata changes; a new timestamp alone does not create a noisy commit.

## Related Open-Source Ecosystem

| Project | Description |
| :--- | :--- |
| [Klong Studio](https://github.com/yukkcat/klong-studio) | All-in-one open-source AI workspace with multi-agent chat, image/video studio, and built-in prompt gallery |
| [Media2API](https://github.com/yukkcat/media2api) | Self-hosted cross-protocol AI image API gateway supporting OpenAI Images, Gemini, FLUX, Seedream, and S3/R2 |
| [ChatGPT2API](https://github.com/yukkcat/chatgpt2api) | Pure-protocol OpenAI-compatible gateway supporting GPT-Image-2, batch image workflows, and account pools |
| [Gemini Business2API](https://github.com/yukkcat/gemini-business2api) | OpenAI-compatible multimodal API gateway for Gemini Business with multi-account load balancing |

## License and Upstream Rights

The synchronization code and repository documentation are licensed under the [MIT License](./LICENSE). Prompts, images, names, and other upstream material remain subject to their original terms. This registry preserves source identifiers and URLs, does not relicense upstream content, and stores image URLs rather than copying image files. See [NOTICE.md](./NOTICE.md).
