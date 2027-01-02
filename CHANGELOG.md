# Changelog

本文件按月份倒序记录 DragonOrigin 知识库的主要变更；同一主题的多次提交合并为一条，括号内为入库日期。

## 2027-01

### 新增

- **Rust 仿射类型与资源泄漏**（01-01）— 新增 `01-programming-languages/rust/rust-affine-types-and-resource-leaks.md`：从子结构类型系统视角解析 Rust 仿射类型（禁止缩约、保留弱化）如何零 GC 保证内存安全却不防资源泄漏、放弃严格线性类型的工程权衡，以及嵌入式与系统编程中的零成本 Typestate 与 `unsafe` DMA 避坑边界；`README.md` 与 `AGENTS.md` 计数同步更新为 71 篇
- **MCP 协议开发指南**（01-01）— 新增 `05-ai-and-data/ai-machine-learning/mcp-protocol-development.md`（整理自 TeleDAP `05-mcp-protocol-development.md`）：系统梳理手写 MCP 最小子集的方法矩阵（`initialize` `2025-11-25` / `notifications/initialized` / `tools/list` / `tools/call` / `notifications/tools/list_changed` 及未实现能力）、`IncomingMessage`/`JsonRpcMessage`/标准 JSON-RPC 2.0 错误码常量、`liblldbPath` 握手扩展、`JsonSchema`/`CallToolResult` 构建器、stdio 容错与 HTTP/SSE（`2025-03-26`）`SharedSession`/`ClientConnection` 多客户端广播、`McpRouter` 握手守卫与 `ToolRegistry::dispatch()` 三步管线、以 `read_memory` 为例的新增门控工具 5 步实战、扩展非工具协议方法 3 步流程，以及 stdio/HTTP 联调命令与 6 条高频开发陷阱；与 `teledap.md`、`ai-practice.md`、`rpc-protocol.md`、`sse.md` 建立互链，`README.md` 与 `AGENTS.md` 计数同步更新为 70 篇

### 变更

- **TeleDAP 解析按新版全景文档重构**（01-01）— 以 `docs/architecture-and-testing/` 下的 `README.md` 与 `01`–`04` 整合替换 `03-toolchain-debuggers/debuggers/teledap.md`，按「核心指标速览 → 系统与协议架构 → 开发与代码架构 → 测试方案与方法 → 测试用例清单与历史 Bug 回归」重新组织，完整收录 192 项单元测试（含 `DC-01~DC-18`、`TR-01~TR-15`）与 29 项集成测试清单、测试目标程序源码与 CI 门禁，并与 `05-ai-and-data/ai-machine-learning/mcp-protocol-development.md` 建立双向互链，`README.md` 描述同步更新

## 2026-12

### 新增

- **程序性能剖析与动态诊断**（12-28）— 新增 `03-toolchain-debuggers/debuggers/performance-profiling-and-dynamic-diagnostics.md`：汇总 `llvm_gap_lab`（Suite B/D/E）与 `riscv_lab`（Suite H）实测证据，补齐与「功能调试」并列的可观测性另一翼；系统梳理采样 vs 插桩范式、USE/RED 瓶颈定位模型、微架构实证（Cache 伪共享 `321.6ms → 58.3ms` 5.52× 加速、L1D 空间局部性 2.70×、BHT 无分支深浅流水线权衡、`minstret` 7.02×）、火焰图与 `llvm-symbolizer --inlines` 三层内联栈还原、AutoFDO `-fdebug-info-for-profiling` Line Discriminator、Instrumentation PGO `!prof branch_weights` 闭环与 BOLT `--emit-relocs`、四大 Sanitizer（ASan 影子内存热路径与真机 `heap-buffer-overflow` 捕获、UBSan、TSan、MSan）原理、`llvm-cov` 源码级分支覆盖率、libFuzzer 边覆盖模糊测试及 Linux eBPF 生产态观测；建立与 DWARF 5、LLDB、链接装载 ABI、LLVM、RISC-V 及软件测试的站内互链，`README.md` 与 `AGENTS.md` 计数同步更新为 68 篇
- **程序链接、装载与运行时 ABI**（12-27）— 新增 `03-toolchain-debuggers/llvm/linking-loading-and-runtime-abi.md`：汇总 `llvm_gap_lab`（Suite A/F/H）与 `riscv_lab`（Suite B）实测证据，补齐编译器后端到调试/运行时的关键断层；涵盖 ELF 节/段双重视角与 `.bss` 零磁盘占位、强/弱符号与 LLD vs GNU `ld` 静态库扫描差异、静态重定位字节码公式 $S+A-P$、x86-64 `R_X86_64_REX_GOTPCRELX` 与 RISC-V `R_RISCV_RELAX` 链接器松弛、`--gc-sections`/`--icf=all` 与 FullLTO/ThinLTO DWARF 5 保留、PIC/GOT/PLT（`-z lazy` vs `-z now`）与 `-fvisibility=hidden` 消除内部 PLT、嵌入式 ROPI/RWPI 与 Flash LMA/RAM VMA 启动（ARMv7-M 与 RISC-V `crt0.S`）、`.init_array` 优先级、TLS 三模型（LE/IE/GD）以及 System V AMD64 / Win64 / ARMv7-M Hard-Float / RISC-V ILP32 四大平台调用约定对照；建立与 LLVM、DWARF 5、LLDB、Armv7-M、RISC-V 及操作系统的站内互链，`README.md` 与 `AGENTS.md` 计数同步更新为 67 篇
- **RISC-V 架构与实验实践**（12-26）— 新增 `03-toolchain-debuggers/debuggers/risc-v/risc-v-architecture-and-lab-practice.md`：基于 LLVM 23.1.6 交叉工具链与 Python 白盒 RISC-V 虚拟 SoC 模拟器（RV32IMAC + Zicsr + M/S/U + Sv32 + CLINT/UART + External Debug Module v0.13 + L1D/BHT 剖析器），归档 8 大实验套（Suite A–H）共 23 项实证用例结果，涵盖 6 种指令格式与 M/C 扩展代码密度、ILP32 ABI 与 `R_RISCV_RELAX` 链接器松弛、裸机 `crt0.S` LMA→VMA 启动、CSR 特权隔离与 `medeleg` 异常委托、Sv32 二级页表与按需分页/`sfence.vma`、`LR/SC` 保留集失效与 RVWMO 内存序、CLINT 定时器抢占式双任务调度、Debug Mode/Program Buffer/Trigger 硬件断点，以及缓存局部性（2.70×）、无分支权衡、`Zba/Zbb`（-84.0%）、`RVV 1.0` VLA 向量化与 `minstret` 7.02× 优化实测；建立与同目录 `risc-v-external-debugging.md` 及 ARM/DWARF/LLVM 笔记的站内互链，`README.md` 与 `AGENTS.md` 计数同步更新为 66 篇
- **项目管理与敏捷开发**（12-23）— 新增 `02-application-development/project-management/project-management-and-agile-development.md`，在 `02-application-development/` 下新建小类 `project-management`（小类 21 → 22）：融合 PMBOK 6th/7th、Scrum Guide 2020、Kanban Guide、XP 与 DevOps/DORA 的完整知识体系，按「认知 → 框架 → 方法 → 贯通 → 实践 → 能力」六层展开，覆盖价值交付系统、EEF/OPA 与组织结构、相关方管理、生命周期连续谱、49 过程与 12 原则/8 绩效域、Scrum/Kanban/XP、混合式项目管理、需求管理（INVEST/Story Mapping/WSJF）、规模化敏捷（SAFe/LeSS/Nexus/Spotify）、领导力与团队治理，附录为术语与指标速查表；`README.md` 与 `AGENTS.md` 计数同步更新为 60 篇
- **软件测试与质量工程**（12-21）— 在 `02-application-development/` 下新建独立小类 `software-testing/`（小类 20 → 21）并新增 `02-application-development/software-testing/software-testing-and-quality-engineering.md`：融合《Introduction to Software Testing》《A Practitioner's Guide to Software Test Design》《How We Test Software at Microsoft》三书核心理论与现代质量工程实践，涵盖 RIPR 故障模型、Beizer 五级成熟度、敏捷测试四象限、测试金字塔/奖杯/蜂巢、五大测试替身、四类数学结构与覆盖准则（ECP/BVA/Pairwise/域分析 1×1 规则/CFG/圈复杂度/数据流/CACC & MC-DC/变异测试）、MBT 与 SBTM 探索式测试、属性测试 PBT、测试预言与蜕变测试、左移/右移、SEARCH 自动化与 Bug Bar、Flaky Tests 治理、契约测试、混沌工程、ISO/IEC 25010:2023（9 特性）、LLM 评估与红队对抗测试及 Combined Engineering 组织演进；文末建立与设计原则/模式、LLVM、TeleDAP、probe-rs 的站内互链，`README.md` 与 `AGENTS.md` 计数同步更新为 59 篇
- **DWARF 5 调试信息与实践**（12-20）— 新增 `03-toolchain-debuggers/debuggers/dwarf-debug-info-and-practice.md`：整合 DWARF 5 理论规范与 6 组端到端实测实验报告，上篇覆盖 DWARF 5 演进、CU/DIE 树、属性与全量 Sections、LLVM Debug Records（`#dbg_declare`/`#dbg_value`/`#dbg_assign`）、变量片段、`DIExpression` 与 CodeGen；下篇通过最小示例、IR metadata 对照、`-O0`/`-O2` 变量丢失与 `debugify`/Assignment Tracking、MIR `DBG_VALUE` 与 `LiveDebugValues` 位置时间线、`-g`/`-g1`/`-gline-tables-only`/`-gsplit-dwarf` 体积与覆盖率权衡、ASan+`llvm-symbolizer`/LLDB/AutoFDO 消费链完整验证；4 张原创配图本地化至 `assets/dwarf-debug-info-and-practice/`，`README.md` 与 `AGENTS.md` 计数同步更新为 58 篇，并在 `lldb.md` 补充站内互链
- **probe-rs 解析**（12-10 ~ 12-23）— 新增 `03-编辑器与IDE/调试器/probe-rs解析.md`：五部分 16 章加附录 A–F 的骨架——项目定位与 crate 分层（Probe/Session/Core/MemoryInterface/Target 五个抽象、attach/flash/run 三条数据流）、探针与传输层（SWD/JTAG/cJTAG、批量事务与队列、ESP USB-JTAG 与 Linux gpiod 插件探针）、Arm/RISC-V/Xtensa 调试序列与 YAML 目标注册表、FlashLoader 与 CMSIS-Pack 烧录、RTT 与半主机、DAP/GDB server 与 DWARF/SVD、ITM/SWO 与 profile、CLI 与 postcard-rpc 远程、厂商插件与测试发布，末两章与 OpenOCD 对比并给出选型与风险；12-12 起按源文档逐章展开，第 1 章《项目概览》已并入正文（1.1–1.7 升为节标题、章末补 1.8 参考资料，去掉「本章要点」导语块，上游仓库链接改为代码路径，表格统一为 `| --- |` 样式），第 2 章《总体架构》已并入正文（六层架构与职责表、`Probe`/`Session`/`Core`/`MemoryInterface`/`Target+Registry` 五个抽象、attach 与 flash 两条时序图加 run/debug 的 RPC 链路、crate 依赖图、feature 裁剪与构建期 bincode 流水线、插件注册机制；2.2.1–2.5.1 用五级标题，5 张 mermaid、7 段 Rust 与 2 段 TOML 片段保留原样），第 3 章《探针与传输层》已并入正文（12 个内置驱动 + 3 个插件驱动的能力矩阵、`DebugProbe` 可选能力协商与降级、SWD/JTAG 两层协议栈、cJTAG 与 SWJ 切换序列、`Batch`/`Handle` 延迟结果与 AP 流水线、探针选择器/USB 拓扑/target serial、ESP 与 Linux 插件探针；3.1.1–3.5.4 用五级标题，3 张 mermaid、6 段 Rust、1 段 bash 与 1 段 TOML 保留原样），第 4 章《架构支持与调试序列》已并入正文（ARM 的 DP/AP 分层与 CoreSight ROM table 组件发现、RISC-V 的 `DtmAccess`/Debug Module/triggers、Xtensa 的 XDM 与窗口寄存器缓存及 16/24 位指令解码、三种 `*DebugSequence` 钩子及与目标 YAML 的关系、`ArchitectureInterface` 统一边界与代价；4.1.1–4.4.3 用五级标题，3 张 mermaid 与 4 段 Rust 保留原样），第 5 章《目标描述与注册表》已并入正文（`ChipFamily`/`Chip`/`Core`/`MemoryRegion`/`RawFlashAlgorithm` 等 YAML schema 与 `validate()` 拒绝清单、构建期 bincode 与 `include_bytes!`、`Registry` 的名字/芯片信息查找与运行时覆盖、自动识别的多级探测与 `ChipDetectionMethod`、`target-gen` 五个子命令及 pack/arm/elf/reformat 链路、目标覆盖与维护成本；节号以源文档为准——提纲里的「5.6 目标覆盖、维护成本」并入 5.5.4、「5.7 本章小结」改为 5.6；5.1.1–5.5.4 用五级标题，1 段 YAML、6 段 Rust、1 段 text、1 段 bash 保留原样），第 6 章《烧录子系统》已并入正文（`FlashLoader`/`FlashBuilder`/`FlashLayout` 流水线、FLM 算法的返回陷阱与寄存器传参、`DownloadOptions` 与擦除/编程/校验策略、Compare 链、镜像格式插件与 RAM boot、host-side flashing、常见错误与恢复建议；6.1.1–6.6.3 用五级标题，1 张 mermaid、5 段 Rust 与 1 段 text 保留原样），第 7 章《会话、内核与内存》已并入正文（`Probe → Session → Core` 三级所有权、会话级/内核级 attach、`CoreStatus`/`HaltReason` 与硬件断点、向量捕获、`CoreRegisters` 与 `MemoryInterface`、多核 `halted_access` 与 memory port、core dump；7.1.1–7.4.4 用五级标题，1 张 mermaid 与 9 段 Rust 保留原样），第 8 章《RTT 与半主机》已并入正文（RTT 控制块/通道描述符/环形缓冲与 32/64 位指针、读写协议与主机侧读取算法、通道/缓冲区/窗口三概念、控制块扫描与校验、工具链呈现（run/attach、cargo-embed TUI、DAP 窗口、RPC monitor）、半主机的触发识别与命令集及文件映射、embedded-test v0/v1 协议、常见坑与 OS 可视化现状；8.1.1–8.8.4 用五级标题，2 段 text 与 1 段 Rust 保留原样），第 9 章《调试器能力》已并入正文（DAP 分层与 launch/attach 配置、能力声明、单会话单核现状、栈帧与变量缓存、GDB server 多核端点与 target description XML、GDB 命令面与烧录路径、`probe-rs mi` 的定位、DWARF/gimli 栈展开与变量类型渲染、SVD 外设视图、断点/异常/stepping 的 DAP 与 GDB 差异、与 OpenOCD + GDB 的对比、threads 只是核与 RTOS 线程提供者路径；9.1.1–9.7.4 用五级标题，2 段 text 与 1 段 Rust 保留原样），第 10 章《追踪与性能分析》已并入正文（DWT→ITM→TPIU/SWO 或 TMC 的 trace 链路、`setup_tracing` 配置路径与 ETB/ETF 片上 trace、SWO/ITM CLI 与可用性、profile 的 flat（naive/pcsr/itm）与 callstack（DWARF/frame pointer）采样、benchmark 与 trace 的分工、ETM/TPIU/RTOS 时间轴/连续追踪的局限及与 RTT 的边界；10.1.1–10.4.6 用五级标题，1 段 text 保留原样），第 11 章《CLI 与工作流》已并入正文（multicall 三入口与 cargo-flash/cargo-embed 外壳、命令地图（烧录/调试/观测/远程）、cargo run runner 工作流、`.probe-rs` 配置与 presets/探针表、日志与 `--report` 诊断报告、本地与远程的同一套 RPC 路径及差异点；11.1.1–11.5.4 用五级标题，2 段 TOML、2 段 bash、1 段 Rust 与 1 段 text 保留原样），第 12 章《RPC 与远程调试》已并入正文（postcard-rpc 分层与二进 schema 校验、分帧限制与取消、memory/WebSocket/SSH/Unix 四种传输、`probe-rs serve` 的配置/挑战认证与 `ProbeAccess`、`ProbeBroker` 的 per-probe FIFO 租约、连接级会话隔离、`RpcClient` 与文件上传缓存、多用户/CI 场景与安全清单；12.1.1–12.5.3 用五级标题，2 段 Rust、1 段 bash 与 2 段 text 保留原样），第 13 章《平台与厂商插件》已并入正文（`probe-rs-espressif` 的插件注册/USB-JTAG/IDF 镜像/芯片序列与半主机扩展、`probe-rs-linux` 的 gpiod 与 spidev 探针、`probe-rs-zephyr` 的字典日志解码、`probe-rs-meta` 的 ELF 元数据注入、`probe-rs-mi` 的 JSON 机器接口、四类扩展点与接入新厂商路径及风险；13.1.1–13.6.4 用五级标题，4 段 Rust、2 段 bash 与 5 段 text 保留原样），第 14 章《测试、CI 与发布》已并入正文（三层测试策略与 MockProbe/FakeProbe、smoke-tester 的 DUT 配置/测试套件/基准、主 CI 与 HIL workflow、changelog 片段与 xtask/发布链路、质量评估与风险建议；14.1.1–14.5.3 用五级标题，1 段 Rust、1 段 TOML 与 1 段 text 保留原样），第 15 章《与 OpenOCD 的对比》已并入正文（定位与形态、许可差异、目标/探针覆盖、DAP 与 GDB 调试前端、RTT/半主机/defmt 集成度、RTOS/SVF/MIPS/ARC 等 OpenOCD 优势、性能与成熟度、选型决策表与混用策略；15.1.1–15.8.3 用五级标题，1 段 TOML 保留原样），第 16 章《实战价值、风险与选型》已并入正文（RTT 的价值与边界及与 ITM/UART 的取舍、`BlockIfFull`/调试口/RAM/Cache/多任务/生产安全等风险矩阵、适用与不适用场景、新项目与 OpenOCD 迁移路径、团队落地建议；16.1.1–16.5.6 用五级标题，正文无代码块）；附录 A–F 已从提纲展开为完整附录（crate 清单与依赖、21+2 CLI 命令速查、15 个探针驱动与 278 族目标的支持矩阵、RTT 协议常量与配置对照、关键源码索引、版本基线 `v0.32.0` / `6e960bd9a`），并按该基线复核修订第 4 章 Xtensa 等正文
- **Armv7-M ETM 事件与指令**（12-08）— 新增 `03-编辑器与IDE/调试器/Armv7-M ETM 事件与指令.md`：ETM 六类事件资源与 trigger/filter 的区别、指令→事件总表、DWT `CMPMATCH` 桥、六个可落地用法与常见坑；入库时把源文档的跨目录链接改为站内链接（trace、指令集、Arm 外部调试、DWARF），并把末节改为「相关文档」
- **Armv7-M 指令集解析**（12-07）— 新增 `03-编辑器与IDE/调试器/Armv7-M 指令集解析.md`：按 DDI 0403E.e 的 A4–A7 组织 16/32 位编码、IT 块、立即数与对齐限制，并把 A7.7 的 263 条指令按 12 类整理成表（位宽、扩展、异常、页码），补别名/伪指令、汇编器与反汇编器视角、统计与数据清单用法；入库时去掉指向源目录 CSV 与未收录笔记的链接，补与 Arm 调试、trace 两篇的互链
- **Armv7-M Trace 解析**（12-06）— 新增 `03-编辑器与IDE/调试器/Armv7-M Trace解析.md`：合并两篇 trace 源文档《Armv7-M trace：ITM 与 ETM 的设计、使用与上位机分析》与《Armv7-M trace 实走：ITM / DWT 到 SWO 的 D4 包协议》，按「ITM/DWT/ETM 观测对象与数据通路 → D4 包格式（同步/溢出/LTS/GTS/页号/源包）与解码器 → TRCENA/CYCCNTENA/ACPR 配置 → printf 与 RTOS 打点 → SWO/并口/ETB 采集与时间线分析 → ETM 压缩/事件资源/版本/解码 → 选型与故障对照」重排；保留 C1/D4 页码引用与可运行的 Python 解码器，并补术语表
- **TeleDAP 解析**（12-05）— 新增 `03-编辑器与IDE/调试器/TeleDAP解析.md`：把项目内《设计、测试与代码结构》《MCP-DAP 协议桥接架构》《测试方案》《测试报告》《AI Agent 集成指南》《MCP Inspector 手动测试指南》合并为一篇，按「定位与分层 → 14 个设计取舍 → 桥接机制（四种传输、30 个门控工具、状态机与三层门控、路径/句柄/上下文）→ 代码结构与扩展点 → 测试金字塔（221 个测试函数、环境探针、契约与矩阵测试、7 阶段 E2E、CI 门禁）→ 5 个协议边界 Bug 复盘 → 已知张力与接入排障」组织；统计口径统一到 v0.1.0 工作区（30 个工具、221 个测试函数），并标出 README 中 24 工具 / 196 测试的漂移
- **RISC-V 外部调试**（12-04）— 新增 `03-编辑器与IDE/调试器/RISC-V外部调试.md`（完整标题见正文 H1）：JTAG/DMI/hart 三层地址「同值不同物」、两次 DR 扫描才取回一笔 DMI 读、`dtmcs.idle` 与 `dmireset` 的边界、抽象命令与 `abstractcs.busy` 的等待规则、SBA 与 Program Buffer 两条访存发起路径，最后把「镜像送进 Flash」拆成解析/擦除/供数/校验四段的完成证据；入库时去掉 mermaid 非标准属性、合并 `<strong>` 残留标签并补一条同系列互链
- **Arm 外部调试**（12-03）— 新增 `03-编辑器与IDE/调试器/Arm外部调试.md`（完整标题见正文 H1）：DAP 由 DP 与 AP 组成而非一个寄存器、ADIv5 的 `APSEL`/`APBANKSEL` 两级选择、JTAG-DP 与 SW-DP 各自的请求/响应流水线（孤立 AP 读都要靠 `RDBUFF` 收尾）、MEM-AP 的 `CSW`/`TAR`/`DRW` 总线访问，末节以暂停 Cortex-M4、读 `R0`、恢复串起三层完成证据并与 RISC-V 对照；文件名沿用同目录「短名 + 中文」的习惯，入库时修正 `<strong>` 残留标签、mermaid 非标准属性与一处指向外部图床的「上一篇」链接
- **JTAG 调试基础**（12-02）— 新增 `03-编辑器与IDE/调试器/JTAG调试基础.md`：从引脚与连接器、电平与时序、TAP 16 状态机、IR/DR 扫描与 IDCODE 解读，到多器件扫描链、EXTEST 与片上调试链路，最后以读取 Cortex-M `R0` 串起各层完成证据；5 张配图本地化到 `assets/JTAG调试基础/`，不依赖外部图床

### 变更

- **软件测试设计与自动化补充形式化方法与模型检验（TLA+ / Safety & Liveness / Kani BMC）**（12-30）— 在 `02-application-development/software-testing/software-testing-design-and-automation.md` 新增第七部分（§19–§22）：系统整理模型检验“从抽样到全图穷举”底层原理、TLA+/PlusCal 抽象阶梯与 AWS CACM 2015 工业实证（35 步幽灵缺陷）、Alpern & Schneider 安全性与活性严格边界及空实现悖论、状态空间爆炸三大破局策略（小规模假设/对称性约简/抽象粒度）、Spec-Code Gap 与代码级有界模型检验（Kani Rust Verifier / CBMC），以及串联设计态 TLA+、代码态 Kani、变异测试+PBT、契约测试与硬件 ETM Trace 的嵌入式工具链五层纵深防御矩阵；补充 6 篇核心论文与工具链接，并在下篇 `quality-engineering-and-management.md` 附录术语表与 `README.md` 同步更新
- **软件测试与质量工程拆分为 2 篇专题笔记**（12-29）— 将扩充至 693 行的 `02-application-development/software-testing/software-testing-and-quality-engineering.md` 无损拆分为上下两篇：`software-testing-design-and-automation.md`（测试基础、RIPR/PIE、黑盒/白盒数学设计、变异测试与耦合效应/HOM、测试预言、自动化与 CI 门禁、契约测试/混沌工程、AI/LLM 测试与 Meta ACH）与 `quality-engineering-and-management.md`（左移/右移工程治理、测试计划与 Bug Bar/Triage、ISO/IEC 25010:2023 非功能质量模型、质量内建与 Combined Engineering 组织演进、克劳士比《质量免费》及全系列术语速查表）；同步建立上下篇系列导航与站内互链，修正 `performance-profiling-and-dynamic-diagnostics.md` 引用，`README.md` 与 `AGENTS.md` 计数同步更新为 69 篇
- **软件测试与质量工程深度扩充（PIE / 变异测试 / 耦合效应 / 契约测试 / Meta ACH / 《质量免费》）**（12-29）— 对 `02-application-development/software-testing/software-testing-and-quality-engineering.md` 实施体系化深化：在 §3 新增 §3.1 代码覆盖率谬误（ICSE 2014 实证）、古德哈特定律、Voas PIE 模型与嵌入式位域写入 `write_bitfield` 双盲区反例；在 §9.4 展开变异体四类划分（等价/冗余/支配/顽固）与得分通胀陷阱、四大降本加速器（强/弱/选择性/元变异体）与 Google 工业级三板斧（增量 Diff/贫瘠节点过滤/每行至多 1 个）、耦合效应（CPH + FSE 2014 73% 成立 / 17% 缺漏盲区）、高阶变异体（HOM/SSHOM）与错误遮蔽及嵌入式纯逻辑核+`cargo-mutants`+PBT 落地法；在 §20.1 扩充三种契约测试形态对照（CDC / Schema / Test Double Checks）、Postel 定律与四大局限、「扩张-收缩」演进策略、嵌入式跨层/ABI/Schema 契约落地及四层测试分工矩阵；在 §24 补充 Meta ACH（FSE 2025）变异引导 LLM 测试闭环与防指标套利原则；在第九部分新增 §27 经典质量管理哲学《质量免费》（Philip B. Crosby 四项基本原则、质量管理成熟度方格、COQ=POC+PONC 与 14 步落地路线图）；附录补齐术语、17 篇核心参考文献与指向 `performance-profiling-and-dynamic-diagnostics.md` 的站内互链
- **VSCode 解析拆分为 6 篇专题笔记**（12-25）— 原 `03-toolchain-debuggers/vscode/vscode-internals.md`（4,866 行、29 张配图）按主题拆分为 6 篇大小均衡的专题笔记：`vscode-prerequisites.md`（前置知识：HTTP Upgrade/SSH/Socket/Promise/IIFE/闭包）、`vscode-architecture.md`（概述、产品形态、启动流程、进程架构、源码目录与共享/渲染进程解析）、`vscode-core-mechanisms.md`（Disposable、Event/Emitter、同步屏障、IoC/DI、AMD）、`vscode-ipc-and-remote.md`（通信抽象、MessagePortMain、`ChannelClient/Server` 源码与 Remote SSH）、`vscode-extensions-and-protocols.md`（Extension Host、虚拟 `vscode` 模块与 LSP/DAP）、`vscode-build-and-extension-dev.md`（三端构建打包、插件开发实践与 Open VSX 部署），并建立文末系列互链；原 `assets/vscode-internals/` 下 29 张配图按归属拆分至对应 `assets/<笔记名>/` 目录；修正正文内 5 处过时节引用与 `teledap.md` 指向 DAP 的站内链接；`README.md` 与 `AGENTS.md` 计数同步更新为 65 篇
- **LLVM 编译器分析实证补充与勘误**（12-24）— 基于 `llvm_gap_lab` 8 大套件 40 组 LLVM 23 实测实验，对 `03-toolchain-debuggers/llvm/llvm-compiler-analysis.md` 实施 4 处精准勘误与多维实证补充：修正内联汇编表示（`InlineAsm` 常量 callee 而非 `@llvm.asm`，并补充非 `volatile` 默认 `memory(none)` 与 `"memory"` clobber 对 CSE 的影响）、修正 ASan 热路径机制（内联影子内存位移检查 `lshr` 而非每次函数调用，补齐 UBSan/MSan/PGO/AutoFDO/`llvm-cov`）、更新 `opt` 验证命令为 New Pass Manager `-passes='default<O2>'` / `-passes=verify` / `-print-changed`、厘清“UB 被优化利用”而非“优化制造 UB”；并在 LoopVectorize、LLD 与验证章节补充 `restrict` 消除 `vector.memcheck`、A3 重定位松弛（`movq → leaq`）与 H1 TLS 三模型真实汇编对照、A6 LTO 内联帧消失与 E4 libFuzzer `cov: 1` 避坑、E5 `debugify`/Alive2 门禁，以及 11 条 LLVM 底层诊断常用命令速查表；同步在 `03-toolchain-debuggers/debuggers/arm/armv7-m-instruction-set.md` 新增 §10「Clang / LLD 交叉编译视角（实测摘录）」（Cortex-M4F `vfma.f32`/IT 块、`.ld` Flash LMA vs RAM VMA、`-fropi -frwpi` `r9` SBREL 汇编）
- **Arm 外部调试、LLVM 源码级调试与 LLDB 消费衔接补充**（12-20）— 对照 `DDI0403E_e_armv7m_arm.pdf` 与 *Source Level Debugging with LLVM* 完善三篇既有笔记：`03-toolchain-debuggers/debuggers/arm/arm-external-debugging.md` 在 §5.4 补充 DWT 数据值匹配与 `LinkAddr` 机制（`DATAVSIZE` 复制规则、`LNK1ENA` 单/双地址链接、精确/非精确匹配与 `DWT_FUNCTIONn.FUNCTION` 编码表），新增 §5.6 硬件能力确认（`ID_DFR0`）、CoreSight 软件锁（`LAR`/`LSR` 与 DAP 免锁规则）及 `TPIU` SWO 寄存器（`TPIU_TYPE`/`SPPR`/`ACPR` 波特率公式），同步更新 §7 寄存器速查表；`03-toolchain-debuggers/llvm/llvm-compiler-analysis.md` 在源码级调试章节补充 RemoveDIs Debug Records（`#dbg_declare`/`#dbg_value`/`#dbg_assign` 与 Assignment Tracking）、变量片段与 `DIExpression` 栈式求值、CodeGen 变量位置变换与 `LiveDebugValues` 流水线、Name Accelerator Tables（`.debug_names`/Apple 加速表）及 CodeView/PDB 发射；`03-toolchain-debuggers/debuggers/lldb.md` 新增「调试信息消费：与 LLVM Source Level Debugging 的衔接」一节并互链至 `llvm-compiler-analysis.md`
- **桌面应用笔记归入应用开发**（12-14）— `Electron基础`、`MarkDown编辑器`、`Web Shell的设计与实现` 从 `03-toolchain-debuggers/desktop-apps/` 移入 `02-application-development/software-engineering/`，`desktop-apps` 小类随之移除（小类 21 → 20，笔记仍 57 篇）；`vscode-internals.md` §3.2、§3.10、§10.1 三处相对链接改为 `../../02-application-development/software-engineering/…`；`README.md` 的目录树、内容主题、分区副标题与索引条目同步，`AGENTS.md` 目录说明同步
- **结构英文化与分类合并**（12-12）— 目录、文件名与笔记 H1 标题全面英文化；7 个领域合并为 5 个：`02-前端开发` + `07-后端与工程` → `02-application-development`（前端框架/构建工具/后端架构/软件工程），`03-编辑器与IDE` + `04-编译与工具链` → `03-toolchain-debuggers`（VSCode/桌面应用/调试器/编译原理/LLVM），`05-计算机基础与系统` → `04-computer-systems`，`06-人工智能与数据` → `05-ai-and-data`；57 篇笔记文件名与 H1 标题改为英文，`assets/` 图片目录同步改名并修正图片引用，`索引.md` 与 README 合并为一份中文 `README.md`，站内链接同步更新，笔记总数保持 57；新增 `AGENTS.md` 面向 AI 助手的维护指南
- **probe-rs 收录**（12-10）— `索引.md` 调试器小类在 `RISC-V外部调试.md` 之后新增 `probe-rs解析.md` 一条，计数 56 → 57；`README.md` 同步篇数与调试器主题
- **Arm/RISC-V 笔记分目录**（12-09）— `03-编辑器与IDE/调试器/` 下新建 `Arm/`、`RISC-V/` 两个子目录：`Arm外部调试.md`、`Armv7-M Trace解析.md`、`Armv7-M 指令集解析.md`、`Armv7-M ETM 事件与指令.md` 移入 `Arm/`，`RISC-V外部调试.md` 移入 `RISC-V/`；JTAG、嵌入式 IDE、Codelldb、LLDB、TeleDAP 留在调试器根目录。同步修正笔记间相对链接与 `索引.md` 路径，索引仍为 56 篇
- **Armv7-M 手册内容归并**（12-09）— 不保留独立的「对照审校」与「手册全景」笔记：审校中的寄存器速查与 7 步复核并入 `Arm外部调试.md` §7–§8，手册四部分地图、Part B 背景与调试读法并入 §9；Part A 章节图、A2/A3 上下文与附录 D2/D3/D6–D8 并入 `Armv7-M 指令集解析.md` §9。索引保持 56 篇
- **ETM 事件互链**（12-08）— `Armv7-M Trace解析.md` 的 §7.4 与相关文档、`Armv7-M 指令集解析.md` 的 §8 指向 ETM 事件笔记；`索引.md` 收录并计数 55 → 56；`README.md` 同步篇数与内容主题
- **指令集互链**（12-07）— `Armv7-M Trace解析.md` 与 `Arm外部调试.md` 的相关链接加入指令集笔记；`索引.md` 收录并计数 54 → 55；`README.md` 同步篇数与内容主题
- **trace 互链**（12-06）— `Arm外部调试.md` 末段指向新 trace 笔记；`嵌入式IDE可观测性.md` 文末「相关文档」补 trace 专题一句；`索引.md` 收录新篇并计数 53 → 54；`README.md` 同步篇数与内容主题
- **Arm 外部调试扩充**（12-06）— `Arm外部调试.md` 同步源文档更新：补入 PPB 地址图与 ROM 表（bit[0] 实现位、`MEMTYPE`、软件锁与 DAP 免锁）、`DHCSR` 位表与读副作用、`DCRSR` 的 `REGSEL` 表与 `DebugReturnAddress` 语义、`DFSR`/`DEMCR` 的停机原因与向量捕获、FPB/DWT/`BKPT` 的实现分工，以及 `DBGEN`/`NIDEN`/`C_DEBUGEN` 授权与两级复位；第 6 节对照表扩为 8 项并补 trace 范围与 CTI 信号。入库时清理 `<strong>` 残留、mermaid 非标准属性与外部「上一篇」链接，`索引.md` 描述同步扩充
- **调试器系列互链**（12-05）— `嵌入式IDE可观测性.md` 文末「相关文档」由五篇扩为六篇，阅读顺序补上「AI 接入」一段并加入 TeleDAP；`索引.md` 收录新篇，把该条描述里的「另三篇」订正为「另六篇」，计数 52 → 53；`README.md` 同步篇数与内容主题
- **JTAG 五篇互链**（12-04）— `JTAG调试基础.md` 末尾补上《RISC-V 外部调试》的站内链接；`嵌入式IDE可观测性.md` 文末「相关文档」由四篇扩为五篇，加入 RISC-V 一条；`索引.md` 收录新篇，并把此前少记一篇的计数订正为 52（原写 50，实际 51 条）；`README.md` 同步订正篇数 49 → 52，内容主题补出 JTAG 与 Arm/RISC-V 外部调试
- **JTAG 系列互链**（12-03）— `JTAG调试基础.md` 末尾对《Arm 外部调试》的引用改为站内链接；`嵌入式IDE可观测性.md` 文末「相关文档」由三篇扩为四篇，阅读顺序调整为「扫描链路 → 接入与寻址 → 交互语义 → 引擎实现 → 适配器落地」；`索引.md` 收录新篇，计数 49 → 50
- **调试器四篇交叉引用**（12-02）— `03-编辑器与IDE/调试器/嵌入式IDE可观测性.md` 与同目录三篇互相指认：8 处行内引用分别落在物理层扫描（1.3.6）、读 `R0` 的三段式（2.1.3.3）、断点站点与引用计数（3.2.1）、`ThreadPlan` 守卫（4.1.2）、DAP 部署形态与反向连接（4.4.1）、展开计划的回退阶梯（5.2.2）、插件分层（5.3.5）与异步事件交接（5.5.2）；文末新增「相关文档」小节，给出 `JTAG调试基础.md`、`LLDB解析.md`、`Codelldb解析.md` 的阅读顺序与分工说明。`索引.md` 同步改写调试器小类四条描述，补出四篇「物理链路 → 交互语义 → 引擎实现 → 适配器落地」的层级关系。正文原有论点未作改动
- **嵌入式 IDE 可观测性重排**（12-01）— `03-编辑器与IDE/调试器/嵌入式IDE可观测性.md` 全文按 GFM 规范化：章节标题层级统一、46 张表重建表头与对齐、20 个代码块补语言标识并修正 Python 缩进、列表与嵌套层级修正；清理 `<strong>` 标签、HTML 实体、反斜杠转义、伪加粗与孤立列表符号，修正中文引号方向，裸 URL 改为链接；第 2–7 章顺次改为第 1–6 章，86 处交叉引用随之重写并修正两处原本指错的节引用

### 移除

- **原第 1 章「物理与链路层（信号与帧）」**（12-01）— JTAG 引脚与电气特性、TAP 16 状态机、扫描链拓扑、SWD 时序与帧结构、JTAG/SWD 模式切换等 1693 行内容不再收录；正文汉字 64568 字，其余六章内容无丢失

## 2026-11

### 新增

- **LLVM 代码正确性验证**（11-30）— 并入 `Verification_Guide`：验证层次与目标、功能正确性验证（opt/llc/lli）、调试信息验证（llvm-dwarfdump、debugify）、lit/FileCheck 自动化测试框架与测试目录/检查生成、常用工具选项、最佳实践（基线、CI、Sanitizer、模糊与比较测试）、常见问题排查、公开测试集清单与完整验证工作流；术语表新增「测试与验证术语」，参考资料新增「测试与验证资源」
- **LLVM 编译器分析**（11-21 ~ 11-29）— 从三段式架构初稿与端到端编译流程图起步，逐日补入 LLVM IR 语言参考、优化算法概述、Pass 管理器、InstCombine、GVN、SCCP、DSE、LoopVectorize；并入 `LLVM_Compiler_Analysis` 后，再补 SROA、SLPVectorizer、Inliner、LICM、LoopStrengthReduce 等 Pass，以及优化流水线、汇编/MC 层、TableGen、DWARF 5、源码级调试、术语表与参考资料
- **LLVM 子项目与工具链**（11-29）— 并入 `LLVM_Subsystems_Analysis`：Clang、LLD、MLIR、compiler-rt、BOLT、Polly、OpenMP，以及 libc/libc++/Flang/LTO/ORC 等组件；术语表新增子项目小节，参考资料新增子项目文档索引
- **LLDB 解析**（11-29）— 新增 `03-编辑器与IDE/调试器/LLDB解析.md`：Debugger/Target/Process/Thread 等核心类层次，栈展开、断点管理、DWARF 解析、表达式求值、内存读取、ThreadPlan 六类算法，以及插件系统与设计模式
- **Dart 编程语言**（11-20）— 环境搭建、空安全、类与泛型、异步与生成器、元数据等
- **批量入库 18 篇**（11-09）— 编译原理、Go（基础/进阶/实践/框架实现）、RPC 协议、SSE、高并发&高可用&高性能、网络安全、C 语言经典用例、数据仓库与知识发现、计算机网络、操作系统、jieba 与 SnowNLP、SnowNLP 与 BERT、OpenCV、Transformer 与 Attention、Word2Vec

### 变更

- **仓库结构重排**（11-29）— 由 Logseq 图谱改为「领域 → 小类」两级目录，笔记按 7 个领域、21 个小类重新归档（现为 49 篇）；`[[双链]]` 改为相对 Markdown 链接，图片路径改为 `../../assets/`
- **笔记格式规范化**（11-29）— 1957 处 Logseq 大纲标题还原为 Markdown 标题；131 个表格修正缩进、补齐 56 处缺失分隔行，13 个表格转义竖线；修正标题层级跳跃
- **图片本地化与清理**（11-09、11-18、11-29）— 357 张远程图片（282 + 75）迁入 `assets/<笔记名>/` 并改用相对路径；移除 79 处指向已不存在图片的嵌入
- **索引与 README**（11-18、11-29）— `索引.md` 补入 Go、编译原理、RPC/SSE、Dart、LLVM 等条目；`README.md` 按新目录结构重写

### 移除

- `logseq/`（`config.edn`、`custom.css`、`.recycle`）与空的 `journals/`

## 2026-10

### 新增

- **19 篇笔记**（10-30）— Python（基础、爬虫）、Rust（基础、进阶、示例）、JavaScript（V8 引擎、原型和原型链）、React、Vue、Docker、Linux、软件设计原则与模式、LLVM 详解、Codelldb 解析、VSCode 调试配置、Web Shell、InversifyJS、人工智能实践应用
- **VSCode 解析与嵌入式 IDE 章节**（10-30）— 补入 VSCode 架构、进程模型、IPC、插件与远程开发，以及 JTAG/SWD、GDB Remote 协议、OpenOCD 复位与 Flash 算法、AI 辅助调试等章节
- **索引**（10-30）— `索引.md` 首次按主题汇总全部笔记

### 变更

- 8 个页面的 CDN 图片改为本地资源；`嵌入式IDE可观测性` 第 4、5.1 节图片本地化，硬件断点章节排版统一

### 移除

- 一张未被引用的重复 JTAG 图

## 2026-09

### 新增

- **仓库初始化**（09-30）— VSCode 解析骨架、`gulp构建工具`、`README.md`、日志与本地 `git-commit` skill
- **VSCode 解析系列**（09-30）— IoC/DI、IPC、Event/Emitter、Disposable、Barrier、虚拟 `vscode` 模块、扩展机制、LSP/DAP、Server/CLI、SSH 端口转发、socket 层等
- **其他笔记**（09-30）— Electron、TypeScript、Webpack、Markdown 编辑器、Node.js 事件循环、JavaScript Proxy

### 移除

- 空的 `pages/contents.md`
