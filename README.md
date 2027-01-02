# DragonOrigin 知识库

个人技术知识库，以 Markdown 笔记记录编程语言、应用开发、工具链与调试器、计算机基础、人工智能与数据等方向的学习内容。共 **71 篇**笔记，按「领域 → 小类」两级目录组织。笔记正文为中文，目录名、文件名与标题为英文。

## 目录结构

```
DragonOrigin/
├── 01-programming-languages/    # 编程语言：C、Dart、Go、JavaScript/TypeScript、Python、Rust
├── 02-application-development/  # 应用开发：前端框架、构建工具、后端架构、软件工程、软件测试、项目管理
├── 03-toolchain-debuggers/      # 工具链与调试器：VSCode、调试器、编译原理、LLVM
├── 04-computer-systems/         # 计算机基础与系统：操作系统、网络、Linux/运维、安全
├── 05-ai-and-data/              # 人工智能与数据：机器学习、数据库与数据仓库
├── assets/                      # 图片，按笔记名分目录
├── AGENTS.md                    # 面向 AI 助手的维护指南
├── README.md                    # 项目说明与笔记索引（本文件）
└── CHANGELOG.md                 # 变更记录
```

## 内容主题

- **编程语言**：JavaScript / TypeScript、Rust、Go、Python、Dart、C
- **应用开发**：React、Vue、Webpack、gulp、Electron、Markdown 编辑器、Web Shell、高并发/高可用/高性能、RPC 与 Protobuf、SSE、软件设计原则与模式、软件测试与质量工程、项目管理与敏捷开发
- **工具链与调试器**：VSCode 源码解析、调试器（JTAG、Arm 与 RISC-V 外部调试、RISC-V 架构与实验实践、Armv7-M 指令集、Trace 与 ETM 事件映射、嵌入式 IDE 可观测性、DWARF 5 调试信息与实践、程序性能剖析与动态诊断、LLDB、CodeLLDB、TeleDAP、probe-rs）、编译原理、LLVM（含程序链接、装载与运行时 ABI）
- **计算机基础与系统**：操作系统、计算机网络、Linux、Docker、网络安全
- **人工智能与数据**：NLP 与大模型实践、MCP 协议开发、Word2Vec、Transformer、数据仓库与知识发现

## 笔记索引

> 共 71 篇，按 5 个领域、22 个小类组织；各小类内按由浅入深排列。

### 编程语言

_语言基础、运行时与工程实践_

#### JavaScript 与 TypeScript

- [JavaScript V8引擎](01-programming-languages/javascript-typescript/javascript-v8-engine.md) — 引擎结构、JIT、隐藏类与垃圾回收
- [JavaScript Proxy解析](01-programming-languages/javascript-typescript/javascript-proxy.md) — Proxy 语法、陷阱函数与应用场景
- [原型和原型链](01-programming-languages/javascript-typescript/prototype-and-prototype-chain.md) — 原型、构造函数与属性查找
- [Nodejs事件循环机制](01-programming-languages/javascript-typescript/nodejs-event-loop.md) — 六个阶段与宏任务/微任务
- [TypeScript基础知识](01-programming-languages/javascript-typescript/typescript-basics.md) — 类型系统与基础语法
- [InversifyJS](01-programming-languages/javascript-typescript/inversifyjs.md) — IoC/依赖注入与容器使用

#### Rust

- [Rust基础](01-programming-languages/rust/rust-basics.md) — 环境搭建、变量绑定与所有权
- [Rust进阶](01-programming-languages/rust/rust-advanced.md) — 多线程 Web 服务器、线程池与文件检索
- [RustExample](01-programming-languages/rust/rust-examples.md) — 语言特性综合示例
- [Rust仿射类型与资源泄漏](01-programming-languages/rust/rust-affine-types-and-resource-leaks.md) — 子结构类型系统中的仿射类型与线性类型权衡、`Drop` 泄漏边界、零成本 Typestate 与 `unsafe` DMA 安全实践

#### Go

- [Go基础知识](01-programming-languages/go/go-basics.md) — 环境搭建、基础语法、结构体、接口与错误处理
- [Go进阶知识](01-programming-languages/go/go-advanced.md) — GORM、Gin、Redis/MongoDB 与单元测试
- [Go实践案例](01-programming-languages/go/go-practice.md) — Gin + GORM 分层 Todo 应用实践
- [Go进阶实现框架](01-programming-languages/go/go-framework-implementation.md) — 手写 Web、缓存、ORM 与 RPC 框架

#### Python 与数据分析

- [Python基础](01-programming-languages/python-data-analysis/python-basics.md) — 数据类型、函数、面向对象、文件与异常
- [Python爬虫](01-programming-languages/python-data-analysis/python-web-scraping.md) — BeautifulSoup、Selenium、反爬与实战
- [OpenCV学习](01-programming-languages/python-data-analysis/opencv.md) — 图像处理、轮廓、直方图与视频

#### Dart

- [Dart编程语言](01-programming-languages/dart/dart-programming-language.md) — 环境搭建、类型推断、空安全与异步编程

#### C 语言

- [C语言经典用例](01-programming-languages/c/c-classic-examples.md) — 18 个入门经典程序

### 应用开发

_前端、后端、高并发架构、软件工程与项目管理_

#### 前端框架

- [React基础](02-application-development/frontend-frameworks/react-basics.md) — 虚拟 DOM、Diff 算法、JSX 与生命周期
- [VUE基础](02-application-development/frontend-frameworks/vue-basics.md) — 指令、生命周期、计算属性与表单绑定

#### 构建工具

- [Webpack基础](02-application-development/build-tools/webpack-basics.md) — 配置、插件、loader 与开发服务器
- [gulp构建工具](02-application-development/build-tools/gulp.md) — Vinyl、任务、globs 与 VSCode 打包

#### 后端架构

- [高并发&高可用&高性能](02-application-development/backend-architecture/high-concurrency-availability-performance.md) — BIO/NIO/AIO、RPC 与文件实时同步实践
- [RPC协议](02-application-development/backend-architecture/rpc-protocol.md) — 远程过程调用流程、Protobuf 与 gRPC
- [SSE](02-application-development/backend-architecture/sse.md) — 服务端推送、SSE 与 WebSocket 对比

#### 软件工程

- [软件设计原则](02-application-development/software-engineering/software-design-principles.md) — 六大面向对象设计原则
- [软件设计模式](02-application-development/software-engineering/software-design-patterns.md) — 创建型、结构型与行为型模式
- [Electron基础](02-application-development/software-engineering/electron-basics.md) — 进程模型、上下文隔离与 IPC
- [MarkDown编辑器](02-application-development/software-engineering/markdown-editor.md) — Markdown 语法与 marked 解析器
- [Web Shell的设计与实现](02-application-development/software-engineering/web-shell.md) — 双进程架构、xterm.js 与 ssh2

#### 软件测试

- [软件测试设计与自动化](02-application-development/software-testing/software-testing-design-and-automation.md) — 软件测试与质量工程系列上篇：RIPR/PIE 模型与覆盖率谬误、测试分层与五大替身、四类数学结构与覆盖准则（ECP/BVA/Pairwise/域分析/CFG/CACC-MC/DC）、变异测试与耦合效应/HOM、MBT/SBTM/PBT/Fuzzing、测试预言与蜕变测试、SEARCH 自动化、CI 门禁与 Flaky 治理、契约测试（CDC/Schema/ABI/Expand-and-Contract）、混沌工程、AI/LLM 评测与 Meta ACH，以及形式化方法与模型检验（TLA+/PlusCal、Safety 与 Liveness、Kani BMC 与五层纵深防御）
- [质量工程与管理体系](02-application-development/software-testing/quality-engineering-and-management.md) — 软件测试与质量工程系列下篇：左移/右移全生命周期、测试计划与 Bug Bar/Triage、演进式回归、ISO/IEC 25010:2023 质量模型与非功能测试实战、质量内建/技术债/WER、SDET → Combined Engineering 组织演进、克劳士比《质量免费》（四项基本原则/成熟度方格/COQ/14 步落地）与全系列术语速查表

#### 项目管理

- [项目管理与敏捷开发](02-application-development/project-management/project-management-and-agile-development.md) — 融合 PMBOK 6th/7th、Scrum Guide 2020、Kanban Guide、XP 与 DevOps/DORA 的完整知识体系：价值交付系统、EEF/OPA 与组织结构、相关方管理、生命周期连续谱、混合式项目管理、需求管理（INVEST/Story Mapping/WSJF）、规模化敏捷（SAFe/LeSS/Nexus/Spotify）、领导力与团队治理，附录为术语与指标速查表

### 工具链与调试器

_VSCode 源码、调试器、编译原理与 LLVM 工具链_

#### VSCode

- [VSCode前置知识](03-toolchain-debuggers/vscode/vscode-prerequisites.md) — HTTP 协议升级、SSH 端口转发、Socket，以及 Promise、IIFE、闭包与相关技术索引
- [VSCode架构与启动](03-toolchain-debuggers/vscode/vscode-architecture.md) — 定位与产品形态、启动流程、桌面/SSH 进程架构、源码目录与共享/渲染进程解析
- [VSCode核心机制](03-toolchain-debuggers/vscode/vscode-core-mechanisms.md) — Disposable、Event/Emitter、同步屏障、IoC/DI 与 AMD 模块加载
- [VSCode进程间通信与远程开发](03-toolchain-debuggers/vscode/vscode-ipc-and-remote.md) — IPC 通信抽象、MessagePortMain、ChannelClient/Server 源码与 Remote SSH 建链
- [VSCode插件机制与LSP/DAP](03-toolchain-debuggers/vscode/vscode-extensions-and-protocols.md) — 插件加载、Extension Host 启动、虚拟 `vscode` 模块与 LSP/DAP 协议解析
- [VSCode构建、插件开发与Open VSX](03-toolchain-debuggers/vscode/vscode-build-and-extension-dev.md) — 三端源码编译打包、插件开发实践（WebView/Hover/CodeLens）与 Open VSX 部署
- [VSCode调试配置](03-toolchain-debuggers/vscode/vscode-debugging-configuration.md) — launch.json 与多语言调试配置

#### 调试器

- [Codelldb解析](03-toolchain-debuggers/debuggers/codelldb.md) — DAP 适配器架构与启动流程：模块划分、反向连接与 `Auth-Token` 认证、Tokio 与原生线程的混合模型、有界通道与背压
- [LLDB解析](03-toolchain-debuggers/debuggers/lldb.md) — 调试器架构、核心类层次，栈展开/断点/DWARF 解析/表达式求值等算法与插件系统；可作《嵌入式IDE可观测性》第 5 章的引擎实现对照
- [DWARF 5 调试信息与实践](03-toolchain-debuggers/debuggers/dwarf-debug-info-and-practice.md) — 上篇系统讲解 DWARF 5 规范、DIE 树、全量 Sections、LLVM Debug Records、`DIExpression` 与 CodeGen 调试信息；下篇以 6 组完整实验实证源文件到 DIE 树、`-O0`/`-O2` 优化丢失与 `debugify`/Assignment Tracking、MIR `DBG_VALUE` 到 `.debug_loclists` 位置时间线、`-g`/`-g1`/`-gsplit-dwarf` 体积与覆盖率权衡，以及 ASan+`llvm-symbolizer`/LLDB/AutoFDO 消费链
- [程序性能剖析与动态诊断](03-toolchain-debuggers/debuggers/performance-profiling-and-dynamic-diagnostics.md) — 汇总 `llvm_gap_lab`（Suite B/D/E）与 `riscv_lab`（Suite H）实测证据，补齐可观测性的「性能剖析与动态诊断」一翼：采样 vs 插桩范式、USE/RED 瓶颈模型、Cache 伪共享（5.52×）/空间局部性（2.70×）/BHT 无分支权衡/`minstret` 实证、火焰图与多层内联栈还原、AutoFDO Line Discriminator、PGO/BOLT 闭环、四大 Sanitizer（ASan/UBSan/TSan/MSan）影子内存与插桩原理、`llvm-cov` 源码级分支覆盖率、libFuzzer 与 Linux eBPF 观测
- [嵌入式IDE可观测性](03-toolchain-debuggers/debuggers/embedded-ide-observability.md) — 六章总纲：硬件抽象层（DP/AP、RISC-V DTM、CMSIS-DAP）、OpenOCD 复位与烧录、断点与观察点、RSP/MI/DAP、ELF/DWARF 与栈回溯、异步打断，末章展望 AI 辅助调试；文末「相关文档」串连同目录另六篇
- [JTAG调试基础](03-toolchain-debuggers/debuggers/jtag-debugging-basics.md) — TAP 16 状态机、IR/DR 扫描与 IDCODE、多器件扫描链，以及从 IDCODE 到读 R0 的链路分层；补《嵌入式IDE可观测性》第 1 章之下的物理层
- [Arm外部调试](03-toolchain-debuggers/debuggers/arm/arm-external-debugging.md) — ADIv5 的 DP/AP 分层寻址与 PPB 地址图、JTAG-DP 与 SW-DP 的请求/响应流水线差异、MEM-AP 的 `CSW`/`TAR`/`DRW` 总线访问，以及 `DHCSR`/`DCRSR`/`DFSR`/`DEMCR` 的位约束、FPB/DWT/`BKPT` 的实现分工与 `DBGEN`/`NIDEN` 授权链；末节与 RISC-V 逐项对照
- [Armv7-M Trace解析](03-toolchain-debuggers/debuggers/arm/armv7-m-trace.md) — ITM/DWT/ETM 的观测对象与合流优先级、D4 包格式（同步/溢出/LTS/GTS/页号/源包）与可运行解码器、`TRCENA`/`CYCCNTENA`/`ACPR` 配置、SWO/并行口/ETB 采集，以及 ETM 的压缩、事件资源、版本差异与选型排障
- [Armv7-M 指令集解析](03-toolchain-debuggers/debuggers/arm/armv7-m-instruction-set.md) — 按 DDI 0403E.e 的 A4–A7 整理：16/32 位编码体系、Thumb-2 与 IT 块、立即数与对齐限制，以及 263 条指令的 12 类清单（位宽/扩展/异常/页码）和汇编、反汇编视角
- [Armv7-M ETM 事件与指令](03-toolchain-debuggers/debuggers/arm/armv7-m-etm-events-and-instructions.md) — ETM 六类事件资源与 trigger/filter 的区别、指令→事件总表（地址/数据/异常）、DWT `CMPMATCH` 桥，以及函数级 trace、变量写追踪、崩溃现场等六个可落地用法
- [RISC-V外部调试](03-toolchain-debuggers/debuggers/risc-v/risc-v-external-debugging.md) — JTAG/DMI/hart 三层地址、两次 DR 扫描取一笔 DMI 读、抽象命令与 `abstractcs.busy` 的等待规则、SBA 与 Program Buffer 的访存发起方式，以及从擦除到校验的 Flash 烧录路径
- [RISC-V架构与实验实践](03-toolchain-debuggers/debuggers/risc-v/risc-v-architecture-and-lab-practice.md) — 基于 LLVM 23 交叉工具链与 Python 白盒虚拟 SoC 模拟器（RV32IMAC + Zicsr + M/S/U + Sv32 + CLINT/UART + DM v0.13 + L1D/BHT），通过 8 大实验套（Suite A–H）23 项实测用例贯通指令编码与扩展、链接器松弛、特权与 Trap 委托、Sv32 虚存、RVWMO 并发、抢占调度、外部调试及缓存/无分支/`Zba`/`Zbb`/`RVV 1.0`/`minstret` 性能优化
- [probe-rs解析](03-toolchain-debuggers/debuggers/probe-rs.md) — 五部分 16 章及 6 节完整附录，对照 `probe-rs` 源码（`v0.32.0` / `6e960bd9a`）全面核验：项目定位、六层架构与五个核心抽象、attach/flash/run 三条数据流、12 个内置探针 + 3 个插件探针能力矩阵（含 SWO/cJTAG/TCP 选择器现状）、SWD/JTAG 两层协议栈与 `HandleBlock` 批处理、ARM DP/AP（ADIv5/v6 与 `MemoryAp` epoch 缓存）/CoreSight、RISC-V DTM/DM/`CacheSync`、Xtensa XDM 与指令编码器、Vendor 注册表调试序列、YAML 目标 schema 与 bincode v2 内嵌、Registry 与 `target-gen`、烧录流水线与 FLM RAM 布局/`CompareChain`/`BlankCheck`/host-side flashing、Probe→Session→Core 所有权与多核/CoreDump、RTT 协议与半主机安全加固/`embedded-test`、DAP/GDB server（RPC 侧 `CoreDebugState`/SVD/`probe-rs-debug`）、ITM/SWO/TMC 与 flat/callstack profile/benchmark/trace、multicall CLI 与配置/日志/报告、postcard-rpc 69 个 endpoint 与传输/鉴权/`ProbeBroker`/上传缓存、espressif/linux/zephyr/meta/mi 五个插件、测试/HIL/CI/发布链、与 OpenOCD 对比及 RTT 风险与落地路径；附录涵盖 crate 清单、21+2 CLI 速查、探针与 278 族目标支持矩阵、RTT 协议与配置速查、关键源码索引及版本基线
- [TeleDAP解析](03-toolchain-debuggers/debuggers/teledap.md) — MCP↔DAP 有状态协议适配器全景：系统与协议架构（三种运行形态、三套线协议、五状态机、三层门控与 30 个工具）、四层代码架构与并发锁模型、测试金字塔与 CI 门禁，以及 221 个 Rust 测试函数、7 阶段 E2E 与 5 个历史 Bug 回归清单

#### 编译原理

- [编译原理](03-toolchain-debuggers/compiler-theory/compiler-theory.md) — 文法、词法/语法分析、属性文法与中间代码

#### LLVM

- [LLVM详解](03-toolchain-debuggers/llvm/llvm-in-depth.md) — 前端/优化器/后端架构与编译流程
- [LLVM编译器分析](03-toolchain-debuggers/llvm/llvm-compiler-analysis.md) — 编译流程、LLVM IR、Pass 管理与 11 个优化 Pass，汇编/MC 层、TableGen、DWARF 5 调试，Clang/LLD/MLIR 等子项目、代码验证与参考资料
- [程序链接、装载与运行时ABI](03-toolchain-debuggers/llvm/linking-loading-and-runtime-abi.md) — 汇总 LLVM 23 与 RISC-V 实测证据，系统解析 ELF 节与段映射、强/弱符号与静态库决议、静态重定位公式与跨架构松弛（x86-64/RISC-V）、`--gc-sections`/`--icf`/LTO、PIC/GOT/PLT 延迟与立即绑定、`-fvisibility=hidden` 消除 PLT、嵌入式 ROPI/RWPI 与 LMA/VMA 启动、`.init_array` 优先级、TLS 三模型及四大平台调用约定（System V/Win64/ARMv7-M/RISC-V）

### 计算机基础与系统

_操作系统、网络、Linux/容器与安全_

#### 操作系统

- [操作系统](04-computer-systems/operating-systems/operating-systems.md) — 启动流程、实模式/保护模式、内存与文件系统

#### 计算机网络

- [计算机网络](04-computer-systems/computer-networks/computer-networks.md) — OSI/TCP-IP、TCP/HTTP/HTTPS、CDN 与协议栈

#### Linux 与运维

- [Linux基础](04-computer-systems/linux-ops/linux-basics.md) — 安装、命令、权限、磁盘、软件包与网络配置
- [Docker基本知识](04-computer-systems/linux-ops/docker-basics.md) — 容器、镜像、Dockerfile、Compose 与 Swarm

#### 网络安全

- [网络安全](04-computer-systems/network-security/network-security.md) — 信息收集、Google Hacking、Nmap、Wireshark 与 Burp Suite

### 人工智能与数据

_NLP、大模型落地与数据仓库_

#### 人工智能与机器学习

- [人工智能实践应用](05-ai-and-data/ai-machine-learning/ai-practice.md) — 大模型部署、RAG、微调与 Agent
- [MCP协议开发指南](05-ai-and-data/ai-machine-learning/mcp-protocol-development.md) — 基于 TeleDAP 的手写 MCP 最小子集实现：`2025-11-25` 协议方法矩阵、`IncomingMessage`/`JsonSchema`/JSON-RPC 错误码、stdio 与 HTTP/SSE（`2025-03-26`）双传输、`McpRouter` 握手守卫与状态门控、新增 MCP 工具 5 步实战及联调排障
- [词向量Word2Vec](05-ai-and-data/ai-machine-learning/word2vec.md) — CBOW 与 Skip-gram
- [Transformer模型与Attention机制](05-ai-and-data/ai-machine-learning/transformer-and-attention.md) — 自注意力与多头注意力
- [jieba与snownlp](05-ai-and-data/ai-machine-learning/jieba-and-snownlp.md) — 中文分词、关键词提取与情感分析
- [snownlp实践与BERT模型](05-ai-and-data/ai-machine-learning/snownlp-and-bert.md) — 情感模型训练、预训练模型与微调

#### 数据库与数据仓库

- [数据仓库与知识发现](05-ai-and-data/databases-data-warehouse/data-warehouse-and-knowledge-discovery.md) — OLAP、数据立方体、关联规则、聚类与分类

## 使用方式

1. 从上方「笔记索引」开始浏览，或直接进入感兴趣的分类目录
2. 笔记之间使用相对 Markdown 链接互相引用，GitHub、VS Code、Obsidian 等均可直接跳转
3. 图片存放在 `assets/<笔记名>/` 下，笔记内以 `../../assets/...` 引用，不依赖外部图床

## 维护

- 变更记录见 [CHANGELOG.md](CHANGELOG.md)
- 面向 AI 助手的维护约定见 [AGENTS.md](AGENTS.md)
- 新增笔记：放入对应的「领域/小类」目录，并在本文件「笔记索引」中登记
- 新增图片：放入 `assets/<笔记名>/`，引用写成 `../../assets/<笔记名>/<文件名>`
- 提交代码遵循本地 `git-commit` skill（`.claude/skills/git-commit`）
