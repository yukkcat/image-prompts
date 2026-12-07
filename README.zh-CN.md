<h1 align="center">Image Prompt Registry（AI 绘画提示词库）</h1>

<p align="center">
  <strong>多来源标准化、JSON Schema 强校验的 AI 绘画提示词仓库与静态 JSON 数据源</strong><br/>
  聚合 GPT-Image-2、GPT-4o 与 Nano Banana 精选提示词，开箱即用于恐龙画布、小恐龙工作台、Agent Skills 与各类前端应用。
</p>

<p align="center">
  <a href="./README.md">English</a> &nbsp;|&nbsp; <strong>简体中文</strong> &nbsp;|&nbsp; <a href="./docs/prompt-format.md">记录格式规范</a> &nbsp;|&nbsp; <a href="./schema/prompt.schema.json">JSON Schema</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/schema-v1-111827" alt="Schema v1" />
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/CDN-jsDelivr%20直读-E84D3D?logo=jsdelivr&logoColor=white" alt="jsDelivr Ready" />
  <img src="https://img.shields.io/badge/自动同步-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white" alt="Daily Sync" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="https://studio.klong.lat">在线提示词画廊 (studio.klong.lat)</a>
  &nbsp;|&nbsp; <a href="https://space.klong.lat">恐龙无限画布 (space.klong.lat)</a>
  &nbsp;|&nbsp; <a href="https://cdn.jsdelivr.net/gh/yukkcat/image-prompts@main/dist/manifest.json">在线 Manifest JSON</a>
</p>

---

集中抓取、解析和校验多个公开 AI 绘画提示词来源，并发布统一格式的静态 JSON。恐龙画布、小恐龙工作台、Codex / Claude Agent Skills 或任何前端应用都可以直接读取标准化产物，无需各自维护多套爬虫解析器。

## 快速接入（零后端 CDN 直读）

直接通过 jsDelivr 全球 CDN 或 GitHub Raw 读取清单与全量提示词数据：

```bash
# 查看数据版本、总条数、各来源路径及 SHA-256 校验值
curl -fsSL https://cdn.jsdelivr.net/gh/yukkcat/image-prompts@main/dist/manifest.json

# 拉取全量标准化提示词数组
curl -fsSL https://cdn.jsdelivr.net/gh/yukkcat/image-prompts@main/dist/prompts.json
```

```ts
const res = await fetch(
  'https://cdn.jsdelivr.net/gh/yukkcat/image-prompts@main/dist/prompts.json'
)
const prompts = await res.json()
```

## 发布数据说明

每次同步校验通过后会生成：

- `dist/manifest.json`：格式版本、生成时间、总条数、来源元数据、文件路径与 `sha256` 指纹。
- `dist/prompts.json`：合并后的全部标准化提示词数组。
- `dist/sources/<source-id>.json`：按来源拆分的独立提示词数组。

建议先读取 `dist/manifest.json`，通过 `promptsPath` 获取全量数据，或按 `sources` 条目的 `path` 按需拉取单个来源；对完整性敏感的场景可核对 `sha256`。

## 记录字段示例

每条记录均遵循 Schema v1，并在替换产物前通过 [`schema/prompt.schema.json`](./schema/prompt.schema.json) 严格校验：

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

## 内置来源

来源配置位于 `sources.json`，每个来源均设有最低有效条目阈值守卫——任一来源抓取异常、格式不符或数量骤降时会自动中止本次发布并保留上一版有效 `dist` 数据：

| 来源 ID | 名称 | 默认模型标记 |
| :--- | :--- | :--- |
| `banana-prompt-quicker` | Banana Prompt Quicker | 按记录自适应 |
| `davidwu-gpt-image2-prompts` | DavidWu GPT Image 2 Prompts | 解析器标注 |
| `freestylefly-gpt-image-2` | Freestylefly GPT Image 2 | `gpt-image-2` |
| `awesome-gpt-image` | Awesome GPT Image | 解析器标注 |
| `awesome-gpt4o-image-prompts` | Awesome GPT-4o Image Prompts | 解析器标注 |
| `youmind-gpt-image-2` | YouMind GPT Image 2 | `gpt-image-2` |
| `youmind-nano-banana-pro` | YouMind Nano Banana Pro | `nano-banana-pro` |

## 本地开发与校验

要求 Python 3.11 及以上版本：

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
python -m prompt_registry
pytest
```

仅联网抓取并执行 Schema 校验（不覆盖本地文件）：

```bash
python -m prompt_registry --check
```

## 相关开源生态

| 项目 | 简介 |
| :--- | :--- |
| [Klong Studio（小恐龙工作台）](https://github.com/yukkcat/klong-studio) | 多智能体对话（Codex / Claude Code / Antigravity）+ AI 生图 + AI 视频 + 内置本提示词画廊的一体化工作台 |
| [Media2API](https://github.com/yukkcat/media2api) | 面向多厂商图片模型的跨协议 API 网关（OpenAI Images / Gemini / FLUX / Seedream / S3 R2） |
| [ChatGPT2API](https://github.com/yukkcat/chatgpt2api) | ChatGPT 纯协议逆向 OpenAI 兼容网关，支持 GPT-Image-2、批量出图与号池调度 |
| [Gemini Business2API](https://github.com/yukkcat/gemini-business2api) | Gemini Business 转 OpenAI 兼容多模态网关，支持多账号负载均衡与管理后台 |

## 版权说明

同步程序与文档采用 [MIT License](./LICENSE)。提示词文本、封面链接及原作者信息归各上游来源所有，本仓库完整保留来源标识与原始链接，不转存图片文件。详见 [NOTICE.md](./NOTICE.md)。
