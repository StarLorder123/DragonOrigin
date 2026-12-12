# Armv7-M ETM Events and Instructions

《[Armv7-M Trace解析](<armv7-m-trace.md>)》讲了 ETM 的架构与配置流程，这一篇把它和指令清单接起来：**哪些指令、以什么方式触发 ETM 的哪类事件，以及触发之后怎么用**。

先说结论，避免一个常见误解：**ETM 不认识助记符**。它的事件资源只看四样东西——**指令地址、数据地址、架构异常、外部输入**。`LDR` 和 `STR` 在同一个地址上，指令地址比较器分不出来；反过来，同一条 `BL` 既可以被“分支指令地址”命中，也可以被“目标地址”命中，取决于你把比较器配在哪。所以“哪些指令触发 event”要拆成三类来回答：

1. **地址匹配**：任意**被执行**的指令都可以（配它的地址）；
2. **数据匹配**：产生数据访问的加载/存储类指令；
3. **架构事件**：`SVC`/`BKPT`/`UDF`/故障访存/`WFI` 等会引发异常或状态变化的指令。

## 1. ETM 的事件资源与动作

ETM 的事件资源（ETMv3/ETMv4 概念一致，寄存器名不同）分六类：

| 资源 | 匹配什么 | 由什么产生 | 典型动作 |
| --- | --- | --- | --- |
| 指令地址比较器 | **执行到**的指令地址（半字地址） | 任意被执行的指令 | 触发/启停 trace、计数、发事件包 |
| 数据地址比较器 | 加载/存储的**数据地址** | `LDR`/`STR`/`LDM`/`STM`/`PUSH`/`POP`/`LDRD`/`STRD`/`LDREX`/`STREX` 等 | 触发/计数/过滤 |
| 异常事件 | 异常**进入/返回** | `SVC`、`BKPT`、`UDF`、故障访存、FP 异常等 | 触发、记录 |
| 计数器 | 事件次数或周期数 | 任意事件 | 达到 N 后触发/停止 |
| 序列器 | 多个事件的组合状态 | 以上资源的组合 | 复杂触发条件 |
| 外部输入 | 引脚、CTI、DWT `CMPMATCH[N]` | DWT 比较器命中（见 §4） | 触发/启停 |

动作分两类，不要混：

- **trigger**：开始或停止**采集**（trace unit 的启停）；
- **trace enable / viewinst**：决定哪些指令**产生 trace 包**（过滤），不影响采集是否进行。

ETMv3 与 ETMv4 的对应关系（写驱动前先读 ID 寄存器确认版本与资源数量）：

| 能力 | ETMv3.x 家族 | ETMv4 |
| --- | --- | --- |
| 主控 | `ETMCR` | `TRCPRGCTLR` |
| 触发选择 | `ETMTRIGGER` | `TRCVICTLR` 的 trigger 字段 |
| trace 过滤 | `ETMTEEVR`/`ETMTECR1` | `TRCVICTLR`/`TRCVIIECTLR`/`TRCVISSCTLR` |
| 指令地址比较器 | `ETMACVRn`/`ETMACTRn` | `TRCACVRn`/`TRCACATRn` |
| 数据地址比较器 | `ETMDCVRn`/`ETMDCMRn` | 同类（带访问类型） |
| 计数器 | `ETMCNTVR` 等 | `TRCCNTVRn`/`TRCCNTRLDVRn` |
| 序列器 | `ETMSQabEVR` 等 | `TRCSEQEVRn` |
| 事件控制 | — | `TRCEVENTCTL0R`/`1R` |
| 外部输入/输出 | `ETMEXTOUTEVR`、`EXTOUT` | 外部输入事件 + 输出 |

具体字段与偏移随版本变化，本文只到“资源—动作”这一层；配置时以对应 ETM 架构规范和芯片 TRM 为准。

## 2. 指令 → 事件：总表

| 指令类（代表） | 可触发的事件 | 说明 |
| --- | --- | --- |
| `B` / `B<c>` / `BL` / `BLX` / `BX` / `CBZ` / `CBNZ` / `TBB` / `TBH` | **指令地址匹配**（分支指令地址）、**目标地址匹配**（取分支时） | 分支指令被执行才命中（IT 块内条件为假时不执行）；目标地址只有“取”了才执行 |
| `LDR`/`STR`/`LDRB`/`STRB`/`LDRH`/`STRH`/`LDRSB`/`LDRSH`/`LDRD`/`STRD` | **数据地址匹配** | 读/写、访问宽度、对齐影响匹配范围 |
| `LDR` literal（PC 相对常量加载） | **数据地址匹配**（字面量池） | 也可用指令地址匹配该条 `LDR` |
| `LDM`/`LDMDB`/`STM`/`STMDB`/`PUSH`/`POP` | **数据地址匹配**（一次多条） | 一条指令可能命中多个地址；用掩码覆盖栈帧范围 |
| `LDREX`/`STREX`/`LDREXB`/`STREXB`/`LDREXH`/`STREXH` | **数据地址匹配** | `STREX` 失败是数据结果，不是异常 |
| `LDRT`/`STRT`/`LDRBT`/`STRBT`/`LDRHT`/`STRHT` | **数据地址匹配** | 非特权访问，权限故障会走异常 |
| `PLD`/`PLI` | **数据地址匹配**（可能不产生） | 预加载是提示，架构允许忽略，因此不保证命中 |
| `TBB`/`TBH` | **数据地址匹配**（表项读取） | 表读是一次数据访问，之后才是分支 |
| `SVC` | **异常进入**（SVCall，异常号 11） | 同步异常；ETM 记录到 handler 的跳转 |
| `BKPT` | **DebugMonitor 异常**，或**停机** | 若停机调试使能则内核停住，trace 也停 |
| `UDF` | **UsageFault**（UNDEFINED） | 异常进入被记录 |
| 任意 faulting 访存（未对齐、MPU、总线错误） | **MemManage/BusFault/UsageFault 异常** | 精确/非精确故障的时序不同 |
| `SDIV`/`UDIV` | **UsageFault**（除零，若 `CCR.DIV_0_TRP=1`） | 否则返回 0，无异常 |
| `WFI`/`WFE` | **指令地址匹配**；可能伴随睡眠 | 睡眠期间 trace 是否继续取决于时钟/实现 |
| `SEV` | **指令地址匹配** | 唤醒其它核，不改本核控制流 |
| `DMB`/`DSB`/`ISB`/`CSDB`/`SSBB`/`PSSBB` | **指令地址匹配** | 屏障没有独立“事件”，只有执行 |
| `CLREX` | **指令地址匹配** | 清独占监视器，非异常 |
| `CPS`/`MRS`/`MSR` | **指令地址匹配** | 改 PRIMASK/FAULTMASK/CONTROL，不产生 ETM 事件 |
| `IT` + 条件指令 | **指令地址匹配**（仅执行的指令） | 条件为假的指令不命中 |
| `V*`（FP） | 指令/数据地址匹配；**FP 异常**（若使能） | `CPACR` 未打开时是 UsageFault（NOCP）；FP 扩展不存在时是 UNDEFINED |
| `QADD`/`SMLAD` 等 DSP | 指令/数据地址匹配 | 饱和只置 Q 标志，不是异常 |
| `CDP`/`MCR`/`MRC` | 指令地址匹配；**NOCP UsageFault** | 协处理器未使能时异常 |
| `LDC`/`STC` | **数据地址匹配**；NOCP 异常 | 协处理器内存访问 |

这张表可以直接配合《[Armv7-M 指令集解析](<armv7-m-instruction-set.md>)》的 12 类清单使用：先按类别筛出候选指令，再看它落在哪一类事件上。

## 3. 逐类解释

### 3.1 分支与返回：两个不同的“地址”

- 把比较器配在**分支指令的地址**上：这条 `B`/`BL`/`BX` 一执行就命中，**不管分支取没取**。
- 把比较器配在**目标地址**上：只有分支**取了**、目标指令真的执行才命中。
- `BX LR` 在异常返回时携带 `EXC_RETURN` 值，此时它是一次**异常返回**，ETM 会把它按异常返回记录，而不是普通分支。
- `MOV PC, Rm`（`MOV (register)` 的高寄存器形式）和带 PC 的 `LDM`/`POP` 也能改变控制流，但比较器仍然只认地址。

用途：函数入口用“目标地址”，循环回边用“分支指令地址”，调用者定位用“`BL` 指令地址”。

### 3.2 加载/存储：数据地址比较器的主场

- **单寄存器**：`LDR`/`STR` 及各种宽度/符号扩展变体，一次访问一个地址。
- **多寄存器**：`LDM`/`STM`/`PUSH`/`POP` 一条指令访问多个地址，可能产生**多次命中**；想覆盖整个栈帧就配一个范围掩码，而不是只配 SP。
- **双字**：`LDRD`/`STRD` 访问 8 字节，比较器要按对齐后的起始地址配。
- **独占**：`LDREX`/`STREX` 仍然是数据访问，能命中；`STREX` 失败不会产生异常，只是返回 0。
- **字面量**：`LDR literal` 读的是常量池，配数据地址可以观察“某常量被读取”，配指令地址则观察“这条 `LDR` 被执行”。
- **预加载**：`PLD`/`PLI` 是提示，**可能根本不产生数据访问**，所以不能把它们当作可靠触发源。

### 3.3 异常生成：架构事件，不是数据地址

| 指令 | 异常 | 异常号 | 备注 |
| --- | --- | --- | --- |
| `SVC` | SVCall | 11 | 同步，参数在指令里 |
| `BKPT` | DebugMonitor（或停机） | 12 | 停机调试使能时直接进 Debug state |
| `UDF` | UsageFault（UNDEFINED） | 6 | 也可用 `VC_STATERR` 捕获 |
| 故障访存 | MemManage/BusFault/UsageFault | 4/5/6 | 精确故障在指令上，非精确可能延迟 |
| `SDIV`/`UDIV` | UsageFault（除零） | 6 | 由 `CCR.DIV_0_TRP` 控制 |
| `V*` FP 运算 | FP 异常 / UsageFault（NOCP）/ UNDEFINED | 6 | 取决于 CPACR 与 FPSCR 的使能位 |

异常号与向量表见 B1-525。ETM 记录的是“跳到 handler”的控制流；**异常原因要靠 `DFSR`/`HFSR`/`CFSR` 归因**（见《[Arm 外部调试](arm-external-debugging.md)》§5.3）。

### 3.4 休眠、屏障、状态：大多只有“指令地址”

- `WFI`/`WFE` 会让内核进入低功耗；**trace 是否继续取决于实现与时钟**，可能表现为 trace 中断。把比较器挂在 `WFI` 地址上只能证明“执行到了这里”，不能证明“睡了多久”。
- `DMB`/`DSB`/`ISB`/`CSDB`/`SSBB`/`PSSBB` 只有执行语义，没有独立的 ETM 事件；要观察它们只能配指令地址。
- `CPS`/`MRS`/`MSR` 改变 `PRIMASK`/`FAULTMASK`/`BASEPRI`/`CONTROL`，会影响后续指令能否执行，但本身不产生 ETM 事件。
- `CLREX`/`LDREX`/`STREX` 的独占语义也不产生事件，只有数据地址可配。

### 3.5 条件执行与 IT：只有“真的执行”才命中

- `IT` 块内的指令条件为假时**不执行**，指令地址比较器不会命中；这既是坑也是特性（可以用它统计“某条指令实际执行了多少次”）。
- 条件分支未取时，**目标地址不命中**，但分支指令地址命中。
- 32 位指令占两个半字，比较器要配**第一个半字**的地址。

### 3.6 DSP 与 FP：先确认扩展存在

- `QADD`/`SMLAD`/`SSAT` 等 DSP 指令只在 **Armv7E-M** 上存在（见指令清单 §4.11），纯 Armv7-M 上执行是 UNDEFINED，会走异常而不是“正常执行然后命中”。
- FP 指令要先把 `CPACR` 的 CP10/CP11 打开；否则第一条 FP 指令就触发 UsageFault（NOCP）。FP 扩展不存在时则是 UNDEFINED。FP 异常（Invalid/DivByZero/Overflow/Underflow/Inexact）是否产生，还取决于 `FPSCR` 的异常使能位。

## 4. DWT → CMPMATCH → ETM：最实用的一条桥

ETM 自己的比较器数量有限，而 DWT 可以做**数据值匹配**（ETM 的数据比较器主要按地址匹配，是否支持值匹配取决于版本）。DWT 的 `CMPMATCH[N]` 可以直接作为 ETM 的外部输入（C1-749）：

| DWT 配置 | 作用 | 能否喂给 ETM |
| --- | --- | --- |
| `DWT_FUNCTIONn.FUNCTION = 0100`（指令地址匹配） | PC 观察点 → 停机/监视器 | 否（这是 watchpoint 事件） |
| `0101`/`0110`/`0111`（数据读/写/读写） | 数据观察点 → 停机/监视器 | 否 |
| `1000`/`1001`/`1010`/`1011` | **`CMPMATCH[N]` 事件** | **是** |
| `DATAVMATCH=1` + `DATAVADDR0` 链接 | 数据**值**匹配 | 是（配合上面的函数码） |

两个前提：`DWT_CTRL.NOEXTTRIG` 必须为 0（支持 `CMPMATCH`，C1-737），且 `DEMCR.TRCENA=1`。数据值匹配的写法是“一个比较器配地址、另一个比较器配值，用 `DATAVADDR0` 链接”（C1-728 的 LinkAddr），不是把地址和值塞进同一个比较器。

用途：想看“谁把 `0xDEADBEEF` 写进了 `g_state`”，DWT 做值匹配，命中时 `CMPMATCH` 触发 ETM 开始记录，ETM 给出**写这条指令的调用路径**。这是纯 ETM 做不到的。

## 5. 六个可落地的用法

### R1 函数级 trace：看清一个函数怎么被调用

- **事件**：指令地址比较器 = 函数入口地址（`&func & ~1`，半字对齐，bit0 清零）。
- **动作**：trigger start（或 trace enable start）。
- **采集**：优先用 ETB 循环缓冲——**触发前的历史会保留**（缓冲区大小内），所以触发在函数入口也能看到调用它的路径；用 TPIU 流式采集则只能看到触发之后。
- **分析**：解码后按函数/源行聚合；若只想看这个函数，把 trace enable 限制在函数地址范围。
- **注意**：如果函数被内联或优化掉，符号地址与运行时不一致，先看 map/反汇编。

### R2 谁写了这个变量：DWT 值匹配 + ETM 路径

- **事件**：DWT 比较器 A 配 `&g_state`（写、字），比较器 B 配 `0xDEADBEEF`（`DATAVMATCH=1`、`DATAVSIZE=0b10`），`DATAVADDR0=A`；A 的 `FUNCTION` 用 `1010`（写）触发 `CMPMATCH`。
- **动作**：ETM 外部输入 = `CMPMATCH0`，trigger start。
- **采集**：ETB（保留触发前路径）或 TPIU。
- **分析**：从命中点往回看调用链；结合 `DWT_FUNCTION.MATCHED` 确认确实命中过。
- **注意**：值匹配对宽度敏感（字节/半字/字），`DATAVSIZE` 要设对。

### R3 崩溃现场：ETB + HardFault

- **事件**：指令地址比较器 = HardFault handler 入口（向量表 `VTOR + 0x0C` 处取出的地址），或已知的故障指令地址。
- **动作**：trigger stop（冻结 ETB）。
- **采集**：停机后先用 DAP 读 `DFSR`/`HFSR`/`CFSR`/`MMFAR`/`BFAR` 归因，再读 ETB。
- **分析**：ETB 里是崩溃前最后一段执行流；把它和故障状态寄存器对照，能区分“真的执行到故障指令”还是“异常在别处触发”。
- **注意**：`BKPT` 触发的停机与 HardFault 不同；如果开了 `VC_HARDERR` 向量捕获，内核会在 handler 第一条指令前停住。

### R4 中断延迟/处理时长

- **事件**：指令地址比较器 = IRQ handler 入口；ETMv4 打开时间戳（`TRCTSCTLR`）。
- **分析**：异常进入事件到 handler 第一条指令的时间差是**入口开销**；handler 入口到异常返回是**处理时长**。
- **注意**：真正的“中断响应延迟”还需要“中断何时挂起”的外部信息（GPIO 边沿、定时器事件或 ITM 打点），ETM 只能给 handler 侧的时间。

### R5 覆盖率

- **事件**：不设 trigger；trace enable 限定在代码区间，排除库和异常 handler。
- **采集**：长时间运行 + 大缓冲/高速 TPIU。
- **分析**：解码后标记执行过的指令/基本块；注意**被过滤的区间不算“未执行”**。
- **注意**：覆盖率按地址统计，优化后的代码与源码行映射要用 DWARF line table（见《[嵌入式IDE可观测性](../embedded-ide-observability.md)》第 5 章与《[LLVM编译器分析](../../llvm/llvm-compiler-analysis.md)》的 DWARF 5 一节）。

### R6 循环次数/热点

- **事件**：指令地址比较器 = 循环回边（`B`/`CBNZ` 的地址）；ETM 计数器每命中一次加一。
- **动作**：计数到 N 触发 start，或触发 stop。
- **分析**：配合时间戳算每次迭代耗时；或只统计命中次数。
- **注意**：计数的是“执行次数”，不是“迭代次数”——循环展开后地址会变。

## 6. 配置要点清单

1. **地址**：指令地址是半字地址；比较器写 `addr & ~1`。32 位指令配第一个半字。
2. **触发 vs 过滤**：trigger 控制采集启停，trace enable 控制哪些指令出包；两者可以配在不同事件上。
3. **数据比较器**：确认读/写、访问宽度、对齐；多寄存器指令会产生多个地址，必要时用掩码覆盖范围。
4. **ETB vs TPIU**：ETB 有“触发前历史”，适合崩溃/因果分析；TPIU 适合长时间流式与实时分析。
5. **停机调试会打断 trace**：DWT watchpoint 或 `BKPT` 让内核停住时，ETM 也停；要连续 trace 就用 `CMPMATCH` 而不是 halt。
6. **时间基准**：跨 ETM/ITM 对齐要用全局时间戳；ITM 的本地时间戳只在它自己的流内有效。
7. **版本差异**：ETMv3 与 ETMv4 的寄存器名、比较器数量、访问类型支持不同，先读 ID 寄存器。
8. **安全状态**：调试认证关闭时 ETM 可能整体不可用，先确认 `DBGEN`/`NIDEN`。

## 7. 常见坑

- **条件指令没执行却以为会命中**：比较器看的是“执行”，不是“取指”。
- **分支目标配错**：未取分支的目标地址不会执行；想统计“分支次数”要配分支指令地址。
- **多寄存器只配了 SP**：`PUSH`/`POP` 访问的是 `SP-4`、`SP-8` 等地址，不是 SP 本身。
- **`PLD`/`PLI` 当触发源**：提示可能被忽略，事件不保证发生。
- **异常入口地址**：Thumb 函数指针 bit0=1，配比较器前要清掉；handler 入口是向量表里的值。
- **FP 惰性压栈**：异常进入时 FP 上下文可能延后保存（`FPCCR.LSPEN`），会影响异常入口附近的时序判断。
- **优化改变地址**：`-O2` 后循环展开/内联会让原地址失效，触发点要重新用 map 校准。
- **ETM 与 ITM 的 TraceBusID**：两路同时采集时都要非 0 且不同，否则解码器无法区分。

# 相关文档

| 要做的事 | 用哪份材料 |
| --- | --- |
| 查某条指令属于哪类、有没有 16 位形式、异常是什么 | [Armv7-M 指令集解析](<armv7-m-instruction-set.md>) |
| ETM 的架构、压缩、事件资源与配置顺序 | [Armv7-M Trace解析](<armv7-m-trace.md>) §7 |
| 配 TPIU/ETB、抓 trace，或解 ITM/DWT 字节流 | [Armv7-M Trace解析](<armv7-m-trace.md>) §4、§8 |
| 归因异常（`DFSR`/`HFSR`/`CFSR`） | [Arm 外部调试](arm-external-debugging.md) §5.3 |
| 把地址映射到源码行 | [嵌入式IDE可观测性](../embedded-ide-observability.md) 第 5 章；[LLVM编译器分析](../../llvm/llvm-compiler-analysis.md) |
| 指令/章节在全书的位置 | [Armv7-M 指令集解析](<armv7-m-instruction-set.md>) §9 |

如果只记一条：ETM 的事件资源只认地址、数据、异常和外部输入，不认助记符——所以“哪些指令触发事件”永远要回到比较器配在哪个地址上。
