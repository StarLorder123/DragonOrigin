# RISC-V External Debugging: From JTAG Scan to Flash Programming

调试器发出一次“读寄存器”，JTAG 线上并没有一个叫 `x10` 的地址；烧录工具发出一次“写固件”，RISC-V 调试模块里也没有一个通用的“烧录”命令。两种操作的第一步相同：通过 JTAG 把请求送到 DTM，再借 DMI 读写调试模块（DM）的寄存器。之后才分道：读寄存器要等 hart 和 DM 交出结果；写固件还要等芯片自己的 Flash 控制器完成擦写，并校验写入内容。

> 同系列另有两篇：《[JTAG调试基础](../jtag-debugging-basics.md)》讲扫描层怎么把一串位送进 TAP，《[Arm 外部调试](../arm/arm-external-debugging.md)》讲 Arm 的 DP/AP 怎么把这些位变成总线事务。本篇是同一件事的 RISC-V 版本——DTM/DMI/DM 取代 DP/AP，并且多走一段：把镜像真正送进 Flash。

## 1. 三层地址：同一个数字，可以指向完全不同的对象

```mermaid
flowchart LR
    A[主机调试器<br/>如 OpenOCD] --> B[JTAG 探针]
    B -->|IR / DR 扫描| C[JTAG TAP / DTM]
    C -->|DMI 寄存器读写| D[调试模块 DM]
    D -->|停机 / 抽象命令| E[hart]
    D -->|SBA 若实现| F[SoC 总线]
    E -->|执行访存| F
    F --> G[RAM / Flash 控制器]
```

| 层次 | 寻址对象 | 数字在哪里出现 |
| --- | --- | --- |
| JTAG | TAP 的扫描寄存器，例如 `dtmcs`、`dmi` | IR 指令编码；例如 `0x10` 选择 `dtmcs`，`0x11` 选择 `dmi` |
| DMI | DM 的 32 位寄存器，例如 `dmcontrol`、`dmstatus` | `dmi` 扫描数据的 `address` 字段；第一个 DM 的 `dmcontrol`、`dmstatus` 分别位于 `0x10`、`0x11` |
| hart / SoC | `x10`、目标 RAM、Flash 控制器的 MMIO | `x10` 用抽象命令的 `regno` 选择；总线地址则交给访存机制，例如 SBA 的 `sbaddress*` |

**IR 的 `0x11` 和 DMI 的 `0x11` 恰好同值，但不是同一个地址。** 要读 `dmstatus`，先用前一个 `0x11` 选中 `dmi` 扫描寄存器，再把后一个 `0x11` 装入扫描数据的 `address` 字段。调试器之所以能复用同一条传输链路完成截然不同的动作，正是因为 JTAG 只选择入口，DMI 只读写寄存器，由 DM 对寄存器写入赋予调试语义。[citation](https://docs.riscv.org/reference/debug/_attachments/riscv-debug-specification.pdf)

## 2. 两次 DR 扫描，才拿到一笔 DMI 读的结果

接入目标后，先读 `IDCODE` 确认能访问预期 TAP，再读 `dtmcs` 获取 `version`、DMI 地址位宽 `abits` 和建议的 `Run-Test/Idle` 停留量 `idle`。`IDCODE` 验证的是扫描链路，不说明 hart 是否可调试，也不说明目标是否具备 SBA 或 Program Buffer。选中 `dmi` 后，扫描字段由高到低是 `address`、`data`、`op`，宽度分别是 `abits`、32、2 位。移入的 `op` 表示请求：`0` 是 NOP、`1` 是读、`2` 是写；移出的 `op` 表示状态：`0` 是成功、`2` 是失败、`3` 是忙。[citation](https://github.com/riscv/riscv-debug-spec/blob/main/jtagdtm.adoc)

以读取第一个 DM 的 `dmstatus` 为例：

| 时刻 | 线上在做什么 | 调试器应该怎样解释 |
| --- | --- | --- |
| 第一次 DR 扫描 | 在 `Shift-DR` 移入 `address=0x11, op=read`，到 `Update-DR` 提交请求 | 同时移出的数据**不属于这次读** |
| 两次扫描之间 | 留出 DTM 处理请求的时间，参考 `dtmcs.idle` 安排 `Run-Test/Idle` | `idle` 不是结果已经就绪的保证，仍需检查响应 |
| 第二次 DR 扫描 | `Capture-DR` 捕获响应，`Shift-DR` 移出状态与数据；同时移入 NOP | 只有响应成功时，移出的 `data` 才是本次 `dmstatus` 的值 |

孤立操作可以用 NOP 收尾；连续操作则可在移出旧响应时移入下一条请求，省去单独的收尾扫描。代价是调试器必须记清每个响应对应哪一笔请求。若返回 DMI `busy`，上一笔可能尚在进行，而这次随扫描送入的读写不能当作已经提交。`dtmcs.dmireset` 清除粘滞错误状态，但**不等于取消在途事务，也不是 hart 复位**。对带副作用的写入，不能因为“没收到成功”便认定“没执行过”；恢复链路后，应尽可能先读目标状态，再决定是否重发。[citation](https://github.com/riscv/riscv-debug-spec/blob/main/jtagdtm.adoc)

## 3. 调试实走：停住 hart 0，读出 `x10`，再恢复

每一行表面上只是几次 DMI 读写，实际上都在驱动一个状态转换。关键不在于把请求位写进去，而在于找到负责这个动作的模块，并读取它给出的完成证据。

| 阶段 | 写入或读取什么 | 完成证据 |
| --- | --- | --- |
| 激活并选择 | 置 `dmcontrol.dmactive`，用 hart 选择字段选中 hart 0 | DM 已激活，所选 hart 存在且可用；选择前后不要把其他 hart 的状态混进来 |
| 暂停 | 在 `dmcontrol` 置 `haltreq`；确认暂停后撤掉该请求 | 轮询 `dmstatus.allhalted`，确认所选 hart 已停，而不是仅确认 `dmcontrol` 写成功 |
| 读取 | 写 `command`，发出 **Access Register** 抽象命令：`regno=0x100a`、`transfer=1`、`write=0`，`aarsize` 按实际访问宽度设置 | 等 `abstractcs.busy=0`，确认 `cmderr=0` 后才取 `data0`；64 位结果的高 32 位取自 `data1` |
| 恢复 | 保持 hart 选择一致，在未请求暂停的情况下写 `resumereq` | `dmstatus.allresumeack` 表明恢复请求已获应答；hart 随后仍可能因断点等原因再次停住 |

`regno=0x100a` 是 **Access Register 命令内部**对 `x10` 的编码，并不是 DMI 地址。类似地，写 `command` 得到 DMI 成功，只能证明这笔寄存器访问完成。命令可能仍在执行，也可能因 hart 状态不合适或访问不受支持而留下 `cmderr`。已有错误未清除时，不能把后续一次 `command` 写成功当成新命令真的运行了；应先在命令不忙时读取并处理错误，再按字段规则清除它。[citation](https://docs.riscv.org/reference/debug/_attachments/riscv-debug-specification.pdf)

> **先问“谁在忙”。** DMI `busy` 表示传输层尚不能给出上一笔事务的结果；`abstractcs.busy` 表示 DM 正在运行抽象命令。调试器完全可能通过一笔成功的 DMI 读，读到 `abstractcs.busy=1`。给 JTAG 多留空闲周期能缓解前一种问题，却不能替代对后一种状态的轮询。

## 4. 烧录的前置能力：谁发起那一笔访存？

DMI 读写的是 DM 寄存器，不会自动变成系统内存读写。把固件数据送到 RAM，或向 Flash 控制器发出 MMIO 操作，需要先选择真正发起访存的一方。

| 路径 | 数据如何抵达目标 | 实现条件与代价 |
| --- | --- | --- |
| **System Bus Access（SBA）** | DM 作为片内总线访问发起方。调试器查询 `sbcs` 支持的宽度，设置 `sbaddress*`，通过 `sbdata*` 和读写触发设置发起访问 | SBA 必须已实现且能到达该地址。访问前后看 `sbbusy`，结束时还要检查 `sbbusyerror`、`sberror`。不依赖 hart 执行访存指令，但不能默认与 hart 的缓存视图一致 |
| **Program Buffer** | 把短指令序列写入 `progbuf*`，由抽象命令触发，让 hart 在 Debug Mode 中执行访存 | 取决于 Program Buffer 的实现和容量，也受 hart 的访存上下文影响。适合短序列，不等于拥有足够空间容纳完整 Flash 算法 |

理解两条路径最简单的办法，是比较**对同一个 RAM 地址写一个字**：用 SBA 时，由 DM 发起总线事务；用 Program Buffer 时，由 hart 实际执行存储指令。即使两次操作都成功，地址解释、权限和缓存可见性也不必相同。尤其是通过 SBA 把代码写入 RAM、随后让 hart 执行时，不能只凭调试器回读正确就认定 hart 的取指一定能看到新内容；要按目标平台要求处理可见性。[citation](https://docs.riscv.org/reference/debug/_attachments/riscv-debug-specification.pdf)

## 5. 烧录实走：把镜像送入 Flash，而不只是送到 RAM

**RISC-V 调试规范没有通用的 Flash 擦除、编程命令。** Flash 控制器如何解锁、按什么粒度擦除、一次允许写多少数据、怎样报告失败，均由 SoC 决定。下表以片内 Flash 为例，说明工具链怎样把通用调试动作组合成芯片专用的烧录过程；它不是某一具体型号的寄存器序列。

| 阶段 | 调试链路承担的动作 | 必须另外确认的事 |
| --- | --- | --- |
| 解析镜像与保护范围 | 将镜像的可加载数据映射到实际 Flash bank，换算覆盖的扇区范围 | **先于擦除**确认同一扇区是否含配置、引导信息等需保留的数据。镜像只占一部分扇区，不代表只会擦掉这部分 |
| 擦除 | 由主机经可达的 MMIO 路径驱动控制器，或让目标端算法发出擦除命令 | 等 Flash 控制器退出忙状态，并检查擦除错误；DMI 或 SBA 成功不能替代这个检查 |
| 供数与编程 | 按要求向控制器供数，或将固件块装入 RAM 缓冲区，传入目的地址、源地址和长度，让 RAM 中的算法执行 | RAM 装载成功只说明数据已到中转站。必须另行取得算法结果或控制器状态，确认这一块已编程 |
| 校验与启动 | 对实际 Flash 范围回读比对，或使用驱动提供的校验方法；确认后再按需要恢复保护、复位或启动 | **写入校验和启动验证是两件事。** 前者核对内容，后者还依赖启动地址、分区选择和板级启动配置 |

以 OpenOCD 为例，`flash write_image` 根据镜像段地址选择已配置的 Flash bank，实际擦写由相应驱动完成；`flash verify_image` 在驱动提供专用校验方式时可以使用该方式。这一层区分了“镜像应该写到哪里”和“这个芯片具体怎样擦写”。尤其要注意：选择自动擦除时，镜像段之外的同扇区数据也可能被擦除，不能把镜像的字节范围当成擦除范围。 [OpenOCD Flash Commands](https://openocd.org/doc/html/Flash-Commands.html)

**两种实现的主要代价不同。** 主机逐笔访问控制器时，每次发命令、供数、读状态都可能带来 JTAG/DMI 往返，优点是主机能直接观察控制器操作。RAM 算法仍要通过调试链路搬运代码和数据，却可把频繁的寄存器访问与轮询留给 hart 在本地完成。它用目标 RAM、执行上下文和可靠的完成通知，换取更少的主机往返。选择哪一种，取决于 Flash 驱动、片内互连、可用 RAM，以及编程期间 hart 可从哪里安全执行。

## 6. 排障：沿着完成证据走，不要先重擦

假设工具报告烧录成功，复位后却仍运行旧程序。**先做只读核验：回读实际编程地址，并检查它是否就是复位后使用的启动位置。** 若内容匹配，应先查启动映射或分区选择，而不是再擦一遍。若回读失败或内容不符，再按发生失败的阶段定位：JTAG 是否有可用响应；DMI 是否成功；抽象命令或 SBA 是否报告错误；Flash 控制器是否真的完成编程。每一层都可能给出“成功”，但只有读对了层、对上了地址，那个成功才足以支持下一步判断。
