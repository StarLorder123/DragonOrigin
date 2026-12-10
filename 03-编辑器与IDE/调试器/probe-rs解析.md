# probe-rs 解析

## 第一部分 项目与架构

### 第 1 章 项目概览

- 1.1 一句话定位
- 1.2 它解决什么问题
- 1.3 项目形态：一个平台，而不是一个工具
- 1.4 规模与版本
- 1.5 生态位置
- 1.6 演进与现状
- 1.7 本章小结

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
