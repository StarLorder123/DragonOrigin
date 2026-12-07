# Arm 外部调试：从 JTAG / SWD 到 DP、AP 与 Cortex-M 内核

调试器要暂停一个 Cortex-M 内核，首先送出的不是一条“暂停”命令，而是一连串对调试接口寄存器的访问。**DP 接收请求并选择 AP，MEM-AP 把寄存器访问变成片上总线事务，Cortex-M 的内核调试逻辑才真正执行停机和寄存器传输。** 这条链上每一层都有自己的完成条件：探针收到了响应，不等于总线写入成功；总线写入成功，不等于内核接受了这条命令；内核接受了命令，也不等于它已经进入 Debug state。Armv7-M 还在总线访问之上加了一层授权——`DBGEN`、`NIDEN` 与 `DHCSR.C_DEBUGEN` 决定同样的写入到底有没有效果。

以下以 **Arm ADIv5 的 DP/AP 模型和 Cortex-M4 的停机调试**为例。接入层并列说明 JTAG 与 SWD，后半段用“暂停内核、读出 `R0`、恢复执行”走完整条链路。内核侧的寄存器定义、地址与行为取自 **Armv7-M 架构参考手册（ARM DDI 0403E.e）第 C1 章“Armv7-M Debug”（C1-682–C1-761）及附录 D1、D4**，文中用“C1-700”这类页码标注出处；DP/AP 的线协议细节仍以 ADIv5 为准。ADIv6 的 AP 寻址不同，Cortex-A/R 的内核控制接口也不能照搬这里的 Cortex-M 寄存器。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21) [citation](https://documentation-service.arm.com/static/5fce431be167456a35b36ade)

## 1. DAP 不是一个寄存器：先区分 DP、AP 和目标地址

```mermaid
flowchart LR
    A[主机调试器] --> B[调试探针]
    B -->|JTAG 或 SWD| C[DP：接入 / 选择 / 状态]
    subgraph DAP[片上 Debug Access Port]
        C --> D[MEM-AP：发起总线访问]
        C --> E[其他 AP：取决于 SoC]
    end
    D --> F[片上互连]
    F --> G[Cortex-M 调试寄存器]
    F --> H[可达的 RAM / 外设]
    G --> I[内核：停机 / 寄存器传输 / 恢复]
```

这里的 **DAP（Debug Access Port）** 是片上的调试接入子系统，由 DP（Debug Port）和一个或多个 AP（Access Port）组成，不是主机侧探针，也不是编辑器使用的 Debug Adapter Protocol。Armv7-M 把这个 DAP 定义为 ADIv5 的一个实现（C1.2，C1-686）：DP 提供外部接入，并处理选路、状态与电源握手；AP 决定请求如何进入片内资源。MEM-AP 是能发起内存映射访问的一类 AP，具体连接哪条总线、能访问哪些资源，由 SoC 决定。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

**Cortex-M 的调试资源全部落在 PPB（Private Peripheral Bus，`0xE0000000`–`0xE00FFFFF`）里**，这是后面所有地址的前提。除 SCS 内共享的寄存器外，每个调试组件占一个固定 4 KB 块（C1.1 表 C1-1，C1-683）：

| 目标侧资源 | PPB 地址 | 作用 |
| --- | --- | --- |
| ITM | `0xE0000000`–`0xE0000FFF` | 软件事件与时间戳 trace 源 |
| DWT | `0xE0001000`–`0xE0001FFF` | 观察点、PC 采样、性能计数 |
| FPB | `0xE0002000`–`0xE0002FFF` | 硬件断点与 Flash 补丁 |
| SCS（含 SCB） | `0xE000E000`–`0xE000EFFF` | `DFSR` 等状态、NVIC、SysTick |
| DCB | `0xE000EDF0`–`0xE000EEFF` | `DHCSR`、`DCRSR`、`DCRDR`、`DEMCR` |
| TPIU | `0xE0040000`–`0xE0040FFF` | trace 出口（并行口 / SWO） |
| ETM | `0xE0041000`–`0xE0041FFF` | 指令 trace |
| ROM 表 | `0xE00FF000`–`0xE00FFFFF` | 调试组件发现 |

| 寻址层次 | 正在选择什么 | 例子 |
| --- | --- | --- |
| 外部链路 | 这是一次 DP 访问还是 AP 访问 | JTAG 用 IR 选择 `DPACC` / `APACC`；SWD 请求头用 `APnDP` 区分 |
| DP/AP 寄存器 | 哪个 AP、哪个 AP 寄存器 | ADIv5 的 `SELECT.APSEL` 选 AP，`APBANKSEL` 与请求中的 `A[3:2]` 合成 AP 寄存器地址 |
| 目标总线 | MEM-AP 要访问哪个地址 | 写 `TAR=0xE000EDF0`，再通过 `DRW` 访问 Cortex-M 的 `DHCSR` |
| 内核寄存器 | 要从内核寄存器文件取哪一项 | 向 `DCRSR` 写入 `REGSEL=0`，选择 `R0` |

**AP 编号不是核心编号，AP 寄存器地址也不是目标内存地址。** `DRW` 的 AP 寄存器偏移是 `0x0C`；对它做 AP 读写，才会用 `TAR` 中的目标地址发起访存。多核 SoC 可能通过同一个 MEM-AP 到达多个调试组件，也可能用不同 AP 接入不同总线。不能只凭 `APSEL=0` 就断定选中了“核心 0”。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

## 2. 从探针接入到找对 MEM-AP

在 JTAG 接入下，先确认 TAP 和扫描链，读取 `IDCODE`；在 SWD 接入下，按目标要求进入 SWD 状态并读取 `DPIDR`。随后通过 DP 的 `CTRL/STAT` 请求调试域和系统域上电，按目标实现等待相应的 `CDBGPWRUPACK`、`CSYSPWRUPACK`。**能读到接口标识，只证明外部入口有响应**；它不能证明片内总线已经可用，更不能证明调试权限已经开放。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

接下来按板级配置或目标拓扑找到 MEM-AP。可以先选 AP、读其 `IDR` 确认类型，再结合 `BASE` 和 CoreSight ROM Table 查找调试组件。**对 Armv7-M 来说这张 ROM 表不是可选项**：架构规定它位于 `0xE00FF000`，条目里的地址偏移全为负数，以 `0x00000000` 作为表尾标记，而每个条目的 bit[0] 直接表示对应组件是否真的实现（C1.2.2，C1-686）。因此“表里有一条 DWT 条目”和“这颗芯片有 DWT”是两件事：条目存在但 bit[0]=0，读它的寄存器只会得到没有意义的值。`0xFCC` 处的 `MEMTYPE` 条目（值 `0x00000001`）另有含义：它声明除表内条目外，同一 32 位地址空间里还有资源可被 DAP 访问。

ROM 表按偏移依次给出 SCS、DWT、FPB、ITM、TPIU、ETM 六项，读一遍就能知道该芯片实现了哪些调试组件；`PID`/`CID` 寄存器则用于在通用 CoreSight 拓扑中识别组件类型（附录 D1，D1-766）。若组件实现了 CoreSight 软件锁，处理器侧写入前要先解锁，但 **DAP 侧访问不受这把锁限制**（D1-766）——这也是为什么“软件里写不进去、调试器能写进去”。

例如在 ADIv5 中读某个 AP 的 `IDR`（偏移 `0xFC`），先写 `SELECT` 选中该 AP 并设 `APBANKSEL=0xF`，再以 `A[3:2]=0b11` 发起 AP 读。若下一步要访问 `DRW`（偏移 `0x0C`），低位编码还是 `0b11`，却要先切回 bank `0x0`。**漏写 bank 选择时，链路可能仍然返回成功，只是读到了另一个寄存器。**[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

## 3. 一次 AP 读怎样返回：JTAG 与 SWD 的流水线不同

| 接入方式 | 怎样发起访问 | 怎样收回结果 |
| --- | --- | --- |
| **JTAG-DP** | 用 IR 选 `DPACC` 或 `APACC`。DR 扫描移入 `RnW`、`A[3:2]` 和 32 位数据，在 `Update-DR` 提交 | 后续相应的 DR 扫描在 `Capture-DR` 捕获前一笔访问的响应。孤立 AP 读可以用一次 `DPACC` 的 `RDBUFF` 读作收尾扫描；看的是**这次扫描移出的上一笔响应**。完成一批访问后检查 DP 的粘滞错误状态 |
| **SW-DP** | SWD 请求头直接携带 `APnDP`、`RnW`、`A[3:2]`，并根据 ACK 完成本次线路传输 | **AP 读是 posted read**：第一次 AP 读带回的不是刚发起那笔的结果。下一次 AP 读可交付上一笔的值，同时发起新读取；最后一笔用 DP `RDBUFF` 取回。孤立的 AP 读就是“一次 AP 读，再读 `RDBUFF`” |

两者都需要给请求和返回配对，但不能共用一张位级时序图：**JTAG-DP 是扫描层的请求与响应错一拍；SW-DP 的 AP 读则是在 SWD 请求之上延后交付 AP 数据。** 调试器通常把它们包装成同步的 `read_ap()`，但实现批量读、重试或检查探针日志时，必须知道哪笔结果已经收回、哪笔还在途中。遇到 `WAIT` 时按对应传输规则等待并重试；遇到故障则检查 `CTRL/STAT` 的粘滞状态，再按 DP 类型清除错误。不要把 SWD 的 `FAULT` 处理逐位套到 JTAG，也不要在错误状态未处理时盲目重发有副作用的写入。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

## 4. 一个 MEM-AP 读如何变成片上总线读

以读取 `DHCSR` 为例，下面是调试器看到的**逻辑顺序**；每次 DP/AP 访问在物理线上仍需按上一节收发请求与结果。

1. **设置 `CSW`。** 选择目标支持的 32 位访问宽度。单次读取可以不启用地址自增，并应正确设置该 AP 所需的访问属性。**宽度只能是 32 位**：PPB 上的调试寄存器只保证字访问，字节和半字访问是 UNPREDICTABLE（C1.2.1，C1-686），哪怕主机侧 API 允许按 8 位读。

2. **写 `TAR`。** 把 Cortex-M4 的 `DHCSR` 地址 `0xE000EDF0` 写到 `TAR`。这一步只是告诉 MEM-AP 访问哪里，还没有读到 `DHCSR`。

3. **读 `DRW`。** MEM-AP 以 `TAR` 指定的地址发起总线读，调试器再按接入方式收回这次 AP 读的结果。

4. **核对完成条件。** 检查传输响应和 DP 粘滞错误，再解释返回的 `DHCSR` 位。反过来写目标时，应先让排队写入完成并检查错误，再把目标寄存器的状态作为命令是否生效的证据。

批量读取 RAM 时，调试器可配置 `CSW.AddrInc`，连续访问 `DRW` 来减少重复设置 `TAR` 的成本，并用流水线减少回收响应的开销。软件仍需处理实现的地址自增边界，跨界时显式重装 `TAR`。**MEM-AP 读到的是调试侧总线视图，不是内核的一致性快照**：即使内核已停住，其他总线主设备仍可能改写内存；读取某些 MMIO 也可能触发读清等副作用。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21) [citation](https://booksite.elsevier.com/9780124080829/downloads/APP-07.pdf)

## 5. 调试实走：暂停 Cortex-M4，读取 `R0`，再恢复

这一节所有的“读写 `DHCSR`、`DCRSR`、`DCRDR`”，底下都是上一节的 `CSW` / `TAR` / `DRW` + DP/AP 传输。下面用单个已选定的 Cortex-M4 调试上下文，说明哪个寄存器发出请求，哪个状态才证明请求完成。

| 阶段 | 目标侧读写 | 完成证据 |
| --- | --- | --- |
| 暂停 | 写 `DHCSR`（`0xE000EDF0`），高半字写 `DBGKEY=0xA05F`，置 `C_DEBUGEN=1`、`C_HALT=1`；同一次写入必须把 `C_MASKINTS` 清 0（`C_STEP` 也应保持 0） | 轮询 `DHCSR.S_HALT=1`。成功写入控制位不是“已经停住”的证据；`C_DEBUGEN` 由 0 改 1 的同一次写入若把 `C_MASKINTS` 置 1，行为 UNPREDICTABLE（C1.6.2，C1-703） |
| 发起 `R0` 读取 | 在 Debug state 下写 `DCRSR`（`0xE000EDF4`），设 `REGSEL=0` 和 `REGWnR=0`。写 `DCRSR` 会同时把 `S_REGRDY` 清 0 | 轮询 `DHCSR.S_REGRDY=1`，确认内核寄存器传输已完成 |
| 收回 `R0` | 读 `DCRDR`（`0xE000EDF8`），再收回对应 AP 读的结果 | `DCRDR` 是目标侧结果寄存器；DP `RDBUFF` 是链路侧的结果回收手段，两者不是一回事 |
| 恢复 | 带 `DBGKEY` 写 `DHCSR`，保持 `C_DEBUGEN=1`，清 `C_HALT`，普通继续时不请求单步 | 读回 `S_HALT=0` 才算真的恢复。若读回 `C_HALT` 与 `S_HALT` 同时为 1，说明内核因**新的**调试事件重新进入了 Debug state，而不是“还没恢复”（C1.5.4，C1-698） |

如果改为**写 `R0`**，顺序反过来：先把值写入 `DCRDR`，再写 `DCRSR` 选择 `R0` 并置 `REGWnR=1`，最后等 `S_REGRDY=1`。关键是把“数据放到哪里”和“何时启动内核侧传输”分开。断点和单步也沿同样的链路配置，但动作由内核调试逻辑及对应组件实现：例如停机单步由 `DHCSR.C_STEP` 控制，硬件指令断点由已实现的 FPB 提供，软件断点由 `BKPT` 指令实现，数据观察点由具备相应功能的 DWT 提供；它们不是 DP 的专用命令。[citation](https://www.st.com/resource/en/programming_manual/pm0214-stm32-cortexm4-mcus-and-mpus-programming-manual-stmicroelectronics.pdf) [citation](https://documentation-service.arm.com/static/5fce431be167456a35b36ade)

### 5.1 `DHCSR` 的控制位有前置条件，状态位有读副作用

把 `DHCSR` 当成“写命令、读状态”的普通寄存器是这一节最容易犯的错。它的位分布如下（C1.6.2，C1-700–C1-703）：

| 位 | 名称 | 类型 | 关键约束 |
| --- | --- | --- | --- |
| [31:16] | `DBGKEY` | 写 | 必须写 `0xA05F`，否则整次写被忽略 |
| [25] | `S_RESET_ST` | 读 | 自上次读 `DHCSR` 以来是否复位过；**读即清 0** |
| [24] | `S_RETIRE_ST` | 读 | 自上次读以来是否退休过指令；**读即清 0**，上电/本地复位后为 UNKNOWN |
| [19] | `S_LOCKUP` | 读 | 是否因不可恢复异常锁定；只有 DAP 能读到 1，进入 Debug state 时清 0 |
| [18] | `S_SLEEP` | 读 | 是否睡眠；要取得控制需写 `C_HALT=1`，或等中断唤醒 |
| [17] | `S_HALT` | 读 | 是否处于 Debug state |
| [16] | `S_REGRDY` | 读 | `DCRDR` 传输完成标志；只在 Debug state 下有效，否则 UNKNOWN |
| [5] | `C_SNAPSTALL` | 读写 | 允许不精确进入 Debug state；写 1 会使内存系统状态 UNPREDICTABLE，调试器一旦用过就必须在离开 Debug state 前复位芯片 |
| [3] | `C_MASKINTS` | 读写 | 屏蔽 PendSV、SysTick 与可配置外部中断；改它要求写前 `C_HALT=1`，且同一次写也写 `C_HALT=1`。**不能同一次写里既清 `C_HALT` 又改它** |
| [2] | `C_STEP` | 读写 | 单步；在非 Debug state 且 `C_DEBUGEN=1` 时改它是 UNPREDICTABLE |
| [1] | `C_HALT` | 读写 | 写 1 停机；写 0 离开 Debug state |
| [0] | `C_DEBUGEN` | 读写 | 使能停机调试。**只能在 DAP 侧写，软件写入被忽略**；由 0 改 1 时必须同时写 `C_MASKINTS=0` |

**`DHCSR` 不是只读的状态寄存器。** 调试器每轮询一次 `S_HALT`，就顺带清掉 `S_RESET_ST` 和 `S_RETIRE_ST`。于是“刚才是不是复位过”“内核有没有在跑”这类判断，必须一次读出整个 32 位字再解码，不能先轮询 `S_HALT` 若干次再去读。同理，`S_REGRDY` 在非 Debug state 下是 UNKNOWN——恢复执行之后拿它做握手，读到的值不保证有意义，判断“是否停住”只能看 `S_HALT`。

还有两个实践含义。其一，`C_DEBUGEN` 是 DAP 专属位，软件没法靠写 `DHCSR` 给自己开停机调试；`C_DEBUGEN=0` 时其余控制位被忽略、读回 UNKNOWN。其二，`C_MASKINTS` 与 `C_HALT` 的耦合要求“先置 `C_MASKINTS`、再清 `C_HALT`”分两次写，否则那一次写的效果是 UNPREDICTABLE（C1.6.2，C1-702）。停机单步时若置了 `C_MASKINTS`，PendSV/SysTick/可配置中断不会被取，但 NMI 不受影响（C1.5.1，C1-695）。

### 5.2 `DCRSR` 能选的不止 `R0`

`DCRSR` 的 `REGSEL` 覆盖通用寄存器、特殊寄存器与浮点寄存器（C1.6.3，C1-703–C1-704）：

| `REGSEL` | 目标 |
| --- | --- |
| `0x00`–`0x0C` | `R0`–`R12` |
| `0x0D` | 当前 SP（Handler 模式下即 MSP） |
| `0x0E` | `LR` |
| `0x0F` | `DebugReturnAddress` |
| `0x10` | `xPSR` |
| `0x11` / `0x12` | MSP / PSP |
| `0x14` | `CONTROL[31:24]`、`FAULTMASK[23:16]`、`BASEPRI[15:8]`、`PRIMASK[7:0]` |
| `0x21` | `FPSCR` |
| `0x40`–`0x5F` | `S0`–`S31` |

`DCRSR` 是只写寄存器，且只在 Debug state 下可访问；写入本身就启动传输。`REGSEL=0x0F` 的 `DebugReturnAddress` 是“离开 Debug state 后执行的第一条指令地址”，语义有两套：断点事件给出**被断住的那条指令地址**，其余事件（包括 PC 匹配观察点）给出**触发事件之后第一条尚未执行的指令地址**，其 bit[0] 为 RAZ/SBZ（C1.6.3，C1-703–C1-704）。这个差别决定了“继续”到底是重执行还是跳过。

写回寄存器时还有三条约束（C1.6.4，C1-705–C1-706）：`xPSR` 的所有位都能通过 `DCRDR` 写，与 `MSR`/`MRS` 的部分位 RAZ/忽略不同；调试器可以改 `EPSR.IT` 与 `EPSR.ICI`，但必须与将要执行的指令、与 `DebugReturnAddress` 保持一致，否则离开 Debug state 后执行 UNPREDICTABLE；`IPSR` 的异常号字段必须保持原值。另外，`DCRDR` 单独使用时是调试器与目标侧调试代理之间的消息通道，架构不为它定义任何握手（C1.6.4，C1-704）。

### 5.3 停机原因是 `DFSR` 和 `DEMCR` 说的

只看到 `S_HALT=1` 并不知道为什么停。停机原因记在 `DFSR`（`0xE000ED30`，属 SCB）里（C1.6.1，C1-699–C1-700）：

| 位 | 名称 | 含义 |
| --- | --- | --- |
| [4] | `EXTERNAL` | 外部调试请求（如 `EDBGRQ`、CTI 触发） |
| [3] | `VCATCH` | 向量捕获命中 |
| [2] | `DWTTRAP` | DWT 观察点（含 PC 匹配） |
| [1] | `BKPT` | `BKPT` 指令或 FPB 断点 |
| [0] | `HALTED` | `C_HALT`/`C_STEP` 或监视器单步 |

这些位是**写 1 清零**，而事件被忽略或导致 lockup 时这些位是否更新由实现定义。实践上调试器应在每次恢复前清零 `DFSR`，否则下一次停机读到的可能是上一次遗留的原因；被单步执行的那条指令读 `DFSR.HALTED` 会得到 UNKNOWN。

`DEMCR`（`0xE000EDFC`）是另一半拼图（C1.6.5，C1-706–C1-708）：

| 位 | 名称 | 含义 |
| --- | --- | --- |
| [24] | `TRCENA` | DWT 与 ITM 的全局使能；为 0 时两者寄存器读回 UNKNOWN |
| [19] | `MON_REQ` | 监视器信号量，处理器不使用，语义由监视器软件定义 |
| [18] / [17] / [16] | `MON_STEP` / `MON_PEND` / `MON_EN` | 监视器单步、挂起、使能；`C_DEBUGEN=1` 时 `MON_EN` 被忽略 |
| [10]–[4] | `VC_HARDERR`、`VC_INTERR`、`VC_BUSERR`、`VC_STATERR`、`VC_CHKERR`、`VC_NOCPERR`、`VC_MMERR` | 各类故障的向量捕获 |
| [0] | `VC_CORERESET` | 复位向量捕获 |

向量捕获要同时满足四个条件才会停：`C_DEBUGEN=1`、对应的故障状态位为 1、对应的 `VC_*` 为 1、异常确实被取走。命中时处理器在**异常处理器的第一条指令**上停下，不先执行该处理器的任何指令（C1.5.2，C1-697）。所有 `VC_*` 位在 `C_DEBUGEN=0` 时都被忽略，所以“设了 `VC_HARDERR` 却没停”先查 `C_DEBUGEN`。

有了这两个寄存器，才能把“停下来了”翻译成“因为什么停下来”：内部停机请求、断点、观察点、向量捕获、外部请求这五类事件对应 `DFSR` 的五个位（表 C1-8，C1-695）。同时也要知道事件的升级路径：停机调试使能时进 Debug state；停机调试关闭而监视器使能且优先级足够时进 DebugMonitor 异常；两者都关闭时，断点类事件升级为 HardFault，观察点和外部请求被忽略；在 NMI 或 HardFault 处理器里再触发断点则直接 lockup（C1.5，C1-694）。`S_LOCKUP` 只能由 DAP 读到 1，正好用来区分“内核卡死”和“内核停机”。

### 5.4 断点、观察点、单步不是同一层实现

**软件断点**是 `BKPT` 指令：调试器把目标指令换成 `BKPT #imm8`，`imm8` 由调试器自用，硬件忽略。它不需要任何调试组件，但要改写目标内存，因此对 Flash 中的代码无效，也改变代码校验和。

**硬件指令断点**由 FPB 提供（C1.11，C1-755–C1-761），两个版本的粒度不同：FPB v1 只在 Code 区（前 0.5 GB）按字粒度比较，通过 `FP_COMPn.REPLACE` 选择命中低半字、高半字还是两者；FPB v2 按半字粒度、覆盖全部 4 GB 地址空间。版本由 `FP_CTRL.REV` 给出，比较器数量由 `FP_CTRL.NUM_CODE`、`NUM_LIT` 给出（最多 127 个指令地址比较器 + 15 个字面量比较器）。三个易错点：任何一次写 `FP_CTRL` 都必须置 `KEY=1`，否则写入被忽略；`FP_CTRL.ENABLE` 与每个 `FP_COMPn.ENABLE` 必须同时为 1；`FP_REMAP` 的 remap 目标被限制在 SRAM 区 `0x20000000`–`0x3FFFFFFF`，`RMPSPT=0` 表示只支持断点、不支持重映射。另外，32 位指令只命中第二个半字时是否产生调试事件是 UNPREDICTABLE，MPU 检查的是原始地址而不是 remap 后的地址。

**数据观察点**由 DWT 的比较器提供（C1.8，C1-719–C1-731）。`DWT_CTRL.NUMCOMP` 给出比较器数量（0–15），`DWT_FUNCTIONn` 的 `FUNCTION` 字段决定动作：`0100` 是指令地址（PC）观察点，`0101`/`0110`/`0111` 分别是数据读/写/读写观察点，`0001`–`0011`、`11xx` 等组合则产生数据 trace 包。地址比较可以用 `DWT_MASKn` 做范围匹配，数据值比较不能。`DWT_FUNCTIONn.MATCHED`（bit[24]）记录“自上次读该寄存器以来是否匹配过”，读即清零，可以用来做轮询式观察。**观察点是异步事件**，按中断方式处理，因此停机时 `DebugReturnAddress` 落在触发访问之后的第一条未执行指令上（具体是哪条由实现决定）——这与 `BKPT` 断点“停在被断指令地址”的语义不同。`DWT_PCSR` 可以非侵入地采样 PC，但它返回 `0xFFFFFFFF` 并不等于“内核已停机”（Debug state 下确实如此，但权限不足时也是这个值），判断停机只能用 `DHCSR.S_HALT`（C1.8.5，C1-736）。

**单步**由 `DHCSR.C_STEP` 控制，一次单步最多取一次异常入口（只有一次压栈），完成后置 `DFSR.HALTED` 并回到 Debug state（C1.5.1，C1-695）。注意步事件是“在被单步指令的下一条指令上生效”，所以它与其它异常/调试事件的优先级关系是相对下一条指令而言的（C1.5.3，C1-698）。

### 5.5 复位、认证与权限：为什么“写了却没停”

同样的 `DHCSR` 写入，在不同授权状态下结果不同（C1.3.1，C1-688）：

| `DBGEN` | `DHCSR.S_HALT` | 停机调试 |
| --- | --- | --- |
| LOW | 0 | 禁止；写入控制位无效果，`C_HALT`/`C_STEP`/`C_MASKINTS`/`C_SNAPSTALL` 视同 0 |
| LOW | 1 | 允许（已经在 Debug state 里） |
| HIGH | X | 允许 |

`NIDEN` 控制非侵入调试（ITM/DWT/ETM 的 trace 通路）。`NIDEN` 为低且处理器未停机时，DWT 必须关闭、`DWT_PCSR` 读回 `0xFFFFFFFF`、计数器不计数（C1.3，C1-691）。DAP 侧的访问权限也随授权变化：`DBGEN` 无效且未停机时，除 PPB 与 `Vendor_SYS` 外的内存一律不可访问；`Vendor_SYS`（`0xE1000000` 以上）只在非侵入调试使能时可读写；PPB 内只有 CoreSight ID/锁寄存器、ITM、DWT、ROM 表有明确放行规则（TPIU/ETM 为实现定义），其余全部拒绝（表 C1-6、C1-7，C1-689–C1-690）。**所以“能读到 `DPIDR`、也能写 `DHCSR`，但 `S_HALT` 一直是 0”完全可能是授权问题，而不是时序问题。** 有些实现还给 AP 加了 `DEVICEEN` 端口，进一步门控 AP 访问。

复位有两级，调试含义不同（C1.4，C1-693）：本地复位会把处理器**带出** Debug state，但不复位调试逻辑，因此 `C_DEBUGEN` 保持、`C_HALT` 变 0；上电复位会把 `C_DEBUGEN` 清零。要让内核在复位释放后立刻停住，必须同时置 `C_DEBUGEN=1` 和 `DEMCR.VC_CORERESET=1`，处理器离开复位时会把 `C_HALT` 置 1（C1.4.1，C1-693）。架构**不保证**能调试上电复位，也不提供区分上电复位与本地复位的手段——这是“为什么第一次连上时抓不到 reset”的架构原因，不是探针的问题。

最后一条实践警告来自架构本身：通过 DAP 访问可以在软件运行时改系统控制和配置字段，架构对这种并发更新不提供任何保证，甚至可能比 UNPREDICTABLE 更糟；Arm 明确建议调试器不要在软件运行时做 MPU 或 FPB 地址重映射（C1.2，C1-686）。

## 6. 对照 RISC-V：能类比的是什么，不能类比的是什么？

> 同系列另有两篇：《[JTAG调试基础](JTAG调试基础.md)》从 TAP 扫描、IR/DR 位序讲到读 `R0` 的链路分层；《[RISC-V 外部调试](RISC-V外部调试.md)》是同一层的另一种走法，本篇第 6 节与它逐项对照。

| 要解决的问题 | RISC-V 外部调试 | Arm ADIv5 + Cortex-M4 |
| --- | --- | --- |
| 把外部请求送进芯片 | JTAG DTM 将扫描转换成 DMI 事务 | JTAG-DP 或 SW-DP 接收 DP/AP 访问 |
| 访问片上地址 | 例如 DM 的 SBA（若实现），或借 hart 执行访存 | MEM-AP 经 `CSW`、`TAR`、`DRW` 发起总线访问 |
| 调试是否被授权 | `dmcontrol.dmactive`、`dmstatus.authenticated` | `DBGEN` / `NIDEN` + `DHCSR.C_DEBUGEN`（只能由 DAP 写） |
| 让核心停下 | 对 DM 写 `dmcontrol.haltreq`，看 `dmstatus.allhalted` | 通过 MEM-AP 写核心的 `DHCSR`，看 `S_HALT` |
| 知道为什么停下 | `dcsr.cause` 的停机原因 + `abstractcs.cmderr` 的抽象命令错误码 | `DFSR` 五个粘滞位（写 1 清零）+ `DEMCR` 的向量捕获 |
| 读通用寄存器 | DM 的 `command` 发起抽象命令，查 `abstractcs`，再取 `data0` 等 | 写核心的 `DCRSR`，看 `S_REGRDY`，再读 `DCRDR` |
| 断点 / 观察点由谁实现 | Trigger Module（`tselect`/`tdata1`）或 `ebreak` | FPB 硬件断点、`BKPT` 软件断点、DWT 观察点，三者独立 |
| 非侵入 trace | 由独立的 trace 规范（trace encoder/decoder）规定，不在核心调试规范内 | ITM + DWT 经 TPIU 输出（SWO 即 SWV），受 `DEMCR.TRCENA` 与 `ITM_TCR.TXENA` 门控 |

**MEM-AP 的总线访问角色更像 RISC-V 的 SBA，而不是整个 RISC-V DM。** RISC-V 的典型流程把停机、恢复和抽象命令集中暴露在 DM 寄存器里；本例中的 Arm 则先拿到一条可寻址的片上访问通道，再去操作各自的核心调试组件。Flash 烧录也遵循这个分工：MEM-AP 可以把数据送到可达的 RAM 或访问芯片允许的控制器地址，但 ADIv5 不规定统一的 Flash 擦写命令。

两者的差别还在于“调试”这个词覆盖的范围。RISC-V 的外部调试规范主要定义停机、寄存器访问与断点这类控制面；Armv7-M 把 trace 也写进了架构：ITM 负责软件事件与时间戳，DWT 负责观察点、PC 采样与性能计数，二者经 ITM 仲裁后送 TPIU，`DEMCR.TRCENA`、`ITM_TCR.ITMENA`/`TXENA`、`DWT_CTRL.CYCCNTENA` 逐级门控（C1.7、C1.10，C1-709–C1-754）。这部分不参与停机流程，却决定了 SWO 上到底有没有数据——排查“连上了但没有 trace”时，先看这三个使能位，比先怀疑接线更有效。多核场景下还有一组与停机相关、但不经过 MEM-AP 的信号：`EDBGRQ`（外部调试请求）、`HALTED`（跨核停机通知）、`DBGRESTART`（外部重启），通常接到 CoreSight CTI 做交叉触发（C1.3.2，C1-691–C1-692）。SWO 侧的包格式、寄存器配置顺序与解码要点见《[Armv7-M Trace解析](<Armv7-M Trace解析.md>)》；指令编码与 A7 清单见《[Armv7-M 指令集解析](<Armv7-M 指令集解析.md>)》。
