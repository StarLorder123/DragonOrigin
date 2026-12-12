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

- 2.1 分层架构：工具层 → 协议/调试层 → 核心库 → 硬件
- 2.2 五个核心抽象：Probe、Session、Core、MemoryInterface、Target/Registry
- 2.3 三条主数据流：attach、flash、run/debug
- 2.4 crate 地图与依赖关系
- 2.5 Feature flags 与可裁剪性
- 2.6 插件机制：vendor、probe、image format、target
- 2.7 本章小结

## 第二部分 核心机制

### 第 3 章 探针与传输层

- 3.1 内置探针驱动清单与能力矩阵
- 3.2 SWD、JTAG、cJTAG 的抽象
- 3.3 批量事务、队列与性能设计
- 3.4 探针选择、USB 拓扑与 target serial
- 3.5 插件探针：ESP USB-JTAG、Linux gpiod/spidev
- 3.6 本章小结

### 第 4 章 架构支持与调试序列

- 4.1 ARM：ADIv5/v6 DP/AP、CoreSight、Cortex-M/A/R
- 4.2 RISC-V：DTM（JTAG、Memory-AP、WCH-Link）、CSR
- 4.3 Xtensa：XDM、寄存器、指令解码
- 4.4 调试序列的作用与厂商差异
- 4.5 多架构统一的边界与代价
- 4.6 本章小结

### 第 5 章 目标描述与注册表

- 5.1 YAML schema：ChipFamily、Chip、Core、内存、Flash、扫描链
- 5.2 构建期 bincode 内嵌
- 5.3 Registry 与运行时加载
- 5.4 芯片自动识别：IDCODE 与 magic
- 5.5 target-gen 与 CMSIS-Pack 生成链路
- 5.6 目标覆盖、维护成本与常见问题
- 5.7 本章小结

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
