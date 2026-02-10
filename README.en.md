# Volcengine Core Claude Skills

English | [简体中文](README.md)

This repository provides **Claude skills for ByteDance Volcengine**,
focused on using ARK (Volcengine AI platform) capabilities in agent workflows.

## Quick Start

Recommended install (all skills, skip prompts, overwrite existing):

```bash
npx skillfish add <your-org>/volcengine-skills --all -y --force
```

Use least-privilege credentials and configure them via environment variables:

```bash
export ARK_API_KEY="your-ark-api-key"
export VOLCENGINE_ACCESS_KEY="your-ak"
export VOLCENGINE_SECRET_KEY="your-sk"
export VOLCENGINE_REGION="cn-beijing"
```

## Repository Layout (Complete)

```text
volcengine-skills/
├── LICENSE
├── README.md
├── README.en.md
├── skills/
│   ├── ai/
│   │   ├── entry/volcengine-ai-entry-ark/
│   │   ├── text/volcengine-ai-text-ark-chat/
│   │   ├── image/volcengine-ai-image-generation/
│   │   ├── audio/volcengine-ai-audio-tts/
│   │   ├── video/volcengine-ai-video-generation/
│   │   ├── search/volcengine-ai-search-rag/
│   │   └── misc/volcengine-ai-misc-model-discovery/
│   ├── compute/
│   │   ├── ecs/volcengine-compute-ecs/
│   │   └── function/volcengine-compute-function/
│   ├── storage/
│   │   └── tos/volcengine-storage-tos/
│   ├── database/
│   │   └── rds/volcengine-database-rds/
│   ├── network/
│   │   └── dns/volcengine-network-dns/
│   ├── security/
│   │   └── kms/volcengine-security-kms/
│   └── observability/
│       └── cls/volcengine-observability-cls/
├── examples/
│   └── prompts/
└── output/ (git ignored)
```

## Included Skills (Current)

- `skills/ai/entry/volcengine-ai-entry-ark`
- `skills/ai/text/volcengine-ai-text-ark-chat`
- `skills/ai/image/volcengine-ai-image-generation`
- `skills/ai/audio/volcengine-ai-audio-tts`
- `skills/ai/video/volcengine-ai-video-generation`
- `skills/ai/search/volcengine-ai-search-rag`
- `skills/ai/misc/volcengine-ai-misc-model-discovery`
- `skills/compute/ecs/volcengine-compute-ecs`
- `skills/compute/function/volcengine-compute-function`
- `skills/storage/tos/volcengine-storage-tos`
- `skills/database/rds/volcengine-database-rds`
- `skills/network/dns/volcengine-network-dns`
- `skills/security/kms/volcengine-security-kms`
- `skills/observability/cls/volcengine-observability-cls`

## Skill Summary

- AI entry and routing: `volcengine-ai-entry-ark`
- Text generation: `volcengine-ai-text-ark-chat`
- Image generation: `volcengine-ai-image-generation`
- Audio TTS: `volcengine-ai-audio-tts`
- Video generation: `volcengine-ai-video-generation`
- Retrieval/RAG: `volcengine-ai-search-rag`
- Model discovery: `volcengine-ai-misc-model-discovery`
- Compute ops: `volcengine-compute-ecs`, `volcengine-compute-function`
- Storage ops: `volcengine-storage-tos`
- Database ops: `volcengine-database-rds`
- DNS ops: `volcengine-network-dns`
- Key management: `volcengine-security-kms`
- Log troubleshooting: `volcengine-observability-cls`

## Skill Mapping (Skill → Display Name)

| Skill | Display Name |
| --- | --- |
| `volcengine-ai-entry-ark` | Volcengine ARK Entry |
| `volcengine-ai-text-ark-chat` | Volcengine ARK Text Chat |
| `volcengine-ai-image-generation` | Volcengine Image Generation |
| `volcengine-ai-audio-tts` | Volcengine Audio TTS |
| `volcengine-ai-video-generation` | Volcengine Video Generation |
| `volcengine-ai-search-rag` | Volcengine Search RAG |
| `volcengine-ai-misc-model-discovery` | Volcengine Model Discovery |
| `volcengine-compute-ecs` | Volcengine ECS Operations |
| `volcengine-compute-function` | Volcengine Function Compute |
| `volcengine-storage-tos` | Volcengine TOS Storage |
| `volcengine-database-rds` | Volcengine RDS Operations |
| `volcengine-network-dns` | Volcengine DNS Operations |
| `volcengine-security-kms` | Volcengine KMS Security |
| `volcengine-observability-cls` | Volcengine CLS Observability |

## Skill Mapping (Skill → default_prompt)

| Skill | default_prompt |
| --- | --- |
| `volcengine-ai-entry-ark` | Use $volcengine-ai-entry-ark to route this ARK request to the right workflow. |
| `volcengine-ai-text-ark-chat` | Use $volcengine-ai-text-ark-chat to answer this text task with ARK. |
| `volcengine-ai-image-generation` | Use $volcengine-ai-image-generation to generate an image from this prompt. |
| `volcengine-ai-audio-tts` | Use $volcengine-ai-audio-tts to convert this text into speech output. |
| `volcengine-ai-video-generation` | Use $volcengine-ai-video-generation to create a video from this input. |
| `volcengine-ai-search-rag` | Use $volcengine-ai-search-rag to retrieve context and answer this question. |
| `volcengine-ai-misc-model-discovery` | Use $volcengine-ai-misc-model-discovery to pick the best endpoint for this use case. |
| `volcengine-compute-ecs` | Use $volcengine-compute-ecs to list and operate ECS resources for this task. |
| `volcengine-compute-function` | Use $volcengine-compute-function to deploy and validate this function workflow. |
| `volcengine-storage-tos` | Use $volcengine-storage-tos to perform this object storage operation. |
| `volcengine-database-rds` | Use $volcengine-database-rds to troubleshoot and operate this RDS instance. |
| `volcengine-network-dns` | Use $volcengine-network-dns to update and verify these DNS records. |
| `volcengine-security-kms` | Use $volcengine-security-kms to handle this key management request. |
| `volcengine-observability-cls` | Use $volcengine-observability-cls to analyze these logs and summarize findings. |

## Skill Index

<!-- SKILL_INDEX_BEGIN -->
| Category | Skill | Path |
| --- | --- | --- |
| ai/audio | volcengine-ai-audio-tts | `skills/ai/audio/volcengine-ai-audio-tts` |
| ai/entry | volcengine-ai-entry-ark | `skills/ai/entry/volcengine-ai-entry-ark` |
| ai/image | volcengine-ai-image-generation | `skills/ai/image/volcengine-ai-image-generation` |
| ai/misc | volcengine-ai-misc-model-discovery | `skills/ai/misc/volcengine-ai-misc-model-discovery` |
| ai/search | volcengine-ai-search-rag | `skills/ai/search/volcengine-ai-search-rag` |
| ai/text | volcengine-ai-text-ark-chat | `skills/ai/text/volcengine-ai-text-ark-chat` |
| ai/video | volcengine-ai-video-generation | `skills/ai/video/volcengine-ai-video-generation` |
| compute/ecs | volcengine-compute-ecs | `skills/compute/ecs/volcengine-compute-ecs` |
| compute/function | volcengine-compute-function | `skills/compute/function/volcengine-compute-function` |
| database/rds | volcengine-database-rds | `skills/database/rds/volcengine-database-rds` |
| network/dns | volcengine-network-dns | `skills/network/dns/volcengine-network-dns` |
| observability/cls | volcengine-observability-cls | `skills/observability/cls/volcengine-observability-cls` |
| security/kms | volcengine-security-kms | `skills/security/kms/volcengine-security-kms` |
| storage/tos | volcengine-storage-tos | `skills/storage/tos/volcengine-storage-tos` |
<!-- SKILL_INDEX_END -->

## Output Policy

- Write all temporary and generated artifacts under `output/`
- Prefer per-skill subfolders: `output/<skill-name>/...`
- Do not commit `output/` to Git
