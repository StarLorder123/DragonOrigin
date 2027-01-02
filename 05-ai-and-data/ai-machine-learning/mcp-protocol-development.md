# MCP Protocol Development

> 本文基于 TeleDAP 的 Rust 实现整理，面向参与 MCP（Model Context Protocol）协议层、传输层及工具开发（Tool Development）的研发人员，系统梳理手写最小子集架构、JSON-RPC 2.0 消息规范、双传输机制（stdio / HTTP+SSE）、路由与错误语义、新增工具与扩展协议方法的实战步骤，以及本地联调与高频陷阱排查。

---

## 1. MCP 协议定位与实现范围

TeleDAP 采用**手写最小子集（Hand-rolled Tool-Server Subset）**的方式实现 MCP（Model Context Protocol），不引入重型第三方 MCP 框架，与 `dap-types` 的设计理念保持一致，仅保留工具服务器真正需要的协议能力。

### 1.1 支持的协议版本与方法矩阵

| 协议元素 | 方向 | 规范 / 版本 | 说明 |
| --- | :---: | --- | --- |
| `initialize` | Client → Server | `2025-11-25` | 握手协商，返回 `capabilities.tools.listChanged = true` 与 `serverInfo`；支持扩展字段 `liblldbPath` |
| `notifications/initialized` | Client → Server | JSON-RPC Notification | 客户端握手完成通知，服务端不返回响应 |
| `tools/list` | Client → Server | MCP Tools | 按当前 `SessionState` 动态过滤，仅返回当前合法的工具列表 |
| `tools/call` | Client → Server | MCP Tools | 按工具名路由至 `debug-bridge`，返回 `CallToolResult` |
| `notifications/tools/list_changed` | Server → Client | MCP Notification | 会话状态变化时触发（当前在 HTTP/SSE 模式下向所有客户端广播） |

> **未实现的 MCP 能力**：当前未实现 `ping`、`resources/*`、`prompts/*`、`sampling/*` 与 `roots/*`。

---

## 2. 代码分层与核心文件

MCP 相关代码横跨协议层、桥接层与入口层，各司其职：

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

---

## 3. 消息模型与类型系统（`crates/mcp-protocol`）

### 3.1 入站消息判别（`IncomingMessage`）

`McpServer::parse_incoming()` 负责把单行 JSON 解析为 `IncomingMessage`（stdio 与 HTTP/SSE 共用同一解析器）：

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

**解析与判别规则**：

1. 必须是 JSON 对象且包含字符串类型的 `method` 字段，否则返回 `Invalid request`。
2. `id` 为正整数（`u64`）→ `IncomingMessage::Request`。
3. 无 `id` 字段，或 `id: null` → `IncomingMessage::Notification`（符合 JSON-RPC 2.0）。
4. 字符串类型的 `id`（如 `"abc"`）→ **拒绝**（`only numeric (u64) ids are supported`）。

### 3.2 出站消息与标准错误码（`JsonRpcMessage`）

`src/mcp_router.rs` 中的 `JsonRpcMessage` 统一封装三种出站消息：

- `Response { id, result }` → `{"jsonrpc":"2.0","id":1,"result":{...}}`
- `Error { id, code, message }` → `{"jsonrpc":"2.0","id":1|null,"error":{"code":...,"message":"..."}}`
- `Notification { method, params }` → `{"jsonrpc":"2.0","method":"...","params":{...}}`（不含 `id`）

标准错误码常量（定义于 `mcp-protocol/src/types.rs`）：

- `PARSE_ERROR = -32700`
- `INVALID_REQUEST = -32600`
- `METHOD_NOT_FOUND = -32601`
- `INVALID_PARAMS = -32602`
- `INTERNAL_ERROR = -32603`

### 3.3 握手扩展字段：`liblldbPath`

`InitializeParams` 在标准 MCP 握手参数外支持可选的 `liblldbPath` 字段（`#[serde(default)]`）：

```json
{
  "protocolVersion": "2025-11-25",
  "capabilities": {},
  "clientInfo": { "name": "Claude Desktop", "version": "1.0" },
  "liblldbPath": "C:\\LLVM\\bin\\liblldb.dll"
}
```

服务端在 `handle_initialize()` 中将其写入 `DebugSession`，启动 `codelldb` 时自动把其父目录前置到子进程 `PATH`，解决 Windows 下找不到 `liblldb.dll` 的问题。

### 3.4 Schema 构建器与工具结果封装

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

---

## 4. 双传输层实现详解

### 4.1 stdio 传输（`src/server.rs` + `mcp-protocol/src/transport.rs`）

- **帧格式**：行分隔 JSON（每条消息单行以 `\n` 结尾），通过 `tokio::io::BufReader::read_line()` 读取，自动跳过空行。
- **容错机制**：单行 JSON 解析失败时返回 `PARSE_ERROR (-32700)`（`id: null`），然后 `continue` 继续处理后续消息，不中断服务进程。
- **stdout 独占铁律**：`McpServer` 独占 `stdout`，所有 `tracing` 日志必须在 `main.rs` 中定向至 `stderr`。
- **退出清理**：当客户端关闭 `stdin`（EOF）时，依次调用 `cleanup_session()`：先优雅关闭 OpenOCD，再关闭 DAP 会话并清理子进程。

### 4.2 HTTP/SSE 传输（`src/http_server.rs`）

遵循 MCP `2025-03-26` HTTP/SSE 传输约定，基于 `axum` 实现，支持多客户端共享同一调试会话：

| 端点 | 行为 |
| --- | --- |
| `GET /sse` | 注册新客户端并分配 UUID v4 `session_id`；首条事件推送 `event: endpoint` + `data: /message?session_id=<uuid>`；后续保持 `KeepAlive` 流式推送 `event: message` |
| `POST /message?session_id=<uuid>` | 校验 `session_id`（不存在返回 `404`）；解析请求并交由该连接的 `McpRouter` 处理；HTTP 响应**立即返回 `202 Accepted`**，实际 JSON-RPC 响应异步推入该连接的 SSE 流 |

**多客户端共享与广播机制**：

- `SharedSession` 持有全局唯一的 `Arc<DebugSession>` 与 `Arc<RwLock<Option<OpenOcdClient>>>`，以及客户端连接表 `HashMap<String, ClientConnection>`。
- 每个 `ClientConnection` 拥有独立的 `McpRouter`（各自完成 MCP `initialize`）和 `mpsc::UnboundedSender<String>`。
- `spawn_state_change_broadcaster` 监听 `session.state_watcher()`，一旦状态机状态变更，通过 `broadcast_all()` 向所有活跃 SSE 客户端推送 `notifications/tools/list_changed`，并自动剔除发送失败的断开连接。

---

## 5. 路由、状态门控与错误语义

### 5.1 `McpRouter` 分发与握手守卫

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

### 5.2 协议错误 vs 工具执行错误（核心规范）

MCP 规范严格区分两类错误，开发时**不可混用**：

| 错误类型 | 返回形式 | 触发场景 |
| --- | --- | --- |
| **JSON-RPC 协议错误** | `{"jsonrpc":"2.0","id":...,"error":{"code":...,"message":...}}` | JSON 语法错误、缺 `method`、未知方法、未 `initialize`、缺 `params` 或缺 `name` |
| **工具执行错误** | `{"jsonrpc":"2.0","id":...,"result":{"isError":true,"content":[{"type":"text","text":"..."}]}}` | 未知工具名、参数反序列化失败、当前会话状态不允许、DAP 返回 `success: false`、OpenOCD 未启动 |

实现上，`ToolRegistry::dispatch()` 返回 `Result<CallToolResult, BridgeError>`；`McpRouter::handle_tool_call()` 在 `Err(e)` 分支调用 `e.to_tool_result()` 转为 `isError: true` 并包装为正常的 `JsonRpcMessage::Response`，使 AI 客户端能够读取错误说明并自主纠错。

### 5.3 `ToolRegistry::dispatch()` 内部管线

1. **状态门控**：查 `tools::tool_operation(name)` → 若为门控工具，校验 `ToolAvailability::is_allowed(op, state)`；失败返回包含所需状态说明的 `BridgeError::Internal`。
2. **审计埋点**：若启用 `TraceHandle`，写入一条 `TraceSource::McpTrigger`、`TraceDirection::Inbound` 记录。
3. **Handler 路由**：按工具名匹配到 `handlers::{lifecycle,execution,breakpoint,inspect,openocd}` 执行。

---

## 6. 开发实战：新增一个 MCP 工具

以新增一个仅在 `Halted` 状态下可用的 `read_memory` 工具为例，标准开发流程共 **5 步**：

### 步骤 1：在 `crates/debug-bridge/src/tools.rs` 定义 Schema 与操作映射

1. 在 `all_tools()` 中追加 `Tool`（注意属性名必须使用 **camelCase**）：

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
```

2. 在 `tool_operation(name)` 中添加映射（若为无状态 utility 工具则返回 `None`）：

```rust
"read_memory" => Some("read_memory"),
```

### 步骤 2：在 `crates/debug-session/src/gating.rs` 注册状态门控

1. 将 `"read_memory"` 加入 `ALL_OPERATIONS` 常量数组（**漏加会导致 `tools/list` 永远过滤掉该工具**）。
2. 在 `ToolAvailability::allowed_states()` 中声明允许状态：

```rust
"read_memory" => &[SessionState::Halted],
```

### 步骤 3：在 `crates/debug-bridge/src/handlers/` 实现 DTO 与 Handler

在 `handlers/inspect.rs` 中定义 `#[serde(rename_all = "camelCase")]` 的参数结构体（字段名必须与步骤 1 的 Schema 严格一致）及处理函数：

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

### 步骤 4：在 `crates/debug-bridge/src/registry.rs` 接入路由

在 `ToolRegistry::dispatch()` 的 `match name` 中添加分支：

```rust
"read_memory" => handlers::inspect::handle_read_memory(session, params).await,
```

### 步骤 5：补齐测试

1. **Handler 单测**：在 `handlers/inspect.rs` 末尾验证 `ReadMemoryParams` 的 camelCase 反序列化（必填/可选/缺失报错）。
2. **工具与门控单测**：更新 `tools.rs` 中的工具总数断言与 `gating.rs` 的状态矩阵测试。
3. **集成测试**：在 `crates/debug-bridge/tests/mcp_integration_test.rs` 中补充门控拒绝与真实调用验证。

---

## 7. 扩展新的 MCP 协议方法

若需要新增非工具类的 MCP 方法（如 `ping`、`resources/list`、`prompts/list`）：

1. 在 `crates/mcp-protocol/src/types.rs` 定义对应的 `Params` / `Result` 结构体（使用 `#[serde(rename_all = "camelCase")]`），并在 `ServerCapabilities` 中声明对应能力。
2. 在 `src/mcp_router.rs` 的 `McpRouter::handle_message()` 的 `match method.as_str()` 中增加处理分支（注意是否允许在 `initialize` 之前调用，例如 `ping` 通常允许）。
3. 在 `src/mcp_router.rs` 的 `mod tests` 中补充路由单测，同步覆盖 stdio 与 HTTP/SSE 两条传输路径。

---

## 8. 本地调试与常见陷阱

### 8.1 快速联调命令

**stdio 模式管道测试**：

```bash
printf '%s\n%s\n%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"cli","version":"1.0"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  | cargo run --quiet --
```

**HTTP/SSE 模式 `curl` 测试**：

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

### 8.2 高频开发陷阱排查清单

| 陷阱 | 表现 | 正确做法 |
| --- | --- | --- |
| **向 stdout 打印调试输出** | AI 客户端 JSON 解析失败、连接立刻断开 | 绝不使用 `println!`，统一使用 `tracing::*!`（已绑定 `stderr`） |
| **Schema 与 DTO 命名不一致** | AI 按 `tools/list` 传参，Handler 反序列化报 `InvalidParams` | Schema 属性名与 Rust DTO `camelCase` 字段名保持 100% 一致 |
| **漏加 `ALL_OPERATIONS`** | 工具已写好，但 `tools/list` 永远不显示 | 新增门控工具时同步更新 `gating.rs` 的 `ALL_OPERATIONS` 与 `allowed_states` |
| **把业务失败返回为 JSON-RPC Error** | AI 客户端将工具失败误判为服务崩溃 | Handler 统一返回 `BridgeError`，由 `McpRouter` 转为 `isError: true` |
| **HTTP 长操作持锁** | 某客户端工具调用阻塞其他 SSE 客户端收消息 | 后续优化 `message_handler` 时，避免在持有 `shared.clients` 读锁期间 `await` 耗时工具 |
| **忘记处理 `McpServer::read_line` 上限** | 极端超大行可能占用过多内存 | 生产加固时可为 MCP 输入行增加长度上限校验 |

---

## 相关文档

- [TeleDAP解析](../../03-toolchain-debuggers/debuggers/teledap.md) — 本文所依托的完整工程上下文：系统与协议架构、四层代码组织、测试策略与 221 项用例清单。
- [人工智能实践应用](ai-practice.md) — 大模型部署、RAG、微调与 AI Agent 工具调用实践。
- [RPC协议](../../02-application-development/backend-architecture/rpc-protocol.md) — JSON-RPC 2.0 与 Protobuf / gRPC 的协议对照。
- [SSE](../../02-application-development/backend-architecture/sse.md) — Server-Sent Events 单向推送机制（MCP HTTP/SSE 传输层基础）。
