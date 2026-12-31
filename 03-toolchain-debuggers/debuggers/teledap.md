# TeleDAP Analysis

AI 客户端只会做一件事：发一次工具调用，等一个结果。调试器要求的却是另一套时序——先握手，再配置，运行中随时可能停住，停住之后才有栈帧和变量。两端之间隔着的不是一层 API，而是三种不匹配：传输格式、会话状态、抽象层次。TeleDAP 就是为这三种不匹配写的有状态适配器：它不实现调试器，也不实现 AI 客户端，只负责把 MCP 的工具调用翻译成对 CodeLLDB（DAP）或 `gdb -i dap` 的会话操作，并可选择托管 OpenOCD 进程。

> 本篇由项目工作区中的《设计、测试与代码结构》《MCP-DAP 协议桥接架构》《测试方案》《测试报告》《AI Agent 集成指南》《MCP Inspector 手动测试指南》以及《MCP 协议开发指南》（`05-mcp-protocol-development.md`）合并整理，删去重复的目录与阶段快照，保留设计理由、MCP 协议实现与工具开发指南、代码落点、测试方法与 Bug 复盘；《推广计划》与 DAP 规范快照不属于设计与测试内容，未收录。数字以 v0.1.0 工作区为准：30 个工具、221 个测试函数；README 里的 24 个工具、196 个测试是更早的阶段快照。

## 1. 三处不匹配，决定了四层结构

| 不匹配 | AI / MCP 一侧 | 调试器 / DAP 一侧 | TeleDAP 的应对 |
| --- | --- | --- | --- |
| **传输** | 行分隔 JSON，`\n` 结尾 | `Content-Length: N\r\n\r\n<JSON>` 帧 | 两套独立编解码器，互不混用 |
| **状态** | 工具调用本身无状态 | 会话有 5 个状态、由异步事件驱动 | 显式状态机 + 操作门控 + 事件循环 |
| **抽象** | 短路径、按名字找变量、一次拿上下文 | 绝对路径、整数句柄、逐层请求 | 路径映射、变量缓存、上下文快照 |

这三处不匹配分别落在传输、领域、翻译三个位置，所以代码按「协议层 → 领域层 → 桥接层 → 入口层」切分，而不是按「功能页面」切分。收益是每一层都能独立编译、独立测试：`cargo test -p dap-codec` 不需要编译 tokio 的进程管理，`cargo test -p debug-session --lib` 可以在没有适配器的情况下验证状态机；代价是跨 crate 的类型转换和样板代码。

它把调试语义完全留给 codelldb/GDB，自己只保证三件事：**协议不出错、状态不乱、AI 能拿到可读的上下文与可纠正的错误**。据此可以列出四条明确的非目标：

- 不是调试器——断点命中与单步语义由适配器决定；
- 不是通用 MCP 框架——只实现 tool server 所需的 `initialize`、`tools/list`、`tools/call`；
- 不是 OpenOCD 全功能客户端——只做进程管理、Tcl 命令与输出读取；
- 不是安全边界——HTTP 模式默认无认证、无 TLS。

## 2. 一条链路，三种入口

```
AI 客户端（Claude Desktop / Claude Code / 自建 Agent）
   │  MCP：行分隔 JSON（stdio）或 HTTP/SSE
   ▼
teledap（根 binary：模式选择、传输循环、路由、清理）
   ▼
debug-bridge（30 个工具、状态门控、分派、参数 DTO）
   ▼
debug-session（5 状态机、门控表、路径映射、变量缓存、断点缓存）
   ▼
dap-client（适配器子进程、oneshot RPC、mpsc 事件）
   ▼
dap-codec（帧）+ dap-types（类型）──► codelldb / gdb
（dap-trace 旁路记录请求、响应与事件）
旁路：openocd-client ── Tcl 行命令（`\x1a` 终结）──► openocd
```

| crate | 角色 | 不该做的事 |
| --- | --- | --- |
| `dap-types` | 103 个 DAP 规范类型的 serde 映射（42 请求、17 事件、36 数据类型） | 不读进程、不做 I/O |
| `dap-codec` | `Content-Length` 帧的 tokio 编解码器 | 不认识业务命令 |
| `dap-client` | 适配器子进程、类型化 RPC、事件流 | 不做状态门控 |
| `dap-trace` | 非阻塞会话审计（环形缓冲 + JSONL） | 不决定业务 |
| `debug-session` | 状态机、门控表、路径映射、变量/断点缓存、上下文模型 | 不认识 MCP / HTTP |
| `mcp-protocol` | JSON-RPC 2.0 类型与 stdio 传输 | 不调用调试器 |
| `debug-bridge` | 30 个工具定义、门控、分派、参数转换 | 不直接操作 `DapClient` |
| `openocd-client` | OpenOCD 进程与 Tcl 命令 | 不依赖 DAP 栈 |
| `teledap`（根） | 模式选择、传输循环、HTTP 路由、CLI 流程 | 不堆业务逻辑 |

同一个二进制有三种入口，选择顺序是：`--http` → `--cli` 或 stdin 是终端 → MCP stdio。

| 模式 | 触发条件 | 入口 | 对端协议 | 典型场景 |
| --- | --- | --- | --- | --- |
| **MCP stdio** | stdin 不是终端，且未指定 `--http` / `--cli` | `src/server.rs` | 行分隔 JSON-RPC | Claude Desktop、Claude Code 拉起 |
| **HTTP/SSE** | `--http [--port 8080]` | `src/http_server.rs` | `GET /sse` + `POST /message` | 浏览器、多 Agent、远程共享会话 |
| **CLI** | stdin 是终端，或 `--cli` | `src/cli.rs` | 无（直接驱动 `DebugSession`） | 人工验证、回归、演示 |

两条硬约定：**stdout 只用于 MCP 协议**，所有日志走 stderr，否则一个 `info!` 就会污染 JSON-RPC 流；**HTTP 模式默认绑定 `0.0.0.0` 且没有鉴权**，它的定位是本地或可信内网工具。

分层还带来六条依赖规则，它们共同保证「换一层不动另一层」：

1. `dap-types` 是叶子，零内部依赖，任何 crate 都可以依赖它，它不能反向依赖；
2. 协议层不认识业务：`dap-codec` 只知道 `ProtocolMessage`，`mcp-protocol` 只知道 JSON-RPC；
3. 领域层不认识 MCP：`debug-session` 只提供 `DebugSession` API，CLI 与 MCP 复用同一套会话逻辑；
4. 桥接层不直接依赖 `dap-client`，只通过 `debug-session` 操作调试器（`dap-client` 仅作为 `dev-dependencies` 供集成测试搭会话）；
5. `openocd-client` 与 DAP 栈正交，它不依赖 `dap-types`、也不认识 `DebugSession`；
6. 根 crate 只做组装：模式选择、传输循环、HTTP 路由、CLI 流程，业务逻辑不再往 `src/` 堆。

## 3. 十四个设计决策

这些决策大多不是抽象的最佳实践，而是被具体约束逼出来的：codelldb 的响应时序、DAP 的字段命名、AI 客户端的缓存行为、子进程管道的容量。

| # | 决策 | 理由 | 代价 / 边界 |
| --- | --- | --- | --- |
| D1 | 按「协议 / 领域 / 桥接 / 入口」四层切分 | 每层可独立编译、独立测试 | 跨 crate 的类型转换与样板 |
| D2 | 三套线协议各自实现，不抽通用帧层 | 三种边界语义完全不同，统一抽象会充满 `if protocol` | 三份边界测试 |
| D3 | `DapRequest` trait 绑定命令名、参数类型、响应类型 | 调用点不写魔法字符串，返回类型由编译器推导 | 每个命令一个 unit struct |
| D4 | 请求用 oneshot + `pending_requests` 映射，**先登记、后写入** | 适配器可能在写入完成后立刻回包 | 表项清理与超时缺口 |
| D5 | `launch` / `configurationDone` 对 codelldb 非阻塞、对 GDB 阻塞 | codelldb 把 launch 响应推迟到 configurationDone 之后，等待即死锁 | `launch` 返回成功不代表程序已启动 |
| D6 | 显式状态机 + 幂等事件处理 | DAP 事件与命令响应存在竞争 | 命令成功到事件到达之间有短暂窗口 |
| D7 | 三层状态门控（发现 / 入口 / 领域） | AI 可能缓存旧工具列表，或手工构造调用 | 新增操作要同步两处映射 |
| D8 | 区分 JSON-RPC 错误与工具执行错误 | 一次错误状态的调用不该毁掉整个会话 | 调用方要分辨两类错误 |
| D9 | 传输无关的 `McpRouter` | stdio 与 HTTP 复用同一套路由与会话 | stdio 没有广播；HTTP 无鉴权 |
| D10 | `PathMapper` 做词法映射，不做 `canonicalize` | 允许在构建完成前先设断点，也不引入文件系统 I/O | 符号链接、大小写敏感路径可能不准 |
| D11 | 变量句柄缓存按「名字 → `variablesReference`」组织，恢复执行即失效 | DAP 只给整数句柄，AI 只认名字 | 不是全量索引，覆盖取决于调用过什么 |
| D12 | `dap-trace` 与 `tracing` 分离 | 会话审计不能阻塞主流程 | 通道无背压；`seq` 尚未递增 |
| D13 | OpenOCD 用组合，不塞进 `DebugSession` | 纯 codelldb 会话零影响 | 没有 flash → reset → launch 的编排保证 |
| D14 | 所有子进程都有独立的 stderr 排空任务 | 管道写满会让整场会话卡死（用 Bug 换来的） | 额外任务与内存上限 |

三点值得展开。其一，**没有为 `DapClient` 抽象 trait**：`DebugSession` 直接持有具体类型，集成测试就启动真实适配器；代价是集成测试依赖 codelldb，收益是不必为 mock 而 mock。纯逻辑（状态转移、门控表、路径映射、缓存、断点缓存）被刻意下沉到无 I/O 模块，用普通单元测试覆盖。

其二，**状态机与门控是同一个问题的两面**。状态机回答「现在能去哪」，门控回答「现在能做什么」。两者都集中在一处，新增操作时如果只改了一边，测试会先失败——这是把「遗忘」转换成「编译/测试失败」的常规手法。

其三，**组合优于大对象**。OpenOCD 没有成为 `DebugSession` 的字段，而是由入口层以 `Arc<RwLock<Option<OpenOcdClient>>>` 独立持有，启动时为 `None`，只有 AI 调用 `openocd_start` 才创建；HTTP/SSE 也只是在 `McpRouter` 外面加一层传输，不侵入领域层。

## 4. 桥接机制

### 4.1 四种传输与各自的边界

| 传输 | 帧 | 结束判定 | 边界难点 |
| --- | --- | --- | --- |
| **DAP**（TeleDAP ↔ 适配器） | `Content-Length: N\r\n\r\n<JSON>` | 头部 + 声明长度 | 半包、粘包、超长帧、缺头 |
| **MCP stdio**（AI ↔ TeleDAP） | 一行一个 JSON | `\n` | 空行、超长行无上限 |
| **MCP HTTP/SSE**（AI ↔ TeleDAP） | SSE 事件 + POST | `event:` / `data:` 行 | 202 与真实响应分离、会话 id |
| **OpenOCD Tcl** | 一行命令 | `\x1a` 控制字符 | 终结符、部分输出、命令串行化 |

不抽「通用帧层」的原因很直接：DAP 要处理半包与头部上限，MCP 要跳过空行，Tcl 要靠控制字符判定结束——三种边界错误完全不同，强行统一只会得到一个到处判断协议的抽象。分开实现，各自测边界。

MCP 侧的解析规则同样是契约的一部分：只有数字 `id` 才是请求；`id: null` 或缺 `id` 视为通知；缺 `method` 或非对象属于非法请求；字符串 `id` 直接拒绝。协议子集只覆盖 tool server 需要的方法，没有 `ping`、`resources/*`、`prompts/*`。HTTP/SSE 握手则是：

```
Client                          http_server
  │ GET /sse                       │
  ├───────────────────────────────►│ 注册连接 → session_id(uuid)
  │◄── event: endpoint             │ data: /message?session_id=<uuid>
  │ POST /message {initialize}     │
  ├───────────────────────────────►│ 202 Accepted
  │◄── event: message              │ {id:1, result:{...}}
  │ POST /message {tools/call}     │
  ├───────────────────────────────►│ 202 Accepted
  │◄── event: message              │ {id:2, result:{content:[...]}}
  │        （状态变化时）            │
  │◄── notifications/tools/list_changed
```

`POST /message` 从不在 HTTP 响应体里返回结果，只返回 `202`，结果统一走 SSE；未知 `session_id` 返回 `404`；每个 SSE 连接有独立的 MCP `initialize` 状态，但共享同一个 `DebugSession`。这也解释了为什么 stdio 模式没有 `tools/list_changed` 广播——stdio 连接只有一个客户端，状态变化靠客户端重新 `tools/list` 感知；只有 HTTP 模式才需要广播（这也是 [SSE](../../02-application-development/backend-architecture/sse.md) 这类单向推送通道存在的意义）。

### 4.2 一次调用的旅程

```
stdin 一行 JSON
  → McpServer::next_message / parse_incoming
  → McpRouter::handle_message
  → ToolRegistry::dispatch
      → tools::tool_operation            工具名 → 门控操作
      → ToolAvailability::is_allowed     第一层门控
      → TraceEntry { source: McpTrigger } 审计
      → handlers::<category>::handle_*   参数 DTO 反序列化
          → DebugSession::<method>
              → gate()                   第二层门控
              → DapClient::send_request::<T>
                  → DapCodec 编码 → 子进程 stdin
                  ← 后台 reader 解码 → pending_requests[request_seq]
                  ← oneshot 返回 Response
          ← CallToolResult::success_json
  ← JSON-RPC result
HTTP：POST /message → 202 → 同一 router → 响应该连接的 mpsc → SSE `event: message`
```

以 `continue` 为例，代码落点是固定的六层：路由在 `src/mcp_router.rs`，分派在 `debug-bridge/src/registry.rs`，参数与 handler 在 `handlers/execution.rs`，领域方法在 `debug-session/src/session.rs`，DAP RPC 在 `dap-client/src/client.rs`，帧编解码在 `dap-codec/src/lib.rs`。任何一次「工具怎么变成 DAP 请求」的疑问，都可以沿这条路径逐层对照。

错误分支同样固定：

- 参数反序列化失败 → `BridgeError::InvalidParams` → `isError: true`；
- 状态不合法 → `BridgeError::Internal(describe_requirements)` → `isError: true`，文本包含所需状态；
- DAP 返回 `success: false` → `DapClientError::DapRequestFailed` → `isError: true`；
- JSON 本身不合法 → JSON-RPC `-32700`，服务器继续读下一行。

### 4.3 状态机、事件与三层门控

五个状态、九条合法转移：

| 从 | 到 | 触发 |
| --- | --- | --- |
| Disconnected | Connected | `start` |
| Connected | Initialized | `initialize` |
| Initialized | Running | `launch` / `attach` 之后收到 `configurationDone` |
| Running | Halted | `stopped` 事件（断点、异常、单步完成） |
| Halted | Running | `continue` / `step_over` / `step_in` / `step_out` |
| Running | Halted | `pause`（命令返回后仍要等 `stopped`） |
| 任意非 Disconnected | Disconnected | `shutdown`；Running / Halted 也可由 `terminated` / `exited` 触发 |

上表按触发来源合并，去掉重复来源后实际是 9 条合法转移。

合法转移集中在 `SessionState::can_transition_to`，唯一的转移入口是 `DebugSession::transition_to`；非法转移返回 `InvalidState`，错误信息带「当前状态 + 期望的前驱状态」。事件处理做了**幂等保护**，因为 DAP 的事件与命令响应存在竞争：`initialized` 可能在 `initialize` 响应之前或之后到达；`configurationDone` 已把状态置为 `Running` 后，`continued` 事件仍可能到达。两种情况都只跳过重复转移，不报错。

代价是存在「命令已成功、事件尚未到达」的临时窗口。例如 `pause` 返回后状态仍是 `Running`，直到 `stopped` 事件才变 `Halted`；所以 `pause` 的 handler 返回的是「命令已发送，等待 stopped」，而不是「已暂停」。AI 如果只看返回值就下结论，会读到旧状态——这正是门控表要同时暴露当前状态的原因。

门控有三层，纵深防御：

1. **发现层**：`tools/list` 只返回当前状态可用的工具；
2. **入口层**：`dispatch` 再查一次 `ToolAvailability::is_allowed`，不合法直接返回 `is_error` 结果；
3. **领域层**：每个 `DebugSession` 方法内部调用 `gate()`，即使绕过工具层直接调库也会被拒绝。

重复校验是有意的：AI 可能缓存了旧的工具列表，也可能手工构造 `tools/call`。错误消息写明「需要哪些状态」，模型可以据此纠正。代价是新增操作时必须同步 `gating.rs` 与 `tools.rs`，否则会出现「工具列出了但永远不可用」或「工具可用但没有门控」的不一致。

| 操作类 | Disconnected | Connected | Initialized | Running | Halted |
| --- | :---: | :---: | :---: | :---: | :---: |
| `start` | ✓ | — | — | — | — |
| `initialize` | — | ✓ | — | — | — |
| `launch` / `attach` / `configuration_done` | — | — | ✓ | — | — |
| `continue` / `step_*` | — | — | — | — | ✓ |
| `pause` | — | — | — | ✓ | — |
| `set_breakpoints` / `set_function_breakpoints` / `list_breakpoints` | — | — | ✓ | ✓ | ✓ |
| `get_threads` | — | — | — | ✓ | ✓ |
| 其余检查类（栈、作用域、变量、求值、上下文） | — | — | — | — | ✓ |
| `shutdown` | — | ✓ | ✓ | ✓ | ✓ |
| `get_state` / `register_*` / `search_variables` / `openocd_*` | ✓ | ✓ | ✓ | ✓ | ✓ |

停下时记录的信息（`HaltState`）只有三项，却足以回答「为什么停」：

```rust
pub struct HaltState {
    pub thread_ids: Vec<u64>,          // 停住的线程
    pub stop_reason: Option<String>,   // breakpoint | step | exception | pause
    pub hit_breakpoint_ids: Vec<u64>,  // 命中的断点
}
```

### 4.4 延迟的响应与空 body

`send_request` 的顺序是关键：先 `seq = fetch_add(1)`，创建 oneshot，**先把 sender 插入 `pending_requests[seq]`，再编码写入子进程 stdin**，最后等待 oneshot。第三步必须在第四步之前——适配器可能在写入完成后立刻回包，如果先写后登记，后台读取任务会找不到等待者，响应被丢弃。sender 被丢弃时（进程退出或通道关闭），`send_request` 清理表项并返回 `ProcessExited`。

但有两种回包是「不正常」的，桥接层必须知道适配器的方言：

```rust
match adapter_kind {
    AdapterKind::Codelldb => client.send_request_nb::<LaunchRequest>(args).await?,
    AdapterKind::Gdb      => client.send_request::<LaunchRequest>(args).await?,
}
```

codelldb 把 `launch` 的 response 压到收到 `configurationDone` 之后才返回，按普通请求等待会永久阻塞；所以对 codelldb 用 fire-and-forget，对 GDB 用阻塞等待。代价是 `launch` 返回 `Ok` 只表示「请求已写出」，真正的失败可能只体现在后续事件或日志里，AI 要结合 `get_state` 与 `stopped` 事件判断。

另一种是空 body：codelldb 对 `next`、`stepIn`、`stepOut`、`pause` 返回的是 `null`，不是 `{}`。派生的 `Deserialize` 会在 `null` 上失败，于是有了自定义的 `NoResponseBody`——接受任意 JSON 值。这类「规范没写、实现如此」的差异，是桥接层最容易踩空的地方。

还有一处尚未闭合：`send_request` 本身没有超时。测试用 `tokio::time::timeout` 把每个用例包住，生产代码没有；适配器不响应时，工具调用会一直等下去。这是当前最值得补的健壮性缺口（见 §9）。

### 4.5 错误的两种归宿

```
std::io::Error / serde_json::Error
        │
        ▼
DapClientError（SpawnFailed / ProcessExited / NotConnected /
                DapRequestFailed / DapProtocol / Timeout / Io / Json）
        │ #[from]
        ▼
DebugSessionError（DapClient / InvalidState / StaleContext /
                   ExpansionDepthExceeded / Timeout）
        │ #[from]
        ▼
BridgeError（UnknownTool / Session / InvalidParams / Json / Internal）
        │
        ├─► CallToolResult { isError: true }   工具执行的正常错误路径
        └─► JSON-RPC error                     仅参数缺失或结果无法序列化
```

| 场景 | 返回形式 | 原因 |
| --- | --- | --- |
| JSON 解析失败、缺 `method`、未知方法、未初始化 | JSON-RPC `error` | 协议/路由层失败，调用本身不成立 |
| 未知工具、参数反序列化失败、错误状态、DAP `success: false`、适配器退出 | `CallToolResult { isError: true }` | 工具执行失败，模型应看到错误文本并决定是否重试 |

这条分界的实际意义是：AI 不会因为一次「状态不对」的调用而丢失整个会话。错误文本里带着当前状态与所需状态，模型的下一次调用就能自我纠正——这比抛一个 `-32603` 让客户端重连要温和得多。

### 4.6 三十个工具

工具是 TeleDAP 对 AI 暴露的全部词汇；门控是这些词的语法。按类别看：

**生命周期（6）**

| 工具 | 允许状态 | DAP 命令 / 动作 |
| --- | --- | --- |
| `start` | Disconnected | 启动适配器进程（`adapterPath` / `adapterKind` / `adapterArgs`） |
| `initialize` | Connected | `initialize`（可带 `liblldbPath`） |
| `launch` | Initialized | `launch`（codelldb 非阻塞） |
| `attach` | Initialized | `attach` |
| `configuration_done` | Initialized | `configurationDone` |
| `shutdown` | Connected / Initialized / Running / Halted | `disconnect` + 杀进程 |

**执行与断点（8）**

| 工具 | 允许状态 | DAP 命令 / 动作 |
| --- | --- | --- |
| `continue` | Halted | `continue` |
| `step_over` | Halted | `next` |
| `step_in` | Halted | `stepIn` |
| `step_out` | Halted | `stepOut` |
| `pause` | Running | `pause` |
| `set_breakpoints` | Initialized / Running / Halted | `setBreakpoints` |
| `set_function_breakpoints` | Initialized / Running / Halted | `setFunctionBreakpoints` |
| `list_breakpoints` | Initialized / Running / Halted | 读本地断点缓存 |

**检查与上下文（8）**

| 工具 | 允许状态 | DAP 命令 / 动作 |
| --- | --- | --- |
| `get_threads` | Running / Halted | `threads` |
| `get_stack_trace` | Halted | `stackTrace` |
| `get_scopes` | Halted | `scopes` |
| `get_variables` | Halted | `variables`（可递归展开子变量） |
| `evaluate` | Halted | `evaluate` |
| `set_variable` | Halted | `setVariable` |
| `assemble_context` | Halted | 链式 `threads` → `stackTrace` → `scopes` → `variables` |
| `search_variables` | 任意 | 查本地变量句柄缓存（模糊匹配） |

**本地与 OpenOCD 辅助（8）**

| 工具 | 允许状态 | 动作 |
| --- | --- | --- |
| `get_state` | 任意 | 返回状态、停止详情、可用操作；`detail: "simple"` 省略 capabilities |
| `register_path_alias` | 任意 | 注册路径别名 |
| `register_base_dir` | 任意 | 注册基目录 |
| `openocd_start` | 任意 | 启动 OpenOCD 子进程（可配日志目录） |
| `openocd_stop` | 任意 | Tcl `shutdown` + kill |
| `openocd_status` | 任意 | 运行状态与运行时间 |
| `openocd_output` | 任意 | 读日志尾部若干行 |
| `openocd_send` | 任意 | 发送 Tcl 命令并等响应（可配超时） |

统计口径：21 个状态门控工具 + 9 个 utility（4 个本地：`get_state`、两个 `register_*`、`search_variables`；5 个 OpenOCD）= 30。`assemble_context` 是唯一链式调用多个 DAP 命令的工具，输出是「线程 → 栈帧 → 作用域 → 变量」的嵌套 JSON，是 TeleDAP 为 AI 设计的核心能力——把「逐层请求」压成「一次快照」。

### 4.7 抽象层：路径、句柄、上下文

**路径映射**解决「AI 写 `src/main.cpp`，调试器要 `/home/user/project/src/main.cpp`」。`PathMapper` 支持别名注册、基目录回退、最长前缀优先，以及 `resolve()`（AI → 系统）与 `reverse()`（系统 → AI）双向映射。实现是词法映射：不解析符号链接、不折叠 `..`、只统一分隔符；基目录回退时即使文件不存在也会返回候选路径，目的是允许在构建完成前先设断点。代价是极端路径可能映射不准。

**变量句柄缓存**解决「DAP 只给整数 `variablesReference`，AI 只认变量名」。缓存记录 `name / frame_id / scope_name / variables_reference / 类型 / 子变量数量 / 捕获时间`，查询按四级优先级：名字 + frame + scope 精确匹配 → 名字 + frame → 名字 → 模糊匹配。状态从 `Halted` 转到 `Running` 或 `Disconnected` 时整体失效，因为句柄只在停止期间有效。它不是全量索引：只有 `get_variables` 和 `assemble_context` 会填充它，只用 `evaluate` 的会话里，`search_variables` 查不到东西。

**上下文快照**是 `assemble_context` 的输出：线程、每帧、每作用域、每变量（可递归）一次组装。设计上还有一套完整的领域模型 `ContextChain` / `VariableExpander`（深度、总量、指针解引用、数组上限），但当前 MCP handler 是内联构造 JSON，并没有走这套模型——这是代码结构里最明显的一处「设计与实现分叉」，详见 §9。

### 4.8 事件、审计与并发

DAP 事件由后台任务消费，喂给状态机：

```
适配器 stdout → DapCodec 解码 → ProtocolMessage::Event
  → mpsc → 后台事件任务 → session.handle_event()
      ├─ initialized  → Initialized（幂等）
      ├─ stopped      → Halted，记录 HaltState
      ├─ continued    → Running（幂等）
      ├─ terminated / exited → Disconnected
      ├─ breakpoint   → 更新断点缓存
      └─ thread       → 移除已退出线程（不改状态）
  → 状态变化 → watch 广播 → 变量缓存失效 / HTTP list_changed
```

AI 感知状态的方式是轮询，而不是 MCP 推送：`tools/list` 本身就是状态信号（Halted 时才出现 `continue`、`get_variables`），`get_state` 给出显式状态。这样做的理由是减少「事件到达」与「工具调用」之间的时序竞态，也避免实现 MCP 通知的路由与序列化；代价是 stdio 客户端必须自己重新 `tools/list`。

审计与应用日志分开两条通道：

| 维度 | `tracing` | `dap-trace` |
| --- | --- | --- |
| 受众 | 开发者 / 运维 | 会话分析、回放、问题复盘 |
| 内容 | 服务健康、错误、性能 | 每条 DAP 请求/响应/事件、MCP 触发 |
| 输出 | stderr | 内存环形缓冲 + JSONL 文件 |
| 生命周期 | 进程级 | 会话级 |

`trace()` 同步写入 unbounded mpsc，后台任务负责环形缓冲（默认 10000 条）与 JSONL；结果字符串截断到 500 字符。代价是消费者慢时通道占内存，且 `TraceEntry.seq` 目前恒为 0（logger 没有递增），OpenOCD 也尚未接入 trace。

后台任务与共享状态决定了并发模型：

| 任务 | 输入 | 输出 | 结束条件 |
| --- | --- | --- | --- |
| stdio 主循环 | stdin 行 | stdout 行 | stdin EOF |
| DAP stdout reader | 适配器 stdout | oneshot / mpsc | stdout EOF 或解码错误 |
| DAP stderr drain | 适配器 stderr | `tracing::debug!` | stderr EOF |
| DAP 事件消费 | `recv_event()` | 状态机更新 | 事件通道关闭 |
| HTTP 接入 / 广播 | TCP 连接 / `watch` 通道 | SSE / `list_changed` | 服务器结束 |
| OpenOCD stdout / stderr | 子进程管道 | 共享缓冲 / 日志 | 管道 EOF |
| trace logger | mpsc 条目 | 环形缓冲 + JSONL | 所有 sender 释放 |

共享状态用到的原语：`child` / `stdin` 与 `event_rx` 用 `tokio::Mutex`，`pending_requests` 用共享 map，会话状态与缓存用 `RwLock`（读多写少），trace 环形缓冲用 `parking_lot::RwLock`（同步短临界区），OpenOCD 输出用 `Mutex<VecDeque>` + `Notify`。五条约定：不在持 stdin 锁时等响应；`recv_event()` 只能有一个消费者；`watch` 只广播状态枚举，不承载数据；子进程的 stdout/stderr 必须持续读；unbounded 通道用内存换非阻塞，没有背压。

## 5. 代码结构

### 5.1 目录与职责

```
teledap-main/
├── src/{main,server,mcp_router,http_server,cli}.rs
├── crates/
│   ├── dap-types/src/{base,enums,types,capabilities,events,requests,reverse_requests}.rs
│   ├── dap-codec/src/lib.rs
│   ├── dap-client/src/{lib,client,error}.rs + tests/integration_test.rs
│   ├── dap-trace/src/{lib,entry,handle,logger}.rs
│   ├── debug-session/
│   │   ├── src/{session,state,gating,context,variables,cache,mapping,breakpoints,error}.rs
│   │   └── tests/integration_test.rs
│   ├── mcp-protocol/src/{types,transport,error}.rs
│   ├── debug-bridge/
│   │   ├── src/{registry,tools,error}.rs
│   │   ├── src/handlers/{lifecycle,execution,breakpoint,inspect,openocd}.rs
│   │   └── tests/mcp_integration_test.rs
│   └── openocd-client/src/{client,error}.rs
├── test_mcp_e2e.ps1 / .sh
└── .github/workflows/ci.yml
```

`dap-types` 用 `#[serde(tag = "type")]` 对应 DAP 的 request / response / event 三种线格式；`requests.rs` 为 42 个常规请求各提供一个 unit struct 与 `DapRequest` 实现；`reverse_requests.rs` 放 `runInTerminal`、`startDebugging` 等反向请求（当前收到只记 warning）。`debug-session` 按职责拆成 9 个模块，其中只有 `session.rs` 有 I/O，其余（`state` / `gating` / `context` / `variables` / `cache` / `mapping` / `breakpoints`）都是纯逻辑，可以脱离适配器测试。

### 5.2 改 X 去哪

| 需求 | 首要修改点 | 连带修改 |
| --- | --- | --- |
| 新增 / 修改 MCP 工具 | `debug-bridge/src/tools.rs` | `gating.rs`、handler、`registry.rs`、测试、文档 |
| 调整状态门控 | `debug-session/src/gating.rs` | `tools.rs` 映射、`registry.rs` 列表测试、集成测试 |
| 新增 DAP 请求类型 | `dap-types/src/requests.rs` | `DapRequest` 实现、`DebugSession` 方法、handler |
| 支持新适配器 | `dap-client` 的 `AdapterKind` | `session.rs` 的 launch / config_done 分支、`lifecycle.rs`、CLI |
| 改 DAP 帧格式 / 上限 | `dap-codec/src/lib.rs` | `DapClient` 构造参数、codec 边界测试 |
| 新增 MCP 方法 | `src/mcp_router.rs` | `mcp-protocol/src/types.rs`（如需新类型）、测试 |
| 改 HTTP / SSE | `src/http_server.rs` | `SharedSession` 测试、Inspector 文档 |
| 改变量缓存策略 | `debug-session/src/cache.rs` | `session.rs` 的失效点、`inspect.rs`、测试 |
| 改路径映射 | `debug-session/src/mapping.rs` | `lifecycle.rs`、`breakpoint.rs`、测试 |
| 改 trace 字段 | `dap-trace/src/entry.rs` | `handle.rs` 便捷方法、logger、JSONL 消费方 |
| 加 OpenOCD 命令 | `openocd-client/src/client.rs` | `handlers/openocd.rs`、`tools.rs` |

### 5.3 扩展点

**新增一个门控工具**：`tools.rs` 加 `Tool` 与 `tool_operation` 映射 → `gating.rs` 加允许状态并登记到 `ALL_OPERATIONS` → handler 里定义 `#[derive(Deserialize)]` 的参数 DTO 并实现 `handle_*` → `registry.rs` 加 match 分支 → 如需新 DAP 命令则补 `dap-types` 与 `DapRequest` → 补 handler 单测、工具计数/唯一性测试、集成或 E2E。漏掉 `ALL_OPERATIONS` 会导致工具永远不出现在 `tools/list`，这是新增工具最常见的错误（完整代码步骤见 §6.4）。

**新增适配器**：`AdapterKind` 加枚举 → `start` 工具接收 `adapterPath` / `adapterArgs` → `launch` / `configuration_done` 增加行为分支（是否延迟响应）→ `initialize` 的默认 `adapterId` 加分支 → 集成测试按适配器名探测。GDB 就是这样接进来的：`target` 字段走 GDB，codelldb 仍用 `processCreateCommands`。

**新增传输（如 WebSocket）**：复用 `McpRouter`，每个连接一个实例；共享 `Arc<DebugSession>` 与 `Arc<RwLock<Option<OpenOcdClient>>>`；连接建立时发握手信息，关闭时从客户端表移除；复用 `cleanup_session` 并考虑状态变化广播；补握手、未知会话、并发连接三类测试。

### 5.4 编码约定

| 约定 | 说明 |
| --- | --- |
| **camelCase** | DAP/MCP 的 JSON 字段一律 camelCase；Rust 用 snake_case + `#[serde(rename_all = "camelCase")]` |
| **缩写例外** | `adapterID`、`clientID` 不能靠 camelCase 生成，必须显式 `#[serde(rename = "...")]` |
| **可选字段** | `#[serde(default, skip_serializing_if = "Option::is_none")]`，避免输出 `null` 噪声 |
| **标记枚举** | `ProtocolMessage` 用 `#[serde(tag = "type")]` |
| **错误** | 每个 crate 一个 `thiserror` 枚举，跨层用 `#[from]`，面向用户的文本要可读 |
| **模块导出** | `lib.rs` 只做模块声明与 `pub use`，实现放在具体文件 |
| **测试位置** | 纯逻辑 → 同文件 `#[cfg(test)] mod tests`；跨进程 → `tests/`；协议冒烟 → 根目录脚本 |
| **日志** | `tracing` 写 stderr；MCP 模式下 stdout 绝不能有日志 |
| **占位符** | `try_recv_event` 目前是返回 `None` 的桩，新代码不要依赖它 |

## 6. MCP 协议实现与开发指南

与 `dap-types` 的设计理念一致，TeleDAP 采用**手写最小子集（Hand-rolled Tool-Server Subset）**实现 MCP（Model Context Protocol），不引入重型第三方 MCP 框架，只保留工具服务器真正需要的协议元素。本节聚焦 MCP 侧的协议规范、类型系统、双传输实现、路由与新增工具/协议方法的实战步骤。

### 6.1 协议子集、方法矩阵与代码落点

| 协议元素 | 方向 | 规范 / 版本 | 说明 |
| --- | :---: | --- | --- |
| `initialize` | Client → Server | `2025-11-25` | 握手协商，返回 `capabilities.tools.listChanged = true` 与 `serverInfo`；支持扩展字段 `liblldbPath` |
| `notifications/initialized` | Client → Server | JSON-RPC Notification | 客户端握手完成通知，服务端不返回响应 |
| `tools/list` | Client → Server | MCP Tools | 按当前 `SessionState` 动态过滤，仅返回当前合法的工具列表 |
| `tools/call` | Client → Server | MCP Tools | 按工具名路由至 `debug-bridge`，返回 `CallToolResult` |
| `notifications/tools/list_changed` | Server → Client | MCP Notification | 会话状态变化时触发（当前在 HTTP/SSE 模式下向所有客户端广播） |

> **未实现的 MCP 能力**：当前未实现 `ping`、`resources/*`、`prompts/*`、`sampling/*` 与 `roots/*`。

MCP 相关代码横跨协议层、入口层与桥接层三个位置：

```text
crates/mcp-protocol/src/
├── types.rs          # JSON-RPC 2.0 枚举、错误码、Initialize/Tool/JsonSchema/CallToolResult 类型
├── transport.rs      # McpServer：基于 stdin/stdout 的行分隔 JSON-RPC 传输
└── error.rs          # McpError（Io / Json / Protocol / StdinClosed）

src/
├── mcp_router.rs     # McpRouter：传输无关的 JSON-RPC 路由与握手状态管理
├── server.rs         # MCP stdio 模式主循环、DAP 事件消费、cleanup_session
└── http_server.rs    # axum HTTP/SSE 服务、SharedSession、状态变化广播

crates/debug-bridge/src/
├── tools.rs          # 30 个 Tool 定义（Schema）+ tool_operation() 门控映射
├── registry.rs       # ToolRegistry：状态过滤、门控校验、Trace 埋点、Handler 分派
├── error.rs          # BridgeError 及 to_tool_result() 错误转换
└── handlers/         # 5 组工具处理器（lifecycle / execution / breakpoint / inspect / openocd）
```

### 6.2 消息模型与类型系统（`crates/mcp-protocol`）

**入站消息判别（`IncomingMessage`）**：`McpServer::parse_incoming()` 负责把单行 JSON 解析为 `IncomingMessage`，stdio 与 HTTP/SSE 共用同一解析器：

```rust
pub enum IncomingMessage {
    Request {
        id: u64,
        method: String,
        params: Option<serde_json::Value>,
    },
    Notification {
        method: String,
        params: Option<serde_json::Value>,
    },
}
```

解析与判别规则：

1. 必须是 JSON 对象且包含字符串类型的 `method` 字段，否则返回 `Invalid request`。
2. `id` 为正整数（`u64`）→ `IncomingMessage::Request`。
3. 无 `id` 字段，或 `id: null` → `IncomingMessage::Notification`（符合 JSON-RPC 2.0）。
4. 字符串类型的 `id`（如 `"abc"`）→ **拒绝**（`only numeric (u64) ids are supported`）。

**出站消息与标准错误码（`JsonRpcMessage`）**：`src/mcp_router.rs` 中的 `JsonRpcMessage` 统一封装三种出站消息：

- `Response { id, result }` → `{"jsonrpc":"2.0","id":1,"result":{...}}`
- `Error { id, code, message }` → `{"jsonrpc":"2.0","id":1|null,"error":{"code":...,"message":"..."}}`
- `Notification { method, params }` → `{"jsonrpc":"2.0","method":"...","params":{...}}`（不含 `id`）

标准 JSON-RPC 2.0 错误码常量定义于 `mcp-protocol/src/types.rs`：

- `PARSE_ERROR = -32700`
- `INVALID_REQUEST = -32600`
- `METHOD_NOT_FOUND = -32601`
- `INVALID_PARAMS = -32602`
- `INTERNAL_ERROR = -32603`

**握手扩展字段 `liblldbPath`**：`InitializeParams` 在标准 MCP 握手参数外支持可选的 `liblldbPath` 字段（`#[serde(default)]`）：

```json
{
  "protocolVersion": "2025-11-25",
  "capabilities": {},
  "clientInfo": { "name": "Claude Desktop", "version": "1.0" },
  "liblldbPath": "C:\\LLVM\\bin\\liblldb.dll"
}
```

服务端在 `handle_initialize()` 中将其写入 `DebugSession`，启动 `codelldb` 时自动把其父目录前置到子进程 `PATH`，解决 Windows 下找不到 `liblldb.dll` 的问题。

**Schema 构建器与工具结果封装**：

- **`JsonSchema` & `PropertySchema`**：提供链式构建 API，所有外层字段通过 `#[serde(rename_all = "camelCase")]` 序列化（例如 `inputSchema`）：

```rust
JsonSchema::new_object()
    .with_required("adapterPath", PropertySchema::string("Path to adapter binary"))
    .with_optional("adapterKind", PropertySchema::string("Adapter type").with_enum(&["codelldb", "gdb"]))
    .with_optional("adapterArgs", PropertySchema::array_of("Extra args", "string"))
```

- **`CallToolResult`**：
  - `CallToolResult::success(text)`：普通文本成功结果（`is_error = false`，序列化时省略 `isError`）。
  - `CallToolResult::success_json(&val)`：将结构体美化序列化为 JSON 字符串放入 `content[0].text`。
  - `CallToolResult::error(msg)`：工具执行失败结果（`isError: true`）。

### 6.3 双传输层与 `McpRouter` 路由实现

**stdio 传输（`src/server.rs` + `mcp-protocol/src/transport.rs`）**：

- **帧格式**：行分隔 JSON（每条消息单行以 `\n` 结尾），通过 `tokio::io::BufReader::read_line()` 读取，自动跳过空行。
- **容错机制**：单行 JSON 解析失败时返回 `PARSE_ERROR (-32700)`（`id: null`），然后 `continue` 继续处理后续消息，不中断服务进程。
- **stdout 独占铁律**：`McpServer` 独占 `stdout`，所有 `tracing` 日志必须在 `main.rs` 中定向至 `stderr`。
- **退出清理**：当客户端关闭 `stdin`（EOF）时，依次调用 `cleanup_session()`：先优雅关闭 OpenOCD，再关闭 DAP 会话并清理子进程。

**HTTP/SSE 传输（`src/http_server.rs`）**：遵循 MCP `2025-03-26` HTTP/SSE 传输约定，基于 `axum` 实现，支持多客户端共享同一调试会话：

| 端点 | 行为 |
| --- | --- |
| `GET /sse` | 注册新客户端并分配 UUID v4 `session_id`；首条事件推送 `event: endpoint` + `data: /message?session_id=<uuid>`；后续保持 `KeepAlive` 流式推送 `event: message` |
| `POST /message?session_id=<uuid>` | 校验 `session_id`（不存在返回 `404`）；解析请求并交由该连接的 `McpRouter` 处理；HTTP 响应**立即返回 `202 Accepted`**，实际 JSON-RPC 响应异步推入该连接的 SSE 流 |

多客户端共享与广播机制：

- `SharedSession` 持有全局唯一的 `Arc<DebugSession>` 与 `Arc<RwLock<Option<OpenOcdClient>>>`，以及客户端连接表 `HashMap<String, ClientConnection>`。
- 每个 `ClientConnection` 拥有独立的 `McpRouter`（各自完成 MCP `initialize`）和 `mpsc::UnboundedSender<String>`。
- `spawn_state_change_broadcaster` 监听 `session.state_watcher()`，一旦状态机状态变更，通过 `broadcast_all()` 向所有活跃 SSE 客户端推送 `notifications/tools/list_changed`，并自动剔除发送失败的断开连接。

**`McpRouter` 分发与握手守卫**：

```text
IncomingMessage
  ├── Notification ──► "notifications/initialized" (记录日志) / 其他 (debug 忽略) ──► 返回 None
  └── Request
        ├── !initialized && method != "initialize" ──► JSON-RPC Error (-32603 "Server not initialized")
        ├── "initialize"  ──► 设 initialized=true, 保存 liblldbPath ──► InitializeResult
        ├── "tools/list"  ──► ToolRegistry::list_tools_for_state(state) ──► ListToolsResult
        ├── "tools/call"  ──► ToolRegistry::dispatch(...) ──► CallToolResult
        └── 其他方法       ──► JSON-RPC Error (-32601 METHOD_NOT_FOUND)
```

错误语义衔接（详见 §4.5）：`ToolRegistry::dispatch()` 返回 `Result<CallToolResult, BridgeError>`；`McpRouter::handle_tool_call()` 在 `Err(e)` 分支调用 `e.to_tool_result()` 转为 `isError: true` 并包装为正常的 `JsonRpcMessage::Response`，使 AI 客户端能够读取错误说明并自主纠错。`ToolRegistry::dispatch()` 内部依次执行三步管线：

1. **状态门控**：查 `tools::tool_operation(name)` → 若为门控工具，校验 `ToolAvailability::is_allowed(op, state)`；失败返回包含所需状态说明的 `BridgeError::Internal`。
2. **审计埋点**：若启用 `TraceHandle`，写入一条 `TraceSource::McpTrigger`、`TraceDirection::Inbound` 记录。
3. **Handler 路由**：按工具名匹配到 `handlers::{lifecycle,execution,breakpoint,inspect,openocd}` 执行。

### 6.4 开发实战：新增 MCP 工具与扩展协议方法

#### 新增一个门控 MCP 工具（以 `read_memory` 为例，5 步流程）

假设需要新增一个仅在 `Halted` 状态下可用的 `read_memory` 工具：

**步骤 1：在 `crates/debug-bridge/src/tools.rs` 定义 Schema 与操作映射**

在 `all_tools()` 中追加 `Tool`（属性名必须使用 **camelCase**），并在 `tool_operation(name)` 中添加映射（无状态 utility 工具返回 `None`）：

```rust
Tool {
    name: "read_memory".into(),
    title: "Read Memory".into(),
    description: "Reads raw bytes from target memory at the given address.".into(),
    input_schema: JsonSchema::new_object()
        .with_required("memoryReference", PropertySchema::string("Hex memory address"))
        .with_required("count", PropertySchema::integer("Number of bytes to read"))
        .with_optional("offset", PropertySchema::integer("Optional byte offset")),
}

// tool_operation(name)
"read_memory" => Some("read_memory"),
```

**步骤 2：在 `crates/debug-session/src/gating.rs` 注册状态门控**

1. 将 `"read_memory"` 加入 `ALL_OPERATIONS` 常量数组（**漏加会导致 `tools/list` 永远过滤掉该工具**）。
2. 在 `ToolAvailability::allowed_states()` 中声明允许状态：

```rust
"read_memory" => &[SessionState::Halted],
```

**步骤 3：在 `crates/debug-bridge/src/handlers/inspect.rs` 实现 DTO 与 Handler**

定义 `#[serde(rename_all = "camelCase")]` 的参数结构体（字段名必须与步骤 1 的 Schema 严格一致）及处理函数：

```rust
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
struct ReadMemoryParams {
    memory_reference: String,
    count: u64,
    #[serde(default)]
    offset: Option<i64>,
}

pub async fn handle_read_memory(
    session: &DebugSession,
    params: serde_json::Value,
) -> Result<CallToolResult, BridgeError> {
    let args: ReadMemoryParams = serde_json::from_value(params).map_err(|e| {
        BridgeError::InvalidParams {
            tool: "read_memory".into(),
            message: e.to_string(),
        }
    })?;
    let data = session.read_memory(&args.memory_reference, args.count, args.offset).await?;
    Ok(CallToolResult::success_json(&data)?)
}
```

**步骤 4：在 `crates/debug-bridge/src/registry.rs` 接入路由**

在 `ToolRegistry::dispatch()` 的 `match name` 中添加分支：

```rust
"read_memory" => handlers::inspect::handle_read_memory(session, params).await,
```

**步骤 5：补齐测试**

1. **Handler 单测**：在 `handlers/inspect.rs` 末尾验证 `ReadMemoryParams` 的 camelCase 反序列化（必填/可选/缺失报错）。
2. **工具与门控单测**：更新 `tools.rs` 中的工具总数断言与 `gating.rs` 的状态矩阵测试。
3. **集成测试**：在 `crates/debug-bridge/tests/mcp_integration_test.rs` 中补充门控拒绝与真实调用验证。

#### 扩展新的非工具 MCP 协议方法

若需要新增非工具类的 MCP 方法（如 `ping`、`resources/list`、`prompts/list`）：

1. 在 `crates/mcp-protocol/src/types.rs` 定义对应的 `Params` / `Result` 结构体（使用 `#[serde(rename_all = "camelCase")]`），并在 `ServerCapabilities` 中声明对应能力。
2. 在 `src/mcp_router.rs` 的 `McpRouter::handle_message()` 的 `match method.as_str()` 中增加处理分支（注意是否允许在 `initialize` 之前调用，例如 `ping` 通常允许）。
3. 在 `src/mcp_router.rs` 的 `mod tests` 中补充路由单测，同步覆盖 stdio 与 HTTP/SSE 两条传输路径。

### 6.5 本地联调与高频开发陷阱

**stdio 模式管道快速测试**：

```bash
printf '%s\n%s\n%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"cli","version":"1.0"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  | cargo run --quiet --
```

**HTTP/SSE 模式 `curl` 三终端测试**：

```bash
# 终端 1：启动服务
cargo run -- --http --port 8080

# 终端 2：建立 SSE 连接并获取 session_id
curl -N http://localhost:8080/sse
# → event: endpoint
# → data: /message?session_id=<uuid>

# 终端 3：发送 initialize 请求（HTTP 返回 202，响应出现在终端 2）
curl -X POST "http://localhost:8080/message?session_id=<uuid>" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

**高频开发陷阱排查清单**：

| 陷阱 | 表现 | 正确做法 |
| --- | --- | --- |
| **向 stdout 打印调试输出** | AI 客户端 JSON 解析失败、连接立刻断开 | 绝不使用 `println!`，统一使用 `tracing::*!`（已绑定 `stderr`） |
| **Schema 与 DTO 命名不一致** | AI 按 `tools/list` 传参，Handler 反序列化报 `InvalidParams` | Schema 属性名与 Rust DTO `camelCase` 字段名保持 100% 一致 |
| **漏加 `ALL_OPERATIONS`** | 工具已写好，但 `tools/list` 永远不显示 | 新增门控工具时同步更新 `gating.rs` 的 `ALL_OPERATIONS` 与 `allowed_states` |
| **把业务失败返回为 JSON-RPC Error** | AI 客户端将工具失败误判为服务崩溃 | Handler 统一返回 `BridgeError`，由 `McpRouter` 转为 `isError: true` |
| **HTTP 长操作持锁** | 某客户端工具调用阻塞其他 SSE 客户端收消息 | 后续优化 `message_handler` 时，避免在持有 `shared.clients` 读锁期间 `await` 耗时工具 |
| **忘记处理 `McpServer::read_line` 上限** | 极端超大行可能占用过多内存 | 生产加固时可为 MCP 输入行增加长度上限校验 |

## 7. 测试设计

### 7.1 四条原则

项目的测试采用「单元为主、集成为辅、E2E 脚本做协议冒烟」的金字塔，并遵守四条原则：

1. **默认零外部依赖**：任何需要 codelldb 的测试先调用 `codelldb_available()` 探针；不可用就打印 `SKIP` 并返回，而不是失败。这样干净机器上的 `cargo test --workspace` 也能通过。
2. **永不悬挂**：所有可能阻塞的异步测试都包在 `tokio::time::timeout()` 里，超时即失败并给出明确信息。
3. **协议契约优先**：serde 字段名、`COMMAND` 常量、工具 schema、状态门控矩阵都是「契约」，优先用无 I/O 的测试锁住。
4. **测试即文档**：测试名用 `test_<行为>_<条件>`；关键用例带编号（如 `DC-17`、`CL-I06`、`IT-04`），便于和测试方案对照。

> **口径要说明**：221 是测试函数数量，不是每次都实际执行的用例数。没有 codelldb 时，29 个集成测试里的大部分会 SKIP；没有 `test_debuggee` 时，`debug-bridge` 里 6 个依赖调试目标的用例还会再 SKIP；CI 的 Ubuntu 作业因为路径硬编码 `.exe`，这些用例实际上不会执行。

### 7.2 测试分布

| 层 | 数量 | 位置 | 依赖 |
| --- | ---: | --- | --- |
| 协议 / 领域单元测试 | 176 | 各 crate 的 `src/**` 内联 `mod tests` | 无 |
| 根 crate 单元测试 | 16 | `cli.rs`（9）、`mcp_router.rs`（5）、`http_server.rs`（2） | 无（HTTP 用 `ServiceExt::oneshot`） |
| 集成测试 | 29 | `crates/*/tests/*.rs` | codelldb；部分需 ELF / debuggee |
| E2E 脚本 | 2 | `test_mcp_e2e.ps1` / `.sh` | 编译后的二进制；P5–P7 需 codelldb |
| **合计** | **221** 个测试函数（E2E 另计 2 个脚本） | | |

| crate | 单元 | 集成 | 重点 |
| --- | ---: | ---: | --- |
| `dap-types` | 40 | — | serde、camelCase、枚举、反向请求 |
| `dap-codec` | 18 | — | 帧边界、半包/粘包、超长、坏 JSON |
| `dap-client` | 2 | 6 | 进程生命周期、握手、清理、非阻塞发送 |
| `dap-trace` | 15 | — | 入队、环形淘汰、JSONL、截断 |
| `debug-session` | 59 | 8 | 状态转移、门控、映射、缓存、断点、上下文 |
| `mcp-protocol` | 18 | — | 消息解析、schema、错误结果 |
| `debug-bridge` | 19 | 15 | 工具定义、调度、门控、参数、完整链路 |
| `openocd-client` | 5 | — | 未连接错误、状态、日志目录校验 |
| `teledap`（根） | 16 | — | CLI 参数、JSON-RPC 路由、HTTP/SSE 握手 |

### 7.3 单元测试怎么设计

**（1）把边界条件堆在编解码器上。** `dap-codec` 的 18 个测试几乎覆盖了流式解析会遇到的坏事：

| 场景 | 测试 |
| --- | --- |
| 单帧 request / response / event | `test_decode_single_request` 等 |
| 头部不完整 | `test_partial_header_returns_none` |
| body 不完整 | `test_partial_body_returns_none` |
| 一次读到多帧 | `test_multiple_frames_in_one_buffer` |
| 超过 max frame | `test_oversized_frame_rejected` |
| 缺 `Content-Length` | `test_missing_content_length_header` |
| 头部超 4 KiB 无终止符 | `test_header_exceeds_4kib_rejected` |
| 非数字长度 | `test_non_numeric_content_length` |
| 编码 + roundtrip | `test_encode_*` / `test_decode_roundtrip` |
| 非法 JSON | `test_invalid_json_body` |
| 3 段渐进输入 | `test_progressive_split_feed_3_segments` |
| 长度多报 + 尾随垃圾 | `test_content_length_overdeclared_trailing_garbage` |

**（2）用矩阵测试状态与门控。** `state.rs` 同时断言「9 条合法转移」与「所有非法组合」；`gating.rs` 对 5 个状态分别断言可用操作集合，并有一条「所有操作都必须有门控」的兜底测试。新增状态或操作时，这些测试会先失败，迫使矩阵同步更新。

**（3）用契约测试锁住 serde。** `dap-types` 与 `mcp-protocol` 大量检查「JSON 里必须出现 camelCase，不能出现 snake_case」。例如 `test_initialize_result_camelcase` 明确断言 `protocolVersion` 存在、`protocol_version` 不存在。这类测试比集成测试快，也更容易定位。

**（4）纯逻辑模块各自成组。** `mapping.rs` 13 个测试覆盖绝对路径、别名精确/子路径/最长前缀、基目录回退、反向映射、Windows 分隔符；`cache.rs` 11 个测试覆盖四级查找、替换、失效、模糊搜索；`breakpoints.rs` 7 个测试覆盖按文件替换、按 id 更新、清空。

**（5）入口层用「无网络」的方式测 HTTP。** `http_server.rs` 不启动真实端口，而是用 `tower::ServiceExt::oneshot` 直接调用 axum Router：先 `GET /sse` 读出 endpoint 事件，再 `POST /message` 发 `initialize`，最后从 SSE 流读回响应。协议顺序验证了，端口与并发都不需要。

异步集成测试统一长这样：

```rust
let result = timeout(Duration::from_secs(5), async {
    // 准备会话 / 执行操作 / 断言
    Ok::<_, DebugSessionError>(())
}).await;

match result {
    Ok(Ok(())) => {}
    Ok(Err(e)) => panic!("test failed: {e}"),
    Err(_) => panic!("test timed out"),
}
```

### 7.4 集成测试怎么设计

环境探针 `codelldb_available()` 在三个 crate 里各复制了一份：尝试 spawn `codelldb`，成功即 kill 并返回 `true`。含义是适配器必须在 `PATH` 上，不能通过参数指定。调试目标由 `test_elf_path()` / `test_debuggee_path()` 按候选路径查找，找不到就 `SKIP`。

`debug-bridge` 的集成测试还有两个关键辅助：`wait_for_initialized()` 与 `wait_for_stopped()`，循环 `recv_event()` + `handle_event()` 直到目标事件或超时。它们绕过了 MCP 层，因为「接收 DAP 事件」没有对应的 MCP 工具——这是集成测试里唯一直接触碰 `session.client()` 的地方。

三组集成用例：

- `dap-client`（6）：环境探针、真实握手、清理与二次 shutdown 幂等、完整生命周期、重复 start 拒绝、`send_request_nb` 不阻塞；
- `debug-session`（8）：探针、完整状态机循环、`watch` 通知、非法状态拒绝、可用性一致性、上下文链组装、三种步进、程序退出处理；
- `debug-bridge`（15）：5 个纯协议（Disconnected 工具列表、未知工具、错误状态、错误转换、结果结构）、3 个门控/utility，以及 7 个需要真实适配器的完整链路（生命周期、launch/config_done、pause、步进、函数断点、断点+检查链条）。

### 7.5 E2E 与协议冒烟

`test_mcp_e2e.ps1` / `.sh` 不依赖测试框架，直接启动编译后的 `teledap`，按行写入 JSON-RPC 并断言响应。7 个阶段：

| 阶段 | 验证内容 | 需要 codelldb |
| --- | --- | :---: |
| P1 | 未 `initialize` 时 `tools/list` 被拒绝（`-32603`） | 否 |
| P2 | `initialize` 握手 + `notifications/initialized` | 否 |
| P3 | Disconnected 状态只列出 `start` + utility 工具 | 否 |
| P4 | 未知工具 / 错误状态 / 非法参数 | 否 |
| P5 | `start` 启动适配器，工具列表变化 | 是 |
| P6 | DAP `initialize`、`get_state`、Initialized 工具列表 | 是 |
| P7 | `shutdown` 回到 Disconnected | 是 |

脚本支持 `-SkipCodelldb`（PowerShell），环境无 codelldb 时自动跳过 P5–P7，末尾打印 PASS/FAIL/SKIP 统计；当前共 22 条断言。注意：CI 只跑 `cargo test`，没有调用这两个脚本。HTTP/SSE 没有独立 E2E 脚本，但 `http_server.rs` 的进程内握手测试已经覆盖了「SSE endpoint → POST initialize → SSE 响应」。

### 7.6 执行与质量门禁

| 目的 | 命令 |
| --- | --- |
| 只跑快速单元测试（日常） | `cargo test --workspace --lib` |
| 跑全部测试（集成测试自动跳过缺失依赖） | `cargo test --workspace` |
| 单 crate | `cargo test -p dap-codec` / `-p debug-session` / `-p debug-bridge` |
| 看集成测试的 SKIP 原因 | `cargo test -p dap-client -- --nocapture` |
| 格式检查 | `cargo fmt --all -- --check` |
| 静态检查（CI 门禁） | `cargo clippy --workspace --all-targets -- -D warnings` |
| E2E（Windows / Bash） | `powershell -File test_mcp_e2e.ps1` / `./test_mcp_e2e.sh` |
| 只跑协议阶段 | `powershell -File test_mcp_e2e.ps1 -SkipCodelldb` |
| 覆盖率（可选） | `cargo tarpaulin --workspace --out Html` |

CI 有三个 job：`unit-tests`（build + `--lib`，必过，不依赖外部二进制）、`integration-tests`（下载最新 codelldb 放入 PATH 后跑全量，下载失败则告警并让测试自跳过）、`lint`（fmt + clippy，必过）。局限同样明确：只在 Ubuntu 上跑，Windows 的路径分隔符、`liblldb.dll`、`.exe` 逻辑没有 CI 覆盖；codelldb 取「latest」，版本会漂移；E2E 脚本不进 CI；没有覆盖率门禁，也没有测试数量断言（所以 196 → 221 的漂移不会被发现）。

### 7.7 新增测试放哪里

| 改动类型 | 测试位置 | 参考现有用例 |
| --- | --- | --- |
| DAP 帧边界 / 新头部规则 | `dap-codec/src/lib.rs` 的 `mod tests` | `test_progressive_split_feed_3_segments` |
| 新 DAP 类型 / serde 字段 | 对应模块的 `mod tests` | `test_initialize_result_camelcase` |
| 状态转移 / 门控 | `debug-session/src/state.rs`、`gating.rs` | `test_illegal_transitions`、`test_halted_operations` |
| 路径映射 | `debug-session/src/mapping.rs` | `test_resolve_longest_alias_wins` |
| 变量缓存 | `debug-session/src/cache.rs` | `test_lookup_priority_frame_scope` |
| 断点缓存 | `debug-session/src/breakpoints.rs` | `test_update_by_id` |
| Handler 参数反序列化 | handler 文件末尾 `#[cfg(test)]` | `test_evaluate_params` |
| 工具定义 / 映射 | `debug-bridge/src/tools.rs` | `test_tool_operation_mapping_covers_all_gated_tools` |
| 工具分派 / 完整链路 | `crates/debug-bridge/tests/mcp_integration_test.rs` | `test_integration_breakpoint_and_inspect` |
| MCP 消息解析 / 路由 | `mcp-protocol/src/transport.rs`、`src/mcp_router.rs` | `test_parse_incoming_null_id_is_notification` |
| HTTP / SSE / CLI 参数 | `src/http_server.rs`、`src/cli.rs` | `test_http_sse_initialize_handshake` |
| 协议级冒烟 | `test_mcp_e2e.ps1` / `.sh` | 新增一个 phase + 断言 |

### 7.8 覆盖盲区与优先级

| 优先级 | 盲区 | 建议 |
| :---: | --- | --- |
| 高 | `DapClient::send_request` 无超时 | 加可配置请求超时（默认如 30s），超时清理 pending 并返回 `Timeout`；补故障注入测试 |
| 高 | OpenOCD 只有 5 个单元测试，无集成 | 用脚本模拟 `openocd`（输出 `\x1a`），覆盖 start / command / logs / shutdown |
| 高 | `test_debuggee` 不在仓库且路径硬编码 `.exe` | 提交源码与构建说明，按平台扩展名查找；否则大量集成测试永远 SKIP |
| 中 | GDB 适配路径未在 CI 覆盖 | 增加 `gdb -i dap` 的集成 job，至少一个本地脚本 |
| 中 | Windows 逻辑无 CI | 增加 windows-latest job，跑 `--lib` + CLI 参数测试 |
| 中 | HTTP 多客户端并发 | 两个 SSE 客户端同时调用，验证响应不串线、广播可达 |
| 中 | 适配器崩溃 / 半包 / 不响应 | 用假适配器脚本注入 EOF、坏帧、延迟响应，验证 `ProcessExited` 与清理 |
| 低 | codec 无 fuzz / property test | 用 `proptest` 或 `cargo-fuzz` 验证任意分片输入不 panic |
| 低 | 无覆盖率门禁、E2E 未进 CI | CI 先设「覆盖率不下降」；在 unit job 后加 `test_mcp_e2e.sh -SkipCodelldb` |
| 低 | 文档数字漂移 | CI 检查 `tools.len()` 与 README/CLAUDE 的数字，或去掉硬编码数字 |

## 8. 五个 Bug 与它们教的事

五个 Bug 没有一个出在算法上：两个字段名、一个时序、一个重复事件、一个缺失的 serde 标注。它们都发生在「代码看起来正确、但协议契约不成立」的地方。

| 编号 | 现象 | 根因 | 现在的防线 |
| --- | --- | --- | --- |
| 1 | GDB 远程调试完全失效，`gdb-remote` 从未到达 LLDB | 发的是 `customLaunchSetupCommands`，codelldb 不识别；命令格式也应为 `Vec<String>` 而非对象数组 | 改用 `processCreateCommands`；CLI 与 MCP 两条路径各验证一次 |
| 2 | `initialize` 握手失败，返回 `Malformed message` | DAP 要求 `adapterID`，而 `rename_all = "camelCase"` 生成的是 `adapterId`；这是必填字段 | 缩写字段显式 `rename`；握手集成测试 |
| 3 | CLI 卡在等 `initialized`，之后再无响应 | `initialized` 事件是在 `launch` 处理期间才发出，先等事件再发 launch 形成死锁 | 先 fire-and-forget 发 launch，再等事件；`send_request_nb` |
| 4 | 每次 `continued` 事件都报状态错误 | `configurationDone` 已置 Running，事件又尝试 Running → Running | 事件处理加幂等判断，已是目标状态则跳过 |
| 5 | `scopes` 请求被拒，`Malformed message` | `ScopesArguments` / `ScopesResponse` / `VariablesResponse` 缺 `rename_all = "camelCase"`，`frame_id` 未变成 `frameId` | 补标注；serde 契约测试 |

表外还有三个同类教训：

- **不读 stderr 会死锁**：verbose 适配器写满 stderr 管道后阻塞，整个会话卡住；现在 codelldb 与 OpenOCD 的 stderr 都有独立排空任务。
- **`null` body 不是 `{}`**：codelldb 对 `next`、`stepIn`、`stepOut`、`pause` 返回 `null`，派生反序列化失败；改为接受任意 JSON 的 `NoResponseBody`。
- **schema 与 DTO 必须同源**：`tools.rs` 曾公布 snake_case 参数名，handler 却按 camelCase 反序列化，按公布 schema 调用必然报缺字段；统一 camelCase 后，集成测试按公开 schema 调用。

这些 Bug 的共同点是：**问题不在算法，而在协议边界与生命周期**。所以测试重点也应放在边界——字段名、空 body、延迟响应、重复事件、管道容量——而不是重复验证显而易见的 happy path。字段名类问题尤其阴险：`camelCase` 是「大部分情况正确」的规则，而 `adapterID`、`clientID` 恰好是例外；测试如果不显式断言缩写字段，规则看起来就是对的。

断点与检查的实机验证记录（CLI 模式，`test_debuggee/main.c`）：

| 断点 | 行号 | 栈帧数 | 停下时可见 |
| --- | ---: | ---: | --- |
| BP1 | 9（`main` 首条可执行行） | 5 | `x`=0、`y`=32759，`z` 为未初始化值 |
| BP2 | 13（`int z = add(x, y)`） | 5 | `x=10`、`y=20`，`z` 未赋值 |
| BP3 | 4（`add` 内 `int result = a + b`） | 6 | `a=10`、`b=20`，`result` 未赋值；调用链 `add → main → invoke_main → …` |

三次断点都返回 `verified=true` 且 `hit_breakpoint_ids` 对应正确；作用域可拿到 Local / Static / Global / Registers 四个（CLI 只展开 Local，其余显示 summary）；每次检查后自动 `continue`，直到下一个断点或程序以 0 退出。这说明「状态机 → 断点 → 栈回溯 → 变量 → 继续」这条主链在真实适配器上是闭合的。

## 9. 接手前要知道的张力

这些不是「缺陷列表」，而是设计与实现尚未对齐的地方。它们不影响主流程，但决定了接手后的第一批工作。

**A. 领域模型尚未接线。** `ContextChain`、`ThreadContext`、`FrameContext`、`ScopeContext` 定义了完整的上下文树，但 `handle_assemble_context` 直接手工拼 `serde_json::json!`，没有使用这些类型；`VariableExpander` / `ExpansionConfig` 定义了深度、总量、指针解引用、数组元素上限等策略，但实际展开只在 handler 里做「一层子变量」，`maxDepth` 实际上只是「是否展开一层」的开关。结果是 `debug-session` 里存在两套并行表达（领域模型 vs handler JSON）；后续如果要实现真正的递归展开或回放，应先把 handler 迁到 `ContextChain`。

**B. 小范围一致性问题。** `ToolAvailability` 有 `disconnect` 操作且被允许，但没有名为 `disconnect` 的 MCP 工具，于是 `get_state` 的 `available_operations` 会列出它，`available_tools` 不会；`TraceEntry.seq` 在便捷方法里恒为 0（注释说由后台赋值，logger 没有实现递增）；`DapClient::try_recv_event()` 是返回 `None` 的桩；`set_breakpoints` 在领域层与 handler 各更新一次缓存（幂等但重复）；`OpenOcdClient::status()` 的 `pid` 恒为 `null`。

**C. 运行模式差异。** stdio 模式没有 `tools/list_changed` 广播，客户端必须主动重列；MCP/HTTP 模式没有 trace 文件（只有内存环形缓冲），只有 CLI 的 `--log-dir` 写 JSONL；HTTP 的 `message_handler` 在持有 `clients` 读锁期间执行整个工具调用，长操作会阻塞其他客户端的响应与广播；HTTP 无鉴权、无 TLS。

**D. 文档漂移（以代码为准）。**

| 文档说法 | 当前代码 |
| --- | --- |
| README：24 个工具（20 门控 + 4 utility） | 30 个工具（21 门控 + 9 utility，含 5 个 OpenOCD） |
| README / CLAUDE：196 个测试 | 221 个测试函数（静态统计） |
| README：OpenOCD 使用「Tcl RPC over TCP」 | 实际是子进程 stdin/stdout，`\x1a` 终结，不是 TCP 4444 |
| README CLI 示例：`--codelldb-path` | 已改为 `--adapter-path`，旧参数仅保留 deprecated 别名 |
| CLAUDE：`test_debuggee/main.c` 存在 | 当前快照没有该目录；`.gitignore` 的 `/test_*` 会忽略它 |
| CLAUDE：Phase 4（OpenOCD）未开始 | `openocd-client` 与 5 个工具已实现 |

**E. 健壮性缺口。** `send_request` 无内部超时；`shutdown` 里 best-effort 的 `disconnect` 也是阻塞等待，适配器卡死时清理可能卡住；`McpServer` 读行没有长度上限（DAP 侧有 4 MiB，MCP 侧没有）；没有信号处理，Ctrl-C 不会走 `cleanup_session`，依赖 `kill_on_drop`；`pending_requests` 在适配器永不回包时只增不减。

把这些放在一起看，能得到一个比较诚实的判断：**这个项目的设计边界是清晰的，未闭合的边界也是清晰的**。分层、状态机、错误分层、审计这些骨架已经稳定；剩下的是超时、清理、领域模型接线与文档同步——都属于「补完」而不是「重做」的工作。

## 10. 用它：接入、编排与排障

### 10.1 三种驱动方式

Claude Desktop 的 stdio 配置：

```json
{
  "mcpServers": {
    "teledap": {
      "command": "C:\\tools\\teledap\\teledap.exe",
      "args": []
    }
  }
}
```

客户端无法交互式询问路径，建议用包装脚本固定 `codelldb`、ELF 与项目根目录，再让配置指向脚本。HTTP/SSE 则直接：

```bash
curl -N http://localhost:8080/sse          # 拿到 /message?session_id=...
curl -X POST "http://localhost:8080/message?session_id=<uuid>" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}'
```

命令行模式（人工验证）用 `--cli` 强制进入，配合 `--adapter-path` / `--adapter-kind` / `--adapter-args`、`--elf-path`、`--source-path`、`--breakpoints`。

### 10.2 最小调试序列

| 步骤 | 工具 | 关键参数 | 说明 |
| ---: | --- | --- | --- |
| 1 | `register_base_dir` | `dir` | 先注册根目录，后续断点可用相对路径 |
| 2 | `start` | `adapterPath`（Windows 可加 `liblldbPath`） | 状态 → Connected |
| 3 | `initialize` | `{}` | 状态 → Initialized，返回 capabilities |
| 4 | `set_breakpoints` | `sourcePath`、`breakpoints: [{line}]` | launch 前 `verified: false` 属正常 |
| 5 | `launch` | `program`（远程再加 `gdbRemote`） | fire-and-forget，暂无响应体 |
| 6 | `configuration_done` | `{}` | 程序开始运行，命中断点后 → Halted |
| 7 | `get_state` | `{}` | 确认 Halted 与停止原因 |
| 8 | `get_threads` → `get_stack_trace` → `get_scopes` → `get_variables` | 逐层拿 id / handle | 经典的逐层检查 |
| 9 | `assemble_context` | `{}` | 一次拿完整上下文快照 |
| 10 | `continue` / `step_over` | `threadId` | 状态 → Running，再次命中回 Halted |
| 11 | `shutdown` | `{}` | 干净收尾，状态 → Disconnected |

三个容易踩的编排点：`launch` 返回成功不代表程序已启动，必须等 `configuration_done`；`pause` 只在 Running 可用，而 `get_threads` 在 Running 也可用（用于先找线程再暂停）；断点行必须指向有实际可执行语句的行，空行、`{`、纯声明行不会停。

### 10.3 状态与可用操作

| 状态 | 可执行操作 |
| --- | --- |
| Disconnected | `start`、`register_base_dir`、`register_path_alias`、`get_state`、`openocd_*` |
| Connected | `initialize`、`shutdown` |
| Initialized | `launch`、`attach`、`set_breakpoints`、`shutdown` |
| Running | `pause`、`get_threads` |
| Halted | `continue`、`step_*`、`get_stack_trace`、`get_scopes`、`get_variables`、`evaluate`、`assemble_context` |

上表只列主要操作；utility（`get_state`、`register_*`、`search_variables`、`openocd_*`）在任何状态都可用，断点类工具在 Initialized / Running / Halted 可用。

### 10.4 路径映射与嵌入式

路径映射两种用法：`register_base_dir("C:\\projects\\myapp")` 之后直接传 `src/main.cpp`；或者 `register_path_alias("drivers/uart.c", "C:\\projects\\myapp\\hal\\stm32\\uart.c")` 做更精细的映射。响应里的路径会被反向翻译回短路径，AI 不必记住绝对路径。

嵌入式场景（ARM/STM32）先用 `openocd_start` 拉起 OpenOCD（`openocdPath` + `configFiles`），再用 `start` + `launch`（`gdbRemote: "localhost:3333"`）让 codelldb 连到 GDB server，最后用 `openocd_send` 发 `reset halt`、`flash write_image ...` 等 Tcl 命令。注意 OpenOCD 与 DAP 的生命周期彼此独立，清理顺序由入口层保证：先 OpenOCD，后 DAP。

### 10.5 Inspector 与排障

官方 MCP Inspector 可以在浏览器里手动走完整流程（`npx @modelcontextprotocol/inspector <teledap.exe>`）。值得刻意试的三件事：**List Tools 随状态变化**（Disconnected 只有少数工具，start 之后明显变多）；**乱序调用**（Disconnected 直接 `launch` 返回 `is_error: true` 而不是 JSON-RPC 错误）；**路径映射与模糊搜索**（注册基目录后传相对路径；停下后 `search_variables` 按四级优先级命中）。底部 History 面板能看到每条原始 JSON-RPC 往返。

| 现象 | 可能原因 / 解决 |
| --- | --- |
| Connect 直接失败 | 二进制未编译或路径错误；先管道喂一条 `initialize` 验证 |
| `start` 返回错误 | `adapterPath` 不对，改用绝对路径；确认适配器可独立运行 |
| `launch` 后一直 Running 不停 | 断点行不可执行；或调试信息与源码不匹配（重新编译） |
| 工具列表里找不到某工具 | 当前状态不允许，先 `get_state` 确认 |
| 想看原始报文 | Inspector 的 History；或 CLI 的 `--log-dir` 生成 trace JSONL |

常见问题的答案也固定：Windows 上 `start` 报找不到 `liblldb.dll`，在 `initialize` 传 `liblldbPath`（或 CLI `--liblldb-path`）；`launch` 无响应，先调 `configuration_done`；多客户端共享会话时指定一个「主控」做生命周期操作，其余只观察；HTTP/SSE 不要暴露公网，需要远程时前置反向代理并加 mTLS 或 API key。

## 11. 术语

| 术语 | 含义 |
| --- | --- |
| **MCP** | Model Context Protocol，AI 客户端与工具服务器之间的 JSON-RPC 协议 |
| **DAP** | Debug Adapter Protocol，编辑器/调试器与调试适配器之间的协议 |
| **Adapter** | 调试适配器进程，本项目指 codelldb 或 `gdb -i dap` |
| **Session** | 一次调试会话，从 `start` 到 `shutdown` / `terminated` |
| **Halted** | 调试目标已停止（断点、单步、异常、pause），可以检查变量 |
| **Gating** | 根据会话状态限制工具是否可用 / 可调用 |
| **Context chain** | 线程 → 栈帧 → 作用域 → 变量的层级快照 |
| **Handle** | DAP 的 `variablesReference` 整数，用于继续展开子变量 |
| **Path alias** | AI 相对路径到系统绝对路径的映射前缀 |
| **Fire-and-forget** | 只发送请求、不等待响应（`send_request_nb`） |
| **Trace** | 会话级审计记录，区别于应用日志 `tracing` |

# 相关文档

这条链路在知识库里被拆成几篇：TeleDAP 在最靠 AI 的一端，向下经 codelldb 落到 LLDB，再往下是硬件调试链路。按这个顺序读，可以把本篇放回它所在的位置：

- [Codelldb解析](codelldb.md) — 本篇的直接下游：一个真实 DAP 适配器的模块划分与启动流程、反向连接与 `Auth-Token`、Tokio 与原生线程的混合模型；§4.1 的帧格式与 §4.4 的延迟响应在它那一侧如何实现。
- [LLDB解析](lldb.md) — 适配器之下的调试引擎：栈展开、断点管理、DWARF 解析、表达式求值；`assemble_context` 拿到的每一帧、每个变量最终都由它算出。
- [JTAG调试基础](jtag-debugging-basics.md)、[Arm 外部调试](arm/arm-external-debugging.md)、[RISC-V 外部调试](risc-v/risc-v-external-debugging.md) — 再往下的物理链路与接入层：TAP 扫描、DP/AP 寻址、DTM/DMI。本篇的 DAP 帧与状态机不关心它们，但 `gdbRemote` 最终会落到这一层。
- [嵌入式IDE可观测性](embedded-ide-observability.md) — 第 4.4 节讲 DAP 的部署形态与反向连接，第 6 章讲 AI 辅助调试；本篇可以看作那条「AI 客户端」方向的一个可运行落点。
- [VSCode插件机制与LSP/DAP](../vscode/vscode-extensions-and-protocols.md) — DAP 的另一个客户端（编辑器侧）；对照它如何驱动适配器，能看清 MCP 客户端与 IDE 客户端在「有状态会话」上的共性。
- [RPC协议](../../02-application-development/backend-architecture/rpc-protocol.md) — JSON-RPC 与 Protobuf/gRPC 的对照；MCP 是 JSON-RPC 2.0，DAP 是 JSON-RPC 风格的请求/响应/事件协议，两者都靠序号关联请求与响应，只是帧与生命周期不同。
- [SSE](../../02-application-development/backend-architecture/sse.md) — HTTP/SSE 传输的单向推送模型；本篇 §4.1 的 `GET /sse` + `POST /message` 就是它在 MCP 里的具体用法。

如果只读两节：先看 §4.3（状态机与门控）和 §7（测试设计）。前者解释「为什么一个无状态协议能驱动有状态调试器」，后者解释「为什么这个项目的测试重点在字段名、空 body 与管道，而不是算法」；如果要参与 MCP 协议层或工具开发，直接看 §6（MCP 协议实现与开发指南）。
