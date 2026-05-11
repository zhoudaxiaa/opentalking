# OpenTalking Code Wiki

## 项目概述

OpenTalking 是一个开源实时数字人框架，旨在整合数字人对话产品所需的完整链路：前端交互、会话状态管理、LLM 回复、流式 TTS、音色选择、打断控制、字幕事件、WebRTC 音视频播放，以及外部模型服务调用。

**核心定位**：产线编排层，支持调用外部 API 和本地部署模型，默认入口优先让新用户先跑通完整链路，再按需升级模型能力。

---

## 技术栈

| 层级 | 技术选型 |
|------|----------|
| **后端框架** | FastAPI + Uvicorn |
| **实时通信** | WebSocket + SSE + WebRTC (aiortc) |
| **任务队列** | Redis (分布式模式) / InMemoryRedis (单进程模式) |
| **AI 模型** | PyTorch, Diffusers, Transformers |
| **前端框架** | React 18 + TypeScript + Vite |
| **样式方案** | Tailwind CSS |
| **语音合成** | Edge TTS, DashScope, ElevenLabs, CosyVoice |
| **语音识别** | DashScope Paraformer, Whisper |
| **语言模型** | OpenAI Compatible (DashScope, Ollama, vLLM, DeepSeek) |

---

## 项目架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         OpenTalking                              │
├─────────────────────────────────────────────────────────────────┤
│  apps/web (React)  │  apps/api (FastAPI)  │  apps/worker (Worker)│
│  - 会话控制台       │  - REST API           │  - 任务消费           │
│  - WebRTC 收流      │  - 会话管理           │  - TTS + 模型推理     │
│  - SSE 事件订阅     │  - Avatar 列表        │  - WebRTC 推流        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      核心模块 (src/opentalking/)                  │
├─────────────────────────────────────────────────────────────────┤
│  core/     │ engine/    │ server/   │ models/   │ worker/       │
│  基础配置   │ FlashTalk  │ WS 服务    │ 模型适配器 │ 会话编排      │
│  接口协议   │ 推理引擎   │ WebRTC    │ (wav2lip  │ Redis 任务    │
│  类型定义   │            │           │ musetalk  │ 队列消费      │
│            │            │           │ quicktalk)│               │
├─────────────────────────────────────────────────────────────────┤
│  llm/      │ tts/       │ rtc/      │ voices/   │ events/       │
│  LLM 客户端 │ TTS 适配器  │ WebRTC    │ 音色管理   │ SSE 事件      │
│  (OpenAI)  │            │ 传输      │           │ 发射器        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      外部服务 / 模型                              │
├─────────────────────────────────────────────────────────────────┤
│  Redis     │ LLM API   │ TTS API   │ STT API  │ OmniRT/FlashTalk│
│  任务队列   │ (百炼/Ollama)│ (Edge/百炼)│ (Paraformer)│ 远程推理服务 │
└─────────────────────────────────────────────────────────────────┘
```

### 组件职责

| 组件 | 目录 | 职责 |
|------|------|------|
| **apps/web** | 前端控制台 | 会话创建、WebRTC 收流、SSE 字幕与状态事件订阅 |
| **apps/api** | FastAPI 服务 | REST API：会话管理、Avatar 列表、WebRTC SDP 转发 |
| **apps/worker** | 后台 Worker | 消费 Redis 任务队列：init/speak/interrupt；TTS + 模型适配器 + WebRTC 推流 |
| **apps/unified** | 单进程模式 | 使用 InMemoryRedis 替代 Redis，所有组件运行在同一进程 |
| **src/opentalking/core** | 核心基础 | 配置、接口协议、类型定义 |
| **src/opentalking/engine** | 推理引擎 | FlashTalk 兼容本地推理路径 |
| **src/opentalking/models** | 模型适配器 | wav2lip/musetalk/quicktalk 等模型的统一适配接口 |
| **src/opentalking/llm** | LLM 客户端 | OpenAI 兼容 LLM 对接 |
| **src/opentalking/tts** | TTS 适配器 | 多 TTS 服务统一适配 |
| **src/opentalking/rtc** | WebRTC 传输 | 基于 aiortc 的 WebRTC 音视频传输 |
| **src/opentalking/worker** | 会话编排 | 会话生命周期管理、任务消费、渲染管线 |
| **src/opentalking/events** | 事件系统 | SSE 和运行时事件定义与发射 |

---

## 主要模块详解

### 1. Core 模块 (`src/opentalking/core/`)

核心模块定义了系统的基础协议、配置和类型系统。

#### 1.1 配置管理 (`config.py`)

```python
from opentalking.core.config import Settings, get_settings
```

**Settings 类**：使用 Pydantic Settings 管理所有环境变量配置。

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `OPENTALKING_FLASHTALK_MODE` | 是否启用 FlashTalk 模式 | `off` |
| `OPENTALKING_DEFAULT_MODEL` | 默认模型类型 | `wav2lip` |
| `OPENTALKING_LLM_*` | LLM 连接配置 | - |
| `OPENTALKING_TTS_*` | TTS 配置 | - |
| `OPENTALKING_STT_*` | STT 配置 | - |
| `OPENTALKING_REDIS_*` | Redis 连接配置 | - |

#### 1.2 接口协议 (`interfaces/`)

**ModelAdapter 协议**：所有口型同步/talking-head 模型必须实现的统一接口。

```python
from opentalking.core.interfaces.model_adapter import ModelAdapter

@runtime_checkable
class ModelAdapter(Protocol):
    @property
    def model_type(self) -> str: ...
    def load_model(self, device: str = "cuda") -> None: ...
    def load_avatar(self, avatar_path: str) -> Any: ...
    def warmup(self) -> None: ...
    def extract_features(self, audio_chunk: AudioChunk) -> Any: ...
    def infer(self, features: Any, avatar_state: Any) -> list[Any]: ...
    def compose_frame(self, avatar_state: Any, frame_idx: int, prediction: Any) -> VideoFrameData: ...
    def idle_frame(self, avatar_state: Any, frame_idx: int) -> VideoFrameData: ...
```

**TTSAdapter 协议**：TTS 适配器必须实现的接口。

**LLMAdapter 协议**：LLM 客户端必须实现的接口。

**RenderSession 协议**：渲染会话的状态管理和生命周期接口。

#### 1.3 类型定义 (`types/`)

| 类型 | 说明 |
|------|------|
| `AudioChunk` | 音频数据块，包含 PCM 数据、采样率、时长等 |
| `VideoFrameData` | 视频帧数据，包含 RGB 数据、时间戳等 |
| `SubtitleChunkEvent` | 字幕片段事件 |
| `SpeechStartedEvent` | 语音开始事件 |
| `SpeechEndedEvent` | 语音结束事件 |
| `SessionStateChangedEvent` | 会话状态变更事件 |
| `ErrorEvent` | 错误事件 |

### 2. Models 模块 (`src/opentalking/models/`)

#### 2.1 模型注册中心 (`registry.py`)

```python
from opentalking.models import register_model, get_adapter, list_models, list_available_models

# 注册新模型
@register_model("my_model")
class MyModelAdapter:
    ...

# 获取模型适配器实例
adapter = get_adapter("wav2lip")

# 列出所有可用模型
models = list_models()
```

**内置模型类型**：
- `wav2lip`：轻量口型同步 demo/fallback
- `musetalk`：轻量 talking-head 适配验证
- `quicktalk`：本地实时 talking-head 适配器
- `flashtalk`：远程 OmniRT FlashTalk WebSocket（特殊 runner）
- `flashhead`：远程 OmniRT HTTP（特殊 runner）

#### 2.2 Wav2Lip 适配器 (`wav2lip/`)

轻量级口型同步模型，无需独立模型服务。

```
wav2lip/
├── adapter.py       # ModelAdapter 实现
├── audio.py         # 音频预处理
├── face_detection.py # 人脸检测
├── feature_extractor.py # 特征提取
├── loader.py        # 模型加载
├── network.py       # 网络定义
├── model_defs.py    # 模型架构定义
└── layers.py        # 网络层定义
```

#### 2.3 MuseTalk 适配器 (`musetalk/`)

```
musetalk/
├── adapter.py       # ModelAdapter 实现
├── composer.py       # 视频帧合成
├── face_utils.py     # 人脸处理工具
├── feature_extractor.py # 特征提取
├── inference.py      # 推理逻辑
├── loader.py         # 模型加载
└── prepared_assets.py # 预处理的 Avatar 资源
```

#### 2.4 QuickTalk 适配器 (`quicktalk/`)

支持流式 LLM → 句级 TTS → 实时口型渲染，可通过 Worker 缓存降低首轮等待。

```
quicktalk/
├── adapter.py       # ModelAdapter 实现
├── runtime.py       # 推理运行时
└── runtime_v2.py    # 运行时 v2 版本
```

#### 2.5 FlashTalk 模型 (`flashtalk/`)

```
flashtalk/
├── local_adapter.py  # 本地适配器
├── local_client.py   # 本地客户端
├── ws_client.py      # WebSocket 客户端（连接 OmniRT）
└── idle_generator.py # 空闲帧生成
```

#### 2.6 FlashHead 模型 (`flashhead/`)

```
flashhead/
├── http_client.py   # HTTP 客户端
└── ws_client.py      # WebSocket 客户端
```

### 3. LLM 模块 (`src/opentalking/llm/`)

#### 3.1 OpenAI 兼容客户端 (`openai_compatible.py`)

```python
from opentalking.llm import OpenAICompatibleLLMClient

client = OpenAICompatibleLLMClient(
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key="your-key",
    model="qwen-flash"
)

# 流式对话
async for chunk in client.stream_chat(messages):
    print(chunk)
```

#### 3.2 会话历史 (`conversation.py`)

```python
from opentalking.llm import ConversationHistory

history = ConversationHistory()
history.add_user_message("你好")
history.add_assistant_message("你好！有什么可以帮助你的吗？")
messages = history.get_messages()
```

#### 3.3 句子分割器 (`sentence_splitter.py`)

```python
from opentalking.llm import SentenceSplitter

splitter = SentenceSplitter()
sentences = splitter.split("这是第一句。这是第二句！这是第三句？")
# ['这是第一句。', '这是第二句！', '这是第三句？']
```

### 4. TTS 模块 (`src/opentalking/tts/`)

#### 4.1 TTS 工厂 (`factory.py`)

```python
from opentalking.tts import build_tts_adapter, create_tts_adapter

# 根据配置自动选择
adapter = build_tts_adapter()

# 手动指定
adapter = create_tts_adapter("edge")
adapter = create_tts_adapter("dashscope")
adapter = create_tts_adapter("elevenlabs")
```

#### 4.2 TTS 适配器实现

| 适配器 | 目录 | 说明 |
|--------|------|------|
| Edge TTS | `edge/` | 微软 Edge TTS，免费无需 API Key |
| DashScope Sambert | `dashscope_sambert/` | 阿里云 Sambert TTS |
| DashScope Qwen | `dashscope_qwen/` | 阿里云 Qwen TTS |
| ElevenLabs | `elevenlabs/` | ElevenLabs TTS API |
| CosyVoice | `cosyvoice_ws/` | CosyVoice WebSocket |

#### 4.3 音色管理 (`voices/`)

```python
from opentalking.voices import VoiceStore, BailianVoiceClone

store = VoiceStore()
voices = store.list_voices()

# 百炼音色克隆
cloner = BailianVoiceClone()
await cloner.apply_voice_clone(audio_path, target_voice_id)
```

### 5. Worker 模块 (`src/opentalking/worker/`)

#### 5.1 任务消费者 (`task_consumer.py`)

```python
from opentalking.worker import TaskConsumer

consumer = TaskConsumer()
await consumer.start()
```

**任务类型**：
- `init`：初始化会话，加载模型和 Avatar
- `speak`：处理语音合成和视频生成
- `interrupt`：打断当前说话轮次

#### 5.2 会话运行器 (`session_runner.py`)

管理会话的生命周期，包含渲染管线协调。

#### 5.3 渲染管线 (`pipeline/`)

```
pipeline/
├── audio_pipeline.py   # 音频处理管线
└── render_pipeline.py  # 视频渲染管线
```

#### 5.4 FlashTalk Runner (`flashtalk_runner.py`)

专门处理 FlashTalk 远程推理服务的会话运行器。

### 6. Server 模块 (`src/opentalking/server/`)

#### 6.1 WebSocket 服务 (`ws_server.py`)

```python
from opentalking.server import WebSocketServer

server = WebSocketServer(host="0.0.0.0", port=8765)
await server.start()
```

#### 6.2 运行时 (`runtime.py`)

管理 WebSocket 连接和会话状态。

#### 6.3 WebRTC 视频编解码 (`video_codec.py`)

处理 WebRTC 视频帧的编码和解码。

### 7. Events 模块 (`src/opentalking/events/`)

#### 7.1 事件发射器 (`emitter.py`)

```python
from opentalking.events import EventEmitter

emitter = EventEmitter()
emitter.emit("session_state_changed", {"state": "speaking"})
emitter.on("subtitle_chunk", lambda data: print(data))
```

#### 7.2 事件模式 (`schemas.py`)

定义所有事件的 Pydantic 模型。

### 8. Avatars 模块 (`src/opentalking/avatars/`)

#### 8.1 Avatar 加载器 (`loader.py`)

```python
from opentalking.avatars import AvatarLoader

loader = AvatarLoader()
avatar = loader.load("/path/to/avatar")
```

#### 8.2 Avatar 清单 (`manifest.py`)

```python
from opentalking.core.interfaces.avatar_asset import AvatarManifest

manifest = AvatarManifest.parse_file("manifest.json")
```

**Manifest 结构**：
```json
{
  "metadata": {
    "name": "demo-avatar",
    "model_type": "wav2lip",
    "asset_root": "./",
    "template_video": null
  },
  "frames": {
    "directory": "frames",
    "count": 31,
    "fps": 25
  }
}
```

#### 8.3 Avatar 校验器 (`validator.py`)

验证 Avatar 资源是否符合规范。

### 9. Engine 模块 (`src/opentalking/engine/`)

FlashTalk 兼容本地推理引擎。

#### 9.1 推理入口 (`inference.py`)

```python
from opentalking.engine import FlashTalkPipeline

pipeline = FlashTalkPipeline()
await pipeline.init()
```

#### 9.2 FlashTalk 管线 (`pipeline/`)

```
pipeline/
└── flash_talk_pipeline.py  # FlashTalk 完整推理管线
```

---

## 关键类与函数

### 全局入口

| 命令 | 入口 | 说明 |
|------|------|------|
| `opentalking-api` | `apps.api.main:main` | 启动 API 服务 |
| `opentalking-worker` | `opentalking.worker.main:main` | 启动 Worker 服务 |
| `opentalking-unified` | `apps.unified.main:main` | 启动单进程统一服务 |
| `opentalking-download` | `apps.cli.download_models:main` | 下载模型 |
| `opentalking-quicktalk-bench` | `apps.cli.quicktalk_bench:main` | QuickTalk 性能测试 |

### API 路由 (`apps/api/routes/`)

| 路由 | 方法 | 说明 |
|------|------|------|
| `/health` | GET | 健康检查 |
| `/models` | GET | 列出可用模型 |
| `/avatars` | GET | 列出可用 Avatar |
| `/avatars/{id}` | GET | 获取 Avatar 详情 |
| `/sessions` | POST | 创建会话 |
| `/sessions` | GET | 列出会话 |
| `/sessions/{id}` | GET | 获取会话状态 |
| `/sessions/{id}` | DELETE | 删除会话 |
| `/sessions/{id}/speak` | POST | 发送说话内容 |
| `/sessions/{id}/interrupt` | POST | 打断当前说话 |
| `/sessions/{id}/webrtc/offer` | POST | WebRTC SDP 交换 |

### 核心类图

```
RenderSession (Protocol)
├── SessionState: idle | preparing | speaking | interrupted
├── async init(avatar_id: str, model_type: str)
├── async speak(text: str, voice_id: str) -> AsyncGenerator[VideoFrameData]
├── async interrupt()
└── async close()

ModelAdapter (Protocol)
├── model_type: str
├── load_model(device: str)
├── load_avatar(avatar_path: str)
├── warmup()
├── extract_features(audio: AudioChunk)
├── infer(features, avatar_state)
├── compose_frame(avatar_state, frame_idx, prediction)
└── idle_frame(avatar_state, frame_idx)

TTSAdapter (Protocol)
├── async synthesize_streaming(text: str, voice_id: str) -> AsyncGenerator[AudioChunk]
└── async list_voices() -> list[Voice]

LLMAdapter (Protocol)
├── async chat(messages: list[Message]) -> AsyncGenerator[str]
└── async stream_chat(messages: list[Message]) -> AsyncGenerator[str]
```

---

## 依赖关系

### 项目依赖树

```
opentalking (核心包)
├── core/              # 无外部依赖
├── models/            # torch, opencv, onnxruntime, kornia, insightface, diffusers, whisper
├── llm/               # httpx (OpenAI 兼容)
├── tts/               # edge-tts, dashscope
├── rtc/               # aiortc, av
├── worker/            # redis, fastapi, pydantic
├── server/            # websockets, redis
├── avatars/           # pillow
├── engine/            # torch, diffusers, transformers, accelerate, xformers
└── voices/            # dashscope

apps/
├── api/               # fastapi, uvicorn, redis, pydantic
├── worker/           # opentalking, redis
├── unified/          # opentalking, api + worker 合并
├── web/              # react, vite, typescript, tailwind
└── cli/              # opentalking
```

### 可选依赖组

| 组名 | 包含包 | 用途 |
|------|--------|------|
| `engine` | torch, diffusers, transformers, accelerate, xformers | FlashTalk 本地推理 |
| `models` | opencv, onnxruntime, insightface, whisper | 模型运行时依赖 |
| `demo` | gradio | Gradio demo 界面 |
| `dev` | pytest, ruff, mypy, pre-commit | 开发工具 |
| `ascend` | torch-npu | 昇腾 NPU 支持 |

---

## 配置系统

### 环境变量配置

项目使用 Pydantic Settings 管理配置，优先级：环境变量 > `.env` 文件 > 默认值。

#### 核心配置

```bash
# 运行模式
OPENTALKING_FLASHTALK_MODE=off|on|distributed  # 是否启用 FlashTalk
OPENTALKING_DEFAULT_MODEL=wav2lip|musetalk|quicktalk|flashtalk  # 默认模型

# LLM 配置
OPENTALKING_LLM_BASE_URL=https://...
OPENTALKING_LLM_API_KEY=sk-...
OPENTALKING_LLM_MODEL=qwen-flash
OPENTALKING_LLM_TIMEOUT=120

# TTS 配置
OPENTALKING_TTS_PROVIDER=edge|dashscope|elevenlabs|cosyvoice
OPENTALKING_TTS_VOICE=zh-CN-XiaoxiaoNeural

# STT 配置
OPENTALKING_STT_MODEL=paraformer-realtime-v2
DASHSCOPE_API_KEY=sk-...

# Redis 配置
OPENTALKING_REDIS_HOST=localhost
OPENTALKING_REDIS_PORT=6379
OPENTALKING_REDIS_DB=0
```

### YAML 配置

`configs/` 目录包含示例 YAML 配置：

| 文件 | 用途 |
|------|------|
| `default.yaml` | 默认配置 |
| `flashtalk.yaml` | FlashTalk 专用配置 |
| `examples/cpu-only.yaml` | CPU 推理配置 |
| `examples/single-gpu.yaml` | 单卡 GPU 配置 |
| `examples/distributed.yaml` | 分布式部署配置 |

---

## 运行方式

### 1. 快速体验（单进程模式）

```bash
# 安装
pip install -e ".[dev]"
cp .env.example .env

# 编辑 .env
# OPENTALKING_FLASHTALK_MODE=off
# OPENTALKING_DEFAULT_MODEL=wav2lip

# 启动后端
bash scripts/start_unified.sh

# 启动前端（新终端）
cd apps/web
npm ci
npm run dev -- --host 0.0.0.0
```

访问 `http://localhost:5173`

### 2. 分布式部署（API + Worker）

```bash
# 终端 1: API 服务
opentalking-api

# 终端 2: Worker 服务
opentalking-worker

# 终端 3: 前端
cd apps/web && npm run dev
```

### 3. Docker Compose 部署

```bash
# 开发模式
docker-compose -f docker/docker-compose.yml up

# FlashTalk 模式
docker-compose -f docker/docker-compose.flashtalk.yml up
```

### 4. 模型下载

```bash
# 下载所有模型
opentalking-download

# 或使用脚本
bash scripts/download_models.sh
```

### 5. QuickTalk Benchmark

```bash
opentalking-quicktalk-bench --help
```

---

## 会话数据流

### 完整对话流程

```
1. POST /sessions
   ↓
   API 创建会话记录到 Redis
   ↓
   Worker RPUSH init 任务到队列
   ↓
2. POST /sessions/{id}/webrtc/offer
   ↓
   客户端发送 SDP Offer
   ↓
   API 转发 Offer 到 Worker
   ↓
   Worker 创建 WebRTC Connection
   ↓
   返回 SDP Answer
   ↓
3. WebRTC 连接建立
   ↓
   双方开始音视频传输
   ↓
4. POST /sessions/{id}/speak
   ↓
   {"text": "你好", "voice_id": "xiaoxiao"}
   ↓
   API 转发到 Worker
   ↓
5. Worker 处理流程：
   a. LLM 流式生成回复
   b. TTS 流式合成语音
   c. 模型适配器生成视频帧
   d. 帧数据推入 WebRTC 队列
   e. 发布 SSE 事件（字幕、状态）
   ↓
6. 前端：
   - WebRTC 接收视频帧并播放
   - SSE 接收字幕和状态更新
```

### 事件流 (SSE)

```javascript
// 订阅会话事件
const eventSource = new EventSource(`/api/sessions/${sessionId}/events`);

eventSource.addEventListener('subtitle_chunk', (e) => {
  const data = JSON.parse(e.data);
  // 显示字幕: data.text
});

eventSource.addEventListener('speech_started', (e) => {
  // 语音开始
});

eventSource.addEventListener('speech_ended', (e) => {
  // 语音结束
});

eventSource.addEventListener('session_state_changed', (e) => {
  const data = JSON.parse(e.data);
  // state: 'idle' | 'preparing' | 'speaking' | 'interrupted'
});
```

---

## Avatar 格式

### 目录结构

```
avatar-name/
├── manifest.json      # Avatar 元数据
├── preview.png        # 预览图
├── reference.png      # 参考图（用于某些模型）
└── frames/            # 帧序列目录
    ├── frame_00000.png
    ├── frame_00001.png
    └── ...
```

### Manifest 示例

```json
{
  "metadata": {
    "name": "demo-musetalk",
    "model_type": "musetalk",
    "asset_root": "./",
    "template_video": null
  },
  "prepared": {
    "coords_pkl": "prepared/coords.pkl",
    "mask_dir": "prepared/mask"
  },
  "frames": {
    "directory": "full_frames",
    "count": 31,
    "fps": 25
  }
}
```

详细格式说明见 [docs/avatar-format.md](docs/avatar-format.md)。

---

## 测试

### 运行测试

```bash
# 所有测试
pytest

# 指定路径
pytest tests/unit/

# 带覆盖率
pytest --cov=opentalking

# API 测试
pytest apps/api/tests/

# Worker 测试
pytest apps/worker/tests/
```

### 测试配置

- 配置文件：`conftest.py`
- 异步模式：`asyncio_mode = "auto"`
- 测试路径：`tests/`, `apps/api/tests/`, `apps/worker/tests/`

---

## 开发指南

### 代码规范

```bash
# 代码检查
ruff check .

# 自动修复
ruff check --fix .

# 类型检查
mypy opentalking/

# 格式化
ruff format .
```

### 提交规范

使用 pre-commit 钩子：

```bash
pre-commit install
pre-commit run --all-files
```

---

## 扩展开发

### 添加新的 TTS 提供商

1. 创建 `src/opentalking/tts/my_provider/adapter.py`
2. 实现 `TTSAdapter` 协议
3. 在 `tts/factory.py` 中注册

```python
from opentalking.core.interfaces.tts_adapter import TTSAdapter

class MyTTSAdapter(TTSAdapter):
    def __init__(self):
        self._api_key = os.getenv("MY_TTS_API_KEY")

    async def synthesize_streaming(self, text: str, voice_id: str):
        # 实现流式合成逻辑
        ...

    async def list_voices(self) -> list[Voice]:
        # 返回可用音色列表
        ...
```

### 添加新的模型适配器

1. 创建 `src/opentalking/models/my_model/` 目录
2. 实现 `ModelAdapter` 协议
3. 在 `models/registry.py` 中注册

```python
from opentalking.models import register_model

@register_model("my_model")
class MyModelAdapter:
    model_type = "my_model"

    def load_model(self, device: str = "cuda"):
        # 加载模型权重
        ...

    def load_avatar(self, avatar_path: str):
        # 加载 Avatar 资源
        ...

    def extract_features(self, audio_chunk):
        # 提取音频特征
        ...

    def infer(self, features, avatar_state):
        # 模型推理
        ...

    def compose_frame(self, avatar_state, frame_idx, prediction):
        # 合成视频帧
        ...
```

---

## 相关文档

- [快速开始](docs/quickstart.md)
- [架构说明](docs/architecture.md)
- [配置说明](docs/configuration.md)
- [部署文档](docs/deployment.md)
- [硬件指南](docs/hardware.md)
- [模型适配](docs/model-adapter.md)
- [Avatar 格式](docs/avatar-format.md)
- [贡献指南](CONTRIBUTING.md)
