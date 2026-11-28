# JFX34D Agent

面向 **JFX34D（JavaFX 四维几何渲染器）** 的 AI Agent 核心模块与自动化评测/数据集生成工作台。

项目将自然语言指令编译为结构化 **IR（Intermediate Representation，中间表示）** 批量驱动 4D 渲染场景与相机操作，并通过多轮执行回执（Tool Results）实现闭环自纠错与任务收尾；同时提供 `dataset` 工作台用于题库生成、自动/人工评分与模型横向评测。

---

## 总体架构

```text
用户输入 / 评测任务 (TaskGoal)
        │
        ▼
┌───────────────────────────────────────────────────────────┐
│  agent.interfaces.AgentInterface (AgentInterfaceImpl)     │
│  - 单后台守护线程 (agent-worker) + BlockingDeque 请求队列   │
│  - 多轮闭环调度 (最多 MAX_ROUNDS = 30 轮)                   │
└───────┬───────────────────────────────────▲───────────────┘
        │ messages (system + user + receipts)│ Markdown 回执 / 解析错误
        ▼                                   │
┌───────────────────────┐       ┌───────────┴───────────────┐
│ agent.llm.LLMClient   │       │ agent.ir.resolver.IRParser │
│ - OpenAI 兼容 Chat API │──────▶│ - 校验 version=1 / 操作上限 │
│ - DeepSeek / LM Studio│ JSON  │ - OperationRegistry (39类) │
└───────────────────────┘       └───────────┬───────────────┘
                                            │ IRBundle (IRCommand[])
                                            ▼
                                ┌───────────────────────────┐
                                │ agent.execute.CommandExecutor │
                                │ - 逐条执行 IOperation       │
                                │ - GuardedOperation 错误兜底 │
                                │ - FxThreads 切到 FX 主线程  │
                                └───────────┬───────────────┘
                                            │
                        ┌───────────────────┴───────────────────┐
                        ▼                                       ▼
          mai_onsyn.renderer.RendererInterface      HCloudbyte.ui.UIInterface
               (4D 模型树 / 网格 / 相机状态)              (相机机位书签 / 视口)
```

---

## 目录与模块划分

```text
jfx34d-agent/
├── agent/                          # AI Agent 核心运行时（包名：weilantianhai.agent）
│   ├── config/                     # 配置与密钥加载（AppConfig、DeepSeekConfig、EnvLoader）
│   ├── interfaces/                 # 对外门面、回调与多轮调度循环
│   │   ├── AgentInterface.java     # 入口接口：生命周期、队列提交、动态切换 LLMClient
│   │   ├── ResponseListener.java   # 最终文本回复 / 异常回调
│   │   └── impl/
│   │       ├── AgentInterfaceImpl.java # 多轮对话主循环（最多 30 轮）
│   │       └── TraceAnalysis.java      # 从执行回执中拆分类型级/执行级错误
│   ├── ir/                         # 中间表示（IR）定义与 39 个场景操作实现
│   │   ├── IRBundle.java           # 单轮输出结构（version、done、content、operations）
│   │   ├── IRCommand.java          # 单条指令（type、id、no_result、impl）
│   │   ├── resolver/
│   │   │   ├── IRParser.java       # JSON → IRBundle 解析与合法性校验
│   │   │   └── OperationRegistry.java # 39 种指令的工厂注册表
│   │   └── operations/             # 具体操作实现（继承 GuardedOperation / FxThreads 调度）
│   ├── execute/                    # 指令执行器与 Markdown 回执格式化
│   ├── llm/                        # LLM HTTP 客户端与系统提示词加载（/prompts/system.md）
│   ├── trace/                      # 逐轮追踪数据（RoundTrace、TraceListener）
│   └── util/                       # JSON 参数解析辅助
└── dataset/                        # 评测与数据集采集工作台（包名：weilantianhai.dataset）
    ├── core/                       # 任务执行器、场景快照与基线复位、自动判据评估
    ├── tasks/                      # 内置题库、JSONL 加载与 LLM 自动出题
    ├── store/                      # 数据集落盘（raw / index.jsonl / summary）
    ├── summary/                    # 指标聚合统计（MetricsAggregator）
    ├── ui/                         # JavaFX 工作台入口（DatasetLauncher / DatasetApp）
    └── README.md                   # 数据集工具详细使用说明
```

---

## 核心设计要点

### 1. 基于 JSON IR 的多轮闭环协议
- **协议结构**：LLM 每轮返回一条 JSON（`version: 1`），包含 `done`、`content` 与 `operations` 数组（单轮最多 `AppConfig.MAX_OPERATIONS = 50` 条）。
- **两段式收尾**：当 `done = false` 时执行 `operations`，将 `no_result = false` 的结果拼为 Markdown 回执以 `[Tool Results]` 身份喂回对话继续下一轮；当 `done = true`（且 `operations` 为空）时结束循环并向用户返回 `content`。
- **容错自愈**：无论是 `IRParser` 解析报错，还是单条操作执行异常，都不会直接中断请求。`GuardedOperation` 会捕获解析期与运行期错误并转为标准 Error Markdown 回传给 LLM，让模型在下一轮自行修正参数或调用方式。

### 2. 39 类受控 4D 场景操作（`OperationRegistry`）
指令通过 `OperationRegistry` 集中注册，按职责分为 8 组：
- **相机位置（3）**：`GET_CAMERA_POS`、`MOVE_CAMERA_POS`、`SET_CAMERA_POS`
- **相机视角（3）**：`GET_CAMERA_VIEW`、`ROTATE_CAMERA_VIEW`、`SET_CAMERA_VIEW`
- **相机机位书签（6）**：`LIST / SAVE / SET / GO / RENAME / DELETE_CAMERA_BOOKMARK`（联动 `UIInterface`）
- **模型树管理（9）**：`LIST / CREATE / DELETE / COPY / MERGE / RENAME / SET_MODEL_VISIBLE` 等
- **模型变换（2）**：`GET_MODEL_MATRIX`、`TRANSFORM_MODEL`
- **4D 基础几何生成（7）**：`CREATE_TETRAHEDRON`、`CREATE_5CELL`、`CREATE_16CELL`、`CREATE_TESSERACT`、`CREATE_PRISM4`、`CREATE_CONE4`、`CREATE_BALL4`
- **4D 网格雕刻（7）**：`GET_MODEL_INFO`、`GET_TETRAHEDRON`、`SET_TETRAHEDRON_VERTEX`、`TRANSFORM_TETRAHEDRONS`、`ADD_TETRAHEDRON`、`REMOVE_TETRAHEDRON`、`SLICE_MODEL`
- **历史数据集查询（2）**：`LIST_DATASET_CATEGORIES`、`GET_DATASET_RECORDS`

### 3. 线程模型与 JavaFX 线程封送
- `AgentInterfaceImpl` 使用单独的后台守护线程 `agent-worker` 从 `BlockingDeque` 顺序消费请求，不阻塞 UI。
- 涉及渲染器与 UI 状态读写的 `IOperation` 通过 `FxThreads.call/run`（`Platform.runLater` + `CountDownLatch`）同步封送到 JavaFX Application Thread 执行。

### 4. 模型接入与运行时热切换
- `LLMClient` 基于 `java.net.http.HttpClient` 对接 OpenAI 兼容 `/chat/completions` 接口，内置两套预设：
  - **DeepSeek**：从 `src/main/resources/deepseek.properties` 与 `.env` 读取 `baseURL`、`model` 与密钥环境变量名。
  - **本地 LM Studio**：默认连接 `http://localhost:1234/v1`（`qwen/qwen3.5-9b`）。
- 支持思考模式开关（`thinking.type` / `reasoning_effort`）及采样温度控制；`AgentInterface.setClient(...)` 支持在任务间隙切换底层模型以做横向对比。

### 5. 可观测性与数据集评测（`trace` + `dataset`）
- 每轮执行生成 `RoundTrace`，结合 `TraceAnalysis` 将错误细分为 **类型级错误（`typeErrors`）** 与 **执行级错误（`execErrors`）**，并在每轮后通过 `SceneSnapshotter` 采集世界状态快照。
- 评测工作台入口为 `weilantianhai.dataset.ui.DatasetLauncher`（内含 `StartPanel`、`ScorePanel` 与 4D 视口），具体参数与出题/打分流程参见 [dataset/README.md](./dataset/README.md)。

---

## 运行依赖说明

本仓库为代码模块归档，完整编译运行需将其置于包含以下宿主依赖的 JavaFX / Maven 工程中：
- **宿主模块**：`mai_onsyn.renderer.*`（4D 渲染引擎）、`HCloudbyte.ui.*`（宿主窗口与机位 UI 接口）
- **三方库**：`fastjson2`、JavaFX、`atlantafx`（`PrimerDark` 主题）
- **资源与配置**：classpath 下的 `/prompts/system.md`、`src/main/resources/deepseek.properties` 及根目录 `.env`
