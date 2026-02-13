# 火山引擎核心 Claude Skills

简体中文 | [English](README.en.md)

Cloud Mind：把世界级云基建，折叠进你的AI对话框。

这是一个面向 **字节跳动火山引擎（Volcengine）** 的 Claude skills 仓库，
用于在 Claude/Codex 等 Agent 环境中快速调用火山方舟（ARK）等云能力。

## 快速开始

推荐安装（全部技能、跳过确认、覆盖同名）：

```bash
npx skillfish add <your-org>/volcengine-skills --all -y --force
```

建议使用最小权限的子账号，并通过环境变量配置凭证：

```bash
export ARK_API_KEY="你的火山方舟 API Key"
export VOLCENGINE_ACCESS_KEY="你的AK"
export VOLCENGINE_SECRET_KEY="你的SK"
export VOLCENGINE_REGION="cn-beijing"
```

## 项目目录结构（完整）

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

## 已包含技能（当前）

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

## 技能说明

- AI 入口与路由：`volcengine-ai-entry-ark`
- 文本生成：`volcengine-ai-text-ark-chat`
- 图像生成：`volcengine-ai-image-generation`
- 语音合成：`volcengine-ai-audio-tts`
- 视频生成：`volcengine-ai-video-generation`
- 检索增强：`volcengine-ai-search-rag`
- 模型发现：`volcengine-ai-misc-model-discovery`
- 计算运维：`volcengine-compute-ecs`、`volcengine-compute-function`
- 存储管理：`volcengine-storage-tos`
- 数据库管理：`volcengine-database-rds`
- 网络解析：`volcengine-network-dns`
- 密钥管理：`volcengine-security-kms`
- 日志排障：`volcengine-observability-cls`

## 技能映射（Skill → Display Name）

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

## 技能映射（Skill → default_prompt）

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

## 技能索引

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

## 输出规范

- 所有临时文件与生成产物必须放在 `output/`
- 推荐按技能分目录：`output/<skill-name>/...`
- `output/` 不提交到 Git
