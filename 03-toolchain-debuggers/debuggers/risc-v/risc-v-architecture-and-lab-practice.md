# RISC-V Architecture and Lab Practice

本篇以实验实证为主线，系统整理 **RISC-V 体系结构全栈核心机制与性能优化实践**。实验基于 **LLVM 23.1.6 交叉工具链**（`clang` / `ld.lld` / `llvm-objdump` / `llvm-readelf` / `llvm-mc`）与 **Python 白盒 RISC-V 虚拟 SoC 模拟器**（RV32IMAC + Zicsr + M/S/U 特权级 + Sv32 MMU + CLINT/UART/SYSCON + External Debug Module v0.13 + L1D/BHT 性能剖析器），通过 **8 大实验套（Suite A–H）、23 项可复现自动化测试用例**，将指令编码、链接器松弛、特权隔离、虚拟内存、弱内存序并发、抢占式调度、外部调试架构与多层次性能优化全部转化为可观测证据。

> 同目录另有一篇专注片上调试物理/协议链路的《[RISC-V外部调试](risc-v-external-debugging.md)》，可与本文 Suite G（外部调试架构实证）对照阅读；工具链后端与 ARM 对比可参考《[LLVM编译器分析](../../llvm/llvm-compiler-analysis.md)》与《[Armv7-M 指令集解析](../arm/armv7-m-instruction-set.md)》。

---

## 1. 实验平台架构与验证方法论

所有实验均遵循 **「真实编译器产出标准 ELF + 白盒微架构模拟器透明执行」** 的双轨范式：

```mermaid
flowchart LR
    SRC["C / RISC-V 汇编源码"] --> LLVM["LLVM 23.1.6 工具链\nclang + ld.lld + llvm-mc"]
    LLVM --> ELF["标准 RISC-V ELF\nelf32-littleriscv / elf64"]
    ELF --> STATIC["静态二进制分析\nSuite A / B1-B2 / E3 / H2-H3"]
    ELF --> SIM["白盒虚拟 SoC 模拟器\nRV32IMAC + Zicsr + M/S/U + Sv32\nCLINT/UART + DM v0.13 + L1D/BHT"]
    SIM --> DYN["动态执行与硬件状态追踪\nSuite B3 / C / D / E1-E2 / F / G / H1,H4"]
```

### 虚拟 SoC 物理地址映射

| 物理地址区间 | 容量 | 设备 | 用途 |
| --- | --- | --- | --- |
| `0x0200_0000` – `0x0200_FFFF` | 64 KiB | **CLINT** | `msip`、`mtime`（`+0xBFF8`）、`mtimecmp`（`+0x4000`），驱动 M-mode 定时器中断 |
| `0x1000_0000` – `0x1000_00FF` | 256 B | **UART (NS16550)** | 串口 MMIO 输出（`THR=+0x00`、`LSR=+0x05`） |
| `0x1110_0000` – `0x1110_00FF` | 256 B | **SYSCON** | 写 `0x5555` 正常终止仿真，写 `(code<<16)\|0x3333` 异常退出 |
| `0x2000_0000` – `0x2003_FFFF` | 256 KiB | **ROM / Flash** | 存放裸机代码与 `.data` 的初始加载映像（LMA） |
| `0x8000_0000` – `0x801F_FFFF` | 2 MiB | **RAM** | 运行时代码、栈、页表与可读写数据（VMA） |

---

## 2. 全量实验验收总览（23/23 PASS）

| Suite | 用例 | 实验主题 | 核心实测指标 / 证据 |
| --- | --- | --- | --- |
| **A · `isacore`** | A1 | 6 种规整指令格式 | `R/I/S/B/U/J` 固定 `rd/rs1/rs2` 位域，负数立即数符号位恒在 `bit 31` |
| | A2 | 模块化扩展对比 | `.text`：`rv32i=144B` → `rv32im=72B` → `rv32imc=50B`（C 扩展节省 **30.6%**） |
| | A3 | `x0` 零寄存器与伪指令 | 7 条常用伪指令与正交 RV32I 基指令机器码逐比特一致 |
| **B · `abilink`** | B1 | ILP32 调用约定与栈帧 | 第 9–10 参数溢栈 `0(sp)/4(sp)`；32B 结构体走隐式 `a0`；非叶子函数保存 `ra/s0` |
| | B2 | 链接器松弛（`R_RISCV_RELAX`） | `lui+lw`（8B）→ 4B `lw a0, -0x800(gp)`；`auipc+jr`（8B）→ 4B `j` |
| | B3 | 裸机 `crt0.S`（LMA→VMA） | 71 步完成 ROM→RAM `.data` 搬运与 `.bss` 清零，返回 `0x12345678` |
| **C · `privtrap`** | C1 | CSR 原子操作与特权隔离 | `csrrw/s/c` 精确位操作；U 模式读 `mstatus` 触发 `mcause=2`（非法指令） |
| | C2 | `ecall` 系统调用与向量中断 | U→M `ecall` 完成 `double(21)=42`；`mtvec` Vectored 模式精确跳至 `base+4*7` |
| | C3 | 异常委托（`medeleg`） | `ecall`（cause=8）直接 U→S 处理（`a0=123`）；未委托 `ebreak` 走 U→M |
| **D · `vmem`** | D1 | Sv32 二级页表与 TLB | `VA 0x40000000` 首次 L1→L0 查表得 `0xcafebabe`，二次访问命中 TLB |
| | D2 | 按需分页与 `sfence.vma` | 捕获 LoadPF(13) 动态映射得 `0x13572468`；捕获 StorePF(15) 提权写 `0x2026cafe` |
| **E · `atomics`** | E1 | `LR.W`/`SC.W` 与保留集失效 | 无竞争重试 `0` 次；注入保留集失效后 `sc.w` 返回 1，自动重试 `1` 次成功 |
| | E2 | `AMO` 原子读改写 | `amoadd.w.aqrl`（`100→125`）、`amoswap.w.aq`（`0→1`）原子完成 |
| | E3 | C11 原子序 → RVWMO | `relaxed`=裸 `lw`，`acquire`=`fence r,rw`，`release`=`fence rw,w`，`seq_cst`=`amoadd.w.aqrl` |
| **F · `socsim`** | F1 | MMIO UART（RV32IMC） | 16 位压缩指令裸机程序 221 步输出 `'Hello RISC-V Virtual SoC!'` |
| | F2 | CLINT 定时器抢占调度 | 6 次 MTI 触发双任务完整上下文保存/恢复（Task A=20 ticks, B=14 ticks, UART=`AB`） |
| **G · `debugarch`** | G1 | Debug Mode（`dcsr`/`dpc`） | `ebreak` 进入 Debug Mode（`cause=1`, `dpc=0x80000008`），`dpc+4` 后恢复 |
| | G2 | DM AbstractCmd & ProgBuf | `haltreq` 暂停 Hart；AbstractCmd 改写 `a0(16→50)`；ProgBuf 注入 `lw/sw` 改写内存 |
| | G3 | Trigger 硬件断点与单步 | `tdata1/2` 精确命中 `0x80000014`（`cause=2`）；`dcsr.step` 单步至 `0x80000018`（`cause=4`） |
| **H · `perflab`** | H1 | L1D 缓存局部性与无分支 | 行优先将 L1D Miss 从 `1091→133`（**2.70×** 周期加速）；无分支将 BHT 失误从 `131→4` |
| | H2 | `Zba`/`Zbb` 位操作扩展 | 生成 `sh2add/cpop/clz/rev8/rol/max`，`.text` 从 `326B → 52B`（**-84.0%**） |
| | H3 | `RVV 1.0` VLA 向量化 | 自动向量化生成 `vsetvli` + `vle32.v` + `vfmacc.vf` + `vse32.v` + `vredsum.vs` |
| | H4 | 编译优化与 `minstret` 实测 | FIR 核内 `minstret`：`-O0=13994` → `-O2/-O3=1994`（**7.02×**）；`-Os+C=196B` vs `-O3=288B` |

---

## 3. Suite A（`isacore`）：模块化指令集与编码哲学

### 3.1 实测证据（A1–A3）

- **A1（6 种指令格式固定位域）**：
  ```text
  [R-type] add x5, x6, x7       -> 0x007302b3 (opcode=0x33, rd=x5, rs1=x6, rs2=x7, bit31=0)
  [I-type] addi x5, x6, -12     -> 0xff430293 (opcode=0x13, rd=x5, rs1=x6, bit31=1)
  [S-type] sw x7, -16(x6)       -> 0xfe732823 (opcode=0x23, rs1=x6, rs2=x7, bit31=1)
  [B-type] beq x6, x7, -8       -> 0xfe730ce3 (opcode=0x63, rs1=x6, rs2=x7, bit31=1)
  [U-type] lui x5, 0x80000      -> 0x800002b7 (opcode=0x37, rd=x5, bit31=1)
  [J-type] jal x5, -16          -> 0xff1ff2ef (opcode=0x6f, rd=x5, bit31=1)
  ```
- **A2（扩展对比）**：同一 `compute_checksum` 算法，`.text` 体积：`rv32i` = **144B**（被迫调用 `__divsi3` 软除库）→ `rv32im` = **72B**（硬件 `div`/`mul`）→ `rv32imc` = **50B**（16 位压缩指令再省 **30.6%**）。
- **A3（伪指令正交映射）**：`nop == addi x0,x0,0 (0x00000013)`、`mv a0,a1 == addi a0,a1,0`、`ret == jalr x0,x1,0 (0x00008067)` 等 7 条伪指令全部逐比特等价于极简基指令。

### 3.2 架构启示

RISC-V 将 `rd`（`[11:7]`）、`rs1`（`[19:15]`）、`rs2`（`[24:20]`）与符号位（`bit 31`）锁死在固定位置，使 CPU 译码器在**识别出 opcode 之前即可并行读取寄存器堆与启动符号扩展**；代价是立即数位段在机器码中被打散（如 B/J-type），把复杂度留给编译器，换取硬件译码极简与低功耗。

---

## 4. Suite B（`abilink`）：psABI、链接器松弛与裸机启动

### 4.1 实测证据（B2 链接器松弛前后对比）

链接前（`b2_relax.o`，共 20 字节）：

```asm
00000000 <read_counter>:
   0: lui   a0, 0x0          ; R_RISCV_HI20 g_counter + R_RISCV_RELAX
   4: lw    a0, 0x0(a0)      ; R_RISCV_LO12_I g_counter + R_RISCV_RELAX
   8: ret
0000000e <_start>:
   e: auipc t1, 0x0          ; R_RISCV_CALL_PLT read_counter + R_RISCV_RELAX
  12: jr    t1
```

经 `ld.lld --relax --relax-gp` 链接后（`b2_relax.elf`，缩减至 12 字节）：

```asm
80000000 <read_counter>:
80000000: lw a0, -0x800(gp)             ; 8B -> 4B（消除 lui）
80000004: ret
80000008 <_start>:
80000008: j  0x80000000 <read_counter>  ; 8B -> 4B（消除 auipc）
```

### 4.2 架构启示

- **Linker Relaxation** 是 RISC-V 工具链区别于 x86/ARM 的独特机制：由于 32 位定长指令无法直接编码 32 位绝对地址，编译器保守生成 2 条指令并附加 `R_RISCV_RELAX` 标记；链接器在确定最终地址后，若目标落入 `gp ± 2KB` 或 `PC ± 1MB` 范围内，则**现场删指令并重排后续偏移**。
- **B3 裸机启动实证**：装载器按 ELF `paddr`（LMA）将 `.data` 仅写入 ROM（`0x2000_0000`），RAM 中 `.data` 初始为 0、`.bss` 预填脏数据 `0xDEADBEEF`；`crt0.S` 在 71 条指令内完成 `sp`/`gp` 初始化、`.data` 搬运与 `.bss` 清零，使 `bare_main()` 精确返回 `0x12345678`。

---

## 5. Suite C（`privtrap`）：特权级（M / S / U）、CSR 与 Trap 委托

### 5.1 实测证据（C3 委托追踪日志）

```text
Trap 0: U->S cause=8 handler=0x8000004c   # medeleg[8]=1，U-mode ecall 直达 S-mode
Trap 1: U->M cause=3 handler=0x80000064   # medeleg[3]=0，ebreak 仍陷入 M-mode
Final a0=123                              # S-mode 对 a0=100 加 23 后 sret 返回 U-mode
```

### 5.2 架构启示

- **特权编码自描述**：RISC-V CSR 地址的 `bits[9:8]` 直接编码最低所需特权级（`0=U, 1=S, 3=M`），`bits[11:10]=11` 表示只读；C1 实测 U 模式执行 `csrr a0, mstatus`（`0x300`）立即被硬件拦截为 `mcause=2`。
- **异常委托（`medeleg`/`mideleg`）**：通过 `medeleg`，高频系统调用与缺页异常可**硬件直达 S-mode**（写 `scause`/`sepc`、跳 `stvec`、`sret` 返回），无需经由 M-mode（SBI）转发，显著降低 OS 陷入开销。

---

## 6. Suite D（`vmem`）：Sv32 虚拟内存、按需分页与 `sfence.vma`

### 6.1 实测证据（Sv32 页表遍历轨迹）

```text
va=0x40000000 access=load  L0 tlb_hit=False -> 0x80001000   # D1: 首次 L1->L0 硬件查表并填 TLB
va=0x40000000 access=load  L0 tlb_hit=True  -> 0x80001000   # D1: 二次读取直接命中 TLB
va=0x40001000 access=load  L0 tlb_hit=False -> FAULT (invalid PTE at L0)      # D2a: LoadPF(13)
va=0x40001000 access=load  L0 tlb_hit=False -> 0x80002000   # handler 补填 PTE + sfence.vma 后成功
va=0x40002000 access=store L0 tlb_hit=False -> FAULT (page not writable W=0)  # D2b: StorePF(15)
va=0x40002000 access=store L0 tlb_hit=False -> 0x80003000   # handler 置位 PTE_W + sfence.vma 后成功
va=0x40002000 access=load  L0 tlb_hit=True  -> 0x80003000   # 读回验证 0x2026cafe
```

### 6.2 架构启示

Sv32 完整呈现了现代操作系统**按需分页（Demand Paging）**与**写时拷贝（COW）**的底层闭环：硬件仅负责精确上报 `scause`/`stval` 并将 `sepc` 留在出错指令处；S-mode 异常处理程序修改页表后必须执行 `sfence.vma` 刷新陈旧 TLB，随后 `sret` 无缝重执行原访存指令。

---

## 7. Suite E（`atomics`）：RVWMO 弱内存模型与 A 扩展原子操作

### 7.1 实测证据（E3：`clang --target=riscv64 -march=rv64ima -O2`）

```asm
load_relaxed:      lw a0, 0(a0)               ; ret   # 无屏障
load_acquire:      lw a0, 0(a0)               ; fence r, rw ; ret
store_release:     fence rw, w                ; sw a1, 0(a0) ; ret
fetch_add_seq_cst: amoadd.w.aqrl a0, a1, (a0) ; ret
```

### 7.2 架构启示

- 与 x86 TSO（强序，acquire/release 退化为普通 `mov`）不同，RISC-V 采用 **RVWMO 弱内存模型**，允许硬件激进乱序执行，仅在显式 `fence`（支持 `r/w` 细粒度前驱-后继组合）或 `.aq`/`.rl` 修饰的原子指令处强制排序。
- **E1 实证 `LR/SC` 乐观并发**：`lr.w` 建立保留集（Reservation Set），若其他核写入同一缓存行导致保留集失效，后续 `sc.w` 返回非零错误码而不破坏内存，软件循环重试即可实现无锁 CAS。

---

## 8. Suite F（`socsim`）：虚拟 SoC 外设与抢占式多任务

- **F1（RV32IMC + MMIO UART）**：以 `-march=rv32imc` 编译的裸机 UART 驱动经 RV32C 解码器执行 221 条指令，轮询 `LSR` 并向 `0x1000_0000` 输出完整字符串 `'Hello RISC-V Virtual SoC!'`。
- **F2（CLINT 定时器抢占调度）**：配置 CLINT 每 80 周期触发一次 Machine Timer Interrupt（`mcause=0x80000007`），中断服务程序利用 `mscratch` 零寄存器泄漏地交换 TCB 指针、保存/恢复全部 31 个 GPR 与 `mepc`，在 775 条指令内完成 **6 次抢占式切换**（Task A 执行 20 ticks、Task B 执行 14 ticks，串口交替输出 `AB`）。

---

## 9. Suite G（`debugarch`）：RISC-V 外部调试架构（Debug Spec v0.13）

### 9.1 实测证据（Debug Mode 与 DMI 状态流转）

```text
ENTER_DEBUG cause=1 dpc=0x80000008 prv=M   # G1: ebreak (dcsr.ebreakm=1) 进入 Debug Mode
DM_RESUME   pc=0x8000000c prv=M            # 修改 dpc+=4 后通过 DMCONTROL.resumereq 恢复
ENTER_DEBUG cause=3 dpc=0x80000010 prv=M   # G2: 外部 DMI 写入 DMCONTROL.haltreq 暂停 Hart
DM_RESUME   pc=0x80000010 prv=M            # AbstractCmd 改写 a0=50 + ProgBuf 读写 RAM g_secret
ENTER_DEBUG cause=2 dpc=0x80000014 prv=M   # G3: Trigger Module (tdata1/2) 硬件执行断点命中
DM_RESUME   pc=0x80000014 prv=M            # 清断点并置位 dcsr.step=1
ENTER_DEBUG cause=4 dpc=0x80000018 prv=M   # G3: 精确单步执行 1 条指令后重回 Debug Mode
DM_RESUME   pc=0x80000018 prv=M            # 清 step 后运行至 SYSCON 退出，最终 a0=352
```

### 9.2 架构启示

RISC-V 外部调试（详见《[RISC-V外部调试](risc-v-external-debugging.md)》）最精妙之处在于 **Program Buffer** 机制：Debug Module 无需为每一种内存宽度或缓存一致性操作设计专用硬件状态机，只需将 1–2 条普通 RISC-V 指令（如 `lw s1, 0(s0); ebreak`）写入 `PROGBUF` 并让处于 Debug Mode 的 Hart 执行，即可复用 CPU 自身的访存通路与特权能力。

---

## 10. Suite H（`perflab`）：RISC-V 多层次性能优化实证

### 10.1 H1 · 微架构缓存局部性与无分支优化

| 子实验 | 对照方案 | L1D Miss（Miss 率） | BHT 预测失败 | 估算周期（`est_cycles`） | 对比结论 |
| --- | --- | --- | --- | --- | --- |
| **H1a 矩阵遍历** | 列优先（Stride=128B） | `1091`（53.2%） | — | `30547` | 跨步大于 64B 缓存行，空间局部性崩溃 |
| (32×32, 2KB L1D) | **行优先（Stride=4B）** | **`133`（6.5%）** | — | **`11325`** | **Miss 降 87.8%，综合加速 2.70×** |
| **H1b 条件求和** | 有分支（伪随机数据） | — | `131 / 768`（17.1%） | `4586`（4-cycle 惩罚） | 50% 随机分支令 2-bit BHT 频繁冲刷流水线 |
| (256 随机数) | **无分支（位掩码）** | — | **`4 / 512`（0.8%）** | `4729`（4-cycle 惩罚） | **失误降 96.9%**（见下方权衡分析） |

> **关键微架构洞察（H1b）**：无分支优化用**额外的确定性 ALU 指令**换取**消除分支预测失败惩罚**。在浅流水线（4 周期惩罚）上，额外 ALU 指令略微抵消了收益（`4729` vs `4586`）；但在深流水线乱序核心（如 15 周期惩罚）下，有分支代价将飙升至 `4586 + 131×11 = 6027` 周期，无分支仅 `4773` 周期（反超 **1.26×**）。因此无分支优化必须结合目标微架构的流水线深度与分支可预测性权衡。

### 10.2 H2 · Bitmanip 扩展（`Zba` / `Zbb`）代码密度与吞吐优化

开启 `-march=rv32im_zba_zbb` 后，6 个核心位/地址算子全部收敛为 1–2 条单周期指令，`.text` 从 **326B 骤降至 52B（-84.0%）**：

```asm
scaled_addr_load: sh2add a0, a1, a0 ; lw a0, 0(a0) ; ret   # Zba: 移位+加法融合
count_ones:       cpop   a0, a0     ; ret                   # Zbb: 单周期 popcount
leading_zeros:    clz    a0, a0     ; ret                   # Zbb: 单周期 CLZ
byte_swap:        rev8   a0, a0     ; ret                   # Zbb: 单周期字节序翻转
rotl32:           rol    a0, a0, a1 ; ret                   # Zbb: 单周期循环左移
clamp_max:        max    a0, a0, a1 ; ret                   # Zbb: 单周期无分支最大值
```

### 10.3 H3 · RVV 1.0 向量长度无关（VLA）自动向量化

在 `-march=rv64gv -O3` 下，`clang` 对 `saxpy_f32` 生成了典型的 **VLA Strip-Mining 循环**：

```asm
.LBB0_2:
    vsetvli   a4, a0, e32, m2, ta, ma   # 动态向硬件询问本次可处理的 32-bit 元素数 vl -> a4
    vle32.v   v8, (a6)                  # 单位步长加载 x[i..i+vl-1]
    vle32.v   v10, (a5)                 # 单位步长加载 y[i..i+vl-1]
    vfmacc.vf v10, fa0, v8              # 融合向量乘加 y += a * x
    sub       a0, a0, a4                # 剩余元素 n -= vl
    vse32.v   v10, (a5)                 # 存回 y
    bnez      a0, .LBB0_2
```

同一份二进制无需重新编译，在 VLEN=128/256/512/1024 硬件上均可自动吃满向量宽度，且无需像固定宽度 SIMD（AVX/NEON）那样编写繁琐的标量尾部清理循环。

### 10.4 H4 · 编译器优化级别与硬件 `minstret` 实测（FIR 滤波器）

| 配置 | `-march` | 核内 `minstret`（退休指令数） | 相对 `-O0` 加速 | `.text` 体积 | 工程定位 |
| --- | --- | --- | --- | --- | --- |
| **`-O0`** | `rv32im_zicsr` | `13994` | `1.00×` | `608 B` | 调试基线（大量栈读写） |
| **`-O2`** | `rv32im_zicsr` | `1994` | **`7.02×`** | `288 B` | 通用高性能默认档（自动展开内层 8-tap 循环） |
| **`-O3 -funroll-loops`** | `rv32im_zicsr` | `1994` | **`7.02×`** | `288 B` | 内层已完全展开，与 `-O2` 持平 |
| **`-Os` + `C` 扩展** | `rv32imc_zicsr` | `4043` | `3.46×` | **`196 B`** | 嵌入式 Flash 受限场景（体积比 `-O3` 小 **31.9%**） |

---

## 11. 调优路线图与相关文档

### RISC-V 工程调优决策链

1. **指令集选型层**：嵌入式 MCU 必选 `C`（省 ~30% Flash）与 `Zba/Zbb`（关键算子提速且省 50%–84% 代码）；通用与 AI 计算优先利用 `RVV 1.0` VLA 向量化。
2. **编译与链接层**：善用 `-O2`/`-Os` 权衡，开启 `--relax --relax-gp` 消除多余的 `lui`/`auipc` 地址构造指令。
3. **微架构与内存层**：优先优化数据布局（空间局部性往往带来 2×–5× 收益），结合目标核心流水线深度决定无分支改造，在多核并发中精确匹配 RVWMO 的 `acquire`/`release` 最小屏障强度。

### 相关文档

- [RISC-V外部调试](risc-v-external-debugging.md) — JTAG/DMI/DM 物理与协议链路、Abstract Command、SBA/Program Buffer 与 Flash 烧录
- [JTAG调试基础](../jtag-debugging-basics.md) — TAP 16 状态机、IR/DR 扫描链与物理层时序
- [Arm外部调试](../arm/arm-external-debugging.md) — Arm ADIv5 DP/AP 与 RISC-V DTM/DM 逐项对照
- [Armv7-M 指令集解析](../arm/armv7-m-instruction-set.md) — Thumb-2 编码与 Clang/LLD 交叉编译视角对照
- [DWARF 5 调试信息与实践](../dwarf-debug-info-and-practice.md) — 调试信息、优化丢失与工具链可观测性实证
- [LLVM编译器分析](../../llvm/llvm-compiler-analysis.md) — LLVM IR、Pass 流水线、后端代码生成与 LLD 链接原理
