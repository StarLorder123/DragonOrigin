# Arm 外部调试：从 JTAG / SWD 到 DP、AP 与 Cortex-M 内核

调试器要暂停一个 Cortex-M 内核，首先送出的不是一条“暂停”命令，而是一连串对调试接口寄存器的访问。**DP 接收请求并选择 AP，MEM-AP 把寄存器访问变成片上总线事务，Cortex-M 的内核调试逻辑才真正执行停机和寄存器传输。** 这三层各有自己的完成条件：探针收到了响应，不等于总线写入成功；总线写入成功，也不等于内核已经停住。

以下以 **Arm ADIv5 的 DP/AP 模型和 Cortex-M4 的停机调试**为例。接入层并列说明 JTAG 与 SWD，后半段用“暂停内核、读出 `R0`、恢复执行”走完整条链路。ADIv6 的 AP 寻址不同，Cortex-A/R 的内核控制接口也不能照搬这里的 Cortex-M 寄存器。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21) [citation](https://documentation-service.arm.com/static/5fce431be167456a35b36ade)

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

这里的 **DAP（Debug Access Port）** 是片上的调试接入子系统，由 DP（Debug Port）和一个或多个 AP（Access Port）组成，不是主机侧探针，也不是编辑器使用的 Debug Adapter Protocol。DP 提供外部接入，并处理选路、状态与电源握手；AP 决定请求如何进入片内资源。MEM-AP 是能发起内存映射访问的一类 AP，具体连接哪条总线、能访问哪些资源，由 SoC 决定。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

| 寻址层次 | 正在选择什么 | 例子 |
| --- | --- | --- |
| 外部链路 | 这是一次 DP 访问还是 AP 访问 | JTAG 用 IR 选择 `DPACC` / `APACC`；SWD 请求头用 `APnDP` 区分 |
| DP/AP 寄存器 | 哪个 AP、哪个 AP 寄存器 | ADIv5 的 `SELECT.APSEL` 选 AP，`APBANKSEL` 与请求中的 `A[3:2]` 合成 AP 寄存器地址 |
| 目标总线 | MEM-AP 要访问哪个地址 | 写 `TAR=0xE000EDF0`，再通过 `DRW` 访问 Cortex-M 的 `DHCSR` |
| 内核寄存器 | 要从内核寄存器文件取哪一项 | 向 `DCRSR` 写入 `REGSEL=0`，选择 `R0` |

**AP 编号不是核心编号，AP 寄存器地址也不是目标内存地址。** `DRW` 的 AP 寄存器偏移是 `0x0C`；对它做 AP 读写，才会用 `TAR` 中的目标地址发起访存。多核 SoC 可能通过同一个 MEM-AP 到达多个调试组件，也可能用不同 AP 接入不同总线。不能只凭 `APSEL=0` 就断定选中了“核心 0”。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

## 2. 从探针接入到找对 MEM-AP

在 JTAG 接入下，先确认 TAP 和扫描链，读取 `IDCODE`；在 SWD 接入下，按目标要求进入 SWD 状态并读取 `DPIDR`。随后通过 DP 的 `CTRL/STAT` 请求调试域和系统域上电，按目标实现等待相应的 `CDBGPWRUPACK`、`CSYSPWRUPACK`。**能读到接口标识，只证明外部入口有响应**；它不能证明片内总线已经可用，更不能证明调试权限已经开放。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

接下来按板级配置或目标拓扑找到 MEM-AP。可以先选 AP、读其 `IDR` 确认类型，再结合 `BASE` 和相应的 CoreSight ROM Table 查找调试组件（如果目标提供该表）。例如在 ADIv5 中读某个 AP 的 `IDR`（偏移 `0xFC`），先写 `SELECT` 选中该 AP 并设 `APBANKSEL=0xF`，再以 `A[3:2]=0b11` 发起 AP 读。若下一步要访问 `DRW`（偏移 `0x0C`），低位编码还是 `0b11`，却要先切回 bank `0x0`。**漏写 bank 选择时，链路可能仍然返回成功，只是读到了另一个寄存器。**[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

## 3. 一次 AP 读怎样返回：JTAG 与 SWD 的流水线不同

| 接入方式 | 怎样发起访问 | 怎样收回结果 |
| --- | --- | --- |
| **JTAG-DP** | 用 IR 选 `DPACC` 或 `APACC`。DR 扫描移入 `RnW`、`A[3:2]` 和 32 位数据，在 `Update-DR` 提交 | 后续相应的 DR 扫描在 `Capture-DR` 捕获前一笔访问的响应。孤立 AP 读可以用一次 `DPACC` 的 `RDBUFF` 读作收尾扫描；看的是**这次扫描移出的上一笔响应**。完成一批访问后检查 DP 的粘滞错误状态 |
| **SW-DP** | SWD 请求头直接携带 `APnDP`、`RnW`、`A[3:2]`，并根据 ACK 完成本次线路传输 | **AP 读是 posted read**：第一次 AP 读带回的不是刚发起那笔的结果。下一次 AP 读可交付上一笔的值，同时发起新读取；最后一笔用 DP `RDBUFF` 取回。孤立的 AP 读就是“一次 AP 读，再读 `RDBUFF`” |

两者都需要给请求和返回配对，但不能共用一张位级时序图：**JTAG-DP 是扫描层的请求与响应错一拍；SW-DP 的 AP 读则是在 SWD 请求之上延后交付 AP 数据。** 调试器通常把它们包装成同步的 `read_ap()`，但实现批量读、重试或检查探针日志时，必须知道哪笔结果已经收回、哪笔还在途中。遇到 `WAIT` 时按对应传输规则等待并重试；遇到故障则检查 `CTRL/STAT` 的粘滞状态，再按 DP 类型清除错误。不要把 SWD 的 `FAULT` 处理逐位套到 JTAG，也不要在错误状态未处理时盲目重发有副作用的写入。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21)

## 4. 一个 MEM-AP 读如何变成片上总线读

以读取 `DHCSR` 为例，下面是调试器看到的**逻辑顺序**；每次 DP/AP 访问在物理线上仍需按上一节收发请求与结果。

1. **设置 `CSW`。** 选择目标支持的 32 位访问宽度。单次读取可以不启用地址自增，并应正确设置该 AP 所需的访问属性。

2. **写 `TAR`。** 把 Cortex-M4 的 `DHCSR` 地址 `0xE000EDF0` 写到 `TAR`。这一步只是告诉 MEM-AP 访问哪里，还没有读到 `DHCSR`。

3. **读 `DRW`。** MEM-AP 以 `TAR` 指定的地址发起总线读，调试器再按接入方式收回这次 AP 读的结果。

4. **核对完成条件。** 检查传输响应和 DP 粘滞错误，再解释返回的 `DHCSR` 位。反过来写目标时，应先让排队写入完成并检查错误，再把目标寄存器的状态作为命令是否生效的证据。

批量读取 RAM 时，调试器可配置 `CSW.AddrInc`，连续访问 `DRW` 来减少重复设置 `TAR` 的成本，并用流水线减少回收响应的开销。软件仍需处理实现的地址自增边界，跨界时显式重装 `TAR`。**MEM-AP 读到的是调试侧总线视图，不是内核的一致性快照**：即使内核已停住，其他总线主设备仍可能改写内存；读取某些 MMIO 也可能触发读清等副作用。[citation](https://documentation-service.arm.com/static/622222b2e6f58973271ebc21) [citation](https://booksite.elsevier.com/9780124080829/downloads/APP-07.pdf)

## 5. 调试实走：暂停 Cortex-M4，读取 `R0`，再恢复

这一节所有的“读写 `DHCSR`、`DCRSR`、`DCRDR`”，底下都是上一节的 `CSW` / `TAR` / `DRW` + DP/AP 传输。下面用单个已选定的 Cortex-M4 调试上下文，说明哪个寄存器发出请求，哪个状态才证明请求完成。

| 阶段 | 目标侧读写 | 完成证据 |
| --- | --- | --- |
| 暂停 | 写 `DHCSR`（`0xE000EDF0`），高半字写 `DBGKEY=0xA05F`，置 `C_DEBUGEN=1`、`C_HALT=1` | 轮询 `DHCSR.S_HALT=1`。成功写入控制位不是“已经停住”的证据 |
| 发起 `R0` 读取 | 在停机状态下写 `DCRSR`（`0xE000EDF4`），设 `REGSEL=0` 和 `REGWnR=0` | 轮询 `DHCSR.S_REGRDY=1`，确认内核寄存器传输已完成 |
| 收回 `R0` | 读 `DCRDR`（`0xE000EDF8`），再收回对应 AP 读的结果 | `DCRDR` 是目标侧结果寄存器；DP `RDBUFF` 是链路侧的结果回收手段，两者不是一回事 |
| 恢复 | 带 `DBGKEY` 写 `DHCSR`，保持 `C_DEBUGEN=1`，清 `C_HALT`，普通继续时不请求单步 | 可用 `S_HALT` 的后续观测判断内核是否仍处于停机状态；若它很快再次命中断点，不能仅凭一次 `S_HALT=1` 断定从未恢复 |

如果改为**写 `R0`**，顺序反过来：先把值写入 `DCRDR`，再写 `DCRSR` 选择 `R0` 并置 `REGWnR=1`，最后等 `S_REGRDY=1`。关键是把“数据放到哪里”和“何时启动内核侧传输”分开。断点和单步也沿同样的链路配置，但动作由内核调试逻辑及对应组件实现：例如停机单步由 `DHCSR.C_STEP` 控制，硬件指令断点由已实现的 FPB 提供，数据观察点由具备相应功能的 DWT 提供；它们不是 DP 的专用命令。[citation](https://www.st.com/resource/en/programming_manual/pm0214-stm32-cortexm4-mcus-and-mpus-programming-manual-stmicroelectronics.pdf) [citation](https://documentation-service.arm.com/static/5fce431be167456a35b36ade)

## 6. 对照 RISC-V：能类比的是什么，不能类比的是什么？

> 同系列另有两篇：《[JTAG调试基础](JTAG调试基础.md)》（从 TAP 扫描、IR/DR 位序到读 `R0` 的链路分层）与《RISC-V 外部调试：从 JTAG 扫描到 Flash 烧录》。

| 要解决的问题 | RISC-V 外部调试 | Arm ADIv5 + Cortex-M4 |
| --- | --- | --- |
| 把外部请求送进芯片 | JTAG DTM 将扫描转换成 DMI 事务 | JTAG-DP 或 SW-DP 接收 DP/AP 访问 |
| 访问片上地址 | 例如 DM 的 SBA（若实现），或借 hart 执行访存 | MEM-AP 经 `CSW`、`TAR`、`DRW` 发起总线访问 |
| 让核心停下 | 对 DM 写 `dmcontrol.haltreq`，看 `dmstatus.allhalted` | 通过 MEM-AP 写核心的 `DHCSR`，看 `S_HALT` |
| 读通用寄存器 | DM 的 `command` 发起抽象命令，查 `abstractcs`，再取 `data0` 等 | 写核心的 `DCRSR`，看 `S_REGRDY`，再读 `DCRDR` |

**MEM-AP 的总线访问角色更像 RISC-V 的 SBA，而不是整个 RISC-V DM。** RISC-V 的典型流程把停机、恢复和抽象命令集中暴露在 DM 寄存器里；本例中的 Arm 则先拿到一条可寻址的片上访问通道，再去操作各自的核心调试组件。Flash 烧录也遵循这个分工：MEM-AP 可以把数据送到可达的 RAM 或访问芯片允许的控制器地址，但 ADIv5 不规定统一的 Flash 擦写命令。
