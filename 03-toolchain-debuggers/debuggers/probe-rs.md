# probe-rs Analysis

## 第一部分 项目与架构

### 第 1 章 项目概览

#### 1.1 一句话定位

probe-rs 是一个用 Rust 编写的嵌入式调试与烧录工具箱。它的目标不是“再做一个 OpenOCD”，而是提供一套可复用的底层能力：向下统一各种调试探针、芯片架构和目标芯片，向上同时支撑命令行工具、IDE 调试协议、GDB server、远程 RPC 以及用户自己的 Rust 程序。

官方 README 的表述是“a modern, embedded debugging toolkit, written in Rust”，并强调它的目标是提供与多种 MCU、调试探针交互的工具箱，以及对调试探针的直接接口，让其他软件能够复用其调试能力（`README.md`）。

这句话可以拆成三层理解：

| 层次 | 含义 | 典型使用者 |
| --- | --- | --- |
| **库** | `probe-rs` crate 提供 `Probe`、`Session`、`Core`、`MemoryInterface`、`flashing` 等 API | 自研烧录器、产线测试、CI 工具、GUI |
| **工具链** | `probe-rs` CLI、`cargo-flash`、`cargo-embed`、DAP server、GDB server | 日常开发、VSCode 调试、命令行烧录 |
| **协议/服务** | DAP、GDB remote、probe-rs RPC（WebSocket/Unix socket/SSH） | IDE、远程调试、多用户实验室 |

因此，**“probe-rs”既是项目名，也是核心 crate 名**。在阅读文档或讨论问题时，需要根据上下文区分“整个项目”和“核心库”。

#### 1.2 它解决什么问题

嵌入式调试工具链长期存在四类碎片化问题，probe-rs 的设计基本是围绕这四类问题展开的。

| 传统痛点 | 具体表现 | probe-rs 的应对 |
| --- | --- | --- |
| **探针各异** | J-Link、ST-Link、DAPLink、FTDI、WCH-Link、Black Magic 等各自一套协议 | `Probe` 抽象 + 12 个内置驱动 + 插件注册机制 |
| **架构各异** | ARM 的 SWD/JTAG、RISC-V 的 JTAG DTM、Xtensa 的 XDM，调试流程完全不同 | `ArmCommunicationInterface`、`RiscvCommunicationInterface`、`XtensaCommunicationInterface` |
| **芯片各异** | 内存映射、Flash 算法、复位/解锁序列、扫描链各不相同 | YAML 目标描述 + CMSIS-Pack FLM + 厂商调试序列 |
| **工具链割裂** | 烧录一个工具、看日志一个工具、调试再接 GDB/IDE | 一个 CLI 覆盖烧录/运行/RTT/调试，并原生提供 DAP/GDB/RPC |

除此之外，还有两个容易被忽视、但对工程落地很关键的问题：

- **可集成性**：很多团队需要把“烧录 + 测试 + 日志采集”做进自己的产线工具或 CI，而不是让工程师手工敲命令。probe-rs 以库的形式提供这些能力，且使用 MIT/Apache 许可，适合闭源集成。
- **目标数据的可维护性**：新芯片支持如果每次都要写 C 驱动和脚本，维护成本会很高。probe-rs 把大量目标信息放进结构化 YAML，并可由 CMSIS-Pack 自动生成，降低了“加一颗芯片”的门槛。

需要强调的是：**probe-rs 不是 OpenOCD 的 Rust 重写**。OpenOCD 的核心形态是“GDB/JTAG 守护进程 + TCL 脚本”，probe-rs 的核心形态是“库 + 多前端”。两者在功能上有重叠，但设计目标和扩展方式不同，详细对比见后续章节。

#### 1.3 项目形态：一个平台，而不是一个工具

从仓库结构看，probe-rs 更像一个平台：核心库负责“怎么和芯片说话”，工具和协议负责“怎么让人和别的软件用上这些能力”，插件负责“怎么支持特定厂商或平台”。

```mermaid
flowchart TB
    subgraph Frontend[工具与前端]
        CLI["probe-rs CLI"]
        DAP["DAP server"]
        GDB["GDB server"]
        SERVE["probe-rs serve"]
        CARGO["cargo-flash / cargo-embed"]
    end

    subgraph Core[核心库]
        PR["probe-rs"]
        DBG["probe-rs-debug"]
    end

    subgraph Data[目标与协议]
        TGT["probe-rs-target"]
        YAML["targets/*.yaml"]
        RPC["probe-rs-rpc / client"]
    end

    subgraph Plugins[平台与厂商插件]
        ESP["probe-rs-espressif"]
        LINUX["probe-rs-linux"]
        ZEPHYR["probe-rs-zephyr"]
    end

    CLI --> PR
    CARGO --> CLI
    DAP --> DBG
    GDB --> PR
    SERVE --> RPC
    SERVE --> PR
    CLI --> ZEPHYR
    DBG --> PR
    PR --> TGT
    YAML -.构建期 bincode.-> PR
    ESP --> PR
    LINUX --> PR
```

按职责可以把 workspace 成员分成几组：

| 分组 | 代表 crate | 职责 |
| --- | --- | --- |
| **核心库** | `probe-rs` | 探针驱动、架构支持、会话、内存访问、烧录、RTT、半主机 |
| **目标数据** | `probe-rs-target` | 目标 YAML 的 schema、序列化、构建期 bincode 生成 |
| **调试信息** | `probe-rs-debug` | DWARF 解析、栈展开、变量/类型渲染、异常处理、单步 |
| **工具链** | `probe-rs-tools` | `probe-rs` CLI、DAP server、GDB server、RTT UI、`serve` |
| **远程协议** | `probe-rs-rpc`、`probe-rs-rpc-client` | RPC 线协议、传输层、客户端、schema 校验 |
| **平台/厂商插件** | `probe-rs-espressif`、`probe-rs-linux`、`probe-rs-zephyr` | ESP USB-JTAG、Linux GPIO/SPI SWD、Zephyr 日志 |
| **接口/元数据** | `probe-rs-mi`、`probe-rs-meta` | 机器接口 schema、ELF 元数据注入 |
| **测试/构建** | `smoke-tester`、`smoke-tester-macros`、`target-gen`、`xtask` | 硬件在环测试、目标生成、发布与 changelog |

其中 `probe-rs-meta` 是一个**独立 crate，未列入 workspace members**，用于把 `.probe-rs.*` 元数据段嵌入 ELF，方便 `probe-rs run` 自动识别运行参数（见 `probe-rs-meta/README.md`）。

这种分层带来一个直接好处：**不同前端可以共享同一套核心能力**。例如 `probe-rs run`、VSCode 的 DAP 调试、GDB server、`probe-rs serve` 的远程客户端，最终都落到同一套 `Session`/`Core`/`flashing` 实现上，而不是各自维护一份烧录或调试逻辑。

#### 1.4 规模与版本

截至本文分析时，项目的基本名片如下：

| 项目 | 值 |
| --- | --- |
| 项目名 | probe-rs |
| 定位 | 嵌入式调试与烧录工具箱 |
| 主要语言 | Rust（edition 2024） |
| workspace 版本 | `0.32.0` |
| MSRV | `1.95` |
| 许可 | MIT OR Apache-2.0 |
| 仓库 | <https://github.com/probe-rs/probe-rs> |
| 文档 | <https://docs.rs/probe-rs/>、<https://probe.rs> |
| workspace 成员 | 14 个 |
| 目标族 | 265 个（`probe-rs/targets`）+ 13 个 ESP 目标 |
| 内置探针驱动 | 12 个（另有插件驱动） |
| 支持架构 | ARM、RISC-V、Xtensa |
| 主要前端 | CLI、DAP、GDB server、RPC |

几个数字的来源与口径：

- **14 个成员**：来自根 `Cargo.toml` 的 `members` 列表；`probe-rs-meta` 不计入。
- **265 个目标族**：`probe-rs/targets/*.yaml` 的文件数；每个文件是一个 `ChipFamily`，内部可包含多个芯片型号。
- **13 个 ESP 目标**：`probe-rs-espressif/targets/*.yaml`。
- **12 个内置探针驱动**：`probe-rs/src/probe.rs` 中的驱动注册表；ESP USB-JTAG、Linux gpiod/spidev 通过插件追加。
- **365 个 changelog 片段**：`changelog/*.md` 的数量，反映当前开发活跃度，不代表功能数量。

版本号需要特别注意：**不是所有 crate 都共享 `0.32.0`**。

| crate | 版本 | 说明 |
| --- | --- | --- |
| `probe-rs`、`probe-rs-target`、`probe-rs-debug`、`probe-rs-tools`、`probe-rs-espressif`、`probe-rs-linux`、`probe-rs-zephyr` | `0.32.0` | 跟随 workspace 版本 |
| `probe-rs-rpc`、`probe-rs-rpc-client` | `0.1.0` | 独立版本，`shared-version = false` |
| `probe-rs-mi` | `0.2.0` | 独立版本 |
| `probe-rs-meta` | `0.1.0` | 独立 crate |

`0.x` 的版本语义意味着 API 仍可能变化。对使用方来说：

- 作为库依赖时，应锁定具体版本，并关注 changelog；
- 作为 CLI 使用时，升级前先看 breaking change；
- 远程 RPC 还要注意客户端/服务端 schema 兼容性（连接时会校验）。

#### 1.5 生态位置

probe-rs 处在“芯片厂商 / 探针厂商 / Rust 生态 / IDE / 自研工具”之间，扮演一个中间层：

```mermaid
flowchart LR
    CMSIS["芯片厂商<br/>CMSIS-Pack"] --> TG["target-gen"]
    TG --> TARGETS["probe-rs/targets/*.yaml"]
    TARGETS --> PR["probe-rs 核心库"]

    PROBES["探针厂商<br/>J-Link / ST-Link / DAPLink / ..."] --> PR
    RUST["Rust 生态<br/>defmt / rtt-target / embedded-test"] --> PR

    PR --> API["Rust API"]
    PR --> CLI["probe-rs CLI"]
    PR --> DAP["DAP / VSCode"]
    PR --> GDB["GDB server"]
    PR --> RPC["probe-rs serve / RPC"]

    API --> CUSTOM["自研工具 / 产线测试"]
    CLI --> CI["CI / HIL"]
    DAP --> IDE["VSCode / IDE"]
    RPC --> REMOTE["远程调试 / 多用户"]
```

与几个常见项目相比，probe-rs 的生态位可以这样理解：

| 项目 | 形态 | 与 probe-rs 的关系 |
| --- | --- | --- |
| **OpenOCD** | C 守护进程 + TCL 脚本 + GDB server | 功能重叠最多；OpenOCD 覆盖更广、更成熟，probe-rs 更偏库化和现代前端 |
| **pyOCD** | Python 库 + GDB server，偏 CMSIS-DAP | 同样提供库 API，但 probe-rs 是 Rust、原生 DAP，探针与前端形态不同 |
| **SEGGER 工具链** | 商业工具，J-Link 中心 | RTT/SystemView 体验成熟，但绑定 J-Link 且闭源 |
| **GDB** | 调试前端 | probe-rs 通过 GDB server 与 GDB 协作，也通过 DAP 绕开 GDB |
| **Rust 嵌入式工作流** | `cargo run` + runner | probe-rs 是 Rust 嵌入式常用的 runner 之一，和 defmt/rtt-target/embedded-test 配合紧密 |

probe-rs 的差异化可以归纳为四点：

1. **library-first**：核心能力以 Rust API 暴露，而不是只提供命令行；
2. **permissive license**：MIT/Apache，适合商业集成；
3. **数据驱动目标**：YAML + CMSIS-Pack，而不是大量手写 C 驱动；
4. **现代前端**：原生 DAP、RTT/defmt 一体化、远程 RPC。

当然，这些差异化也带来对应的取舍：目标覆盖不如 OpenOCD 广、RTOS 感知缺失、部分冷门芯片需要自己补序列。这些会在后续章节展开。

#### 1.6 演进与现状

从仓库现状可以观察到几条清晰的演进线索：

- **从 cargo 子命令收敛到统一 CLI**：历史上更广为人知的是 `cargo-flash` 和 `cargo-embed` 两个 cargo 子命令。现在它们只是 `probe-rs` 的兼容外壳：`cargo-flash`/`cargo-embed` 可执行文件会转调 `probe-rs`（见 `probe-rs-tools/src/bin/cargo-flash.rs`、`cargo-embed.rs`）。README 也明确建议新项目使用 `probe-rs run`，并说明 `cargo-embed` 预期会逐步退场。
- **从本地工具扩展到远程服务**：`probe-rs serve`、`probe-rs-rpc`、`probe-rs-rpc-client` 的出现，使 probe-rs 可以在远程/多用户场景下工作，而不只是“本机插一个探针”。
- **从通用支持扩展到厂商/平台插件**：`probe-rs-espressif`、`probe-rs-linux`、`probe-rs-zephyr` 把 ESP、Linux 主机探针、Zephyr 日志等特定能力从核心库中拆出去，通过插件注册。
- **目标数据持续数据化**：`target-gen`、`probe-rs-target`、构建期 bincode 内嵌，使目标支持越来越像“数据问题”而不是“代码问题”。
- **开发活跃，但仍处于 0.x**：365 个 changelog 片段、频繁的目标新增和协议演进说明项目活跃；但 `0.32.0` 也提醒使用者：API 还没有到 1.0 的稳定承诺。

当前阶段可以概括为：**核心能力已较完整，工具链体验较好，生态仍在扩张；目标覆盖和 RTOS/高级调试能力是主要短板。**

#### 1.7 本章小结

- probe-rs 是一个“库 + 工具链 + 协议”的平台型项目，不应只把它理解为烧录器。
- 它的核心设计是：用 `Probe`/`Session`/`Core`/`Target` 抽象统一硬件差异，用 YAML 目标描述统一芯片差异。
- 14 个 workspace 成员、265 个目标族、12 个内置探针驱动，构成了当前的能力底盘。
- MIT/Apache 许可和 Rust API 是它相对 OpenOCD 的重要差异化，尤其适合自研工具、产线和 CI。
- 它仍处于 0.x，目标覆盖、RTOS 感知、部分高级调试能力与 OpenOCD 仍有差距。

下一章将从整体架构入手，解释这些 crate 之间如何协作，以及一次 `attach`、一次烧录、一次调试请求分别经过哪些层。

#### 1.8 参考资料

- 项目仓库：<https://github.com/probe-rs/probe-rs>
- API 文档：<https://docs.rs/probe-rs/>
- 项目官网：<https://probe.rs>

本章引用的上游仓库路径（本知识库不收录源码，路径仅作定位参考）：

- 根 workspace 配置：`Cargo.toml`
- 项目说明：`README.md`
- 核心库入口：`probe-rs/src/lib.rs`
- 目标编译脚本：`probe-rs/build.rs`
- CLI 入口：`probe-rs-tools/src/bin/probe-rs/main.rs`
- RPC 说明：`probe-rs-rpc/README.md`
- 目标目录：`probe-rs/targets/`
- ESP 目标目录：`probe-rs-espressif/targets/`
- 发布流程：`doc/release.md`

### 第 2 章 总体架构

#### 2.1 分层架构

从代码组织看，probe-rs 不是“一个巨大的 `main.rs` + 一堆驱动”，而是有明显层次的库。可以先用四个宏观层次理解：

```text
工具层 → 协议/调试层 → 核心库 → 硬件
```

进一步展开，实际实现可以细分为六层：

```mermaid
flowchart TB
    subgraph F[前端与协议]
        CLI[CLI / cargo runner]
        DAP[DAP server]
        GDB[GDB server]
        RPC[RPC 客户端/本地 server]
        SERVE[probe-rs serve]
    end

    subgraph S[会话与服务]
        SESS[Session / Core]
        FLASH[flashing]
        RTT[RTT / semihosting]
        DBG[probe-rs-debug]
    end

    subgraph T[目标抽象]
        TARGET[Target / Registry]
        SEQ[debug sequences]
    end

    subgraph A[架构调试接口]
        ARM[ARM DP/AP/CoreSight]
        RISCV[RISC-V DTM]
        XTENSA[Xtensa XDM]
    end

    subgraph P[探针驱动]
        PROBE[DebugProbe / ProbeFactory]
    end

    subgraph H[硬件与传输]
        USB[USB / serial / GPIO]
        WIRE[SWD / JTAG / cJTAG]
    end

    CLI --> RPC
    DAP --> RPC
    GDB --> RPC
    RPC -->|本地| SESS
    RPC -->|远程| SERVE
    SERVE --> SESS
    SESS --> FLASH
    SESS --> RTT
    SESS --> DBG
    SESS --> TARGET
    SESS --> SEQ
    SESS --> ARM
    SESS --> RISCV
    SESS --> XTENSA
    ARM --> PROBE
    RISCV --> PROBE
    XTENSA --> PROBE
    PROBE --> USB
    PROBE --> WIRE
```

各层的职责如下：

| 层次 | 主要模块 | 职责 |
| --- | --- | --- |
| **前端与协议** | `probe-rs-tools` 的 `cmd/`、`rpc/` | CLI 命令、DAP server、GDB server、`serve`、RPC 客户端 |
| **会话与服务** | `session.rs`、`core.rs`、`flashing/`、`rtt.rs`、`semihosting.rs`、`probe-rs-debug` | 会话生命周期、内核操作、烧录、RTT/半主机、DWARF 调试 |
| **目标抽象** | `config/`、`probe-rs-target` | 目标描述、内存映射、Flash 算法、调试序列、目标查找 |
| **架构调试接口** | `architecture/arm`、`architecture/riscv`、`architecture/xtensa` | DP/AP、CoreSight、DTM、XDM，把“调试协议”翻译成统一操作 |
| **探针驱动** | `probe/` 下的各驱动 | CMSIS-DAP、ST-Link、J-Link、FTDI、WCH-Link 等 |
| **硬件与传输** | USB、串口、GPIO、SWD/JTAG 引脚 | 真正和目标芯片通信的物理层 |

这六层是逻辑视图，不是 crate 的一一对应：`probe-rs` 覆盖会话、目标、架构、探针、传输；`probe-rs-tools` 覆盖前端与 RPC；`probe-rs-target` 只提供目标 schema；`probe-rs-debug` 横跨会话服务层。

这个分层的关键点是：**硬件差异被尽量压到下面两层**。上层看到的不是“这是 ST-Link 还是 J-Link”，也不是“这是 Cortex-M 还是 RISC-V”，而是 `Session` 和 `Core`。只有需要厂商特殊行为时，才会通过调试序列、目标描述或插件下沉。

需要强调的是，**RPC 并不是一个可选的附加功能，而是前端的主要边界**。`probe-rs` CLI 在本地也会启动一个进程内 RPC server（由 `ProbeBroker` 统一管理探针配置与独占租约），然后把自己当成 RPC 客户端；DAP server 和 GDB server 同样通过 RPC 访问目标。这样本地和远程走的是同一套命令实现，而不是两套逻辑。例外是 `trace`、`itm`、`benchmark`、`profile`、`complete`、`mi meta` 等命令，它们仍直接使用本地的 `Registry`/`Lister`，不支持远程模式；此外，`probe-rs gdb` 虽然内部也经进程内 RPC 的 `SessionInterface` 访问会话，但 `Subcommand::is_remote_cmd()` 并未放行 `Gdb`，因此在命令行传 `--host` 远程运行 `gdb` 会被拒绝。

#### 2.2 五个核心抽象

probe-rs 的公共 API 基本围绕五个抽象展开。理解它们的职责和生命周期，比记住模块名更重要。

| 抽象 | 位置 | 角色 | 生命周期 |
| --- | --- | --- | --- |
| **`Probe`** | `probe.rs` | 一个已打开的调试探针句柄，包装 `Box<dyn DebugProbe>` | `attach()` 时被消费，所有权移入 `Session` |
| **`Session`** | `session.rs` | 一次活跃的调试会话，持有目标、架构接口和所有内核状态 | 长生命周期；建议作为唯一长期持有的句柄 |
| **`Core<'session>`** | `core.rs` | 某个内核的临时视图，提供 halt/run/step/断点/寄存器/内存访问 | 短生命周期；借用 `Session`，用完即弃 |
| **`MemoryInterface`** | `memory/mod.rs` | 统一的内存读写 trait，按 8/16/32/64 位和块访问 | 由 `Core` 和 `MemoryAccessPort` 实现 |
| **`Target` + `Registry`** | `config/`、`probe-rs-target` | 芯片的静态描述与查找表 | `Target` 被克隆进 `Session`；`Registry` 独立存在 |

##### 2.2.1 `Probe`：探针句柄

`Probe` 是一个很薄的包装：

```rust
pub struct Probe {
    inner: Box<dyn DebugProbe>,
    attached: bool,
}
```

它把“探针驱动”抽象成 `DebugProbe` trait，把“发现/创建探针”抽象成 `ProbeFactory` trait。`Lister` 遍历全局驱动表，调用各工厂的 `list_probes()`/`open()`，最终得到 `Probe`。

`Probe::attach(self, target, permissions)` 会消费 `self`，把探针所有权交给 `Session`。这是一个有意为之的设计：**一个探针在同一时刻只能有一个所有者**，避免多个会话同时操作同一个探针。

##### 2.2.2 `Session`：会话与所有权中心

`Session` 的核心字段是：

```rust
pub struct Session {
    target: Target,
    interfaces: ArchitectureInterface,
    cores: Vec<CombinedCoreState>,
    configured_trace_sink: Option<TraceSink>,
    memory_map_detected: bool,
}
```

它负责：

- 持有解析后的 `Target`（内存映射、Flash 算法、调试序列等）；
- 持有架构接口（ARM DAP、JTAG、或 ARM + RISC-V over mem-AP 的混合形态）；
- 为每个内核保存 `CombinedCoreState`（通用状态 + 架构特定状态）；
- 记录 trace sink 和“内存映射是否已探测”等会话级状态；
- 提供 `core()`、`memory_access_port()`、`detect_memory_map()` 等入口。

`Session::new()` 做的是**会话级初始化**：解析目标、选择 ARM DAP 或 JTAG 路径、初始化调试端口（ARM 路径会执行解锁/复位序列）、为每个内核打开调试。真正“把某个内核包装成 `Core` 视图”的动作发生在 `Session::core()`。

##### 2.2.3 `Core<'session>`：临时视图

`Core` 不拥有状态，它只是 `Session` 的一个借用视图：

```rust
pub struct Core<'probe> {
    id: usize,
    name: &'probe str,
    target: &'probe Target,
    inner: Box<dyn CoreInterface + 'probe>,
}
```

`CoreInterface` 定义 halt/run/step、寄存器、断点、向量捕获等操作；`Core` 通过 `Box<dyn CoreInterface>` 做动态分发。`Core` 同时实现 `MemoryInterface`，所以读写内存既可以直接在 `Core` 上做，也可以通过 `MemoryAccessPort` 做。

文档里特别强调：**不要把 `Core` 长期存起来**。因为它借用 `Session`，长期持有会阻塞其他使用者；正确的做法是“用的时候取、用完就放”。这也是为什么 `Session::core()` 被设计成频繁调用、内部只做轻量包装。

##### 2.2.4 `MemoryInterface`：统一内存访问

`MemoryInterface` 是 probe-rs 最基础的 trait 之一：

```rust
pub trait MemoryInterface<ERR = Error> {
    fn read_32(&mut self, address: u64, data: &mut [u32]) -> Result<(), ERR>;
    fn read_8(&mut self, address: u64, data: &mut [u8]) -> Result<(), ERR>;
    // ...
}
```

它有两个重要设计：

- **错误类型泛型化**：核心库用 `probe_rs::Error`，但底层实现可以用更具体的错误类型；
- **批量操作**：除了单字读写，还提供 `read`/`write` 以及批量 `execute_memory_operations`（`Operation`）。其语义兼顾两类优化：在没有后台内存访问的架构（如 Xtensa）上，可将多次读写收敛到一次 halt/resume 内完成；在 ARM ADIv5（`ADIMemoryInterface`）上，则进一步把多条访问压缩进更少的探针往返事务中。

`Core` 和 `MemoryAccessPort` 都实现这个 trait。`MemoryAccessPort` 的价值在于：某些操作（例如 RTT）只需要访问内存，不需要“某个内核”的完整语义；通过 memory port 可以绕开内核，直接走 AP（目前主要面向 ARM）。

##### 2.2.5 `Target` 与 `Registry`：静态描述与查找

`Target` 是“某个具体芯片”的完整描述：

```rust
pub struct Target {
    pub name: String,
    pub cores: Vec<Core>,
    pub memory_ports: Vec<MemoryPort>,
    pub flash_algorithms: Vec<RawFlashAlgorithm>,
    pub memory_map: Vec<MemoryRegion>,
    pub debug_sequence: DebugSequence,
    pub rtt_scan_regions: ScanRegion,
    pub jtag: Option<Jtag>,
    // ...
}
```

`DebugSequence` 按架构分成 ARM、RISC-V、Xtensa 三个 trait 对象，负责厂商特有的解锁、复位、调试使能、内存映射探测等动作。

`Registry` 是目标查找表，支持三种解析方式（`TargetSelector`）：

| 选择方式 | 行为 |
| --- | --- |
| `Unspecified(name)` | 按名字在 `Registry` 中精确/模糊匹配 |
| `Specified(Box<Target>)` | 直接使用调用方提供的 `Target` |
| `Auto` | 先 attach 到未知目标，再通过厂商检测逻辑自动识别 |

`Registry::from_builtin_families()` 会把构建期内嵌的目标加载进来，并附加通用目标；插件还可以通过 `add_builtin_target` 追加目标。

#### 2.3 三条主数据流

##### 2.3.1 attach：从探针到 `Core`

attach 是 probe-rs 最核心的流程。它分成“会话级”和“内核级”两段。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户/CLI
    participant L as Lister/ProbeFactory
    participant P as Probe
    participant R as Registry
    participant S as Session
    participant A as ArchitectureInterface
    participant C as Core

    U->>L: list_all() / open()
    L-->>U: Probe
    U->>P: attach(selector, permissions)
    P->>R: 解析 TargetSelector
    R-->>P: Target
    P->>S: Session::new(probe, target, ...)
    S->>A: 选择 ARM DAP 或 JTAG 路径
    A-->>S: ArchitectureInterface
    U->>S: core(0)
    S->>A: attach(target, core_state)
    A->>C: 创建 Core 视图
    C-->>U: Core
```

具体步骤：

1. **发现探针**：`Lister` 遍历全局 `ProbeFactory`，列出/打开 `Probe`。
2. **解析目标**：`TargetSelector` 交给 `Registry`，得到 `Target`；`Auto` 模式会先 `attach_to_unspecified()`，再由 `vendor::auto_determine_target` 识别芯片。
3. **创建会话**：`Session::new()` 根据 `target.uses_arm_debug_interface()` 选择两条路径之一：
   - **ARM DAP 路径**：初始化 DP/AP，执行调试序列的解锁/复位，建立 `ArmDebugInterface`；当 `target.uses_arm_debug_interface()`（检查默认核的 `memory_ap().is_some()`）命中 RP235x 这类“ARM DAP + RISC-V 核通过 mem-AP 访问”的目标时，会借助 `MemApDtm` 构造 `ArmWithRiscv` 混合接口。
   - **JTAG 路径**：扫描 JTAG 链，按 TAP 选择 RISC-V 或 Xtensa 接口。
4. **内核级 attach**：`Session::core(index)` 调用 `ArchitectureInterface::attach()`，再由 `CombinedCoreState` 分派到 `attach_arm`/`attach_riscv`/`attach_xtensa`，最终构造具体的 `Core` 视图。
5. **状态保留**：每个内核的通用状态和架构特定状态都留在 `Session.cores` 里；`Core` 只是临时借用。

一个容易忽略的点：`Session::new()` 已经为每个内核执行了调试使能（例如 ARM 的 `debug_core_start`），但 `Session::core()` 仍会执行架构相关的 attach 逻辑。这样设计是为了让“会话建立”和“内核视图建立”解耦，支持多核、延迟 attach 和重复取用。

##### 2.3.2 flash：从镜像到非易失存储

烧录流程可以概括为“加载镜像 → 生成计划 → 选择 Flasher → 擦除/编程/校验”。

```mermaid
sequenceDiagram
    autonumber
    participant CLI as CLI/RPC
    participant DL as download_file
    participant S as Session
    participant T as Target
    participant FL as FlashLoader
    participant F as Flasher
    participant C as Core

    CLI->>DL: 路径 + 镜像格式
    DL->>S: detect_memory_map()
    DL->>T: flash_loader()
    DL->>FL: load_image()
    FL-->>DL: FlashBuilder 中待写数据
    DL->>FL: commit(options)
    FL->>F: prepare_plan / new
    F->>C: 将 FLM 算法加载到目标 RAM
    F->>C: erase / program / verify
    F-->>FL: 进度与结果
```

关键点：

- **内存映射可能要先探测**：`download_file` 会调用 `session.detect_memory_map()`，让调试序列根据实际芯片补充区域；每个会话只探测一次。
- **`FlashLoader` 只负责“数据和计划”**：`load_image` 把 ELF/BIN/IHEX/UF2 的内容加入 `FlashBuilder`，并按 `Target` 的内存映射检查地址合法性。
- **`commit` 才真正操作硬件**：它按 NVM 区域生成计划，选择 RAM 算法 `Flasher` 或 `HostSideFlasher`，再执行擦除、编程、校验。
- **策略由 `DownloadOptions` 控制**：`preverify`、`verify`、`do_chip_erase`、`skip_erase`、`keep_unwritten_bytes`、`dry_run`、双缓冲、算法偏好等，都在这一层生效。
- **进度与错误**：`FlashProgress` 负责进度条/事件；`FlashError` 区分算法、校验、内存映射等失败原因。

`Flasher` 会先把 CMSIS-Pack FLM 算法加载到目标 RAM，再通过算法暴露的 `init`/`erase_sector`/`program_page`/`verify` 等入口操作 Flash。`HostSideFlasher` 则用于不适合在目标上运行算法的场景（例如某些外部 Flash 或特殊芯片）。

##### 2.3.3 run/debug：从前端到目标

运行和调试是前端最常走的路径。probe-rs 的做法是：**把“前端”和“目标访问”用 RPC 隔开**。

```mermaid
flowchart LR
    IDE[VSCode] --> DAP[DAP server]
    GDB[GDB client] --> GDBSTUB[GDB server]
    CLI[CLI 命令] --> CLIENT

    DAP --> BACKEND[RpcBackend]
    GDBSTUB --> IFACE[SessionInterface]
    BACKEND --> CLIENT[RpcClient]
    IFACE --> CLIENT

    CLIENT -->|进程内| LOCAL[本地 RPC server]
    CLIENT -->|WebSocket/SSH/Unix| REMOTE[probe-rs serve]

    LOCAL --> HANDLERS[RPC handlers]
    REMOTE --> HANDLERS
    HANDLERS --> SESSION[Session / Core]
    SESSION --> PROBE[Probe / 目标]
```

三条典型路径：

| 前端 | 路径 |
| --- | --- |
| **`probe-rs run` / `attach`** | CLI → `RpcClient` → 本地/远程 RPC server → `attach`/`flash`/`monitor` 等 handler → `Session` |
| **VSCode DAP** | DAP JSON → `DebugAdapter` → `RpcBackend` → `RpcClient` → RPC server → `Session`；DWARF 栈展开在 server 侧完成 |
| **GDB** | GDB remote 协议 → gdbstub → `SessionInterface` → `RpcClient` → 进程内 RPC server → `Session`（目前仅本地，不放行 `--host`） |

关键设计：

- **本地也走 RPC**：`run_app` 在本地创建一个进程内 RPC server（配合 `ProbeBroker` 协调独占访问），用内存通道连接 `RpcClient`；远程则连接 `probe-rs serve`。这样 CLI/DAP/GDB 的命令实现不需要区分本地/远程。
- **DAP 前端很薄**：`probe-rs-debug` 的 DWARF 解析、栈展开、变量求值在 RPC server 侧执行，DAP 只负责协议编解码和展示。这样远程调试不需要把 ELF/DWARF 送到客户端。
- **RTT/半主机也是 RPC 事件**：RTT 数据通过 `RttEvent` topic 推送，半主机通过 `SemihostingEvent` 推送；DAP 再把它们转成自定义事件（RTT 窗口、控制台输出）。
- **例外**：`trace`、`itm`、`benchmark`、`profile`、`complete`、`mi meta` 不走 RPC，而是直接在本地使用 `Registry`/`Lister`；`gdb` 虽经进程内 RPC，但 `is_remote_cmd()` 暂不支持 `--host` 远程模式。

`monitor` 循环是 run/attach 的核心：它启动 RTT poller、串口转发和半主机处理器，在 `RunLoop` 里等待 halt/退出/取消，再把事件发给前端。这样“运行目标 + 收集输出 + 处理半主机”被统一在一个循环里，而不是三个独立线程各做各的。

#### 2.4 crate 地图与依赖关系

把 workspace 的依赖方向画出来，可以看到一个清晰的“核心在下、工具在上”的结构：

```mermaid
flowchart LR
    TGT[probe-rs-target]
    CORE[probe-rs]
    DBG[probe-rs-debug]
    TOOLS[probe-rs-tools]
    ESP[probe-rs-espressif]
    LINUX[probe-rs-linux]
    ZEPHYR[probe-rs-zephyr]
    MI[probe-rs-mi]
    RPC[probe-rs-rpc]
    RPCC[probe-rs-rpc-client]
    SMOKE[smoke-tester]
    SMOKEM[smoke-tester-macros]
    TG[target-gen]
    XT[xtask]

    CORE --> TGT
    DBG --> CORE
    ESP --> CORE
    LINUX --> CORE
    TOOLS --> CORE
    TOOLS --> DBG
    TOOLS --> ESP
    TOOLS --> ZEPHYR
    TOOLS --> MI
    TOOLS --> RPC
    TOOLS --> RPCC
    TOOLS -.->|仅 Linux| LINUX
    RPCC --> RPC
    SMOKE --> CORE
    SMOKE --> ESP
    SMOKE --> SMOKEM
    TG --> CORE
    TG --> ESP
    TG --> TGT
```

对应的职责与依赖（14 个 workspace 成员，包名中 `smoke-tester` 对应 `smoke_tester`、`smoke-tester-macros` 对应 `smoke_tester_macros`）：

| crate | 依赖方向 | 职责 |
| --- | --- | --- |
| `probe-rs-target` | 无核心依赖 | 目标 YAML schema、序列化、构建期 bincode |
| `probe-rs` | → `probe-rs-target` | 探针、架构、会话、烧录、RTT、半主机 |
| `probe-rs-debug` | → `probe-rs`、`probe-rs-target` | DWARF、栈展开、变量、异常处理、单步 |
| `probe-rs-tools` | → 核心、debug、target、espressif、zephyr、mi、rpc、rpc-client；Linux 加 linux | CLI、DAP、GDB、`serve`、RTT UI |
| `probe-rs-espressif` | → `probe-rs`、`probe-rs-target` | ESP USB-JTAG、镜像格式、芯片序列 |
| `probe-rs-linux` | → `probe-rs` | Linux gpiod/spidev 探针 |
| `probe-rs-zephyr` | 独立 | Zephyr 字典日志解码 |
| `probe-rs-mi` | 独立 | 机器接口 schema |
| `probe-rs-rpc` | 独立 | RPC 线协议、transport |
| `probe-rs-rpc-client` | → `probe-rs-rpc` | RPC 客户端、schema 校验、SSH/上传缓存 |
| `smoke-tester` (`smoke_tester`) | → 核心、espressif、`smoke_tester_macros` | 硬件在环测试 |
| `smoke-tester-macros` (`smoke_tester_macros`) | 独立（proc-macro） | `#[test(core\|session)]` 过程宏，向 `linkme` 切片注册测试 |
| `target-gen` | → 核心、espressif、target | CMSIS-Pack → YAML |
| `xtask` | 独立 | 发布、changelog、DAP schema 生成 |

几个值得注意的依赖事实：

- **没有循环依赖**：`probe-rs-target` 是最底层；`probe-rs` 依赖它；`probe-rs-debug` 依赖 `probe-rs`；`probe-rs-tools` 是组合根。
- **`probe-rs-zephyr`、`probe-rs-mi`、`probe-rs-rpc` 不依赖核心库**：它们可以被独立复用，也避免了“为了解码日志而引入整个调试库”。
- **`probe-rs-tools` 通过 `default-features = false` 控制核心库的 feature**：它只启用 `builtin-targets`、`builtin-formats`、`coredump`，而 CMSIS-DAP v1 由 tools 自己的 feature 决定。这种“组合根决定能力”的方式，是 feature 设计的关键。
- **`probe-rs-linux` 是 target-specific 依赖**：只在 Linux 上编译并注册。

#### 2.5 Feature flags 与可裁剪性

probe-rs 的 feature 不是“越多越好”，而是把可选能力拆成可裁剪的块。核心库的默认 feature 是：

```toml
default = [
    "builtin-targets",
    "cmsisdap_v1",
    "hidapi-basic-udev",
    "builtin-formats",
    "coredump",
]
```

| feature | 作用 | 关闭后的影响 |
| --- | --- | --- |
| `builtin-targets` | 把 `targets/*.yaml` 编译成 bincode 并内嵌 | 没有内置目标，必须自己提供 `Registry`/YAML |
| `cmsisdap_v1` | 启用 CMSIS-DAP v1（HID）支持 | 只能走 CMSIS-DAP v2（USB bulk）等路径 |
| `hidapi-basic-udev` | 为 hidapi 选择 Linux 后端 | Linux 上 CMSIS-DAP v1 的 HID 后端需要自行选择 |
| `builtin-formats` | 启用 ELF/BIN/IHEX/UF2 镜像加载 | 只能使用调用方自行实现的 `ImageLoader` |
| `coredump` | 启用 core dump 解析/生成 | 不能用 `CoreDump` 相关 API |
| `test` | 启用 fake probe 等测试辅助 | 集成测试不能使用 `FakeProbe` |
| `flate2` | 单独启用 `flate2` 依赖（`builtin-formats` 已包含） | 一般不需要单独开启 |
| `object`（可选依赖特性） | 启用 `probe_rs::meta` 模块读取 ELF `.probe-rs.*` 元数据（`builtin-formats` 已包含） | 无法解析 ELF 嵌入元数据 |
| `hexdump`（可选依赖特性） | 启用 `hexdump` 辅助输出 | 仅影响相关可选依赖能力 |

`probe-rs-tools` 的 feature 更少：

```toml
default = ["remote", "cmsisdap_v1"]
```

| feature | 作用 |
| --- | --- |
| `remote` | 启用 `axum`、RPC 远程 transport、SSH/WebSocket 客户端；关闭后 `serve` 和 `--host` 不可用 |
| `cmsisdap_v1` | 转发到核心库的 `cmsisdap_v1`，并启用 `hidapi-basic-udev` |

这种设计让库使用者可以按需裁剪：

- 只做 Flash 的产线工具：可以关掉 `coredump`、`cmsisdap_v1`，只保留 `builtin-targets` + `builtin-formats`；
- 自带目标数据库的产品：可以关掉 `builtin-targets`，用自己的 `Registry`；
- 不做远程调试的 CLI：可以关掉 `remote`，减少依赖和攻击面。

##### 2.5.1 目标数据的构建期流水线

`builtin-targets` 的背后是一条完整的构建期流水线：

1. `probe-rs/build.rs` 监听 `targets/` 和 `PROBE_RS_TARGETS_DIR`；
2. 调用 `probe_rs_target::process_targets()`，把目录下的 YAML 解析成 `ChipFamily`；
3. 用 bincode 序列化到 `OUT_DIR/targets.bincode`，并反序列化校验一遍；
4. `registry.rs` 用 `include_bytes!(concat!(env!("OUT_DIR"), "/targets.bincode"))` 把它编进二进制；
5. 首次使用时，`Registry::from_builtin_families()` 解码并克隆到 `Registry`。

这条流水线的好处是：**运行时没有 YAML 解析开销，也不依赖外部文件**。代价是：更新目标需要重新编译，或者通过 `PROBE_RS_TARGETS_DIR` 在构建时追加；运行时自定义目标则要走 `Registry::add_target_family_from_yaml`。

#### 2.6 插件机制

probe-rs 的“插件”不是动态库加载，而是**编译期链接 + 启动时注册**。核心结构是：

```rust
pub struct Plugin<'p> {
    pub vendors: &'p [&'static dyn Vendor],
    pub image_formats: &'p [&'static dyn ImageFormat],
    pub targets: &'p [ChipFamily],
    pub probe_drivers: &'p [&'static dyn ProbeFactory],
}

pub fn register_plugin(plugin: Plugin<'_>) {
    for vendor in plugin.vendors {
        crate::vendor::register_vendor(*vendor);
    }
    for image_format in plugin.image_formats {
        crate::flashing::register_image_format(*image_format);
    }
    for target in plugin.targets {
        crate::config::registry::add_builtin_target(target.clone());
    }
    for probe_driver in plugin.probe_drivers {
        crate::probe::register_probe_factory(*probe_driver);
    }
}
```

它注册四类东西：

| 注册项 | 全局容器 | 用途 |
| --- | --- | --- |
| `Vendor` | `vendor` 模块的全局表 | 芯片自动识别 |
| `ImageFormat` | `flashing` 的全局表 | 自定义镜像格式（如 ESP IDF） |
| `ChipFamily` | `BUILTIN_TARGETS` | 追加目标 |
| `ProbeFactory` | `DRIVERS` | 追加探针驱动 |

启动时的注册顺序很直观：

```rust
probe_rs_espressif::register_plugin();
#[cfg(target_os = "linux")]
probe_rs_linux::register_plugin();
```

`probe-rs-espressif` 是完整的插件示例：它注册 Espressif 厂商检测、IDF 镜像格式、ESP 目标，以及 USB-JTAG 探针驱动。`probe-rs-linux` 更轻量：只注册 `LinuxGpiodFactory` 和 `LinuxSpidevSwdFactory` 两个探针工厂。

需要区分“插件”和“独立库”：

- `probe-rs-zephyr` 不是插件，它是被 tools 调用的日志解码库；
- `probe-rs-meta` 不是插件，它只负责往 ELF 里写元数据；
- `probe-rs-mi` 不是插件，它只是机器接口的 schema。

插件机制的优点：

- 核心库不需要知道 ESP、Linux 等特定实现；
- 新厂商支持可以独立成 crate，按需启用；
- 注册表是全局的，使用方不需要层层传递工厂列表。

代价也很明显：

- 全局可变状态，注册顺序和测试隔离需要小心；
- 不是动态加载，插件必须在编译期链接；
- 多个插件注册同名目标/探针时，冲突可能要到运行时才暴露。

#### 2.7 本章小结

- probe-rs 的静态结构是六层：前端、会话服务、目标抽象、架构调试、探针驱动、硬件传输；核心库通过 `Session`/`Core` 把下层差异收敛成统一 API。
- 五个核心抽象各有明确的生命周期：`Probe` 被 `attach` 消费，`Session` 长期持有，`Core` 是短借用，`MemoryInterface` 提供统一内存访问，`Target/Registry` 提供静态描述与查找。
- 三条主数据流分别是 attach、flash、run/debug；它们都汇聚到 `Session`/`Core`，但入口和状态管理不同。
- 前端主路径统一走 RPC：本地进程内 server、远程 `serve`、DAP 的 `RpcBackend`、GDB 的 `SessionInterface` 都复用同一套 handler；少数本地命令是例外。
- 目标数据在构建期压成 bincode，插件在启动时注册；两者共同决定“支持哪些芯片、哪些探针”，也是 probe-rs 可裁剪性和可扩展性的基础。

这些设计选择也带来了对应的成本：RPC 增加了本地调用链和序列化开销；全局插件状态降低了隔离性；构建期内嵌目标意味着更新目标要重新编译；`Core` 的短生命周期要求调用方频繁借用 `Session`。这些取舍会在后续章节的具体机制中反复出现。

## 第二部分 核心机制

### 第 3 章 探针与传输层

#### 3.1 探针驱动清单与能力矩阵

probe-rs 的探针驱动分两类：

- **内置驱动**：编译进 `probe-rs`，在 `DRIVERS` 全局表里注册，共 12 个。
- **插件驱动**：由独立 crate 在启动时注册，目前有 ESP USB-JTAG、Linux gpiod、Linux spidev 三个。

```mermaid
flowchart LR
    L[Lister] --> F[ProbeFactory]
    F -->|open| D[DebugProbe]
    P[Probe] --> D
    D --> ARM[ARM 接口]
    D --> RV[RISC-V 接口]
    D --> XT[Xtensa 接口]
    D --> SWO[SWO]
    D --> TS[TargetSerial]
```

`ProbeFactory` 负责发现/打开探针，`DebugProbe` 负责实际通信，`Probe` 是带 `attached` 状态的薄包装。内置驱动在 `probe.rs` 的 `DRIVERS` 表里注册，顺序有讲究：例如 XDS110 必须排在 CMSIS-DAP 前面，因为 XDS110 也会被 CMSIS-DAP 的 USB 枚举看到。

##### 3.1.1 能力矩阵

下表按代码中实际实现的 trait/方法整理：

| 驱动 | 传输 | 协议 | ARM | RISC-V | Xtensa | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| **CMSIS-DAP** | USB HID（v1）/ USB bulk（v2）/ TCP | SWD、JTAG | ✓ | ✓ | ✓ | **SWO**、SWJ pins、扫描链、AP pipeline；v1 需 `cmsisdap_v1` feature；TCP 用 8B `DAP\0` 帧头 |
| **ST-Link** | USB bulk | SWD、JTAG | ✓ | — | — | **SWO**、目标电压；固件高层 ARM/内存命令 |
| **J-Link** | USB bulk | SWD、JTAG、cJTAG | ✓ | ✓ | ✓ | **SWO**、目标电压；cJTAG（Long/Short）取决于型号/固件 |
| **Black Magic** | USB CDC-ACM 串口 / TCP | SWD、JTAG | ✓ | ✓ | ✓ | 目标电压；V0–V4 远程协议；`target_reset` 与 SWO 均未实现 |
| **FTDI** | USB（MPSSE） | JTAG | ✓ | ✓ | ✓ | UART 目标串口与 UART 复位、MPSSE |
| **CH347** | USB bulk | SWD、JTAG | ✓ | ✓（仅 JTAG） | ✓（仅 JTAG） | `handles_wait`、`handles_ap_pipeline`、可配置 `reset_pin` |
| **Glasgow** | USB / TCP / Unix socket | SWD | ✓ | — | — | 原生 `SwdProbe`（COBS 帧 FPGA applet，`handles_wait=true`）、无复位、不可枚举 |
| **WCH-Link** | USB bulk | JTAG（名义） | — | ✓ | — | RISC-V（WCH）专用；`reset_line_connected=true` 时切换 RST 引脚复位 |
| **XDS110** | USB bulk | SWD、JTAG、cJTAG | ✓ | ✓ | ✓ | 原生 `SwdProbe`；cJTAG（OScan1 Long；Short 在 `attach` 时拒绝） |
| **XVC** | TCP | JTAG | ✓ | ✓ | ✓ | 无复位线、不可枚举；默认端口 2542 |
| **TI ICDI** | USB | JTAG | ✓ | — | — | TI Stellaris/Tiva ICDI；SWO 未实现 |
| **SiFli UART** | USB-UART 串口 | SWD（名义；实为 UART `0x7E 0x79` 内存帧） | ✓ | — | — | 仅 SiFli 芯片；SWO 未实现 |
| **ESP USB-JTAG**（插件） | USB | JTAG | — | ✓ | ✓ | 目标串口（PID `0x1001`）、无外部复位线（仅 `assert`/`deassert` 内部复位） |
| **Linux gpiod**（插件） | GPIO 字符设备 | SWD | ✓ | — | — | `BitbangSwd`、可选 SRST、不可枚举 |
| **Linux spidev**（插件） | SPI | SWD | ✓ | — | — | 原生 `SwdProbe`（SWD over SPI）、无复位、仅枚举 `/dev/spidev_swd*` |

几个容易误解的点：

- **“支持 JTAG”不等于“支持 cJTAG”**。cJTAG 只在 J-Link 和 XDS110 上实现；J-Link 支持 Long/Short（取决于型号/固件），XDS110 在 `select_protocol` 阶段放行所有 `WireProtocol`，但在 `attach()` → `cjtag_attach()` 阶段拒绝 `Short` 仅支持 `Long`。CMSIS-DAP、ST-Link、Black Magic、FTDI、CH347、XVC、WCH-Link、TI ICDI 都会在 `select_protocol(CJtag)` 时直接返回 `UnsupportedProtocol`。
- **“支持 RISC-V”不一定支持 SWD**。WCH-Link 只走私有协议（名义 JTAG）；CH347 的 RISC-V/Xtensa 也只在 JTAG 模式下可用；J-Link 的 RISC-V/Xtensa 同样依赖 JTAG 能力。
- **FTDI 与 XVC 仅用于 JTAG，其 `BitbangSwd` 只是输出-only 的 SWJ 切换辅助**：`FtdiProbe` 和 `XvcProbe` 实现 `BitbangSwd::swd_io` 时仅调用 `swd::output_levels(swdio)?` 在 TMS 上发送 SWD→JTAG（`0xE73C`）等输出序列，遇到任何 `IoSequenceItem::Input` 都会直接返回 `CommandNotSupportedByProbe("SWD transfer")`。
- **实际实现 SWO 的驱动只有 CMSIS-DAP、ST-Link、J-Link 三个**：Black Magic（`BlackMagicProbeArmDebug`）、TI ICDI（`IcdiArmDebug`）、SiFli UART（`SifliUartArmDebug`）之所以出现 `SwoAccess` 实现，是因为 `ArmDebugInterface` 以 `SwoAccess` 为 supertrait，三者的 `enable_swo`/`disable_swo`/`read_swo_timeout` 实际均返回 `Err(ArmError::NotImplemented("swo not implemented"))`。
- **驱动下转型与复位线保护**：`Probe::driver_mut()` / `Session::driver_mut()` 允许按具体驱动类型向下转型（`DriverConfig::apply()` 正是通过它写入 FTDI/CH347 专属配置，而无需污染 `DebugProbe` 公共 trait）；`ResetLine` 封装统一了 `reset_line_connected` 的拦截语义（未连接复位线时阻止拉低 nRESET，同时保留释放与读取）。

##### 3.1.2 能力协商

`DebugProbe` 的大量方法是**带默认实现的可选能力**：

```rust
fn has_arm_interface(&self) -> bool { false }
fn try_get_arm_debug_interface(...) -> ... { Err(InterfaceNotAvailable { ... }) }

fn has_riscv_interface(&self) -> bool { false }
fn try_get_riscv_interface_builder(...) -> ... { Err(InterfaceNotAvailable { ... }) }

fn has_xtensa_interface(&self) -> bool { false }
fn try_get_xtensa_interface(...) -> ... { Err(InterfaceNotAvailable { ... }) }

fn get_swo_interface(&self) -> Option<&dyn SwoAccess> { None }
fn target_serial(&mut self) -> Option<Box<dyn TargetSerial>> { None }
```

这种设计让驱动只实现自己支持的部分，上层通过 `has_*` 先问、再取。取不到时有两种错误：

- `DebugProbeError::UnsupportedProtocol(protocol)`：探针不支持这个线协议；
- `DebugProbeError::InterfaceNotAvailable { interface_name }`：探针不支持这个架构接口。

`Probe::try_into_arm_debug_interface` 还有一个重要降级：如果驱动没有原生 ARM 接口，但能提供 `SwdProbe`，就用 `ArmCommunicationInterface::create_swd` 在通用 SWD 批量层上构造 ARM 接口。这样新驱动只要实现 SWD 批量，就能先跑通 ARM 调试，不必一次性实现完整 ARM 接口。

#### 3.2 SWD、JTAG、cJTAG 的抽象

`WireProtocol` 只有三个值：

```rust
pub enum WireProtocol {
    Swd,
    Jtag,
    CJtag(CjtagActivation),
}
```

`CjtagActivation` 分 `Long` 和 `Short`，对应 IEEE 1149.7 的两种 OScan1 激活序列。字符串形式支持 `swd`、`jtag`、`cjtag`、`cjtag-short`。当前驱动中，J-Link 实现 Long/Short；XDS110 只实现 Long，Short 会被拒绝。

##### 3.2.1 SWD：两层协议栈

SWD 分成两层：

```mermaid
flowchart TB
    ARM[ArmCommunicationInterface] --> PORT[SwdPort]
    PORT --> PROBE[SwdProbe]
    PROBE -->|原生批量| HW[探针硬件]
    PROBE -.->|blanket impl| BITBANG[BitbangSwd]
    BITBANG --> HW
```

- **Layer 0：`SwdProbe` / `BitbangSwd`**：驱动实现“执行一批 SWD 操作”。原生探针实现 `SwdProbe::run_batch`；只能逐位翻转的探针实现 `BitbangSwd::swd_io`，由 blanket impl 把 `SwdBatch` 降级成逐位序列。
- **Layer 1：`SwdPort`**：它拥有 ADIv5 事务规则：DP/AP 地址、RDBUFF、overrun/sticky 错误、WAIT 重试、AP block read 的流水线。`ArmCommunicationInterface` 通过 `SwdPort` 访问 DP/AP，而不是直接碰 `SwdProbe`。

`SwdBatch` 的操作类型很克制：

```rust
pub enum SwdOp {
    Transfer { port, addr, direction, data },
    Sequence(BitSequence),
    Idle { cycles: u32 },
    Pins { out, select, wait },
}
```

- `Transfer` 是一次 ADIv5 寄存器读写；
- `Sequence` 是输出-only 的 SWJ 序列，用于线复位、SWD→JTAG 切换；
- `Idle` 插入空闲时钟；
- `Pins` 驱动 CMSIS-DAP 风格的 SWJ 引脚（nRESET、nTRST、TDO、TDI、SWDIO/TMS、SWCLK/TCK）。

`SwdPort` 会在执行前展开 batch：补 idle、补 RDBUFF、决定是否加 overrun 检测；执行后把结果重映射回逻辑句柄。遇到 WAIT 时，它会清 overrun/sticky，并按指数退避增加 idle 后重试。原生探针如果自己处理 WAIT（`handles_wait`）或自己处理 AP 流水线（`handles_ap_pipeline`），`SwdPort` 就不再代劳。

##### 3.2.2 JTAG：扫描链 + TAP 状态

JTAG 也分两层：

```mermaid
flowchart TB
    ARM[ARM / RISC-V / Xtensa] --> CHAIN[JtagChain]
    CHAIN --> PROBE[JtagProbe]
    PROBE -->|原生批量| HW[探针硬件]
    PROBE -.->|blanket impl| BITBANG[BitbangJtag]
    BITBANG --> HW
```

- **Layer 0：`JtagProbe` / `BitbangJtag`**：`JtagProbe::run_batch` 执行 `JtagBatch`；`BitbangJtag` 提供逐位 `shift`/`flush`/`captured`，由 blanket impl 负责 TAP 状态跟踪。
- **扫描链层：`JtagChain`**：它负责测量/校验扫描链、计算 `ChainParams`（`irpre`、`irpost`、`drpre`、`drpost`、`irlen`），并在多 TAP 链里选择目标 TAP。`JtagChainState` 会缓存扫描链、IDCODE、当前 TAP 状态和已加载的 IR，避免每次操作都重新扫描。

`JtagBatch` 的操作类型同样很少：

```rust
pub enum JtagOp {
    EnterState(TapState),
    Exchange { data: BitSequence, capture: bool },
    ClockTck { count: u32 },
}
```

`TapState::path_to` 是一张完整的 TAP 状态迁移表，驱动必须按这张表走，不能从 TMS 位序列里“猜”意图。批量层还允许两个优化：调用方丢弃的捕获结果可以跳过 capture；一次 `Exchange` 的最后一位可以合并进后面的 `EnterState`。

##### 3.2.3 cJTAG

cJTAG 是 IEEE 1149.7 的两线 JTAG（TMSC/TCKC），对目标来说仍然是 JTAG，只是探针负责把 JTAG 操作翻译成 OScan1 序列。

- **J-Link**：`probe-rs/src/probe/jlink/cjtag.rs` 实现 `CJtag`，通过 `CJtagConfig` 命令配置；根据 `CjtagActivation` 选择 Long 或 Short 的 OAC/CP 序列。
- **XDS110**：`probe-rs/src/probe/xds110/cjtag.rs` 实现 OScan1 Long 激活；`select_protocol` 先接受 `WireProtocol`，真正进入 `attach()` → `cjtag_attach()` 时若为 `Short` 则返回 `UnsupportedProtocol`。

其它探针会在 `select_protocol` 直接拒绝 cJTAG。cJTAG 的复杂点在“激活序列”和“探针固件支持”，不在上层协议；所以它被完全关在驱动内部。

##### 3.2.4 SWJ 序列与引脚

在 ARM 目标上，SWD 和 JTAG 共用 SWJ-DP 引脚。如果上一次会话把探针留在 SWD 模式，JTAG 的 TAP 可能不在 TDO 上；因此 `Probe::attach_to_unspecified` 会先尝试发 SWD→JTAG 切换序列：

```rust
wire.swj_sequence(&BitSequence::from_u64(51, (1 << 51) - 1))?; // 线复位
wire.swj_sequence(&BitSequence::from_u64(16, 0xE73C))?;
wire.swj_sequence(&BitSequence::from_u64(6, 0x3F))?;
```

这段逻辑在 `switch_swd_to_jtag` 里，通过 `DebugPortWire` 抽象发送，因此不依赖具体探针。`DebugPortWire` 还提供 `jtag_sequence`、`configure_jtag`、`swj_pins`、`target_reset*`，是“attach 序列”和“具体探针”之间的薄适配层。

#### 3.3 批量事务、队列与性能设计

probe-rs 的性能关键不是“某个探针特别快”，而是**把多次小操作合并成一次探针往返**。

##### 3.3.1 Batch 与延迟结果

`Batch<Op, E>` 是通用的批处理容器：

- 操作先被追加到 batch；
- 读操作返回 `Handle<T>`，而不是立刻读值；
- 批量执行后，用 `Results` 把结果按 `Handle` 取回；
- 执行失败时，`BatchExecutionError` 保留“失败前已经成功的结果”和失败操作的下标；
- `consume`/`rewind` 支持部分重试：WAIT 之后跳过已成功的操作，或回退重新执行；
- **零开销跳过丢弃捕获（`HandleBlock`）**：`queue.rs` 用线程局部的 1024 槽 `AtomicBool` 块追踪被 `Drop` 掉的 `Handle<T>`，驱动只需用缓存局部的 `id.should_capture()` 判断即可跳过无需回传的 TDO/SWD 捕获。
- **旧版兼容别名**：历史上的 `Queue`、`ErasedQueue`、`DeferredResultIndex`、`DeferredResultSet` 仍作为 `#[deprecated]` 类型别名保留，分别指向 `Batch<JtagCommand, E>`、`ErasedBatch<JtagCommand>`、`Handle<CommandResult>`、`Results`。

对上层来说，代码仍然像“读一个值、写一个值”，但实际 USB/JTAG 往返次数大幅减少。

##### 3.3.2 SWD 的展开与重试

`SwdPort::run` 会把逻辑 batch 展开成物理 batch：

- 根据 `SwdSettings` 插入 idle 周期；
- 对 AP 读补 RDBUFF；
- 对 block read 做流水线：先发多个 AP 读，再用 RDBUFF 收尾；
- 对 WAIT 响应做指数退避重试，直到 `num_retries_after_wait`；
- 对 FAULT 响应清 overrun/sticky 后返回错误。

如果探针自己处理 WAIT（`handles_wait`），`SwdPort` 不再重试；如果探针自己处理 AP 流水线（`handles_ap_pipeline`），`SwdPort` 不再补 RDBUFF 和 idle。这让“聪明”的探针（如 CH347、部分 CMSIS-DAP 固件）可以发挥自己的能力，而简单探针仍能正确工作。

##### 3.3.3 JTAG 的批处理与缓存

JTAG 的性能杠杆主要是：

- **TAP 状态批量迁移**：把 `EnterState`、`Exchange`、`ClockTck` 合并成一个 batch，减少每次状态切换的往返；
- **扫描链缓存**：`JtagChainState` 缓存扫描链和 IDCODE，`select` 只计算 padding，不重复扫描；
- **IR 缓存**：`loaded_ir` 记录当前 IR 和 TAP 状态，避免重复加载相同的 IR；
- **跳过无用捕获**：调用方丢弃的 `Handle` 不要求探针捕获 TDO；
- **位合并**：最后一个 `Exchange` 位可以并入后续 `EnterState`，少一个时钟边界。

##### 3.3.4 探针相关的加速

| 探针 | 加速点 |
| --- | --- |
| CMSIS-DAP v2 | USB bulk、可配置 packet size/count，支持流水线批量传输；对存在固件丢包的探针，`loses_pipelined_replies` 会自动降级 `packet_count = 1`；TCP 模式采用 OpenOCD 兼容的 8 字节 `DAP\0` 帧头 |
| CMSIS-DAP v1 | HID 报文较小，通常比 v2 慢 |
| J-Link | 实现 `BitbangSwd`/`BitbangJtag`，经 blanket impl 将比特流打包进 J-Link USB bulk `swd_io`/`jtag_io` 命令，配合较高速率与 cJTAG 支持 |
| CH347 | 原生 `SwdProbe`（`handles_wait`、`handles_ap_pipeline`）、高速 USB 批量 |
| Glasgow | 原生 `SwdProbe`（COBS 帧 FPGA applet、`handles_wait`） |
| FTDI | MPSSE 硬件 SPI/JTAG 时序 |
| XVC | 受网络 RTT 影响，适合远程/FPGA 场景 |
| Linux gpiod/spidev | gpiod 逐位 bitbang、spidev 走原生 `SwdProbe` SPI 批量，受内核调度和总线速率限制，适合低成本/无探针场景 |

实际吞吐取决于探针、USB 拓扑、SWD/JTAG 时钟、目标等待状态和访问模式。probe-rs 提供 `probe-rs benchmark` 用于测量，而不是给出固定数字。

#### 3.4 探针选择、USB 拓扑与 target serial

##### 3.4.1 选择器

`DebugProbeSelector` 支持两类地址：

| 形式 | 含义 |
| --- | --- |
| `VID:PID` | 按 USB VID/PID 选择 |
| `VID:PID-INTERFACE` | 指定 USB 接口号（复合设备） |
| `VID:PID:SERIAL` | 指定序列号 |
| `VID:PID-INTERFACE:SERIAL` | 同时指定接口和序列号 |
| `usb://...` | 显式 USB scheme |
| `tcp://DRIVER@ADDRESS` | 协议层已解析的 TCP 选择器（见下文现状说明） |
| `0:0:...` | 合成探针（Linux GPIO/SPI、CMSIS-DAP TCP、XVC） |

常见例子：

```bash
probe-rs list
probe-rs info --probe 0483:3748
probe-rs info --probe 0483:3748:ABC123
probe-rs info --probe 0483:3748-1
probe-rs info --probe 0000:0001:192.168.1.50:4441   # CMSIS-DAP TCP
probe-rs info --probe 0000:0000:192.168.1.123:2542  # XVC
probe-rs info --probe 0:0:gpiochip1,swclk=26,swdio=25,srst=38
probe-rs info --probe 0:0:/dev/spidev0.0
```

CMSIS-DAP TCP 使用占位 VID/PID `0000:0001`，地址放在“序列号”部分；XVC 使用 `0000:0000`，默认端口 2542；CMSIS-DAP TCP 默认端口 4441。两者都无法像 USB 设备那样自动枚举，必须显式选择。需要注意的是，`DebugProbeSelector::Tcp(TcpAddress)` 与 `ProbeTransport::Tcp` 已在 `selector.rs`、`probe.rs` 和 RPC 协议层完成解析与透传，但目前**尚无任何内置或插件驱动消费 `DebugProbeSelector::Tcp`**——CMSIS-DAP TCP 和 XVC 仍通过 `DebugProbeSelector::Usb` 匹配上述占位 VID:PID，因此现阶段应继续使用 `0000:0001:...` / `0000:0000:...` 形式。

##### 3.4.2 Lister 与 USB 拓扑

`AllProbesLister` 遍历 `DRIVERS`，把每个工厂的 `list_probes_filtered` 结果合并，然后做两件事：

1. **按设备分组**：同一个物理设备的多个接口（例如 CMSIS-DAP v1 HID 和 v2 bulk）会被排在一起；
2. **决定默认探针**：只有所有条目都属于同一设备时，`default_probe_index` 才返回第一个；否则要求用户显式选择。

这解决了一个常见问题：一个复合设备可能被多个驱动/多个接口列出，直接取第一个可能选错接口。`usb_location`（bus + device address）用于区分“同 VID/PID、无序列号”的多个相同探针；它不进入选择器字符串，只在枚举时使用。

Linux 上还会检查 USB 设备节点的读写权限：`usb_probe_accessibility` 用 `access(2)` 检查 `/dev/bus/usb/...`，权限不足时仍列出探针，但标记为 `PermissionDenied`，而不是简单地说“找不到”。这对 udev 规则排查很有用。

##### 3.4.3 每探针配置

`probe-rs-tools` 的 `ConfiguredLister` 在 `AllProbesLister` 外面包了一层 `ProbeConfigs`，按选择器匹配每探针配置：

```toml
[probes."0403:6010-1"]
speed = 4000
protocol = "swd"
reset_line_connected = true

[probes."0403:6010".driver]
type = "ftdi"
uart = "b"
uart_reset = "esp"

[probes."1a86:55dd".driver]
type = "ch347"
reset_pin = "trst"
```

配置项包括速度、协议、复位线是否连接、驱动专属配置（FTDI/CH347）和 target serial 设置。命令行显式参数优先于配置，配置优先于环境变量/默认值。

##### 3.4.4 target serial

`TargetSerial` 是“探针到目标”的串口，不是调试接口，也不是 RTT：

```rust
pub trait TargetSerial: Send + Sync + fmt::Debug {
    fn default_settings(&self) -> SerialSettings;
    fn open(&mut self, settings: &SerialSettings) -> Result<(), TargetSerialError>;
    fn read(&self, buf: &mut [u8], timeout: Duration) -> Result<usize, TargetSerialError>;
    fn discard_input(&self) -> Result<(), TargetSerialError>;
    fn write(&self, data: &[u8]) -> Result<usize, TargetSerialError>;
}
```

- `DebugProbe::target_serial()` 在 attach 前取端口；取到后端口独立于探针和会话，可以单独打开/关闭。
- `HostSerialPort` 通过 VID/PID/序列号/接口过滤 USB 串口，支持 `SerialSettings`（baud、DTR、RTS）和 `discard_input`（丢弃上一次启动的残留输出）。
- 原生提供 target serial 的驱动目前是 **FTDI**（UART 通道）和 **ESP USB-JTAG**（芯片内置 USB 串口）。
- tools 还可以通过 `[probes...serial]` 把 target serial 替换成任意 USB 串口或 OS 串口（`usb = "VID:PID"` 或 `port = "COM7"`），或设置 `enabled = false` 关闭。
- `probe-rs run`/`attach` 会自动打开它，并把数据并入 `TargetOutput`，与 RTT、半主机输出并列显示。

#### 3.5 插件探针：ESP USB-JTAG 与 Linux

##### 3.5.1 ESP USB-JTAG

`probe-rs-espressif` 的 `EspUsbJtagFactory` 注册一个 USB JTAG 探针：

- 只支持 JTAG，不支持 SWD；
- 提供 RISC-V 和 Xtensa 接口，不提供 ARM；
- `target_serial()` 返回芯片内置 USB 串口（`HostSerialPort`）；
- 没有外部复位线，`target_reset_assert/deassert` 通过芯片内部逻辑完成；
- 通过 `plugin::register_plugin` 与 ESP 目标、IDF 镜像格式、厂商检测一起注册。

它证明了“新探针不需要改核心库”：只要实现 `DebugProbe`，以及 `BitbangJtag`/`JtagChainAccess`（或直接 `JtagProbe`），再在插件里注册即可。

##### 3.5.2 Linux gpiod

`LinuxGpiod` 用 Linux GPIO 字符设备 bit-bang SWD：

- 选择器：`0:0:<gpiochip>,swclk=<offset>,swdio=<offset>[,srst=<offset>]`；
- 实现 `BitbangSwd`，由 blanket impl 提供 `SwdProbe`；
- 只支持 SWD 和 ARM；
- `srst` 可选，没有则复位操作返回 `CommandNotSupportedByProbe`；
- 只依赖 `gpiocdev`，不依赖 USB 探针。

##### 3.5.3 Linux spidev

`LinuxSpidevSwdProbe` 用 SPI 模拟 SWD：

- 选择器：`0:0:/dev/spidev0.0`；
- 通过 MOSI/MISO 短接（串联电阻）把 SPI 当作 SWDIO；
- 实现 `SwdProbe` 的批量接口，而不是逐位 `BitbangSwd`；
- 只支持 SWD 和 ARM，没有复位线；
- 出于安全，`probe-rs list` 只暴露显式的 `/dev/spidev_swd*` udev 链接，不会尝试系统上所有 SPI 设备。

##### 3.5.4 为什么做成插件

- **依赖隔离**：`gpiocdev`、`spidev` 只留在 `probe-rs-linux`，`espflash` 也仅出现在 `probe-rs-espressif`（及 `probe-rs-tools`），不污染 `probe-rs` 核心库；
- **条件编译**：Linux 插件只在 Linux 上注册；
- **可裁剪**：不用 ESP/Linux 的用户不会链接这些代码；
- **统一抽象**：插件探针和内置探针走同一套 `DebugProbe`/`ProbeFactory`，上层不需要特判。

#### 3.6 本章小结

- 探针层是 probe-rs 的硬件边界：`ProbeFactory` 发现/打开，`DebugProbe` 定义能力，`Probe` 管理 attached 状态。
- SWD 和 JTAG 都采用“两层”设计：驱动只实现线级批量，`SwdPort`/`JtagChain` 负责 ADIv5、TAP、扫描链等协议规则；cJTAG 被完全封装在 J-Link/XDS110 驱动里。
- 性能主要来自批处理：`Batch` + `Handle` 延迟结果、AP 流水线、WAIT 退避、扫描链/IR 缓存，以及探针自身的批量能力。
- 选择器、`Lister`、USB 分组、权限检查和每探针配置共同处理“多探针、复合设备、TCP/GPIO/SPI 合成探针”的复杂性。
- target serial 是独立链路，FTDI 和 ESP USB-JTAG 原生支持，tools 也可以替换成任意主机串口。
- 插件探针（ESP、Linux）说明这套抽象足够开放：新增探针只需要实现 trait 并注册，不需要修改核心库。

这些设计的代价是：驱动需要理解 `SwdProbe`/`JtagProbe` 的批量契约，`DebugProbe` 的可选方法较多，不同探针的能力差异最终会以 `UnsupportedProtocol`/`InterfaceNotAvailable` 的形式暴露给用户。下一章将进入架构层，看 ARM、RISC-V、Xtensa 如何在这些线级操作之上建立各自的调试接口。

### 第 4 章 架构支持与调试序列

#### 4.1 ARM：DP/AP、CoreSight、Cortex-M/A/R

ARM 的调试访问是一条清晰的链：

```mermaid
flowchart TB
    PROBE[探针<br/>SWD / JTAG / cJTAG] --> SWJ[SwdPort / JtagChain]
    SWJ --> DAP[DapAccess<br/>原始 DP/AP 寄存器访问]
    DAP --> DP[Debug Port<br/>DPv0 / DPv1 / DPv2 / DPv3]
    DP --> AP[AP 选择<br/>APv1 编号 / APv2 地址]
    AP --> MEM[Memory-AP<br/>CSW / TAR / DRW]
    MEM --> RAM[目标内存 / 外设]
    MEM --> ROM[CoreSight ROM table]
    ROM --> COMP[SCS / DWT / ITM / TPIU / SWO / TMC / ETM / ETB]
    ROM --> CORE[Cortex-M / Cortex-A / Cortex-R]
```

##### 4.1.1 DP：Debug Port

DP 是 ARM 调试访问的入口。probe-rs 用三个层次来描述它：

| 层次 | 类型 | 职责 |
| --- | --- | --- |
| **原始访问** | `DapAccess` | `read_raw_dp_register` / `write_raw_dp_register` 与批量 `access_raw_ap_registers`，负责 bank 切换和 AP 选择 |
| **类型化访问** | `DpAccess` + `DpRegister` | 把寄存器定义成带 `VERSION`/`ADDRESS`/`NAME` 元数据的强类型包装（注：当前 `DpAccess` blanket impl 并不在读写时自动校验 `R::VERSION`） |
| **寄存器类型** | `DPIDR`、`DPIDR1`、`Ctrl`（CTRL/STAT）、`SelectV1`/`SelectV3`/`Select1`、`Abort`、`TARGETID`、`DLPIDR`、`BASEPTR0`/`BASEPTR1`、`RdBuff` | 提供位字段的强类型访问 |

DP 地址有 `Default`（单 DP）和 `Multidrop(u32)`（SWDv2 / DPv2 的 multidrop `TARGETSEL`）两种。需要注意的是，`dp/mod.rs` 中**没有 `TARGETSEL` 的 `DpRegister` 结构体**——因为 `TARGETSEL` 写操作不返回 ACK，probe-rs 在 `arm/sequences.rs` 中直接通过 `swj_sequence` 按位发送。`DebugPortVersion` 共 5 个变体：

| 版本 | 对应 | 说明 |
| --- | --- | --- |
| `DPv0` | 极少见 | 无 DPIDR |
| `DPv1` | 大多数 Cortex-M | 经典 ADIv5 |
| `DPv2` | RP2040 等 | ADIv5.2 / SWDv2，引入 multidrop `TARGETSEL`、`TARGETID`、`DLPIDR` |
| `DPv3` | ADIv6 设备 | 引入 `DPIDR1`、`SelectV3`/`Select1`、`BASEPTR0`/`BASEPTR1`、`Ctrl::errmode` 与更宽的 banked DP 寄存器 |
| `Unsupported(u8)` | 未知/不支持版本 | 显式保留原始版本号以便诊断报错 |

`CTRL/STAT` 是最关键的 DP 寄存器：`CDBGPWRUPREQ`/`CDBGPWRUPACK`（调试域上电）、`CDBGRSTREQ`/`CDBGRSTACK`（调试域复位）、`TRNCNT`/`MASKLANE`（pushed 操作）等。`SELECT` 负责 bank 切换和 AP 选择；`ABORT` 清除 sticky 错误。

##### 4.1.2 AP：Access Port

AP 是 DP 后面的“端口”，分两类：

```rust
pub enum AccessPort {
    MemoryAp(memory_ap::MemoryAp),
    Other(GenericAp),
}
```

AP 地址分两个版本：

- **APv1**（ADIv5）：`ApAddress::V1(u8)`，0–255 的编号，靠 `SELECT.APSEL` 选择；
- **APv2**（ADIv6）：`ApAddress::V2(ApV2Address)`，是 DP 根内存空间里的基地址，寄存器变成内存映射。

`FullyQualifiedApAddress { dp, ap }` 把“哪个 DP 的哪个 AP”编码成一个值，供整个核心库传递。

`MemoryAp` 是最常用的 AP，核心寄存器是：

- `CSW`：控制传输（Size、AddrInc、DeviceEn）；
- `TAR`：目标地址（64 位地址扩展配有 `TAR2`）；
- `DRW`：数据读写窗口；
- 另有 `BASE`/`BASE2`、`CFG`、`IDR`、`MBT`、`BD0–BD3` 等标准 MEM-AP 寄存器：APv1 与 APv2 均使用这套定义，差异在于寻址方式（`ap/registers.rs` 中统一编码为 `0xD00 | address_v1`，APv1 取低 8 位偏移，APv2 使用完整的 `0xD00` 内存映射偏移）。
- 对于 ADIv6，还提供 `RootMemoryInterface`（`ap/v2/root_memory_interface.rs`），通过 `BASEPTR0`/`BASEPTR1` 和 `ApV2Address::root()` 访问 DP 根空间中的顶层 ROM table。

`MemoryAp` 按 AMBA 总线细分为多个变体（`AmbaAhb3`、`AmbaAhb5`、`AmbaAhb5Hprot`、`AmbaApb2Apb3`、`AmbaApb4Apb5`、`AmbaAxi3Axi4`、`AmbaAxi5`），因为不同总线的 CSW 数据宽度位（`DataSizeSetup`）和错误行为不同。块读写由 `read_ap_register_repeated` / `write_ap_register_repeated` 完成，底层落到 SWD 的 AP block 流水线或 JTAG 的 block 传输。

##### 4.1.3 `ArmDebugInterface` 与 `ArmCommunicationInterface`

`ArmDebugInterface` 是 ARM 探针侧的抽象：

```rust
pub trait ArmDebugInterface: DapAccess + SwdSequence + SwoAccess + Send {
    fn access_ports(&mut self, dp) -> Result<BTreeSet<FullyQualifiedApAddress>, ArmError>;
    fn memory_interface(&mut self, ap) -> Result<Box<dyn ArmMemoryInterface + '_>, ArmError>;
    fn select_debug_port(&mut self, dp) -> Result<(), ArmError>;
    // ...
}
```

`ArmCommunicationInterface` 是通用实现，内部通过 `DapTransport`（`SwdTransport` / `JtagTransport`）和 `DebugPortWire` 屏蔽底层传输差异：SWD 走 `SwdPort`，JTAG 走 `JtagChain` 上的 DAP 扫描。很多探针不直接实现 `ArmDebugInterface`，而是实现 `SwdProbe` 或 `JtagChainAccess`，由 `Probe::try_into_arm_debug_interface` 用 `ArmCommunicationInterface` 包一层。这让“新探针只要支持 SWD/JTAG 批量，就能先跑通 ARM”。

`ArmMemoryInterface` 是内存侧抽象，`ADIMemoryInterface` 是它的标准实现，负责 CSW/TAR/DRW 的维护、地址对齐和块访问，并包含两项重要性能设计：

- **批量 AP/内存操作**：`DapAccess::access_raw_ap_registers`、`ApBatch::access_ap` 与 `ArmMemoryInterface::execute_operations` 可把有依赖的 TAR/CSW/DRW 序列打包成极少的探针往返；
- **`MemoryAp` 状态缓存与 epoch 失效**：`take_memory_ap` / `store_memory_ap` / `memory_ap_epoch` 缓存已读取的 `IDR`/`CSW` 状态并在 DP 切换或复位时按 epoch 失效，避免每次 `memory_interface()` 都重复读寄存器。

##### 4.1.4 CoreSight ROM table 与组件

Memory-AP 的基地址通常指向 CoreSight 系统。probe-rs 递归解析 ROM table（ARCHID `0x0af7`），识别出各类组件：

| `PeripheralType` | 组件 | 作用 |
| --- | --- | --- |
| `Scs` | System Control Space | 内核系统控制寄存器（DHCSR、DEMCR、VTOR 等） |
| `Dwt` | Data Watchpoint and Trace | 数据观察点、周期计数器 |
| `Itm` | Instrumentation Trace Macrocell | ITM trace |
| `Tpiu` | Trace Port Interface Unit | 把 trace 打包输出 |
| `Swo` | Single Wire Output | SWO 单线输出 |
| `Tmc` | Trace Memory Controller | trace 缓冲 |
| `Etm` / `Etb` | Embedded Trace Macrocell / Buffer | 指令 trace |
| `TraceFunnel` | Trace Funnel | 合并多路 trace |

`get_arm_components` 递归收集这些组件；`read_chip_info_from_rom_table` 通过 JEP106 从 ROM table 读出厂商和部件号。trace sink（`Swo` / `Tpiu` / `TraceMemory`）也来自这套发现逻辑。

##### 4.1.5 Cortex-M / A / R

内核模型由 `CoreType` 区分：

| 内核族 | `CoreType` | 实现文件 |
| --- | --- | --- |
| Cortex-M0/M0+/M1 | `Armv6m` | `armv6m.rs` |
| Cortex-M3/M4/M7 | `Armv7m` / `Armv7em` | `armv7m.rs` |
| Cortex-M23/M33 | `Armv8m` | `armv8m.rs` |
| Cortex-A/R v7 | `Armv7a` / `Armv7r` | `armv7ar.rs` |
| Cortex-A v8 (AArch64) | `Armv8a` | `armv8a.rs` |

Cortex-M 系列共享 `cortex_m.rs` 的公共逻辑（DHCSR 状态机、DEMCR 调试使能、VTOR 向量表、断点/观察点）；A/R 系列用 `armv7ar.rs`/`armv8a.rs` 里的调试寄存器（DBGDSCR、DBGVCR、EDECR 等）。

`Core::create_state` 返回 `CombinedCoreState`，内部调用 `SpecificCoreState::from_core_type` 覆盖全部 10 种 `CoreType`（其中 `Armv7em` 与 `Armv7m` 共用 `CortexMState`，此外还包括 `RiscvCoreState` 与 `XtensaCoreState`）；`CombinedCoreState::attach_arm` 再按它构造具体的 `CoreInterface` 实现。上层只看到 `Core`，不知道下面是 M0 还是 A76。

#### 4.2 RISC-V：DTM、Debug Module、CSR

RISC-V 的模型和 ARM 不同：调试能力集中在 Debug Module 里，传输层用 DTM 抽象。

```mermaid
flowchart TB
    PROBE[探针<br/>JTAG / mem-AP / WCH-Link] --> DTM[DtmAccess]
    DTM --> DMI[DMI 总线]
    DMI --> DM[Debug Module]
    DM --> HART[hart]
    DM --> ABS[抽象命令 / progbuf]
    DM --> SBA[System Bus Access]
    ABS --> REG[寄存器 / CSR]
    SBA --> MEM[内存]
    DM --> TRIG[triggers]
```

##### 4.2.1 DTM：Debug Transport Module

`DtmAccess` 是传输抽象：

```rust
pub trait DtmAccess {
    fn schedule_read(&mut self, address: u64) -> Result<Handle<CommandResult>, RiscvError>;
    fn schedule_write(&mut self, address: u64, value: u32) -> ...;
    fn execute(&mut self) -> Result<(), RiscvError>;
    fn read_with_timeout(&mut self, address, timeout) -> ...;
    fn read_idcode(&mut self) -> Result<Option<u32>, DebugProbeError>;
    // ...
}
```

四种 DTM 实现覆盖四种物理形态：

| DTM | 传输 | 典型场景 |
| --- | --- | --- |
| `JtagDtm` | JTAG 扫描链 | 大多数 RISC-V 芯片 |
| `TunneledJtagDtm` | 厂商 JTAG tunnel（`RiscvJtagTunnel`） | 某些把 DMI 包在私有 IR 里的芯片 |
| `MemApDtm` | CoreSight Memory-AP | RP2350 这类“ARM DAP 后面挂 RISC-V” |
| `WlinkDtm` | WCH-Link 私有协议 | WCH 芯片 |

`RiscvInterfaceBuilder` 负责把 DTM 组装成 `RiscvCommunicationInterface`。这个“builder + state”设计让 RISC-V 接口状态（DMI 队列、结果缓存）能在多次 attach 之间复用。

##### 4.2.2 Debug Module

`RiscvCommunicationInterface` 直接操作 Debug Module 的寄存器（`dmcontrol`、`dmstatus`、`abstractcs`、`data`、`progbuf`）。它支持：

- **三种内存访问路径（`MemoryAccessMethod`）**：区分 `ProgramBuffer`、`SystemBus`（SBA）与 `AbstractCommand`。当 `progbufsize != 0` 时默认优先用 `ProgramBuffer`，不支持时回退或由目标按地址区域覆盖为 `SystemBus`/`AbstractCommand`；寄存器/CSR 访问则优先尝试抽象命令（`AccessRegister`），失败时再回退到 `progbuf`。抽象命令错误由 `AbstractCommandErrorKind` 区分（Busy、NotSupported、Exception、HaltResume、Bus、Other）。
- **`progbuf` 缓存与强制机器模式**：`progbuf_cache` 缓存已写入的 `progbuf` 指令片段，避免重复下发相同序列；`force_machine_mode_progbuf` 用于处理 SiFive FU740 等需要强制 M-mode 执行 `progbuf` 的目标。
- **Cache 一致性（`CacheSync`）**：对于 DM 系统总线主控与核 Cache 不一致的目标，`CacheSync` trait 在 SBA 读前执行写回（writeback）、在 SBA 写后执行失效（invalidate）。
- **triggers**：硬件断点用 mcontrol/mcontrol6（`tdata1`/`tdata2`）；RV32 和 RV64 的 trigger type 位位置不同，`XlenMode` 负责打包/解包。
- **hart 与动态 ISA/XLEN 探测**：`select_hart` 选择 hart；`HartIsa::from_misa` 可动态识别 XLEN 与扩展（RV32E、FPU、C）；`Xlen32`/`Xlen64` 标记类型统一了 XLEN 相关差异（寄存器宽度、寄存器文件、断点地址校验）。
- **CSR 与寄存器文件**：`registers.rs`/`registers64.rs` 定义 GPR、CSR，RV32E 和带 FPU 的寄存器文件分别处理。

RISC-V 调试规范有 0.13 和 1.0 两个版本，接口代码同时兼容，`RiscvError` 里保留了对不支持 DTM/DM 版本、CSR 地址、progbuf 大小等的错误区分。

#### 4.3 Xtensa：XDM、寄存器与指令编码

Xtensa 用的是 Espressif/Cadence 的 Nexus 风格 XDM（Xtensa Debug Module）。

```mermaid
flowchart TB
    PROBE[JTAG] --> XDM[XDM<br/>Nexus 寄存器]
    XDM --> NAR[NAR 选寄存器]
    XDM --> NDR[NDR 读写]
    XDM --> DIR[DIR0 / DIR0EXEC 执行指令]
    XDM --> DSR[DSR / DDR 状态数据]
    XDM --> REG[寄存器 / 寄存器缓存]
```

##### 4.3.1 XDM 访问

`xdm.rs` 是底层访问层，通过 JTAG 的 IR 指令（`NAR`、`NDR`、`PowerControl`、`PowerStatus`、`Idcode`）操作 XDM：

- `NAR`（Nexus Address Register）选择要访问的寄存器（如 `OCDID`、`DCRSET`/`DCRCLR`、`DSR`、`DDR`）；
- `NDR`（Nexus Data Register）读写数据；
- `DIR0`/`DIR0EXEC`（Debug Instruction Register）注入并执行指令；
- `PowerControl`/`PowerStatus` 控制调试域上电。

指令执行有 idle 时钟（`MIN_EXEC_IDLE_CYCLES`/`MAX_EXEC_IDLE_CYCLES`）处理“上一指令还在执行”的状态。

##### 4.3.2 寄存器缓存与窗口寄存器

`XtensaCommunicationInterface` 处理两个 Xtensa 特有的复杂性：

- **Debug Level**：调试异常可以配置在 L2–L7，PC/PS 分别存在 `EpcN`/`EpsN`，需要按 level 选择正确的寄存器；
- **窗口寄存器文件与 `RegisterCache`**：Xtensa 是 windowed ABI，逻辑窗口与物理寄存器之间的旋转由 `WindowProperties`（`has_windowed_registers`、`num_aregs`、`window_regs`、`rotw_rotates`）配合 `ROTW`/`WindowBase` 管理；而 `register_cache.rs` 的职责是缓存寄存器值（`original_value`/`current_value`/`dirty` 及延迟的 `Handle<CommandResult>`），既避免重复 JTAG 读取，也负责在 XDM 注入指令借用 `SCRATCH_REGISTER` 前后保存并恢复被覆盖的寄存器。

`XtensaCoreState` 还记录 `pc_written`（是否刚写过 PC，避免 resume 时重复推进）和 `current_instruction`。

##### 4.3.3 指令编码与断点/单步识别

`xtensa/arch/instruction` 的职责是 **24 位指令编码器**（`Instruction::encode_bytes` → `InstructionEncoding::Narrow(u32)`），用于把读写寄存器、访存、旋转窗口等指令编码后注入 XDM 的 `DIR0`/`DIR0EXEC`，而不是通用反汇编/解码器。针对单步、半主机和断点跳过，probe-rs 的实际做法是：

- **单步与半主机**：`xtensa/mod.rs` 的 `current_instruction()` 读取 PC 处 3 字节内存，与编译期编码好的常量 `SEMI_BREAK`（`Break(1, 14)`）和 `WAITI`（掩码 `0xFFF0FF`）比对，分别触发半主机分发和 `waiti` 特殊单步；
- **断点后 PC 前进**：`skip_breakpoint` 直接读取硬件 `DebugCause` 标志位——`break_instruction()` 推进 +3 字节、`break_n_instruction()` 推进 +2 字节，无需对任意指令做长度解码。

即便如此，Xtensa 仍是三种架构中对“通过 XDM 注入指令来完成日常调试操作”依赖最深的架构。

#### 4.4 调试序列（sequences）的作用与厂商差异

三种架构都有对应的 sequence trait：

- `ArmDebugSequence`
- `RiscvDebugSequence`
- `XtensaDebugSequence`

`Target.debug_sequence` 用 `DebugSequence` 枚举持有其中之一。它们解决同一个问题：**同一架构下，不同厂商的芯片在“连接后要做什么、怎么复位、怎么解锁、内存映射从哪来”上完全不同。**

##### 4.4.1 ARM 的序列钩子

`ArmDebugSequence` 的方法大多直接对应 CMSIS-Pack 的 debug description：

| 钩子 | 对应 CMSIS-Pack 函数 | 作用 |
| --- | --- | --- |
| `debug_port_setup` / `debug_port_start` / `debug_port_connect` / `debug_port_stop` | `DebugPortSetup` / `DebugPortStart` / `DebugPortStop` | 建立 DP 连接、上电、SWD/JTAG 切换、dormant/alert 与断开 |
| `debug_device_unlock` | `DebugDeviceUnlock` | 解锁芯片（受 `Permissions` 控制，可能触发擦除） |
| `debug_core_start` | `DebugCoreStart` | 使能内核调试 |
| `reset_system` | `ResetSystem` | 发起系统复位 |
| `reset_hardware_assert` / `deassert` | `ResetHardwareAssert` / `ResetHardwareDeassert` | 复位线控制（connect-under-reset） |
| `reset_catch_set` / `clear` | `ResetCatchSet` / `ResetCatchClear` | 复位后停在第一条指令 |
| `recover_support_start` | `RecoverSupportStart` | 低功耗丢连接后的恢复 |
| `debug_core_stop` | `DebugCoreStop` | 断开调试 |
| `trace_start` | `TraceStart` | 配置 SWO/TPIU/TMC 前的厂商特定引脚与时钟使能 |
| `allowed_access_ports` | — | 限制允许枚举/访问的 AP 列表 |
| `detect_memory_map` | — | 运行时探测/修正内存映射 |
| `on_attach` | — | 内核 attach 前回调 |
| `prepare_loading_to_ram` / `prepare_running_on_ram` | — | RAM 启动镜像写入与运行前准备 |
| `debug_erase_sequence` / `debug_flash_sequence` / `flash_compare` | — | host-side 擦除/烧录/校验 |

默认实现是 `DefaultArmSequence`；厂商在 `vendor/*/sequences` 里覆盖需要的钩子，例如 ST 的 STM32H7/N6、NXP 的 MCX、TI 的 ICEPick/CC23xx-CC27xx、Infineon 的 PSoC C3 / PSoC Edge / XMC / TLE、Nordic 的 nRF52/53/54、Raspberry Pi 的 RP2040/RP235x 等。

##### 4.4.2 RISC-V / Xtensa 的序列钩子

两者接口更薄，主要围绕连接、复位、半主机、烧录：

| 概念 | RISC-V | Xtensa |
| --- | --- | --- |
| 连接后 | `on_connect` | `on_connect` |
| 停止时 | `on_halt` | `on_halt` |
| 复位后停住 | `reset_catch_set` / `reset_catch_clear`（`resethaltreq`）及 `reset_system_and_halt` | `reset_system_and_halt` |
| 内存映射 | `detect_memory_map` | `detect_memory_map` |
| RAM 运行准备 | `prepare_loading_to_ram` / `prepare_running_on_ram` | 同名 |
| host-side flash | `debug_flash_sequence` | `debug_flash_sequence` |
| flash compare | `flash_compare` | `flash_compare` |
| 半主机 | `on_unknown_semihosting_command` | `on_unknown_semihosting_command` |

##### 4.4.3 序列与厂商注册表的绑定方式

与直觉相反，**`probe-rs-target` 的 `ChipFamily`/`Chip` YAML 中并不存储调试序列字段，`target-gen` 也不会从 CMSIS-Pack 解析 debug description**。实际的绑定发生在运行时构造 `Target::new()` 时：调用 `crate::vendor::try_create_debug_sequence(chip)`，按顺序遍历已注册的 22 个内置 `Vendor`（及 `probe-rs-espressif` 等插件通过 `register_vendor` 插入队首的厂商），由各厂商的 Rust 代码按 `chip.name` 匹配并返回对应的 `*DebugSequence`；若无厂商命中，则回退到 `DefaultArmSequence` / `DefaultRiscvSequence` / `DefaultXtensaSequence`。这样：

- 架构层（`architecture/`）与目标数据层（`probe-rs-target`）都无需硬编码“STM32H7 的复位流程”或“Infineon PSoC C3 / Edge 的解锁流程”；
- 绝大多数标准芯片只需要提供目标 YAML 即可直接复用默认序列或既有厂商前缀匹配；只有需要特殊解锁/复位/烧录行为时才在 `vendor/` 或插件中补写 Rust 序列；
- host-side flashing（`debug_flash_sequence`）和 flash compare（`flash_compare`）也让“不适合在目标 RAM 跑 FLM 算法”的芯片有另一条烧录路径。

#### 4.5 多架构统一的边界与代价

三种架构最终都收敛到 `CoreInterface` 和 `MemoryInterface`，`Session` 用一个 `ArchitectureInterface` 枚举分派：

```rust
enum ArchitectureInterface {
    Arm(Box<dyn ArmDebugInterface>),
    ArmWithRiscv { arm, riscv_mem_ap_cores },  // RP2350 这类 ARM DAP + RISC-V mem-AP
    Jtag(Probe, Vec<JtagInterface>),          // RISC-V / Xtensa
}
```

统一的代价体现在几个地方：

- **寄存器模型不同**：ARM 是 `DHCSR`/`DBGDSCR`，RISC-V 是 DMI 寄存器 + CSR，Xtensa 是 Nexus 寄存器 + 窗口缓存；`CoreInterface::registers()` 返回的是各自静态寄存器文件。
- **断点模型不同**：ARM-M 用 FPB 内存映射寄存器，A/R 用调试寄存器，RISC-V 用 triggers（mcontrol/mcontrol6），Xtensa 用 IBreakA。
- **复位/停止不同**：ARM 走 DP 的 debug request + reset catch，RISC-V 走 `dmcontrol` 的 `resethaltreq`，Xtensa 走 DCR + debug level。
- **半主机检测不同**：ARM 是 `BKPT 0xAB`，RISC-V 是三指令序列，Xtensa 是 `break`；三段检测逻辑各写一份。
- **错误模型不同**：`Error` 有 `Arm`/`Riscv`/`Xtensa` 三个变体，底层错误各自定义后向上转换。
- **动态分发开销**：每个 `Core` 里是一个 `Box<dyn CoreInterface>`，调用经虚函数分发。
- **架构覆盖面**：目前只有 ARM、RISC-V、Xtensa；MIPS、ARC 等不在支持范围。

还有一个硬约束：`Target::architecture()` 与 `ChipFamily::validate()` 都严格禁止同一个 `Chip` 变体内混用不同架构的核。以 RP235x 为例，`RP235x.yaml` 定义了**两个独立变体**：`RP235x`（两个 `armv8m` 核）和 `RP235x_riscv`（两个 `riscv` 核，通过 `mem_ap: !v2 0xa000` 访问）；`ArchitectureInterface::ArmWithRiscv` 是为后者这种“全 RISC-V 核挂在 ARM DAP 的 mem-AP 后面”准备的传输组合，而不是对 `Target::architecture()` 同架构约束的例外。这也解释了为什么真正异构多核（同一变体同时操作 ARM 与 RISC-V 核）目前仍受限。

#### 4.6 本章小结

- ARM 的调试链是 DP → AP → Memory-AP → ROM table → 组件/内核，`DapAccess`/`DpAccess`/`ApAccess` 与 `DapTransport`/`ADIMemoryInterface`（含批量操作与 `MemoryAp` epoch 缓存）覆盖 ADIv5/ADIv6 差异。
- RISC-V 把物理传输收敛到 4 种 `DtmAccess`，Debug Module 提供 `ProgramBuffer`/`SystemBus`/`AbstractCommand` 三种访存路径、triggers、`CacheSync` 与 hart/XLEN 管理。
- Xtensa 通过 Nexus XDM 访问，靠 `WindowProperties` + `RegisterCache` 与 24 位指令编码器（注入 `DIR0`/`DIR0EXEC`）完成日常寄存器读写与 `waiti`/半主机处理。
- 三种 `*DebugSequence` trait 是厂商扩展点，由 `Target::new()` 通过 `Vendor` 注册表按芯片名动态匹配绑定，而不是写入 YAML。
- 统一的 `CoreInterface`/`MemoryInterface` 让上层共享烧录、RTT、DAP、GDB，但寄存器、断点、复位、半主机、错误模型仍是每架构一套实现。

下一章进入目标描述体系，看这些架构信息如何被编码进 YAML、如何在构建期变成 bincode，以及 `Registry` 如何把它们变成可用的 `Target`。

### 第 5 章 目标描述与注册表

#### 5.1 YAML schema

`probe-rs-target` 只定义数据结构，不依赖 `probe-rs` 本身。核心类型是 `ChipFamily`：

```yaml
name: STM32F4 Series
manufacturer:
  id: 0x20          # JEP106
  cc: 0x0
generated_from_pack: true
pack_file_release: "2.17.1"
variants: [ ... ]           # Chip
flash_algorithms: [ ... ]   # RawFlashAlgorithm
chip_detection: [ ... ]     # 可选
```

##### 5.1.1 `ChipFamily`

| 字段 | 作用 |
| --- | --- |
| `name` | 系列名，如 `STM32F4`、`nRF52` |
| `manufacturer` | JEP106 厂商码，用于 ROM table 自动识别 |
| `variants` | 该系列下的所有 `Chip` |
| `flash_algorithms` | 系列共享的 FLM 算法池，芯片按名字引用 |
| `chip_detection` | 厂商私有的自动识别规则 |
| `generated_from_pack` / `pack_file_release` | 生成来源与 pack 版本，便于追踪 |
| `source` | `Generic` / `BuiltIn` / `External`，仅用于诊断，不参与序列化 |

`ChipFamily::validate()` 是 schema 的“第二道防线”，会拒绝：

- 重复的芯片名；
- 引用了不存在的 Flash 算法；
- 没有任何 core 的芯片；
- 同一芯片混用不同架构的 core；
- 缺少 `debug_base` 的 `Armv7a`/`Armv7r`/`Armv8a`，或缺少 `cti_base` 的 `Armv8a`；
- Xtensa `debug_level` 超出 `2..=7`；
- core 与 `core_access_options` 类型不匹配；
- 内存端口名与 core/其他端口重名，或内存区域引用了不存在的 core/memory port（或 `cores` 为空）；
- 空内存映射（非 Generic）；
- 越界/不落在 RAM 内的 RTT 扫描区域。
- （注：运行时调用 `Registry::add_target_family` 时还会额外校验 `default_binary_format` 是否已注册到 `ImageFormat`。）

##### 5.1.2 `Chip`

```rust
pub struct Chip {
    pub name: String,
    pub part: Option<u16>,
    pub svd: Option<String>,
    pub documentation: HashMap<String, String>,
    pub package_variants: Vec<String>,
    pub cores: Vec<Core>,
    pub memory_ports: Vec<MemoryPort>,
    pub memory_map: Vec<MemoryRegion>,
    pub flash_algorithms: Vec<String>,
    pub rtt_scan_ranges: Option<Vec<Range<u64>>>,
    pub jtag: Option<Jtag>,
    pub default_binary_format: Option<String>,
    pub skip_reset_on_ram_boot: bool,
}
```

`part` 是芯片 `PART` 寄存器值，配合 `manufacturer` 做 `ChipInfo` 匹配；`package_variants` 允许 `nRF52832_xxAA`、`nRF52832_xxAB` 这种同 die 不同封装共用一份描述；`rtt_scan_ranges` 用于限制 RTT 扫描范围，避免在大 RAM 芯片上全量扫描。

##### 5.1.3 `Core` 与 `CoreAccessOptions`

```rust
pub struct Core {
    pub name: String,
    pub core_type: CoreType,
    pub core_access_options: CoreAccessOptions,
}
```

`CoreAccessOptions` 按架构分三种：

| 架构 | 选项 | 关键字段 |
| --- | --- | --- |
| ARM | `ArmCoreAccessOptions` | `ap`（APv1 编号或 APv2 地址）、`targetsel`、`debug_base`、`cti_base`、`jtag_tap` |
| RISC-V | `RiscvCoreAccessOptions` | `hart_id`、`jtag_tap`、`mem_ap`（RP235x 这类 mem-AP DTM）、`memory_access` 覆盖 |
| Xtensa | `XtensaCoreAccessOptions` | `jtag_tap`、`debug_level`、`hw_breakpoint_num`、FPU/窗口属性、`skip_bulk_write_status` |

`CoreType` 共 10 种：`Armv6m`、`Armv7a`、`Armv7r`、`Armv7m`、`Armv7em`、`Armv8a`、`Armv8m`、`Riscv`、`Riscv64`、`Xtensa`。`Architecture` 只有 ARM/RISC-V/Xtensa 三值，schema 校验会保证同一芯片内不混架构。

##### 5.1.4 内存与 Flash

`MemoryRegion` 是三选一：

```rust
pub enum MemoryRegion {
    Ram(RamRegion),
    Generic(GenericRegion),
    Nvm(NvmRegion),
}
```

三者共有 `range`、`cores`、`memory_ports`、`access`（read/write/execute/boot）；`RamRegion`/`NvmRegion` 还各有 `is_alias`。`is_alias` 的区域不会被“整片擦除”自动处理，但显式写入仍可命中；`memory_ports` 让不经过 core 的访问路径也能声明自己可达的区域。

`NvmRegion` 关联的 `FlashProperties` 决定布局：

| 字段 | 作用 |
| --- | --- |
| `address_range` | 该 Flash 的地址范围 |
| `page_size` | 编程页大小 |
| `erased_byte_value` | 擦除后的字节值（通常 0xFF） |
| `program_page_timeout` / `erase_sector_timeout` | 算法调用超时 |
| `sectors` | `SectorDescription { size, address }` 列表，支持同一 Flash 内不同扇区大小 |

`RawFlashAlgorithm` 是 FLM 的 YAML 表示，关键字段包括：

- `instructions`：算法机器码（YAML 里 base64，bincode 里直接字节）；
- `load_address` / `data_load_address` / `data_section_offset`：RAM 布局；
- `pc_init` / `pc_uninit` / `pc_program_page` / `pc_erase_sector` / `pc_erase_all` / `pc_verify` / `pc_blank_check` / `pc_read`：入口偏移；
- `vendor_functions`：`VendorFunc_*` 提取出的厂商入口（如 `Signatures_md5`）；
- `rtt_location` / `rtt_poll_interval`：算法通过 RTT 输出调试信息；
- `stack_size` / `stack_overflow_check`：栈配置；
- `transfer_encoding`：`Raw` 或 `Miniz` 压缩；
- `big_endian`：算法指令字节序；
- `cores`：哪些 core 可以跑这个算法。

##### 5.1.5 JTAG 与内存端口

`Jtag` 描述扫描链：

- `scan_chain`：`ScanChainElement { name, ir_len }` 列表；
- `force_scan_chain`：为 true 时跳过自动扫描，直接用描述（适合上电早期不响应 IDCODE 的 RISC-V）；
- `riscv_tunnel`：`RiscvJtagTunnel { ir_id, ir_width }`，把 RISC-V DMI 包在私有 JTAG IR 后面；
- `scan_mode`：`Jtag` / `Oscan1` / `Oscan1Short`。

`MemoryPort` 描述不经过 core 的 AP 访问路径：`name` + `ArmMemoryPortOptions { ap, targetsel }`。RTT 在 core 不可用时可以通过 memory port 读写。

#### 5.2 构建期 bincode 内嵌

`probe-rs/build.rs` 只做一件事：把 `targets/` 和可选的 `PROBE_RS_TARGETS_DIR` 编译成 bincode：

```rust
let dest_path = Path::new(&out_dir).join("targets.bincode");
probe_rs_target::process_targets(&source_paths, &dest_path);
```

`process_targets`（使用 `bincode` v2 标准编码）的流程：

1. 递归遍历目录（排序，保证可复现）；
2. 逐个 `yaml_serde::from_str::<ChipFamily>`；
3. bincode v2 序列化整个 `Vec<ChipFamily>` 并写入 `OUT_DIR/targets.bincode`；
4. 对产物做一次往返反序列化校验，失败直接 panic（避免发布坏目标库）。

运行时 `registry.rs` 用 `include_bytes!` 嵌入：

```rust
const BUILTIN_TARGETS: &[u8] = include_bytes!(concat!(env!("OUT_DIR"), "/targets.bincode"));
```

首次使用时 `LazyLock<RwLock<Vec<ChipFamily>>>` 解码一次；`Registry::from_builtin_families()` 克隆到自己的 `Vec`，再附加 6 个内置通用目标家族（`Generic ARMv6-M`、`Generic ARMv7-M`、`Generic ARMv7E-M`、`Generic ARMv8-M`、`Generic RISC-V`、`Generic RISC-V 64-bit`）。

这样做的收益：

- 运行时零 YAML 解析、零外部文件依赖；
- 目标库和二进制版本强绑定，不会出现“工具与目标文件不匹配”；
- `PROBE_RS_TARGETS_DIR` 允许在构建时追加私有目标。

代价是：更新目标要重新编译；运行时新增目标只能走 `Registry::add_target_family_from_yaml`。

#### 5.3 Registry 与运行时加载

`Registry` 是一个很薄的家族列表：

```rust
pub struct Registry {
    families: Vec<ChipFamily>,
}
```

它提供三类能力：

##### 5.3.1 按名字查找

`get_target_by_name(name)` 支持：

- 精确匹配；
- 前缀匹配（`match_name_prefix(pattern, name)`）：注册表型号/封装名（`pattern`，如 `STM32G081KBUx`、`nRF51822_xxAA`）中的小写 `x` 作为通配符，大小写不敏感地匹配用户输入的任意字符（`search_chips` 则反向传参，使用户输入中的 `x` 作为通配符）；
- 多处匹配时报 `ChipNotUnique` 并列出候选；
- 唯一前缀匹配会给出“建议使用完整名字”的 warning。

`search_chips` 和 `get_targets_by_family_name` 用于 CLI 的补全/搜索。

##### 5.3.2 按芯片信息查找

`get_target_by_chip_info(ChipInfo::Arm(ArmChipInfo { manufacturer, part }))`（`ChipInfo::Arm` 为元组变体）：

- 先用 JEP106 过滤 family；
- 再用 `part` 过滤 variant；
- 必须恰好一个匹配，否则 `ChipAutodetectFailed`。

这是 ARM ROM table 自动识别的最后一步。

##### 5.3.3 运行时追加/覆盖

- `add_target_family(family)` 会先 `validate()`，然后按名字大小写不敏感地移除旧 family，再 push 新的。这样外部 YAML 可以覆盖内置目标。
- `add_target_family_from_yaml(yaml)` 是它的字符串版本，CLI 的 `--chip-description-path` 等入口会用到。
- 插件通过 `add_builtin_target(family)` 直接向全局 `BUILTIN_TARGETS` 追加，随后新建的 `Registry` 就能看到。

`Target::new(family, chip)` 负责把静态描述变成运行时对象：

- 按 `chip.flash_algorithms` 名字从 family 的算法池里取 `RawFlashAlgorithm`；
- 如果算法覆盖的地址范围不在 `memory_map` 里，会合成一个 `is_alias` 的 NVM 区域（常见于 option bytes/OTP）；
- 填充 `Target` 的 `cores`、`memory_ports`、`memory_map`、`debug_sequence`、`rtt_scan_regions`、`jtag`、`default_format`、`skip_reset_on_ram_boot`。

`TargetSelector` 把“用户想连哪个芯片”抽象成三种：

| 形式 | 行为 |
| --- | --- |
| `Unspecified(name)` | 走 `Registry` 名字查找 |
| `Specified(Box<Target>)` | 直接使用调用方构造的 `Target` |
| `Auto` | 先 attach 到未知目标，再走自动识别 |

#### 5.4 芯片自动识别：IDCODE 与 magic

`TargetSelector::Auto` 的识别顺序在 `vendor::auto_determine_target` 里：

```text
探针固件信息 → ARM（ROM table/JEP106 + 厂商序列）→ RISC-V（IDCODE）→ Xtensa（IDCODE）
```

几个关键点：

- **尽力而为**：某个架构探测失败不会终止整个流程，只会尝试下一个；
- **ARM 先试 `DpAddress::Default`，再试 RP2040 的 multidrop `0x01002927`**，因为 RP2040 只能通过 multidrop 访问；
- **ARM 厂商序列**：某些芯片默认序列够不到（例如 JTAG router 后面），厂商可以提供 `try_create_arm_detection_sequence`，先用私有序列把链路打通；
- **RISC-V/Xtensa**：进入 debug mode，读 IDCODE，再交给各厂商的 `try_detect_riscv_chip`/`try_detect_xtensa_chip`；
- **探针侧信息**：WCH-Link 这类探针固件本身知道目标，`try_detect_chip_from_probe` 可以先行命中。

`probe-rs-target` 里的 `ChipDetectionMethod` 是这些厂商规则的声明式形式，目前包括：

| 方法 | 依赖 |
| --- | --- |
| `AtsamDsu` | Microchip DSU DID 寄存器 |
| `Espressif` | 调试模块 IDCODE + magic 地址 |
| `NordicConfigId` / `NordicFicrInfo` | FICR CONFIGID / INFO |
| `InfineonXmcScu` / `InfineonPsocSiid` | XMC SCU / PSoC silicon ID |
| `RenesasPnr` | Renesas PNR |
| `WchLink` | WCH-Link 探针固件 |
| `NxpMcxa` | MCXA SYSCON |
| `Cw32Signature` | CW32 工厂签名 |
| `TiIcepick` / `TiCfgAp` | TI ICEPick / CFG-AP |

厂商在 `vendor/*/mod.rs` 里实现 `Vendor` trait 的检测方法，读取对应寄存器后返回目标名；`Registry` 再按名字取 `Target`。

#### 5.5 target-gen 与 CMSIS-Pack 生成链路

`target-gen` 有五个子命令：

| 子命令 | 输入 | 输出 |
| --- | --- | --- |
| `pack` | `.pack` zip 或含 `.pdsc` 的目录 | 目标 YAML |
| `arm` | Keil `index.pidx`（可过滤） | 目标 YAML |
| `elf` | FLM ELF | 算法 YAML/更新已有 YAML |
| `test` | 模板 YAML + ELF + 探针 | 在真实芯片上测试算法 |
| `reformat` | YAML 文件/目录 | 规范化格式（`--check` 只检查） |

##### 5.5.1 `pack` / `arm`

`pack` 用 `cmsis-pack` crate 解析 `.pdsc`，对每个 `device`：

- 从 `processor` 生成 `Core`（Cortex-M0/M0+/M3/M4/M7/M23/M33/M55/M85 等）；
- 从 `device.memory` 生成 `RamRegion` / `NvmRegion` / `GenericRegion`，并修补一些厂商的已知错误（`patch_memmap`）；
- 从 `algorithm` 引用的 FLM ELF 里提取 `RawFlashAlgorithm`；
- 生成 `ChipFamily`，`generated_from_pack = true`，记录 `pack_file_release`；
- 目前 `svd`、`jtag.scan_chain` 等字段仍是 TODO。

`arm` 从 Keil 的 `https://www.keil.com/pack/index.pidx`（命令行注释里沿用旧称 `Keil.pidx`）拉取 pack 列表：

- 默认只生成 probe-rs 已支持的 family（避免生成大量无法维护的目标）；
- `--filter` 可以突破这个限制；
- 跳过 deprecated pack；
- 并行下载/解析（`buffer_unordered(32)`）。

##### 5.5.2 `elf`

`target-gen elf` 从 FLM ELF 提取：

- `FlashDevice` 符号 → `FlashProperties`（page/sector/erased value/timeouts）；
- `AlgorithmBinary` → 连续的代码/blob；
- `Init`/`UnInit`/`EraseChip`/`EraseSector`/`ProgramPage`/`Verify`/`BlankCheck`/`ReadFlash` → 入口偏移；
- `_SEGGER_RTT` → `rtt_location`；
- `PAGE_BUFFER` → `data_load_address`；
- `VendorFunc_*` → `vendor_functions`（去掉前缀）；
- `--fixed-load-address` 时要求各段在 RAM 中连续，并记录 `load_address`/`data_section_offset`。

`--update` 会读取已有 YAML，保留 `load_address`、`cores`、`description`、`rtt_poll_interval` 等无法从 ELF 推导的字段，并用 `yaml_update` 尽量保留注释；此外 `target-gen elf` 还会执行 `compact()` 压缩（排序内存区域、省略默认的 `MemoryAccess`/`stack_overflow_check`、对重复 Flash 算法保留地址范围最宽的一份）。

##### 5.5.3 `reformat`

`reformat` 先反序列化 YAML 再序列化，目标是让生成物稳定、diff 友好。`yaml_update::reformat` 会尝试基于原文编辑以保留注释；失败时退化为“整文件重写，注释丢失”。CI 用：

```bash
cargo run -p target-gen -- reformat --check probe-rs/targets
cargo run -p target-gen -- reformat --check probe-rs-espressif/targets
```

##### 5.5.4 覆盖与维护成本

当前目标规模：

- `probe-rs/targets/*.yaml`：265 个家族文件；
- `probe-rs-espressif/targets/*.yaml`：13 个 ESP 目标；
- 每个家族文件可包含多个 chip variant。

维护成本主要来自：

- CMSIS-Pack 更新后需要重新生成并 review diff；
- 厂商 memory map 错误需要手工修补（`patch_memmap` 只是部分规则）；
- FLM 是二进制黑盒，出错时只能靠 RTT/日志/反汇编；
- 手写目标与生成目标混在一起，`generated_from_pack`/`pack_file_release` 是判断依据；
- 目标名字前缀匹配容易产生歧义，CI/unit test 会校验重复名。

#### 5.6 本章小结

- 目标描述是强类型 YAML：`ChipFamily` 管系列，`Chip` 管变体，`Core`/`MemoryRegion`/`RawFlashAlgorithm` 管访问与烧录。
- 构建期 `build.rs` 把 YAML 压成 bincode 内嵌，运行时零解析；`PROBE_RS_TARGETS_DIR` 和 `add_target_family_from_yaml` 提供扩展口。
- `Registry` 负责名字/芯片信息匹配和运行时覆盖；`Target::new` 把静态描述解析成可用的 `Target`。
- 自动识别是多级、尽力而为的：探针固件 → ARM ROM table/JEP106 → RISC-V/Xtensa IDCODE → 厂商规则。
- `target-gen` 把 CMSIS-Pack 和 FLM ELF 变成 YAML；`reformat` 与 CI 保证数据可维护。
- 数据驱动降低了“加芯片”的门槛，但也把正确性压力转移到了 YAML、pack 和 FLM 上。

下一章进入烧录子系统，看 `FlashLoader` 如何把镜像变成擦除/编程/校验计划，以及 FLM 算法在目标 RAM 里到底怎么被调用。

### 第 6 章 烧录子系统

#### 6.1 FlashLoader、layout、builder

一条完整的烧录流水线：

```mermaid
flowchart TB
    IMG[ELF / BIN / IHEX / UF2] --> IL[ImageLoader]
    IL --> FB[FlashBuilder<br/>地址 → 数据块]
    FB --> FL[FlashLoader]
    FL --> PLAN[prepare_plan<br/>按 NVM 区域生成计划]
    PLAN --> RAM[Flasher<br/>RAM FLM 算法]
    PLAN --> HOST[HostSideFlasher<br/>host-side 序列]
    RAM --> E[Erase]
    RAM --> P[Program]
    RAM --> V[Verify]
    HOST --> E2[erase_all / erase_sector]
    HOST --> P2[program / program_image]
    HOST --> V2[compare]
```

##### 6.1.1 `FlashLoader`

`FlashLoader` 是“待烧录数据”的容器：

```rust
pub struct FlashLoader {
    memory_map: Vec<MemoryRegion>,
    builder: FlashBuilder,
    source: TargetDescriptionSource,
    vector_table_addr: Option<u64>,
    read_flasher_rtt: bool,
}
```

它提供：

- `add_data(address, data)`：把一块数据加入 `FlashBuilder`，并检查地址是否落在 `memory_map` 内；
- `load_image(session, file, format, instr_set)`：调用 `ImageLoader` 解析文件，必要时检查镜像指令集与目标是否兼容；
- `commit(session, options)`：生成计划并真正执行；
- `set_vector_table_addr` / `boot_info`：记录向量表位置，决定是“从 Flash 启动”还是“从 RAM 启动”；
- `read_rtt_output(true)`：允许读取 FLM 算法自己的 RTT 调试输出。

`FlashLoader` 本身不知道 ELF/HEX 的细节，镜像格式由 `ImageLoader` 负责；它也不知道 FLM 怎么调用，执行由 `Flasher` 负责。这种分工让“加一种镜像格式”和“加一种烧录方式”互不影响。

##### 6.1.2 `FlashBuilder`

`FlashBuilder` 只有一个字段：

```rust
pub struct FlashBuilder {
    pub data: BTreeMap<u64, Vec<u8>>,
}
```

它按地址排序保存数据块，并做两件事：

- **拒绝重叠**：新数据与已有数据重叠时返回 `FlashError::DataOverlaps`；
- **合并相邻块**：如果新数据刚好接在左邻居末尾，就直接 `extend`，减少块数量。

`data_in_range` 会按给定范围裁剪数据块，保证返回的每段都完整落在范围内；`build_layout` 用它来逐页、逐扇区检查数据。

##### 6.1.3 `FlashLayout`

`build_layout` 针对一个 `NvmRegion` + 一套 `FlashProperties` 生成布局：

```rust
pub struct FlashLayout {
    sectors: Vec<FlashSector>,          // 需要擦除的扇区
    unerased_sectors: Vec<FlashSector>, // 比较发现已空、无需擦除的扇区
    pages: Vec<FlashPage>,              // 需要编程的页
    fills: Vec<FlashFill>,              // 擦除后要恢复的未写区域
    data_blocks: Vec<FlashDataBlockSpan>, // 实际写入的数据范围
}
```

生成规则：

- 逐个扇区检查：只有“扇区内有数据”或“扇区所在页有数据”时才纳入布局；
- 逐个页检查：页内有数据，或 `include_empty_pages && 扇区有数据` 时纳入；
- 页缓冲区默认填 `erased_byte_value`，再把 `data_in_range` 的数据块拷贝进去；
- 数据块之间的空洞记为 `FlashFill`，用于 `restore_unwritten_bytes`；
- 实际写入的连续范围记为 `FlashDataBlockSpan`。

`FlashLayout::prune` 是 `preverify` 的关键：比较后

- `Match` 扇区：删除它的页、fill、data block；
- `Empty` 扇区：从“待擦除”移到 `unerased_sectors`，只编程不擦除；
- `Mismatch` 扇区：保留擦除和编程；
- **跨扇区页修正（`erase_under_kept_pages`）**：若某个脏页横跨多个扇区，其下方原本判为 `Match` 的扇区会被重新提回 `Mismatch`（触发擦除），避免重编程跨扇区页时破坏未擦除内容。

`FlashPage` / `FlashSector` / `FlashFill` / `FlashDataBlockSpan` 都是布局的“名词”，不是实际硬件操作；真正的擦除/编程发生在 `Flasher` 或 `HostSideFlasher`。

#### 6.2 CMSIS-Pack FLM 算法的执行模型

##### 6.2.1 从 YAML 到可执行算法

`RawFlashAlgorithm` 只是描述；`FlashAlgorithm::assemble_from_raw_with_core` 把它变成“可加载到某个 core 的 RAM 并调用”的形态：

- 选择能放下算法的 RAM 区域（`ram_region`），以及可选的独立数据区域（`data_ram_region`）；
- 把 `instructions` 按 4 字节对齐；
- 在代码前插入**架构相关的返回陷阱**：
  - Cortex-M：Thumb2 `BKPT`；
  - Cortex-A/R v7：A32 `BKPT`；
  - Cortex-A v8：`HLT`（`BKPT` 在 A/R 上不进 debug state）；
  - RISC-V：两条 `EBREAK`；
  - Xtensa：无 header。
- 计算 `code_start`、`static_base`（r9 指向数据段）、`stack_bottom/top`、`page_buffers`；
- 把 `pc_*` 偏移转换成绝对地址；
- 根据可用 RAM 决定单缓冲还是双缓冲。

在最常见的单 RAM 区域且未显式指定 `data_load_address` 时，`data_load_addr = code_end`，页缓冲紧接代码/数据之后，**栈放在页缓冲后面**：

```text
load_address
┌────────────────────┐
│ 返回陷阱 header     │
├────────────────────┤
│ 算法代码 + 静态数据 │  ← static_base = code_start + data_section_offset
├────────────────────┤
│ page buffer 0      │  ← data_load_addr（默认 = code_end）
├────────────────────┤
│ page buffer 1      │  ← 仅双缓冲
├────────────────────┤
│ 栈 stack           │  ← stack_bottom .. stack_top
└────────────────────┘
```

只有当 YAML 显式指定了 `data_load_address` 且 `code_end + stack_size <= data_load_addr`，或页缓冲放在独立的 `data_ram_region` 中时，栈才会落在代码与页缓冲之间（或留在 `ram_region` 中）。

栈大小默认 512 字节（`FLASH_ALGO_STACK_SIZE`），可由 YAML 的 `stack_size` 覆盖；栈对齐 ARM 8 字节、RISC-V/Xtensa 16 字节。

##### 6.2.2 加载与调用

`Flasher::load`（以及在 RAM 内容失效时跳过复位的 `Flasher::ensure_loaded` / `code_valid` 标记）：

1. `core.reset_and_halt()`（仅首次加载；若只是 `code_valid == false` 重载算法则跳过复位，避免破坏 FPGA 等外设状态）；
2. 把算法代码写到 `load_address`；
3. 读回并逐字比较，失败返回 `FlashAlgorithmNotLoaded`；
4. 若 `algo.stack_overflow_check` 为真（默认 `true`），用 `0x56` 填栈，用于后续栈溢出检测。

`ActiveFlasher::call_function` 负责调用约定：

| 寄存器 | 值 |
| --- | --- |
| `PC` | 算法入口 |
| `r0`–`r3` | 函数参数 |
| `r9` | `static_base`（仅 `init=true` 时设置） |
| `SP` | `stack_top`（仅 `init=true` 时设置） |
| `LR` | header 地址 + 偏移（Thumb +1，RISC-V +4） |
| 返回值 | `r0`（错误码，0 表示成功） |

调用后 `core.run()`，然后 `wait_for_completion`：

- 轮询 `CoreStatus`，直到 `Halted`；
- `LockedUp` 直接报错；
- 超时返回 `FlashError::Core(Error::Timeout)`；
- 每 `rtt_poll_interval` 读一次 FLM 的 RTT 输出；
- 读 `r0` 作为结果；
- 若开启 `stack_overflow_check`，检查栈底是否仍是 `0x56`，不是则 `StackOverflowDetected`。
- （针对带看门狗的芯片，如 nRF91，看门狗喂狗逻辑编译在对应的 FLM 算法二进制内部，而非由主机侧 `flasher.rs` 额外注入。）

各入口的参数：

| 入口 | 参数 |
| --- | --- |
| `Init` | `r0=flash_start`、`r1=clock`、`r2=operation` |
| `UnInit` | `r0=operation` |
| `EraseSector` | `r0=sector_address` |
| `EraseChip` | 无 |
| `ProgramPage` | `r0=page_address`、`r1=size`、`r2=buffer_address` |
| `Verify` | `r0=address`、`r1=size`、`r2=buffer_address`；成功返回 `address+size`，失败返回出错地址 |
| `BlankCheck` | `r0=address`、`r1=size`、`r2=erased_byte` |
| `ReadFlash` | `r0=address`、`r1=size`、`r2=buffer_address` |

`transfer_encoding` 允许算法只接受压缩数据：`Miniz` 会把连续镜像 zlib 压缩后按页写入，算法自己按“第一页前 4 字节是压缩长度、短页表示镜像结束”的约定解压。`FlashEncoder` 负责编码，`Flasher` 不关心具体压缩格式。

`vendor_functions` 是 `target-gen` 从 ELF 的 `VendorFunc_*` 符号提取的扩展入口，`ActiveFlasher::call_vendor_function` 可以用 r0–r3 调用它们：返回负的 `i32` 时视为 `RoutineCallFailed`，返回非负值则作为 `Ok(u32)` 传回数据。签名校验（`VendorFunc_Signatures_md5`）以及 Espressif 的动态 Flash 容量探测（`VendorFunc_FlashSize`，由 `detect_memory_map` 调用）与芯片版本探测（`VendorFunc_ChipRevision`）都通过这套机制接入。

#### 6.3 擦除、编程、校验策略

##### 6.3.1 `DownloadOptions`

| 选项 | 作用 |
| --- | --- |
| `preverify` | 擦除前先比较，跳过已经匹配的扇区 |
| `verify` | 编程后校验 |
| `do_chip_erase` | 整片擦除（计划中只执行一次） |
| `skip_erase` | 跳过擦除（芯片已被外部擦除） |
| `keep_unwritten_bytes` | 擦除后恢复未写入的字节（fills） |
| `disable_double_buffering` | 关闭双缓冲 |
| `preferred_algos` | 覆盖默认算法选择 |
| `dry_run` | 只生成计划，不写硬件 |
| `ram_chunk_size` | RAM 下载分块大小 |
| `progress` | 进度事件回调 |

CLI 对应 `--preverify`、`--verify`、`--chip-erase`、`--restore-unwritten`、`--disable-double-buffering`、`--read-flasher-rtt`、`--prefer-flash-algorithm`、`--ram-chunk-size`。

##### 6.3.2 计划生成

`FlashLoader::prepare_plan`：

1. 如果有 `DebugFlashSequence` 且它声明 `flashes_download`，则走 host-side 路径；
2. 遍历所有 `NvmRegion`，跳过没有数据的区域（不跳过 alias，因为显式数据可能命中 alias）；
3. 为每个区域选算法（`get_flash_algorithm_for_region`：范围匹配 + core 匹配 + preferred/default）；
4. 按 `(算法名, core)` 合并区域，避免同一个算法重复加载；
5. 生成 `FlashDownload` 步骤，最后追加 `RamDownload`（RAM 最后写，因为 NVM 烧录可能覆盖 RAM）。

`initialize` 还会调整 `do_chip_erase`：

- 如果某个 flasher 只能整片擦除，强制 chip erase；
- 如果某个 flasher 不支持 chip erase，退回扇区擦除；
- 为每个阶段（`Compare`/`Fill`/`Erase`/`Program`/`Verify`/`Ram`，共 6 种 `ProgressOperation`）创建进度条。

##### 6.3.3 擦除

- **芯片擦除**：优先用 `session.sequence_erase_all()`（调试序列提供的专用擦除），否则调用 FLM 的 `pc_erase_all`；计划中只执行一次，避免逐区域重复擦除。
- **扇区擦除**：按 `FlashLayout.sectors` 逐个 `erase_sector`。
- **alias 区域**：`erase_all` 跳过 `is_alias` 区域，避免误擦 option bytes/OTP。
- **preverify**：`compare_and_prune` 运行 compare 链，按 `Match/Empty/Mismatch` 剪枝；全部匹配时直接返回，不擦不写。
- **fills**：`restore_unwritten_bytes` 时，先读回未写区域（`pc_read` 或 core read），再在编程时写回；`Fill` 阶段有独立进度条。

##### 6.3.4 编程

- **单缓冲**：把页数据写入 `page_buffers[0]`，调用 `ProgramPage`，等待完成。
- **双缓冲**：`page_buffers[0]`/`[1]` 交替使用；加载下一页时上一页正在写，传输和编程重叠，提升吞吐。
- **压缩**：`transfer_encoding=Miniz` 时，`FlashEncoder` 生成压缩页，算法负责解压。
- **页/扇区边界**：布局阶段已保证页对齐、扇区覆盖；`ProgramPage` 只接收完整页。

##### 6.3.5 校验

`verify` 有两层：

- 编程过程中的 `verify=true`：`FlasherOps::program` 末尾调用 `CompareChain::for_algorithm(Purpose::Verify { ignore_fills: false })`，因为 fills 已经恢复，整页都应匹配；
- 独立 `verify`：`CompareChain::for_algorithm(Purpose::Verify { ignore_fills: true })`，忽略 fills，只校验镜像数据。

`CompareChain::for_algorithm` 按如下结构组装后端（`probe-rs/src/flashing/compare/mod.rs`）：

1. **算法签名**（可选，`AlgorithmSignatures` / `VendorFunc_Signatures_md5`）：算法对一段范围算 MD5，host 只传范围、收签名，成本最低；
2. **厂商 `flash_compare`**（可选，`DebugSequence::flash_compare`）：厂商提供的专用硬件比较（当前仓库中实现了 NXP 的 `McxMisrCompare` 硬件 MISR 校验与 TI 的 `SaciCompare`）；
3. **最终兜底后端（三选一互斥，不串联）**：按 `if / else if / else` 只选其中一个——有 `pc_verify` 则用 **CMSIS `Verify`**（把期望数据传到 page buffer，调用 `pc_verify`，成功返回 `address+size`）；否则有 `pc_read` 则用 **`ReadFlash`**（调用 `pc_read` 读回后由主机比对）；否则退回到 **core 回读**（直接 `core.read`，最慢但最通用）。

至于 **`BlankCheck`**，它并不是链尾的第 6 个后端，而是内嵌在上述三个兜底后端中的**前置检查辅助**（`compare_after_blank_check` / `read_after_blank_check`）：当算法提供 `pc_blank_check` 且区域外填充为 `Outside::Erased(_)` 时，会先调用 `BlankCheck` 判断扇区是否为空，空扇区直接判为 `Match` 或 `Empty`（只编程不擦除），同时避免在带 ECC 的已擦除 Flash 上直接读回触发总线错误。

比较结果是 `Match` / `Mismatch` / `Empty`；`prune` 用它们删掉不必要的擦除/编程，并保持进度条最终填满。

##### 6.3.6 RAM 下载与启动

如果 ELF 的向量表在 RAM（`BootInfo::FromRam`）：

- 先 reset/halt 相关 core；
- 调用 `prepare_loading_to_ram`（调试序列钩子）；
- 把数据写入 RAM，按 `ram_chunk_size` 分块；
- 可选 `verify_ram` 回读；
- NVM 先烧，RAM 最后写，避免 NVM 算法覆盖 RAM。

`vector_table` 模块会从 ELF 里找 `.vector_table`、`__vector_table`、`__Vectors`、`__isr_vector`、`_vector_table`，并确认该地址确实有 staged 数据。`skip_reset_on_ram_boot` 用于 Zynq 这类“外部工具已经复位好、不想再 reset”的目标。

#### 6.4 镜像格式：ELF、BIN、IHEX、UF2

镜像格式是插件化的：

```rust
pub trait ImageFormat: Sync {
    fn formats(&self) -> &[&str];
    fn create_loader(&self, options: Option<Value>) -> Box<dyn ImageLoader>;
}

pub trait ImageLoader {
    fn load(&self, flash_loader: &mut FlashLoader, session: &mut Session,
            file: &mut dyn ImageReader) -> Result<(), FileDownloadError>;
}
```

全局 `LOADERS` 表默认注册：

| 格式 | 别名 | Loader | 要点 |
| --- | --- | --- | --- |
| ELF | `elf` | `ElfLoader` | 解析 `PT_LOAD` 段，按 section 过滤，物理地址写入；可发现向量表 |
| BIN | `bin`、`binary` | `BinLoader` | `base_address` + `skip`；默认基地址 0 |
| IHEX | `hex`、`ihex`、`intelhex` | `HexLoader` | 处理 Extended Segment/Linear Address |
| UF2 | `uf2` | `Uf2Loader` | `uf2-decode` 转成连续数据；多 family 时警告并取第一段 |

ELF 的细节：

- 用 `object` 解析 32/64 位 ELF；
- 只处理 `PT_LOAD` 段，且段内必须有匹配的 section；
- `ElfOptions.skip_sections` 可以跳过指定 section；
- 写入地址用 `p_paddr`（物理地址）；
- 若没有可加载段，返回 `NoLoadableSegments`；
- ARM 目标上会尝试找向量表，决定 RAM boot。

镜像兼容性：`FlashLoader::load_image` 可以接收 `InstructionSet`，并用 `InstructionSet::is_compatible` 检查 Thumb2/A32/A64/RISC-V（含 C/F/E 扩展）/Xtensa 是否匹配目标 core。不匹配时返回 `IncompatibleImage`。

插件格式：`probe-rs-espressif` 注册 `IdfLoaderFactory`（支持别名 `idf`、`esp-idf`、`espidf`），把 ESP IDF 的 bootloader/partition/app 镜像转换成 `FlashLoader` 数据，并可结合 `VendorFunc_ChipRevision` 校验芯片版本；`ImageFormat` 的 `create_loader` 可以接收 YAML `options`，所以同一格式可以有不同参数。

#### 6.5 host-side flashing

有些芯片不适合“把 FLM 加载到 RAM 再执行”：

- **TI CC23xx/CC27xx**（`vendor/ti/sequences/cc23xx_cc27xx.rs`）：通过 SACI 命令由主机直接完成擦除与编程；
- **GigaDevice GD32H7xx**（`vendor/gigadevice/sequences.rs`）：同样实现了 `DebugFlashSequence`；
- （注：源码注释中也以 TI CC35xx + SimpleLink WiFi Toolbox 作为设计动机示例，但当前仓库中尚未提供 CC35xx 的 `DebugFlashSequence` 实现。）

`DebugFlashSequence` 就是为这些场景准备的、架构无关的接口：

```rust
pub trait DebugFlashSequence {
    fn flashes_download(&self, session, loader, chip_erase) -> Result<bool, Error>;
    fn prepare_flash(&self, session) -> Result<(), Error>;
    fn erase_all(&self, session) -> Result<(), Error>;
    fn erase_sector(&self, session, address) -> Result<(), Error>;
    fn program(&self, session, address, data) -> Result<(), Error>;
    fn program_image(&self, session, regions) -> Result<bool, Error>;
    fn finish_flash(&self, session) -> Result<(), Error>;
    fn supports_chip_erase(&self) -> bool;
    fn supports_sector_erase(&self) -> bool;
}
```

`HostSideFlasher` 的行为：

- 不加载 RAM 算法，不做双缓冲；
- 用算法 YAML 的 `FlashProperties` 生成布局（`region_flash_props` 把属性收窄到单个 NVM 区域，避免跨区域的“幽灵扇区”）；
- `run_with_flash` 包住 `prepare_flash` / `finish_flash`；
- 支持 `program_image` 整镜像编程；返回 `true` 时跳过逐页 `program`；
- 支持 `supports_sector_erase=false` 时先整片擦除；
- compare 链只用厂商 `flash_compare` + core 回读。

host-side 路径与 RAM 算法路径共享同一套 `FlashLoader`/`FlashLayout`/`DownloadOptions`，只是执行器不同。这样 UI、进度、错误、校验策略都能复用。

#### 6.6 失败模式、恢复与调试手段

##### 6.6.1 常见错误

| 错误 | 常见原因 |
| --- | --- |
| `NoFlashLoaderAlgorithmAttached` | 区域没有匹配算法（地址范围/core 不匹配） |
| `MultipleDefaultFlashLoaderAlgorithms` / `MultiplePreferredAlgos` | 算法选择歧义 |
| `NoSuitableNvm` | 数据地址不在任何可写 NVM 区域 |
| `DataOverlaps` | 镜像自身地址重叠 |
| `MissingRamAlgorithmField` | FLM YAML 缺 `instructions`/`pc_*`/`data_section_offset` |
| `InvalidFlashAlgorithmLoadAddress` / `InvalidFlashAlgorithmStackSize` / `InvalidDataAddress` | RAM 放不下代码/数据/栈 |
| `NoRamDefined` / `NoNvmCoreAccess` | 目标描述缺 RAM 或 core 访问声明 |
| `FlashAlgorithmNotLoaded` | 算法写入 RAM 后回读不一致 |
| `StackOverflowDetected` | FLM 栈太小 |
| `RoutineCallFailed` | FLM 返回非 0 错误码 |
| `EraseFailed` / `PageWrite` / `ChipEraseFailed` / `FlashReadFailed` | 具体擦除/编程/读取失败 |
| `UnexpectedCoreStatus` / `Timeout` | core 进入 LockedUp 或算法超时 |
| `Verify` | 校验不匹配 |

##### 6.6.2 调试手段

- `--read-flasher-rtt`：读取 FLM 自己通过 RTT 输出的日志（要求 YAML 有 `rtt_location`）；
- 库层 `DownloadOptions::dry_run`：只生成布局，不碰硬件；
- `--flash-layout <file.svg>`：把布局画成 SVG，检查擦除/编程范围；
- `probe-rs verify`：单独跑校验，不重新烧录；
- `probe-rs info`：确认目标、内存映射、算法；
- `RUST_LOG=probe_rs::flashing=debug` / `--log-file`：看算法选择、页/扇区、错误码；
- `FlashProgress` 的 `ProgressEvent`：Compare/Fill/Erase/Program/Verify/Ram 分阶段进度，失败时能看出卡在哪一阶段。

##### 6.6.3 恢复建议

- **算法加载失败**：检查 RAM 区域、`load_address`、`stack_size`、`data_section_offset`；必要时用 `--prefer-flash-algorithm` 换一个算法。
- **编程超时**：先 `--disable-double-buffering`；再降速（`--speed`）；必要时 `--chip-erase` 或 `--restore-unwritten`。
- **校验失败**：确认 `--verify` 与算法 `pc_verify`/`pc_read` 的语义；检查 fills、ECC、写保护。
- **芯片被锁**：需要 `Permissions::allow_erase_all()` 或对应 CLI 选项，解锁可能触发全片擦除；`MissingPermissions` 是保护机制，不是 bug。
- **目标描述问题**：用 `target-gen reformat` 检查 YAML；对照 `probe-rs info` 的 ROM table/内存映射；必要时换成外部 YAML（`--chip-description-path`）。
- **镜像格式问题**：确认 `--format`、`base_address`、`skip`、ELF 的 `PT_LOAD`/section；BIN 默认基地址 0 可能不是启动地址。

#### 6.7 本章小结

- 烧录被拆成“加载镜像 → 构建布局 → 生成计划 → 执行/校验”四段，`FlashLoader`/`FlashBuilder`/`FlashLayout` 是数据层，`Flasher`/`HostSideFlasher` 是执行层。
- FLM 算法是位置无关的 RAM blob：probe-rs 负责 header、代码/数据/栈/页缓冲布局、寄存器传参、返回陷阱、超时、栈溢出和 RTT。
- 擦除/编程/校验策略由 `DownloadOptions` 控制；`preverify` + `prune`、`BlankCheck`、签名校验、CMSIS Verify、ReadFlash、core 回读构成一条成本递增的校验链。
- 镜像格式是插件化的；ELF/BIN/IHEX/UF2 是内置，ESP IDF 等通过 `ImageFormat` 追加；ELF 还会发现向量表以支持 RAM boot。
- host-side flashing 为不能在 RAM 跑 FLM 的芯片提供了另一条路径，但复用同一套布局、进度和校验框架。
- 失败模式大多能归因到“算法/YAML/RAM 布局/权限/时序”五类；日志、RTT、布局 SVG 和分阶段进度是最有效的排查手段。

这些设计的代价是：FLM 是二进制黑盒，YAML 的 memory map/算法参数一旦有误，错误往往在很晚才暴露；双缓冲、压缩传输、fills 等优化也增加了状态组合。下一章将进入会话、内核与内存抽象，看 `Probe → Session → Core` 的所有权模型、多核访问与 CoreDump 如何串起整条运行时主线。

### 第 7 章 会话、内核与内存

#### 7.1 attach 全流程

##### 7.1.1 三级所有权

```mermaid
flowchart LR
    P[Probe<br/>打开后的探针] -->|attach 消费| S[Session<br/>长期句柄]
    S -->|core(index) 借用| C[Core 视图<br/>短生命周期]
    C -->|drop| S
    S -->|Drop| P2[清理断点 + debug_core_stop]
```

三个类型的职责：

| 类型 | 所有权 | 生命周期 | 关键职责 |
| --- | --- | --- | --- |
| `Probe` | 拥有 `Box<dyn DebugProbe>` | 从打开到 attach | 探针选择、速度、协议 |
| `Session` | 拥有 `Target`、`ArchitectureInterface`、`Vec<CombinedCoreState>` | 整个调试会话 | 目标解析、调试端口、每核状态、trace sink |
| `Core<'_>` | 借用 `Session` | 一次操作 | halt/run/step、寄存器、断点、内存 |

`Session` 的字段很能说明问题：

```rust
pub struct Session {
    target: Target,
    interfaces: ArchitectureInterface,
    cores: Vec<CombinedCoreState>,
    configured_trace_sink: Option<TraceSink>,
    memory_map_detected: bool,
}
```

`Core` 不持有这些状态，它只是 `Session` 的一个视图：

```rust
pub struct Core<'probe> {
    id: usize,
    name: &'probe str,
    target: &'probe Target,
    inner: Box<dyn CoreInterface + 'probe>,
}
```

所以库文档反复强调：**不要把 `Core` 长期存起来**。用完就 drop，让其他使用者（另一个线程、GDB、RTT）能重新借用 `Session`。

##### 7.1.2 会话级 attach

入口有三条：

- `Session::auto_attach(target, SessionConfig)`：自动选第一个探针；
- `Probe::attach(target, permissions)`：用已打开的探针；
- `Probe::attach_under_reset(...)`：connect-under-reset。

`SessionConfig` 只包含三项：`permissions`、`speed`、`protocol`。`Permissions` 目前只有一个开关 `erase_all`，用于“解锁可能触发全片擦除”的危险操作。

`Session::new` 做的是会话级工作：

1. **解析目标**：`TargetSelector::Unspecified` 走 `Registry`；`Auto` 走自动识别；`Specified` 直接用调用方给的 `Target`。
2. **选择接口路径**：
   - ARM DAP：`attach_arm_debug_interface`；
   - JTAG：`attach_jtag`（RISC-V / Xtensa）。
3. **ARM 路径**：若为 `AttachMethod::UnderReset`，先 `reset_hardware_assert` 再 `probe.attach_to_unspecified()`；随后 `try_into_arm_debug_interface` → `select_debug_port` → `debug_device_unlock`（受 `Permissions` 控制）→ `arm_reset_catch_set` → `reset_hardware_deassert` → 为每个 core 打开调试（`enable_arm_debug`）→ `build_arm_interfaces`（产出 `ArchitectureInterface::Arm(Box<dyn ArmDebugInterface>)` 或 `ArmWithRiscv`）→ `wait_for_core_halted(100ms)` 与 `reset_catch_clear`。
4. **JTAG 路径**：扫描链、TAP 选择、`RiscvInterfaceBuilder` 或 `XtensaCommunicationInterface`；注意 `attach_jtag` 仅对 `DebugSequence::Riscv` 调用 `on_connect`，对 `DebugSequence::Xtensa` 为 no-op。
5. **保存每核状态并清理旧断点**：构造 `CombinedCoreState { core_state, specific_state, id }` 供 `Session::core()` 复用，并在返回前调用 `session.clear_all_hw_breakpoints()?` 清除目标残留硬件断点。
6. **辅助会话级能力**：CLI/DAP 侧通过 `--attach-timeout` / `attachTimeout` / `PROBE_RS_ATTACH_TIMEOUT` 在探针正被其他进程占用时持续重试直到超时（遇到永久故障则快速失败）；会话建立后，`Session::detect_memory_map()` 提供每会话一次性的动态内存映射探测（例如 ESP 芯片在烧录前通过 `VendorFunc_FlashSize` 探测真实 Flash 容量），`Session::driver_mut()` 支持向下转型调用具体探针驱动的专属命令。

这里的关键是：**会话级 attach 只建立“到目标的通道”和“每核的通用状态”，并不返回任何 `Core`**。真正的内核 attach（调试序列的 `on_attach`、memory interface 绑定）发生在 `Session::core()`。

##### 7.1.3 内核级 attach

```rust
let mut core = session.core(0)?;
```

`Session::core(index)` 做三件事：

1. 取出 `cores[index]`；
2. 调用 `ArchitectureInterface::attach(&mut target, &mut combined_state)`；
3. 由 `CombinedCoreState` 分派到 `attach_arm`/`attach_riscv`/`attach_xtensa`，构造 `Core` 视图。

`CombinedCoreState` 同时保存：

- `CoreState`：仅保存 `core_access_options: ResolvedCoreOptions`（解析后的访问选项）；
- `SpecificCoreState`：架构特定状态（`CortexMState`、`CortexARState`、`RiscvCoreState`、`XtensaCoreState` 等），`CoreType` 与缓存的 core status 均由它派生/持有；
- `id`。

每次 `Session::core()` 都会经过架构 attach 路径并构造一个新的 `Core` 视图；内核状态仍留在 `Session.cores`。这就是“视图短命、状态长命”的设计。

##### 7.1.4 会话结束

`Session` 的 `Drop` 会做清理：

1. `clear_all_hw_breakpoints()`：清掉所有核的硬件断点（包括不是 probe-rs 设置的）；
2. 对每个可访问的 core 调用 `debug_core_stop()`；
3. 失败只记录 warning，不阻止析构。

这样即使调用方忘了清理，下一次会话也不会继承旧的断点/调试状态。

#### 7.2 halt、run、step、断点、异常捕获

##### 7.2.1 状态模型

`CoreStatus` 是内核状态的总入口：

| 状态 | 含义 |
| --- | --- |
| `Running` | 正在运行 |
| `Halted(HaltReason)` | 已停止，附带原因 |
| `LockedUp` | 通常来自 Cortex-M 的 lockup |
| `Sleeping` | 睡眠/低功耗 |
| `Unknown` | 刚创建、尚未查询 |

`HaltReason`：

| 原因 | 含义 |
| --- | --- |
| `Breakpoint(BreakpointCause)` | 断点，cause 可以是 Hardware/Software/Unknown/Semihosting |
| `Exception` | 异常/中断 |
| `Watchpoint` | 数据观察点 |
| `Step` | 单步完成 |
| `Request` | 调试器请求停止 |
| `External` | 外部停止请求 |
| `Multiple` | 多个原因同时成立（例如单步恰好踩到断点） |
| `Unknown` | 无法判断 |

`BreakpointCause::Semihosting(SemihostingCommand)` 把“目标请求主机做 I/O”编码进停止原因；半主机处理见第 8 章。

`halt()`/`step()`/`reset_and_halt()` 返回 `CoreInformation { pc }`，其中 `pc` 是停止时的程序计数器；`status()` 只返回状态，不保证带 PC。

##### 7.2.2 运行控制

| 方法 | 行为 |
| --- | --- |
| `halt(timeout)` | 请求停止并等待，超时返回 `Error::Timeout`（由 `ArmError::Timeout` 转换）或对应探针/架构的 `Timeout` 变体（如 `RiscvError::Timeout`、`XtensaError::Timeout`） |
| `run()` | 继续执行 |
| `step()` | 单步一条指令后停止 |
| `reset()` | 复位后继续运行 |
| `reset_and_halt(timeout)` | 复位后立即停止 |
| `wait_for_core_halted(timeout)` | 等待停止，不主动发请求 |
| `core_halted()` | 查询是否已停止 |

`step()` 的“一条指令”是架构相关的：ARM 用调试单步位，RISC-V 用 step 位，Xtensa 需要识别 `waiti` 和指令宽度（见第 4 章）。返回值里的 `pc` 是下一步的入口。

##### 7.2.3 硬件断点

probe-rs 的 `Core` API **只管理硬件断点**：

```rust
let units = core.available_breakpoint_units()?;
core.set_hw_breakpoint(0x0800_0100)?;
core.clear_hw_breakpoint(0x0800_0100)?;
core.clear_all_hw_breakpoints()?;
```

- `available_breakpoint_units()` 返回可用的比较器数量；
- `set_hw_breakpoint(address)` 先查是否已存在，否则找第一个空单元；第一次设置时会 `enable_breakpoints(true)`；
- `set_hw_breakpoint_unit(index, address)` 允许指定比较器；
- `clear_hw_breakpoint(address)` 找不到时返回 `BreakpointError::NotFound`；
- 没有空单元时返回 `Error::Other("No available hardware breakpoints")`。

软件断点（写 `BKPT` 指令）不在这一层实现。当前 DAP/GDB 前端也主要走硬件断点；`BreakpointCause::Software` 只用于报告“停止原因是目标自己执行了断点指令”（例如半主机/调试桩）。

##### 7.2.4 向量捕获与 reset catch

`VectorCatchCondition` 描述“哪些异常/复位要停下来”：

| 条件 | 含义 |
| --- | --- |
| `HardFault` | 硬件错误 |
| `CoreReset` | 内核复位 |
| `SecureFault` | 安全错误（ARMv8-M） |
| `All` | 所有异常 |
| `Svc` | SVC（ARMv7-A/R） |
| `Hlt` | HLT（ARMv7-A/R） |

`Core::enable_vector_catch(condition)` / `disable_vector_catch(condition)` 打开/关闭。默认实现返回 `NotImplemented`，目前只有 ARM 的 Cortex-M/A/R 实现；RISC-V/Xtensa 不走这套。

`reset_catch_set`/`reset_catch_clear` 是 `pub(crate)`，由 `Session` 在 connect-under-reset 时使用：先设 reset catch，释放复位，等内核停在复位向量，再清掉。

#### 7.3 寄存器与内存访问

##### 7.3.1 寄存器模型

`CoreRegisters` 是一组静态寄存器描述，按 `CoreType` + FPU + 指令集选择（`CoreRegisters::for_core_type()` 亦允许在不持有活跃 `Core` 的情况下构造静态寄存器文件，供 RPC/GDB/CoreDump 复用）：

- Cortex-M：`CORTEX_M_CORE_REGISTERS` / `CORTEX_M_WITH_FP_CORE_REGISTERS`；
- Cortex-A/R：AArch32（16/32 个 FP 寄存器）或 AArch64；
- RISC-V：RV32/RV32E/RV64，带/不带 FPU；
- Xtensa：带/不带 FPU。

每个 `CoreRegister` 包含：

| 字段 | 作用 |
| --- | --- |
| `id: RegisterId` | 架构内编号（`u16`） |
| `dwarf_id: Option<u16>` | DWARF 寄存器号（调试信息用） |
| `roles: &'static [RegisterRole]` | `RegisterRole` 列表（`Core(name)`、PC/SP/FP/LR/Argument/Return/…）；架构名由 `name()` 方法从 `RegisterRole::Core` 提取，而非独立字段 |
| `data_type: RegisterDataType` | `UnsignedInteger(bits)` / `FloatingPoint(bits)` |
| `unwind_rule: UnwindRule` | DWARF/CFI 缺失时的默认栈展开规则 |

`CoreRegisters` 提供：

- `all_registers()` / `core_registers()`（后者排除 FPU）；
- `core_register(index)` / `argument_register(index)` / `result_register(index)`；
- `pc()` / `msp()` / `psp()` / `psr()` 等按 role 查找。

`RegisterValue` 是 `U32` / `U64` / `U128` 三选一；`read_core_reg<T>` 用 `TryInto` 做窄化检查，`write_core_reg` 用 `Into<RegisterValue>`。

`Core` 还提供：

- `instruction_set()`：当前运行模式（Thumb2/A32/A64/RISC-V/Xtensa），必须在 halted 时查；
- `fpu_support()` / `floating_point_register_count()`：运行时决定寄存器文件；
- `is_64_bit()` / `endianness()`；
- `spill_registers()`：Xtensa 的窗口寄存器需要先 spill 才能读全（其他架构默认 no-op）。

##### 7.3.2 内存模型

`MemoryInterface` 是最基础的读写 trait：

```rust
pub trait MemoryInterface<ERR = Error> {
    fn read_8(&mut self, address: u64, data: &mut [u8]) -> Result<(), ERR>;
    fn read_16(...); fn read_32(...); fn read_64(...);
    fn write_8(...); fn write_16(...); fn write_32(...); fn write_64(...);
    fn supports_8bit_transfers(&self) -> Result<bool, ERR>;
    fn supports_native_64bit_access(&mut self) -> bool;
    fn flush(&mut self) -> Result<(), ERR>;
    // ...
}
```

默认的 `read` 与 `write` 对非对齐地址的处理**并不对称**：

- **`write()`**：若地址或长度未按 4 字节对齐，先用 8 位传输写头部/尾部（目标不支持 8 位传输时返回 `MemoryNotAligned { alignment: 4 }`），中间部分用 32 位批量写；
- **`read()`**：不采用“8 位头尾”拆分；若 `supports_native_64bit_access()` 为真则走 `read_8`，若 4 字节对齐则直接 `read_mem_32bit`，否则会**向上下扩展成包含目标范围的 4 字节对齐窗口进行过读（over-read）**再切片返回（因此对有读副作用的外设 MMIO 区域不能随意调用非对齐 `read`）；
- `read_mem_32bit`/`read_mem_64bit` 与 `write_mem_32bit`/`write_mem_64bit` 提供更高带宽的字节接口。

`Operation`/`OperationKind`（共 14 种操作变体：`Read`/`Read8..64`、`Write`/`Write8..64`、`WriteWord8..64`）支持把多次读写批量提交：

```rust
let mut ops = [
    Operation::new(0x2000_0000, OperationKind::Read32(&mut buf)),
    Operation::new(0x2000_0100, OperationKind::Write8(&data)),
];
core.execute_memory_operations(&mut ops);
```

默认实现按顺序执行，遇到错误停止；架构/探针可以覆盖以获得更高效率——例如 ARM ADIv5（`ADIMemoryInterface`）将其打包成极少的 AP 批量事务，Xtensa 则在单次 halt/resume 窗口内完成整批读写。

`Core` 通过 `CoreMemoryInterface` 实现 `MemoryInterface`；`MemoryAccessPort` 也实现它。区别是：

- `Core` 的访问通常经过内核的 AHB-AP/系统总线；
- `MemoryAccessPort` 直接走 AP，不依赖内核状态，适合 RTT/内存窥探。

##### 7.3.3 内存映射寄存器

`MemoryMappedRegister<T>` 是给外设/调试组件用的泛型轻量 trait（配合 `memory_mapped_bitfield_register!` 宏），把值类型 `T` 映射到某个地址，`get_mmio_address` / `get_mmio_address_from_base` 计算地址。CoreSight 组件、Cortex-M 的 DHCSR/DEMCR 等都用它。

#### 7.4 多核与 memory port

##### 7.4.1 多核模型

`Session.cores` 是一个 `Vec<CombinedCoreState>`，每个元素对应一个内核。`Session::core(index)` 按索引取；`Target::core_index_by_name` / `core_index_by_address` 提供名字/地址到索引的映射。

多核的困难在于“所有核必须一起停下来才能安全操作”。`Session::halted_access` 提供了这个原语：

```rust
let result = session.halted_access(|session| {
    // 所有核现在都 halted
    // 可以安全地读内存、设置断点、dump
    Ok(())
})?;
```

行为：

1. 遍历所有核；已停止的跳过，运行中的 `halt()` 并记录；
2. 执行闭包；
3. 只把“原本运行”的核重新 `run()`；
4. `CoreDisabled` 的核跳过，不阻塞其他核。

`Session::resume_all_cores` 和 `Session::clear_all_hw_breakpoints` 也基于同样的遍历逻辑。

##### 7.4.2 架构约束

`Target::architecture()` 断言目标里所有核同架构；唯一的例外是 `ArmWithRiscv`：

- RP2350 这类芯片用 ARM DAP，但 RISC-V 核挂在 memory-AP 后面；
- `Session::architecture()` 对 `ArmWithRiscv` 返回**第一个核**的架构，这样 RISC-V-only 目标不会误报为 ARM。

`CoreDisabled` 是常见情况：某些核在低功耗/安全状态下不可访问。`Session::core` 会把 `ArmError::CoreDisabled`/`XtensaError::CoreDisabled`/`RiscvError::HartUnavailable` 统一翻译成 `Error::CoreDisabled(index)`，调用方可以跳过。

##### 7.4.3 memory port

`MemoryAccessPort` 是“不经过 core 的内存访问句柄”：

```rust
let mut port = session.memory_access_port(0)?;
port.read_32(0x2000_0000, &mut buf)?;
```

它的特点：

- 借用 `Session`，是临时句柄；用完要 drop，否则其他使用者拿不到 `Session`；
- 底层可以是 `ArmMemoryInterface`，也可以是 `Core`（`new_for_core`）；
- 主要用于 RTT：`RttTarget::for_memory_port` 可以用 memory port 的 RAM 区域，而不依赖某个核；
- 目前 `Session::memory_access_port` 只对纯 ARM（`ArchitectureInterface::Arm`）实现；`ArmWithRiscv` 与 `Jtag`（RISC-V/Xtensa）均返回 `NotImplemented`。

##### 7.4.4 Session 的共享方式

库文档建议多线程共享 `Session` 时用 `Arc<FairMutex<Session>>`，每个线程在任务之间让出。probe-rs-tools 选择了另一条路：把 `Session` 关在 RPC server 里，前端通过 `RpcClient` 串行访问。两者本质相同——**同一时刻只有一个 `Core`/`MemoryAccessPort` 借用者**。

#### 7.5 core dump

`CoreDump` 是内核状态的快照：

```rust
pub struct CoreDump {
    pub registers: HashMap<RegisterId, RegisterValue>,
    pub data: Vec<(Range<u64>, Vec<u8>)>,
    pub instruction_set: InstructionSet,
    pub supports_native_64bit_access: bool,
    pub core_type: CoreType,
    pub fpu_support: bool,
    pub floating_point_register_count: Option<usize>,
}
```

`CoreDump::dump_core(core, ranges)`：

1. `core.spill_registers()`（Xtensa 窗口寄存器需要）；
2. 遍历 `all_registers()`，逐个 `read_core_reg`；读不到的寄存器只记 debug 日志并跳过；
3. 按给定 `ranges` 读内存；
4. 记录 instruction set、core type、64 位支持、FPU 信息。

持久化：

- `store(path)`：用 `rmp-serde`（MessagePack）写文件；
- `load(path)` / `load_raw(data)`：先尝试按 ELF core 解析（ELF32/ELF64），失败再按 MessagePack 解析；
- ELF core 支持：解析 `PT_NOTE` 里的寄存器与 `PT_LOAD` 里的内存，但目前 `CoreDump::load_elf` **仅支持 `Riscv32` 和 `Xtensa`**，ARM 与 `Riscv64` 的 ELF core 会返回 `DecodingElfCoreDump("Unsupported architecture: ...")`（ARM 目标需使用 MessagePack 格式的 `.coredump`）。`CoreDump` 本身还实现了只读的 `MemoryInterface` 供离线栈展开测试复用。

用途：

- DAP 的 REPL `dump` 命令；
- `probe-rs-debug` 栈展开测试与 `probe-rs profile` 的调用栈回溯测试（`*.coredump` / `*_coredump.elf`）；
- 离线分析/问题复现：把现场 dump 回来，不需要重新连目标。

`coredump` feature 控制整个模块；`CoreDumpError` 区分文件读写、编码/解码、ELF 解析、架构不支持等。

#### 7.6 本章小结

- `Probe → Session → Core` 的所有权模型决定了 API 的用法：`Session` 是长期句柄，`Core` 是短借用；Drop 时统一清理断点和调试状态。
- attach 分会话级和内核级：`Session::new` 建通道/状态，`Session::core()` 才构造具体内核视图。
- 内核控制以 `CoreStatus`/`HaltReason` 表达；硬件断点、向量捕获、reset catch 各有架构实现；软件断点不在 `Core` 层。
- 寄存器是 `CoreRegisters` + `RegisterId` + `RegisterValue` 的强类型模型；内存是 `MemoryInterface` 多宽度读写 + `Operation` 批量。
- 多核用 `halted_access` 协调；memory port 提供不经过 core 的访问路径；`CoreDump` 把寄存器和内存变成可持久化快照。

这些抽象让 DAP、GDB、RTT、烧录、profiling 都能复用同一个 `Session`/`Core`，但也要求调用方遵守“短借用、及时 drop、不要跨线程长期持有 Core”的规则。下一章进入 RTT 与半主机，看运行中的目标如何在不停止内核的情况下输出日志、接收输入。

## 第三部分 调试与可观测性

### 第 8 章 RTT 与半主机

#### 8.1 RTT 协议：控制块、通道描述符、环形缓冲

RTT（Real Time Transfer）不是总线协议，而是一段**约定好布局的共享内存**：

```text
目标 RAM
┌──────────────────────────────┐
│ _SEGGER_RTT 控制块            │
│  "SEGGER RTT\0..."           │
│  max_up_channels             │
│  max_down_channels           │
├──────────────────────────────┤
│ up channel 0 描述符           │
│   name_ptr, buffer_ptr        │
│   size, write, read, flags    │
├──────────────────────────────┤
│ up channel 1 描述符           │
│ ...                          │
├──────────────────────────────┤
│ down channel 0 描述符         │
│ ...                          │
├──────────────────────────────┤
│ 各通道的环形缓冲（独立地址）   │
└──────────────────────────────┘
```

##### 8.1.1 控制块与通道描述符

控制块头部的关键字段：

| 字段 | 大小 | 作用 |
| --- | --- | --- |
| `id` | 16 字节 | `"SEGGER RTT\0\0\0\0\0\0"`，扫描和校验的锚点 |
| `max_up_channels` | 4 字节 | up 通道描述符数量上限 |
| `max_down_channels` | 4 字节 | down 通道描述符数量上限 |

每个通道描述符（`RttChannelBufferInner<T>`）的字段顺序是固定的：

```rust
struct RttChannelBufferInner<T> {
    standard_name_pointer: T, // 可选，指向 NUL 结尾的通道名
    buffer_start_pointer: T,  // 环形缓冲在目标 RAM 的地址
    size_of_buffer: u32,      // 缓冲大小；实际可用容量是 size-1
    write_offset: u32,        // 目标写入位置
    read_offset: u32,         // 主机读取位置
    flags: u32,               // 低 2 位是 ChannelMode
}
```

`T` 是 `u32` 或 `u64`；控制块头部的 `max_*_channels` 仍是 `u32`。因此：

- 32 位目标：描述符 6 个字段都是 4 字节，描述符大小 24 字节；
- 64 位目标：两个指针是 8 字节，其余是 4 字节，描述符大小 32 字节；
- 缓冲区大小、读写偏移、标志始终是 32 位。

`RttTarget` 保存 `is_64_bit` 和 `memory_regions`，用于选择指针宽度和验证缓冲区是否落在可访问 RAM 中。

##### 8.1.2 环形缓冲的读写协议

up 通道（target → host）：

1. 目标把数据写到 `buffer_start_pointer + write_offset`；
2. **先写数据，再推进 `write_offset`**；
3. 主机读取 `write_offset` 和 `read_offset`，只读取 `[read, write)` 之间的字节；
4. 主机读完后**推进 `read_offset`**，表示数据已被消费。

down 通道（host → target）是镜像过程：

1. 主机检查 `[write, read)` 的空闲空间；
2. 写入数据；
3. 推进 `write_offset`；
4. 目标读取并推进 `read_offset`。

环形缓冲的“满”和“空”不能只靠读写指针区分，所以可用容量是 `size - 1`；这也是文档反复强调“buffer size 比实际容量大一字节”的原因。

`ChannelMode`：

| 值 | 模式 | 目标侧语义 |
| --- | --- | --- |
| 0 | `NoBlockSkip` | 整条写不进去就跳过 |
| 1 | `NoBlockTrim` | 能写多少写多少，丢弃尾部 |
| 2 | `BlockIfFull` | 缓冲满时原地等待 |

`BlockIfFull` 对实时性有风险：如果目标在临界区里写 RTT，而主机没有及时读取，目标会卡在临界区；这也是 probe-rs 工具把默认模式设为 `BlockIfFull`、同时允许 `--rtt-channel-mode` 覆盖的原因。

##### 8.1.3 主机侧读取算法

以 probe-rs 的 `UpChannel::read` 为例：

1. 调用 `read_pointers` 读 `write_offset`/`read_offset`，并检查两者都小于 `size_of_buffer`；
2. 如果上次读完后保存的 `last_read_ptr` 与目标当前 `read_offset` 不同，说明有别的消费者/目标侧改动，返回 `ReadPointerChanged`；
3. 计算 `[read, write)` 的可读范围；因为环形缓冲可能回绕，最多读两段连续区间；
4. 把读取和 `read_offset` 回写放进 `Operation` 批量操作；
5. 读取成功后才更新 `last_read_ptr`。

`peek` 与 `read` 使用同一套逻辑，只是不推进 `read_offset`；`DownChannel::write` 也是按两段连续空闲区间写入，然后回写 `write_offset`，返回实际写入的字节数（可能短写）。

RTT 假定**单生产者/单消费者**的指针更新顺序，不使用原子 CAS 或锁；目标 RTOS/库需要在多任务写同一通道时自己加临界区。主机侧如果同时有两个消费者，`ReadPointerChanged` 就是保护机制——它不是银弹，但能避免静默丢数据。

#### 8.2 通道、缓冲区、窗口：三个概念的区别

这是使用 RTT 时最容易混淆的地方：

| 概念 | 位置 | 含义 |
| --- | --- | --- |
| **通道（channel）** | 目标控制块里的描述符 | 一条逻辑流，有编号、名称、模式和方向；up/down 各自编号 |
| **缓冲区（buffer）** | 目标 RAM | 通道对应的环形字节数组；大小在描述符中，指针必须可达 |
| **窗口（window）** | 主机 UI | 一个显示/输入面板，例如 VSCode 的 RTT Output、`cargo-embed` 的标签页、终端里的通道前缀 |

因此：

- “RTT 窗口”不是目标端的对象，也没有对应的寄存器；它只是主机决定“要不要展示这个通道”。
- 一个通道可以没有窗口（不被轮询）；一个窗口也可以显示多个通道（终端里的多通道输出）。
- DAP 的 RTT 窗口打开前，**不会轮询该通道**；这是为了避免目标侧缓冲被提前消费，导致窗口打开后看不到历史数据。
- 通道名（如 `defmt`、`Terminal`）是目标端描述符里的字符串；窗口名是主机配置/UI 的显示名，两者可以不同。

#### 8.3 probe-rs 的 RTT 实现

##### 8.3.1 定位控制块

probe-rs 支持三种定位方式：

| `ScanRegion` | 行为 |
| --- | --- |
| `Exact(addr)` | 直接在给定地址读取控制块 |
| `Ranges(Vec<Range>)` | 在给定范围内按 16 字节 magic 搜索 |
| `Ram` | 扫描目标所有非 alias 的 RAM 区域 |

核心库的 `ScanRegion::default()` 是 `Ram`。但 CLI 更保守：`parse_metadata` 会先尝试从 ELF 里找 `_SEGGER_RTT` 符号：

- 找到符号 → `ScanRegion::Exact(addr)`；
- 没找到、命令行也没给 `--scan-region` → `ScanRegion::Ranges(vec![])`，不扫描也不轮询；
- `--scan-region ram` → 扫描整个 RAM；
- `--scan-region 0x20000000` → 精确地址；
- `--scan-region 0x20000000..0x20008000` → 范围扫描。

DAP 配置中**并没有 `rttScanRegion` 字段**——DAP 仅从 ELF 的 `_SEGGER_RTT` 符号推导 `Exact(addr)`，若 ELF 中无此符号或非 ELF 则落为 `Ranges(vec![])`。这个差异很关键：**核心库默认扫描 RAM，工具链（CLI/DAP）默认依赖 ELF 符号或显式 `--scan-region`**，因为在大 RAM 上全量扫描很慢。

扫描流程：

1. 遍历 `ScanRegion` 展开后的范围；
2. 逐段 `memory.read` 读入缓冲；
3. 用 `windows(16).position(|w| w == RTT_ID)` 找 magic；
4. 每个范围最多取第一个匹配；最终如果有多个命中，返回 `MultipleControlBlocksFound`；
5. 没有命中返回 `ControlBlockNotFound`。

`Rtt::attach_at` 在定位后做完整验证：

- 头部 16 字节必须是 magic；
- `max_up_channels`/`max_down_channels` 不得超过 255（保守 sanity check）；
- 读取整个描述符表，逐个构造 `Channel`；
- 每个通道的 `buffer_start_pointer..+size` 必须完整落在合并后的 RAM 区域中，否则 `BufferNotReachable`；
- `read_offset`/`write_offset` 必须小于 `size_of_buffer`，否则 `ControlBlockCorrupted`；
- 名称指针非空时读取 C 字符串，最多 128 字节；
- `flags` 的低 2 位必须能解析成 `ChannelMode`；
- `buffer_start_pointer == 0` 表示通道未使用，会被跳过并记录 warning；指针越界/缓冲区不可达则整次 attach 返回 `BufferNotReachable`，不会静默跳过。

`RttTarget` 可以来自 `Core`，也可以来自 memory port；后者的 `memory_regions` 只包含该 port 可达的区域，`is_64_bit` 由调用方传入。

##### 8.3.2 读写与错误处理

- `Rtt::up_channel(n)` / `down_channel(n)` 按编号取通道；
- `UpChannel::read` 消费数据，`peek` 不消费；
- `DownChannel::write` 返回实际写入量，可能小于输入长度；
- `UpChannel::mode` / `set_mode` 读写 flags；
- `Rtt::find_control_block`、`attach_region`、`attach`、`try_attach_to_rtt` 提供不同粒度的入口；
- `try_attach_to_rtt` 每 50ms 重试，直到超时；`NoControlBlockLocation` 立即失败（因为没有可扫描区域）。

`RttClient`（probe-rs-tools）在此之上增加了：

- 记录控制块地址，目标初始化 RTT 后再次尝试；若持续 5 秒（`MISSING_CONTROL_BLOCK_WARNING_DELAY`）仍未出现控制块，每次 attach 会打印一次提示；
- 发现 `ControlBlockCorrupted` 或 `ReadPointerChanged` 时丢弃连接并重新 attach；
- `configure_from_loader`：如果加载器会写到控制块地址，则禁止清空 magic；
- `memory_port`：优先选择一个能同时覆盖控制块和所有缓冲区的 memory port，否则退回 core，并警告“通过 core 轮询可能会 halt 目标”；
- `configure`：按配置设置通道 mode；`defmt` 通道在没有显式配置时强制 `BlockIfFull`；
- `clean_up`：恢复被修改过的通道 mode。

##### 8.3.3 清理陈旧控制块

目标复位后，RAM 里可能残留上一次运行的 `_SEGGER_RTT` 头部，`Rtt::attach` 会误以为 RTT 已经初始化。probe-rs 用 `clear_control_block` 处理：

- `ScanRegion::Exact(addr)`：清掉完整头部（16 字节 magic + 两个通道计数字段）；
- `Ranges`/`Ram`：只清掉扫描到的 magic 16 字节；
- 找不到控制块时视为成功；
- 调用时机必须在**core halted、reset 之前**。

`RttClient::configure_from_loader` 是配套的“不要误清”逻辑：如果程序本身就是把 RTT 控制块作为静态数据烧到这个地址（例如 `defmt_rtt` 的静态 header），加载器会负责写入它，此时不应在烧录前清空；否则会出现“烧完反而找不到控制块”。

#### 8.4 工具链呈现

##### 8.4.1 `probe-rs run` / `attach`

`probe-rs run` 把 RTT 作为监控输出的一部分：

- `parse_metadata` 从 ELF 读取 defmt 表、Zephyr 日志字典、`_SEGGER_RTT` 地址；
- 创建 `RttClient`，传给烧录流程（用于清空/保留控制块）和监控流程；
- `TargetOutput` 统一管理 RTT、半主机、串口输出（串口转发以 10ms 读超时 / 50ms 尾读并行运行，终端交互中可用 `Ctrl-D` 在 RTT down 通道与串口之间切换输入目标）；
- 每个 up 通道有独立解码器：defmt 通道用 defmt decoder，Zephyr 日志通道用字典解码器，其余非 `defmt` 命名的 RTT 通道（以及半主机 `stdout`/`stderr`）均会自动检测**文本、defmt 或二进制**数据，文本流同时能识别并解码 `esp-println` 的 defmt 帧；
- 多通道时每行带 `[channel-name]` 前缀；可选择 `--rtt-up-channels`、`--rtt-channel-mode`、`--rtt-down-channel`、`--scan-region`；
- `--target-output-file` 可以把指定通道重定向到文件；
- `--list-rtt` 只列出通道然后退出；
- `--log-format` 控制 defmt 输出格式，`--no-timestamps` 关闭时间戳。

`probe-rs attach` 用于已经运行的目标：不烧录，直接 attach 后读取 RTT。它和 `run` 共享同一套 `TargetOutput` 与解码器。

RTT 的 CLI 输出不是“逐字节打印”，而是按通道读取、缓冲、解码，再按文本/二进制格式转发；因此 `TargetOutput` 里既有“原始数据”通道，也有 defmt/Zephyr 这类语义解码通道。

##### 8.4.2 `cargo-embed` 的 TUI（rttui）

`cargo-embed` 使用 `rttui` 做交互式界面：

- 每个 up 通道默认一个标签页，可在配置中隐藏/改名；
- 标签页可绑定一个 down 通道作为输入框；
- 输入写入是异步的，目标缓冲满时保留 pending，目标接收后再继续 flush；
- 每个 up 通道可以同时发布到 TCP socket；
- 默认每 50ms 轮询一次；
- 每个通道可选 `String` / `BinaryLE` / `Defmt` 数据格式，支持时间戳、defmt 源位置、日志格式；
- 配置来自项目目录下的 `.embed.toml` / `Embed.toml`（以及 `.local` 变体）或 `--config-file`，支持 profile。

`cargo-embed` 是较早的入口；`probe-rs run` 是现在推荐的非交互入口，但两者共享 `RttClient` 和通道解码逻辑。

##### 8.4.3 DAP / VSCode 的 RTT 窗口

DAP 的 RTT 是“按窗口轮询”的：

- 启动时 DAP 后端创建 RTT client，读取通道信息并发送自定义事件（通道配置、数据、提示）；
- 只有在客户端打开某个 RTT Output 窗口后，`DebuggerRttChannel.has_client_window` 才为真；
- `process_rtt_data_remote` 只轮询 `has_client_window` 的通道；
- 收到数据后按 `StreamDecoder` 解码，再通过 `rtt_output` 发送到客户端；
- down 通道写入目前是单次尝试，返回的“已接受字节数”被丢弃；目标缓冲满时会丢尾部；
- 关闭窗口不会自动清空目标缓冲，只是停止轮询；重新打开后是否能看到旧数据取决于目标缓冲是否还在。

这条设计避免“IDE 没打开窗口却把目标缓冲抽干”，代价是窗口关闭期间目标可能因 `BlockIfFull` 而阻塞。

##### 8.4.4 RPC / monitor / remote

`probe-rs serve` 暴露 RPC 后，RTT 不再是“工具内直读”，而是由 server 持有 `RttClient`：

- `RttEvent::Discovered` 告知通道配置；
- `RttEvent::Output { channel, bytes }` 传递数据；
- RPC 服务端暴露 `create_rtt_client`、`write_rtt_down`、`get_rtt_channels`、`clear_rtt_control_block`、`poll_rtt_up`、`clean_up_rtt` 六个接口；客户端通过 `SessionInterface` 的 `poll_rtt_up` / `send_to_rtt` 接入；其中 `write_rtt_down` 支持 `timeout_ms` 参数（上限 5s、每 1ms 重试）以应对目标 down 缓冲暂满的情况（当前 CLI/DAP 传 `0`，`cargo-embed` 则在客户端每 100ms 重试）；
- 同一个 session 可以由 RTT UI 与 GDB stub 共享（GDB 自己不读 RTT，但可以通过 RPC 共存）；
- 远程模式还支持把 `RttConfig`、扫描区域等配置通过 RPC 下发。

RPC 层把“谁在轮询 RTT”集中到 server，避免多个前端各自维护指针导致 `ReadPointerChanged`。但要记住：**RPC server 的 RTT client 是共享资源**，多个客户端同时调用仍要遵守“同一通道只有一个消费者”的约束。

##### 8.4.5 工具链对照

| 入口 | 轮询方式 | 交互 | 解码 | 典型用途 |
| --- | --- | --- | --- | --- |
| `probe-rs run` | 后台持续 | 终端输出，可选 down channel | defmt/Zephyr/文本/二进制 | 烧录 + 运行 + 日志 |
| `probe-rs attach` | 后台持续 | 同上 | 同上 | 连接已运行目标 |
| `cargo-embed` | 50ms 周期 | 标签页、输入框、TCP | String/BinaryLE/Defmt | 交互式观察/输入 |
| DAP | 按打开窗口 | Output 面板 + prompt | StreamDecoder | IDE 内调试 |
| RPC monitor | 按客户端请求 | 事件流 | 客户端决定 | 远程/自动化 |

#### 8.5 半主机

##### 8.5.1 触发与识别

半主机（semihosting）依赖“目标执行一条能被调试器识别的指令”：

| 架构 | 触发方式 | 停止位置/识别 |
| --- | --- | --- |
| ARM Cortex-M | `BKPT 0xAB` | DebugMonitor/调试停止，`BreakpointCause::Semihosting` |
| ARMv7-A/R | `SVC #0x123456`（ARM）/`SVC #0xAB`（Thumb） | SVC 向量，`check_for_semihosting` 按 `LR-4` 指令匹配 |
| ARMv7-A/R | `HLT #0xF000`（ARM）/`HLT #0x3C`（Thumb，`0xBABC`） | UNDEF 向量；`catch_hlt` 控制是否按半主机处理 |
| RISC-V | 三条指令：`slli x0,x0,0x1f`、`ebreak`、`srai x0,x0,7` | 在 ebreak 处停止，匹配三指令序列 |
| Xtensa | 窄 `break` 指令（OpenOCD 兼容编码） | break 停止，`check_for_semihosting` 识别 |

ARMv7-A/R 同时支持 SVC 和 HLT 两种机制：HLT 不占用 SVC，适合 bare-metal/RTOS 已经使用 SVC 的场合；`catch_hlt` 关闭时 UNDEF 向量不按半主机解释，避免和 HardFault 混淆。

识别后，`decode_semihosting_syscall` 从“参数寄存器 0/1”（ARM r0/r1、RISC-V a0/a1、Xtensa a2/a3 等由 `CoreRegisters` 的 Argument role 决定）读出 operation 和 parameter。返回值写回参数寄存器 0（`write_status`）。

##### 8.5.2 命令集

`semihosting.rs` 解码的操作包括：

| 操作 | 含义 |
| --- | --- |
| `SYS_OPEN` | 打开文件 |
| `SYS_CLOSE` | 关闭文件 |
| `SYS_WRITEC` / `SYS_WRITE0` | 写字符/写 C 字符串到控制台 |
| `SYS_WRITE` / `SYS_READ` | 按句柄读写 |
| `SYS_SEEK` / `SYS_FLEN` | 定位/取文件长度 |
| `SYS_REMOVE` / `SYS_RENAME` | 删除/重命名 |
| `SYS_TIME` | 取当前时间 |
| `SYS_ERRNO` | 取 errno |
| `SYS_GET_CMDLINE` | 取命令行 |
| `SYS_EXIT` / `SYS_EXIT_EXTENDED` | 退出并带成功/失败码 |
| 其他 | `SemihostingCommand::Unknown` |

不同系统调用的参数块格式并不相同：`SYS_OPEN`/`SYS_WRITE`/`SYS_READ`/`SYS_SEEK`/`SYS_RENAME` 等通过 `param::<N>()` 从目标内存读取 1–4 个 `u32` 参数字，而 `Buffer`（`[addr, len]`）用于 `SYS_GET_CMDLINE` 及 `UnknownCommandDetails::get_buffer()`。为防止恶意或失控目标耗尽主机内存，`semihosting.rs` 设定了明确的长度上限：

- `MAX_TRANSFER_LEN = 64 KiB`：单次 `SYS_READ`/`SYS_WRITE` 最多传输 64 KiB（返回短读写，由目标循环处理剩余部分）；
- `MAX_PATH_LEN = 4 KiB`：打开路径上限（`OpenRequest::path_is_too_long()`）；
- `MAX_STRING_LEN = 64 KiB`：`SYS_WRITE0` 字符串上限；
- `MAX_BUFFER_LEN = 16 MiB`：`Buffer` 通用缓冲区上限。

`SYS_EXIT` 的 parameter 为 `0x20026` 表示成功；其他值表示失败原因。`SYS_EXIT_EXTENDED` 读取 `[reason, subcode]`，`0x20026 + 0` 为成功，否则分别记录 exit status/subcode。

##### 8.5.3 主机侧处理

probe-rs-tools 的 `MonitorEventHandler::handle_halt`：

1. 只处理 `HaltReason::Breakpoint(BreakpointCause::Semihosting(cmd))`；
2. `ExitSuccess`/`ExitError` 返回 `MonitorExitReason::SemihostingExit`，结束运行；
3. `GetCommandLine` 在普通 monitor 中只警告“不支持”，并让目标继续（embedded-test 另行处理）；
4. `Time` 写当前时间，`Errno` 直接忽略；
5. `Unknown` 警告并继续；
6. `SemihostingFileManager::can_handle` 接管 Open/Close/Write/WriteConsole/Read/Seek/FileLength（注：`Remove` 和 `Rename` 虽被匹配，但当前**尚未实现**——仅记录 warning 并保留目标返回状态 `-1`，目录安全校验也依赖半主机不执行重命名/链接）；
7. 其他命令返回 `HaltReason::Breakpoint(Semihosting(...))`，让上层决定。

`SemihostingFileManager` 的能力与安全加固（`semihosting.rs` + `semihosting_mappings.rs`）：

- `:tt` 以 `w` 打开映射到 stdout，以 `a` 打开映射到 stderr；其他模式只警告；
- 普通文件按 `target=host` 映射打开；目标路径可以是精确文件名、前缀目录或 `^regex$` 正则；主机目标可以是文件、`tcp:host:port` 或 `unix:/path`（其中 `tcp:`/`unix:` 流只允许精确映射，不允许前缀或带捕获组的正则）；
- 正则映射禁止使用 `$0`（整段未清洗路径），且在首个捕获组前必须存在字面目录前缀；
- 目录映射经 `open_beneath` / `resolve_beneath` 校验：先规范化根目录 `root`，拒绝 `.`/`..`/根前缀等非正规路径分量，逐级检查符号链接（拒绝逃逸出 `root` 的符号链接或悬空链接），并在打开前后均拒绝非普通文件（目录、设备节点）；同时拦截 Windows 保留设备名（`CON`/`NUL`/`PRN`/`AUX`/`COM0-9`/`LPT0-9` 及尾部 `.`/空格）；
- 没有显式映射的文件不会默认落到主机当前目录，远程 `probe-rs serve` 默认设为 `HostFiles::Deny`。

处理完文件请求后，`RunLoop` 会把 core 重新 `run()`，目标从半主机调用处继续。半个服务器周期内可能出现多次 `GetCommandLine` 等请求，所以 `RunLoop` 在 core 停止时会立即重新轮询。

##### 8.5.4 `probe-rs run` 中的半主机

`probe-rs run` 启用 vector catch：

- `--no-catch-hardfault`、`--no-catch-reset`、`--no-catch-svc`、`--no-catch-hlt` 控制异常捕获；
- 半主机的 `SYS_WRITE0`/`Write` 输出作为 `semihosting:stdout`/`stderr` 通道进入 `TargetOutput`；
- `--semihosting-file` 提供上述文件映射；
- 退出码会反映到 `probe-rs run` 的退出状态；
- `GetCommandLine` 在普通运行中不实现，目标得到的 status 是 -1；需要命令行的协议（如 embedded-test）必须由专门的 handler 处理。

#### 8.6 与 embedded-test 的集成

`probe-rs run` 在发现 ELF 里有 `.embedded_test` 段和 `EMBEDDED_TEST_VERSION` 符号时，会切换到测试模式。

##### 8.6.1 两位协议版本

```text
.embedded_test 段
  EMBEDDED_TEST_VERSION (u32): 0 或 1
  v1: 每个测试用例是 12 字节 (fn_ptr, mod_path_ptr, mod_path_len)
      符号名是 JSON TestDefinition
  v0: 没有内嵌用例列表，运行时通过半主机询问目标
```

v1 由 `ElfReader` 直接解析符号，不依赖目标回复；v0 走半主机。

##### 8.6.2 v0 的半主机协议

以 `ListEventHandler` 为例：

1. 目标第一次调用 `SYS_GET_CMDLINE`；
2. 主机写入 `"list"`；
3. 目标通过一个 user semihosting operation（`0x100`）返回 JSON `TestDefinitions`；
4. 主机读取缓冲区、解析 JSON，写 status=0，返回 `Tests`；
5. 运行单个测试时，主机在 `SYS_GET_CMDLINE` 回复 `run <test-name>` 或 `run_addr <address>`；
6. 测试以 `SYS_EXIT` 成功表示 Pass，`SYS_EXIT_EXTENDED` 失败/panic handler 调用 `semihosting::process::abort()` 表示 Panic。

`RunEventHandler` 对“期望之外的中止”是严格的：core 如果是 HardFault/其他异常停止，测试直接失败，并提示 panic handler 应该调用 `semihosting::process::abort()`，而不是让测试框架看到异常。

##### 8.6.3 超时与结果

- 列测试默认 5 秒超时；
- 单个测试默认 60 秒，`TestDefinition.timeout` 可以覆盖；
- `TestOutcome` 是 `Pass`/`Panic`；`TestResult` 是 `Success`/`Failed`/`Cancelled`，再与期望结果比较；
- 测试模式下 `probe-rs run` 固定 `test_threads = Some(1)`，避免并行执行；
- `embedded-test` 的测试列表/运行结果同时通过 semihosting 输出和 RTT 日志呈现。

v1 测试模式不需要目标先返回列表，因此 `--list` 可以更快完成；v0 必须先启动目标并完成一轮 semihosting 协商。此外在 DAP 调试场景下，RPC 还提供 `test_kickoff` 辅助接口：运行目标直到命中 `SYS_GET_CMDLINE` 并自动注入 `run_addr <addr>`，便于在 IDE 中单步调试单个 `embedded-test` 用例。

#### 8.7 常见坑

##### 8.7.1 attach 时序

RTT 控制块由目标固件初始化。如果主机在初始化前就 attach：

- 找不到控制块 → `ControlBlockNotFound`；
- 如果旧固件残留了控制块 → 可能读到旧通道名/旧 buffer 大小 → 名字乱码或数据错误；
- 如果在 RTT 初始化前遇到断点/复位后立即停止 → 同样找不到控制块。

`RttClient` 会重试并在一段时间后给一次 warning；但根本解决是让固件尽早初始化 RTT，或避免在初始化前 halt。

##### 8.7.2 扫描区域

- 库的 `Rtt::attach` 默认扫描所有 RAM；工具默认只用 ELF 符号或显式 `--scan-region`；
- ELF 没有 `_SEGGER_RTT` 符号时，不指定 `--scan-region` 就不会轮询；
- 整个 RAM 扫描在大 RAM 设备上很慢，优先使用符号或精确地址；
- 多个控制块会报错，应先清理旧镜像/旧 RAM 内容。

##### 8.7.3 缓存一致性

RTT 是共享内存，调试器看到的是“内存视图”：

- Cortex-M7 等带 D-Cache 的芯片，如果 RTT 缓冲在可缓存区域，主机可能读到旧数据；
- RISC-V 有 `CacheSync` 钩子，部分目标会在内存访问前后做 writeback/invalidate；
- Xtensa 侧仍有 TODO 的 cache flush；
- 最稳妥的做法是让 RTT 控制块/缓冲位于 non-cacheable RAM，或由固件显式维护 cache。

probe-rs 不会替用户判断目标 cache 策略。

##### 8.7.4 `BlockIfFull` 与无消费者

- CLI 默认 `--rtt-channel-mode block-if-full`；
- defmt 通道在未显式配置时被强制 `BlockIfFull`；
- 如果主机崩溃/窗口关闭/没有轮询，目标写满缓冲后会阻塞；
- 实时性要求高的场合，可在 ISR 中使用的通道改成 `NoBlockSkip`/`NoBlockTrim`，或者保证主机持续消费；
- DAP 只在窗口打开时轮询，因此关闭窗口后要意识到这一点。

##### 8.7.5 多任务/多消费者

- RTT 协议本身不提供跨任务锁；同一通道的多任务写入需要目标侧临界区；
- 多个主机消费者会互相推进 `read_offset`，probe-rs 用 `ReadPointerChanged` 检测并重新 attach；
- 用 memory port 轮询时，多个 reader 仍应通过同一 RPC server 集中管理。

##### 8.7.6 通过 core 轮询可能 halt 目标

`RttClient` 会优先选择能覆盖控制块和缓冲区的 memory port；没有合适的 port 时退回 core，并警告“可能 halt 目标”。在 RISC-V/Xtensa 上，通过 core 访问内存可能需要 halt 或使用 debug abstraction，影响实时性。尽量把 RTT 缓冲放在 memory port 可达的 RAM。

##### 8.7.7 buffer size、名称与低功耗

- 可用容量是 `size - 1`；配置 0 大小的通道没有意义；
- 通道名最多读取 128 字节；超过会被截断或无 NUL 导致 `None`；
- 通道数上限被保守地限制在 255；
- 低功耗模式下调试访问可能被关闭，RTT 不会唤醒目标；
- 复位后不要依赖旧的 `read_offset`/`write_offset`，应清理控制块或重新 attach。

#### 8.8 OS 可视化现状

##### 8.8.1 目前有什么

| 能力 | 状态 |
| --- | --- |
| RTT 通道 | 有；ARM/RISC-V/Xtensa 的内存访问都能用 |
| defmt 解码 | 有；从 ELF 读取 defmt 表 |
| Zephyr 字典日志 | 有；`probe-rs-zephyr` 只解码日志 |
| FreeRTOS 任务/队列/TCB 视图 | **没有** |
| Zephyr 线程/内核对象视图 | **没有**；只有日志 |
| SEGGER SystemView / Percepio Tracealyzer | **没有** |
| DAP 线程 | 当前只返回当前调试的 core，不是任务 |
| GDB 线程 | 每个 core 一个线程，不是任务 |
| 性能分析 | `profile` 按 core/地址采样，不按任务归因 |

`probe-rs-zephyr` 的 README/API 只有 `log` 模块：它读取 `log_dictionary.json` 或 ELF 中嵌入的字典，把 RTT 通道上的字典日志还原成文本；它不读取 `_kernel`、线程链表或内核对象，也不提供任务切换时间线。

##### 8.8.2 为什么没有

- 任务/线程信息不是调试接口的标准数据，必须知道具体 RTOS 的符号、数据结构和内存布局；
- 同一个核上的任务切换对 probe-rs 来说是普通的内存写入/调度器执行，硬件只看到一个 PC；
- 必须为每个 RTOS、每个版本、每个配置（SMP、优先级继承、TCB 布局）维护解析规则；
- probe-rs 的 `Core`/DAP 抽象目前把“线程”定义为 core，而不是 OS 调度实体；
- 这类功能更适合 OpenOCD 的 RTOS 插件或 SEGGER SystemView 的工具链。

##### 8.8.3 如果要给 FreeRTOS 加任务视图

大致路径：

1. 从 ELF 读符号：`pxCurrentTCB`、`pxReadyTasksLists`、`pxDelayedTaskList`、`pxOverflowDelayedTaskList`、`xSchedulerRunning`、`uxTopUsedPriority`，以及 TCB 结构偏移；
2. 通过 `Core`/memory port 读每个 TCB 的 `pxTopOfStack`、`pxStack`、`pcTaskName`、`uxPriority`、状态/事件列表节点；
3. 把 TCB 的栈顶映射到当前 SP，构建“任务 → 栈帧/栈范围”的映射；
4. 在 DAP 侧扩展 `threads`/`stackTrace`，用任务 ID 而不是 core ID；或在 GDB stub 侧实现 RTOS-aware thread ID；
5. 用 RTT/自定义 DAP 事件输出任务切换时间线；
6. 为不同 FreeRTOS 版本/配置提供偏移配置，并在任务切换点/调度器 hook 处更新；
7. 用 `embedded-test`/测试固件验证任务列表和栈边界。

这需要新增一个 `probe-rs-freertos` 类库，而不是在 `Core` 里硬编码。

##### 8.8.4 如果要接 SystemView

SystemView 的路径是：

- 目标侧 `SEGGER_SYSVIEW` 通过 RTT 通道输出事件包；
- 主机侧需要一个 SystemView 协议解析器，识别事件 ID（任务启动/停止、ISR、队列、时间戳等）；
- probe-rs 目前只提供 RTT 字节流，不解析 SystemView 事件，也没有时间线 UI；
- 可行做法是把它作为 RTT 的“语义解码器”插件，或开发独立前端消费 `probe-rs` 的 RTT 数据。

Zephyr 的状态类似：日志已经能解码，但线程/内核对象需要额外的内核结构解析，目前没有。

#### 8.9 本章小结

- RTT 是目标 RAM 中的控制块 + 环形缓冲，主机通过调试接口轮询；控制块/缓冲区/通道/窗口是四个不同层次的概念。
- RTT 协议本身依赖单生产者/单消费者和指针更新顺序；probe-rs 提供校验、读指针变化检测、重新 attach、清理控制块和 memory port 优先选择。
- probe-rs 的 RTT 工具链覆盖 `run`/`attach`、`cargo-embed` TUI、DAP 窗口和 RPC monitor；它们共享同一套解码/轮询逻辑。
- 半主机通过架构特定的断点/异常指令触发，主机代为执行文件、控制台、时间、退出等操作；与 RTT 相比，它必须停核，适合控制台/文件/测试协议而不是高频日志。
- `embedded-test` 用半主机协商测试列表和结果：v0 走 `SYS_GET_CMDLINE` + 用户 op `0x100`，v1 直接解析 `.embedded_test` 段的符号。
- RTT 的主要坑是 attach 时序、扫描区域、cache 一致性、`BlockIfFull`、多消费者、通过 core 轮询的 halt 风险，以及低功耗/陈旧控制块。
- OS 可视化仍是大缺口：FreeRTOS/SystemView 没有，Zephyr 只有日志；DAP/GDB 的“线程”只是 core，不是 RTOS 任务。任务视图需要独立的 RTOS 解析库和 UI/协议扩展。

下一章进入调试器能力，看 DAP、GDB server、DWARF 栈展开、SVD 外设视图，以及它们和 OpenOCD 的差异。

### 第 9 章 调试器能力

#### 9.1 DAP 架构与 VSCode 集成

##### 9.1.1 分层

```text
VSCode / probe-rs debug CLI
        │  DAP JSON（stdio 或 TCP）或终端 REPL
        ▼
DebugAdapter / ProtocolAdapter（DapAdapter / CliAdapter / MockProtocolAdapter）
        │  请求分发、事件、REPL
        ▼
SessionData（每个 core 一个 CoreData）
  ├─ 仅缓存元数据级 stack_frames 显示列表
  ├─ 断点表、RTT 连接与 defmt 状态、REPL 命令
  └─ Debugger / 运行状态
        │  RpcBackend
        ▼
probe-rs RPC server（Session / Core + 每核 CoreDebugState）
  ├─ DebugInfo（DWARF 解析与 FDE 索引）
  ├─ VariableCache（Local / Static 惰性变量树）
  └─ SvdVariableCache（SVD 外设树）
        │
        ▼
探针 / 目标
```

几个关键事实：

- `probe-rs dap-server` 是 DAP 后端；VSCode 扩展通过 stdio 或 TCP 启动它；
- 即使本地运行，DAP 也通过 `RpcBackend` 访问目标，而不是直接持有 `probe_rs::Session`；真正的 `DebugInfo`、`VariableCache` 和 `SvdVariableCache` 全部驻留在 **RPC server 侧的 per-core `CoreDebugState`** 中，DAP 客户端的 `CoreData` 只保留元数据级栈帧展示缓存、断点、RTT 与 REPL 状态；
- `probe-rs debug` 是“裸终端版的 DAP 客户端”：它复用同一个 `DebugAdapter`，但用 `CliAdapter` 代替 VSCode 的 JSON 传输；
- 远程服务器模式（`remote_server_mode`）下，程序二进制、SVD、chip description 由客户端以 base64 上传，服务端物化到临时文件；DWARF 源路径按原样回传，由客户端负责解析。

`ProtocolAdapter` 抽象了“请求来自哪里”，实际实现类型有三种：`DapAdapter` / `BoxedAdapter`（`debug_adapter/protocol.rs`，负责 DAP JSON 编解码）、`CliAdapter`（`cmd/debug.rs`，负责 `probe-rs debug` 终端交互）和 `MockProtocolAdapter`（`server/debugger.rs`，供单元测试使用）；外围则由 `server/startup.rs`（stdio/TCP 启动）、`server/debugger.rs`（会话生命周期与请求循环）和 `server/session_data.rs`（per-core 状态与 attach）串联。

##### 9.1.2 launch / attach 配置

`SessionConfig` 的主要字段：

| 字段 | 作用 |
| --- | --- |
| `probe` | 探针 selector |
| `chip` / `chip_description_path` | 目标名 / 外部 YAML |
| `connect_under_reset` | attach 时保持复位 |
| `speed` / `wire_protocol` | 调试接口参数 |
| `allow_erase_all` | 允许解锁时全片擦除 |
| `attach_timeout`（JSON `attachTimeout`） | 探针占用时的 attach 重试超时（秒，`f64`） |
| `console_log_level` / `cwd` | 调试控制台日志级别与工作目录 |
| `remote_server_mode` | 远程 DAP，配合 `chip_description_data` / `program_binary_data` / `svd_file_data`（base64 上传） |
| `flashing_config` | 烧录前/后的行为 |
| `core_configs` | per-core 配置：binary、SVD、RTT、异常捕获 |

`flashing_config`：

- `flashing_enabled`、`halt_after_reset`；
- `verify_before_flashing`、`verify_after_flashing`；
- `full_chip_erase`、`restore_unwritten_bytes`；
- `format_options`。

`core_config`：

- `core_index`、`program_binary`、`svd_file`；
- `rtt_config`（`rttEnabled`、`rttChannelFormats`、`default_config`——注意 `RttConfig` 未标 `camelCase`，`default_config` 在 JSON 中保持 snake_case）；
- `catch_reset`、`catch_hardfault`、`catch_svc`、`catch_hlt`，默认都是 `true`。

`attach` 请求不能用 flashing 相关选项（`flashing_enabled`、`halt_after_reset`、`full_chip_erase`、`restore_unwritten_bytes`），配置校验会直接拒绝。

##### 9.1.3 DAP 能力

服务端声明的能力（`dap_capabilities`）包括：

- `configurationDone`、`restart`、`terminate`、`suspend`；
- hover evaluate；
- `readMemory`、`writeMemory`；
- `setVariable`；
- `disassemble`；
- `instructionBreakpoints`；
- stepping granularity；
- completions 与 ANSI styling；
- **自定义扩展**：自定义请求 `rttWindowOpened`（通知后端开始轮询某 RTT 通道），以及自定义事件 `probe-rs-show-message`、`probe-rs-rtt-channel-config`、`probe-rs-rtt-data`；此外对处于 `Sleeping` 状态的核，处理断点或检查类请求时会临时 halt 唤醒并在完成后自动恢复运行。

明确**没有**：

- 延迟栈展开（`supports_delayed_stack_trace_loading = false`）；
- 反向执行；
- RTOS 任务线程（见 9.7）；
- SVD 寄存器写入（adapter 里有 TODO，当前只读）。

`disassemble` 使用 Capstone，支持 Thumb2/A32/A64/RV32（含压缩指令）；**Xtensa 与 RV64（`Xlen::X64`）**分支目前均返回 `Unimplemented`。

##### 9.1.4 单会话、单核的现状

`SessionData` 的注释写得很明确：`SessionConfig` 允许多个 `coreConfigs`，但当前 DAP 只支持调试一个 core（TODO：允许多核）。`DebugAdapter::threads` 也只返回：

```rust
vec![Thread {
    id: core_index as i64,
    name: core_data.target_name,
}]
```

因此 DAP 的 `threads` 是“当前会话的当前 core”，不是所有 core，更不是 RTOS 任务。多核目标的这部分能力目前由 GDB server 覆盖（见 9.2/9.7）。

##### 9.1.5 栈帧和变量的缓存模型

DAP 的 `stackTrace` 服务的是“停机时缓存的 `CoreData.stack_frames`”，不会在请求 `stackTrace` 时重新展开；`startFrame`/`levels` 只在缓存里分页。变量树同理：

- halt/step 时服务端捕获寄存器、展开栈帧、建立变量索引；
- struct/数组/指针等复杂变量的子节点可以延迟展开（`VariableNodeType` + `VariableCache`）；
- 子节点需要读目标内存时，通过实时 `Core` 读取；
- 因而“变量读不到”通常是目标内存不可读/优化导致变量被优化掉，而不是 UI 缓存问题。

这种模型减少 IDE 请求延迟，但代价是栈帧不是“实时”的：栈帧缓存停留在最近一次 halt 的现场。对应到 DAP scopes，VSCode 会看到 `Static`、`Peripherals`（配置了 SVD 时）、`Registers`、`Variables` 四类视图。

#### 9.2 GDB server 与 target description

##### 9.2.1 运行方式

`probe-rs gdb` 启动 GDB stub：

- 默认监听 `localhost:1337`，`--gdb-connection-string` 可改；
- `--reset-halt`：attach 后复位并停止；
- `--gdb <path>`：自动拉起 GDB 并传 `target remote`；
- 可选 ELF 作为 `--symbols`；
- stub 运行在客户端进程里，通过 RPC 访问 `Session`，可以和其他 RPC 客户端（RTT UI、DAP）共享同一个服务端会话。

`GdbSessionContext` 在 attach 后缓存：

- target 名；
- 每个 core 的索引、名称、core type、指令集、寄存器文件；
- memory map 和 flash sector 信息。

##### 9.2.2 多核端点

GDB 端点和 core 的关系是：

- 按 `core_type` 分组；
- 每个 `core_type` 一个 GDB 端点；
- 每个端点绑定一组 socket 地址（默认端口 1337，后续端点端口递增）；
- 同一个端点里的 core 作为不同 GDB 线程（tid = core index + 1）。

因此，同类型多核（例如两个 Cortex-M 核）在一个 GDB 连接里表现为多个线程；不同类型的核（ARM + RISC-V）会得到不同端点和不同的 target description。`ThreadExtraInfo` 返回 core 名称。

##### 9.2.3 target description XML

`TargetDescription` 从 `CoreRegisters` 生成 GDB 的 `<target>` XML：

| core | GDB 架构 | feature |
| --- | --- | --- |
| Cortex-M | `armv6-m`/`armv7`/`armv7e-m`/`armv8-m.main` | `org.gnu.gdb.arm.m-profile`、可选 `m-system`、`vfp` |
| Cortex-A/R | `armv7`/`armv8-a`/`aarch64` | `arm.core`、`vfp` 或 `aarch64.core`/`fpu` |
| RISC-V | `riscv:rv32`/`riscv:rv64` | `riscv.cpu`、`fpu`（可选）、`csr` |
| Xtensa | `xtensa` | `xtensa.core`（按 xtensa GDB 固定布局） |

几个映射细节：

- Cortex-M 的 FPU 寄存器在 probe-rs 里是 `s0-s31`，GDB 需要 `d0-d15`（共 16 个双精度视图寄存器）；代码用 `TwoWordRegister` 按 `chunks(2)` 把每两个相邻 s 寄存器拼成一个 d 寄存器；
- AArch32 的 R13/R14/R15 改名为 SP/LR/PC；
- RISC-V 的 CSR 放在 `org.gnu.gdb.riscv.csr`；
- Xtensa 的寄存器布局是 GDB 编译期约定的，不能仅靠 XML 任意组织；不能读的物理寄存器（`ar16-ar63` 在当前窗口外）用 `Unavailable` 占位；
- target description 以该 GDB 端点的第一个 core 为准。

记忆体映射另发一份 `memory-map` XML，来自目标的 `MemoryRegion` 和 flash sector 列表；GDB 的 `load` 依赖它确定 flash 范围和扇区。

##### 9.2.4 GDB 支持的命令面

`RuntimeTarget` 实现的能力：

- 寄存器读写（`MultiThreadBase`、`SingleRegisterAccess`）；
- 运行/停止/单步（`MultiThreadResume`、`MultiThreadSingleStep`）；
- 硬件断点（`HwBreakpoint`）；**没有**软件断点（`support_sw_breakpoint` 返回 `None`）、**没有**硬件观察点（`support_hw_watchpoint` 返回 `None`）；
- flash `load`：`flash_erase` → `flash_write`（按 64 KiB 分块 staging）→ `flash_done`（`skip_erase`，因为已经 erase）；
- `monitor`：`info`、`reset`、`reset halt`；
- target description XML、memory map XML、线程 extra info。

GDB 自己负责：

- ELF 符号、DWARF 解析、源码级 stepping、变量/表达式求值；
- 硬件断点的源码级策略（GDB 决定在哪些地址下断点）；
- 多线程调度界面。

probe-rs GDB stub 只提供“寄存器/内存/断点/停止原因/线程/内存映射”这些底层能力。

##### 9.2.5 烧录路径

GDB `load` 的过程：

1. GDB 根据 memory map 调用 `flash_erase`；
2. probe-rs 立即通过 RPC 执行 `erase_range`；
3. GDB 对每个 section 调 `flash_write`，probe-rs 把数据分段 `load_region` 到服务端 `FlashLoader`；
4. GDB 调 `flash_done`，probe-rs 以 `skip_erase=true` 提交烧录。

这条路径把 GDB 的文件加载和 probe-rs 的 FlashLoader/FLM 算法衔接起来，但 GDB stub 本身不做 `flash_erase` 的 preverify；烧录策略完全走 GDB 的 load 语义。

##### 9.2.6 `probe-rs mi` 不是 GDB/MI

`probe-rs mi` 是机器可读的 JSON 接口，目前只有：

- `probe-rs mi meta`：版本/构建元数据；
- `probe-rs mi info`：检测到的目标信息。

它不实现 GDB/MI 协议，不能当作 GDB 前端使用。

#### 9.3 DWARF、gimli 栈展开、变量与类型渲染

##### 9.3.1 DebugInfo 的构建

`probe-rs-debug` 独立于 `probe-rs`，输入是 ELF：

- `object` 解析 ELF；
- `gimli` 加载 DWARF sections（`debug_info`、`debug_line`、`debug_frame`、`debug_abbrev`、字符串表等），处理压缩 section；
- 每个 compilation unit 建一个 `UnitInfo`，缓存 line sequence、DIE、地址范围、函数信息；
- `.debug_frame` 预先建 `FdeIndex`（按 start 排序 + 前缀最大 end），用于快速定位 PC 对应的 FDE；
- `addr2line::Loader` 作为没有 DWARF 时的符号/行号回退；
- `DebugInfo` 要求 `Send + Sync`，所以可以被 RPC server 在多个请求间共享。

##### 9.3.2 栈展开

`DebugInfo::unwind` 从当前寄存器状态出发，循环构造 `StackFrame`：

1. 用 PC 找 FDE，取 CFA/寄存器恢复规则；
2. 按 `RegisterRule`（SameValue、Offset、ValOffset、Register、Expression、Undefined 等）恢复调用者寄存器；
3. 处理 `ReturnAddressRecovery`：
   - `UnwindInfo`：按 DWARF CFI 找返回地址；
   - `CalledFrameRegister`：Xtensa 的返回地址在调用者自己的 `a0`，窗口展开时由调用帧寄存器给出。
4. 遇到异常帧时，通过 `ExceptionInterface` 解析异常处理器的保存现场，把“异常处理帧”与“异常发生帧”接起来；
5. 用 `(PC, SP)` 集合检测循环，避免坏 CFI 造成无限展开；
6. 超过 `max_stack_frame_count` 时停止；
7. 遇到不支持的 CFI 规则或缺少 DWARF（`DebugInfo::empty`）时，会回退到架构特定启发式展开（如 ARM LR/FP、RISC-V trap frame、Xtensa window save area）；若仍无信息则结束。

异常处理实现按 core 区分：

- ARMv6-M、ARMv7-M/EM、ARMv8-M；
- RISC-V；
- Xtensa；
- ARMv7-A/R、ARMv8-A 目前是 `UnimplementedExceptionHandler`。

`StackFrame` 保存 function name、source location、寄存器、PC、frame base、canonical frame address、inlined 标志、local variables；栈帧按“当前帧 → 调用者”顺序排列。

需要说明：当前实现从 `.debug_frame` 建 FDE 索引，不读取 `.eh_frame`。如果编译器只生成 `.eh_frame`，或二进制被 strip 掉 unwind 信息，就只能退回 LR/符号路径，栈展开会提前结束。

##### 9.3.3 变量模型

`Variable`/`VariableCache` 是惰性的：

- 顶层有 Static、Local、Registers 三个根；
- struct/数组/指针/枚举等子节点在需要时展开；
- 指针展开会防止递归/循环；
- 变量值从 `Core` 的内存/寄存器中按 DWARF location 计算；
- `VariableValue` 支持 `Valid`、`Error`、`Empty`，读失败显示为错误节点而不是整体崩溃。

语言支持：

- **C/C++**：整数、浮点、`_Bool`、char、位域；C++ 走同一套 C 处理，STL 容器没有专门展开；
- **Rust**：整数/浮点/`bool`/`char`/`&str`；`Option`/`Result` 变体；切片和 `&str` 通过 `(data_ptr, length)` 读取；`heapless::Vec`（含内部 `MaybeUninit`）的已初始化前缀；通过 `WRAPPER_CHAINS` 扁平化 `Cell`、`SyncUnsafeCell`、`ManuallyDrop`、`MaybeDangling`、`Wrapping`、`NonZero`、`core::sync::atomic::Atomic*`、`portable_atomic::Atomic*`、`embassy_sync` 的 `SyncUnsafeCell` 以及 `vcell::VolatileCell`（其中 `VolatileCell` 会触发 `is_side_effecting` 保护，防止检查外设结构体时意外自动读寄存器，与 SVD 的 `restricted_read` 思路一致；`NonNull` 当前并未在 wrapper 展开表中）；`Pin<&mut {async_fn_env}>` 解包与 async future 环境变量提升；Rust 泛型/引用/数组/`dyn`/函数指针的类型解析；
- **未知语言**：只能做最基本的类型/值渲染。

`Rust` 语言实现还会压缩/美化类型名（去掉 crate/module 前缀、合并 turbofish），并做 Rust symbol demangle。

##### 9.3.4 调试表达式的能力边界

DAP 的 `evaluate` 支持：

- 寄存器名（如 `pc`、`r0`、`x1`）；
- 当前/指定栈帧里的变量名（或在缓存中的 ObjectRef）；
- REPL 命令（由 adapter 侧分发）。

它**不是**完整的 C/Rust 表达式求值器：

- 不支持 `a + b`、函数调用、强制类型转换、数组下标表达式等；
- watch 表达式如果超出“寄存器名或变量名”的范围，会得到 `<invalid expression ...>`；
- GDB 侧则把表达式交给 GDB 自己解析，所以 GDB 的 watch/print 能力更强。

`setVariable` 只支持基本类型/部分 Rust 基本类型的写回；结构体字段/复杂类型写回仍有限。

##### 9.3.5 stepping

probe-rs 的 `SteppingMode`：

| 模式 | 含义 |
| --- | --- |
| `BreakPoint` | 找下一个合法 halt 位置 |
| `StepInstruction` | 单条机器指令 |
| `OverStatement` | 当前源码语句，遇到调用不进入 |
| `IntoStatement` | 单步进入调用 |
| `OutOfStatement` | 运行到当前函数返回位置 |

statement 级 stepping 依赖 DWARF line table：

- 有硬件断点单元时，把临时断点设在目标地址，运行到那里再释放；
- 没有可用断点时，退化为连续指令单步；
- 注释明确说明：没有专门处理 stepping 期间的异步中断，中断可能把执行带偏；
- 反汇编/源码 location 不完整时，会先单步一条指令，再重试（最多 10 次左右）。

DAP 的 `next`/`stepIn`/`stepOut` 分别映射到 Over/Into/Out；`step` 可按指令粒度选择 `StepInstruction`。不支持反向执行。

#### 9.4 SVD 外设视图

##### 9.4.1 加载

SVD 是 DAP 侧能力，配置在 `core_configs[].svd_file`：

- 本地模式：服务端读路径；
- 远程模式：客户端上传 base64 `svdFileData`，服务端物化到临时文件；
- `probe-rs` 的 target YAML 虽然有 `svd` 字段，但当前 DAP 并不自动使用它，通常需要在 launch config 里显式给 `svdFile`。

服务端用 `svd_parser` 解析，启用：

- `expand(true)` 和 `expand_properties(true)`：把 peripheral/device 的默认寄存器属性展开到寄存器；
- `ignore_enums(true)`：枚举值暂不展开。

解析结果存成 RPC server 侧 per-core `CoreDebugState` 中的 `SvdVariableCache`，不放进目标侧也不滞留在 DAP 客户端内存。

##### 9.4.2 树结构

层级是：

```text
Peripheral variable (root)
  ├─ Peripheral Group（若 SVD 有 groupName）
  │    └─ Peripheral
  │         └─ Register
  │              └─ Field
  └─ Peripheral
       └─ Register
            └─ Field
```

每个节点有 DAP `variables_reference`，`type` 用 register/field 的 description 描述。这个结构在会话期间缓存，**只有值**在查询时重新从目标寄存器读取。

##### 9.4.3 读取语义

- register 地址 = peripheral base + register address offset；
- register size 默认 32 位；
- 8/16/32 位寄存器按对齐方式读取（`read_word_8/16/32`），再做位移；
- field 从寄存器值中按 bit offset/width 切片，显示成二进制 + `@地址:范围`；
- `restricted_read` 为 true 时不读，返回“Register/Field cannot be read without side effects”；
- `read_action` 非空、或 access 明确不可读时，register/field 被标为 restricted；
- 如果任一 field restricted，整个 register 都标为 restricted；
- SVD 没写 access 时按可读处理（兼容部分厂商 SVD）；
- 读内存失败时返回错误字符串，不抛整个调试会话。

##### 9.4.4 限制

- 目前只做只读视图；DAP 里 SVD 寄存器/字段的写入有 TODO，尚未开放；
- 不解析枚举值（`ignore_enums(true)`）；
- 没有 GDB 侧 SVD 集成；
- SVD 文件缺失/解析失败只记录 warning，不会阻止调试；
- SVD 缓存规模可能很大，DAP scope 把它标为 `expensive`；
- GDB 的 memory map 不包含外设寄存器语义，只包含 RAM/Flash 范围。

#### 9.5 断点、异常、stepping：DAP 与 GDB 的差异

##### 9.5.1 断点

两者都只使用硬件断点：

- DAP：源码断点先通过 DWARF line table 解析成地址，再通过 RPC `set_hw_breakpoints` 设置；受限于可用断点单元数量；解析失败时返回 `verified=false` 并带提示（建议降低优化）。
- GDB：`add_hw_breakpoint` 会对该 GDB 端点的**所有 core** 设置同一个地址；GDB 自己处理源码级断点；如果硬件单元不够，会返回错误。
- 都不提供软件断点（不会往 Flash/指令内存写 `BKPT`/`ebreak` 字节），也不提供 GDB 硬件观察点；
- DAP 支持指令断点（disassembly 视图）；GDB 的断点由 GDB 侧管理。

##### 9.5.2 异常捕获

DAP 的 `catch_reset`/`catch_hardfault`/`catch_svc`/`catch_hlt` 默认开启：

- 通过 `enable_vector_catch` 配置到 ARM core；
- RISC-V/Xtensa 没有实现 vector catch 时，相关错误会被忽略/记录，不会阻止会话；
- `catch_svc`/`catch_hlt` 主要面向 ARMv7-A/R；对 Cortex-M 无意义但配置仍可存在。

GDB 侧没有 probe-rs 的 vector catch 配置入口；停止通常由断点、GDB 的 `interrupt` 或目标异常决定。

##### 9.5.3 stepping

- DAP：源码级 `next`/`stepIn`/`stepOut` 使用 `SteppingMode`；指令级 stepping 走回退路径；异步中断可能干扰。
- GDB：GDB 自己实现源码级步进，stub 只执行 `MultiThreadResume` 的 Step/Resume；`stepi` 是单指令。
- 两者都没有反向执行/记录回放。

#### 9.6 与 OpenOCD + GDB 的差异

##### 9.6.1 对比表

| 维度 | probe-rs DAP / GDB | OpenOCD + GDB |
| --- | --- | --- |
| 前端 | 自有 DAP（VSCode 扩展）+ GDB stub | 以 GDB 为主，RTOS/扩展靠 OpenOCD 配置 |
| 配置 | YAML target + FLM；DAP launch.json | OpenOCD config/tcl 脚本 + GDB |
| target description | 从 `CoreRegisters` 动态生成 XML | 由 OpenOCD target 配置生成/内置 |
| Flash | probe-rs FlashLoader/FLM；GDB `load` 走 FlashLoader | OpenOCD flash 驱动/算法；`load` 走 GDB |
| 软件断点 | 不支持 | 通常支持 |
| 硬件观察点 | GDB stub 不支持 | 通常有 |
| 源码级变量 | DAP 内置 DWARF/C/Rust 类型渲染 | GDB 自己的 DWARF/表达式引擎 |
| 任意表达式 | DAP 仅寄存器/变量名；GDB 完整表达式 | GDB 完整表达式 |
| 多核 | DAP 当前单核；GDB 按 core_type 分组、core 即线程 | 通过 SMP/多 target 配置 |
| RTOS 任务视图 | 无 | OpenOCD 有 RTOS 集成（FreeRTOS/Zephyr 等） |
| 半主机 | `run`/DAP 有专门处理；GDB stub 自身不处理 | OpenOCD 通常提供 ARM 半主机支持 |
| RTT | 原生 RTT/defmt/Zephyr | 取决于 OpenOCD 版本/配置 |
| SVD | DAP 原生外设视图 | GDB 不内置，依赖 Cortex-Debug 等前端 |
| 远程/共享 | RPC server + DAP/CLI/GDB 共用会话 | 以单 GDB 连接为主 |
| 目标覆盖 | CMSIS-Pack 生成的 YAML，覆盖面受目标库限制 | 配置脚本覆盖面广，官方/社区 target 多 |

说明：OpenOCD 的具体能力随版本/配置差异较大，表中“通常支持”指的是其生态中常见的能力，不代表每个 target 都开启。probe-rs 的 DAP 是“开箱即用的 Rust/嵌入式调试体验”，GDB 是“标准协议兼容”；两者定位不同。

##### 9.6.2 为什么 probe-rs 不做软件断点

- 软件断点要往代码内存写指令，涉及 Flash 写保护、只读段、cache 一致性、恢复原字节；
- 在带 cache 的 Cortex-M7/RISC-V/Xtensa 上，写指令内存后还需要处理指令 cache syncing；
- probe-rs 的定位是“硬件断点 + 通过调试接口操作目标”，把软件断点留给前端策略（GDB 自己会做一部分），避免在 `Core` 层引入可执行内存修改语义；
- 代价是源码级断点数量受硬件单元限制，特别在只有 2-4 个断点的 Cortex-M 上容易“断点不够”。

##### 9.6.3 GDB stub 的限制

- `GDB` 的 `monitor` 只有 `info`/`reset`/`reset halt`；
- 没有软件断点/硬件观察点；
- 没有 semihosting 处理；
- 没有 RTOS 任务视图；
- target description 按端点第一个 core 生成；
- 烧录走 GDB load + FlashLoader，功能上可用，但调试体验不如“先 `probe-rs run` 烧录，再 GDB attach”。

#### 9.7 threads 只是核、没有 RTOS 任务视图

##### 9.7.1 当前语义

| 前端 | `threads` 语义 |
| --- | --- |
| DAP | 只返回当前调试的 `core_index` 一个线程；线程名来自 `target_name`；`coreConfigs` 允许多个但当前标记 TODO |
| GDB | 同一 `core_type` 组内每个 core 一个线程（tid = index + 1）；不同类型 core 分开端点；线程名是 core 名 |
| `probe-rs profile` | 按 core 采样，不按任务 |
| SVD | 寄存器/字段，不是任务 |
| Zephyr crate | 只解码日志，不读线程/内核对象 |

因此，VSCode 里看到的线程名是 target 名，GDB 里的线程名是 core 名，不是 FreeRTOS 的 `TaskA`/Zephyr 的 `main`/`idle`。

##### 9.7.2 为什么

- 调试器只看到 CPU 当前 PC/SP/寄存器；RTOS 任务上下文由内核数据结构描述；
- 每个 RTOS 的 TCB、任务链表、优先级、状态、栈边界、SMP 实现都不同；
- 需要按版本/配置解析结构体偏移和列表节点；
- 调试器切入任务视图需要：读取内核状态、确定当前任务、列出可运行/阻塞/挂起任务、把任务栈与 frame unwind 关联；
- 这些信息还会变化，必须处理并发修改、任务切换竞态和内存一致性。

##### 9.7.3 如何补一个 RTOS 线程提供者

以 FreeRTOS 为例：

1. 从 ELF 找符号和偏移：`pxCurrentTCB`、`pxReadyTasksLists`、`pxDelayedTaskList`、`pxOverflowDelayedTaskList`、`xSchedulerRunning`、`uxTopUsedPriority`；
2. 读 TCB 的 `pxTopOfStack`、`pxStack`、`pcTaskName`、`uxPriority`、状态列表节点；
3. 从 task 列表构建任务 ID/名称/状态/栈范围；
4. 用 TCB 的栈顶作为“任务被切换出去时的 SP”，当前任务用当前 core SP/PC；
5. 为 DAP 的 `threads`/`stackTrace` 提供任务 ID 映射；为 GDB stub 提供 RTOS-aware thread ID 和 thread info；
6. 在变量视图中增加“当前任务/任务列表”scope；
7. 用真实固件测试任务创建/删除/优先级/调度切换。

Zephyr 类似，但需要解析 `_kernel`、thread list、`k_thread` 布局和当前线程指针；Zephyr 的 SMP 还要处理每 CPU 的 current 指针。

SystemView 则是另一条路径：目标通过 RTT 输出 SystemView 事件包，主机需要协议解码器和时间线 UI；probe-rs 目前没有。

##### 9.7.4 现状结论

- probe-rs 的“线程”严格等于“core”，多核 GDB 的线程支持是真实可用的；
- RTOS 任务视图目前是缺口，不是配置问题；
- 用户在 FreeRTOS/Zephyr 上能依赖的是：RTT 日志、SVD 外设、断点/栈展开、以及 Zephyr 日志解码；任务感知需要额外的 RTOS 插件或 OpenOCD 的 RTOS 支持。

#### 9.8 本章小结

- DAP 是 VSCode 后端，通过 RPC 访问 probe-rs；它提供栈帧/变量缓存、断点、RTT、SVD、内存读写和反汇编，但当前只支持一个活动 core。
- GDB server 基于 gdbstub，把同 `core_type` 的多个 core 暴露为线程，生成 target description 和 memory map，支持硬件断点和 GDB `load` 烧录；不支持软件断点、观察点和半主机。
- DWARF 由 `probe-rs-debug` 提供：gimli 解析、FDE 索引、CFI 展开、异常帧处理、惰性变量树，以及 C/C++/Rust 的类型渲染；表达式求值能力有限（DAP 仅寄存器/变量名，GDB 完整表达式）。
- SVD 只在 DAP 侧，按 peripheral group/peripheral/register/field 建树，按需读寄存器，尊重 read-action/access 的副作用保护；目前只读。
- 断点/异常/stepping 都建立在内核和 DWARF 能力上：硬件断点有限、无软件断点/观察点、无反向执行、异步中断可能影响 stepping。
- 与 OpenOCD + GDB 相比，probe-rs 的强项是开箱即用的 DAP、Rust/DWARF 体验、RTT/defmt 和 CMSIS-Pack 目标；短板是 RTOS 感知、软件断点/观察点、GDB 高级功能和更广的 target 生态。
- DAP/GDB 的“线程”只是 core；FreeRTOS/SystemView 没有任务视图，Zephyr 只有日志。补 RTOS 支持需要独立的 OS 解析层，而不是改一改 UI。

下一章进入追踪与性能分析，看 ITM/SWO、flat/callstack 采样和 benchmark 能回答什么问题、不能回答什么问题。

### 第 10 章 追踪与性能分析

#### 10.1 ITM 与 SWO

##### 10.1.1 组件与数据流

```text
DWT（数据观察点 / 异常 / PC 采样 / 周期计数）
        │
        ▼
ITM（32 个 stimulus port、timestamps、packet arbitration）
        │
        ├──► TPIU ──► SWO 引脚（UART/Manchester）
        └──► TMC（ETF/ETB，片上 RAM FIFO）──► 调试接口读回
```

几个角色不能混淆：

| 组件 | 作用 |
| --- | --- |
| DWT | 数据追踪、异常追踪、PC 采样、周期计数 |
| ITM | 把软件/硬件事件打包成 ITM packet，带可选时间戳 |
| TPIU | 把 ITM/ETM 数据格式化并输出到 trace port；SWO 是其中的串行模式 |
| TMC | Trace Memory Controller；封装 ETF/ETB，用软件模式缓冲 trace |
| SWO | Serial Wire Output，目标通过单根引脚输出 trace，探针接收 |

SWO 有两种模式：UART 和 Manchester；`SwoConfig::new(tpiu_clk)` 默认采用 `SwoMode::Uart`、`baud = 1_000_000`、`tpiu_continuous_formatting = false`。UART 模式下数据速率受 baud 限制，且 ITM 到 SWO 之间缓冲很小，短时间内的大量 trace 可能溢出；TPIU 的并行 trace port 更宽更快，但需要额外引脚和逻辑分析仪，probe-rs 当前不读取该端口。

##### 10.1.2 probe-rs 的配置路径

`Session::setup_tracing(core_index, TraceSink)` 的实际执行顺序如下（`probe-rs/src/session.rs` → `architecture/arm/component/mod.rs`）：

1. 在当前 core 上调用 `component::enable_tracing(&mut core)`，置位 `DEMCR.DWTENA`（`TRCENA`）；
2. 通过 `get_arm_components(DpAddress::Default)` 从 ROM table 收集 DWT/ITM/TPIU/SWO/TMC；
3. 若目标是 `TraceSink::Swo(cfg)` 或 `TraceSink::Tpiu(cfg)`，先调用探针接口 `interface.enable_swo(cfg)?`；
4. 调用目标调试序列的 `sequence_handle.trace_start(interface, &components, &destination)?` 钩子（例如 STM32H7 的 TraceFunnel 路由与引脚时钟配置）；
5. 调用 `component::setup_tracing(...)` 统一配置片上 CoreSight 组件：
   - `Dwt::enable()` + `enable_exception_trace()`：打开 DWT 和异常 trace，同时设置 `CYCCNTENA`/`SYNCTAP`；
   - `Itm::unlock()` 写入解锁 key `0xC5ACCE55`，`tx_enable()` 设置 `ITMENA`/`TSENA`/`SYNENA`/`TXENA`/`GTSFREQ`/trace bus ID，并打开全部 32 个 stimulus port；
   - 按 sink 落地配置：`TraceSink::Swo(config)` 优先配置独立 SWO（prescaler = `tpiu_clk / baud - 1`、引脚协议），无独立 SWO 时退回配置 TPIU；`TraceSink::Tpiu(config)` 将 TPIU 配成 serial wire 模式（port size=1）；`TraceSink::TraceMemory` 通过 TMC 进入 software FIFO 模式并清空 FIFO。

配置完成后：

- `read_trace_data()` 按 sink 读取：
  - `Swo`：从探针读 SWO 字节流；
  - `TraceMemory`：读 TMC FIFO，按 16 字节 frame 解复用，只保留 ATID 13 的 ITM 数据；
  - `Tpiu`：目前直接 panic（`Probe-rs does not yet support reading parallel trace ports`）；
- `swo_reader()` 返回实现 `std::io::Read` 的读取器；
- `add_swv_data_trace(unit, address)` 与 `remove_swv_data_trace(unit)` 允许用 DWT comparator 增删数据地址追踪（库 API，CLI 未直接暴露）；
- `disable_swv(core)` 清 `DEMCR.DWTENA`。

##### 10.1.3 片上 trace memory（ETB/ETF）

`probe-rs itm memory <coreclk>` 走 `TraceSink::TraceMemory`：

- TMC 在 software FIFO 模式下工作；
- `read_trace_memory` 按 16 字节 frame 读取，最多读到 FIFO 大小，避免 FIFO 继续填满时死循环；
- frame 里带 ATID（trace source ID），当前只提取 ATID 13（ITM），其他 ID 记录 warning 后忽略；
- 返回值是 ITM 字节流，再交给 `itm::Decoder` 解码；
- `itm memory` 用 `TimestampsConfiguration { clock_frequency: coreclk, lts_prescaler: Enabled }` 解时间戳，打印 packet 的 Debug 形式。

ETB/ETF 的大小因芯片而异，通常只有 4 KiB 量级；它适合“短时间爆发 + 事后读取”，不适合长时间连续 trace。

##### 10.1.4 SWO 输出与 CLI

`probe-rs itm swo <duration> <clk> <baud>`（注意：这里的 `<duration>` 单位是**毫秒**，而 `probe-rs profile --duration` 的单位是**秒**）：

1. `TraceSink::Swo(SwoConfig::new(clk).set_baud(baud))`；
2. `itm::Decoder` 直接包 `SwoReader`，`ignore_eof=true`；
3. 遍历 `decoder.singles()`，每收到一个 packet 就 `println!("{packet:?}")`；
4. 超过 duration 后退出。

`probe-rs itm memory` 的 `ignore_eof=false`，因为读取的是有界 FIFO。

当前 CLI 不做高级语义解码：

- 不会把 stimulus port 的字节自动拼成 `printf!` 字符串；
- 不会把 DWT 事件解释成源码级事件；
- 输出是 ITM 包（Instrumentation、Timestamp、EventCounter、PCSample 等）的 Debug 表示。

若要得到“源码级日志”，通常使用 RTT + defmt/Zephyr，而不是 ITM。

##### 10.1.5 ITM 的可用性

- 需要目标有 DWT/ITM（Cortex-M0 类通常没有 ITM/SWO）；
- 需要探针支持 SWO（`SwoAccess`）；不支持 SWO 的探针只能走 TraceMemory，或无法使用；
- 需要正确的 `tpiu_clk`/`baud`；prescaler 计算假设 `tpiu_clk >= baud`；
- 需要芯片厂商的 trace funnel/时钟配置（部分目标由 vendor sequence 的 `trace_start` 处理）；
- RISC-V/Xtensa 当前没有对应的 ITM/SWO 支持。

#### 10.2 probe-rs profile：采样与栈回溯

`probe-rs profile` 的顶层参数：

- `--flash`：先烧录；
- `--reset`：先复位所有可访问 core；
- `--duration <seconds>`：采样时长（必填）；
- 子命令 `flat` 或 `callstack`。

##### 10.2.1 flat：只统计当前 PC

`flat` 只有“当前执行函数”的分布，不展开调用栈。三种方法：

| 方法 | 机制 | 是否停核 | 适用 |
| --- | --- | --- | --- |
| `naive` | 循环 `halt → 读 PC → run` | 是 | 任意架构，最简单，扰动最大 |
| `pcsr` | 读 DWT 的 PC Sample Register | 否 | ARM，需 `TRCENA`/DWT |
| `itm` | DWT PC sampling 经 ITM/SWO 输出，解码 `PCSample` 包 | 否 | ARM，需 SWO，受带宽限制 |

`flat` 的逻辑：

1. 用 `addr2line::Loader` 从 ELF 建符号表；
2. 持续采样 PC，存入 `HashMap<u32, u64>`（当前以 32 位 PC 计数；其中 `flat itm <clk> <baud>` 会调用 `dwt.enable_pc_sampling()`，`cyctap=true, postpreset=0x3`）；
3. 结束后按 count 排序，输出前 `--limit` 个；
4. `--line-info` 额外打印文件和行号；
5. 百分比以“总采样次数”为分母。

`naive` 每次采样都停止/恢复目标，适合“快速看热点”，但会显著改变时序；`pcsr` 读取 DWT 的异步 PC 采样，开销小但采样精度受 DWT 配置影响；`itm` 通过 SWO 流拿到 `PCSample`，不 halt，但 SWO 带宽和缓冲可能丢包。

flat 的局限：

- 只有 PC，没有调用栈；
- 没有时间序列，也无法区分不同任务/中断上下文；
- 符号化只到函数/行，不能还原 inline 调用栈；
- `pcsr`/`itm` 仅 ARM；
- 统计区间由 `--duration` 控制，不是目标侧精确的时间窗口。

##### 10.2.2 callstack：停机展开调用栈

`callstack` 有两种方法：

| 方法 | 机制 | 前提 |
| --- | --- | --- |
| `naive-dwarf` | halt → 用 DWARF CFI 展开 → run | ELF 带 DWARF；异常处理按架构支持 |
| `naive-frame-pointer` | halt → 按 frame record 链走栈 → run | 编译时保留 frame pointer（Rust `force-frame-pointers=yes`，C/C++ `-fno-omit-frame-pointer`） |

关键参数：

- `--rate`：采样率，默认 2 Hz；提高会增加目标扰动，且不一定能真正达到；
- `--cores`：要采样的 core 列表，默认 `[0]`；多个 core 时**轮流**采样，不是同时采样；
- `--output-format firefox-profiler`：输出 Firefox Profiler 格式。

采样过程：

1. `DebugInfo::from_raw` 解析 ELF 的 DWARF；
2. 读取 ELF 入口地址范围，用来在 frame-pointer 展开时识别边界；
3. 每个采样间隔：
   - 选当前 core；
   - `halt(10ms)`；
   - DWARF 展开或 frame pointer 展开；
   - `run()`；
   - 记录 callstack（root 如 `Reset`/`main` 在前，越往后越接近当前执行的叶函数 PC）和时间戳；
4. 采样循环结束后，用 `fxprof` 生成 `probe-rs-profile.json.gz`；
5. 可用 `samply load probe-rs-profile.json.gz` 打开。

DWARF 展开的细节：

- 使用 `probe-rs-debug` 的 `DebugInfo::unwind`；
- 按 core type 选择 `ExceptionInterface`，处理异常帧；
- 过滤 inline frame（inline 信息在符号化时补充）；
- 最内层 PC 作为 `ProgramCounter`，调用者 PC 作为调整后的 return address；
- 展开失败时仅记录空样本并继续，不中断整个 profile（注意：该容错仅适用于 `naive-dwarf`；`naive-frame-pointer` 遇到展开错误会通过 `?` 直接中止采样）。

frame pointer 展开的细节：

- 支持 ARM `A32`/`Thumb2`/`A64`、RISC-V 32/64、Xtensa；
- 从 frame pointer 指向的 frame record 读 `(caller_fp, return_address)`，按架构应用记录偏移（ARM32/ARM64 为 `0`、RISC-V 32 为 `-8`、RISC-V 64 / Xtensa 为 `-16`）；
- 不同架构的字段顺序不同（Xtensa 是 `return_address, fp`）；
- Xtensa 展开前会先调用 `core.spill_registers()`，再以 `SP` 为基点向上遍历（`force-frame-pointers` 在 Xtensa 上可能不可靠）；
- 停止条件为 `fp == 0`、`last_fp >= fp`（非单调递增）或返回地址落入入口点范围（`entry_point_address_range`）；
- 需要编译时保留 frame pointer，否则读出的是垃圾/提前结束。

##### 10.2.3 flat 与 callstack 的对比

| 维度 | flat | callstack |
| --- | --- | --- |
| 采样内容 | 当前 PC | 完整调用栈 |
| 扰动 | naive 大；pcsr/itm 较小 | 每次 halt + 展开，扰动大 |
| 精度 | 函数/行热点 | 调用关系 |
| 时间轴 | 无 | 每个样本带时间，可生成火焰图 |
| 采样率 | 尽可能快 | `--rate`，默认 2 Hz |
| 多核 | `--core` 单核 | `--cores` 轮流 |
| ARM 专属方法 | pcsr/itm | 无（DWARF/FP 可跨架构） |
| 输出 | 终端 Top N | `probe-rs-profile.json.gz` |

#### 10.3 benchmark 与 trace

##### 10.3.1 `probe-rs benchmark`

这个命令测的是**调试链路吞吐**：

- 要求 `--address` 位于 RAM；
- 可选 `--word-size 8/32/64`、`--iterations`（默认 5）、`--min-speed`/`--max-speed`；
- 未指定 `--max-speed` 时只测当前速度；指定后会在 320/640/960/3200/6400/9600/32000/64000/96000/320000 kHz 中筛选测试；
- 测试尺寸是 1/8/32/512/8192 个 word；
- 每个迭代做：

  1. `write_8/32/64` + `flush()`；
  2. `read_8/32/64`；
  3. 校验读回数据；

- 输出每个尺寸的读写 bytes/s 及标准差；
- 数据用 `fastrand` 生成，读回逐 word 比较；失败时打印差异地址；
- 执行前会 halt core，避免目标程序干扰。

它回答的是“这个探针/速度/线材在这个芯片上能跑多少 MB/s”，不是“固件函数有多快”。高速度下的数据损坏、cable 问题、探针不支持的速度，都能通过这个命令暴露。（注：`probe-rs benchmark` 是手动测速 CLI；CI 中的历史基准回归对比则由独立脚本 `smoke-tester/bench_report.py` 完成，基于 `bench.jsonl` 历史与 3×IQR 远端异常值门槛和 10% 退化阈值判断，详见第 14 章。）

##### 10.3.2 `probe-rs trace`

`probe-rs trace <address>` 是“内存轮询”：

1. attach 后不 halt；
2. 每 50ms 读一个 `u32`；
3. 把 `(time_ms, value)` 两个 u32 以小端写到 stdout；
4. 由外部 `plot.py` 之类的工具画时间序列。

它和硬件 trace 的区别：

- 不是 ITM/SWO/ETM，不依赖 trace 组件；
- 没有目标侧时间戳，`time_ms` 是主机从启动开始的毫秒数；
- 50ms 的采样周期意味着可能完全漏掉短脉冲/快速变化；
- 只读一个 `u32`，不是任意大小/多地址；
- 读操作是同步 bus read，可能受总线/外设副作用影响。

`probe-rs trace` 适合“慢慢变化的状态（温度、计数器、状态机状态）”，不适合实时信号/事件追踪。

##### 10.3.3 trace、itm、profile、benchmark 的分工

| 工具 | 观测对象 | 时间来源 | 是否停核 | 典型用途 |
| --- | --- | --- | --- | --- |
| `trace` | 一个内存地址 | 主机毫秒 | 否 | 慢变量趋势 |
| `itm` | ITM 包（含 DWT/PC 采样） | ITM 时间戳 | 否 | 硬件事件/trace 包 |
| `profile flat` | PC 热点 | 主机采样 | naive 是；pcsr/itm 否 | 找热点函数 |
| `profile callstack` | 调用栈 | 主机时间 | 每次采样是 | 火焰图/调用关系 |
| `benchmark` | 调试链路吞吐 | 主机计时 | 是（执行前） | 测探针/线材/速度 |

#### 10.4 局限：ETM、TPIU、RTOS 时间轴

##### 10.4.1 没有 ETM 指令 trace

probe-rs 能识别 ROM table 里的 ETM 组件（`PeripheralType::Etm`），但没有：

- ETM 的配置（触发、过滤、地址范围、同步）；
- ETM 数据流合成（与 ITM 一起经 TPIU/funnel）；
- 指令 trace 解码（分支/地址/周期）；
- 代码覆盖率、执行路径、指令级时间线。

`TraceSink::TraceMemory` 虽然注释提到 “ETM”，但当前实现实际做的是配置 TMC 并提取 **ATID 13 的 ITM 数据**；ETM 的 ATID 不参与解码。`TraceSink::Tpiu` 只配置串行 SWO 模式，不支持并行 trace port 的读取。

##### 10.4.2 SWO/ITM 的物理限制

- SWO 的 UART 带宽有限；ITM 到 SWO 之间缓冲很小，短时间大量 packet 会溢出；
- `tpiu_clk`/`baud` 必须匹配目标与探针；prescaler 计算在 `tpiu_clk < baud` 时会下溢；
- Manchester 模式下速率/编码更复杂；
- Cortex-M0 类没有 ITM/SWO；
- 需要探针支持 SWO，支持程度因探针而异；
- TPIU 并行 trace 需要额外引脚和采集设备，probe-rs 当前不支持读取。

##### 10.4.3 profile 的测量偏差

- `flat naive` 每次采样都停核，会显著改变实时行为；
- `flat pcsr` 是异步 PC 采样，采样点不一定代表完整执行时间分布；
- `flat itm` 依赖 SWO 带宽，可能丢包；
- `callstack` 每次采样都 halt + 展开 + resume，2Hz 默认值已经会对实时性有明显影响；
- `callstack` 多核是轮流采样，不是同时采样；
- 采样时间来自主机，不是目标周期计数器；RTT/中断/调度延迟都会进入测量；
- DWARF 展开遇到不完整/优化后的栈可能失败，样本被丢弃；
- frame pointer 展开依赖编译选项，否则结果不可信。

##### 10.4.4 没有 RTOS 时间轴

- `profile` 的样本带 PC/调用栈，但没有任务名/优先级/状态；
- flat 只有函数热度，无法按任务/中断归因；
- callstack 的调用栈跨任务切换时会被上下文切换打乱，无法自动恢复任务栈；
- 没有 SystemView/Tracealyzer 那种任务/ISR/队列/信号量时间线；
- Zephyr 目前只有日志解码，没有线程调度/内核对象视图；
- FreeRTOS 没有任务/队列/TCB 解析。

##### 10.4.5 没有覆盖/连续追踪

- 没有指令级 coverage；
- 没有分支历史/执行路径；
- 没有连续的多核同步 trace；
- ITM 只有 CLI/库路径，没有接入 DAP/IDE 的时间线面板；
- 没有周期计数器/性能计数器的 CLI 展示；
- DWT 数据 trace 只有库 API（`add_swv_data_trace`），CLI 没有对应命令；
- 没有 ETM/PTM 的触发/过滤/解码；
- 没有与外部 trace 工具（SystemView/Percepio/ETM 解码器）的集成。

##### 10.4.6 与 RTT 的边界

RTT 是“目标主动写、主机轮询”的内存通道，适合日志和交互；ITM/SWO 是“目标硬件流式输出、探针接收”，适合高频事件。两者不是替代关系：

- RTT 不依赖目标 trace 组件，但依赖 RAM 和主机轮询；
- ITM/SWO 需要目标 trace 硬件和探针支持，但不需要主机轮询 RAM；
- probe-rs 对 RTT 的支持更完整（工具链/解码/OS 日志），对 ITM 只提供包级能力；
- 对“高频日志”，RTT + BlockIfFull/足够大缓冲通常更实用；对“时间戳事件”，ITM 更合适。

#### 10.5 本章小结

- ARM trace 链路是 DWT → ITM → TPIU/SWO 或 TMC；probe-rs 能配置 DWT/ITM/TPIU/SWO/TMC、读取 SWO 字节流和 TMC FIFO，但不做 ETM 指令 trace。
- `probe-rs itm` 只有 `memory`（TMC/ETF）和 `swo` 两个来源；输出是 ITM packet 的 Debug 形式，不做高级 printf 语义解码。
- `probe-rs profile` 提供 flat（PC 热点：naive/pcsr/itm）和 callstack（DWARF/frame pointer）两类采样；callstack 输出 Firefox Profiler 格式。
- `probe-rs benchmark` 测调试链路吞吐，不是固件性能；`probe-rs trace` 是 50ms 的单地址内存轮询，不是硬件 trace。
- 当前最大缺口是 ETM 指令 trace、TPIU 并行 trace、RTOS 时间轴和连续多核同步采样；这些能力需要额外的解码器、协议和 OS 感知层。
- 选工具的原则：看热点用 flat；看调用关系/火焰图用 callstack；看慢变量用 trace；测探针/线材用 benchmark；看 ITM 硬事件用 itm；高频日志优先 RTT + defmt/Zephyr。

下一部分进入工具与工程化：先看 CLI、multicall 外壳与工作流配置，再展开 RPC 远程调试、厂商插件以及测试与发布体系。

## 第四部分 工具与工程化

### 第 11 章 CLI 与工作流

#### 11.1 multicall 设计与 cargo-flash、cargo-embed 兼容外壳

##### 11.1.1 三个入口，一套实现

`probe-rs-tools` 提供三个二进制：

- `probe-rs`：主 CLI；
- `cargo-flash`：Cargo 子命令外壳；
- `cargo-embed`：Cargo 子命令外壳。

`probe-rs` 在解析参数之前会做一次 multicall 检查：

```rust
if let Some(args) = multicall_check(&args, "cargo-flash") {
    return cmd::cargo_flash::main(args, config).await;
}
if let Some(args) = multicall_check(&args, "cargo-embed") {
    cmd::cargo_embed::main(args, config, utc_offset).await;
    return Ok(());
}
```

`multicall_check` 识别两种形式：

1. 可执行文件名（`argv[0]` 的文件干）是 `cargo-flash`/`cargo-embed`；
2. 第二个参数是 `cargo-flash`/`cargo-embed`，即 `probe-rs cargo-flash ...`。

`cargo-flash` 和 `cargo-embed` 这两个独立二进制的源码非常短：

1. 把 `argv[0]` 改成 `cargo-flash`/`cargo-embed`；
2. Cargo 调用 `cargo flash` 时会注入第一个参数 `flash`，外壳把它删掉；
3. 启动 `probe-rs`，把参数原样传过去；
4. Unix 上用 `exec`，Windows 上 `spawn` 并等待，把退出码传回；
5. 找不到 `probe-rs` 时打印明确提示并退出 99。

因此：

- `cargo flash` → Cargo 启动 `cargo-flash` → 外壳启动 `probe-rs` → `probe-rs` 识别 `cargo-flash` → 进入 `cargo_flash` 实现；
- `cargo embed` → 同理进入 `cargo_embed`；
- 也可以直接 `probe-rs cargo-flash ...`，等价于 `cargo flash ...` 的内核路径。

这套设计的好处是**只有一个需要维护的调试/烧录实现**；代价是安装时必须同时提供 `probe-rs` 以及两个外壳二进制，且外壳依赖 PATH 中的 `probe-rs`。

##### 11.1.2 cargo-flash

`cargo-flash` 的职责是“构建并烧录”，不带交互 UI：

- 有 `--path` 时直接烧录给定文件；
- 没有 `--path` 时用 `CargoOptions` 调用 Cargo 构建，并用 `build_artifact` 取产物；
- `--target` 用于推断镜像指令集（`cargo_target`），最终传给 `cli::flash(..., image_instr_set)` 做镜像与目标芯片的指令集兼容性检查（`attach_probe` 本身只接收 `elf_meta = None`）；
- 烧录后支持 `--reset-halt`；
- 支持 `--work-dir`、Cargo 参数、探针/芯片参数、下载/格式选项；
- 支持远程 `--host`/`--token`；
- 出错时通过 `render_diagnostics` 输出更友好的 Cargo/探针诊断，而不是只打印 anyhow 栈。

`cargo-flash` 只做烧录，不负责 RTT/调试；它的价值是给“只想把程序写进芯片”的 Cargo 项目一个最短路径。

##### 11.1.3 cargo-embed

`cargo-embed` 比 `cargo-flash` 多了：

- 交互式 RTT TUI（标签页、输入、通道格式、TCP 发布）；
- 内嵌 GDB server 配置；
- 更完整的 `.embed.toml` 配置和 profile；
- 远程连接配置（`Remote.host`/`token`）。

`cargo-embed` 与 `probe-rs run` 有大量重叠。README 明确说明：

- `probe-rs run` 是推荐入口；
- `cargo-embed` 预计会被逐步淘汰，新项目应优先用 `probe-rs run`。

因此 `cargo-embed` 主要服务于已经使用它的旧项目，以及需要 rttui 交互功能的场景。

#### 11.2 命令地图

##### 11.2.1 烧录与构建

| 命令 | 用途 |
| --- | --- |
| `probe-rs run <ELF>` | 烧录、复位、流式输出 RTT/defmt/Zephyr/串口/半主机（`--semihosting-file` 支持精确/前缀/`^regex$`/`tcp:`/`unix:`）；可自动切换为 embedded-test；固件退出码通过 `FirmwareExited` 直接透传 |
| `probe-rs download` | 只下载镜像；原 `--dry-run` 与 `--reset` 已移除，改为 `--start`（仅在需要时复位启动），并新增 `--ram-chunk-size`、`--prefer-flash-algorithm`、`--preverify`、`--read-flasher-rtt` |
| `probe-rs verify` | 校验目标内容，不匹配时以退出码 1 返回失败 |
| `probe-rs erase` | 整片擦除 |
| `probe-rs reset` | 复位目标，支持 `--method <pin\|core>`（未接复位线时 `pin` 报错） |
| `probe-rs read` / `write` | 读写目标内存 |
| `cargo flash` | Cargo 构建 + 烧录 |
| `cargo embed` | Cargo 构建 + 烧录 + RTT/GDB/TUI |

`run` 与 `download` 的区别：`run` 会建立监控循环、处理 RTT/半主机/测试协议，并在固件退出时返回（`--catch-reset`/`--catch-hardfault` 默认开启并已弃用，关闭需用 `--no-catch-*`）；`download` 只做烧录，不进入运行监控。

##### 11.2.2 调试

| 命令 | 用途 |
| --- | --- |
| `probe-rs dap-server` | DAP 后端（默认 stdio，传 `--port`/`--ip` 切多会话 TCP 模式，每个连接建独立 RPC 客户端；`--single-session` / `--vscode` 限制单会话） |
| `probe-rs gdb` | GDB server（仅本地 RPC） |
| `probe-rs debug` | 终端里的交互/脚本调试器，复用 DAP 适配器；支持 `--launch`、可重复的 `-c`/`--command <CMD>`（可非交互执行如 `-c quit`）、`--no-rtt`、`Ctrl-D` 在 `Debug Console>` 与 RTT 通道间切换 |
| `probe-rs mi info/meta` | 机器可读 JSON，不是 GDB/MI |

`probe-rs debug` 的“调试器”指的是请求/事件循环，不是完整的 IDE；复杂变量/断点体验仍以 DAP 前端为主。

##### 11.2.3 观测

| 命令 | 用途 |
| --- | --- |
| `probe-rs attach` | 连接已运行目标，输出 RTT/日志 |
| `probe-rs trace` | 50ms 周期轮询一个内存地址 |
| `probe-rs itm` | ITM trace（SWO 或片上 trace memory） |
| `probe-rs profile` | flat/callstack 采样 |
| `probe-rs benchmark` | 探针/链路吞吐 |
| `probe-rs chip` / `info` / `list` | 目标/探针信息；`info` 支持 `-v`/`--verbose`、`--target-sel <HEX>`（SWD multidrop）、`--scan-chain <IR_LEN,...>` 与 cJTAG 探测 |
| `probe-rs complete` | shell 补全 |

这些命令里，`trace`/`itm`/`benchmark`/`profile` 当前不是远程命令，需要本地探针访问；`attach`/`run`/`info` 等可以通过 RPC 远程执行。

##### 11.2.4 远程与工具

| 命令/选项 | 用途 |
| --- | --- |
| `probe-rs serve` | 启动远程 RPC server |
| `--host` / `--token` | 连接远程 server |
| `probe-rs mi meta` | 版本/构建元数据 JSON |
| `probe-rs mi info` | 自动识别的芯片名 JSON |

`probe-rs serve` 是 server，不是客户端；其余远程工作通过全局 `--host`/`--token` 完成。具体 RPC 细节见第 12 章。

#### 11.3 cargo run runner 工作流

##### 11.3.1 配置方式

在 `.cargo/config.toml` 中给目标加 runner：

```toml
[target.'cfg(all(target_arch = "arm", target_os = "none"))']
runner = "probe-rs run --chip nRF52840_xxAA"
```

之后：

```bash
cargo run
```

Cargo 会：

1. 构建目标二进制；
2. 用 `runner` 命令 + 构建出的 ELF 路径作为参数运行；
3. 等待 runner 退出，并传递退出码。

于是 `probe-rs run` 同时承担：

- 烧录；
- 复位/启动；
- RTT/defmt 解码；
- 半主机/控制台；
- embedded-test 测试模式；
- 固件退出码到 Cargo 退出码的映射。

##### 11.3.2 与 probe-rs 配置的关系

runner 里的参数是**命令行参数**，不是 `.probe-rs` 配置的替代品：

- 芯片名可以通过 `--chip` 给出，也可以通过 ELF 的 `.probe-rs.chip` 元数据给出；
- 探针选择/速度/协议可以来自命令行、探针表或 presets；
- `probe-rs` 的 `--preset`/`.probe-rs` 配置对 runner 同样生效；
- runner 的 `cargo` 参数（例如 `--release`、`--target`）由 Cargo 处理，不是传给 `probe-rs`。

对于多目标/多芯片项目，可以按 target cfg 写多个 runner，或者用 presets 区分探针。

##### 11.3.3 优缺点

优点：

- 一个命令覆盖“构建 → 烧录 → 运行 → 看日志”；
- 与 Cargo 的目标构建、profile、feature 选择完全一致；
- 退出码语义清晰：固件正常退出 → Cargo 成功；异常/错误 → 非零。

注意点：

- `probe-rs run` 是二进制，必须能从 Cargo 的 PATH 找到；
- runner 配置是 Cargo 配置，不是 probe-rs 配置；
- `cargo run` 不会自动追加 `--probe`；多探针环境需在 runner 参数或 `.probe-rs` 探针表/配置中指定；
- 如果固件停在非半主机断点/异常，`probe-rs run` 会把它当作意外停止并返回错误，不会进入交互式调试；需要调试时应改用 DAP/GDB/`probe-rs debug`；
- 不是所有目标/固件都支持 RTT/defmt；没有 RTT 时 `run` 只做烧录/运行，不会报错退出。

#### 11.4 配置系统、日志与诊断报告

##### 11.4.1 `.probe-rs` 配置

`load_config` 会在以下位置查找 `.probe-rs.toml`、`.probe-rs.json`、`.probe-rs.yaml`/`.yml`：

1. 用户 home 目录；
2. `probe-rs` 可执行文件所在目录；
3. 当前工作目录。

后面的文件覆盖前面的配置。注意：`load_config` 的注释提到会搜索 cwd 及其父目录，但当前实现只显式加入了 `.`（以及 home/可执行文件目录）；如果依赖父目录配置文件，需要以实际行为为准。配置结构：

```toml
# 远程 server 的配置（remote feature）
[server]
address = "0.0.0.0"
port = 3000

[[server.users]]
name = "alice"
token = "..."
access = "all"

# 命令行快捷参数
[presets.default]
chip = "nRF52840_xxAA"
probe = "0d28:0204"

[presets.release]
chip = "nRF52840_xxAA"
# ...

# 按探针 selector 的配置
[probes."0403:6010-1"]
speed = 4000
protocol = "swd"

[probes."1a86:55dd"]
protocol = "swd"
reset_line_connected = true
```

##### 11.4.2 presets

`presets` 是一个 `HashMap<String, HashMap<String, Value>>`，每个 preset 是一组 `--key=value` CLI 参数：

- `--preset <name>` 选择 preset；
- 如果配置里有 `default` 且没有显式 `--preset`，使用 `default`；
- 用户显式给出的 CLI 参数优先，不会被 preset 覆盖；
- preset 会先被验证是否对当前子命令合法，再追加到参数列表；
- 环境变量的优先级按帮助说明：显式命令行 > preset > 环境变量。

preset 适合固化“芯片 + 探针 + 速度 + 常用参数”，避免每次输入长命令。

##### 11.4.3 探针表

`probes` 的 key 是 `DebugProbeSelector`（匹配特异性按 `VID:PID:serial` > `VID:PID-interface` > `VID:PID` 排序，`deny_unknown_fields` 并拒绝含大小写变体的重复 selector）：

- `speed`：默认速度；
- `protocol`：`swd`/`jtag`/`cjtag`（解析为 `WireProtocol`）；
- `reset_line_connected`：是否接了 nRESET；
- `driver`：CH347/FTDI 驱动专属配置（例如 FTDI 的 UART 通道选择）；
- `serial`：目标串口的 baud/DTR/RTS/替代 USB 串口或 OS 设备名。

**探针表属于 server 所在机器**：远程模式下，客户端只能请求打开某个探针/串口，不能改变 server 端驱动配置或串口参数。这避免了远程用户推断/篡改实验台硬件连接。

##### 11.4.4 cargo-embed 的独立配置

`cargo-embed` 使用 `.embed.toml`/`Embed.toml`（及 `.local` 变体）和 figment profile：

- 配置中包含 RTT、GDB、flashing、probe、chip、远程连接（`[<profile>.remote] host / token`）等；
- 支持位置参数 `[config_profile]` 选择 `Embed.toml` 的 figment profile、`--config-file` 指定文件，并同时支持 `--preset` 加载 `.probe-rs.toml` 中的 CLI preset；
- 与 `.probe-rs` 配置是两套格式/语义，迁移时需要注意。

##### 11.4.5 日志

全局选项：

- `--log-file <path>`：写日志到指定文件；
- `--log-to-folder`：写日志到 default data directory，保留最近 20 个 `.log` 文件；
- `--report` 存在时强制启用日志文件。

日志实现：

- 控制台输出是 compact format，不带时间，写入时避开 progress bar/REPL prompt；
- 文件输出是 JSON，包含 file、line、span 事件；
- 默认日志级别来自 `RUST_LOG`，没有设置时默认 `WARN`；
- 某些子命令（如 `cargo-flash --log`）提供显式级别参数；显式默认值会覆盖 `RUST_LOG`；
- 日志和终端输出都通过 `ProgressBarWriter`/`PROMPT_WRITER` 与进度条/交互提示协调。

##### 11.4.6 诊断报告

`--report[=<PATH>]`（或 `-r[=<PATH>]`）是全局选项：

- 传路径时**必须使用等号**（`require_equals = true`，如 `--report=./out.zip`），不带路径默认 `./report.zip`；
- 只有在命令失败时才生成，但生成完成后 `compile_report` 会返回 `Ok(())`（进程退出码为 0，在脚本/CI 中需注意）；
- 只对本地会话生成；远程错误直接返回，不打包报告；
- 如果指定 `--report`，会自动启用日志文件；
- `elf.elf` 仅在 `download`/`run`/`attach`/`verify` 四个子命令下附带。

zip 内容：

```text
meta.json   版本、commit、arch、os、命令、ELF 路径、日志路径、错误
elf.elf     命令涉及的 ELF（如果有）
log.txt     日志文件（如果有）
```

生成后打印 `https://github.com/probe-rs/probe-rs/issues/new?...`，把 report JSON 作为 issue body 的一部分。

使用注意：

- 报告包含 ELF、完整命令和日志，可能含源码路径/符号信息；上传前应检查；
- 远程模式下没有 report，需要先在客户端保存日志/输出；
- `--report` 不是“自动修复”，只是把定位问题需要的现场信息打包。

#### 11.5 本地与远程一致性

##### 11.5.1 同一套 RPC 路径

`probe-rs` 的行为由 `run_app` 统一：

- 本地：创建一个进程内 RPC server（`RpcApp::create_server(16, ProbeAccess::All, ProbeBroker, HostFiles::Allow)`），再用 `RpcClient::new_local_from_wire` 连接；
- 远程：`--host` 连接 `probe-rs serve`，带可选 token；
- 两种情况下，子命令拿到的都是同一个 `RpcClient`/`SessionInterface`，因此烧录、调试、RTT 等业务逻辑不需要分叉。

本地路径的价值：

- 不需要真的监听端口；
- 和远程走相同的 handler、schema 与限制；
- 测试可以用同样的 RPC 机制注入 `FakeProbe`。

##### 11.5.2 哪些命令支持远程

`Subcommand::is_remote_cmd` 当前包括：

- `list`、`read`、`write`、`reset`、`chip`、`info`；
- `download`、`attach`、`run`、`erase`、`verify`；
- `debug`、`dap-server`；
- `mi info`（但 `mi meta` 是本地命令）。

不包含：

- `gdb`（GDB stub 当前使用本地 RPC server）；
- `trace`、`itm`、`benchmark`、`profile`（需要本地探针/Registry/Lister 访问）；
- `complete`、`serve`；
- `mi meta`（本地元数据）。

`cargo-flash` 自己支持 `--host`/`--token` 命令行参数（及环境变量 `PROBE_RS_REMOTE_HOST`/`PROBE_RS_REMOTE_TOKEN`）并通过 RPC 上传烧录产物；`cargo-embed` **没有** `--host`/`--token` CLI 参数，而是仅通过 `Embed.toml` 的 `[<profile>.remote]` 配置连接远程 server。

##### 11.5.3 本地与远程的差异点

| 维度 | 本地 | 远程 |
| --- | --- | --- |
| 探针访问 | 进程内 `ProbeAccess::All` | 按 server 用户权限（All/Allow/Deny） |
| 半主机文件访问 | `HostFiles::Allow` | `HostFiles::Deny` |
| 文件上传 | 不读本地文件，server 直接读路径 | 客户端上传（内容寻址缓存） |
| 报告 | 可生成 `--report` | 不生成 |
| 探针表/串口配置 | 当前机器 | server 机器的配置，客户端不可改 |
| 会话共享 | 一个进程内多个子系统可共享 | 不同 RPC 连接各自拥有会话，靠 broker 序列化探针 |
| 命令集合 | 全部 | 仅 `is_remote_cmd` 标记的命令（以及 DAP 特殊路径） |

因此，“本地和远程用同一套实现”不等于“所有命令在远程都有相同语义”。远程更多是一个**探针/会话代理**，不是把整个客户端环境搬过去。

##### 11.5.4 远程使用示例

```bash
# server（实验台主机）
probe-rs serve

# 客户端
probe-rs run --host ws://lab-host:3000 --token "$TOKEN" --chip nRF52840_xxAA app.elf
probe-rs dap-server --host ws://lab-host:3000 --token "$TOKEN"
```

支持 `ws://`、`wss://`、`ssh://`、`socket://` 形式的 `--host`；认证、探测租约和文件上传见第 12 章。

#### 11.6 本章小结

- `probe-rs`/`cargo-flash`/`cargo-embed` 共享一套实现，后两者是薄外壳；`cargo run` runner 直接调用 `probe-rs run`，是另一条更简单的集成路径。
- 命令地图覆盖烧录、调试、观测、远程和工具；`run` 是主入口，`cargo-embed` 是旧交互入口，TUI 能力正在被 `probe-rs run` 取代。
- `.probe-rs` 配置支持 presets 和探针表，`cargo-embed` 另有 `.embed` 配置；探针/串口配置属于 server 端。
- 日志写入 JSON 文件，诊断报告打包 meta/ELF/log/error；报告只在本地生成，且包含敏感/大文件，上传前要检查。
- 本地命令通过进程内 RPC，远程命令通过相同协议；但远程命令集合是 `is_remote_cmd` 的子集，`gdb`/`trace`/`itm`/`profile`/`benchmark` 等当前仍要求本地执行。

下一章展开 RPC 与远程调试，说明 postcard-rpc、schema 校验、传输方式、鉴权、probe broker 和上传缓存。

### 第 12 章 RPC 与远程调试

#### 12.1 postcard-rpc 协议与 schema 校验

##### 12.1.1 分层

```text
probe-rs-tools (CLI/DAP/GDB)
        │  typed client methods
probe-rs-rpc-client
        │  postcard-rpc client
        │  transport: memory / websocket / unix / ssh
        ▼
probe-rs-tools RPC server (RpcApp)
        │  handlers → Session / Core / Probe
        ▼
probe-rs core / probe drivers
```

相关 crate：

| crate | 作用 |
| --- | --- |
| `probe-rs-rpc` | wire 类型、endpoint/topic 定义、传输实现、错误/状态类型 |
| `probe-rs-rpc-client` | `RpcClient`、`SessionInterface`、`CoreInterface`、SSH/上传缓存/schema 校验 |
| `probe-rs-tools` | 服务端 handler、`RpcApp`、`ProbeBroker`、`probe-rs serve` |
| `probe-rs` | 被 RPC handler 调用的核心库 |

`probe-rs-rpc` 用 `postcard_rpc::endpoints!` 和 `topics!` 宏声明接口：

```rust
endpoints! {
    list = ENDPOINT_LIST;
    | EndpointTy | RequestTy | ResponseTy | Path |
    | ...
    | FlashEndpoint | FlashRequest | NoResponse | "flash/flash" |
    | CoreHaltEndpoint | CoreHaltRequest | CoreInfoResponse | "core/halt" |
    ...
}

topics! {
    list = TOPICS_OUT_LIST;
    direction = TopicDirection::ToClient;
    | TargetInfoDataTopic | InfoEvent | "info/data" | |
    | ProgressEventTopic  | ProgressEvent | "flash/progress" | |
    | RttTopic            | RttEvent | "rtt" | |
    | SemihostingTopic    | SemihostingEvent | "semihosting" | |
    | SerialTopic         | SerialEvent | "serial" | |
}
```

接口面共 **69 个 endpoint**、1 个 `ToServer` topic（`CancelTopic`）与 5 个 `ToClient` topic，按路径大致分：

- `probe/*`：列出/选择/attach 探针；
- `cores/*`、`core/*`：halt/resume/status、寄存器、step、断点、vector catch、core dump、反汇编、semihosting；
- `memory/*`：8/16/32/64 位读写和字节读写；
- `flash/*`：创建 loader、加载区域、烧录、擦除、校验、启动；
- `create_rtt`、`rtt/*`：创建 RTT client、通道查询、轮询 up、写入 down、清理控制块与恢复模式（共 6 个接口）；
- `serial/write` 与 `monitor`：目标串口写入、运行循环与 RTT/半主机/串口事件流；
- `stack_trace/*`、`debug_state/*`：栈跟踪、变量、SVD、断点解析、调试信息加载；
- `tests/*`：embedded-test 列表/运行/kickoff；
- `temp_file/*`：远程文件上传；
- `chips/*`、`target/*`、`info`、`reset*`：目标/注册表/信息。

##### 12.1.2 序列化与 schema 校验

`postcard-rpc` 用 postcard 二进制序列化，请求/响应类型通过 `postcard-schema` 生成 schema：

- 客户端有一套由 `ENDPOINT_LIST`/`TOPICS_IN_LIST`/`TOPICS_OUT_LIST` 生成的期望 schema；
- 远程连接建立后调用 `check_compatibility`（本地 in-process 由同一构建生成，测试中会显式校验）；
- 客户端请求服务端的 `get_all_schemas`，服务端通过 subscription 推送所有 type/endpoint/topic 记录；
- 客户端据此构造实际 `SchemaReport`；
- 比较规则：

| 维度 | 比较方式 |
| --- | --- |
| types | 类型集合完全相同 |
| endpoints | path + request/response key 完全匹配（忽略列表顺序） |
| inbound topics | path + key 完全匹配 |
| outbound topics | path + key 完全匹配 |

不匹配返回 `ClientError::IncompatibleServer`。

这里没有单独的“协议版本号”字段：

- 兼容性完全由**类型/接口的 schema 指纹**决定；
- 类型布局改变、字段增删、endpoint 增删都会导致不兼容；
- 如果类型相同但语义变了（例如同一个 `u32` 字段含义改变），schema 校验无法发现；
- 因此客户端和服务端通常应来自同一版本；跨版本部署要自己保证语义兼容。

本地 server 也有一套相同 schema；测试会验证 in-process server 与 client schema 一致。

##### 12.1.3 分帧与限制

传输层在每条消息前加 little-endian `u32` 长度：

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `MAX_LOGIN_LEN` | 4 KiB | 登录/认证阶段单条消息最大长度 |
| `MAX_REQUEST_LEN` | 1 MiB | 登录后 server 接受的最大客户端消息 |
| `MAX_REPLY_LEN` | 256 MiB | 客户端接受的最大 server 消息 |
| reply piece | 1 MiB | WebSocket 回复分片大小，便于在分片间发 ping |
| upload chunk | 512 KiB | 文件上传分块大小 |
| `SERVER_DEPTH` | 16 | server 请求通道深度 |
| `CLIENT_TIMEOUT` | 30 s | WebSocket ping/读取超时 |

客户端发送大文件时分块；server 用 `Deframer` 处理任意 chunk 切分/合并，并检查前缀长度，超限则断开。WebSocket 连接期间每 1/3 超时时间 ping 一次（定时器采用 `MissedTickBehavior::Delay` 防止卡顿后突发 ping，并在 `biased; select!` 中优先处理读/ping），连续无响应会被断开；正常关闭时客户端经 `Closer` 发送 WebSocket close 帧（2 秒超时），便于服务端区分优雅退出与链路断开。

##### 12.1.4 错误与取消

- endpoint 的返回类型是 `RpcResult<T>`，错误通常是字符串（`RpcError`），跨 RPC 后丢失强类型错误的具体 variant；
- 大文件/长时间操作通过 blocking task 执行，避免阻塞 RPC 事件循环；
- 客户端可向服务端发送 `TOPICS_IN_LIST`（`TopicDirection::ToServer`）中的 `CancelTopic`（路径 `"cancel"`）：服务端 `cancel_handler` 触发当前 `CancellationToken` 并用 `std::mem::take` 换入新 token 供后续请求使用；连接断开时 `RpcContext::drop` 同样会取消 token，释放 session 和 probe lease；
- RPC 是“控制面 + 事件流”，不是通用 HTTP/REST；请求-响应与订阅 topic 的模型更适合调试器。

#### 12.2 传输层

##### 12.2.1 四种传输

| 传输 | 入口 | 适用场景 | 关键点 |
| --- | --- | --- | --- |
| memory | 进程内 channels | 本地命令、测试 | 无网络/认证；server 与 client 同进程 |
| WebSocket | `ws://`、`wss://` | 局域网/实验台 | `/worker` endpoint；challenge 认证；可选 TLS（需外部终止） |
| SSH | `ssh://` | 跨机器、免暴露端口 | 启动 `ssh -W`，通过 stdio 跑 WebSocket |
| Unix socket | `socket://` | 本机隔离/容器 | 文件系统权限；无 token 认证；Unix only |

##### 12.2.2 WebSocket

- server 用 Axum 提供 `/` 状态页（未认证）和 `/worker` WebSocket；
- server 在升级响应里带 `Probe-Rs-Challenge` 头；
- 客户端在第一条二进制消息中返回 `SHA-512(challenge + token)`；
- 认证通过后，才创建 `RpcApp`，channel depth 16；
- 支持 `ws://` 和 `wss://`；`wss` 由客户端 rustls 连接；
- **客户端的 TLS 校验器当前是 `NoCertificateVerification`（代码注释 TODO: implement something more secure）**；
- server 本身只提供明文 `ws`，TLS 需要反向代理/SSH 隧道；
- `ws` URL 可以带路径，用于反向代理前缀；
- `User-Agent` 会被写入请求，供 server/日志识别。

##### 12.2.3 SSH

`ssh://[user@]destination[:port]` 的实现：

1. 用 `ssh <destination> -W 127.0.0.1:<port>` 启动子进程；
2. 默认 port 是 3000；
3. 把 child 的 stdin/stdout 拼成一个双向流；
4. 在这个流上完成 WebSocket 握手与 challenge 认证；
5. 连接生命周期内保持 ssh 进程；drop 时 kill；
6. 收集 ssh stderr 的最后几行用于错误报告。

它有意不传额外 SSH 参数（identity、jump host、端口 22 等），全部依赖用户的 ssh config。要求 server 在远端监听 loopback；如果 server 监听的是 `0.0.0.0` 也可通过 `127.0.0.1` 隧道到达，但更推荐只监听 loopback。

##### 12.2.4 Unix socket

- server 配置里用 `address = "socket:///path"` 选择 Unix socket；
- 监听后把 socket 权限设为 `0660`；
- 客户端 `socket:///path` 直接建立 `UnixStream` 并进入 RPC（没有 challenge/token）；
- 每个连接同样是新的 `RpcApp`，`ProbeAccess::All`、`HostFiles::Deny`；
- 仅 Unix 平台；
- 安全边界是文件系统权限和运行用户，不是 RPC 认证。

##### 12.2.5 memory 与本地模式

本地命令不监听端口：

- `RpcApp::create_server` 创建双向 channel；
- `RpcClient::new_local_from_wire` 直接绑定；
- 没有认证/分帧/网络超时开销；
- `is_localhost` 为 true；
- 文件不上传，server 直接读本地路径。

##### 12.2.6 本地/远程判断

`RpcClient` 的 `is_localhost` 只在 in-process 模式设置。常规的远程连接**即使目标是 localhost 也会上传文件**，因为端口转发/容器/远程代理场景下，文件路径不一定是 server 可见的路径；代码注释明确说明不做 localhost 特判。

#### 12.3 probe-rs serve：鉴权、probe broker 与租约

##### 12.3.1 启动与配置

```bash
probe-rs serve
```

`ServerConfig`：

- `users: Vec<ServerUser>`；
- `address`（默认 `0.0.0.0`）；
- `port`（默认 `3000`）；
- `cycle_power`（仅 Linux 测试台支持，调用 `util/pwr.rs` 的 `pwr::power_enable` 通过 sysfs USB hub port `disable` 文件上电，最多重试 5 次/20s，非 Linux 平台报错）。

`ServerUser`：

- `name`；
- `token`；
- `access: ProbeAccess`（默认 `All`）。

启动时：

- 没有用户只打印 warning，仍继续启动——但结果是**所有 WebSocket 登录都会失败**（`/` 状态页和 Unix socket 模式不受影响）；
- 创建 `ProbeBroker` 并传入 probe table；
- TCP 或 Unix socket；
- 状态页 `/` 显示已连接探针和版本。

##### 12.3.2 认证与授权

WebSocket 认证：

1. server 用非密码学 PRNG（`fastrand::fill(&mut [0; 64])`）生成 64 字节 challenge，Base64 编码放在 `Probe-Rs-Challenge`；
2. 客户端发送 `SHA-512(challenge + token)`；
3. server 遍历配置的 users，比较哈希；
4. 命中后记录 `User <name> connected`，创建 `RpcApp`。

特点/限制：

- 没有用户名请求，token 直接决定用户；
- challenge 仅防重放，并非密码学安全随机源，也不是 TLS 证书；
- token 在配置中以明文保存；
- server 本身不加密通道；
- 认证失败只记录 warning 并关闭；
- 没有看到显式的速率限制或恒定时间比较；
- 状态页是公开的，会暴露探针列表和版本。

**远端必须用可信网络或额外保护**：SSH 隧道、只监听 loopback、反向代理 TLS、严格的防火墙。客户端的 `wss` 证书校验被禁用，因此不能把“wss”直接当成安全保证。

授权由 `ProbeAccess` 控制：

```rust
enum ProbeAccess {
    All,
    Allow(Vec<DebugProbeSelector>),
    Deny(Vec<DebugProbeSelector>),
}
```

- `LimitedLister` 在 list/open 时按 selector 过滤；
- selector 的覆盖规则与普通探针选择一致；
- **`ServerUser.access` 的 serde 默认是 `All`**，如果省略，用户拥有所有探针权限；最小权限部署应显式写 Allow/Deny。

##### 12.3.3 探针 broker 与租约

`ProbeBroker` 是进程内 per-probe 队列：

- 以 `DebugProbeSelector` 为 key；
- 每个 lane 有 `occupied` 标志和 FIFO waiter 队列；
- `acquire` 返回 `ProbeLease`；
- `ProbeLease::drop` 把探针交给下一个 waiter 或释放；`SessionEntry` 按字段声明顺序先 drop `session` 和 `_target_serial`，最后才 drop `_lease`，确保物理探针与串口彻底关闭后再移交下一位等待者；
- `WaitGuard` 防止取消竞态：若 waiter 的 future 刚好在 `release()` 将其出队并发出授权之后被 drop，`WaitGuard::drop` 检测到 `!queued` 会立刻回补 `broker.release()`，避免该 lane 永久死锁；
- 没有内置超时；调用方通过 `open_with_retry` 的 `wait_for_probe` 分别限制 lease 等待与重试循环上限（遇到 `!probe_may_become_available(err)` 的硬错误会立即快速失败，不空等超时）；
- 不同 selector 的探针互不阻塞。

`open_with_retry` 的流程：

1. 在取消 token 与 `wait_for_probe` 的 `select!` 下等待 lease；
2. 得到 lease 后循环尝试打开探针/attach；
3. 探针暂时不可用（例如刚复位、重新枚举）时重试，直到真正失败或超时；
4. 成功后把 lease 返回给调用方，随 session 一起保存；
5. 超时返回 `ProbeInUse`；
6. 连接取消时返回 cancelling error，并释放 waiter/lease。

这样：

- 同一探针同时只有一个 session 持有；
- 请求按先来后到排队；
- 探针暂时消失/重新枚举不会被立即判定为永久失败；
- 连接断开/请求取消会自动释放。

##### 12.3.4 连接级状态与会话

server 为每个 WebSocket/Unix 连接创建独立的 `RpcApp`：

- 该连接自己的 channel、session map、object storage；
- session/core 对象不会被其他 RPC 连接直接共享；
- 多个连接可以同时存在，但同一个探针由 broker 串行化；
- `ProbeAccess` 限制可见/可打开的探针；
- `HostFiles::Deny` 使目标通过半主机访问 server 主机文件的请求被拒绝；
- 远程文件上传是显式的 temp-file endpoint，不是让 target 直接读主机任意路径；
- DAP 的远程模式还有一层 base64 上传（程序/SVD/chip YAML），由 DAP server 物化后交给它的 RPC 连接。

因此 `probe-rs serve` 是“多连接、每连接独立会话、探针独占租约”的模型，不是“多用户共享同一个 Session”的模型。

##### 12.3.5 server 的静态/运行时限制

- 请求消息最大 1 MiB；
- 登录前 4 KiB；
- WebSocket 回复 1 MiB 分片；
- 30 秒 ping/读超时；
- RPC 请求 channel 深度 16；
- 无 job scheduler、无配额、无磁盘配额；
- 上传临时文件在连接生命周期内保留，不自动按大小淘汰；
- `cycle_power` 是粗粒度的测试台控制。

#### 12.4 客户端与上传缓存

##### 12.4.1 RpcClient

`probe-rs-rpc-client` 提供：

- `RpcClient`：连接、schema 校验、请求/订阅；
- `SessionInterface`：在 client 侧对 session 的封装；
- `CoreInterface`：core 操作封装；
- 上传、load_debug_info、RTT/test/DAP 相关高层方法。

`connect(connection_string, token, user_agent)` 根据前缀分发：

- `socket://` → Unix；
- `ssh://` → SSH 隧道；
- 其他 → WebSocket（ws/wss）；
- 远程连接后做 schema 兼容性检查（`ensure_compatible`/`check_compatibility`）；本地 in-process 由同一构建生成，测试中会显式校验。

##### 12.4.2 文件上传

远程文件上传的步骤：

1. `resolve_upload(path)` 规范化路径、读取整个文件、计算 SHA-256；
2. 如果是本地/in-process 会话，返回原路径（仍然计算了内容哈希，但不创建远程临时文件；`upload_file` 另有本地快速路径，不读取文件）；
3. 如果远程且缓存命中 `(canonical_path, content_hash)`，复用上次的远程路径；
4. 否则调用 `CreateTempFileEndpoint`（路径 `"temp_file/new"`）创建一个 server 临时文件；
5. 以 512 KiB 分块调用 `TempFileDataEndpoint`（路径 `"temp_file/append"`，`AppendFileRequest`）；
6. 上传成功后把 `(path, hash) -> remote_path` 记入连接级 `UploadCache`；
7. 失败不写缓存；后续重试会重新上传。

缓存特性：

- key 同时包含 canonical path 和内容哈希，路径相同但内容变了会重新上传；
- 相同内容、不同路径不共享；
- 不淘汰；server 在每个连接生命周期内保留上传的临时文件；
- 文件在连接结束后由 server 临时文件机制清理；
- 上传发生在客户端本地，server 无需访问客户端文件系统；
- `resolved_upload.content_hash` 便于调用方判断内容是否变化。

DAP 的使用场景：

- 二进制、SVD、调试信息等通过 `resolve_upload`/`upload_file`；
- `remote_server_mode` 下 DAP 客户端把二进制/SVD/chip YAML 以 base64 发给 DAP server，DAP server 物化后再通过 RPC 上传到 probe-rs server；
- DAP server 本身始终经由 RPC 访问目标，不直接持有 `Session`。

##### 12.4.3 上传与本地路径的差异

| 场景 | 文件来源 | 上传路径 |
| --- | --- | --- |
| 本地 `is_localhost` | server 直接读本地路径 | 无 |
| 远程 `ws/ssh` | 客户端读文件、分块上传 | temp file endpoint |
| 远程 `socket` | 客户端读文件、分块上传 | temp file endpoint |
| DAP 远程模式 | 客户端 base64 → DAP server → RPC 上传 | 两层 |
| GDB `load` | GDB 自己发内存/Flash 数据 | 不走文件上传 |

注意：本地模式即使文件很大也不会走上传缓存；远程模式上传缓存是连接级的，另一个客户端连接不会复用这些临时路径。

##### 12.4.4 失败处理

- 上传请求失败不会污染缓存；
- schema 不兼容会在连接阶段直接失败；
- server 侧在 `spawn`-类型 endpoint（`attach`、`monitor`、`list_tests`、`run_test`、`reset_target`）中发生 handler panic 时，`spawn_fn` 通过 `AssertUnwindSafe(fut).catch_unwind()` 捕获并触发 `sp.handler_panicked`，随后 `RpcServer::run` 会**主动关闭整条 RPC 连接**（记录 `"A request handler panicked. Closing the connection."`），让客户端立刻收到连接断开/传输错误而非无限挂起，并**不会**发送常规 RPC 错误响应；
- 连接断开时 `RpcContext::drop` 取消所有请求，释放 session/lease；
- `ProbeInUse`/`TargetAttachFailed` 等 attach 错误会作为结构化 `AttachResult` 返回（有些错误跨 RPC 后成为字符串）。

#### 12.5 多用户与 CI 场景

##### 12.5.1 多用户模型

- 一个 `probe-rs serve` 可配置多个 `ServerUser`；
- 每个用户一个 token + `ProbeAccess`；
- 多个客户端连接可同时存在；
- 同一探针的访问由 broker 排队；
- 不同探针可以并行；
- 每个连接独立的会话/对象/上传临时文件；
- 没有跨连接的会话共享。

典型场景：

```text
CI runner ─┐
          ├─ probe-rs serve ── probe A / probe B
开发者    ─┘
```

CI job 使用自己的连接和 token，多个 job 需要不同探针才能并行；同一个探针需要排队。

##### 12.5.2 CI

适合：

- 自托管 runner 上的硬件测试；
- 统一管理实验台探针；
- 远程烧录/运行/DAP；
- `cycle_power` 控制测试台电源（对应环境支持时）；
- 客户端上传固件/SVD，不需要把测试机文件系统暴露给 server。

需要注意：

- 没有分布式 job 调度/租约超时；只靠 broker 的 FIFO 队列和 attach wait；
- job 长时间占用探针会阻塞其他人；需要外部超时/取消机制；
- server 的 `ProbeAccess` 默认 All，CI 必须显式配置 Allow/Deny；
- 上传文件占 server 磁盘，连接结束才会清理；
- 日志/报告不能通过远程 `probe-rs --report` 生成；
- 远程 server 本身没有 TLS/限流/审计。

##### 12.5.3 安全清单

| 项 | 现状 | 建议 |
| --- | --- | --- |
| 传输加密 | server 明文 ws；wss 客户端跳过证书校验 | 用 SSH 隧道/回环/可信反向代理，别直接暴露公网 |
| 认证 | challenge + SHA-512(token) | 使用高熵 token；避免把 token 放日志/命令历史 |
| 授权 | 每用户 ProbeAccess | 显式 Allow/Deny；不要依赖默认 All |
| Unix socket | 无 token，0660 | 控制目录/用户权限；不要把 socket 暴露给不可信用户 |
| 主机文件 | 远程 HostFiles::Deny | 需要文件传输用显式上传，不开放半主机主机路径 |
| 状态页 | 无认证 | 限制网络访问 |
| 资源 | 无配额/调度 | 外部限流、单 job 超时、探针使用规范 |
| 版本 | schema 校验 | client/server 同版本部署；不要混用不同语义版本 |

#### 12.6 本章小结

- probe-rs 的 RPC 是 postcard-rpc 的 typed endpoint + topic 模型；本地和远程共用 handler，CLI/DAP/GDB 的底层操作都是 RPC。
- 兼容性通过完整 schema（类型集、endpoint、topic）校验，没有显式协议版本号；schema 相同但语义变化不会被发现。
- 传输层覆盖 memory/WebSocket/SSH/Unix；各自认证/加密/权限模型不同，WebSocket 自定义 challenge 认证和客户端跳过证书校验是当前主要安全限制。
- `probe-rs serve` 用 `ProbeBroker` 做 per-probe FIFO 独占租约；连接级会话不共享；远程 HostFiles 禁用；`ProbeAccess` 控制探针可见性。
- 远程文件上传采用内容哈希缓存和临时文件 endpoint；上传只在远程模式发生，缓存只在连接生命周期内有效。
- 多用户/CI 场景下，server 是探针 broker + 会话代理，不是完整的作业调度器/多租户平台；需要外部调度、访问控制和网络安全。

下一章进入平台/厂商插件：probe-rs-espressif、probe-rs-linux、probe-rs-zephyr、probe-rs-meta、probe-rs-mi，以及新增厂商的接入路径。

### 第 13 章 平台与厂商插件

#### 13.1 probe-rs-espressif

##### 13.1.1 插件注册

`probe_rs_espressif::register_plugin()` 注册：

```rust
plugin::Plugin {
    vendors: &[&Espressif],
    image_formats: &[&IdfLoaderFactory],
    targets: &targets(),
    probe_drivers: &[&EspUsbJtagFactory],
}
```

其中：

- `targets()` 从构建期生成的 `targets.bincode` 解码 ESP 目标（13 个 ESP 目标文件，见第 5 章）；
- `Espressif` 实现 `Vendor`；
- `IdfLoaderFactory` 提供 `idf` / `esp-idf` / `espidf` 镜像格式；
- `EspUsbJtagFactory` 提供 ESP USB-JTAG 探针驱动。

`probe-rs` 主二进制在启动时无条件调用 `probe_rs_espressif::register_plugin()`；`smoke-tester` 也调用它。库使用者需要自己在启动时注册，否则 ESP 目标/格式/探针不会进入全局注册表。

##### 13.1.2 USB-JTAG 探针

EspUsbJtagFactory 打开的是芯片内置 USB JTAG（或 ESP-USB-Bridge）：

- USB VID `0x303A`；
- PID `0x1001`（内置 USB-Serial-JTAG）和 `0x1002`（bridge）；
- 接口 class/subclass/protocol 为 `0xFF/0xFF/0x01`；
- 只支持 `WireProtocol::Jtag`；
- 提供 RISC-V（JTAG DTM）和 Xtensa（Xtensa communication interface）builder；
- `target_serial()` 返回内置 USB-Serial-JTAG 的 CDC-ACM 串口（对 bridge PID 不提供）；
- 复位通过 USB 协议控制 chip 内部 reset；
- 读取设备 capability 获取 base speed、divider 范围。

限制：

- `set_speed` 目前是 TODO，没有真正配置分频；报告的速度是 `base_speed_khz / div_min`；
- 不支持 SWD；
- `target_reset()` 返回 `Err(DebugProbeError::NotImplemented)`；实际芯片内部复位由 `target_reset_assert()` / `target_reset_deassert()` 发送 `Command::Reset(srst)` 控制，而非外部 nRESET 引脚；
- 设备枚举/协议实现只覆盖 ESP USB-JTAG 系列。

##### 13.1.3 IDF 镜像格式

`IdfLoaderFactory` 支持：

```text
idf / esp-idf / espidf
```

`IdfLoader` 选项：

| 字段 | 作用 |
| --- | --- |
| `bootloader` | 自定义 bootloader 二进制镜像（`.bin`，传给 `IdfBootloaderFormat`，非 ELF） |
| `partition_table` | 分区表 |
| `target_app_partition` | 目标 app 分区 |
| `flash_mode` | QIO/QOUT/DIO/DOUT |
| `flash_frequency` | 12–80 MHz |

加载流程：

1. `session.detect_memory_map()` 让 ESP sequence 探测 Flash 大小；
2. 从 target 名解析 espflash 的 chip；
3. 通过 `Flasher` 运行 FLM 的 vendor function `ChipRevision` 读取芯片 revision；
4. 从 target memory map 的 NVM 区域推断 flash size；
5. 读取 ELF，先调用 `check_chip_compatibility_from_elf_metadata` 校验芯片元数据兼容性，再用 `espflash` 检查 IDF app descriptor / bootloader；
6. 用 `espflash::image_format::idf::IdfBootloaderFormat` 生成 bootloader + partition table + app 的 flash segments；
7. 通过 `flash_loader.add_data(addr, data)` 加入布局。

它把“ESP-IDF 的安装/多镜像语义”适配成 probe-rs 的通用 `FlashLoader`；后续擦除/编程/校验仍由第 6 章的 FlashLoader 完成。

##### 13.1.4 芯片序列与 IDF 半主机扩展

每个 ESP 芯片有自己的 `RiscvDebugSequence` 或 `XtensaDebugSequence`：

- `on_connect`/`on_halt` 通常禁用 watchdog，避免调试时看门狗复位；
- `reset_system_and_halt` 通常不是普通的 core reset，而是通过 RTC/系统控制寄存器做系统级 reset，再轮询 DM 状态；
- `detect_memory_map` 调用 FLM vendor function `FlashSize`，把 NVM 区域和别名窗口裁剪到实际 flash 大小；
- `on_unknown_semihosting_command` 处理 ESP-IDF 扩展：

| 操作 | 架构 | 行为 |
| --- | --- | --- |
| `0x103` | RISC-V | set/clear 硬件断点（依据参数中的 breakpoint number/address） |
| `0x116` | RISC-V/Xtensa | 读取 panic reason 缓冲区，转换成 `WriteConsole` 输出 |

Xtensa 没有 `0x103`，因为 Xtensa 目标 CPU 代码自身即可直接设置断点而无需通过半主机请求主机调试器；它只处理 `0x116`。这些扩展让 IDF 的 panic/断点机制在 probe-rs 中可用，而不是把所有命令都当作未知半主机调用。

##### 13.1.5 边界

- ESP USB-JTAG 的速度配置尚未实现；
- `probe-rs-espressif` 的目标覆盖是独立维护的 13 个目标文件，不会自动跟随 `probe-rs/targets`；
- IDF 镜像格式依赖 `espflash` 的版本与 API；
- 不同 ESP 芯片的 reset/watchdog/Flash 大小探测逻辑差异很大，集中在各 sequence 中；
- 这些能力都是通过 `Plugin` 注册的，没有 runtime ABI/稳定接口承诺；版本升级要整体升级。

#### 13.2 probe-rs-linux

`probe-rs-linux` 在 Linux 注册两个 `ProbeFactory`：

- `LinuxGpiodFactory`：GPIO bit-bang SWD；
- `LinuxSpidevSwdFactory`：spidev 全双工 SPI 模拟 SWD。

非 Linux 平台上 `register_plugin()` 是空操作；工具启动时只在 `cfg(target_os = "linux")` 调用。

##### 13.2.1 GPIO bit-bang SWD

选择器格式：

```text
0:0:<gpiochip>,swclk=<offset>,swdio=<offset>[,srst=<offset>]
```

例如：

```text
0:0:gpiochip1,swclk=26,swdio=25,srst=38
```

特点：

- 仅 SWD（`select_protocol(Jtag)` 返回不支持）；
- `list_probes()` 返回空：引脚映射是板级特定信息，自动发现没有意义；
- `list_probes_filtered(Some(selector))` 会在 selector 合法时合成一个条目，供 CLI 的 `--probe` 解析；
- 通过 `gpiocdev` 打开 GPIO character device；
- `speed_khz` 只是一个报告值，`set_speed` 实际是 no-op，速度取决于 kernel/bit-bang 时序；
- 可选 `srst` 引脚支持 nRESET；`swj_pins` 只支持控制 nRESET；
- 没有 JTAG，也没有 USB 枚举；权限依赖 `/dev/gpiochipN` 的访问权限。

它适合“没有硬件调试器，但 Linux 主机有 GPIO” 的实验/验证场景；性能/信号完整性不如专用探针。

##### 13.2.2 spidev SWD

选择器：

```text
0:0:/dev/spidevX.Y
```

硬件前提：

- 主机 SPI 的 PICO（MOSI）和 POCI（MISO）通过电阻连接在一起；
- 目标 SWDIO 接到这个公共点，SWDCLK 接 SPI SCK；
- 典型电阻 1 kΩ，速度越高对电阻/驱动强度越敏感；
- 使用 SPI mode 3、8-bit 全双工传输。

实现要点：

- 通过 `spidev` 构造全双工包，利用 MOSI 驱动 SWDIO、MISO 回读；
- 每个 SWD 包 8 字节写 / 7 字节读，队列最大 4096 字节；
- SWD line reset 是 51 位 1；
- 默认速度 1000 kHz，可通过 `set_speed` 配置 SPI max_speed_hz；
- 没有外部 reset 线；`target_reset*` 返回 `NotImplemented`；
- 只支持 SWD。

**安全设计**：`list_probes()` 只列出 `/dev/spidev_swd*` 的 udev 链接，不会自动尝试所有 `/dev/spidevX.Y`。要允许自动发现，需要自己创建 udev 规则：

```bash
SUBSYSTEM=="spi", KERNEL=="spidev*", SYMLINK+="spidev_swd%n"
```

显式 `0:0:/dev/spidev0.0` 选择器仍可直接使用。这个设计避免 probe-rs 在没有告知用户的情况下触碰任意 SPI 总线。

##### 13.2.3 边界

- 两个驱动都只做 SWD，不提供 JTAG；
- GPIO 驱动没有硬件速度控制，spidev 的速度受 SPI 控制器和环境限制；
- `LinuxGpiodFactory::list_probes()` 始终返回空，必须显式提供 selector；`LinuxSpidevSwdFactory::list_probes()` 只会自动枚举显式配置了 udev 规则的 `/dev/spidev_swd*` 符号链接，不会自动探测普通 `/dev/spidevX.Y`；
- 这些探针在 server 端注册，远程客户端不能把 Linux 机器上的 GPIO/SPI 路径视为自己的设备；
- 不提供厂商调试序列/目标描述，只是探针驱动。

#### 13.3 probe-rs-zephyr

`probe-rs-zephyr` 只有一个 `log` 模块，负责解码 Zephyr 的 dictionary-based logging。

##### 13.3.1 数据来源

- 固件在 ELF 中嵌入日志字典（`CONFIG_LOG_DICTIONARY_DB_EMBED`）；
- 或构建时生成 `log_dictionary.json`，由 `--zephyr-log-dictionary` 指定；
- RTT 通道上输出 Zephyr 的日志帧；数据库通过 `Database::rtt_channel()` 返回 `Option<u32>`（缺少 kconfig 时为 `None`，由 `probe-rs-tools` 在消费端默认回退到 `0`）；此外 `probe-rs-zephyr` 在 `Cargo.toml` 中不依赖 `probe-rs` 核心库。

`Database` 从 ELF/JSON 读取字典；`Decoder` 处理字节流：

- 支持 Binary 和 Hex 两种编码；
- 支持 32/64 位指针格式；
- 允许任意 chunk 切分；
- 在 garbage 后能重新同步；
- 测试用例与 Zephyr 的 `log_parser.py` 输出对齐。

##### 13.3.2 集成

- `parse_metadata` 从 ELF 读取 `ZephyrLogDatabase`；
- `TargetOutput` 根据数据库记录的 RTT channel 选择 `StreamDecoder::ZephyrDict`；
- `probe-rs run` 的 `--zephyr-log-dictionary` 可显式指定数据库；
- 解码器只负责日志文本，不解析任务/线程/内核对象。

##### 13.3.3 边界

- 没有 RTOS 任务视图：不读取 `_kernel`、线程链表、`k_thread`；
- 没有调度时间线/内核对象视图；
- 不是 `Plugin`：没有注册 vendors/probe drivers/targets，只是库；
- 依赖 Zephyr 的字典格式/配置，非字典日志不在范围内；
- 只有日志解码，不改变 probe-rs 的调试器线程模型。

#### 13.4 probe-rs-meta：ELF 元数据注入

`probe-rs-meta` 是一个 `#![no_std]` 的独立 crate（不在主 workspace members 中），用于在固件 ELF 中写入 probe-rs 可识别的元数据。

##### 13.4.1 链接段

`probe-rs.x` 链接脚本保留三个 INFO section：

```text
.probe-rs.version    probe-rs-meta crate 版本
.probe-rs.chip       chip!("..."）写入的目标名
.probe-rs.timeout    timeout!(...) 写入的 u32
```

用法：

1. 在 `build.rs` 中加链接参数：

   ```rust
   println!("cargo:rustc-link-arg-bins=-Tprobe-rs.x");
   ```

2. 在固件中写（注意参数为字符串字面量，宏内部调用 `.as_bytes()`，传字节串 `b"..."` 会编译失败）：

   ```rust
   probe_rs_meta::chip!("rp2040");
   probe_rs_meta::timeout!(10);
   ```

3. 每个宏在 Rust 2024 edition 下用 `#[unsafe(link_section = ...)]` + `#[used]` + `#[unsafe(no_mangle)]` 写入固定 section；`version` 由 crate 自动生成。

##### 13.4.2 解析与消费

`probe_rs::meta::ElfMetadata::from_object` 读取：

| 字段 | 来源 |
| --- | --- |
| `version` | `.probe-rs.version` 的 UTF-8 字节 |
| `chip` | `.probe-rs.chip` 的 UTF-8 字节 |
| `timeout` | `.probe-rs.timeout` 的 4 字节 u32 LE（解析存储为 `Option<u64>`） |

`parse_metadata` 把 `ElfMetadata` 交给 `attach_probe`；`select_chip` 会用 ELF 中的 `chip` 选择目标：

- 如果 CLI 也指定了 chip 且不一致，会报错；
- 如果只有 ELF 元数据，则无需 `--chip`。

目前可以确认的运行时消费主要是 `chip`；`timeout` 被解析进 `ElfMetadata`，但当前 CLI 代码中未见运行时消费路径。`version` 也只作为元数据保存，没有看到版本兼容性检查。

##### 13.4.3 边界

- 需要链接脚本；没有 `.probe-rs.*` section 就没有元数据；
- `timeout` 是 u32 秒级值，语义由使用者/未来工具定义；
- 不是运行期插件；不改变 probe/vendor/image 行为；
- 不替代 DAP/GDB 的 launch 配置；
- `probe-rs-meta` 的版本与 probe-rs 主版本并不强制绑定。

#### 13.5 probe-rs-mi：机器接口

`probe-rs-mi` 是独立的 schema crate（版本 `0.2.0`），只有两个模块：

```rust
pub mod info; // BasicDeviceInfo { chip: String }
pub mod meta; // Meta { version, commit, arch, os }
```

对应 CLI：

```bash
probe-rs mi meta    # {"version":...,"commit":...,"arch":...,"os":...}
probe-rs mi info    # {"chip":"..."}，自动识别芯片
```

`mi info` 会先清除用户给的 `--chip`，然后自动探测目标；它的输出是供机器消费的 JSON，不是 GDB/MI 协议。`mi info` 支持远程，`mi meta` 是本地命令。

用途：

- CI/脚本判断版本、构建元数据、芯片名；
- IDE/上层工具做能力探测；
- 作为稳定接口的 schema，避免解析人类可读的 CLI 文本。

边界：

- 接口面非常小：没有 session/core/trace/flash 的机器接口；
- 不是 GDB/MI；不能用作 GDB 前端；
- 版本独立于 `probe-rs` 主版本；
- 只提供 schema，不提供 transport/RPC。

#### 13.6 插件设计模式与接入新厂商

##### 13.6.1 四类扩展点

`Plugin` 的扩展点：

| 扩展点 | trait/type | 注册效果 |
| --- | --- | --- |
| vendors | `vendor::Vendor` | 调试序列选择、ARM/RISC-V/Xtensa 检测、探针侧识别 |
| image formats | `flashing::ImageFormat` | 目标镜像格式与 loader |
| targets | `ChipFamily` | 加入内置目标库 |
| probe drivers | `ProbeFactory` | 打开探针、枚举探针列表 |

注册顺序：

- vendors 用 `insert(0, vendor)`，插件厂商优先于内置厂商（允许覆盖）；
- targets 调用 `add_builtin_target`；
- image formats 和 probe drivers 追加到全局表；
- 注册是全局单例，必须在 attach/使用之前完成。

##### 13.6.2 现有实现的模式

| crate | 模式 | 特点 |
| --- | --- | --- |
| `probe-rs-espressif` | 全栈插件 | vendor + targets + image format + probe driver |
| `probe-rs-linux` | 探针插件 | 只注册 probe drivers |
| `probe-rs-zephyr` | 工具层库 | 不注册 Plugin，只提供日志解码 |
| `probe-rs-meta` | 固件侧 crate | 写 ELF 元数据，不参与运行时注册 |
| `probe-rs-mi` | schema crate | 机器接口定义，不参与运行时注册 |

##### 13.6.3 接入新厂商的路径

1. **目标描述**：用 YAML/target-gen 生成 `ChipFamily`，包含芯片、core、memory map、FLM、检测方法；校验/格式化；
2. **Vendor 实现**：实现 `Vendor` 的 `try_create_debug_sequence`、`try_create_arm_detection_sequence`/`try_identify_arm_chip`、`try_detect_arm_chip`/`try_detect_riscv_chip`/`try_detect_xtensa_chip`、`try_detect_chip_from_probe` 等；
3. **调试序列**：实现 Arm/RISC-V/Xtensa 的 DebugSequence，处理 reset、halt、watchdog、trace funnel、semihosting 扩展、memory map 探测；
4. **探针驱动**（如需要）：实现 `ProbeFactory`、`DebugProbe`，提供 SWD/JTAG/bitbang 能力、reset、serial；
5. **镜像格式**（如需要）：实现 `ImageFormat`/`ImageLoader`；
6. **注册**：在应用启动时 `plugin::register_plugin(...)`；库用户自行调用，CLI 在 `main` 里注册官方插件；
7. **测试**：FakeProbe/dry-run、target-gen、单元测试、smoke-tester/HIL、CI 格式检查。

##### 13.6.4 风险与注意点

- 全局注册和插件顺序是隐式行为；覆盖内置 vendor 可能影响其他目标；
- 没有稳定的二进制插件 ABI；插件与 probe-rs 主版本一起编译；
- 目标 YAML 和 FLM 二进制是最容易出错的输入，需要 dry-run 与硬件验证；
- 检测规则可能冲突，必须测试多厂商/多探针场景；
- 自定义探针/串口配置需要在 server 端生效，远程客户端无法改；
- `probe-rs-meta`、`probe-rs-mi`、`probe-rs-zephyr` 不遵循 `Plugin` 模式，接入时不要误以为注册即可生效。

#### 13.7 本章小结

- `probe-rs-espressif` 展示了完整插件形态：目标+厂商+镜像格式+探针驱动，补齐了 ESP 的 USB-JTAG、IDF 镜像和芯片特定 reset/watchdog/semihosting；
- `probe-rs-linux` 只提供两种 Linux 探针驱动：GPIO bit-bang 和 spidev SWD，均无 JTAG、需显式 selector、仅 Linux；
- `probe-rs-zephyr` 是日志解码库，不是 RTOS 插件；只解决 Zephyr 字典日志，不提供任务/内核对象视图；
- `probe-rs-meta` 用链接段写 ELF 元数据，`probe-rs-mi` 定义极简 JSON 机器接口；两者是工具链/固件侧组件；
- 插件扩展点只有 vendors/image formats/targets/probe drivers；新厂商接入要同时考虑目标描述、调试序列、探针驱动和测试；
- 插件/全局注册没有稳定 ABI，版本升级和测试覆盖是主要工程风险。

下一章进入测试、CI 与发布，看看这套代码靠什么保持质量，以及发布链路如何把 crate、CLI 和 HIL 结果串起来。

### 第 14 章 测试、CI 与发布

#### 14.1 单元测试、集成测试与 fake probe

##### 14.1.1 单元与协议测试

仓库内大量单元测试直接测试协议/寄存器行为：

- ARM DP/AP、Cortex-M/A/R 寄存器与状态机；
- RISC-V DTM/CSR/调试模块；
- Xtensa XDM/寄存器/指令解码；
- ITM/SWO/RTT/semihosting 编解码；
- Flash layout/builder/compare/编码；
- target 解析/校验、Registry、target-gen 生成；
- RPC schema、上传缓存、ProbeBroker、serve 认证；
- DAP/GDB/调试信息/变量渲染；
- CLI 参数解析、配置 preset、multicall。

其中 ARM 测试使用内部 `MockProbe`/`MockMemoryAp` 等 mock：

- 通过预置的寄存器读写期望序列验证调试序列/DAP 操作；
- 能精确检查“发了哪些 AP/DP 事务”“顺序是否正确”；
- 适合验证协议细节和厂商 sequence 的寄存器编程，但不验证真实硬件时序/信号。

##### 14.1.2 FakeProbe

公开的 `FakeProbe` 位于 `probe-rs::integration`，需要 `test` feature：

```rust
use probe_rs::probe::Probe;
use probe_rs::integration::FakeProbe;

let probe = Probe::from_specific_probe(Box::new(FakeProbe::with_mocked_core()));
let mut session = probe.attach("stm32wb55ccux", Permissions::default())?;
```

它能模拟：

- ARM SWD/JTAG 探针工厂；
- 一个 mock Cortex-M core（DHCSR、halt/run、寄存器、内存 AP）；
- 从 ELF 加载的 loadable segments（用于读回/执行模拟）；
- target description 对应的内存/Flash 访问。

适用场景：

- `probe-rs/tests/flash_dry_run.rs`：验证目标描述中的 Flash 算法范围与 NVM 区域关系；
- RPC/server 测试：用 `FakeProbe` 替代真实探针，测试 session/core/flash/RTT 路径；
- CI 中无硬件时检查 API/布局逻辑。

边界：

- 它不是完整的多架构模拟器，主要面向 ARM/Cortex-M mock 路径；
- 不模拟真实 Flash 编程时序、电压、复位、SWO/ITM 物理层；
- 不能代替 smoke-tester 的 HIL 结果。

##### 14.1.3 集成测试与调试信息测试

- `probe-rs/tests/flash_dry_run.rs`：用 `FakeProbe` 测试多个目标的 dry-run，覆盖算法范围大于/小于 NVM 区域、bootloader/option/OTP 区域等回归；
- `probe-rs-debug/tests/source_location.rs`：用预编译 ELF 验证 DWARF 行号/列号/地址映射；
- `debug-unwind-tests` 固件/CoreDump 测试异常栈展开、frame pointer、DWARF unwind；
- `probe-rs-tools` 的 `rpc/client_tests.rs`：进程内 RPC、schema 兼容、上传缓存；
- `smoke-tester` 是独立 crate，不在默认 nextest 单元测试中。

#### 14.2 smoke-tester：DUT、HIL 与基准

##### 14.2.1 DUT 配置

`smoke-tester` 接受：

- 单个 DUT TOML 文件；或
- 一个目录，目录下所有 `.toml` 被解析为 DUT 定义。

典型 DUT：

```toml
chip = "nrf51822_xxAB"
probe_selector = "0d28:0204:9900360150494e4500492002000000600000000097969901"
probe_speed = 4000
protocol = "swd"
flash_test_binary = "/absolute/path/to/app.elf"
reset_connected = true
cycle_power = true
```

字段：

| 字段 | 作用 |
| --- | --- |
| `chip` | target 名 |
| `probe_selector` | 探针 selector（在 DUT `.toml` 反序列化中为必填 `String`；内存态 `DutDefinition` 支持 `Option` 并在无 selector 时回退单探针） |
| `probe_speed` | 可选，探针速度 |
| `protocol` | 可选，SWD/JTAG |
| `flash_test_binary` | 可选，用于烧录测试的 ELF |
| `reset_connected` | 是否接 nRESET，决定是否测试 `attach_under_reset` |
| `cycle_power` | 测试前循环 USB 端口电源（Linux sysfs） |

测试前会检查探针能看到且 `Accessibility::Accessible`；每个测试重新打开探针，避免状态污染。

##### 14.2.2 测试套件

`smoke-tester` 用 `libtest_mimic` + `linkme` 的 `distributed_slice` 注册测试，分为内置测试项、`SESSION_TESTS` 与 `CORE_TESTS`：

内置测试项（`smoke-tester/src/main.rs`）：

- `"List probe"`：探针列表可见/可访问；
- `"Hard Reset"`：在 `reset_connected = true` 时测试硬复位与 `attach_under_reset`。

Session 级（`#[smoke_tester_macros::test(session)]`）：

- `test_flashing`：烧录（配置了 `flash_test_binary` 时）；
- `benchmark_memory`：内存延迟/吞吐基准。

Core 级（`#[smoke_tester_macros::test(core)]`）：

- `test_register_read`：寄存器读（所有 core registers）；
- `test_register_write`：寄存器写 + 读回（跳过硬连线/会改变执行状态的寄存器）；
- `test_memory_access`：内存访问（RAM 起止、8/32 位、非对齐、块读写校验）；
- `test_hw_breakpoints`：硬件断点（所有 comparator、覆盖、清除、超限报错）；
- `test_stepping`：单步测试（仅 ARM，向可执行 RAM 写入测试指令并验证 PC/寄存器/断点）；
- `test_reset_after_step`：单步后复位测试（仅 Cortex-M）。

测试约束：

- `Permissions::default().allow_erase_all()`，测试不关心原有 Flash；
- 测试线程数固定为 1，避免探针/板卡争用；
- 当前只取每个 DUT 的第一个 core（代码 TODO：多核支持不完善）；
- `test_stepping` 只覆盖 ARM、`test_reset_after_step` 只覆盖 Cortex-M，其他架构 skip；
- `memory_access_skip_reason` 会专门在 `test_memory_access` 与 `benchmark_memory` 中跳过 `STM32H753ZI`（cache 已知问题）；
- 硬件测试通过 nextest 的 `ci-hardware` profile 运行，默认的单元测试 profile 排除 `smoke_tester`。

##### 14.2.3 基准

`smoke-tester` 的内存基准：

- `read_word_32` 延迟（微秒）；
- `read_core_reg` 延迟（Xtensa 因寄存器 cache 跳过）；
- 64B / 16KB 块读写吞吐（B/s）；
- 设置 `SMOKE_TESTER_BENCH_OUT` 后重复采样：至少 5 次、至少 200ms、最多 1000 次，记录 median/p10/p90；
- 校验写读数据，失败即测试失败。

Flash 基准：

- 通过 `FlashProgress` 事件记录 Compare/Fill/Erase/Program/Verify/RAM 各阶段耗时；
- 输出 B/s 到 JSONL；
- 用于发现探针/算法/布局变化。

`bench_report.py` 汇总 JSONL，和 `bench-data` 分支中最近 30 个 first-parent 基线比较；只有超过历史噪声的变化才显示为显著。CI 在合并队列结果上发布基准数据，PR 通过 `workflow_run` 评论。

#### 14.3 CI 矩阵

##### 14.3.1 主 CI

`.github/workflows/ci.yml` 的 job：

| job | 平台 | 内容 |
| --- | --- | --- |
| check | ubuntu/windows/macos | `probe-rs --no-default-features`、全 workspace check、`--all-features` check |
| test | ubuntu/windows | nextest `--all-features --profile ci-unit`，安装 `thumbv7m-none-eabi` |
| fmt | ubuntu | `cargo fmt --all -- --check` |
| clippy | ubuntu | `cargo clippy --all-features --all-targets -- -D warnings` |
| target-descriptions | ubuntu | `target-gen reformat --check` 两个 target 目录 |
| cargo-deny | ubuntu | 许可证/安全/禁用依赖检查 |
| typos | ubuntu | 拼写 |
| machete | ubuntu | 未使用依赖 |
| doc | ubuntu | `cargo doc -p probe-rs --no-deps --all-features`，warnings deny |
| min-version | ubuntu | `cargo hack check --rust-version --workspace --all-targets --ignore-private` |

补充：

- `rust-toolchain.toml` 当前是 1.99.1，`Cargo.toml` 的 MSRV 是 1.95；仓库根目录的 `justfile` 亦提供了本地快捷目标（`all`、`clippy`、`fmt`、`check-fmt`、`check`、`test` 及执行 `cargo +1.95 check --all-features` 的 `msrv`）；
- test 只在两个 OS 上跑（Linux/Windows），以覆盖路径处理；
- HIL 不在主 CI 中；
- changelog 检查是单独的 `changelog.yml`，在 PR 上运行 `cargo xtask check-changelog --pr ...`；
- 并发组会取消同一 PR/分支的旧 CI。

##### 14.3.2 HIL/benchmark workflow

`.github/workflows/smoketest.yml`：

- PR 只有带 `ci:hil-test` 标签才运行；merge_group 和 workflow_dispatch 也运行；
- 构建 `smoke_tester` 的 `aarch64-unknown-linux-musl` nextest archive；
- 用 `cross` 构建 `aarch64-unknown-linux-gnu` 的 `probe-rs` 二进制；
- 在自托管 ARM64 runner（`smoke-tester-2`、`probe-rs-tester-0`）上跑 `ci-hardware`；
- HIL job 设置 `cancel-in-progress: false`，避免取消时把板子留在坏状态；
- 收集 `bench.jsonl`，按 `bench-data` 分支基线生成报告；
- 另有一个 `embedded-test` job，用编译出的 probe-rs 跑嵌入测试。

`bench-comment.yml` 使用 `workflow_run` 在默认分支上下文读取 PR 的基准 artifact、写 PR 评论，避免直接给 PR 代码写权限；它还会检查 PR head 是否变化，防止覆盖新提交的评论。

##### 14.3.3 其他工作流

- `changelog.yml`：PR 片段校验；
- `update-dap-protocol.yml`：DAP schema 更新；
- `release_crates.yml`：合并 release PR 后发布 crates；
- `start-release.yml`：创建 release PR；
- `v-release.yml`：cargo-dist 构建/发布；
- `release_dry_run.yml`：发布 dry-run；
- `bench-comment.yml`：基准评论。

#### 14.4 changelog、xtask 与 cargo-dist

##### 14.4.1 changelog fragments

规范（CONTRIBUTING）：

- 在 `changelog/` 下添加片段；
- 文件名以类别开头：`added-`、`changed-`、`fixed-`、`removed-`；
- 内容是一行/一段，描述“改了什么”，不写“为什么”；
- 不把不可见改动/未发布缺陷修复写进 changelog；
- 不要在普通 PR 直接编辑 `CHANGELOG.md`。

CI：

- 非 release PR 必须有新增片段，或被标记 `changelog:skip`；
- 普通 PR 修改 `CHANGELOG.md` 会被拒绝；
- release PR（`release` 标签）例外；
- `cargo xtask check-changelog --pr <number>` 负责校验 PR 片段格式并打印预览；真正通过 `git blame` + GitHub API 补齐 `(#pr) by @author` 并写入 `CHANGELOG.md` 的是发布阶段执行的 `cargo xtask assemble-changelog`。

##### 14.4.2 xtask 命令

| 命令 | 作用 |
| --- | --- |
| `cargo xtask fetch-prs` | 列出需要 changelog 的已关闭 PR |
| `cargo xtask release <version>` | 触发“Open a release PR”工作流 |
| `cargo xtask assemble-changelog <version>` | 把片段组装进 CHANGELOG，清理片段 |
| `cargo xtask check-changelog --pr <n>` | 校验 PR 片段，可评论失败 |
| `cargo xtask update-dap-schema` | 从 `debugProtocol.json` 重新生成 DAP Rust 类型 |

`update-dap-schema` 也说明 DAP 协议类型是生成代码，schema 更新是显式任务（`update-dap-protocol.yml`）。

##### 14.4.3 发布链路

1. 维护者执行 `cargo xtask release <version>`（或 workflow_dispatch `Open a release PR`）；
2. `start-release.yml`：
   - `cargo xtask assemble-changelog --commit <version>`；
   - `cargo release version`（排除 `probe-rs-mi`/`probe-rs-rpc`/`probe-rs-rpc-client`，这些有独立版本）；
   - `cargo release replace/hook/commit`（签名提交）；
   - `cargo semver-checks check-release`；
   - 创建带 `release`/`changelog:skip` 标签的 PR；
   - patch 版本面向 `release/x.y`，minor/major 面向 `master`。
3. 合并 release PR（带 `release` 标签）→ `release_crates.yml`：
   - `cargo release publish` 发布 crates.io；
   - `cargo release tag` 签名 tag；
   - push tag；
   - 通过 `gh workflow run v-release.yml --ref "$RELEASE_BRANCH" -f tag="v$VERSION"` 显式触发 `v-release.yml`（`dist-workspace.toml` 启用了 `dispatch-releases = true`，故 `v-release.yml` 仅响应 `workflow_dispatch`，而非直接由 tag push 触发）；
4. `v-release.yml`（cargo-dist）：
   - 目标：`aarch64-apple-darwin`、`aarch64-unknown-linux-gnu`、`aarch64-pc-windows-msvc`、`x86_64-unknown-linux-gnu`、`x86_64-pc-windows-msvc`；
   - 安装器：shell、PowerShell、Homebrew（tap `probe-rs/homebrew-probe-rs`）；
   - GitHub Attestations；
   - 由 release tag 生成 GitHub Release；
   - 不使用 updater。

`cargo-release` 的 workspace 配置：

- `shared-version = true`；
- `tag-name = "v{{version}}"`；
- Cargo.toml 里的 `[workspace.metadata.release]`；
- `probe-rs` 包有 pre-release 替换规则，更新 `CHANGELOG.md` 的 Unreleased 标题和链接。

##### 14.4.4 发布细节观察

静态看，`start-release.yml` 的 semver 检查命令写的是：

```text
cargo semver-checks check-release -p probe-rs -p probe-rs-targets
```

而 workspace 中的 Cargo 包名是 `probe-rs-target`（不是 `probe-rs-targets`）。这可能是命名不一致/笔误，需要在发布前确认；否则该检查可能失败，或漏掉目标 crate 的 semver 检查。

另外，`start-release.yml` 静态 PR 模板正文未列出 `probe-rs-espressif`、`probe-rs-linux`、`probe-rs-zephyr`（尽管 `cargo release` 会一并更新并发布它们）；`probe-rs-meta` 则不在 workspace members 中，作为固件侧依赖有独立的版本/发布节奏。

#### 14.5 质量评估

##### 14.5.1 优势

- **协议/状态机测试细**：ARM/RISC-V/Xtensa/RTT/semihosting 都有针对寄存器序列、解析、边界情况的单元测试；
- **无硬件可回归**：FakeProbe、dry-run、mock 让 target YAML/Flash layout/RPC 等路径在 CI 中可测；
- **静态门禁完整**：fmt/clippy/doc/deny/typos/machete/target 格式/MSRV；
- **真实硬件测试有专门流程**：smoke-tester 覆盖寄存器/内存/断点/烧录/stepping/基准，配合 HIL runner 与基准分支；
- **发布工程成熟**：release PR、changelog 片段、签名 tag、crates.io、多平台二进制/安装器、attestation。

##### 14.5.2 局限

- 没有覆盖率门禁（仓库内未见 coverage 阈值/llvm-cov 配置）；
- HIL 不是每个 PR 都跑：需要 `ci:hil-test` 标签，且依赖自托管 ARM64 设备；
- smoke-tester 只测第一个 core，多核目标覆盖有限；stepping 只覆盖 ARM；
- 真实板卡/探针组合不可能覆盖全部 target/probe，部分行为仍依赖用户报告；
- 目标 YAML 的“格式正确”是强检查，但“算法/内存图正确”仍需要 dry-run 和硬件测试；
- 远程/RPC 的安全测试（认证绕过、TLS、资源耗尽）在当前测试中不如功能测试充分；
- 无显式的长期兼容/性能回归门禁（benchmark 是报告/评论，不是严格阻塞）;
- 上述 release semver 检查包名不一致需要维护者确认。

##### 14.5.3 风险与建议

- 对 target 变更：先 dry-run，再 HIL；没有板卡时至少 `target-gen reformat --check` + 目标校验测试；
- 对 DAP/RPC 变更：保持 schema 兼容，或同步升级客户端/服务端；运行协议级测试；
- 对硬件/协议变更：加 mock 回归，再用 HIL 验证时序；
- 对发布：核对 semver 检查包名、changelog 片段、独立版本 crate（mi/rpc）、release note；
- 对安全：远程部署优先 SSH/loopback/反向代理，避免依赖 `wss` 的证书校验。

#### 14.6 本章小结

- 测试策略是“单元/协议 mock + FakeProbe/dry-run + HIL smoke-tester”三层，静态 CI 与硬件 HIL 分开运行。
- FakeProbe 能覆盖 target/Flash/RPC 的大部分无硬件路径，但无法替代物理探针、时序和电气层面的测试。
- smoke-tester 覆盖寄存器/内存/断点/烧录/stepping/基准，当前限于单核与 ARM stepping；HIL 通过标签和自托管 runner 受控执行。
- CI 覆盖多平台 check、nextest、fmt/clippy/doc/deny/typos/machete、target 格式和 MSRV；基准报告有基线噪声比较，但不是硬阻塞门禁。
- 发布使用 changelog 片段、xtask、cargo-release、cargo-dist、Homebrew 和 GitHub attestations；发布链路的静态命名/版本细节仍需维护者核对。
- 质量整体较高，但覆盖率、HIL 范围、远程安全和发布细节是继续改进的方向。

下一章对比 probe-rs 与 OpenOCD：定位、许可、目标/探针覆盖、调试前端、RTT/半主机、RTOS/SVF/MIPS/ARC 以及性能与成熟度。

## 第五部分 评估

### 第 15 章 与 OpenOCD 的对比

#### 15.1 定位与形态

##### 15.1.1 probe-rs

probe-rs 首先是一个 Rust 库：

- `Probe`/`Session`/`Core`/`MemoryInterface`/`Target`；
- 内置探针驱动、ARM/RISC-V/Xtensa 架构、CMSIS-Pack FLM 烧录；
- 在其上提供 `probe-rs` CLI、`cargo-flash`、`cargo-embed`、DAP server、GDB server、RPC server；
- 工具本身也通过 RPC 调用核心库，CLI 和远程客户端共享同一套 endpoint。

它的产品线更像“SDK + 一套现代 CLI/IDE 集成”，而不是单一守护进程。

##### 15.1.2 OpenOCD

OpenOCD 的核心形态是：

- C 实现的守护进程；
- 通过 Tcl 配置脚本描述 adapter/target/flash/RTOS；
- 对外提供 GDB remote server（以及 Tcl/RPC/其他前端接口）；
- 大量芯片配置、flash 驱动、RTOS 脚本和 probe 适配器。

它更偏向“调试守护进程 + 配置生态”，灵活性来自 Tcl 和大量 target 配置；库化/嵌入通常不是它的主要使用方式。

##### 15.1.3 形态差异的影响

| 方面 | probe-rs | OpenOCD |
| --- | --- | --- |
| 主要消费者 | Rust 应用、Cargo 工具、VSCode、CLI | GDB、Tcl 脚本、IDE 插件 |
| 扩展方式 | Rust trait + 目标 YAML + 插件注册 | Tcl 配置/脚本、C 插件/目标驱动 |
| 远程/共享 | 内建 RPC server、DAP/GDB/CLI 客户端 | GDB TCP、Tcl/自定义前端 |
| 嵌入式集成 | 可直接依赖 `probe-rs` crate | 通常以进程/守护进程方式集成 |
| UI/IDE 体验 | 自带 DAP、SVD、RTT/defmt | 依赖 GDB 前端和额外插件 |

#### 15.2 许可：MIT/Apache 与 GPL-2.0

probe-rs 的 workspace license：

```toml
license = "MIT OR Apache-2.0"
```

OpenOCD 以 GPL-2.0-or-later 发布。

##### 15.2.1 影响

- **probe-rs**：宽松许可，允许在闭源产品中链接/嵌入；只需保留版权/许可声明。对于要交付给客户的桌面工具、IDE 插件、内部平台，这通常是最直接的优势。
- **OpenOCD**：GPL 的 copyleft 义务会传递到分发的衍生作品；如果把它作为可执行进程调用，和把 GPL 代码链接进自己的产品，法律边界不同，但都需要结合具体分发方式评估。
- **目标 YAML/脚本**：probe-rs 的 YAML 和 OpenOCD 的脚本可能来自不同来源，复制时还要注意原始版权/许可；这里讨论的是项目主体许可，不构成法律意见。

##### 15.2.2 选型含义

- 要把调试能力**嵌入产品**或发行**闭源二进制**：probe-rs 的许可通常更合适；
- 内部工具、不对外分发，或本来就是 GPL 项目：OpenOCD 的许可约束通常不是问题；
- 需要复用 OpenOCD 的 Tcl target 配置/社区生态：要接受 GPL 与配置模型的额外复杂度。

#### 15.3 目标与探针覆盖

##### 15.3.1 probe-rs

probe-rs 的覆盖是“目标描述 + 探针驱动”两个维度：

- 目标：当前 265 个目标家族文件 + 13 个 ESP 目标（第 5 章），涵盖 ARM Cortex-M/A/R、RISC-V（32/64）、Xtensa；
- 探针：BlackMagic、XDS110、CMSIS-DAP、FTDI、ST-Link、J-Link、WCH-Link、Sifli UART、Glasgow、CH347、XVC、TI ICDI 等内置驱动；
- 插件探针：ESP USB-JTAG、Linux GPIO/SPI；
- 协议：SWD、JTAG、cJTAG（部分探针/目标）、UART 直连（部分厂商探针）、USB-JTAG。

优势：

- 目标数据由 CMSIS-Pack/FLM 生成，结构统一，能被 target-gen/reformat/CI 校验；
- Rust/Cargo 项目集成顺滑；
- 每个 target 有 memory map、FLM、debug sequence，便于库化；
- probe-rs-espressif 等插件补齐特定生态。

局限：

- 只覆盖 ARM/RISC-V/Xtensa，没有 MIPS/ARC 等架构；
- 探针驱动数量和特殊探针能力不如 OpenOCD 生态全面；
- 一些 IC 的 vendor-specific 行为需要写 Rust sequence/插件；
- 目标数量/覆盖仍依赖社区维护；冷门芯片可能需要自己补 YAML/sequence。

##### 15.3.2 OpenOCD

OpenOCD 的优势是长期积累的配置生态：

- 大量 ARM、RISC-V、MIPS、ARC 等 target 配置；
- 大量 USB/并口/网络探针 adapter 驱动；
- flash 驱动、边界扫描/SVF、RTOS 脚本；
- Tcl 的灵活性允许用户在不改 C 代码的情况下添加配置。

但要付出的代价是：

- target/script 质量/维护程度差异很大；
- 配置是 Tcl，调试/自动化/类型安全不如 Rust API；
- 某些目标/探针需要特定 OpenOCD 版本/厂商分支；
- 把 OpenOCD 能力嵌入 Rust 应用不如直接依赖 probe-rs 自然。

##### 15.3.3 对比

| 维度 | probe-rs | OpenOCD |
| --- | --- | --- |
| 架构覆盖 | ARM、RISC-V、Xtensa | 更广，含 MIPS/ARC 等 |
| 目标描述 | YAML + CMSIS-Pack/FLM | Tcl target 配置 + flash 驱动 |
| 探针覆盖 | 十余种内置 + 插件 | 大量 adapter，生态丰富 |
| 目标一致性 | schema/格式校验强 | Tcl 配置差异大 |
| 扩展门槛 | Rust trait + YAML | Tcl/脚本通常更低，但可维护性依赖配置质量 |
| 典型强项 | Rust/Cargo、CMSIS-Pack、DAP/RTT | 传统/异步探针、RTOS、SVF、MIPS/ARC |

#### 15.4 调试前端：DAP 与 GDB

##### 15.4.1 probe-rs

- **DAP**：原生实现，VSCode 扩展直接使用；支持栈帧、变量、SVD、RTT、半主机、读取/写入内存、反汇编、指令断点；当前只支持一个活动 core；
- **GDB server**：基于 gdbstub，按 core_type 分组，多核同类型 core 作为线程；支持硬件断点、flash `load`、monitor；不支持软件断点/硬件观察点/半主机；
- **CLI debug**：复用 DAP 适配器；
- **MI**：`probe-rs-mi` 仅是 JSON 机器接口，不是 GDB/MI。

##### 15.4.2 OpenOCD

- 主要前端是 GDB remote；
- GDB 负责 DWARF、表达式、源码级 stepping/breakpoints；
- OpenOCD 提供 target description、内存映射、flash、RTOS、semihosting 等后端能力；
- DAP 需要额外前端（例如 Cortex-Debug 的 GDB 模式）或另做桥接，不是 OpenOCD 内建；
- OpenOCD 的 GDB 成熟度、软件断点/观察点、RTOS 线程视图通常更强。

##### 15.4.3 DAP 与 GDB 的体验取舍

| 需求 | probe-rs DAP | probe-rs GDB | OpenOCD + GDB |
| --- | --- | --- | --- |
| VSCode 集成 | 原生 | 需 GDB 前端 | 需 GDB 前端 |
| Rust 类型/变量渲染 | 有 Rust-aware 支持 | 由 GDB 决定 | 由 GDB/扩展决定 |
| SVD 外设视图 | 原生 | 无 | 无（依赖前端插件） |
| 任意表达式 | 不支持完整表达式 | GDB 完整 | GDB 完整 |
| 软件断点 | 无 | 无 | 通常有 |
| 硬件观察点 | 无（DAP 未提供） | 无 | 通常有 |
| RTOS 任务 | 无 | 无 | 通常有 |
| 多核线程 | 当前单核 | 按 `core_type` 分组，同类型多核作为线程 | SMP/多 target 配置 |
| 远程/共享 | 原生 RPC | 基于 RPC 的本地 stub | 以 GDB TCP 为主 |

#### 15.5 RTT、半主机、defmt 的集成度

##### 15.5.1 probe-rs

- **RTT**：完整协议实现；多通道 up/down、符号定位、RAM 扫描、memory port、ChannelMode、DAP 窗口、cargo-embed TUI、`probe-rs run` 流式输出、RPC topic；
- **defmt**：从 ELF 读取 defmt 表并解码；
- **Zephyr**：字典日志解码；
- **半主机**：`run` 和 DAP 有专门处理（文件、控制台、时间、退出、embedded-test 协议）；GDB stub 不处理半主机；
- **embedded-test**：基于半主机协议的内置测试运行器；
- **SWO/ITM**：ARM 的 DWT/ITM/TPIU/TMC，`probe-rs itm`；没有 ETM 指令 trace。

##### 15.5.2 OpenOCD

- 支持 ARM semihosting（GDB 可通过 OpenOCD 使用）；
- 支持 SWO/ITM 等 trace 能力（具体取决于探针/adapter/版本）；
- 某些发行版/厂商分支支持 SEGGER RTT 或相关调试能力；
- 但没有 probe-rs 这样“RTT 控制块 + defmt + Zephyr 字典 + embedded-test + DAP 窗口”的一体化 Rust 工具链。

##### 15.5.3 结论

- 对 **Rust 固件 + Cargo + defmt + RTT** 的团队，probe-rs 的开箱体验明显更完整；
- 对 **GDB + 半主机 + OpenOCD 配置生态** 的团队，OpenOCD 更自然；
- 两者都有 SWO/ITM 能力，但 probe-rs 当前不做 ETM，OpenOCD 的 trace 能力也不是所有 adapter 都支持；
- `semihosting`：OpenOCD 在 GDB 工作流中有优势；probe-rs 在 `run`/测试协议/DAP 集成上有优势（但 GDB stub 自身不处理半主机）。

#### 15.6 RTOS 感知、SVF/边界扫描、MIPS/ARC 等 OpenOCD 优势

##### 15.6.1 RTOS

OpenOCD 通过 RTOS 配置支持 FreeRTOS、Zephyr 等内核的任务/线程视图，能显示任务列表/当前任务/任务栈。probe-rs：

- 没有 RTOS 任务视图；
- Zephyr 只有字典日志；
- DAP/GDB 的“线程”只是 core；
- `profile` 的采样不按任务归因。

这是 probe-rs 的结构性短板；与 DAP 的变量/UI 体验无关，而是缺整个 OS 解析层。

##### 15.6.2 SVF 与边界扫描

OpenOCD 提供：

- SVF 播放（Serial Vector Format，用于 CPLD/FPGA/板级 JTAG 编程）；
- JTAG 边界扫描工具/命令；
- 与 GDB/调试并行的板级测试脚本。

probe-rs 当前没有 SVF/边界扫描支持；它的 JTAG 层主要用于内核调试（DP/JTAG/DTM），不是通用 JTAG 测试工具。

##### 15.6.3 MIPS/ARC 等架构

probe-rs 的 `Architecture` 只有 ARM/RISC-V/Xtensa；OpenOCD 生态覆盖 MIPS、ARC 等架构。对于这些架构的固件，probe-rs 无法直接作为调试器。

##### 15.6.4 其他

- OpenOCD 有大量 target/flash/adapter 配置，特殊板卡支持更快通过脚本接入；
- OpenOCD 的 `-rtos`/SVF/边界扫描/多架构能力形成“板级 bring-up/测试”工具链；
- probe-rs 更强调 Rust 类型安全、DAP、RTT/defmt、CMSIS-Pack 和可嵌入库。

#### 15.7 性能与成熟度

##### 15.7.1 probe-rs

- Rust 实现，`SwdBatch`/`JtagBatch`/`Operation` 批处理，减少探针往返；
- CLI 主流程、DAP、GDB 都通过 RPC server，带来一定序列化/进程内/跨进程开销（`benchmark`/`profile`/`trace`/`itm` 仍直接本地 attach，绕过 RPC）；
- 0.32.0，仍处于 0.x 快速演进期，target coverage/功能迭代快；
- 目标数据由 CMSIS-Pack 生成，Flash 算法是 FLM（黑盒）；
- 测试/CI/HIL 体系较完整（第 14 章），但覆盖范围依赖自托管板卡。

##### 15.7.2 OpenOCD

- C 守护进程，长期历史，GDB 前端成熟；
- 大量 adapter/target/flash 驱动，支持许多老式/特殊硬件；
- 性能因探针、总线、adapter 驱动和操作模式差异大；
- Tcl 灵活性高，但配置复杂度和维护成本也高；
- RTOS/SVF/边界扫描/MIPS/ARC 等高级能力是长期积累。

##### 15.7.3 性能结论

不能给“probe-rs 一定更快/更慢”的结论：

- probe-rs 的批处理/Rust 零成本抽象可能有利；
- RPC/序列化、DAP/GDB 转换、FLM RAM 算法开销可能不利；
- OpenOCD 的 C 实现和成熟驱动可能在某些 adapter/target 上更稳定；
- 最终应使用 `probe-rs benchmark`（只测 probe/链路）和实际目标的 Flash/调试吞吐、时延做对比；
- 对时延敏感操作，避免 RPC 远程调用，使用本地库/CLI。

#### 15.8 选型建议

##### 15.8.1 决策表

| 需求 | 推荐 |
| --- | --- |
| Rust/Cargo 项目、VSCode DAP、RTT/defmt、SVD | probe-rs |
| 需要把调试库嵌入闭源产品 | probe-rs（MIT/Apache） |
| 需要 DAP 原生变量/Rust 类型渲染/SVD | probe-rs |
| 需要 RTOS 任务视图 | OpenOCD |
| 需要 SVF/边界扫描 | OpenOCD |
| 需要 MIPS/ARC | OpenOCD |
| 需要大量特殊 probe/target 配置 | OpenOCD |
| 需要自带 GDB + 软件断点/观察点 + 半主机 | OpenOCD（或 probe-rs + GDB 前端，但功能受限） |
| 需要 RPC 多客户端/远程实验台 | probe-rs serve |
| 需要 CMSIS-Pack/FLM 目标库 | probe-rs |
| 需要 CI 自动化/JSON 机器接口 | probe-rs（`mi`/RPC） |

##### 15.8.2 混用策略

常见组合：

1. **probe-rs 烧录 + OpenOCD 调试**：`probe-rs run/download` 负责 Flash，OpenOCD 负责 RTOS/GDB/特殊调试；需要先释放探针，再启动 OpenOCD；
2. **probe-rs 负责 RTT/CI，OpenOCD 负责板级 bring-up/SVF**：CI 用 probe-rs serve/CLI，实验室用 OpenOCD 做边界扫描/RTOS 调试；
3. **同一代码库两套 target 定义**：probe-rs 用 YAML，OpenOCD 用 Tcl；必须分别维护并验证内存图/Flash 算法一致；
4. **不能同时占用同一个探针**：USB/WinUSB/内核驱动通常不支持两个进程同时打开；需要进程间调度/人工切换，不要把“两个工具同时运行”当成支持；
5. **版本/许可证**：混用不改变各自许可义务；把 OpenOCD 作为独立进程使用与链接进闭源产品是不同问题，需法务确认。

##### 15.8.3 何时不要混用

- 项目只需要一套工具且目标/探针在 probe-rs 覆盖内：不要为“保险”引入 OpenOCD，增加配置/权限/驱动冲突；
- 需要单一可复现 CI 镜像：优先选一种，避免两套 udev/驱动/配置；
- 团队没有 GDB/RTOS 需求：probe-rs 的 DAP/CLI/RTT 足够，OpenOCD 的额外能力反而是维护负担。

#### 15.9 本章小结

- probe-rs 是库优先、Rust/Cargo/DAP/RTT 体验优先的现代工具；OpenOCD 是 GDB/Tcl/板级生态优先的老牌守护进程。
- 许可差异（MIT/Apache vs GPL）对商业嵌入具有决定性影响。
- probe-rs 在 Rust 生态、CMSIS-Pack/FLM、DAP、RTT/defmt、SVD、远程 RPC 上更强；OpenOCD 在 RTOS、SVF/边界扫描、MIPS/ARC、probe/target 覆盖和成熟 GDB 上更强。
- 两者的调试前端/断点能力不同：probe-rs DAP 体验好但单核、GDB stub 功能有限；OpenOCD 依赖 GDB，软件断点/观察点/RTOS 更成熟。
- 混合使用是现实策略，但必须解决探针独占、配置双份维护、版本/许可和 CI 可复现性问题。
- 最终选型应从“架构/探针覆盖、前端、RTOS/SVF 需求、许可、团队语言栈、CI/远程”几个硬约束出发，而不是笼统比较功能数量。

下一章给出 RTT 的实战价值、主要风险和落地/迁移路径。

### 第 16 章 实战价值、风险与选型

#### 16.1 RTT 的实战价值与边界

##### 16.1.1 价值

RTT 最大的价值是**在只有调试接口、没有额外 UART 引脚/硬件资源的情况下，实现双向、多通道、低开销的运行时通信**：

- 固件 `println!`/`defmt`/Zephyr 日志直接到主机；
- 主机可以向目标发送命令，做交互式 shell、参数注入、测试控制；
- 多个通道隔离不同子系统（日志、trace、命令、二进制流）；
- 与 probe-rs 的 `run`/DAP/RPC 集成，开发体验好；
- 在 ARM/RISC-V/Xtensa 上复用同一套内存访问抽象；
- 与 SWO/ITM 相比，不需要专用 trace 引脚/探针 SWO 能力，只需要调试器能读写 RAM。

对 Rust 嵌入式项目尤其有吸引力：

- `defmt` 的压缩格式 + probe-rs 的 ELF 表解码；
- `cargo run` runner 直接出日志；
- `embedded-test` 让 HIL/CI 能拿测试结果；
- `probe-rs` 的 DAP/GDB 与 RTT 共享会话。

##### 16.1.2 边界

RTT 不是“无限日志”：

- 控制块和通道缓冲占用**目标 RAM**；
- 需要固件在运行早期初始化控制块；
- 主机必须通过调试接口持续轮询；没有主机就没有消费者；
- 缓冲是环形结构，消费不及时会丢数据或阻塞；
- 目标缓存/硬件调试权限会影响可见性；
- 目标复位/低功耗/安全锁定后可能不可用；
- 它不是网络协议、没有可靠传输/重传/持久化/加密；
- 它不是生产遥测/崩溃上报通道，不能替代 Flash 日志、持久化日志、远程上报。

##### 16.1.3 RTT、ITM/SWO、UART 的取舍

| 通道 | 引脚/硬件 | 主机依赖 | 双向 | 适合 |
| --- | --- | --- | --- | --- |
| RTT | 无需额外引脚，RAM | 调试器轮询 | 是 | 研发日志、交互、测试 |
| ITM/SWO | SWO 引脚/探针支持 | 探针接收 trace | 基本单向 | 高频事件/硬件 trace |
| UART | 需要引脚/外设 | 独立串口 | 是 | 生产日志、现场诊断、无调试器场景 |
| 内存 trace | 目标 trace 组件 | 调试器读取 | 否 | 短时爆发、时间敏感 |

RTT 是“开发台”工具；现场/量产应优先考虑 UART、持久化日志或受控的远程上报。

#### 16.2 主要风险

##### 16.2.1 `BlockIfFull`：目标被日志卡住

RTT 的通道模式默认可以是 `BlockIfFull`；probe-rs CLI 默认把 RTT 配置为 `BlockIfFull`，defmt 通道在未显式配置时也会被强制为 `BlockIfFull`。

风险：

- 主机没有消费（窗口关闭、进程崩溃、调试器断线、CI job 被取消）时，目标写满缓冲后会在写 RTT 的位置阻塞；
- 如果阻塞发生在中断关闭/临界区内，会引发看门狗复位或系统死锁；
- `defmt` 的全局通道尤其容易成为单点；
- 多个任务同时写同一通道时，目标侧还需要锁，`BlockIfFull` 会把锁争用放大。

缓解：

- 对实时路径/ISR 使用 `NoBlockSkip` 或 `NoBlockTrim`；
- 增大缓冲并保证持续消费者；
- 把日志通道与关键任务解耦（ring buffer + 后台 flush）；
- 不要在关中断临界区写 RTT；
- 在 CI/自动化里明确消费者退出/重连策略；
- 不要无条件依赖默认 `BlockIfFull`。

##### 16.2.2 调试口依赖

RTT 需要调试接口可访问：

- 量产固件可能禁用调试口、烧断 fuse、启用 secure debug 认证；
- 低功耗模式可能关闭调试电源/时钟；
- 安全启动/TrustZone 可能限制 RAM 访问；
- 某些目标在复位后需要 debug authentication 才能 attach；
- 远程实验台还依赖探针/server/网络。

因此：

- RTT 不能作为现场设备的唯一诊断通道；
- 产品发布前要定义调试口生命周期（研发开放 → 试产受控 → 量产关闭/认证）；
- 不要在生产固件中保留无条件 RTT 初始化/缓冲占用；
- 现场诊断应依赖 UART/持久化日志/遥测；调试口只在返修/授权时启用。

##### 16.2.3 RAM 成本

RTT 需要：

- 16 字节 magic + 头部 + 每个通道的描述符；
- 每个通道的 `size` 字节缓冲区（实际可用 `size-1`）；
- 固件侧的同步/包装代码；
- 启用 defmt 时的 defmt 数据/格式化代码；
- 扫描/初始化开销。

对 RAM 很小的目标：

- 缓冲区大小直接影响可用堆/栈；
- 多通道会把 RAM 切成很多小块；
- RTT 控制块可能被链接器放到不该放的位置（尤其 `.bss`/自定义段）；
- 图像/RAM boot 场景需要把 RTT 区放到正确的 RAM 段。

建议：

- 定义清楚的 RAM budget（控制块 + 缓冲 + 栈 + 其他诊断）；
- 只保留必要通道；
- 对生产构建编译掉 RTT；
- 用链接器 section/符号确保控制块位于预期 RAM。

##### 16.2.4 Cache 一致性

RTT 是共享内存：

- Cortex-M7 等 D-Cache 可能让主机读到旧数据/看不到写指针更新；
- RISC-V 可能有 CacheSync 钩子（取决于目标/厂商）；
- Xtensa 侧 cache maintenance 支持有限/有 TODO；
- 目标 CPU 与调试器对共享内存的视图可能不一致。

缓解：

- 把 RTT 控制块/缓冲放在 non-cacheable 区域；
- 固件在写 RTT 前后做 cache clean/invalidate（需架构支持）；
- 避免把 RTT 放在与 DMA/CPU 共享的易失区域；
- 对 cache 问题做专项测试（不只是“能打印”）。

##### 16.2.5 多任务竞争

RTT 协议假设单生产者/单消费者，但目标应用可能：

- 多个任务/中断写同一通道；
- 一个任务写、一个任务读 down channel；
- 主机端多个消费者（DAP 窗口 + RTT UI + RPC 客户端）；
- 目标侧 ring buffer 没有跨任务锁，指针更新可能竞争。

风险：

- 数据交错/丢失；
- `ReadPointerChanged` 导致重连；
- `BlockIfFull` 下锁持有者被阻塞，其他任务陪葬；
- down channel 的短写/丢弃。

缓解：

- 一个通道一个 producer；需要共享时加目标侧临界区；
- 使用独立通道而不是多任务共用；
- 主机侧保证一个通道一个消费者（通过 RPC server 集中）；
- 对 down channel 做重试/队列；
- 关键路径使用非阻塞模式并接受丢弃。

##### 16.2.6 生产不可用/安全风险

RTT 不是生产遥测：

- 生产设备没有主机轮询；
- 调试口暴露是攻击面（内存读写、固件提取、绕过安全）；
- RTT 可能泄露敏感日志/密钥/内存；
- 远程 server 如果没有正确鉴权/TLS，会把调试能力暴露给网络；
- `probe-rs serve` 的 `HostFiles::Deny` 只限制半主机访问主机文件，不解决 RTT/固件数据本身的机密性；
- RTT 的日志可能包含地址/符号/堆栈，不适合直接上传公开 issue（见第 11 章的 report 隐私）。

结论：RTT/调试能力应视为**研发和授权服务设施**，不是量产产品的运行时依赖。

##### 16.2.7 其他常见风险

- attach 时序：固件未初始化 RTT 时找不到控制块；复位后残留旧控制块；
- ELF 不匹配：旧 ELF 的 `_SEGGER_RTT` 地址/通道布局与目标不一致；
- scanning：没有 ELF 符号/no `--scan-region` 时不轮询；
- 通过 core 轮询（没有 memory port）可能导致 halt，破坏实时性；
- 缓冲区大小 `size-1`、通道数 255、名称 128 字节等协议上限；
- 低功耗/睡眠下调试不可用；
- 多核目标上 RTT 绑定某个 core/memory port，选错 core 会读不到；
- 远程上传/临时文件/令牌管理带来的运维风险。

##### 16.2.8 风险矩阵

| 风险 | 影响 | 缓解 |
| --- | --- | --- |
| `BlockIfFull` + 无消费者 | 目标冻结/看门狗 | 非阻塞模式、保证消费者、ISR 不写 |
| 调试口被禁用 | RTT 完全不可用 | 调试口生命周期策略、现场日志 |
| RAM 不足 | 缓冲被挤占/链接失败 | RAM budget、单通道、生产编译掉 |
| Cache 不一致 | 日志丢失/乱码 | non-cacheable、cache maintenance、测试 |
| 多任务写同一通道 | 数据交错/死锁 | 每通道单 producer、锁、独立通道 |
| 量产误用 | 安全/稳定性/合规风险 | 研发/量产构建分离、安全评审 |
| 远程 server 暴露 | 未授权调试 | SSH/回环/TLS、ProbeAccess、网络安全 |
| ELF/控制块不匹配 | 找不到/读错通道 | 版本一致、清理控制块、扫描区域 |

#### 16.3 适用与不适用场景

##### 16.3.1 适合

- 芯片 bring-up、外设/驱动调试；
- 开发板/实验台上的日志、交互 shell、参数注入；
- Rust + defmt 项目；
- 自动化测试/HIL/CI（`run` + `embedded-test`）；
- 多通道日志（日志/命令/trace）且 RAM 有余量；
- 需要原生 DAP/VSCode、SVD 外设视图、Rust 类型渲染；
- 需要远程实验台（probe-rs serve）且网络/权限受控；
- 需要可嵌入的 MIT/Apache 调试库。

##### 16.3.2 有条件适合

- RAM 很小：必须严格裁剪缓冲/通道；
- 安全启动/调试认证：必须在授权流程内使用；
- 低功耗：需要在唤醒/调试状态下使用；
- 硬实时：必须使用非阻塞 RTT 并接受丢日志，或改用 ITM/UART；
- 多核：需要明确 RTT 绑定哪个 core/memory port；
- 多任务：需要目标侧锁/通道隔离；
- OpenOCD 已有 RTOS/SVF 需求：可能混合而非替代。

##### 16.3.3 不适合

- 量产固件的现场日志/远程遥测；
- 调试口被永久关闭/安全熔断的设备；
- 只有极小 RAM/无法为诊断预留空间的设备；
- 安全关键/生命关键系统，把 RTT 当安全相关通道；
- 需要严格硬实时且无法接受 `BlockIfFull` 的系统；
- 需要 RTOS 任务视图/SVF/边界扫描/MIPS/ARC 的团队（应选 OpenOCD 或混合）；
- 希望 RTT 替代 UART/持久化日志作为唯一故障诊断手段的产品。

#### 16.4 采用路径

##### 16.4.1 新项目

推荐顺序：

1. **验证目标/探针**：`probe-rs list`/`info`，确认 target 存在、探针能 attach；
2. **烧录路径**：安装 probe-rs，配置 `.cargo/config.toml` runner，先用 `probe-rs run`/`download` 验证 Flash；
3. **RTT/defmt**：接入 RTT 库/defmt；配置通道大小、模式；把 RTT 缓冲放到合适的 RAM 段；先只开一个日志通道；
4. **DAP**：配置 VSCode launch（`coreConfigs`、`rttEnabled`、`svdFile`、`catchHardFault` 等），验证栈/变量/断点；
5. **配置固化**：`.probe-rs.toml` presets/探针表，仓库内固定 runner/launch 配置；
6. **自动化**：`probe-rs run` 退出码、embedded-test、smoke-tester/HIL；必要时 `probe-rs serve`；
7. **安全/量产**：定义调试口在生产构建中的开关/认证/移除；RTT 缓冲在 release 构建中裁剪或关闭。

不要一开始就引入所有高级能力；先把“烧录 + RTT + 可重复 CI”跑通，再引入 DAP/SVD/远程。

##### 16.4.2 从 OpenOCD/GDB 迁移

步骤：

1. **盘点**：目标架构、探针、现有 RTOS/SVF/边界扫描/MIPS/ARC 需求；
2. **PoC 一个板卡**：用 probe-rs 验证 flash、RTT、断点、栈/变量；不要直接全量切换；
3. **目标 YAML 校验**：用 `target-gen`/`target-gen reformat --check`，对照原 target 配置的 memory map/Flash 算法；
4. **保留 OpenOCD 回退**：RTOS/SVF/特殊探针继续用 OpenOCD；先只迁移烧录/RTT/CI；
5. **冻结版本**：固定 probe-rs/探针驱动/目标 YAML 版本，避免自动升级破坏；
6. **CI 化**：把 smoke-tester/HIL、基准、`--report`（注意隐私）接入；
7. **切换/回滚**：定义回滚条件（Flash 失败率、RTT 丢日志、调试功能缺失、板卡兼容性问题）；
8. **许可证评估**：如果要把工具嵌入/分发，确认 MIT/Apache 与 GPL 的边界。

##### 16.4.3 与 OpenOCD 混用

推荐分工：

| 任务 | 工具 |
| --- | --- |
| 烧录/CI/自动化 | probe-rs |
| RTT/defmt/CLI 日志 | probe-rs |
| DAP/VSCode/SVD | probe-rs |
| RTOS 任务视图 | OpenOCD |
| SVF/边界扫描 | OpenOCD |
| MIPS/ARC | OpenOCD |
| 特殊探针/冷门目标 | 视支持情况，可能要 OpenOCD |

混用规则：

- **同一探针同一时刻只能一个工具持有**；切换前显式释放；
- 不要把 probe-rs 和 OpenOCD 同时连同一个目标；
- 两套 target 描述要同步维护，尤其 memory map/Flash 范围；
- 用脚本/文档规定切换顺序；
- 远程实验台用 probe-rs serve 时，OpenOCD 不能同时直接占用该探针；
- 许可证/分发：OpenOCD 作为独立进程还是链接进产品，需要法务确认。

##### 16.4.4 选择清单

在立项/PoC 前回答：

1. 架构是否在 probe-rs 覆盖内（ARM/RISC-V/Xtensa）？是否需要 MIPS/ARC？
2. 是否需要 RTOS 任务视图、SVF、边界扫描？
3. 前端是 VSCode/DAP 还是 GDB/RTOS？
4. 是否需要 RTT/defmt/Zephyr/embedded-test？
5. 是否需要 MIT/Apache 可嵌入许可？
6. 是否需要远程/多用户/CI（probe-rs serve）？
7. 目标/探针是否在支持矩阵内？谁维护 YAML/FLM？
8. 量产是否关闭调试口？RTT 是否会被生产依赖？
9. RAM/时序/安全预算是否允许？
10. 失败时的回退方案是什么？

##### 16.4.5 PoC 指标

建议在真实板卡上量化：

- attach 成功率、Flash 成功率/耗时、reset 行为；
- RTT 通道吞吐/丢日志率、`BlockIfFull` 对时序的影响；
- DAP 栈/变量/断点体验、SVD 读取副作用；
- RTOS 任务/SVF/特殊探针是否必须保留 OpenOCD；
- CI/HIL 稳定性与 flaky 率；
- 远程 server 的延迟/认证/文件上传；
- 许可证/分发影响。

#### 16.5 团队落地建议

##### 16.5.1 配置与版本

- 固定 probe-rs 版本、目标 YAML/FLM 版本、探针驱动版本；
- 仓库内保留 `.cargo/config.toml` runner、`.probe-rs.toml` presets/探针表、DAP launch 配置；
- 使用 `target-gen` 生成/格式化目标，review diff；
- 不在多个工具间共享未校验的 target 描述；
- 远程 server 的 users/tokens 配置纳入安全审查。

##### 16.5.2 目标描述与 Flash

- 为目标家族指定 owner（YAML/FLM/sequence）；
- 生成/更新后用 dry-run + HIL 验证；
- 对 Flash 算法/内存图的错误保留回归测试（参考第 14 章的 dry-run fixtures）；
- 避免手工修改生成文件而不标记来源；
- 关注 `generated_from_pack`/`pack_file_release`。

##### 16.5.3 RTT 使用规范

- 定义 RAM budget；
- 默认非阻塞/有限阻塞策略，不要在所有通道无脑 `BlockIfFull`；
- ISR/临界区不写 RTT；
- 每通道单 producer；多任务共享时加锁或分通道；
- 保证主机消费者（CI/IDE）持续运行；
- 调试口启停纳入产品生命周期；
- 生产构建裁剪/移除 RTT 与调试代码。

##### 16.5.4 测试与 CI

- 单元测试/nextest + target 格式检查；
- HIL 用 smoke-tester/embedded-test；PR 标签控制；
- 基准使用 bench-report/基线噪声；
- 失败时用 `--report`，但注意 ELF/日志隐私；
- 远程 CI 用 `probe-rs serve`，限制 ProbeAccess、用 SSH/回环/可信网络；
- 失败/回滚流程明确（保留 OpenOCD/旧固件烧录方案）。

##### 16.5.5 安全

- 生产关闭调试口或启用 secure debug；不要保留默认开放；
- RTT/日志可能泄露敏感信息，评审内容/清理；
- `probe-rs serve` 不要直接暴露公网；用 SSH/反向代理 TLS/防火墙；
- 令牌高熵、最小权限；Unix socket 权限；
- 远程上传临时文件/磁盘清理；
- 许可证/供应链（cargo-deny、发布的 attestations）纳入合规。

##### 16.5.6 团队能力与分工

- 至少一人负责 target YAML/FLM/序列与 HIL；
- 至少一人负责 CI/远程实验台/安全；
- 开发培训：RTT 风险、DAP/GDB 限制、如何读日志/report；
- 文档：本地/远程连接、探针表、presets、回退；
- 对“线程=core”“无 RTOS 视图”“无软件断点/观察点”“无 ETM”有明确预期，避免误用。

#### 16.6 本章小结

- RTT 的实战价值是研发阶段的低引脚、多通道、可交互调试；它不是生产遥测/现场诊断方案。
- 主要风险是 `BlockIfFull`、调试口生命周期、RAM/时序预算、Cache 一致性、多任务竞争和生产安全；这些风险必须通过固件设计、配置和流程控制，而不是依赖工具自动解决。
- 适用场景是 bring-up、开发台、Rust/defmt、HIL/CI、DAP/SVD 调试；不适用场景是量产现场日志、调试口关闭的设备、极小 RAM、安全关键核心链路、需要 RTOS/SVF/MIPS/ARC 的场景。
- 采用路径应分阶段：烧录/RTT → DAP/SVD → CI/HIL → 安全/量产策略；迁移时保留 OpenOCD 回退，混用时严格串行探针。
- 团队落地要固定版本/配置/目标 YAML、建立 HIL 与基准、明确调试口/RTT 规范、审查远程安全与许可证；把 RTT 当作研发基础设施，而不是产品运行时依赖。

至此，从项目概览、核心库、调试/观测、工具/插件、测试/发布到风险和选型的主线已经完整串起来；下面的附录整理了基于源码核验的 crate 清单、CLI 命令速查、探针与目标支持矩阵、RTT 协议与配置参数、关键源码索引及版本基线。

## 附录

### 附录 A：crate 清单与依赖关系

Workspace 根 `Cargo.toml` 统一设定 `version = "0.32.0"`、`edition = "2024"`、`license = "MIT OR Apache-2.0"`、`rust-version = "1.95"`（含 14 个 workspace 成员 + 1 个独立固件侧 crate `probe-rs-meta`，`exclude = ["probe-rs/tests/gpio-hal-blinky"]`）。

| 目录 | Cargo 包名 | 版本 | Publish | Features（默认 / 可选） | 内部 workspace 依赖 | 职责与核心外部依赖 |
| --- | --- | --- | --- | --- | --- | --- |
| `probe-rs` | `probe-rs` | `0.32.0` | yes | 默认：`builtin-targets`、`cmsisdap_v1`、`hidapi-basic-udev`、`builtin-formats`、`coredump`；可选：`flate2`、`test`、`object`、`hexdump` | `probe-rs-target`（含 build-dep `bincode`） | 核心库：探针驱动、ARM/RISC-V/Xtensa 架构、会话、烧录、RTT、半主机（`nusb`、`hidapi`、`serialport`、`object`、`bincode`、`jep106`、`zerocopy`、`rmp-serde`） |
| `probe-rs-target` | `probe-rs-target` | `0.32.0` | yes | 可选：`bincode` | — | 目标 YAML/bincode schema 与校验（`serde`、`indexmap`、`jep106`、`base64`、`yaml_serde`） |
| `probe-rs-debug` | `probe-rs-debug` | `0.32.0` | yes | — | `probe-rs`、`probe-rs-target` | DWARF 解析、栈展开、异常帧、惰性变量树与 Rust/C 渲染、stepping（`gimli`、`addr2line`、`object`、`typed-path`） |
| `probe-rs-tools` | `probe-rs-tools` | `0.32.0` | yes | 默认：`remote`、`cmsisdap_v1` | `probe-rs`（`default-features=false`）、`probe-rs-debug`、`probe-rs-target`、`probe-rs-espressif`、`probe-rs-zephyr`、`probe-rs-mi`、`probe-rs-rpc`（`clap`）、`probe-rs-rpc-client`；Linux 加 `probe-rs-linux` | `probe-rs` 主二进制 + `cargo-flash`/`cargo-embed` multicall、DAP、GDB（`gdbstub =0.7.8`）、RPC server（`axum`/`postcard-rpc`）、`defmt-decoder`、`capstone`、`svd-parser`、`ratatui`、`fxprof-processed-profile`、`espflash` |
| `probe-rs-rpc` | `probe-rs-rpc` | `0.1.0` | yes | 可选：`clap`、`remote`（`shared-version = false`） | — | RPC 线协议类型、69 个 endpoint、6 个 topic、memory/WS/Unix 传输（`postcard`、`postcard-rpc`、`postcard-schema`、`tokio`） |
| `probe-rs-rpc-client` | `probe-rs-rpc-client` | `0.1.0` | yes | 可选：`remote`（`shared-version = false`） | `probe-rs-rpc` | 异步 RPC 客户端、schema 校验、SSH 隧道、SHA-256 上传缓存（`postcard-rpc`、`tokio`、`sha2`、`rustls`、`tokio-tungstenite`） |
| `probe-rs-mi` | `probe-rs-mi` | `0.2.0` | yes | — | — | 机器可读 JSON schema（`info::BasicDeviceInfo`、`meta::Meta`；`semver`、`serde`） |
| `probe-rs-espressif` | `probe-rs-espressif` | `0.32.0` | yes | — | `probe-rs`（`flate2`）、`probe-rs-target`（含 build-dep `bincode`） | Espressif 全栈插件：13 个目标、12 个序列、ESP USB-JTAG、IDF loader（`espflash 4.7`、`nusb`、`bincode`） |
| `probe-rs-linux` | `probe-rs-linux` | `0.32.0` | yes | — | `probe-rs` | Linux GPIO bit-bang 与 spidev SWD 探针插件（`gpiocdev 0.8`、`spidev 0.7`；非 Linux 为 no-op） |
| `probe-rs-zephyr` | `probe-rs-zephyr` | `0.32.0` | yes | — | — | Zephyr 字典日志解码库（`object`、`serde_json`、`flate2`、`base64`） |
| `target-gen` | `target-gen` | `0.32.0` | yes | — | `probe-rs`、`probe-rs-espressif`、`probe-rs-target` | CMSIS-Pack / Keil `index.pidx` / FLM ELF 到目标 YAML 的生成、测试与格式化工具（`cmsis-pack`、`goblin`、`zip`、`reqwest`、`yaml-edit`） |
| `smoke-tester` | `smoke_tester` | `0.32.0` | **no** | — | `probe-rs`、`probe-rs-espressif`、`smoke_tester_macros` | HIL 硬件测试与内存/烧录基准框架（`libtest-mimic`、`linkme`、`toml`、`nusb`） |
| `smoke-tester-macros` | `smoke_tester_macros` | `0.32.0` | **no** | — | — | `#[test(core\|session)]` 过程宏，向 `linkme` 切片注册测试（`syn 3`、`quote`、`proc-macro2`） |
| `xtask` | `xtask` | `0.32.0` | **no** | — | — | 维护自动化：PR 检索、changelog 校验与组装、release 触发、DAP schema 代码生成（`xshell`、`clap`、`regex`、`schemafy_lib`） |
| `probe-rs-meta` *(独立 crate)* | `probe-rs-meta` | `0.1.0` | yes | —（零依赖、`#![no_std]`） | — | 固件侧 ELF `.probe-rs.{version,chip,timeout}` 注入宏与 `probe-rs.x` 链接脚本 |

---

### 附录 B：CLI 命令速查

#### B.1 全局选项（`probe-rs [GLOBAL_OPTS] <SUBCOMMAND>`）

| 选项 | 环境变量 | 默认值 / 说明 |
| --- | --- | --- |
| `--log-file <PATH>` | — | 输出 JSON 日志到指定文件（覆盖 `--log-to-folder`） |
| `--log-to-folder` | — | 输出日志到应用数据目录，自动保留最近 20 个 `.log` 文件 |
| `-r, --report[=<PATH>]` | — | 传路径须用 `=`（`require_equals = true`），默认 `./report.zip`；仅本地失败时生成并返回退出码 0 |
| `--host <URL>` *(`remote`)* | `PROBE_RS_REMOTE_HOST` | 远程 server：`ws://`、`wss://`、`ssh://`、`socket://` |
| `--token <TOKEN>` *(`remote`)* | `PROBE_RS_REMOTE_TOKEN` | 远程 WebSocket / SSH 认证令牌 |
| `--preset <NAME>` | `PROBE_RS_CONFIG_PRESET` | 加载 `.probe-rs.*` 中 `[presets.<NAME>]`（未指定且存在 `default` 时自动应用） |

#### B.2 共享选项组

- **`ProbeOptions`**：`--chip` (`PROBE_RS_CHIP`)、`--chip-description-path` (`PROBE_RS_CHIP_DESCRIPTION_PATH`)、`--protocol <swd|jtag|cjtag>` (`PROBE_RS_PROTOCOL`)、`--cycle-power` (`PROBE_RS_CYCLE_POWER`)、`--non-interactive` (`PROBE_RS_NON_INTERACTIVE`)、`--probe <SELECTOR>` (`PROBE_RS_PROBE`)、`--speed <kHz>` (`PROBE_RS_SPEED`)、`--connect-under-reset` (`PROBE_RS_CONNECT_UNDER_RESET`)、`--allow-erase-all` (`PROBE_RS_ALLOW_ERASE_ALL`)、`--attach-timeout <secs>` (`PROBE_RS_ATTACH_TIMEOUT`)。
- **`BinaryDownloadOptions`**：`--disable-progressbars`、`--disable-double-buffering`、`--restore-unwritten`、`--flash-layout <file.svg>`、`--preverify`、`--verify`、`--chip-erase`、`--read-flasher-rtt`、`--prefer-flash-algorithm <a,b>` (`PROBE_RS_PREFER_FLASH_ALGO`)、`--ram-chunk-size <bytes>`。（原 `--dry-run` 已从 CLI 移除。）
- **`FormatOptions`**：`--binary-format <target|bin|hex|elf|idf|uf2>`、`--base-address`、`--skip`、`--skip-section`、`--idf-{bootloader,partition-table,target-app-partition,flash-mode,flash-freq}`。
- **`CoreOptions`**：`--core <usize>`（默认 `0`）。

#### B.3 全部 21 个 `probe-rs` 子命令与 2 个 Cargo 外壳

| 子命令 | 支持 `--host` 远程 | 关键参数与标志 | 用途 |
| --- | --- | --- | --- |
| `run` | 是 | `<PATH> [TEST_FILTER...]`、`Probe/Download/Format/MonitoringOptions`、`--no-catch-{reset,hardfault,svc,hlt}`、`--semihosting-file`、`--list`/`--exact`/`--ignored`/`--nocapture` | 烧录、运行并流式监控 RTT/defmt/Zephyr/串口/半主机；含 `.embedded_test` 时自动切测试模式 |
| `attach` | 是 | `[PATH]`、`Probe/Format/MonitoringOptions`、`--no-catch-*` | 不烧录不复位，直接附着到运行中目标 |
| `download` | 是 | `<PATH>`、`Probe/Download/FormatOptions`、`--start` *(无 `--reset`)* | 烧录 ELF/BIN/HEX/UF2/IDF 镜像 |
| `verify` | 是 | `<PATH>`、`Probe/FormatOptions`、`--disable-progressbars`、`--read-flasher-rtt` | 校验目标 Flash 内容（不匹配返回退出码 1） |
| `erase` | 是 | `ProbeOptions`、`--disable-progressbars`、`--read-flasher-rtt` | 擦除全部非易失存储 |
| `reset` | 是 | `CoreOptions`、`ProbeOptions`、`--method <pin\|core>` | 通过复位线或调试接口复位目标 |
| `read` | 是 | `<b8\|b16\|b32\|b64> <ADDR> <WORDS>`、`Core/ProbeOptions`、`-o/--output`、`-f/--format <ihex\|simple-hex\|hex-table\|binary>` | 读取目标内存（结束后恢复核运行） |
| `write` | 是 | `<b8\|b16\|b32\|b64> <ADDR> <VALUES...>`、`Core/ProbeOptions` | 写入目标 RAM |
| `list` | 是 | — | 列出已连接探针（标注无权限状态并给出 udev 等提示） |
| `info` | 是 | `ProbeOptions`、`-v/--verbose`、`--target-sel <HEX>`、`--scan-chain <IR_LEN,...>` | 自动识别芯片或枚举 SWD/JTAG/cJTAG DP/AP/ROM/RISC-V DM |
| `chip` | 是 | `list` \| `info <NAME>` | 查询内置芯片注册表与内存映射 |
| `debug` | 是 | `[BINARY]`、`Core/Probe/DownloadOptions`、`--launch`、`-c/--command <CMD>`、`--no-rtt`、`--no-catch-*` | 交互/脚本化 CLI 调试器（复用 DAP 适配器） |
| `dap-server` | 是 *(TCP 每连接独立 RPC)* | `--port <u16>`、`--ip <IP>`（默认 `127.0.0.1`）、`--single-session`（别名 `--vscode`） | MS-DAP 服务端（默认 stdio，传 `--port` 切 TCP） |
| `gdb` | **否** *(仅本地 RPC)* | `[PATH] [GDB_ARGS...]`、`ProbeOptions`、`--gdb-connection-string`（默认 `localhost:1337`）、`--reset-halt`、`--gdb <BIN>` | GDB RSP server（可选自动拉起 GDB） |
| `trace` | **否** | `<LOC>`、`Core/ProbeOptions` | 每 50ms 轮询单地址 `u32`，小端输出 `(time_ms, value)` |
| `itm` | **否** | `Core/ProbeOptions`、`memory <CORECLK>` \| `swo <DURATION_MS> <CLK> <BAUD>` | 经 TMC/ETB 或 SWO 捕获并打印原始 ITM 包 |
| `profile` | **否** | `run` 选项、`--flash`、`--reset`、`--duration <SECS>`、`flat [--line-info --core --limit] (naive\|pcsr\|itm <CLK> <BAUD>)` \| `callstack [--rate --cores --output-format firefox-profiler] (naive-dwarf\|naive-frame-pointer)` | 平面 PC 热点或调用栈火焰图采样（输出 `probe-rs-profile.json.gz`） |
| `benchmark` | **否** | `ProbeOptions`、`--address <HEX>`、`--min-speed`、`--max-speed`、`--word-size <8\|32\|64>`、`--iterations`（默认 5） | 测量调试探针 RAM 读写带宽与校验稳定性 |
| `complete` | **否** | `[--shell <SHELL>]`、`install [-m/--manual]` \| `probe-list <INPUT>` \| `chip-list <INPUT>` | 安装 shell 补全与动态探针/芯片补全 |
| `mi` | `mi info` 是；`mi meta` **否** | `meta` \| `info [ProbeOptions]` | 输出机器可读 JSON（版本元数据或自动识别芯片名） |
| `serve` *(`remote`)* | **否** *(本身为服务端)* | 由 `.probe-rs.*` 中 `[server]` 配置 | 启动 WebSocket / Unix socket 远程 RPC 服务 |
| `cargo-flash` *(multicall)* | 是（`--host`/`--token`） | `--reset-halt`、`--log`、`--path`、`--work-dir`、`Cargo/Probe/Download/FormatOptions`、`--preset` | Cargo 构建并烧录（无交互监控） |
| `cargo-embed` *(multicall)* | 仅 `Embed.toml` `[<profile>.remote]` | `[config_profile]`、`--config-file`、`--chip`、`--probe`、`--disable-progressbars`、`--work-dir`、`--path`、`CargoOptions`、`--preset` | Cargo 构建 + 烧录 + RTT TUI / GDB（历史兼容入口） |

---

### 附录 C：探针与目标支持矩阵

#### C.1 15 个探针驱动能力总表（按 `DRIVERS` 注册顺序 + 3 个插件）

| 驱动 (`ProbeFactory`) | 传输 | 线协议 | SWD / JTAG 层次 | ARM | RV | Xtensa | SWO | 目标电压 | TargetSerial | 硬件复位 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Black Magic** (`BlackMagicProbeFactory`) | USB CDC-ACM 串口 / TCP | SWD、JTAG | `BitbangSwd` (+ ADIv5 加速) / `JtagProbe` | ✓ | ✓ | ✓ | ✗ (stub) | ✓ | ✗ | `target_reset` 未实现 | V0–V4 远程协议；TCP 经 `1d50:6018:host:port` |
| **XDS110** (`Xds110Factory`) | USB bulk | SWD、JTAG、cJTAG (Long) | 原生 `SwdProbe` (`handles_wait`) / `JtagProbe` | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✓ | 排在 CMSIS-DAP 前避免被抢枚举；cJTAG Short 在 `attach` 拒绝 |
| **CMSIS-DAP** (`CmsisDapFactory`) | USB HID (v1) / USB bulk (v2) / TCP | SWD、JTAG | 原生 `SwdProbe` (`handles_ap_pipeline`) / `JtagProbe` | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ | SWJ pins；TCP 用 `0000:0001:addr`（默认 `:4441`） |
| **FTDI** (`FtdiProbeFactory`) | USB (MPSSE) | JTAG | `BitbangSwd` *(仅 SWJ 输出)* / `JtagProbe` | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ (配置 UART) | ✓ (UART reset) | `FtdiConfig` (`uart`, `uart_reset`) |
| **ST-Link** (`StLinkFactory`) | USB bulk | SWD、JTAG | 原生 `StlinkArmDebug` | ✓ | ✗ | ✗ | ✓ | ✓ | ✗ | ✓ | 固件高层 ARM/内存接口 |
| **J-Link** (`JLinkFactory`) | USB bulk | SWD、JTAG、cJTAG (Long/Short) | `BitbangSwd` / `BitbangJtag` (USB bulk 打包) | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | RV/Xtensa 依赖探针 JTAG 能力 |
| **WCH-Link** (`WchLinkFactory`) | USB bulk | JTAG *(名义)* | 专用 `WchLinkDtmBuilder` | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ (DMI 或 RST 引脚) | 仅 WCH RISC-V 芯片 |
| **SiFli UART** (`SifliUartFactory`) | USB-UART 串口 | SWD *(名义)* | 原生 `SifliUartArmDebug` (UART `0x7E 0x79`) | ✓ | ✗ | ✗ | ✗ (stub) | ✗ | ✗ | 未实现 | 仅 SiFli 芯片，1 Mbps 串口协议 |
| **Glasgow** (`GlasgowFactory`) | USB / TCP / Unix socket | SWD | 原生 `SwdProbe` (`handles_wait`) | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | COBS 帧 FPGA applet；不可自动枚举 |
| **CH347** (`Ch347Factory`) | USB bulk | SWD、JTAG | 原生 `SwdProbe` (`handles_wait`/`ap_pipeline`) / `JtagProbe` | ✓ | ✓ (JTAG) | ✓ (JTAG) | ✗ | ✗ | ✗ | ✓ (`Ch347Config.reset_pin`) | SWD 禁用 overrun 检测 |
| **XVC** (`XvcFactory`) | TCP (`0000:0000:addr`) | JTAG | `BitbangSwd` *(仅 SWJ 输出)* / `BitbangJtag` | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | 默认 `:2542`；不可自动枚举 |
| **TI ICDI** (`IcdiFactory`) | USB | JTAG | 原生 `IcdiArmDebug` | ✓ | ✗ | ✗ | ✗ (stub) | ✗ | ✗ | ✓ | TI Stellaris / Tiva ICDI |
| **ESP USB-JTAG** *(插件)* | USB | JTAG | `BitbangJtag` + `JtagChainAccess` | ✗ | ✓ | ✓ | ✗ | ✗ | ✓ (PID `0x1001`) | 仅 `assert`/`deassert` 内部复位 | `probe-rs-espressif` 注册 |
| **Linux gpiod** *(插件)* | `/dev/gpiochipN` | SWD | `BitbangSwd` | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | 可选 `srst` | `probe-rs-linux`；不可自动枚举 |
| **Linux spidev** *(插件)* | `/dev/spidevX.Y` | SWD | 原生 `SwdProbe` (SPI 批量) | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | `probe-rs-linux`；仅枚举 `/dev/spidev_swd*` |

#### C.2 目标规模、架构分布与厂商扩展统计

- **目标家族文件**：共 **278** 个（`probe-rs/targets/*.yaml` **265** 个 + `probe-rs-espressif/targets/*.yaml` **13** 个），另附加 **6** 个内置通用家族（`Generic ARMv6-M`、`Generic ARMv7-M`、`Generic ARMv7E-M`、`Generic ARMv8-M`、`Generic RISC-V`、`Generic RISC-V 64-bit`）。
- **芯片变体总数**：全部 278 个 YAML 中共 **4,874** 个 `Chip` 变体。
- **按 `CoreType` 统计的核实例分布（3 大架构、10 种 `CoreType`）**：

| 架构 (`Architecture`) | `CoreType` | 目标库中的核实例数 | 备注 |
| --- | --- | --- | --- |
| ARM | `armv7em` | 2,089 | Cortex-M4 / M7 |
| ARM | `armv6m` | 1,080 | Cortex-M0 / M0+ / M1 |
| ARM | `armv8m` | 1,031 | Cortex-M23 / M33 / M35P / M55 / M85 |
| ARM | `armv7m` | 806 | Cortex-M3 |
| ARM | `armv8a` | 8 | AArch64 Cortex-A |
| ARM | `armv7a` | 3 | AArch32 Cortex-A |
| ARM | `armv7r` | 2 | Cortex-R |
| RISC-V | `riscv` | 148 | RV32 / RV32E（含 ESP RISC-V、RP235x_riscv 等） |
| RISC-V | `riscv64` | 2 | RV64 |
| Xtensa | `xtensa` | 5 | ESP32 / ESP32-S2 / ESP32-S3 等 |

- **已注册厂商（22 个内置 + 1 个插件）**：`amd`、`asrmicro`、`gigadevice`、`holtek`、`infineon`、`maxim`、`microchip`、`nordicsemi`、`nsing`、`nuclei`、`nxp`、`raspberrypi`、`renesas`、`sifive`、`sifli`、`silabs`、`st`、`ti`、`tridentiot`、`vorago`、`wch`、`whxy`，加插件 `Espressif`（12 个调试序列：3 Xtensa + 9 RISC-V）。
- **声明式芯片自动识别方法（`ChipDetectionMethod`，12 种）**：`AtsamDsu`、`Espressif`、`NordicConfigId`、`NordicFicrInfo`、`InfineonXmcScu`、`InfineonPsocSiid`、`RenesasPnr`、`WchLink`、`NxpMcxa`、`Cw32Signature`、`TiIcepick`、`TiCfgAp`。
- **特化烧录/校验/擦除厂商实现**：`DebugFlashSequence`（2：`Gd32H7xx`、`CC23xxCC27xx`）；`FlashCompare`（2：`McxMisrCompare`、`SaciCompare`）；`DebugEraseSequence`（5：`PsocC3`、`AtSAM`、`NrfDebugEraseSequence`、`MKL82`、`MscErase`）。

---

### 附录 D：RTT 参数与配置速查

#### D.1 核心协议常量与控制块布局

| 项 | 精确值 / 布局 | 源码位置 |
| --- | --- | --- |
| Magic (`Rtt::RTT_ID`) | `*b"SEGGER RTT\0\0\0\0\0\0"`（16 字节） | `probe-rs/src/rtt.rs:302` |
| 控制块头 (`RttControlBlockHeaderInner`) | `id: [u8; 16]` + `max_up_channels: u32` + `max_down_channels: u32`（24 字节） | `probe-rs/src/rtt.rs:161-165` |
| 通道数上限校验 | `max_up_channels <= 255`、`max_down_channels <= 255` | `probe-rs/src/rtt.rs:340` |
| 通道描述符 (`RttChannelBufferInner<T>`) | `name_ptr: T`、`buffer_ptr: T`、`size: u32`、`write: u32`、`read: u32`、`flags: u32`（32 位核 24B；64 位核 32B） | `probe-rs/src/rtt/channel.rs:25-32` |
| 可用环形缓冲容量 | `size_of_buffer - 1` | `probe-rs/src/rtt/channel.rs:18-20` |
| 通道名最大读取长度 | 128 字节（NUL 结尾；无 NUL 则返回 `None`） | `probe-rs/src/rtt/channel.rs:600-631` |
| `ChannelMode` (`flags & 0x3`) | `0 = NoBlockSkip`、`1 = NoBlockTrim`、`2 = BlockIfFull` | `probe-rs/src/rtt/channel.rs:641-656` |
| `try_attach_to_rtt` 重试间隔 | `50ms` | `probe-rs/src/rtt.rs:669` |
| `clear_control_block` 清零字节 | `Exact`：24B（32 位）/ 32B（64 位）；`Ranges`/`Ram`：仅 16B magic | `probe-rs/src/rtt.rs:513-524` |

#### D.2 CLI (`probe-rs run` / `attach`)、DAP 与 `cargo-embed` 配置对照

| 场景 | 关键参数 / 配置键 | 默认值与行为说明 |
| --- | --- | --- |
| **CLI `run`/`attach`** | `--scan-region <REGION>` | 默认查 ELF `_SEGGER_RTT` 符号；无符号时为空 `Ranges([])`（不扫描）；可选 `ram`、`<addr>`、`<start>..<end>` |
| **CLI `run`/`attach`** | `--rtt-channel-mode <MODE>` | 默认 `block-if-full`；可选 `no-block-skip` / `no-block-trim` / `block-if-full`（`defmt` 通道未显式指定时强制 `BlockIfFull`） |
| **CLI `run`/`attach`** | `--rtt-up-channels` / `--rtt-down-channel` / `--list-rtt` | 过滤显示 up 通道 / 默认交互 down 通道 `0` / 列出通道（5s 超时）后退出 |
| **CLI `run`/`attach`** | `--log-format` / `--zephyr-log-dictionary` / `--target-output-file` / `--no-timestamps` / `--no-location` | defmt 格式（默认 `oneline`）、外部 Zephyr 字典、通道重定向 `[channel=]file`（支持 `rtt:`/`semihosting:`/`serial`） |
| **DAP `coreConfigs[]`** | `rttEnabled`、`rttChannelFormats`、`default_config` *(注意 snake_case)* | `rttEnabled` 默认 `false`；无 `rttScanRegion`（仅用 ELF `_SEGGER_RTT`）；`RttChannelConfig` 含 `channelNumber`/`dataFormat` (`String`\|`BinaryLE`\|`Defmt`)/`mode`/`showTimestamps`(`true`)/`showLocation`(`false`)/`logFormat` |
| **`cargo-embed`** | `.embed` / `Embed` / `.embed.local` / `Embed.local` (`[default.rtt]`) | `enabled = false`、`timeout = 3000` (ms)、`log_enabled = false`、`log_path = "./logs"`、`up_mode`、`up_channels[]`（含 `socket`）、`down_channels[]`、`tabs[]`；轮询 50ms、down flush 重试 100ms |
| **服务端内部常量** | `MISSING_CONTROL_BLOCK_WARNING_DELAY` / `RttPoller` / `write_rtt_down` / DAP 轮询 | 缺失控制块提示延迟 `5s`；`RttPoller` 空闲轮询 `100ms`；`write_rtt_down` 重试上限 `5s`（步长 `1ms`）；DAP 轮询 `50ms`（运行）/ `100ms`（全核停止） |

---

### 附录 E：关键源码索引（按主题）

*(所有路径相对于上游仓库根目录，行号基于附录 F 所列 commit `6e960bd9a`)*

- **Workspace、构建与插件注册**
  - 根配置与构建脚本：`Cargo.toml:1-44`、`probe-rs/Cargo.toml:23-41`、`probe-rs/build.rs:1-44`、`probe-rs-target/src/lib.rs:48-85`
  - 核心库与插件入口：`probe-rs/src/lib.rs:72-112`、`probe-rs/src/plugin.rs:14-43`、`probe-rs-tools/src/bin/probe-rs/main.rs:349-353`
- **探针、线协议与批处理（第 3 章）**
  - `Probe` / `ProbeFactory` / `DebugProbe` / `DRIVERS` / `ResetLine` / `ProbeTransport`：`probe-rs/src/probe.rs:70-169, 342-375, 396-772, 1007-1121`
  - SWD 两层栈：`probe-rs/src/probe/swd/mod.rs:28-233, 323-393`、`probe-rs/src/probe/swd/port.rs:25-191, 253-300`
  - JTAG 与扫描链：`probe-rs/src/probe/jtag/mod.rs:40-93, 262-395`、`probe-rs/src/probe/jtag/chain.rs:27-46`
  - 批处理与 `HandleBlock`：`probe-rs/src/probe/queue.rs:21-46, 126-398, 559-573`
  - 选择器、枚举与目标串口：`probe-rs/src/probe/selector.rs:49-129`、`probe-rs/src/probe/list.rs:11-236`、`probe-rs/src/probe/target_serial.rs:25-294`
  - cJTAG：`probe-rs/src/probe/jlink/cjtag.rs:1-100`、`probe-rs/src/probe/xds110/cjtag.rs:1-89`
- **架构支持与调试序列（第 4 章）**
  - ARM DP/AP/Transport/Memory/ROM：`probe-rs/src/architecture/arm/traits.rs:121-400`、`dp/mod.rs:15-160, 617-628`、`ap/mod.rs:24-120`、`ap/registers.rs:46-48`、`ap/v2/root_memory_interface.rs:16`、`communication_interface.rs:59-455`、`memory/adi_memory_interface.rs:25-65, 833-837`、`memory/romtable.rs:9, 845`、`sequences.rs:457-1282`
  - RISC-V DTM/DM/序列：`probe-rs/src/architecture/riscv/dtm/mod.rs:14`、`communication_interface.rs:192-403`、`sequences.rs:18-76`
  - Xtensa XDM/缓存/编码/序列：`probe-rs/src/architecture/xtensa/xdm.rs:196`、`mod.rs:61, 189-291`、`register_cache.rs:13-120`、`arch/instruction/mod.rs:7-106`、`sequences.rs:14`
- **目标描述、注册表与 `target-gen`（第 5 章）**
  - Schema 与校验：`probe-rs-target/src/chip_family.rs:17-547`、`chip.rs:86-210`、`flash_algorithm.rs:10-165`、`memory.rs:8-150`、`chip_detection.rs:12-48`
  - Registry、Target 与 Vendor：`probe-rs/src/config/registry.rs:31-215, 433-458`、`target.rs:23-251`、`vendor/mod.rs:53-167, 381`
  - `target-gen`：`target-gen/src/main.rs:22`、`fetch.rs:7`、`generate.rs:72-320`、`parser.rs:75`、`commands/elf.rs:22-250`
- **烧录子系统（第 6 章）**
  - 流水线与布局：`probe-rs/src/flashing/loader.rs:26, 627-703, 1087-1680`、`builder.rs:103-300`、`download.rs:33-200`、`progress.rs:155-200`
  - FLM 与执行器：`probe-rs/src/flashing/flash_algorithm.rs:17-425`、`flasher.rs:163-260, 848-1005`、`host_sequence.rs:49`、`host_flasher.rs:24-80`
  - 校验链与编码：`probe-rs/src/flashing/compare/mod.rs:266-295`、`compare/blank_check.rs:25-50`、`compare/signature.rs:100`、`encoder.rs:44`、`vector_table.rs:14-39`
- **会话、内核、内存与 CoreDump（第 7 章）**
  - 会话与权限：`probe-rs/src/session.rs:58-740, 921-943, 1032-1255`、`probe-rs/src/probe.rs:440-550`
  - 内核、状态、寄存器与内存：`probe-rs/src/core.rs:32-465, 694`、`core/core_state.rs:20-374`、`core/core_status.rs:5-85`、`core/registers.rs:13-495`、`memory/mod.rs:30-381, 523-560`、`memory_port.rs:16-50`、`core/dump.rs:141-250`
- **RTT、半主机与 `embedded-test`（第 8 章）**
  - 核心 RTT & 半主机：`probe-rs/src/rtt.rs:84-680`、`rtt/channel.rs:11-656`、`semihosting.rs:11-760`
  - 工具链监控、安全映射与测试：`probe-rs-tools/src/bin/probe-rs/util/rtt/client.rs:13-290`、`rpc/functions/rtt_client.rs:15-185`、`rpc/functions/monitor.rs:187-360`、`rpc/functions/test.rs:40-330`、`rpc/utils/semihosting.rs:30-480`、`rpc/utils/semihosting_mappings.rs:14-265`
- **DAP、GDB 与 `probe-rs-debug`（第 9 章）**
  - DAP 与服务端状态：`probe-rs-tools/src/bin/probe-rs/cmd/dap_server/server/{configuration.rs,debugger.rs,core_data.rs,session_data.rs,debug_rtt.rs}`、`debug_adapter/{protocol.rs,dap/adapter.rs,dap/request_helpers.rs}`、`rpc/{debug_state.rs,svd.rs,functions/debug_vars.rs}`
  - GDB stub：`probe-rs-tools/src/bin/probe-rs/cmd/gdb_server/{mod.rs,stub.rs,target/mod.rs,target/breakpoints.rs,target/flash.rs,target/desc/data.rs}`
  - DWARF 调试库：`probe-rs-debug/src/{debug_info.rs,debug_info/unwind.rs,exception_handling.rs,variable.rs,variable_cache.rs,debug_step.rs,language/rust/mod.rs,language/rust/simplify_types.rs}`
- **追踪、性能分析与 CLI（第 10–11 章）**
  - ITM / SWO / TMC / Profile / Benchmark / Trace：`probe-rs/src/session.rs:1040-1103`、`architecture/arm/swo/mod.rs:11-203`、`architecture/arm/component/{mod.rs,dwt.rs,itm.rs,swo.rs,tpiu.rs,tmc.rs}`、`probe-rs-tools/src/bin/probe-rs/cmd/{itm.rs,profile.rs,profile/flat.rs,profile/callstack.rs,profile/callstack/frame_pointer.rs,benchmark.rs,trace.rs}`
  - CLI、配置、日志与报告：`probe-rs-tools/src/bin/probe-rs/{main.rs,report.rs,util/logging.rs,util/probe_config.rs,util/common_options.rs,util/cli/mod.rs}`、`probe-rs-tools/src/bin/{cargo-flash.rs,cargo-embed.rs}`
- **RPC 与远程调试（第 12 章）**
  - 协议与客户端：`probe-rs-rpc/src/{endpoints.rs,transport/mod.rs,transport/websocket.rs,transport/unix.rs}`、`probe-rs-rpc-client/src/{lib.rs,schema.rs,ssh.rs,upload_cache.rs}`
  - 服务端、Broker 与电源控制：`probe-rs-tools/src/bin/probe-rs/{cmd/serve.rs,rpc/mod.rs,rpc/functions.rs,rpc/probe_broker.rs,rpc/functions/probe.rs,util/pwr.rs}`
- **插件、测试、CI 与发布（第 13–14 章）**
  - 平台/厂商/工具 crate：`probe-rs-espressif/src/{lib.rs,espusbjtag/mod.rs,image_format.rs,sequences/esp.rs}`、`probe-rs-linux/src/{lib.rs,linuxgpiod/mod.rs,linuxspidevswd/mod.rs}`、`probe-rs-zephyr/src/log/{mod.rs,db.rs}`、`probe-rs-meta/src/lib.rs`、`probe-rs-mi/src/{info.rs,meta.rs}`
  - 测试与发布：`probe-rs/src/probe/fake_probe.rs`、`probe-rs/tests/flash_dry_run.rs`、`.config/nextest.toml`、`smoke-tester/src/{main.rs,dut_definition.rs,tests.rs,bench.rs}`、`smoke-tester/bench_report.py`、`xtask/src/main.rs`、`justfile`、`deny.toml`、`dist-workspace.toml`、`.github/workflows/{ci.yml,smoketest.yml,start-release.yml,release_crates.yml,v-release.yml}`

---

### 附录 F：参考链接与版本基线

#### F.1 本文源码核验基线

| 项 | 值 |
| --- | --- |
| 上游 Git Commit | `6e960bd9aaeae12330427b34e72a43c589670dc8`（`v0.32.0-435-g6e960bd9a`，`"Feed nRF91 WDT while running flash algos (#4755)"`） |
| Workspace 版本 | `0.32.0`（独立版本：`probe-rs-mi` `0.2.0`、`probe-rs-rpc` `0.1.0`、`probe-rs-rpc-client` `0.1.0`、独立 crate `probe-rs-meta` `0.1.0`） |
| Rust 工具链 | Edition `2024`；MSRV `1.95`（`Cargo.toml`）；CI/开发固定工具链 `1.99.1`（`rust-toolchain.toml`，含 `thumbv7m-none-eabi`） |
| 许可证 | `MIT OR Apache-2.0` |
| 目标与驱动基数 | 265 + 13 = 278 目标家族 YAML（4,874 变体）+ 6 通用家族；12 内置探针 + 3 插件探针；365 个未组装 changelog 片段 |

#### F.2 官方与规范参考链接

- probe-rs 仓库：<https://github.com/probe-rs/probe-rs>
- 官网与文档：<https://probe.rs>（安装指南：<https://probe.rs/docs/getting-started/installation>、调试器文档：<https://probe.rs/docs/tools/debugger>）
- Rust API 文档：<https://docs.rs/probe-rs/>
- Homebrew Tap：<https://github.com/probe-rs/homebrew-probe-rs>
- Matrix 社区：<https://matrix.to/#/#probe-rs:matrix.org>
- Microsoft Debug Adapter Protocol (DAP) 规范：<https://microsoft.github.io/debug-adapter-protocol/>
- ARM Debug Interface Architecture Specification (ADIv5.2, IHI0031F)：<https://developer.arm.com/documentation/ihi0031/f/>
- 本知识库相关笔记：[嵌入式IDE可观测性](embedded-ide-observability.md)、[JTAG调试基础](jtag-debugging-basics.md)、[Arm外部调试](arm/arm-external-debugging.md)、[Armv7-M Trace解析](arm/armv7-m-trace.md)、[RISC-V外部调试](risc-v/risc-v-external-debugging.md)、[DWARF 5 调试信息与实践](dwarf-debug-info-and-practice.md)、[LLDB解析](lldb.md)、[Codelldb解析](codelldb.md)
