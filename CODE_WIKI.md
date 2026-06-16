# OpenViking Code Wiki

> 本文档是 OpenViking 项目仓库的结构化技术百科，涵盖项目整体架构、主要模块职责、关键类与函数说明、依赖关系以及项目运行方式等关键信息。
> 
> 生成日期：2026-06-16

---

## 目录

1. [项目概览](#1-项目概览)
2. [整体架构](#2-整体架构)
3. [目录结构](#3-目录结构)
4. [核心模块详解](#4-核心模块详解)
5. [关键类与函数](#5-关键类与函数)
6. [依赖关系](#6-依赖关系)
7. [项目运行方式](#7-项目运行方式)
8. [配置说明](#8-配置说明)
9. [测试体系](#9-测试体系)
10. [附录](#10-附录)

---

## 1. 项目概览

**OpenViking** 是字节跳动（ByteDance）开源的面向 AI Agent 的上下文数据库（Context Database），采用 AGPL-3.0 许可证。

### 1.1 项目定位

- **名称**：OpenViking
- **定位**：AI Agent 原生上下文数据库
- **核心理念**：以"文件系统范式"统一组织 Agent 所需的记忆（memories）、资源（resources）与技能（skills）
- **官网**：https://openviking.ai
- **仓库**：https://github.com/volcengine/OpenViking

### 1.2 核心特性

| 特性 | 说明 |
|------|------|
| 文件系统管理范式 | 统一上下文管理，告别碎片化向量存储 |
| 分层上下文加载 | L0/L1/L2 三级结构，按需加载，节省 Token |
| 目录递归检索 | 结合目录定位与语义搜索，实现精准上下文获取 |
| 可视化检索轨迹 | 支持目录检索轨迹可视化，便于调试与优化 |
| 自动会话管理 | 自动压缩对话内容，提取长期记忆，越用越智能 |

### 1.3 技术栈

- **Python**：3.10+（主语言）
- **Rust**：CLI 与高性能文件系统组件
- **C++**：向量检索引擎（CMake 构建）
- **FastAPI**：HTTP 服务框架
- **Pydantic**：数据模型校验

---

## 2. 整体架构

### 2.1 架构分层

```
┌─────────────────────────────────────────────────────────────┐
│                      应用层 (Applications)                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   VikingBot  │  │  Web Studio  │  │  LangChain/LangGraph │  │
│  │  (聊天机器人) │  │  (Web UI)   │  │    (集成框架)        │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                      接口层 (API Layer)                       │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              FastAPI HTTP Server                         │ │
│  │  (REST API / WebDAV / MCP Endpoint / Admin Console)      │ │
│  └─────────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│                      客户端层 (Client Layer)                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ SyncClient  │  │ AsyncClient │  │    HTTP Client      │  │
│  │  (同步嵌入)  │  │  (异步嵌入)  │  │   (远程服务调用)     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                      服务层 (Service Layer)                   │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌────────┐ │
│  │ Session │ │ Search  │ │   FS    │ │Resource │ │  Pack  │ │
│  │ Service │ │ Service │ │ Service │ │ Service │ │ Service│ │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └────────┘ │
├─────────────────────────────────────────────────────────────┤
│                      核心引擎层 (Engine Layer)                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Parse/解析  │  │ Retrieve/检索 │  │   Session/会话管理   │  │
│  │  (VLM+嵌入)  │  │ (分层+重排序) │  │  (压缩+记忆提取)     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                      存储层 (Storage Layer)                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  VikingFS   │  │  VectorDB   │  │    QueueFS/事务      │  │
│  │ (文件系统抽象)│  │ (向量索引后端)│  │   (语义队列+锁)      │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                      原生组件层 (Native Layer)                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  ov_cli     │  │   ragfs     │  │   C++ Engine        │  │
│  │ (Rust CLI)  │  │(Rust FS绑定)│  │ (abi3 向量引擎)      │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 数据流概览

1. **写入流**：资源/文档 → Parse（VLM 理解 + 嵌入）→ QueueFS（语义队列）→ VectorDB（向量存储）+ VikingFS（文件系统）
2. **读取流**：查询 → IntentAnalyzer（意图分析）→ HierarchicalRetriever（分层检索）→ Rerank（重排序）→ 组装上下文
3. **会话流**：对话 → SessionManager → Compressor（自动压缩）→ MemoryExtractor（记忆提取）→ 长期存储

---

## 3. 目录结构

```
/workspace/
├── openviking/              # 核心 Python 包
│   ├── client.py            # 客户端统一入口
│   ├── sync_client.py       # 同步客户端 (SyncOpenViking)
│   ├── async_client.py      # 异步客户端 (AsyncOpenViking)
│   ├── server/              # FastAPI 服务
│   │   ├── app.py           # FastAPI 应用主入口
│   │   ├── bootstrap.py     # 服务启动引导
│   │   ├── routers/         # API 路由
│   │   ├── auth.py          # 认证逻辑
│   │   └── config.py        # 服务配置
│   ├── service/             # 业务服务层
│   │   ├── core.py          # OpenVikingService 主服务
│   │   ├── session_service.py
│   │   ├── search_service.py
│   │   ├── resource_service.py
│   │   └── fs_service.py
│   ├── storage/             # 存储层
│   │   ├── viking_fs.py     # VikingFS 文件系统抽象
│   │   ├── vikingdb_manager.py
│   │   ├── viking_vector_index_backend.py
│   │   ├── vectordb/        # 向量数据库实现
│   │   ├── vectordb_adapters/ # 后端适配器
│   │   ├── queuefs/         # 语义队列系统
│   │   └── transaction/     # 事务与锁管理
│   ├── session/             # 会话管理
│   │   ├── session.py       # Session 核心类
│   │   ├── compressor_v2.py # 会话压缩器
│   │   ├── memory_policy.py # 记忆策略
│   │   └── tool_result_store.py
│   ├── retrieve/            # 检索引擎
│   │   ├── hierarchical_retriever.py
│   │   ├── intent_analyzer.py
│   │   └── memory_lifecycle.py
│   ├── parse/               # 解析引擎
│   │   ├── base.py          # 解析器基类
│   │   ├── parser_router.py # 解析器路由
│   │   ├── directory_scan.py
│   │   ├── accessors/       # 数据源访问器
│   │   └── parsers/         # 各类文件解析器
│   ├── models/              # AI 模型接口
│   │   ├── embedder/        # 嵌入模型
│   │   ├── vlm/             # 视觉语言模型
│   │   └── rerank/          # 重排序模型
│   ├── core/                # 核心工具与命名空间
│   │   ├── namespace.py     # URI 命名空间管理
│   │   ├── peer_id.py       # Peer ID 管理
│   │   └── identifiers.py
│   ├── message/             # 消息模型
│   │   ├── message.py       # Message 类
│   │   └── part.py          # Part 基类
│   ├── telemetry/           # 遥测与追踪
│   ├── observability/       # 可观测性
│   ├── metrics/             # 指标收集
│   ├── crypto/              # 加密模块
│   ├── privacy/             # 隐私处理
│   ├── prompts/             # 提示词模板管理
│   ├── integrations/        # 第三方集成
│   │   └── langchain/       # LangChain 集成
│   ├── pyagfs/              # AGFS Python 客户端
│   ├── resource/            # 资源监控与 Watch
│   └── utils/               # 通用工具
├── openviking_cli/          # CLI 入口包
│   ├── rust_cli.py          # ov 命令包装器
│   ├── server_bootstrap.py  # openviking-server 入口
│   ├── setup_wizard.py      # 初始化向导
│   └── doctor.py            # 诊断工具
├── bot/                     # VikingBot 聊天机器人
│   └── vikingbot/           # Bot 主包
├── crates/                  # Rust 组件
│   ├── ov_cli/              # Rust CLI 实现
│   ├── ragfs/               # Rust 文件系统
│   └── ragfs-python/        # Rust-Python 绑定
├── src/                     # C++ 引擎源码
│   ├── CMakeLists.txt
│   ├── abi3_engine_backend.cpp
│   └── abi3_x86_caps.cpp
├── web-studio/              # Web Studio 前端
├── docs/                    # 文档站点
├── tests/                   # 测试套件
├── examples/                # 示例代码
├── benchmark/               # 评测工具
├── deploy/                  # 部署配置
└── docker/                  # Docker 支持
```

---

## 4. 核心模块详解

### 4.1 客户端层 (Client Layer)

#### 4.1.1 `openviking/client.py`
- **职责**：客户端统一入口，导出同步/异步客户端及 HTTP 客户端
- **导出**：`SyncOpenViking`, `AsyncOpenViking`, `SyncHTTPClient`, `AsyncHTTPClient`

#### 4.1.2 `openviking/sync_client.py` — `SyncOpenViking`
- **职责**：同步客户端，包装异步客户端为同步接口
- **关键方法**：
  - `initialize()` — 初始化存储与索引
  - `session(session_id)` — 创建或加载会话
  - `create_session()` / `list_sessions()` / `get_session()` / `delete_session()`
  - `add_message()` — 向会话添加消息
  - `search()` — 语义搜索
  - `read()` / `write()` / `ls()` — 文件系统操作
  - `commit_session()` — 提交会话，触发记忆提取

#### 4.1.3 `openviking/async_client.py` — `AsyncOpenViking`
- **职责**：异步客户端（嵌入式模式），单例模式管理本地存储
- **特性**：
  - 单例模式（`_instance` + `_lock`）
  - 自动启动服务
  - 使用 `LocalClient` 作为底层实现
- **关键方法**：同同步客户端的异步版本

### 4.2 服务层 (Service Layer)

#### 4.2.1 `openviking/service/core.py` — `OpenVikingService`
- **职责**：主服务类，组合所有子服务并管理基础设施生命周期
- **组成**：
  - 基础设施：`VikingDBManager`, `VikingFS`, `QueueManager`, `LockManager`, `WatchScheduler`, `Encryptor`
  - 子服务：`FSService`, `RelationService`, `PackService`, `ResourceService`, `SearchService`, `SessionService`
- **关键方法**：
  - `initialize()` — 异步初始化所有组件
  - `close()` — 优雅关闭

#### 4.2.2 子服务列表

| 服务 | 文件 | 职责 |
|------|------|------|
| SessionService | `session_service.py` | 会话生命周期管理 |
| SearchService | `search_service.py` | 语义搜索与检索 |
| ResourceService | `resource_service.py` | 资源增删改查 |
| FSService | `fs_service.py` | 文件系统操作 |
| RelationService | `relation_service.py` | 资源关系管理 |
| PackService | `pack_service.py` | 打包与解包 |
| DebugService | `debug_service.py` | 调试与状态查询 |
| TaskTracker | `task_tracker.py` | 异步任务追踪 |

### 4.3 存储层 (Storage Layer)

#### 4.3.1 `openviking/storage/viking_fs.py` — `VikingFS`
- **职责**：OpenViking 文件系统抽象层，封装 AGFS 绑定客户端
- **核心功能**：
  - URI 转换（`viking://` ↔ `/local/`）
  - L0/L1 读取（`.abstract.md`, `.overview.md`）
  - 关系管理（`.relations.json`）
  - 语义搜索（向量检索 + 重排序）
  - 向量同步（rm/mv 时同步向量存储）

#### 4.3.2 `openviking/storage/vikingdb_manager.py` — `VikingDBManager`
- **职责**：扩展 `VikingVectorIndexBackend`，增加队列管理能力
- **特性**：
  - 集成 `QueueManager`
  - 嵌入队列（`EmbeddingQueue`）
  - 后台处理能力

#### 4.3.3 向量数据库适配器 (`storage/vectordb_adapters/`)
- **基类**：`CollectionAdapter`（抽象基类）
- **实现**：
  - `LocalAdapter` — 本地向量存储
  - `QdrantAdapter` — Qdrant 向量数据库
  - `OpenGaussAdapter` —  openGauss 数据库
  - `VolcengineAdapter` — 火山引擎 VikingDB
  - `HTTPAdapter` — HTTP 协议适配

#### 4.3.4 语义队列 (`storage/queuefs/`)
- **核心组件**：
  - `QueueManager` — 队列管理器
  - `SemanticQueue` — 语义消息队列
  - `EmbeddingQueue` — 嵌入处理队列
  - `SemanticProcessor` — 语义消息处理器
  - `SemanticDAG` — 有向无环图处理

#### 4.3.5 事务与锁 (`storage/transaction/`)
- **核心组件**：
  - `LockManager` — 锁管理器
  - `PathLock` — 路径级并发控制
  - `LockContext` / `LockHandle` — 锁上下文与句柄
  - `RedoLog` — 重做日志（恢复用）

### 4.4 会话层 (Session Layer)

#### 4.4.1 `openviking/session/session.py` — `Session`
- **职责**：会话管理核心，集成到 L0/L1/L2 上下文系统
- **核心概念**：
  - Message = role + parts
  - 支持 `TextPart`, `ImagePart`, `ToolPart`, `ContextPart`
  - 自动压缩与记忆提取
- **关键方法**：
  - `add_message()` — 添加消息
  - `commit()` — 提交会话，触发记忆提取与压缩
  - `get_context()` — 获取组装后的上下文

#### 4.4.2 `openviking/session/compressor_v2.py` — `SessionCompressorV2`
- **职责**：会话内容自动压缩
- **处理内容**：对话内容、资源引用、工具调用等

#### 4.4.3 `openviking/session/memory_policy.py` — `MemoryPolicy`
- **职责**：记忆策略配置，控制记忆提取行为

### 4.5 检索层 (Retrieve Layer)

#### 4.5.1 `openviking/retrieve/hierarchical_retriever.py` — `HierarchicalRetriever`
- **职责**：分层检索器，支持稠密/稀疏向量
- **核心参数**：
  - `MAX_CONVERGENCE_ROUNDS = 3` — 最大收敛轮数
  - `DIRECTORY_DOMINANCE_RATIO = 1.2` — 目录得分优势比
  - `GLOBAL_SEARCH_TOPK = 10` — 全局检索数量
- **关键方法**：
  - `retrieve(query, ctx, limit)` — 主检索入口
  - 支持 `thinking` 与 `quick` 两种模式

#### 4.5.2 `openviking/retrieve/intent_analyzer.py`
- **职责**：查询意图分析，驱动检索策略选择

### 4.6 解析层 (Parse Layer)

#### 4.6.1 `openviking/parse/base.py`
- **职责**：解析器基类与通用接口
- **理念**：保留文档自然结构，而非任意分块
- **工具函数**：
  - `calculate_media_strategy()` — 媒体处理策略计算
  - `format_table_to_markdown()` — 表格转 Markdown

#### 4.6.2 解析器体系
- **路由**：`parser_router.py` — 根据内容类型选择解析器
- **扫描**：`directory_scan.py` — 递归扫描目录
- **访问器**：`accessors/` — Git、HTTP、本地文件等数据源
- **解析器**：`parsers/` — 代码、媒体、文档等类型解析

### 4.7 AI 模型层 (Models Layer)

#### 4.7.1 嵌入模型 (`models/embedder/`)
- **基类**：`EmbedderBase`（抽象基类）
- **支持提供商**：OpenAI、Volcengine、Gemini、Jina、Voyage、Cohere、DashScope、Ollama、LiteLLM 等
- **关键函数**：`embed_compat()` — 兼容式嵌入调用

#### 4.7.2 视觉语言模型 (`models/vlm/`)
- **职责**：图像与内容理解
- **支持**：多提供商统一接口

#### 4.7.3 重排序模型 (`models/rerank/`)
- **职责**：检索结果重排序
- **客户端**：`RerankClient`

### 4.8 服务器层 (Server Layer)

#### 4.8.1 `openviking/server/app.py`
- **职责**：FastAPI 应用主入口
- **路由**：
  - `admin_router` — 管理接口
  - `content_router` — 内容接口
  - `filesystem_router` — 文件系统接口
  - `resources_router` — 资源接口
  - `search_router` — 搜索接口
  - `sessions_router` — 会话接口
  - `skills_router` — 技能接口
  - `metrics_router` — 指标接口
  - `mcp_endpoint` — MCP 协议端点
  - `webdav_router` — WebDAV 支持

#### 4.8.2 `openviking/server/bootstrap.py`
- **职责**：服务启动引导
- **功能**：
  - 配置加载与校验
  - Bot 进程管理（`--with-bot`）
  - Uvicorn 服务启动

### 4.9 CLI 层

#### 4.9.1 `openviking_cli/rust_cli.py`
- **职责**：`ov` 命令的极简 Python 包装器
- **查找优先级**：
  1. `./target/release/ov`（开发环境）
  2. Wheel 自带二进制
  3. PATH 全局安装

#### 4.9.2 `openviking_cli/server_bootstrap.py`
- **职责**：`openviking-server` 入口
- **子命令**：
  - `init` — 初始化配置（调用 `setup_wizard`）
  - `doctor` — 运行诊断（调用 `doctor.py`）
  - 默认启动 HTTP 服务

### 4.10 Bot 层

#### 4.10.1 `bot/vikingbot/`
- **定位**：基于 Nanobot 的 OpenClaw 风格聊天机器人
- **特性**：
  - 本地/远程双模式
  - 7 个专用 Agent 工具
  - 自动会话记忆提交
  - 多通道支持（Telegram、飞书、钉钉、Slack、QQ）

---

## 5. 关键类与函数

### 5.1 核心类一览

| 类名 | 模块 | 职责 |
|------|------|------|
| `AsyncOpenViking` | `async_client.py` | 异步主客户端（单例） |
| `SyncOpenViking` | `sync_client.py` | 同步主客户端 |
| `OpenVikingService` | `service/core.py` | 主服务组合器 |
| `VikingFS` | `storage/viking_fs.py` | 文件系统抽象 |
| `VikingDBManager` | `storage/vikingdb_manager.py` | 向量数据库管理 |
| `Session` | `session/session.py` | 会话实体 |
| `HierarchicalRetriever` | `retrieve/hierarchical_retriever.py` | 分层检索器 |
| `Message` | `message/message.py` | 消息实体 |
| `EmbedderBase` | `models/embedder/base.py` | 嵌入模型基类 |
| `APIKeyManager` | `server/api_keys.py` | API 密钥管理 |

### 5.2 关键函数一览

| 函数 | 模块 | 职责 |
|------|------|------|
| `create_app()` | `server/app.py` | 创建 FastAPI 应用 |
| `initialize()` | `service/core.py` | 服务初始化 |
| `embed_compat()` | `models/embedder/base.py` | 兼容式嵌入 |
| `canonicalize_uri()` | `core/namespace.py` | URI 规范化 |
| `calculate_media_strategy()` | `parse/base.py` | 媒体策略计算 |
| `hotness_score()` | `retrieve/memory_lifecycle.py` | 热度评分 |

### 5.3 数据模型

#### 5.3.1 Message 结构
```python
@dataclass
class Message:
    id: str
    role: Literal["user", "assistant"]
    parts: List[Part]      # TextPart | ImagePart | ToolPart | ContextPart
    peer_id: Optional[str]
    created_at: str
```

#### 5.3.2 URI 命名空间
- **用户空间**：`viking://{account}/{user}/`
- **内容类型**：`memories/`, `resources/`, `skills/`, `sessions/`
- **Peer 隔离**：支持 `actor_peer_id` 实现多租户视图隔离

---

## 6. 依赖关系

### 6.1 外部依赖（主要）

| 依赖 | 用途 |
|------|------|
| `fastapi` | HTTP 服务框架 |
| `uvicorn` | ASGI 服务器 |
| `pydantic` | 数据模型与校验 |
| `httpx` | HTTP 客户端 |
| `openai` | OpenAI API 客户端 |
| `litellm` | 多模型统一调用 |
| `volcengine` | 火山引擎 SDK |
| `pdfplumber` | PDF 解析 |
| `python-docx` | Word 解析 |
| `openpyxl` | Excel 解析 |
| `tree-sitter` | 代码解析 |
| `opentelemetry-*` | 可观测性 |
| `cryptography` | 加密 |
| `mcp` | Model Context Protocol |

### 6.2 原生组件依赖

| 组件 | 语言 | 构建工具 | 用途 |
|------|------|----------|------|
| `ov_cli` | Rust | Cargo | 高性能 CLI |
| `ragfs` | Rust | Cargo | 文件系统绑定 |
| `ragfs-python` | Rust + Python | Maturin | Python 扩展 |
| `engine` | C++ | CMake | 向量检索引擎 |

### 6.3 可选依赖组

- `[bot]` — VikingBot 核心依赖
- `[bot-telegram]` / `[bot-feishu]` / `[bot-dingtalk]` / `[bot-slack]` / `[bot-qq]` — 各聊天通道
- `[langchain]` / `[langgraph]` — LangChain/LangGraph 集成
- `[local-embed]` — 本地嵌入（llama-cpp）
- `[gemini]` — Google Gemini 支持
- `[ocr]` — OCR 支持

---

## 7. 项目运行方式

### 7.1 安装

```bash
# PyPI 安装（推荐）
pip install openviking --upgrade --force-reinstall

# 带 Bot 功能
pip install "openviking[bot]"

# 从源码安装
git clone https://github.com/volcengine/OpenViking
cd OpenViking
uv pip install -e ".[bot]"
```

### 7.2 初始化配置

```bash
# 交互式初始化
openviking-server init

# 或带 Bot 初始化
openviking-server --with-bot
```

### 7.3 运行诊断

```bash
ov doctor
# 或
openviking-server doctor
```

### 7.4 启动服务

```bash
# 启动 HTTP 服务
openviking-server

# 指定配置
openviking-server --config /path/to/ov.conf

# 带 Bot 启动
openviking-server --with-bot

# 指定主机和端口
openviking-server --host 0.0.0.0 --port 8080
```

### 7.5 嵌入式使用（Python）

```python
from openviking import AsyncOpenViking

client = AsyncOpenViking(path="./data")
await client.initialize()

# 创建会话
session = client.session()

# 添加消息
await session.add_message(role="user", content="Hello")

# 搜索
results = await client.search("query", limit=5)

# 文件系统操作
await client.write("resources/doc.md", "# Hello")
content = await client.read("resources/doc.md")
```

### 7.6 使用 Rust CLI

```bash
# 安装
npm i -g @openviking/cli
# 或
cargo install --git https://github.com/volcengine/OpenViking ov_cli

# 使用
ov --help
ov ls
ov search "query"
```

---

## 8. 配置说明

### 8.1 主配置文件 (`ov.conf`)

默认路径：`~/.openviking/ov.conf`

```json
{
  "vlm": {
    "provider": "volcengine",
    "model": "doubao-seed-2-0-pro-260215",
    "api_key": "your-api-key",
    "api_base": "https://ark.cn-beijing.volces.com/api/v3"
  },
  "embedding": {
    "provider": "volcengine",
    "model": "your-embedding-model",
    "api_key": "your-api-key"
  },
  "storage": {
    "workspace": "~/.openviking/data"
  },
  "server": {
    "host": "127.0.0.1",
    "port": 8080
  }
}
```

### 8.2 配置环境变量

| 变量 | 说明 |
|------|------|
| `OPENVIKING_CONFIG` | 配置文件路径 |
| `OV_SKIP_OV_BUILD` | 跳过 ov CLI 构建 |
| `OV_SKIP_RAGFS_BUILD` | 跳过 ragfs 构建 |
| `OV_SKIP_STUDIO_BUILD` | 跳过 Web Studio 构建 |
| `OV_PREBUILT_BIN_DIR` | 预构建二进制目录 |

---

## 9. 测试体系

### 9.1 测试目录结构

```
tests/
├── unit/              # 单元测试
├── integration/       # 集成测试
├── server/            # API 接口测试
├── client/            # 客户端测试
├── storage/           # 存储层测试
├── session/           # 会话测试
├── retrieve/          # 检索测试
├── parse/             # 解析测试
├── cli/               # CLI 测试
├── metrics/           # 指标测试
├── telemetry/         # 遥测测试
├── observability/     # 可观测性测试
├── pyagfs/            # AGFS 测试
├── vectordb/          # 向量数据库测试
├── transaction/       # 事务测试
├── models/            # 模型测试
├── eval/              # 评估测试
├── misc/              # 杂项测试
└── agfs/              # AGFS 绑定测试
```

### 9.2 运行测试

```bash
# 全部测试
pytest

# 带覆盖率
pytest --cov=openviking --cov-report=term-missing

# 特定模块
pytest tests/unit/
pytest tests/integration/
```

---

## 10. 附录

### 10.1 术语表

| 术语 | 说明 |
|------|------|
| AGFS | Agent Global File System，Agent 全局文件系统 |
| RAGFS | Retrieval-Augmented Global File System |
| VLM | Vision Language Model，视觉语言模型 |
| L0/L1/L2 | 三级内容加载：摘要 / 概览 / 完整内容 |
| Peer |  actor_peer，用于多租户隔离的视图单元 |
| MCP | Model Context Protocol，模型上下文协议 |
| QueueFS | 基于队列的语义处理文件系统 |

### 10.2 相关文档

- [README.md](README.md) — 项目主文档
- [README_CN.md](README_CN.md) — 中文文档
- [CONTRIBUTING.md](CONTRIBUTING.md) — 贡献指南
- [docs/](docs/) — 完整文档站点源码

### 10.3 许可证

- **主项目**：AGPL-3.0
- `crates/` 目录：单独 LICENSE 文件
