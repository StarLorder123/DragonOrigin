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
    DBG --> PR
    PR --> TGT
    TGT --> YAML
    PR --> ESP
    PR --> LINUX
    PR --> ZEPHYR
    RPC --> PR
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

需要强调的是，**RPC 并不是一个可选的附加功能，而是前端的主要边界**。`probe-rs` CLI 在本地也会启动一个进程内 RPC server，然后把自己当成 RPC 客户端；DAP server 和 GDB server 同样通过 RPC 访问目标。这样本地和远程走的是同一套命令实现，而不是两套逻辑。例外是 `trace`、`itm`、`benchmark`、`profile`、`complete` 等少数命令，它们仍直接使用本地的 `Registry`/`Lister`，因此不支持远程模式。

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
- **批量操作**：除了单字读写，还提供 `read`/`write` 以及批量 `Operation`，让探针可以把多次访问合并成一次传输。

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
| `Specified(Target)` | 直接使用调用方提供的 `Target` |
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
   - **ARM DAP 路径**：初始化 DP/AP，执行调试序列的解锁/复位，建立 `ArmDebugInterface`；如果是 RP235x 这类“ARM DAP + RISC-V 核通过 mem-AP 访问”的目标，会构造 `ArmWithRiscv` 混合接口。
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
| **GDB** | GDB remote 协议 → gdbstub → `SessionInterface` → `RpcClient` → RPC server → `Session` |

关键设计：

- **本地也走 RPC**：`run_app` 在本地创建一个进程内 RPC server，用内存通道连接 `RpcClient`；远程则连接 `probe-rs serve`。这样 CLI/DAP/GDB 的命令实现不需要区分本地/远程。
- **DAP 前端很薄**：`probe-rs-debug` 的 DWARF 解析、栈展开、变量求值在 RPC server 侧执行，DAP 只负责协议编解码和展示。这样远程调试不需要把 ELF/DWARF 送到客户端。
- **RTT/半主机也是 RPC 事件**：RTT 数据通过 `RttEvent` topic 推送，半主机通过 `SemihostingEvent` 推送；DAP 再把它们转成自定义事件（RTT 窗口、控制台输出）。
- **例外**：`trace`、`itm`、`benchmark`、`profile`、`complete` 不走 RPC，而是直接在本地使用 `Registry`/`Lister`。这些命令要么依赖本地时序，要么不适合远程语义。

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
    TG --> CORE
    TG --> ESP
    TG --> TGT
```

对应的职责与依赖：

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
| `smoke-tester` | → 核心、espressif | 硬件在环测试 |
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

下表按代码中实际实现的 trait/方法整理；备注中注明“经 ARM 接口”的，表示 SWO 通过 ARM 调试接口实现，而不是探针级 `SwoAccess`。

| 驱动 | 传输 | 协议 | ARM | RISC-V | Xtensa | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| **CMSIS-DAP** | USB HID（v1）/ USB bulk（v2）/ TCP | SWD、JTAG | ✓ | ✓ | ✓ | SWO、SWJ pins、扫描链；v1 需 `cmsisdap_v1` feature |
| **ST-Link** | USB | SWD、JTAG | ✓ | — | — | SWO、目标电压 |
| **J-Link** | USB | SWD、JTAG、cJTAG | ✓ | ✓ | ✓ | SWO、目标电压；cJTAG（Long/Short）取决于型号/固件 |
| **Black Magic** | USB | SWD、JTAG | ✓ | ✓ | ✓ | SWO（经 ARM 接口）、目标电压 |
| **FTDI** | USB | JTAG | ✓ | ✓ | ✓ | UART 目标串口、bitbang、MPSSE |
| **CH347** | USB | SWD、JTAG | ✓ | ✓（仅 JTAG） | ✓（仅 JTAG） | AP pipeline、批量传输 |
| **Glasgow** | USB | SWD | ✓ | — | — | FPGA/bitbang，SWD only |
| **WCH-Link** | USB | JTAG | — | ✓ | — | RISC-V 专用 |
| **XDS110** | USB | SWD、JTAG、cJTAG | ✓ | ✓ | ✓ | cJTAG（OScan1，Long；Short 拒绝） |
| **XVC** | TCP | JTAG | ✓ | ✓ | ✓ | 无复位线、不可枚举 |
| **TI ICDI** | USB | JTAG | ✓ | — | — | SWO（经 ARM 接口） |
| **SiFli UART** | 串口 | SWD（SiFli 专用帧） | ✓ | — | — | 仅 SiFli 芯片 |
| **ESP USB-JTAG**（插件） | USB | JTAG | — | ✓ | ✓ | 目标串口、无复位线 |
| **Linux gpiod**（插件） | GPIO 字符设备 | SWD | ✓ | — | — | bitbang、可选 SRST |
| **Linux spidev**（插件） | SPI | SWD | ✓ | — | — | SWD over SPI、无复位 |

几个容易误解的点：

- **“支持 JTAG”不等于“支持 cJTAG”**。cJTAG 只在 J-Link 和 XDS110 上实现；J-Link 支持 Long/Short（取决于型号/固件），XDS110 只支持 Long。CMSIS-DAP、ST-Link、Black Magic、FTDI、CH347、XVC、WCH-Link、TI ICDI 都会在 `select_protocol(CJtag)` 时返回 `UnsupportedProtocol`。
- **“支持 RISC-V”不一定支持 SWD**。WCH-Link 只走 JTAG；CH347 的 RISC-V/Xtensa 也只在 JTAG 模式下可用。
- **FTDI 只接受 JTAG**（`select_protocol` 明确拒绝其它协议）；虽然它也实现了 `BitbangSwd`，但 SWD 不是当前主路径。
- **SWO 有两种接入方式**：CMSIS-DAP、ST-Link、J-Link 在探针级实现 `SwoAccess`；Black Magic、TI ICDI、SiFli 则在 ARM 调试接口上实现，矩阵备注里已注明“经 ARM 接口”。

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
- **XDS110**：`probe-rs/src/probe/xds110/cjtag.rs` 实现 OScan1 Long 激活；Short 会返回 `UnsupportedProtocol`。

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
- `consume`/`rewind` 支持部分重试：WAIT 之后跳过已成功的操作，或回退重新执行。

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
| CMSIS-DAP v2 | USB bulk、可配置 packet size/count，支持批量传输 |
| CMSIS-DAP v1 | HID 报文较小，通常比 v2 慢 |
| J-Link | 固件原生批量、较高速率、cJTAG 支持 |
| CH347 | `handles_ap_pipeline`、高速 USB 批量 |
| FTDI | MPSSE 硬件 SPI/JTAG 时序 |
| XVC | 受网络 RTT 影响，适合远程/FPGA 场景 |
| Linux gpiod/spidev | 受内核调度和总线速率限制，适合低成本/无探针场景 |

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
| `tcp://DRIVER@ADDRESS` | 按驱动名 + TCP 地址选择 |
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

CMSIS-DAP TCP 使用占位 VID/PID `0000:0001`，地址放在“序列号”部分；XVC 使用 `0000:0000`，默认端口 2542；CMSIS-DAP TCP 默认端口 4441。两者都无法像 USB 设备那样自动枚举，必须显式选择。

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

- **依赖隔离**：`gpiocdev`、`spidev`、`espflash` 只在对应平台/厂商 crate 里，不污染核心库；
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
| **原始访问** | `DapAccess` | `read_raw_dp_register` / `write_raw_dp_register`，负责 bank 切换和 AP 选择 |
| **类型化访问** | `DpAccess` + `DpRegister` | 把寄存器定义成带 `VERSION`/`ADDRESS`/`NAME` 的类型，读写自动校验 |
| **寄存器类型** | `DPIDR`、`DPIDR1`、`CTRL/STAT`、`SELECT`、`ABORT`、`TARGETID`、`DLPIDR`、`TARGETSEL` | 提供位字段的强类型访问 |

DP 地址有 `Default`（单 DP）和 `Multidrop(u32)`（SWDv2/ADIv6 的 `TARGETSEL`）两种。`DebugPortVersion` 区分：

| 版本 | 对应 | 说明 |
| --- | --- | --- |
| `DPv0` | 极少见 | 无 DPIDR |
| `DPv1` | 大多数 Cortex-M | 经典 ADIv5 |
| `DPv2` | 极罕见（RP2040） | ADIv5 变体 |
| `DPv3` | ADIv6 设备 | 引入 DPIDR1、TARGETSEL、banked DP 寄存器 |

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
- `TAR`：目标地址（v2 另有 `TAR2`）；
- `DRW`：数据读写窗口；
- v2 还有 `BASE`/`BASE2`、`CFG`、`IDR`、`MBT`、`BD0–BD3`。

`MemoryAp` 按 AMBA 总线细分为多个变体（`AmbaAhb3`、`AmbaAhb5`、`AmbaAhb5Hprot`、`AmbaApb2Apb3`、`AmbaApb4Apb5`、`AmbaAxi3Axi4`、`AmbaAxi5`），因为不同总线的 CSW 数据宽度位（`DataSizeSetup`）和错误行为不同。块读写由 `read_ap_register_repeated` / `write_ap_register_repeated` 完成，底层落到 SWD 的 AP block 流水线或 JTAG 的 block 传输。

##### 4.1.3 `ArmDebugInterface` 与 `ArmCommunicationInterface`

`ArmDebugInterface` 是 ARM 探针侧的抽象：

```rust
pub trait ArmDebugInterface: DapAccess + SwdSequence + SwoAccess + Send {
    fn access_ports(&mut self, dp) -> Result<BTreeSet<FullyQualifiedApAddress>, ArmError>;
    fn memory_interface(&mut self, ap) -> Result<Box<dyn ArmMemoryInterface>, ArmError>;
    fn select_debug_port(&mut self, dp) -> Result<(), ArmError>;
    // ...
}
```

`ArmCommunicationInterface` 是通用实现：SWD 走 `SwdPort`，JTAG 走 `jtag/dap` 的寄存器读写函数。很多探针不直接实现 `ArmDebugInterface`，而是实现 `SwdProbe` 或 `JtagChainAccess`，由 `Probe::try_into_arm_debug_interface` 用 `ArmCommunicationInterface` 包一层。这让“新探针只要支持 SWD/JTAG 批量，就能先跑通 ARM”。

`ArmMemoryInterface` 是内存侧抽象，`ADIMemoryInterface` 是它的标准实现，负责 CSW/TAR/DRW 的维护、地址对齐和块访问。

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

`Core::create_state` 把 `CoreType` 转成 `SpecificCoreState`（`CortexMState` 或 `CortexARState`），`CombinedCoreState::attach_arm` 再按它构造具体的 `CoreInterface` 实现。上层只看到 `Core`，不知道下面是 M0 还是 A76。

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

三种 DTM 实现覆盖三种物理形态：

| DTM | 传输 | 典型场景 |
| --- | --- | --- |
| `JtagDtm` | JTAG 扫描链 | 大多数 RISC-V 芯片 |
| `TunneledJtagDtm` | 厂商 JTAG tunnel（`RiscvJtagTunnel`） | 某些把 DMI 包在私有 IR 里的芯片 |
| `MemApDtm` | CoreSight Memory-AP | RP2350 这类“ARM DAP 后面挂 RISC-V” |
| `WlinkDtm` | WCH-Link 私有协议 | WCH 芯片 |

`RiscvInterfaceBuilder` 负责把 DTM 组装成 `RiscvCommunicationInterface`。这个“builder + state”设计让 RISC-V 接口状态（DMI 队列、结果缓存）能在多次 attach 之间复用。

##### 4.2.2 Debug Module

`RiscvCommunicationInterface` 直接操作 Debug Module 的寄存器（`dmcontrol`、`dmstatus`、`abstractcs`、`data`、`progbuf`）。它支持：

- **抽象命令**：通过 progbuf 执行寄存器读写和内存访问；错误用 `AbstractCommandErrorKind` 区分（Busy、NotSupported、Exception、HaltResume、Bus、Other）。
- **System Bus Access（SBA）**：直接经系统总线读写内存，绕过 progbuf；目标描述可以按区域覆盖内存访问方式。
- **triggers**：硬件断点用 mcontrol/mcontrol6（`tdata1`/`tdata2`）；RV32 和 RV64 的 trigger type 位位置不同，`XlenMode` 负责打包/解包。
- **hart 与 XLEN**：`select_hart` 选择 hart；`Xlen32`/`Xlen64` 标记类型统一了 XLEN 相关差异（寄存器宽度、寄存器文件、断点地址校验）。
- **CSR 与寄存器文件**：`registers.rs`/`registers64.rs` 定义 GPR、CSR，RV32E 和带 FPU 的寄存器文件分别处理。

RISC-V 调试规范有 0.13 和 1.0 两个版本，接口代码同时兼容，`RiscvError` 里保留了对不支持 DTM/DM 版本、CSR 地址、progbuf 大小等的错误区分。

#### 4.3 Xtensa：XDM、寄存器、指令解码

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

##### 4.3.2 寄存器与窗口

`XtensaCommunicationInterface` 处理两个 Xtensa 特有的复杂性：

- **Debug Level**：调试异常可以配置在 L2–L7，PC/PS 分别存在 `EpcN`/`EpsN`，需要按 level 选择正确的寄存器；
- **窗口寄存器文件**：Xtensa 是 windowed ABI，物理寄存器比逻辑寄存器多，`register_cache.rs` 维护缓存，把当前窗口映射出来。

`XtensaCoreState` 还记录 `pc_written`（是否刚写过 PC，避免 resume 时重复加 1）和 `current_instruction`。

##### 4.3.3 指令解码

`xtensa/arch/instruction` 解码 16/24 位指令。调试器需要它来：

- **单步**：识别 `waiti`（不会真正单步执行，而是等中断），需要特殊处理；
- **半主机**：识别 `break` 形式的 semihosting 调用；
- **PC 前进**：区分指令宽度以计算下一条指令地址。

所以 Xtensa 是三种架构里唯一需要“指令级解码”才能正确单步和识别半主机的。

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
| `debug_port_setup` | `DebugPortSetup` | 建立 DP 连接，SWD/JTAG 切换、dormant/alert |
| `debug_device_unlock` | `DebugDeviceUnlock` | 解锁芯片（受 `Permissions` 控制，可能触发擦除） |
| `debug_core_start` | `DebugCoreStart` | 使能内核调试 |
| `reset_hardware_assert` / `deassert` | `ResetHardwareAssert` / `ResetHardwareDeassert` | 复位线控制（connect-under-reset） |
| `reset_catch_set` / `clear` | `ResetCatchSet` / `ResetCatchClear` | 复位后停在第一条指令 |
| `recover_support_start` | `RecoverSupportStart` | 低功耗丢连接后的恢复 |
| `debug_core_stop` | `DebugCoreStop` | 断开调试 |
| `detect_memory_map` | — | 运行时探测/修正内存映射 |
| `on_attach` | — | 内核 attach 前回调 |
| `prepare_loading_to_ram` | — | RAM 启动镜像写入前准备 |
| `debug_erase_sequence` / `debug_flash_sequence` / `flash_compare` | — | host-side 擦除/烧录/校验 |

默认实现是 `DefaultArmSequence`；厂商在 `vendor/*/sequences` 里覆盖需要的钩子，例如 ST 的 STM32H7/N6、NXP 的 MCX、TI 的 ICEPick、Infineon 的 PSoC、Nordic 的 nRF52/53/54、Raspberry Pi 的 RP2040/RP235x 等。

##### 4.4.2 RISC-V / Xtensa 的序列钩子

两者接口更薄，主要围绕连接、复位、半主机、烧录：

| 概念 | RISC-V | Xtensa |
| --- | --- | --- |
| 连接后 | `on_connect` | `on_connect` |
| 停止时 | `on_halt` | `on_halt` |
| 复位后停住 | `reset_catch_set` / `reset_catch_clear`（`resethaltreq`） | `reset_system_and_halt` |
| 内存映射 | `detect_memory_map` | `detect_memory_map` |
| RAM 运行准备 | `prepare_loading_to_ram` / `prepare_running_on_ram` | 同名 |
| host-side flash | `debug_flash_sequence` | `debug_flash_sequence` |
| flash compare | `flash_compare` | `flash_compare` |
| 半主机 | `on_unknown_semihosting_command` | `on_unknown_semihosting_command` |

##### 4.4.3 序列与目标数据的关系

序列不是硬编码在架构层，而是从目标描述里选出来的。`probe-rs-target` 的 `ChipFamily`/`Chip` 里记录每个芯片用哪个 vendor 序列；`target-gen` 从 CMSIS-Pack 的 debug description 生成 YAML 时带上这些信息。这样：

- 核心库不需要知道“STM32H7 的复位流程”或“PSoC6 的解锁流程”；
- 新芯片支持往往是“选一个已有序列 + 写目标 YAML”，而不是改架构代码；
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

还有一个硬约束：`Target::architecture()` 断言目标里所有核必须同架构（`ArmWithRiscv` 是特例，因为 RP2350 这种芯片把 RISC-V 核挂在 ARM DAP 的 mem-AP 后面）。这也是为什么多架构混合核的处理相对有限。

#### 4.6 本章小结

- ARM 的调试链是 DP → AP → Memory-AP → ROM table → 组件/内核，`DapAccess`/`DpAccess`/`ApAccess` 三层类型化访问覆盖 ADIv5/ADIv6 差异。
- RISC-V 把物理传输收敛到 `DtmAccess`，Debug Module 提供抽象命令、SBA、triggers、hart/XLEN 管理。
- Xtensa 通过 Nexus XDM 访问，额外的寄存器缓存和指令解码是它区别于另外两家的复杂点。
- 三种 `*DebugSequence` trait 是厂商扩展点，把 CMSIS-Pack debug description 和 vendor 私有逻辑下沉到目标描述，而不是核心库。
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
- `debug_base`/`cti_base` 缺失的 Cortex-A/R；
- core 与 `core_access_options` 类型不匹配；
- 内存端口名与 core/其他端口重名；
- 空内存映射（非 Generic）；
- 越界/不落在 RAM 内的 RTT 扫描区域。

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

`process_targets` 的流程：

1. 递归遍历目录（排序，保证可复现）；
2. 逐个 `yaml_serde::from_str::<ChipFamily>`；
3. bincode 序列化整个 `Vec<ChipFamily>`；
4. 反序列化校验一次，失败直接 panic（避免发布坏目标库）；
5. 写入 `OUT_DIR/targets.bincode`。

运行时 `registry.rs` 用 `include_bytes!` 嵌入：

```rust
const BUILTIN_TARGETS: &[u8] = include_bytes!(concat!(env!("OUT_DIR"), "/targets.bincode"));
```

首次使用时 `LazyLock<RwLock<Vec<ChipFamily>>>` 解码一次；`Registry::from_builtin_families()` 克隆到自己的 `Vec`，再叠加通用目标。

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
- 前缀匹配（`match_name_prefix`），但小写 `x` 可匹配任意字符；
- 多处匹配时报 `ChipNotUnique` 并列出候选；
- 唯一前缀匹配会给出“建议使用完整名字”的 warning。

`search_chips` 和 `get_targets_by_family_name` 用于 CLI 的补全/搜索。

##### 5.3.2 按芯片信息查找

`get_target_by_chip_info(ChipInfo::Arm { manufacturer, part })`：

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
| `Specified(Target)` | 直接使用调用方构造的 `Target` |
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
| `arm` | Keil `Keil.pidx`（可过滤） | 目标 YAML |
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

`arm` 从 Keil 的 `Keil.pidx` 拉取 pack 列表：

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

`--update` 会读取已有 YAML，保留 `load_address`、`cores`、`description`、`rtt_poll_interval` 等无法从 ELF 推导的字段，再用 `yaml_update` 尽量保留注释。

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

- 6.1 FlashLoader、layout、builder
- 6.2 CMSIS-Pack FLM 算法的执行模型
- 6.3 擦除、编程、校验策略
- 6.4 镜像格式：ELF、BIN、IHEX、UF2
- 6.5 host-side flashing
- 6.6 失败模式、恢复与调试手段
- 6.7 本章小结

### 第 7 章 会话、内核与内存

- 7.1 attach 全流程
- 7.2 halt、run、step、断点、异常捕获
- 7.3 寄存器与内存访问
- 7.4 多核与 memory port
- 7.5 core dump
- 7.6 本章小结

## 第三部分 调试与可观测性

### 第 8 章 RTT 与半主机

- 8.1 RTT 协议：控制块、通道描述符、环形缓冲、32/64 位指针
- 8.2 通道、缓冲区、窗口三个概念的区别
- 8.3 probe-rs 的 RTT 实现：符号发现、RAM 扫描、读写指针、清理
- 8.4 工具链呈现：probe-rs run、cargo-embed TUI、VSCode DAP 窗口、RPC topic
- 8.5 半主机：BKPT/SVC/HLT、RISC-V 序列、SYS_* 命令、文件映射、exit code
- 8.6 与 embedded-test 的集成
- 8.7 常见坑：attach 时序、Cache、BlockIfFull、多任务写同一通道、低功耗
- 8.8 OS 可视化现状：FreeRTOS 无、Zephyr 仅日志、SystemView 无
- 8.9 本章小结

### 第 9 章 调试器能力

- 9.1 DAP 架构与 VSCode 集成
- 9.2 GDB server 与 target description
- 9.3 DWARF、gimli 栈展开、变量与类型渲染
- 9.4 SVD 外设视图
- 9.5 断点、异常、stepping
- 9.6 与 OpenOCD + GDB 的差异
- 9.7 threads 只是核、没有 RTOS 任务视图
- 9.8 本章小结

### 第 10 章 追踪与性能分析

- 10.1 ITM 与 SWO
- 10.2 probe-rs profile：采样与栈回溯
- 10.3 benchmark 与 trace
- 10.4 局限：ETM 指令 trace、RTOS 时间轴
- 10.5 本章小结

## 第四部分 工具与工程化

### 第 11 章 CLI 与工作流

- 11.1 multicall 设计与 cargo-flash、cargo-embed 兼容外壳
- 11.2 命令地图：烧录、调试、观测、远程
- 11.3 cargo run runner 工作流
- 11.4 配置系统、日志、诊断报告
- 11.5 本地与远程一致性
- 11.6 本章小结

### 第 12 章 RPC 与远程调试

- 12.1 postcard-rpc 协议与 schema 校验
- 12.2 transport：WebSocket、Unix socket、SSH、memory
- 12.3 probe-rs serve：鉴权、probe broker、租约
- 12.4 客户端与上传缓存
- 12.5 多用户与 CI 场景
- 12.6 本章小结

### 第 13 章 平台与厂商插件

- 13.1 probe-rs-espressif：ESP USB-JTAG、镜像格式、芯片序列
- 13.2 probe-rs-linux：gpiod、spidev 模拟 SWD
- 13.3 probe-rs-zephyr：字典式日志解码
- 13.4 probe-rs-meta：ELF 元数据注入
- 13.5 probe-rs-mi：机器接口
- 13.6 插件设计模式与接入新厂商的路径
- 13.7 本章小结

### 第 14 章 测试、CI 与发布

- 14.1 单元测试、集成测试与 fake probe
- 14.2 smoke-tester：DUT 配置、HIL、基准
- 14.3 CI 矩阵：三平台 check、nextest、fmt、clippy、target 格式、cargo-deny、typos、MSRV
- 14.4 changelog 片段、xtask、cargo-dist 发布
- 14.5 质量评估
- 14.6 本章小结

## 第五部分 评估

### 第 15 章 与 OpenOCD 的对比

- 15.1 定位与形态：库与守护进程
- 15.2 许可：MIT/Apache 与 GPL-2.0
- 15.3 目标与探针覆盖
- 15.4 调试前端：DAP 与 GDB
- 15.5 RTT、半主机、defmt 的集成度
- 15.6 RTOS 感知、SVF/边界扫描、MIPS/ARC 等 OpenOCD 优势
- 15.7 性能与成熟度
- 15.8 选型建议
- 15.9 本章小结

### 第 16 章 实战价值、风险与选型

- 16.1 RTT 的实战价值与边界
- 16.2 主要风险：BlockIfFull、调试口依赖、RAM 成本、Cache、多任务竞争、量产不可用
- 16.3 适用与不适用场景
- 16.4 采用路径：新项目、迁移、与 OpenOCD 混用
- 16.5 团队落地建议
- 16.6 本章小结

## 附录

- A. crate 清单：包名、版本、职责、依赖关系
- B. CLI 命令速查
- C. 探针与目标支持矩阵
- D. RTT 参数与配置速查
- E. 关键源码索引：按主题列出文件与行号
- F. 参考链接与版本基线
