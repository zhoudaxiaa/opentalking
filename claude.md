# OpenTalking - Claude Code 开发指南

## 项目概述

OpenTalking 是一个开源实时数字人框架，整合了 LLM、TTS、WebRTC、角色音色与外部 OmniRT 模型服务。

### 技术栈

- **后端**: Python 3.9+, FastAPI, Redis, Pydantic, WebSocket
- **前端**: React 18, Vite, TypeScript, Tailwind CSS
- **推理引擎**: PyTorch (可选), ONNX Runtime (可选)
- **实时通信**: WebRTC (aiortc)

### 项目结构

```
/workspace/
├── src/opentalking/          # 核心 Python 包
│   ├── core/                 # 配置、接口协议、类型定义
│   ├── engine/               # FlashTalk 本地推理引擎
│   ├── server/               # WebSocket 推理服务
│   ├── models/               # Avatar 模型适配器 (wav2lip, musetalk, quicktalk, flashtalk)
│   ├── worker/               # 会话编排
│   ├── llm/                  # OpenAI 兼容 LLM 客户端
│   ├── tts/                  # TTS 适配器 (edge, dashscope, elevenlabs)
│   ├── rtc/                  # WebRTC 传输
│   ├── voices/               # 音色管理
│   └── events/               # SSE 和运行时事件
├── apps/
│   ├── api/                  # FastAPI REST 服务
│   ├── web/                  # React 前端 (端口 5173)
│   ├── unified/              # 单进程模式
│   ├── worker/               # 分布式 Worker
│   └── cli/                  # CLI 工具
├── configs/                  # YAML 配置文件
├── docker/                   # Docker Compose
├── tests/                    # 单元测试
└── docs/                     # 文档
```

## 开发环境设置

```bash
# 1. 创建虚拟环境
python3 -m venv .venv
source .venv/bin/activate

# 2. 安装基础依赖
pip install -e ".[dev]"

# 3. 安装前端依赖
cd apps/web && npm ci

# 4. 复制环境配置
cp .env.example .env
```

## 常用开发命令

```bash
# Python 代码检查
ruff check src apps tests

# Python 类型检查
mypy src/opentalking/core src/opentalking/server src/opentalking/worker \
     src/opentalking/llm src/opentalking/tts src/opentalking/avatars \
     src/opentalking/events src/opentalking/rtc apps/api apps/unified apps/cli \
     --ignore-missing-imports

# 运行测试
pytest tests -v

# 前端类型检查
cd apps/web && npm run typecheck

# 构建前端
cd apps/web && npm run build

# 使用 Makefile
make test      # 运行测试
make lint      # 代码检查
make build-web # 构建前端
```

## 配置管理

### 环境变量

所有配置使用 `OPENTALKING_` 前缀，主要配置项：

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `OPENTALKING_DEFAULT_MODEL` | 默认模型 | `wav2lip` |
| `OPENTALKING_FLASHTALK_MODE` | FlashTalk 模式 | `off` |
| `OPENTALKING_LLM_BASE_URL` | LLM API 地址 | - |
| `OPENTALKING_LLM_API_KEY` | LLM API Key | - |
| `OPENTALKING_TTS_PROVIDER` | TTS 提供商 | `edge` |
| `OPENTALKING_TTS_VOICE` | TTS 音色 | `zh-CN-XiaoxiaoNeural` |
| `OPENTALKING_REDIS_URL` | Redis URL | `redis://localhost:6379/0` |
| `OPENTALKING_TORCH_DEVICE` | PyTorch 设备 | `cpu` |

### YAML 配置

- 主配置: `configs/default.yaml`
- 可通过 `OPENTALKING_CONFIG_FILE` 环境变量指定

## 启动服务

### 快速体验 (单进程)

```bash
# 终端 1: 后端
bash scripts/start_unified.sh

# 终端 2: 前端
cd apps/web && npm run dev -- --host 0.0.0.0
```

### 分布式模式

```bash
# 终端 1: Redis
redis-server

# 终端 2: API 服务
opentalking-api

# 终端 3: Worker
opentalking-worker
```

## 关键模块说明

### 模型适配器 (`src/opentalking/models/`)

- `wav2lip/`: 轻量口型同步 (默认)
- `musetalk/`: MuseTalk talking-head
- `quicktalk/`: 本地实时 talking-head
- `flashtalk/`: FlashTalk WebSocket 客户端
- `flashhead/`: FlashHead HTTP/WS 客户端

### TTS 提供商 (`src/opentalking/tts/`)

- `edge/`: Microsoft Edge TTS (无需 key)
- `dashscope/`: 阿里云百炼
- `elevenlabs/`: ElevenLabs
- `cosyvoice_ws/`: CosyVoice WebSocket

### API 路由 (`apps/api/routes/`)

- `health.py`: 健康检查
- `avatars.py`: Avatar 资产管理
- `sessions.py`: 会话管理
- `events.py`: SSE 事件流
- `tts_preview.py`: TTS 预览
- `voices.py`: 音色管理

## 代码规范

### Python

- 使用 Ruff 进行格式化和检查 (`ruff format`, `ruff check`)
- 行长度限制: 100 字符
- 目标 Python 版本: 3.10+
- 优先使用 `opentalking.*` 导入，避免 legacy 包名
- 核心模块 (engine, models) 已禁用 mypy 类型检查

### TypeScript/React

- 使用 Vite + React 18
- Tailwind CSS 进行样式
- 运行 `npm run typecheck` 进行类型检查

## 测试

### 运行测试

```bash
# 所有测试
pytest tests -v

# API 测试
pytest apps/api/tests -v

# Worker 测试
pytest apps/worker/tests -v
```

### 测试覆盖模块

- `tests/unit/`: 核心功能单元测试
- `apps/api/tests/`: API 集成测试
- `apps/worker/tests/`: Worker 功能测试

## 故障排除

### 常见问题

1. **Redis 连接失败**: 确保 Redis 服务运行，或使用单进程模式
2. **TTS 无声音**: 检查 `OPENTALKING_TTS_PROVIDER` 配置
3. **模型加载慢**: 首次运行需下载模型权重

### 日志级别

通过 `OPENTALKING_LOG_LEVEL` 设置，默认 `INFO`

## 提交规范

1. 创建专注的分支
2. 保持更改范围小
3. 提交前运行检查: `ruff check` 和 `pytest`
4. 包含硬件特定设置说明

## 相关文档

- [快速开始](docs/quickstart.md)
- [架构说明](docs/architecture.md)
- [配置说明](docs/configuration.md)
- [部署文档](docs/deployment.md)
- [模型适配](docs/model-adapter.md)
