# TeleDAP Analysis

> 本文系统整合 **TeleDAP** 的全景概览、系统与协议架构、开发与代码架构、测试方案与方法以及完整测试用例清单（整理自 `docs/architecture-and-testing/` 下的 `README.md` 与 `01`–`04`；MCP 协议层的专题开发指南见 [MCP协议开发指南](../../05-ai-and-data/ai-machine-learning/mcp-protocol-development.md)）。
>
> **统计口径**：基于工作区代码（v0.1.0，含 CodeLLDB + GDB 适配、stdio + HTTP/SSE 传输、OpenOCD 进程集成），共包含 **1 个根 binary + 8 个内部 crate**、**30 个 MCP 工具**、**221 个 Rust 测试函数** 及 **2 个 7 阶段 E2E 脚本**。

## 核心指标速览

| 维度 | 现状 |
| --- | --- |
| **Workspace 构成** | 根 binary `teledap` + 8 个库 crate（`dap-types`, `dap-codec`, `dap-client`, `dap-trace`, `debug-session`, `mcp-protocol`, `debug-bridge`, `openocd-client`） |
| **代码规模** | 源码约 11,707 行（含内联单元测试）+ 集成测试约 2,233 行 |
| **运行形态** | MCP stdio（管道默认）、MCP HTTP/SSE（`--http`）、CLI 验证模式（终端或 `--cli`） |
| **协议支持** | MCP JSON-RPC 2.0（行分隔 / HTTP+SSE）、DAP（`Content-Length` 帧，103 个规范类型）、OpenOCD Tcl（`\x1a` 终结） |
| **调试后端** | CodeLLDB（DAP）、GDB（`gdb -i dap`）、OpenOCD（子进程 Tcl） |
| **MCP 工具数** | **30 个** = 21 个状态门控工具 + 4 个本地辅助工具 + 5 个 OpenOCD 工具 |
| **自动化测试** | **221 个 Rust 测试函数**（192 单元 + 29 集成）+ **2 个 E2E 脚本**（7 阶段、22 条断言） |

---

## 1. 系统与协议架构

### 1.1 项目定位与核心问题

TeleDAP 是一个**有状态的协议适配器（Stateful Protocol Adapter）**。它位于 AI 客户端（Claude Desktop、Claude Code、浏览器或自定义 Agent）与底层调试工具（CodeLLDB、GDB、OpenOCD）之间，将 AI 发出的无状态 MCP 工具调用，翻译为有状态的调试器操作。

TeleDAP 本身**不实现调试器**，也**不实现通用 MCP 框架**，而是专注解决两端之间的**三处核心不匹配**：

| 不匹配维度 | AI / MCP 一侧 | 调试器 / DAP 一侧 | TeleDAP 的架构应对 |
| --- | --- | --- | --- |
| **传输协议** | 行分隔 JSON-RPC 2.0（`\n`）或 HTTP+SSE | `Content-Length: N\r\n\r\n<JSON>` 帧或 Tcl 控制符流 | 三套独立编解码与传输实现，互不混用 |
| **状态模型** | 每次 `tools/call` 无状态 | 会话有 5 个离散状态，受异步事件驱动 | 显式有限状态机 + 三层操作门控 + 后台事件消费循环 |
| **语义抽象** | 短相对路径、按变量名查找、一次获取完整上下文 | 系统绝对路径、整数句柄（`variablesReference`）、逐层查询 | `PathMapper`、`VariableHandleCache`、`BreakpointCache`、上下文快照 |

### 1.2 系统全景图

```text
┌────────────────────┐   MCP 行分隔 JSON    ┌─────────────────────────────────────────────┐
│ AI 客户端           │ ───────────────────► │ teledap (根 binary)                         │
│ Claude Desktop/Code│ ◄─────────────────── │                                             │
└────────────────────┘                      │  src/mcp_router.rs (传输无关路由)            │
                                            │    ├─ initialize / tools/list / tools/call  │
┌────────────────────┐   HTTP/1.1 + SSE     │    ▼                                        │
│ 浏览器 / 多 Agent   │ ◄──────────────────► │  debug-bridge (MCP → DAP 桥接层)            │
│ (共享同一调试会话)  │  GET /sse            │    ├─ ToolRegistry (状态过滤 + 门控 + 分派)   │
└────────────────────┘  POST /message       │    ├─ tools.rs (30 个 MCP 工具定义)          │
                                            │    └─ handlers/{lifecycle,execution,        │
┌────────────────────┐                      │         breakpoint,inspect,openocd}         │
│ 终端人工验证 (--cli) │ ───────────────────► │    ▼                                        │
└────────────────────┘                      │  debug-session (领域层)                      │
                                            │    ├─ SessionState (5 状态) & HaltState      │
                                            │    ├─ ToolAvailability (门控矩阵)            │
                                            │    ├─ PathMapper / VariableHandleCache      │
                                            │    └─ BreakpointCache / ContextChain        │
                                            │    ▼                                        │
                                            │  dap-client (进程与类型化 RPC 层)            │
                                            │    ├─ 子进程 stdin/stdout + stderr 排空      │
                                            │    ├─ oneshot 请求/响应 + mpsc 事件流        │
                                            │    ▼                                        │
                                            │  dap-codec + dap-types + dap-trace          │
                                            └──────────────────────┬──────────────────────┘
                                                                   │ Content-Length 帧
                                                        ┌──────────▼──────────┐
                                                        │ codelldb / gdb -i dap│
                                                        └─────────────────────┘

  旁路通道：openocd-client ── 子进程 stdin/stdout (Tcl, \x1a 终结) ──► openocd
           由 server.rs / http_server.rs 以 Arc<RwLock<Option<OpenOcdClient>>> 组合持有
```

### 1.3 三种运行形态（Tri-mode Binary）

同一个 `teledap` 可执行文件支持三种入口模式，`src/main.rs` 按固定优先级选择：

| 优先级 | 运行模式 | 触发条件 | 入口模块 | 对端协议 | 典型用途 |
| :---: | --- | --- | --- | --- | --- |
| 1 | **HTTP/SSE** | 传入 `--http`（默认端口 `8080`） | `src/http_server.rs` | `GET /sse` + `POST /message?session_id=<uuid>` | MCP Inspector、浏览器、多 Agent 共享会话 |
| 2 | **CLI 验证** | 传入 `--cli`，或 `stdin.is_terminal() == true` | `src/cli.rs` | 无（直接调用 `DebugSession`） | 本地端到端调试验证、回归测试、演示 |
| 3 | **MCP stdio** | 默认（`stdin` 为管道且未指定 `--http`/`--cli`） | `src/server.rs` | 行分隔 JSON-RPC 2.0（stdin/stdout） | Claude Desktop / Claude Code 等拉起 |

**两条关键运行约束**：

1. **stdout 协议独占**：MCP stdio 模式下，`stdout` 只能输出合法 JSON-RPC 行；所有 `tracing` 日志必须输出到 `stderr`。
2. **HTTP 安全边界**：HTTP 模式默认监听 `0.0.0.0`，无鉴权、无 TLS，定位为本机/内网开发调试工具，不可直接暴露公网。

### 1.4 三套线协议设计

TeleDAP 不强行抽象“通用帧层”，而是针对三种协议的不同边界语义分别实现：

- **MCP 协议层（AI ↔ TeleDAP）**：
  - **stdio 传输**（`mcp-protocol/src/transport.rs`）：基于 `BufReader::read_line()` 逐行读取，跳过空行；含数字 `id`（`u64`）为请求，无 `id` 或 `id: null` 为通知，字符串 `id`/缺 `method`/非对象返回协议错误。
  - **HTTP/SSE 传输**（`src/http_server.rs`，遵循 MCP `2025-03-26` HTTP/SSE 约定，详见 [SSE](../../02-application-development/backend-architecture/sse.md) 与 [MCP协议开发指南](../../05-ai-and-data/ai-machine-learning/mcp-protocol-development.md)）：`GET /sse` 分配 UUID v4 `session_id` 并首条推送 `event: endpoint`；`POST /message?session_id=<uuid>` 立即返回 `202 Accepted`（未知会话返回 `404`），异步路由后通过 SSE 流推送 `event: message`。所有连接共享同一个 `DebugSession` 与 `OpenOcdClient`，但各自维护独立的 MCP `initialize` 状态。
- **DAP 协议层（TeleDAP ↔ CodeLLDB / GDB）**：
  - **线格式**：`Content-Length: <N>\r\n\r\n<N 字节 UTF-8 JSON>`。
  - **编解码保护**（`dap-codec/src/lib.rs`）：完整处理半包（返回 `Ok(None)`）、粘包（单缓冲区多帧）、3 段渐进分片；头部无 `\r\n\r\n` 且超过 **4 KiB** 拒绝；单帧超过 **4 MiB**（可配置）拒绝。
  - **协议类型**（`dap-types`）：覆盖 103 个 DAP 规范类型（42 个请求、17 个事件、36 个数据结构及反向请求），`ProtocolMessage` 通过 `#[serde(tag = "type")]` 内部标记自动分发 `request` / `response` / `event`。
- **OpenOCD Tcl 协议层（TeleDAP ↔ OpenOCD）**：
  - 通过子进程 `stdin/stdout` 传输单行 Tcl 命令（当前实现为子进程管道而非 TCP 4444）。
  - 响应以控制字符 `\x1a`（SUB）作为结束标记；通过 `command_lock` 串行化命令执行，避免并发响应交错。

### 1.5 会话状态机与事件流

**五状态有限状态机（`debug-session/src/state.rs`）**：

```text
                  start()
Disconnected ───────────────► Connected
     ▲                            │
     │                     initialize()
     │                            ▼
     │       launch() +      Initialized
     │       configDone /      │     │
     │       attach()          ▼     │
     │                 ┌── Running ◄─┘
     │                 │      │
     │       pause()   │      │ stopped event
     │                 ▼      ▼
     │                 │   Halted
     │                 │      │
     │     continue() /│      │ step_over / step_in / step_out
     │                 └──────┘
     │
     └────── shutdown() / terminated / exited (任意非 Disconnected 状态)
```

- **合法转移集中校验**：所有状态转换统一经由 `DebugSession::transition_to()`，依赖 `SessionState::can_transition_to()` 判定；非法转移返回 `DebugSessionError::InvalidState`（附带当前状态与合法前驱提示）。
- **停止详情（`HaltState`）**：进入 `Halted` 时记录 `thread_ids`、`stop_reason`（`breakpoint`/`step`/`exception`/`pause`）与 `hit_breakpoint_ids`，恢复运行或断开时清空。

**DAP 事件流与状态感知**：

| DAP 事件 | 状态机行为 | 副作用 |
| --- | --- | --- |
| `initialized` | 若非 `Initialized` 则转移（幂等） | 广播 `watch` |
| `stopped` | 转移至 `Halted`，更新 `HaltState` | 广播 `watch` |
| `continued` | 清空 `HaltState`，若非 `Running` 则转移（幂等） | 清空变量缓存，广播 `watch` |
| `terminated` / `exited` | best-effort 关闭客户端，转移至 `Disconnected` | 清空变量与断点缓存，广播 `watch` |
| `breakpoint` | 状态不变 | 按 ID 更新 `BreakpointCache` |
| `thread` | 状态不变 | 线程退出时从 `HaltState` 移除 |
| `output` / 其他 | 透传 | 记录日志 / 供 CLI 打印 |

客户端状态感知机制：

- **stdio 模式**：轮询模式。AI 通过调用 `tools/list`（工具集随状态变化）或 `get_state` 显式感知状态，避免推送竞态。
- **HTTP/SSE 模式**：除轮询外，`spawn_state_change_broadcaster` 监听 `watch::channel`，状态变化时向所有已连接客户端广播 `notifications/tools/list_changed`。

### 1.6 三层状态门控与 30 个 MCP 工具体系

**三层门控设计**：

1. **发现层**：`ToolRegistry::list_tools_for_state(state)` 使 `tools/list` 仅返回当前状态合法的工具。
2. **入口层**：`ToolRegistry::dispatch()` 在路由前校验 `ToolAvailability::is_allowed(op, state)`，拒绝时返回 `CallToolResult { isError: true }`（附所需状态说明）。
3. **领域层**：`DebugSession` 每个方法内部调用 `gate()`，确保 CLI 或直接库调用同样受状态保护。

**30 个 MCP 工具完整矩阵**：

| 分类 | 工具名 | 允许状态 | 底层 DAP 命令 / 动作 |
| --- | --- | --- | --- |
| **生命周期 (6)** | `start` | `Disconnected` | 启动 codelldb / gdb 子进程 |
| | `initialize` | `Connected` | `initialize` |
| | `launch` | `Initialized` | `launch`（codelldb 非阻塞 / GDB 阻塞） |
| | `attach` | `Initialized` | `attach` |
| | `configuration_done` | `Initialized` | `configurationDone` |
| | `shutdown` | 非 `Disconnected` | `disconnect` + kill 子进程 |
| **执行控制 (5)** | `continue` | `Halted` | `continue` |
| | `step_over` | `Halted` | `next` |
| | `step_in` | `Halted` | `stepIn` |
| | `step_out` | `Halted` | `stepOut` |
| | `pause` | `Running` | `pause` |
| **断点管理 (3)** | `set_breakpoints` | `Initialized` / `Running` / `Halted` | `setBreakpoints`（自动路径映射） |
| | `set_function_breakpoints` | `Initialized` / `Running` / `Halted` | `setFunctionBreakpoints` |
| | `list_breakpoints` | `Initialized` / `Running` / `Halted` | 读取本地 `BreakpointCache` |
| **检查自省 (7)** | `get_threads` | `Running` / `Halted` | `threads` |
| | `get_stack_trace` | `Halted` | `stackTrace` |
| | `get_scopes` | `Halted` | `scopes` |
| | `get_variables` | `Halted` | `variables`（填充变量缓存） |
| | `evaluate` | `Halted` | `evaluate` |
| | `set_variable` | `Halted` | `setVariable` |
| | `assemble_context` | `Halted` | 链式调用 `threads → stackTrace → scopes → variables` |
| **本地辅助 (4)** | `get_state` | 任意 | 返回当前状态、停止详情与可用操作 |
| | `register_path_alias` | 任意 | 更新 `PathMapper` 别名 |
| | `register_base_dir` | 任意 | 更新 `PathMapper` 基目录 |
| | `search_variables` | 任意 | 在 `VariableHandleCache` 中模糊搜索 |
| **OpenOCD (5)** | `openocd_start` | 任意 | 启动 OpenOCD 子进程 |
| | `openocd_stop` | 任意 | 发送 Tcl `shutdown` 并终止进程 |
| | `openocd_status` | 任意 | 查询运行状态、uptime、日志目录 |
| | `openocd_output` | 任意 | 读取 `openocd_stdout.log` / `stderr.log` 尾部 |
| | `openocd_send` | 任意 | 发送单行 Tcl 命令并等待 `\x1a` |

### 1.7 核心辅助机制

1. **双向路径映射（`PathMapper`）**：
   - 支持 `register_alias("src", "/proj/src")` 与 `register_base_dir("/proj")`。
   - 词法匹配（不做 `canonicalize`，避免 Windows `\\?\` 前缀问题），多个别名采用**最长前缀优先**。
   - `launch` 与 `set_breakpoints` 自动正向解析，支持在构建完成前预设断点。
2. **变量句柄缓存（`VariableHandleCache`）**：
   - 缓存 `name / frame_id / scope_name / variablesReference / type / child_count`。
   - 四级查找优先级：`name+frame+scope` → `name+frame` → `name` → 大小写不敏感模糊搜索（`search_variables`）。
   - 离开 `Halted` 时整体 `invalidate()`，防止返回过期句柄。
3. **断点缓存（`BreakpointCache`）**：
   - 维护按源文件索引的源断点与函数断点，响应 `breakpoint` 事件增量更新，断开时清空。
4. **双通道可观测性**：
   - **`tracing`**：面向开发/运维的进程级日志，输出至 `stderr`（stdio 默认 `warn`，HTTP 默认 `info`，可通过 `RUST_LOG` 覆写）。
   - **`dap-trace`**：面向会话审计与回放的非阻塞记录器，经 unbounded `mpsc` 写入内存环形缓冲（默认 10,000 条）与可选 `teledap_<id>.jsonl` 文件，结果字段截断至 500 字符。

### 1.8 端到端数据流示例（从启动到断点检查）

```text
AI 客户端                     TeleDAP (Router→Bridge→Session→Client)          codelldb
  │ tools/call start              │                                              │
  ├──────────────────────────────►│ gate(Disconnected) → spawn + stdout/stderr   │
  │                               ├─────────────────────────────────────────────►│
  │◄──────────────────────────────┤ state = Connected                            │
  │ tools/call initialize         │                                              │
  ├──────────────────────────────►│ gate(Connected) → DAP initialize (adapterID) │
  │                               ├─────────────────────────────────────────────►│
  │◄──────────────────────────────┤ Capabilities, state = Initialized            │
  │ tools/call launch             │                                              │
  ├──────────────────────────────►│ gate(Initialized) → send_request_nb(launch)  │
  │                               ├─────────────────────────────────────────────►│
  │                               │              ◄── initialized event (幂等) ───┤
  │ tools/call set_breakpoints    │                                              │
  ├──────────────────────────────►│ PathMapper 解析 → DAP setBreakpoints         │
  │                               ├─────────────────────────────────────────────►│
  │◄──────────────────────────────┤ Verified Breakpoints                         │
  │ tools/call configuration_done │                                              │
  ├──────────────────────────────►│ DAP configurationDone → state = Running      │
  │                               ├─────────────────────────────────────────────►│
  │                               │              ◄── stopped event (bp hit) ─────┤
  │                               │ state = Halted, 更新 HaltState               │
  │ tools/call assemble_context   │                                              │
  ├──────────────────────────────►│ threads → stackTrace → scopes → variables    │
  │◄──────────────────────────────┤ 完整嵌套 JSON 上下文快照 + 填充变量缓存       │
```

---

## 2. 开发与代码架构

### 2.1 四层架构与依赖拓扑

TeleDAP 按职责划分为 **协议层 → 领域层 → 桥接层 → 入口层**，依赖方向严格自顶向下：

```text
teledap (根 binary — 入口与组装层)
├── debug-bridge (桥接层)
│   ├── debug-session (领域层)
│   │   ├── dap-client (进程与 RPC 层)
│   │   │   ├── dap-codec (协议帧层)
│   │   │   │   └── dap-types (叶子类型层)
│   │   │   ├── dap-types
│   │   │   └── dap-trace (审计层)
│   │   └── dap-types
│   ├── mcp-protocol (协议层)
│   ├── dap-types
│   ├── dap-trace
│   └── openocd-client (旁路硬件进程层)
└── (直接依赖上述各内部 crate 完成组装)
```

**六条依赖红线**：

1. **`dap-types` 是零内部依赖叶子**：仅依赖 `serde` / `serde_json`，绝不引入 I/O 或异步运行时。
2. **协议层不认识业务**：`dap-codec` 只认识 `ProtocolMessage`；`mcp-protocol` 只认识 JSON-RPC 与 MCP 基础类型。
3. **领域层不认识 MCP/HTTP**：`debug-session` 不依赖 `mcp-protocol`，确保 CLI、stdio 与 HTTP 共享同一领域逻辑。
4. **桥接层不直接操作 `dap-client`**：`debug-bridge` 仅通过 `debug-session` 交互；`dap-client` 只允许出现在其 `[dev-dependencies]` 中用于集成测试。
5. **`openocd-client` 与 DAP 栈正交**：不依赖 `dap-types` / `dap-client`，不感知 `DebugSession`。
6. **根 crate 不堆业务逻辑**：`src/` 只负责参数解析、模式选择、传输循环、HTTP 路由与生命周期清理。

### 2.2 Workspace 目录与各包职责

```text
teledap-main/
├── Cargo.toml                  # workspace members + 统一 [workspace.dependencies]
├── src/                        # 根 binary (teledap)
│   ├── main.rs                 # 三模式选择 + tracing(stderr) 初始化
│   ├── mcp_router.rs           # 传输无关的 JSON-RPC 路由 (McpRouter)
│   ├── server.rs               # MCP stdio 循环 + DAP 事件消费 + cleanup_session
│   ├── http_server.rs          # axum HTTP/SSE 服务 + SharedSession + 状态广播
│   └── cli.rs                  # 8 步 CLI 验证流程 + 参数解析
└── crates/
    ├── dap-types/src/          # 103 个 DAP 类型 (base/enums/types/capabilities/events/requests/reverse_requests)
    ├── dap-codec/src/          # Content-Length Decoder/Encoder (lib.rs)
    ├── dap-client/             # 进程管理、类型化 RPC、oneshot/mpsc (src/ + tests/)
    ├── dap-trace/src/          # 非阻塞审计 (entry/handle/logger)
    ├── debug-session/          # 状态机、门控、缓存、路径映射、会话 (src/ + tests/)
    ├── mcp-protocol/src/       # JSON-RPC 类型与 stdio 传输 (types/transport/error)
    ├── debug-bridge/           # 30 工具定义、ToolRegistry、5 组 handlers (src/ + tests/)
    └── openocd-client/src/     # OpenOCD 子进程与 Tcl 命令收发 (client/error)
```

| 包名 | 源码行（含单测） | 集成测试行 | 核心导出符号 | 明确不该做的事 |
| --- | ---: | ---: | --- | --- |
| `dap-types` | 3,057 | — | `ProtocolMessage`, `DapRequest`, 42 Requests, 17 Events | 不做进程/网络 I/O |
| `dap-codec` | 429 | — | `DapCodec`, `encode_to_bytes` | 不解析业务命令语义 |
| `dap-client` | 536 | 329 | `DapClient`, `AdapterConfig`, `AdapterKind` | 不做会话状态门控 |
| `dap-trace` | 591 | — | `TraceHandle`, `TraceEntry`, `TraceSource` | 不阻塞主业务流程 |
| `debug-session` | 2,575 | 606 | `DebugSession`, `SessionState`, `ToolAvailability`, `PathMapper`, `VariableHandleCache`, `BreakpointCache` | 不引用 MCP/HTTP |
| `mcp-protocol` | 658 | — | `McpServer`, `IncomingMessage`, `Tool`, `CallToolResult` | 不调用调试器 |
| `debug-bridge` | 1,815 | 1,298 | `ToolRegistry`, `BridgeError`, `all_tools`, `tool_operation` | 不直接持有 `DapClient` |
| `openocd-client` | 521 | — | `OpenOcdClient`, `OpenOcdClientError` | 不依赖 DAP 协议栈 |
| `teledap` (root) | 1,525 | — | `main`, `McpRouter`, `SharedSession` | 不堆积调试业务逻辑 |

### 2.3 核心设计决策

1. **`DapRequest` 类型化 RPC**：
   ```rust
   pub trait DapRequest {
       const COMMAND: &'static str;
       type Arguments: Serialize + Default;
       type Response: DeserializeOwned;
   }
   ```
   调用方只需写 `client.send_request::<ContinueRequest>(args).await`，命令名、入参和出参均在编译期强校验。
2. **`pending_requests` “先登记、后写入”防竞态**：`DapClient::send_request()` 严格按以下顺序执行：原子分配递增 `seq` → 创建 `oneshot::channel()` → **先将 `tx` 插入 `pending_requests[seq]`** → 再编码帧并写入子进程 `stdin` → 等待 `rx.await`。若颠倒插入与写入顺序，适配器快速回包会导致后台 stdout 读取任务找不到 `request_seq` 而丢包。
3. **适配器方言分流（CodeLLDB vs GDB）**：CodeLLDB 会将 `launch` 响应延迟至收到 `configurationDone` 之后，阻塞等待会导致死锁。因此 `debug-session` 按 `AdapterKind` 分流：`Codelldb` 使用非阻塞 `send_request_nb()`（fire-and-forget），`Gdb` 使用常规阻塞 `send_request()`。
4. **传输无关的 `McpRouter`**：`src/mcp_router.rs` 封装了 `initialize` / `tools/list` / `tools/call` 路由及单客户端 `initialized` 标志，不依赖 `axum` 或 `stdin`。stdio 用单个 `McpRouter` 串行处理；HTTP/SSE 为每个连接分配独立 `McpRouter`，共享 `Arc<DebugSession>` 与 `Arc<RwLock<Option<OpenOcdClient>>>`。
5. **无 `DapClient` Mock Trait 的取舍**：`DebugSession` 直接持有具体类型 `DapClient`，未为单元测试强行抽 trait 做 mock；而是将所有纯逻辑（状态机、门控表、路径映射、变量缓存、断点缓存）下沉到无 I/O 模块，用纯单元测试 100% 覆盖，跨进程交互则由真实适配器集成测试验证。
6. **独立 `stderr` 排空任务**：所有子进程（codelldb、gdb、openocd）在 spawn 后都会启动独立异步任务持续排空 `stderr`，避免 verbose 日志写满操作系统管道缓冲区导致子进程死锁。

### 2.4 并发任务与锁模型

**后台异步任务清单**：

| 后台任务 | 创建位置 | 输入 | 输出 | 退出条件 |
| --- | --- | --- | --- | --- |
| stdio 主循环 | `server::run` | `stdin` 行 | `stdout` 行 | `stdin` EOF |
| DAP stdout reader | `DapClient::start` | 适配器 `stdout` | `oneshot` / `mpsc` | `stdout` EOF 或解码错 |
| DAP stderr drain | `DapClient::start` | 适配器 `stderr` | `tracing::debug!` | `stderr` EOF |
| DAP 事件消费 | `server::spawn_dap_event_loop` | `recv_event()` | 更新 `DebugSession` | 事件通道关闭 |
| HTTP 状态广播 | `http_server::spawn_state_change_broadcaster` | `watch` 变化 | 广播 `list_changed` | `watch` 关闭 |
| OpenOCD stdout reader | `OpenOcdClient::start` | `stdout` | 共享缓冲 + 可选日志 | `stdout` EOF |
| OpenOCD stderr reader | `OpenOcdClient::start` | `stderr` | 可选日志或丢弃 | `stderr` EOF |
| Trace logger | `TraceHandle::new` | `mpsc` 条目 | 环形缓冲 + JSONL | 所有 sender 释放 |

**共享状态与锁约定**：

| 共享数据 | 同步原语 | 关键约束 |
| --- | --- | --- |
| `DapClient.stdin` / `child` | `tokio::Mutex<Option<_>>` | 仅在写入帧时持锁，**绝不在持锁期间等待响应** |
| `DapClient.pending_requests` | `Arc<Mutex<HashMap<u64, oneshot::Sender>>>` | 短临界区操作 |
| `DapClient.event_rx` | `Mutex<UnboundedReceiver<Event>>` | 必须保持**单消费者**，否则会丢失状态机事件 |
| `DebugSession` 状态/能力/路径映射 | `tokio::RwLock` | 读多写少 |
| `VariableHandleCache` / `BreakpointCache` | 内部 `RwLock` | 会话内共享，切出 `Halted` 时失效 |
| `TraceHandle.ring` | `parking_lot::RwLock<VecDeque>` | 同步短临界区 |
| `OpenOcdClient.stdout_lines` | `Mutex<VecDeque>` + `Notify` | 最多保留 1,000 行，`command_lock` 串行化命令 |

### 2.5 错误传播链路

```text
std::io::Error / serde_json::Error
        │
        ▼
DapClientError (SpawnFailed / ProcessExited / NotConnected / DapRequestFailed / DapProtocol / Timeout / Io / Json)
        │ #[from]
        ▼
DebugSessionError (DapClient / InvalidState / StaleContext / ExpansionDepthExceeded / Timeout)
        │ #[from]
        ▼
BridgeError (UnknownTool / Session / InvalidParams / Json / Internal)
        │
        ├─► CallToolResult { isError: true }   ← tools/call 正常失败路径（模型可据此自纠）
        └─► JSON-RPC error                     ← 仅协议解析失败、未知方法、未初始化、缺 params/name
```

**事件反序列化容错**：`stopped` / `continued` / `exited` / `breakpoint` 事件体解析失败时，仅记录 `warn` 并回退默认值继续处理，不中断整个事件循环。

### 2.6 编码约定与扩展指南

**编码规范**：

- **JSON 字段**：统一 `#[serde(rename_all = "camelCase")]`；缩写词（`adapterID`、`clientID`）必须显式 `#[serde(rename = "...")]`。
- **可选字段**：统一 `#[serde(default, skip_serializing_if = "Option::is_none")]`。
- **空响应体**：部分适配器（codelldb 的 `next`/`stepIn`/`stepOut`/`pause`）返回 `null` 而非 `{}`，需使用自定义 `NoResponseBody` 反序列化。
- **依赖集中**：所有依赖版本声明在根 `Cargo.toml` 的 `[workspace.dependencies]`，新 crate 须同时加入 `members` 与 `[workspace.dependencies]`。
- **模块入口**：各 crate 的 `lib.rs` 仅做模块声明与 `pub use` 重导出。

**常见改动定位与扩展步骤**（新增 MCP 工具与扩展 MCP 协议方法的完整代码实战见 [MCP协议开发指南](../../05-ai-and-data/ai-machine-learning/mcp-protocol-development.md)）：

| 扩展需求 | 修改清单（按顺序） |
| --- | --- |
| **新增 MCP 工具** | 1. `debug-bridge/src/tools.rs`（定义 `Tool` 的 camelCase schema + `tool_operation` 映射）<br>2. `debug-session/src/gating.rs`（加入 `allowed_states` 与 `ALL_OPERATIONS`）<br>3. `debug-bridge/src/handlers/*.rs`（DTO 反序列化与 `handle_*`）<br>4. `debug-bridge/src/registry.rs`（在 `dispatch()` 添加分支）<br>5. 补齐 handler 单测、`tools.rs` 计数与集成测试 |
| **新增 DAP 命令** | 1. `dap-types/src/requests.rs`（`Arguments`、`Response`、unit struct + `impl DapRequest`）<br>2. `debug-session/src/session.rs`（领域方法 + `gate()`）<br>3. 对应 handler 与 serde 契约测试 |
| **接入新 DAP 适配器** | 1. `dap-client/src/client.rs` 扩展 `AdapterKind`<br>2. `debug-session/src/session.rs` 调整 `launch` / `configuration_done` 阻塞策略<br>3. `handlers/lifecycle.rs` 与 `src/cli.rs` 增加默认 `adapterId` 与参数支持 |
| **新增传输层（如 WebSocket）** | 1. 每连接实例化一个 `McpRouter`，共享 `DebugSession` / `OpenOcdClient`<br>2. 复用 `cleanup_session` 与 `watch` 状态广播<br>3. 补充传输层握手与并发单测 |

### 2.7 已知架构张力与健壮性待改进项

1. **领域模型未完全接线**：`debug-session/src/context.rs`（`ContextChain`）与 `variables.rs`（`VariableExpander`）已定义完整结构，但 `handle_assemble_context` 目前手工拼接 JSON，`maxDepth` 仅控制单层展开。
2. **小范围一致性**：`ToolAvailability` 包含 `"disconnect"` 操作但无同名 MCP 工具；`TraceEntry.seq` 当前恒为 `0`；`OpenOcdClient::status()` 中 `pid` 恒为 `null`；`DapClient::try_recv_event()` 为占位实现。
3. **健壮性缺口**：
   - `DapClient::send_request()` 与 `shutdown()` 中的 `disconnect` 缺少内置超时控制（目前仅测试层包裹 `timeout`）。
   - `McpServer::read_line()` 缺少单行长度上限保护。
   - HTTP `message_handler` 在持有 `clients` 读锁期间执行长耗时工具调用，可能阻塞其他客户端广播；且未监听 `SIGINT` 触发优雅 `cleanup_session`。
   - MCP/HTTP 模式默认未开启 JSONL trace 落盘（仅 CLI `--log-dir` 支持）。

---

## 3. 测试方案与方法

### 3.1 测试金字塔与核心原则

TeleDAP 采用 **“单元测试为主、集成测试为补充、E2E 脚本做协议冒烟”** 的测试金字塔：

```text
               /\
              /  \         E2E 冒烟脚本 (2 个脚本: .ps1 / .sh, 7 阶段 22 断言)
             /────\        + CLI 终端实测 / MCP Inspector 手动测试
            /      \
           /  集成  \      跨进程集成测试 (29 个测试函数, 依赖 codelldb / 调试目标)
          /──────────\
         /            \
        /   单元测试    \   纯逻辑 / 协议契约 / 进程内 HTTP 测试 (192 个测试函数, 零外部依赖)
       /────────────────\
```

**四条核心测试原则**：

1. **默认零外部依赖（优雅自跳过）**：所有依赖 `codelldb` 或测试目标 ELF 的集成测试，先执行环境探针（`codelldb_available()` / `test_debuggee_path()`）；缺失时打印 `SKIP` 并返回，保证干净机器执行 `cargo test --workspace` 也能通过。
2. **永不悬挂（强制超时保护）**：所有涉及跨进程 I/O 或事件等待的异步测试均包裹在 `tokio::time::timeout()` 中（通常 5–15 秒），超时即明确失败。
3. **协议契约优先**：`serde` 字段名（`camelCase` / 缩写例外）、`DapRequest::COMMAND`、MCP 工具 Schema 与状态门控矩阵属于强契约，优先使用快速无 I/O 的单元测试锁死。
4. **测试即文档**：测试函数统一命名为 `test_<动作>_<条件>`，关键用例关联编号（如 `DC-01`、`CL-I06`、`IT-04`），便于与用例目录对照。

> **口径提示**：221 是静态统计的 Rust 测试函数数量，不等于每次运行都实际执行的用例数。无 `codelldb` 时 29 个集成测试中大部分会 `SKIP`；无 `test_debuggee` 时 `debug-bridge` 中依赖调试目标的用例也会 `SKIP`。

### 3.2 分层测试方法

**单元测试方法（192 个函数，零外部依赖）**：所有单元测试内联在对应源文件的 `#[cfg(test)] mod tests` 模块中，按技术特点分为 5 种方法：

1. **流式边界轰炸法（`dap-codec`）**：使用 `make_codec()`、`make_wire()`、`make_wire_value()` 构造精确字节流，集中覆盖半包头部、半包 Body、多帧粘包、完整帧+半帧、3 段渐进 TCP 分片、头部超过 4 KiB、单帧超过 4 MiB、非数字长度、非法 JSON、尾随垃圾字节等全部边界。
2. **状态与门控矩阵法（`debug-session/state.rs`, `gating.rs`）**：对 5 状态 × 5 状态穷举合法（9 条）与非法转移路径；对 5 个状态分别断言允许的操作集合，并加入兜底测试确保 `ALL_OPERATIONS` 中无遗漏、无重复。
3. **协议契约断言法（`dap-types`, `mcp-protocol`, `debug-bridge`）**：显式断言序列化 JSON 包含 `camelCase` 字段且**不包含** `snake_case`（如 `protocolVersion` vs `protocol_version`、`adapterID` vs `adapterId`）；验证所有工具名唯一、`inputSchema.type == "object"`、DTO 参数字段名与公开 Schema 完全一致。
4. **纯逻辑隔离测试（`mapping.rs`, `cache.rs`, `breakpoints.rs`, `dap-trace`, `openocd-client`）**：覆盖路径最长前缀匹配与 Windows 反斜杠、变量缓存四级优先级与失效、环形缓冲驱逐与 500 字符截断、JSONL 落盘、OpenOCD 未连接错误与日志目录校验。
5. **进程内无网络 HTTP 测试（`src/http_server.rs`）**：不绑定真实 TCP 端口，使用 `tower::ServiceExt::oneshot` 直接驱动 axum `Router`：发起 `GET /sse` 解析 `event: endpoint` 中的 `session_id`，再发 `POST /message?session_id=...` 触发 `initialize`，最后从 SSE 流中读取并断言响应。

**集成测试方法（29 个函数，跨进程）**：位于 `crates/dap-client/tests/`、`crates/debug-session/tests/`、`crates/debug-bridge/tests/`：

- **环境探针**：`codelldb_available()` 尝试 spawn `codelldb` 后立即 kill；`test_elf_path()` / `test_debuggee_path()` 按多候选路径查找调试目标。
- **统一超时骨架**：
  ```rust
  let result = tokio::time::timeout(Duration::from_secs(5), async {
      // 准备会话 → 执行操作 → 断言
      Ok::<_, DebugSessionError>(())
  }).await;
  ```
- **事件等待辅助**：`debug-bridge` 集成测试提供 `wait_for_initialized()` 与 `wait_for_stopped()`，循环调用 `session.client().recv_event()` + `session.handle_event()`，解决 MCP 无事件推送工具时的同步等待问题。

**端到端测试方法（E2E）**：

1. **MCP stdio 自动化冒烟脚本（`test_mcp_e2e.ps1` / `test_mcp_e2e.sh`）**：直接启动编译后的 `teledap` 进程，将 7 个阶段（P1–P7）的 JSON-RPC 请求逐行写入 `stdin`，读取 `stdout` 并执行 22 条协议与状态断言；后台并发消费 `stderr` 防止管道死锁；支持 `-SkipCodelldb` 跳过依赖适配器的 P5–P7。
2. **CLI 终端全链路验证**：通过 `teledap --cli --adapter-path ... --elf-path ... --source-path ... --breakpoints "9,13,4" --log-dir ./traces -v` 驱动完整调试周期，核验断点命中、栈帧回溯、变量读取、程序退出与 JSONL trace 文件。
3. **MCP Inspector 手动交互测试**：启动 `teledap --http --port 8080` 或通过 stdio 接入官方 MCP Inspector，交互式验证工具列表动态刷新、参数 Schema 表单与实时响应。

### 3.3 测试环境准备

- **Rust 工具链**：stable（edition 2021，建议 ≥ 1.80），附带 `rustfmt` 与 `clippy`。
- **DAP 适配器**（集成与完整 E2E 必需）：`codelldb` 可执行文件已加入 `PATH`；Windows 下还需可用的 `liblldb.dll`（可通过 `--liblldb-path` 或 MCP `initialize` 参数 `liblldbPath` 传入）。
- **C/C++ 编译器**（用于编译测试目标）：`clang` / `gcc` / `g++`。

测试目标程序（`test_debuggee/main.c`）：

```c
// test_debuggee/main.c
#include <stdio.h>

int add(int a, int b) {
    int result = a + b;      // Line 4: 检查参数 a=10, b=20
    return result;
}

int main() {
    printf("Hello from test debuggee!\n"); // Line 9: 首条可执行行
    int x = 10;
    int y = 20;
    int z = add(x, y);       // Line 13: 检查 x=10, y=20
    printf("x=%d, y=%d, z=%d\n", x, y, z);
    for (int i = 0; i < 3; i++) {
        printf("Loop iteration %d\n", i);
    }
    return 0;
}
```

编译命令（保留完整调试符号，关闭优化）：

```bash
# Windows (clang)
clang -g -O0 -o test_debuggee/test_debuggee.exe test_debuggee/main.c

# Linux / macOS
gcc -g -O0 -o test_debuggee/test_debuggee test_debuggee/main.c
```

### 3.4 测试执行手册

```bash
# 日常开发与提交前检查
cargo build --workspace
cargo test --workspace --lib
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings

# 全部单元 + 集成测试（无 codelldb 时自动 SKIP）
cargo test --workspace

# 指定单个 crate 并打印跳过/调试诊断信息
cargo test -p dap-codec
cargo test -p dap-client -- --nocapture
cargo test -p debug-session -- --nocapture
cargo test -p debug-bridge -- --nocapture
```

```powershell
# Windows: 完整 7 阶段 MCP E2E / 仅协议层（P1-P4）
powershell -ExecutionPolicy Bypass -File test_mcp_e2e.ps1
powershell -ExecutionPolicy Bypass -File test_mcp_e2e.ps1 -SkipCodelldb
```

```bash
# Linux / macOS: MCP E2E 与可选覆盖率报告
./test_mcp_e2e.sh
cargo tarpaulin --workspace --out Html --output-dir ./coverage
```

### 3.5 质量门禁与 CI 流水线

`.github/workflows/ci.yml` 在 `push`（`main`/`master`/`develop`）与 `pull_request`（`main`/`master`）时触发 3 个并行 Job（运行于 `ubuntu-latest`）：

| Job | 执行步骤 | 门禁标准 |
| --- | --- | --- |
| **`unit-tests`** | `cargo build --workspace` → `cargo test --workspace --lib` | 零编译错误，单元测试 100% 通过 |
| **`integration-tests`** | 从 GitHub API 拉取最新 `codelldb` linux-x64 VSIX → 解压至 `PATH` → `cargo test --workspace` | 零失败（codelldb 下载异常时告警并自跳过） |
| **`lint`** | `cargo fmt --all -- --check` → `cargo clippy --workspace --all-targets -- -D warnings` | 零格式差异，零 Clippy 警告 |

验收通过标准：单元测试 100% 通过；集成测试 100% 通过或合法跳过（单用例 ≤ 5s 超时保护）；E2E 7 阶段 22 条断言全绿；会话结束后无残留 `codelldb` / `openocd` 僵尸进程。

### 3.6 新增测试落点指南与覆盖盲区

**新增测试落点指南**：

| 改动类型 | 测试文件位置 | 参考用例 |
| --- | --- | --- |
| DAP 帧解析 / 头部规则 | `crates/dap-codec/src/lib.rs` (`mod tests`) | `test_progressive_split_feed_3_segments` |
| DAP 协议类型 / serde | `crates/dap-types/src/*.rs` (`mod tests`) | `test_initialize_result_camelcase` |
| 状态转移 / 门控规则 | `crates/debug-session/src/{state,gating}.rs` | `test_illegal_transitions`, `test_halted_operations` |
| 路径映射 / 缓存 | `crates/debug-session/src/{mapping,cache,breakpoints}.rs` | `test_resolve_longest_alias_wins`, `test_lookup_priority_frame_scope` |
| MCP 协议解析 | `crates/mcp-protocol/src/{types,transport}.rs` | `test_parse_incoming_null_id_is_notification` |
| 工具定义 / Handler DTO | `crates/debug-bridge/src/tools.rs`, `handlers/*.rs` | `test_tool_operation_mapping_covers_all_gated_tools` |
| 工具分派 / 跨进程链路 | `crates/debug-bridge/tests/mcp_integration_test.rs` | `test_integration_breakpoint_and_inspect` |
| JSON-RPC 路由 / HTTP / CLI | `src/{mcp_router,http_server,cli}.rs` | `test_http_sse_initialize_handshake`, `test_adapter_kind_gdb` |
| 协议级冒烟 | `test_mcp_e2e.ps1` / `test_mcp_e2e.sh` | 追加新 Phase 与断言 |

**当前覆盖盲区与改进优先级**：

| 优先级 | 盲区 / 局限 | 改进建议 |
| :---: | --- | --- |
| **高** | `DapClient::send_request` 无内置超时 | 增加可配置超时（如默认 30s），超时后清理 `pending_requests` 并补故障注入测试 |
| **高** | `openocd-client` 仅有 5 个单元测试，无集成测试 | 使用模拟脚本（输出 `\x1a`）覆盖 `start / send_command / output / shutdown` 全路径 |
| **高** | `test_debuggee` 未入库且路径硬编码 `.exe` | 将最小 C 源码与构建脚本纳入仓库，`test_debuggee_path()` 按平台自动适配扩展名 |
| **中** | GDB（`gdb -i dap`）与 Windows 平台无 CI 覆盖 | 在 CI 增加 `windows-latest`（跑 `--lib` + CLI）与 `gdb -i dap` 集成任务 |
| **中** | HTTP 多客户端并发与异常适配器场景不足 | 补充多 SSE 客户端并发调用防串线测试，以及假适配器崩溃/半包/延迟注入测试 |
| **低** | 缺少 codec fuzz、E2E 未进 CI、无覆盖率门禁 | 将 `test_mcp_e2e.sh`（协议阶段）接入 CI；引入 `proptest`/`cargo-fuzz` 与 `llvm-cov` 趋势监控 |

---

## 4. 测试用例清单与历史 Bug 回归

### 4.1 用例总览

| 模块 / Crate | 单元测试 | 集成测试 | 小计 | 依赖外部进程 |
| --- | ---: | ---: | ---: | :---: |
| `dap-types` | 40 | — | 40 | 否 |
| `dap-codec` | 18 | — | 18 | 否 |
| `dap-client` | 2 | 6 | 8 | 集成需 codelldb |
| `dap-trace` | 15 | — | 15 | 否 |
| `debug-session` | 59 | 8 | 67 | 集成需 codelldb / ELF |
| `mcp-protocol` | 18 | — | 18 | 否 |
| `debug-bridge` | 19 | 15 | 34 | 部分集成需 codelldb + debuggee |
| `openocd-client` | 5 | — | 5 | 否 |
| `teledap`（根 crate） | 16 | — | 16 | 否 |
| **Rust 测试合计** | **192** | **29** | **221** | — |
| **E2E 脚本** | — | — | **2 脚本（7 阶段 / 22 断言）** | P5–P7 需 codelldb |

### 4.2 单元测试用例清单（192 项）

**`dap-types`（40 项）**：

| 子模块 | 核心测试用例 | 验证点 |
| --- | --- | --- |
| `base.rs` | `Request` / `Response` / `Event` 序列化与 `ProtocolMessage` tag 反序列化；`new` / `with_arguments` / `success` / `error` 构造器；`seq()` / `is_request()` / `command()` | `type` 标记字段、`camelCase` 规范、类型分发准确 |
| `types.rs` | `Message`、`ModuleId`（Number / String 多态）、`Source`（可选字段跳过）、`StackFrame`（`presentationHint`）、`Variable`（`variablesReference` / `memoryReference`）、`Breakpoint` | 可选字段 `skip_serializing_if`、复杂结构双向 roundtrip |
| `enums.rs` | `StoppedReason`（`breakpoint` / `step` / 未知回退 `Other`）、`OutputCategory`、`StackFramePresentationHint` | 枚举字符串映射与未知变体兼容 |
| `requests.rs` | `DapRequest::COMMAND` 全部 42 个请求非空校验；`InitializeRequestArguments` 显式 `adapterID` / `clientID`；`LaunchRequestArguments` `with_program` 与 `#[serde(flatten)]` extra 透传；`NoArguments` 序列化为 `{}`；`SetBreakpointsArguments`；`EvaluateArguments` | 必填缩写字段大小写、扩展字段透传 |
| `events.rs` | `StoppedEventBody`、`OutputEventBody`、`ExitedEventBody`、`TerminatedEventBody`、`InitializedEventBody`、`ProgressStartEventBody` | 17 种事件体反序列化完整无误 |
| `capabilities.rs` | 全字段序列化、默认值序列化为 `{}`、`supportsConfigurationDoneRequest`、`exceptionBreakpointFilters` | 能力声明精确匹配 DAP 规范 |
| `reverse_requests.rs` | `runInTerminal` / `startDebugging` 反向请求结构序列化 | 协议完整性覆盖 |

**`dap-codec`（18 项，编号 `DC-01` ~ `DC-18`）**：

| 编号 | 测试场景 | 输入 / 条件 | 预期结果 |
| :---: | --- | --- | --- |
| DC-01 | 完整单帧解码 | `Content-Length: N\r\n\r\n<JSON>` | 解析为对应 `ProtocolMessage` |
| DC-02 | 部分头部（缺字段名） | `Content-Leng` | 返回 `Ok(None)` 等待更多数据 |
| DC-03 | 部分头部（无 `\r\n\r\n`） | `Content-Length: 18\r\n` | 返回 `Ok(None)` |
| DC-04 | 部分 Body（字节不足） | 声明 100 字节仅到 10 字节 | 返回 `Ok(None)` |
| DC-05 | 粘包（两完整帧） | 单缓冲区含 2 帧 | 连续 decode 各得 1 帧 |
| DC-06 | 粘包（完整帧 + 半帧） | 帧 1 完整 + 帧 2 残缺 | 先得帧 1，再得 `None`，补齐后得帧 2 |
| DC-07 | 超大帧拒绝 | `Content-Length > max_frame_size` (4 MiB) | 返回 `Err(InvalidData)` |
| DC-08 | 缺 `Content-Length` 头 | 无长度头直接传 JSON | 返回 `Err` |
| DC-09 | 头部超 4 KiB 无终止符 | 4,097 字节无 `\r\n\r\n` | 返回 `Err(InvalidData)` |
| DC-10 | 无效 JSON Body | `Content-Length: 5\r\n\r\n{bad}` | 返回 `Err`（JSON 错误） |
| DC-11 | `ProtocolMessage` 编码往返 | Request / Response 编码后解码 | 内容完全等价 |
| DC-12 | 空 body Event 往返 | `Event::new(1, "stopped")` | roundtrip 一致 |
| DC-13 | 原始 `serde_json::Value` 编码 | `Encoder<Value>` | 正确附加 `Content-Length` 头 |
| DC-14 | 3 段渐进分片输入 | Header 分片 + Body 分片分 3 次喂入 | 最终完整解码 |
| DC-15 | 长度多报与尾随字节 | 多余字节残留在缓冲区 | 正确切分且尾随字节保留 |
| DC-16 | 空 Body 边界 | `Content-Length: 0\r\n\r\n` | 按边界规则处理不 panic |
| DC-17 | 非数字长度值 | `Content-Length: abc\r\n\r\n{}` | 返回 `Err` |
| DC-18 | `encode_to_bytes` 辅助函数 | 编码任意协议消息 | 输出合法 `BytesMut` 帧 |

**`dap-client`（2 项）**：

- `CL-01`：`DapClient::new()` 初始 `is_running() == false`，未连接状态调用报错。
- `CL-02`：`DapClient::with_trace()` 关联追踪句柄与错误类型辅助方法（`request_failed`、`is_not_connected`）。

**`dap-trace`（15 项，编号 `TR-01` ~ `TR-15`）**：

- **序列化与枚举（TR-01~04）**：`TraceEntry` 完整与可选字段省略、`TraceSource` 7 变体与 `TraceDirection` 序列化。
- **记录方法（TR-05~08）**：`trace_request`、`trace_response`（含 `duration_us`）、`trace_event`、`trace_internal` 均入环形缓冲。
- **并发与容量（TR-09~14）**：`Clone` 共享 ring buffer 与 `session_id`、无 `log_dir` 下非阻塞连写 1,000 条、超过 500 字符的 `result` 自动截断、满容量驱逐最旧条目、`session_id` 全局唯一。
- **持久化（TR-15）**：配置 `log_dir` 时生成合法 JSONL 文件（每行独立 JSON 对象）。

**`debug-session`（59 项）**：

| 子模块 | 数量 | 核心用例覆盖 |
| --- | :---: | --- |
| `state.rs` | ~12 | 9 条合法转移、全部非法转移（如 `Disconnected→Initialized`、`Connected→Halted`、`Running→Initialized`）、任意状态→`Disconnected`、`Display`、`HaltState::clear` / `is_thread_stopped` |
| `gating.rs` | ~11 | 全部 21 操作均有门控、`unknown_op` 返回空列表、`describe_requirements` 错误提示、5 个状态各自可用操作精确断言且无重复 |
| `mapping.rs` | 13 | 绝对路径直接透传、精确 alias、子路径 alias、最长前缀优先、base dir 回退、无匹配返回 `None`、反向映射（精确/最长/base dir/无匹配）、`clear()`、Windows 反斜杠分隔符 |
| `cache.rs` | 11 | `insert` + 四级优先级 `lookup`（`frame+scope > frame > name > fuzzy`）、同名覆盖、`invalidate()`、`mark_stale()`、`search` 大小写不敏感模糊搜索、`keys/len/is_empty`、`is_expandable` |
| `variables.rs` | ~8 | `ExpandedVariable::is_expandable` / `child_count`、`ExpansionConfig` 默认值（`max_depth=3, max_total=500, max_array=50, max_string=256`）、`is_capped` / `reset`、`is_pointer_type`、`looks_like_pointer_value` |
| `breakpoints.rs` | 7 | 源断点按文件替换、函数断点管理、按断点 ID 增量更新、`clear()` |
| `context.rs` | ~4 | 空上下文链、添加线程/帧/作用域/变量后的 `total_frames` 与 `total_variables` 聚合统计 |

**`mcp-protocol`（18 项，编号 `MP-T01~T10`, `MP-P01~P08`）**：

- **`types.rs`（10 项）**：`Tool` / `InitializeResult` `camelCase` 校验；`CallToolResult::success` / `error` / `success_json`；`JsonSchema`（`with_required` / `with_optional`）与 `PropertySchema`（`string` / `integer` / `boolean` / `array_of` / `object_of`）；`InitializeParams` 反序列化。
- **`transport.rs`（8 项）**：数字 ID 请求、无 ID 通知、`id: null` 通知、无 `params` 请求；缺少 `method`、非对象输入、非法 JSON、字符串 ID 全部返回协议/JSON 错误。

**`debug-bridge`（19 项）**：

- **工具定义（`tools.rs`）**：工具总数（30）、名称唯一性、`name/title/description` 非空、`inputSchema.type == "object"`、门控工具与 9 个 utility 工具（4 本地 + 5 OpenOCD）映射一致性、未知工具返回 `None`。
- **调度过滤（`registry.rs`）**：`Disconnected` / `Running` / `Halted` 状态下 `list_tools_for_state` 精确过滤，utility 工具在所有状态下始终可见。
- **Handler 参数 DTO（`handlers/*.rs`）**：`StackTraceParams`（含 `startFrame`）、`EvaluateParams`、`VariablesParams`（`filter`）、`AssembleContextParams`（默认值与全参数）、`SearchVariablesParams` 等 camelCase 反序列化测试。

**`openocd-client`（5 项）**：

- 初始 `is_running() == false`、未启动时 `send_command` 返回未连接错误、`status()` 返回结构、未配置 `log_dir` 时 `read_output` / `read_errors` 报错。

**`teledap` 根 Crate（16 项）**：

- **`src/cli.rs`（9 项）**：`--adapter-path`、`--adapter-kind`（`codelldb` / `gdb`）、`--adapter-args`、deprecated `--codelldb-path` 兼容、`--http` / `--port`、`--cli`、`--breakpoints` 等参数解析测试。
- **`src/mcp_router.rs`（5 项）**：`test_initialize_sets_initialized`、`test_pre_initialize_tools_list_rejected`、`test_post_initialize_tools_list_returns_tools`、`test_unknown_method`（返回 `METHOD_NOT_FOUND`）、`test_json_rpc_message_serialization`（Response / Error / Notification）。
- **`src/http_server.rs`（2 项）**：`test_shared_session_register_and_broadcast`（多客户端注册与广播不串线）、`test_http_sse_initialize_handshake`（`ServiceExt::oneshot` 验证 `GET /sse` → endpoint `session_id` → `POST /message` 返回 `202` → SSE 收到 `initialize` 响应）。

### 4.3 集成测试用例清单（29 项）

**`dap-client` 集成测试（6 项，`crates/dap-client/tests/integration_test.rs`）**：

| 编号 | 测试函数 | 验证内容 |
| :---: | --- | --- |
| CL-I01 | `test_integration_environment_probe` | 探测 `codelldb` 可用性 |
| CL-I02 | `test_integration_initialize_handshake` | 启动 codelldb 并完成 `initialize`，断言 `Capabilities` 非空 |
| CL-I03 | `test_integration_process_cleanup` | `shutdown()` 后 `is_running() == false`、后续请求报 `NotConnected`、二次 `shutdown()` 幂等 |
| CL-I04 | `test_integration_full_lifecycle` | `start → initialize → 等 initialized 事件 → configurationDone → disconnect → shutdown` |
| CL-I05 | `test_integration_duplicate_start_rejection` | 重复调用 `start` 返回 `SpawnFailed` |
| CL-I06 | `test_integration_send_request_nb` | fire-and-forget 写入立即返回 `Ok(())` |

**`debug-session` 集成测试（8 项，`crates/debug-session/tests/integration_test.rs`）**：

| 编号 | 测试函数 | 验证内容 |
| :---: | --- | --- |
| DS-I01 | `test_integration_environment_probe` | 探测 `codelldb` 与测试 ELF 可用性 |
| DS-I02 | `test_full_state_machine_cycle` | `Disconnected → Connected → Initialized → Running → Disconnected` 全周期断言 |
| DS-I03 | `test_state_watcher_notifications` | 每次状态转换均触发 `watch` 通道通知 |
| DS-I04 | `test_operation_gating_rejects_invalid_state` | 非法状态下调用 `initialize` / `continue` / `launch` 均返回 `InvalidState` |
| DS-I05 | `test_tool_availability_consistency` | 所有注册操作至少在一个状态下合法 |
| DS-I06 | `test_context_chain_assembly` | launch ELF → 断点命中 → `threads → stackTrace → scopes → variables` 非空 |
| DS-I07 | `test_step_operations` | `Halted` 状态下依次验证 `step_over` / `step_in` / `step_out` |
| DS-I08 | `test_program_exit_handling` | 被调试程序自然退出后 `exited`/`terminated` 事件将状态复位至 `Disconnected` |

**`debug-bridge` 集成测试（15 项，`crates/debug-bridge/tests/mcp_integration_test.rs`）**：

- **纯协议与门控（8 项，无适配器也可跑）**：
  1. `test_list_tools_disconnected` — `Disconnected` 状态工具集合校验
  2. `test_dispatch_unknown_tool` — 分派未知工具返回 `BridgeError::UnknownTool`
  3. `test_state_gating_rejects_wrong_state` — 错误状态调用被拒
  4. `test_bridge_error_to_tool_result` — `BridgeError` 转换为 `isError: true`
  5. `test_tool_result_json_structure` — `CallToolResult` JSON 符合 MCP 规范
  6. `test_state_gating_all_halted_tools` — 全部 `Halted` 专属工具在非暂停状态均被拒
  7. `test_state_gating_pause` — `pause` 仅允许在 `Running` 状态调用
  8. `test_integration_utility_tools` — `get_state` / `register_path_alias` / `register_base_dir` / `search_variables` 可用性
- **真实适配器与调试目标链路（7 项，需 `codelldb` / `test_debuggee`）**：
  9. `test_integration_lifecycle_tool_dispatch` — `start → initialize → 工具列表变化 → shutdown`
  10. `test_integration_full_lifecycle_with_debuggee` — 完整启动、运行、检查与退出
  11. `test_integration_launch_config_done_dispatch` — `launch` + `configuration_done` 组合调度
  12. `test_integration_pause_dispatch` — 运行中执行 `pause` 触发停止
  13. `test_integration_step_operations` — MCP 驱动单步执行（over/in/out）
  14. `test_integration_function_breakpoint` — `set_function_breakpoints` 设置与命中
  15. `test_integration_breakpoint_and_inspect` — 源断点命中后调用 `get_threads` / `get_stack_trace` / `get_scopes` / `get_variables` / `evaluate`

### 4.4 端到端（E2E）测试用例清单

**MCP stdio 7 阶段 E2E（`test_mcp_e2e.ps1` / `test_mcp_e2e.sh`，22 条断言）**：

| 阶段 | 用例描述 | 发送请求 | 断言结果 | 依赖 codelldb |
| :---: | --- | --- | --- | :---: |
| **P1** | 未初始化拒绝 | `tools/list`（id=1） | 返回 JSON-RPC 错误 `code = -32603`，消息含 `not initialized` | 否 |
| **P2** | MCP 握手 | `initialize`（id=2） + `notifications/initialized` | 返回 `protocolVersion`、`capabilities.tools`、`serverInfo.name == "teleDAP"`；通知无响应 | 否 |
| **P3** | Disconnected 工具列表 | `tools/list`（id=3） | 含 `start` 与 utility 工具；不含 `initialize`/`launch`/`continue`/`pause`/`get_threads` | 否 |
| **P4** | 错误路径（3 项） | 调用 `nonexistent_tool`（id=4）、`continue`（id=5）、缺 `adapterPath` 的 `start`（id=6） | 均返回 `result.isError == true` 且文本提示清晰，不返回 JSON-RPC 协议错 | 否 |
| **P5** | Connected 状态 | `start`（id=7） → `tools/list`（id=8） | `start` 成功；工具列表新增 `initialize`/`shutdown`、移除 `start` | 是 |
| **P6** | Initialized 状态 | `initialize`（id=9） → `get_state`（id=10） → `tools/list`（id=11） | 返回 Capabilities；`state == "Initialized"`；工具列表含 `launch`/`attach`/`configuration_done`/`set_breakpoints` | 是 |
| **P7** | 优雅关闭与复位 | `shutdown`（id=12） → `get_state`（id=13） → `tools/list`（id=14） → `continue`（id=15） | `state == "Disconnected"`；`start` 回归、`initialize` 消失；`continue` 再次返回 `isError: true` | 是 |

**CLI 端到端调试验证用例**：

- **断点命中验证**：在 `test_debuggee/main.c` 第 9、13、4 行设置断点，3 处均 `verified = true` 并依次命中（`hit_bp_ids = [1], [2], [3]`）。
- **栈帧回溯验证**：Line 9/13 捕获 5 层栈帧（`main → ...`）；Line 4 捕获 6 层栈帧（`add → main → ...`）。
- **变量与作用域验证**：Line 9 Local 作用域 `x, y, z` 未初始化；Line 13 `x = 10, y = 20`，`z` 未赋值；Line 4 `a = 10, b = 20`，`result` 未初始化；同时确认 Local / Static / Global / Registers 4 个作用域均可获取。
- **自动继续与退出**：每次断点检查后自动 `continue`，程序打印 `printf` 输出并以 `exit code 0` 正常退出，状态经 `exited` 事件回到 `Disconnected`，`--log-dir` 生成有效 JSONL trace 文件。

### 4.5 历史关键 Bug 回归验证清单

以下 5 个历史实测中暴露的协议与状态机 Bug，均已转化为对应单元测试或代码防线：

| Bug 编号 | 历史根因 | 影响 | 修复落点与防线 |
| :---: | --- | --- | --- |
| **Bug 1** | 发送 `customLaunchSetupCommands` 对象数组，codelldb 静默忽略 | GDB 远程调试完全失效 | 改为 `processCreateCommands` 字符串数组（`src/cli.rs`, `handlers/lifecycle.rs`） |
| **Bug 2** | `adapter_id` 按 `camelCase` 序列化为 `adapterId`，不符合 DAP 必填 `adapterID` | 所有 `initialize` 握手报 `Malformed message` | `dap-types/src/requests.rs` 显式 `#[serde(rename = "adapterID")]` / `clientID` + 握手集成测试 |
| **Bug 3** | CLI 在发 `launch` 前等待 `initialized` 事件，与 codelldb 时序相反 | CLI 永久死锁 | `launch` 改为 `send_request_nb` 后再等待 `initialized` 事件 |
| **Bug 4** | `configurationDone` 进入 `Running` 后，`continued` 事件再次尝试 `Running → Running` | 触发非法自转移错误 | `debug-session/src/session.rs` 对 `continued` 增加幂等保护 |
| **Bug 5** | `ScopesArguments` 缺少 `#[serde(rename_all = "camelCase")]` 导致 `frame_id` 未转 `frameId` | 查询作用域报 `Malformed message` | 补齐 `ScopesArguments` / `ScopesResponse` / `VariablesResponse` 的 `camelCase` 属性与契约测试 |

---

## 相关文档

- [MCP协议开发指南](../../05-ai-and-data/ai-machine-learning/mcp-protocol-development.md) — TeleDAP 的 MCP 协议专题：协议子集矩阵、JSON-RPC 类型系统、stdio / HTTP+SSE 双传输实现、新增工具 5 步实战与高频开发陷阱。
- [Codelldb解析](codelldb.md) — 本篇的直接下游：一个真实 DAP 适配器的模块划分与启动流程、反向连接与 `Auth-Token`、Tokio 与原生线程的混合模型。
- [LLDB解析](lldb.md) — 适配器之下的调试引擎：栈展开、断点管理、DWARF 解析、表达式求值；`assemble_context` 拿到的每一帧、每个变量最终都由它算出。
- [JTAG调试基础](jtag-debugging-basics.md)、[Arm 外部调试](arm/arm-external-debugging.md)、[RISC-V 外部调试](risc-v/risc-v-external-debugging.md) — 再往下的物理链路与接入层：TAP 扫描、DP/AP 寻址、DTM/DMI。
- [嵌入式IDE可观测性](embedded-ide-observability.md) — 第 4.4 节讲 DAP 的部署形态与反向连接，第 6 章讲 AI 辅助调试；本篇可以看作「AI 客户端」方向的一个可运行落点。
- [VSCode插件机制与LSP/DAP](../vscode/vscode-extensions-and-protocols.md) — DAP 的另一个客户端（编辑器侧）；对照它如何驱动适配器，能看清 MCP 客户端与 IDE 客户端在「有状态会话」上的共性。
- [RPC协议](../../02-application-development/backend-architecture/rpc-protocol.md) — JSON-RPC 与 Protobuf/gRPC 的对照。
- [SSE](../../02-application-development/backend-architecture/sse.md) — HTTP/SSE 传输的单向推送模型；本篇 §1.4 的 `GET /sse` + `POST /message` 就是它在 MCP 里的具体用法。
