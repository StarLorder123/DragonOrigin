# Armv7-M Instruction Set Analysis

本篇把 ARM DDI 0403E.e 的指令章节（A4–A7）拆成结构化数据后重新组织：**先讲编码体系，再按功能分类逐条整理**，最后给出完整清单与统计。数据来源是 A7.7 的 263 个指令小节，位宽、扩展标记、异常与页码都从原文抽取；机器可读的 CSV 清单留在源目录，字段与 §8 的表格一致。

页码约定：`A7-190` 即 PDF 第 190 页（印刷页与 PDF 页一致），A1/A4/A5/A7/B5/D3 均指该手册的章节号。这份清单可以直接拿去生成反汇编器的助记符表、写覆盖率工具、做指令选择统计，也用来对照 ETM 事件与异常入口。整本手册的四部分比例与调试章的位置见《[Arm 外部调试](arm-external-debugging.md)》§9。

## 1. 速览

- **263 个指令小节、271 个助记符名称、369 个编码**。小节按“形式”拆分（如 `ADD (immediate)` 与 `ADD (register)` 分开）；助记符按名称去重，含 `CDP2`/`LDC2`、`VCVTA`… 这类变体。
- 按扩展：基础 157 条、DSP 69 条、浮点 37 条。
- 按位宽：仅 32 位 193 条、16/32 位都有 63 条、仅 16 位 7 条。

| 类别 | 条目 | 一句话 |
| --- | --- | --- |
| 分支、调用与查表 | 6 | 改变控制流；`B`/`BL` 是 PC 相对，`BX`/`BLX` 用寄存器且带状态位，`CBZ`/`CBNZ` 只能前向，`TBB`/`TBH` 用表做跳转。 |
| 算术运算 | 22 | 加减、比较与饱和运算；多数同时有 16 位窄形式和 32 位宽形式，`S` 后缀决定是否更新 APSR，`SSAT`/`USAT` 饱和时置 APSR.Q。 |
| 逻辑与位操作 | 22 | 与/或/异或/位清除、位域插入与提取、计数与位反转；位域类（`BFC`/`BFI`/`SBFX`/`UBFX`）只有 32 位形式。 |
| 移位 | 9 | 立即数移位与寄存器移位；16 位只有 `LSL`/`LSR`/`ASR` 的立即数形式，`ROR`/`RRX` 只有 32 位。 |
| 字节序与扩展 | 7 | 字节/半字重排与符号/零扩展；带 `A` 的累加扩展（`SXTAB` 等）属于 DSP 扩展，见 §4.11。 |
| 移动与常量 | 5 | 寄存器移动、16 位常量构造（`MOVW` 走 `MOV` 立即数编码 + `MOVT` 拼高半字）。 |
| 乘法与除法 | 9 | 32 位乘法、长乘法与有符号/无符号除法；`SDIV`/`UDIV` 的除零行为由 `CCR.DIV_0_TRP` 控制。 |
| 加载与存储 | 49 | 按宽度/符号扩展/寻址方式拆成大量形式；含独占访问、非特权访问、多寄存器与预加载提示。 |
| 状态、屏障与调试 | 20 | 特殊寄存器、条件块、屏障、提示、断点与异常生成；`CPS`/`MRS`/`MSR` 的完整定义在 B5。 |
| 协处理器 | 8 | 通用协处理器接口；CP10/CP11 被浮点扩展占用，访问前要由 `CPACR` 打开。 |
| DSP 扩展（饱和与 SIMD） | 69 | Armv7E-M 才有的饱和/并行 SIMD/乘累加指令；纯 Armv7-M 上执行会 UNDEFINED。 |
| 浮点扩展 | 37 | FPv4-SP（单精度）或 FPv5（可含双精度）；所有 FP 指令都是 32 位编码，使用 S0–S31/D0–D15。 |

## 2. 指令集的边界

Armv7-M 是 **Thumb-only** profile：没有 ARM 状态，所有指令都是 Thumb/Thumb-2 编码（A1-21）。在此基础上叠加两种可选扩展：

- **DSP 扩展**：实现后称为 **Armv7E-M**，增加饱和运算、并行 SIMD 与乘累加（A1-22）。
- **浮点扩展**：**FPv4-SP**（仅单精度）或 **FPv5**（可含双精度），指令助记符以 `V` 开头（A1-22）。

这也是读指令清单时最容易混淆的一点：`QADD`/`SMLAD` 这类指令在纯 Armv7-M 上不存在（UNDEFINED），而 `VADD` 是否可用取决于 FP 扩展版本。本文的“扩展”列直接取自 A7 每条指令的 `Encoding` 标注。

## 3. 编码体系

### 3.1 16 位编码

32 位指令流中，若一个半字的 **bits[15:11] 不是 `11101`/`11110`/`11111`**，它就是一条 16 位指令（A5-126）。16 位空间按高 5–6 位分成若干组（A5-129 表 A5-1）：

| opcode | 指令组 |
| --- | --- |
| `00xxxx` | 移位（立即数）、加、减、移动、比较 |
| `010000` | 数据处理（16 位 ALU） |
| `010001` | 特殊数据指令、分支与交换 |
| `01001x` | 从字面量池加载（`LDR` literal） |
| `0101xx` / `011xxx` / `100xxx` | 单寄存器加载/存储 |
| `10100x` / `10101x` | `ADR` / `ADD SP` 相对寻址 |
| `1011xx` | 杂项（`PUSH`、`CPS`、`BKPT`、提示等） |
| `11000x` / `11001x` | `STM` / `LDM` 多寄存器 |
| `1101xx` | 条件分支与 `SVC` |
| `11100x` | 无条件分支 `B` |

16 位形式的价值是**代码密度**：同样语义通常比 32 位短 2 字节，但寄存器基本限制在 `R0–R7`（`ADD`/`CMP`/`MOV` 的高寄存器形式例外），立即数也更小。

### 3.2 32 位编码

32 位指令由两个连续半字组成，第一个半字的 bits[15:11] 为 `11101`/`11110`/`11111`（A5-126）。第一半字里的 `op1`/`op2`/`op` 字段决定指令大类（A5-137 表 A5-9）：

| op1 | op2 | op | 指令类 |
| --- | --- | --- | --- |
| `01` | `00xx0xx` | x | 多寄存器加载/存储 |
| `01` | `00xx1xx` | x | 双字/独占访问、表分支 |
| `01` | `01xxxxx` | x | 数据处理（寄存器移位） |
| `01` | `1xxxxxx` | x | 协处理器 |
| `10` | `x0xxxxx` | 0 | 数据处理（修改立即数） |
| `10` | `x1xxxxx` | 0 | 数据处理（纯二进制立即数） |
| `10` | `xxxxxxx` | 1 | 分支与杂项控制 |
| `11` | `000xxx0` | x | 单寄存器存储 |
| `11` | `00xx001` | x | 加载字节 + 内存提示 |
| `11` | `00xx011` | x | 加载半字 + 内存提示 |
| `11` | `00xx101` | x | 加载字 |
| `11` | `010xxxx` | x | 数据处理（寄存器） |
| `11` | `0110xxx` | x | 乘法、乘累加、绝对差 |
| `11` | `0111xxx` | x | 长乘、长乘累加、除法 |
| `11` | `1xxxxxx` | x | 协处理器 |

32 位形式带来的能力：12 位立即数、全 16 个寄存器、`.W` 宽形式、DSP/FP 指令，以及 16 位版本不存在的操作（`BFC`、`CLZ`、`RBIT`、`MOVT`、屏障等）。

### 3.3 立即数与偏移

| 形式 | 字段 | 典型指令 / 范围 |
| --- | --- | --- |
| 3/8 位小立即数 | `imm3`、`imm8` | 16 位 `ADD`/`SUB`/`MOV`/`CMP` |
| SP 相对 | `imm7`、`imm8` | `ADD/SUB SP`、`LDR/STR [SP]` |
| 12 位立即数 | `imm12` | 32 位 `ADDW`/`SUBW`/`MOVW`/`LDR`/`STR` |
| 修改立即数 | `i:imm3:imm8`（12 位） | `AND/ORR/EOR/BIC/ADC/SBC/RSB`，经 `ThumbExpandImm` 展开（A5-139） |
| 字面量偏移 | `imm8`/`imm12` | `LDR` literal，±4095 字节 |
| 分支偏移 | `imm6:imm11` 等 | `B` ±1 MB、`BL` ±16 MB、`CBZ` 前向 0–126 字节 |

“修改立即数”是 32 位 ALU 指令的关键设计：12 位编码能表示大量常用常量（8 位值循环扩展 + 可选移位），但不能表示任意 12 位数。汇编器会拒绝无法编码的常量，这正是 `MOVW`/`MOVT` 存在的原因。

### 3.4 条件执行与 IT

Thumb 里只有 **16 位条件分支** 自带条件码；其余指令要条件执行必须放进 **IT 块**（A4-103）：

- `IT` 最多覆盖 **4 条**后续指令，`T`/`E` 决定每条用首条件还是其反条件（A7-236）。
- IT 块内 16 位指令（`CMP`/`CMN`/`TST` 除外）**不更新标志位**，这是与 IT 块外的一个重要差别。
- 不允许跳入 IT 块中间（异常返回除外）。
- `AL` 条件可以让 IT 块只起“关闭标志更新”的作用。

### 3.5 寄存器与对齐限制

- 16 位形式的通用寄存器操作基本限 `R0–R7`；高寄存器形式（`ADD`/`CMP`/`MOV`）可以到 `R0–R15`，但涉及 `SP`/`PC` 时有额外限制，违反时是 UNPREDICTABLE。
- `PC` 作为基址时按 4 字节对齐；16 位 `LDR` literal 的偏移是 4 的倍数（32 位形式是 12 位字节偏移）；`LDM`/`STM` 要求字对齐。
- 未对齐访问是否允许由 `CCR.UNALIGN_TRP` 与内存类型决定；独占访问要求对齐。
- `BX`/`BLX` 的目标 bit[0] 决定状态：Armv7-M 只有 Thumb，试图切到 ARM 状态会在目标指令上产生异常（A7-215/A7-214）。

## 4. 分类整理

下面 12 个类别覆盖全部 263 条。每条给出 A7 小节号、位宽、扩展、编码个数、异常与页码；`异常` 列的 `None.` 表示该指令本身不产生同步异常（内存访问仍可能因 MPU/总线产生故障）。

### 4.1 分支、调用与查表（6）

改变控制流；`B`/`BL` 是 PC 相对，`BX`/`BLX` 用寄存器且带状态位，`CBZ`/`CBNZ` 只能前向，`TBB`/`TBH` 用表做跳转。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 12 | B | 16/32 | 基础 | 4 | None. | 205 |
| 18 | BL | 32 | 基础 | 1 | None. | 213 |
| 19 | BLX (register) | 16 | 基础 | 1 | UsageFault. | 214 |
| 20 | BX | 16 | 基础 | 1 | UsageFault. | 215 |
| 21 | CBNZ, CBZ | 16 | 基础 | 1 | None. | 216 |
| 185 | TBB, TBH | 32 | 基础 | 1 | MemManage, BusFault, UsageFault. | 416 |

### 4.2 算术运算（22）

加减、比较与饱和运算；多数同时有 16 位窄形式和 32 位宽形式，`S` 后缀决定是否更新 APSR，`SSAT`/`USAT` 饱和时置 APSR.Q。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ADC (immediate) | 32 | 基础 | 1 | None. | 187 |
| 2 | ADC (register) | 16/32 | 基础 | 2 | None. | 188 |
| 3 | ADD (immediate) | 16/32 | 基础 | 4 | None. | 190 |
| 4 | ADD (register) | 16/32 | 基础 | 3 | None. | 192 |
| 5 | ADD (SP plus immediate) | 16/32 | 基础 | 4 | None. | 194 |
| 6 | ADD (SP plus register) | 16/32 | 基础 | 3 | None. | 196 |
| 7 | ADR | 16/32 | 基础 | 3 | None. | 198 |
| 25 | CMN (immediate) | 32 | 基础 | 1 | None. | 221 |
| 26 | CMN (register) | 16/32 | 基础 | 2 | None. | 222 |
| 27 | CMP (immediate) | 16/32 | 基础 | 2 | None. | 223 |
| 28 | CMP (register) | 16/32 | 基础 | 3 | None. | 224 |
| 87 | NEG | 32 | 基础 | 0 | None. | 305 |
| 119 | RSB (immediate) | 16/32 | 基础 | 2 | None. | 341 |
| 120 | RSB (register) | 32 | 基础 | 1 | None. | 342 |
| 124 | SBC (immediate) | 32 | 基础 | 1 | None. | 346 |
| 125 | SBC (register) | 16/32 | 基础 | 2 | None. | 347 |
| 152 | SSAT | 32 | 基础 | 1 | None. | 375 |
| 174 | SUB (immediate) | 16/32 | 基础 | 4 | None. | 402 |
| 175 | SUB (register) | 16/32 | 基础 | 2 | None. | 404 |
| 176 | SUB (SP minus immediate) | 16/32 | 基础 | 3 | None. | 406 |
| 177 | SUB (SP minus register) | 32 | 基础 | 1 | None. | 408 |
| 213 | USAT | 32 | 基础 | 1 | None. | 444 |

### 4.3 逻辑与位操作（22）

与/或/异或/位清除、位域插入与提取、计数与位反转；位域类（`BFC`/`BFI`/`SBFX`/`UBFX`）只有 32 位形式。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 8 | AND (immediate) | 32 | 基础 | 1 | None. | 200 |
| 9 | AND (register) | 16/32 | 基础 | 2 | None. | 201 |
| 13 | BFC | 32 | 基础 | 1 | None. | 207 |
| 14 | BFI | 32 | 基础 | 1 | None. | 208 |
| 15 | BIC (immediate) | 32 | 基础 | 1 | None. | 209 |
| 16 | BIC (register) | 16/32 | 基础 | 2 | None. | 210 |
| 24 | CLZ | 32 | 基础 | 1 | None. | 220 |
| 35 | EOR (immediate) | 32 | 基础 | 1 | None. | 232 |
| 36 | EOR (register) | 16/32 | 基础 | 2 | None. | 233 |
| 85 | MVN (immediate) | 32 | 基础 | 1 | None. | 303 |
| 86 | MVN (register) | 16/32 | 基础 | 2 | None. | 304 |
| 89 | ORN (immediate) | 32 | 基础 | 1 | None. | 307 |
| 90 | ORN (register) | 32 | 基础 | 1 | None. | 308 |
| 91 | ORR (immediate) | 32 | 基础 | 1 | None. | 309 |
| 92 | ORR (register) | 16/32 | 基础 | 2 | None. | 310 |
| 112 | RBIT | 32 | 基础 | 1 | None. | 334 |
| 126 | SBFX | 32 | 基础 | 1 | None. | 349 |
| 186 | TEQ (immediate) | 32 | 基础 | 1 | None. | 417 |
| 187 | TEQ (register) | 32 | 基础 | 1 | None. | 418 |
| 188 | TST (immediate) | 32 | 基础 | 1 | None. | 419 |
| 189 | TST (register) | 16/32 | 基础 | 2 | None. | 420 |
| 193 | UBFX | 32 | 基础 | 1 | None. | 424 |

### 4.4 移位（9）

立即数移位与寄存器移位；16 位只有 `LSL`/`LSR`/`ASR` 的立即数形式，`ROR`/`RRX` 只有 32 位。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | ASR (immediate) | 16/32 | 基础 | 2 | None. | 203 |
| 11 | ASR (register) | 16/32 | 基础 | 2 | None. | 204 |
| 68 | LSL (immediate) | 16/32 | 基础 | 2 | None. | 282 |
| 69 | LSL (register) | 16/32 | 基础 | 2 | None. | 283 |
| 70 | LSR (immediate) | 16/32 | 基础 | 2 | None. | 284 |
| 71 | LSR (register) | 16/32 | 基础 | 2 | None. | 285 |
| 116 | ROR (immediate) | 32 | 基础 | 1 | None. | 338 |
| 117 | ROR (register) | 16/32 | 基础 | 2 | None. | 339 |
| 118 | RRX | 32 | 基础 | 1 | None. | 340 |

### 4.5 字节序与扩展（7）

字节/半字重排与符号/零扩展；带 `A` 的累加扩展（`SXTAB` 等）属于 DSP 扩展，见 §4.11。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 113 | REV | 16/32 | 基础 | 2 | None. | 335 |
| 114 | REV16 | 16/32 | 基础 | 2 | None. | 336 |
| 115 | REVSH | 16/32 | 基础 | 2 | None. | 337 |
| 182 | SXTB | 16/32 | 基础 | 2 | None. | 413 |
| 184 | SXTH | 16/32 | 基础 | 2 | None. | 415 |
| 221 | UXTB | 16/32 | 基础 | 2 | None. | 452 |
| 223 | UXTH | 16/32 | 基础 | 2 | None. | 454 |

### 4.6 移动与常量（5）

寄存器移动、16 位常量构造（`MOVW` 走 `MOV` 立即数编码 + `MOVT` 拼高半字）。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 30 | CPY | 32 | 基础 | 0 | None. | 227 |
| 76 | MOV (immediate) | 16/32 | 基础 | 3 | None. | 291 |
| 77 | MOV (register) | 16/32 | 基础 | 3 | None. | 293 |
| 78 | MOV (shifted register) | 32 | 基础 | 0 | None. | 295 |
| 79 | MOVT | 32 | 基础 | 1 | None. | 296 |

### 4.7 乘法与除法（9）

32 位乘法、长乘法与有符号/无符号除法；`SDIV`/`UDIV` 的除零行为由 `CCR.DIV_0_TRP` 控制。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 74 | MLA | 32 | 基础 | 1 | None. | 289 |
| 75 | MLS | 32 | 基础 | 1 | None. | 290 |
| 84 | MUL | 16/32 | 基础 | 2 | None. | 302 |
| 127 | SDIV | 32 | 基础 | 1 | UsageFault. | 350 |
| 138 | SMLAL | 32 | 基础 | 1 | None. | 361 |
| 149 | SMULL | 32 | 基础 | 1 | None. | 372 |
| 195 | UDIV | 32 | 基础 | 1 | UsageFault. | 426 |
| 203 | UMLAL | 32 | 基础 | 1 | None. | 434 |
| 204 | UMULL | 32 | 基础 | 1 | None. | 435 |

### 4.8 加载与存储（49）

按宽度/符号扩展/寻址方式拆成大量形式；含独占访问、非特权访问、多寄存器与预加载提示。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 41 | LDM, LDMIA, LDMFD | 16/32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 242 |
| 42 | LDMDB, LDMEA | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 244 |
| 43 | LDR (immediate) | 16/32 | 基础 | 4 | UsageFault, MemManage, BusFault. | 246 |
| 44 | LDR (literal) | 16/32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 248 |
| 45 | LDR (register) | 16/32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 250 |
| 46 | LDRB (immediate) | 16/32 | 基础 | 3 | MemManage, BusFault. | 252 |
| 47 | LDRB (literal) | 32 | 基础 | 1 | MemManage, BusFault. | 254 |
| 48 | LDRB (register) | 16/32 | 基础 | 2 | MemManage, BusFault. | 255 |
| 49 | LDRBT | 32 | 基础 | 1 | MemManage, BusFault. | 256 |
| 50 | LDRD (immediate) | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 257 |
| 51 | LDRD (literal) | 32 | 基础 | 1 | MemManage, BusFault. | 259 |
| 52 | LDREX | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 261 |
| 53 | LDREXB | 32 | 基础 | 1 | MemManage, BusFault. | 262 |
| 54 | LDREXH | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 263 |
| 55 | LDRH (immediate) | 16/32 | 基础 | 3 | UsageFault, MemManage, BusFault. | 264 |
| 56 | LDRH (literal) | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 266 |
| 57 | LDRH (register) | 16/32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 267 |
| 58 | LDRHT | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 269 |
| 59 | LDRSB (immediate) | 32 | 基础 | 2 | MemManage, BusFault. | 270 |
| 60 | LDRSB (literal) | 32 | 基础 | 1 | MemManage, BusFault. | 272 |
| 61 | LDRSB (register) | 16/32 | 基础 | 2 | MemManage, BusFault. | 273 |
| 62 | LDRSBT | 32 | 基础 | 1 | MemManage, BusFault. | 274 |
| 63 | LDRSH (immediate) | 32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 275 |
| 64 | LDRSH (literal) | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 277 |
| 65 | LDRSH (register) | 16/32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 278 |
| 66 | LDRSHT | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 280 |
| 67 | LDRT | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 281 |
| 94 | PLD (immediate) | 32 | 基础 | 2 | None. | 313 |
| 95 | PLD (literal) | 32 | 基础 | 1 | None. | 314 |
| 96 | PLD (register) | 32 | 基础 | 1 | None. | 315 |
| 97 | PLI (immediate, literal) | 32 | 基础 | 3 | None. | 316 |
| 98 | PLI (register) | 32 | 基础 | 1 | None. | 318 |
| 99 | POP | 16/32 | 基础 | 3 | UsageFault, MemManage, BusFault. | 319 |
| 101 | PUSH | 16/32 | 基础 | 3 | UsageFault, MemManage, BusFault. | 322 |
| 159 | STM, STMIA, STMEA | 16/32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 383 |
| 160 | STMDB, STMFD | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 385 |
| 161 | STR (immediate) | 16/32 | 基础 | 4 | UsageFault, MemManage, BusFault. | 386 |
| 162 | STR (register) | 16/32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 388 |
| 163 | STRB (immediate) | 16/32 | 基础 | 3 | MemManage, BusFault. | 389 |
| 164 | STRB (register) | 16/32 | 基础 | 2 | MemManage, BusFault. | 391 |
| 165 | STRBT | 32 | 基础 | 1 | MemManage, BusFault. | 392 |
| 166 | STRD (immediate) | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 393 |
| 167 | STREX | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 394 |
| 168 | STREXB | 32 | 基础 | 1 | MemManage, BusFault. | 395 |
| 169 | STREXH | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 396 |
| 170 | STRH (immediate) | 16/32 | 基础 | 3 | UsageFault, MemManage, BusFault. | 397 |
| 171 | STRH (register) | 16/32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 399 |
| 172 | STRHT | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 400 |
| 173 | STRT | 32 | 基础 | 1 | UsageFault, MemManage, BusFault. | 401 |

### 4.9 状态、屏障与调试（20）

特殊寄存器、条件块、屏障、提示、断点与异常生成；`CPS`/`MRS`/`MSR` 的完整定义在 B5。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 17 | BKPT | 16 | 基础 | 1 | DebugMonitor. | 212 |
| 23 | CLREX | 32 | 基础 | 1 | None. | 219 |
| 29 | CPS | 16 | 基础 | 1 | 见 B5 | 226 |
| 31 | CSDB | 32 | 基础 | 1 | None. | 228 |
| 32 | DBG | 32 | 基础 | 1 | None. | 229 |
| 33 | DMB | 32 | 基础 | 1 | None. | 230 |
| 34 | DSB | 32 | 基础 | 1 | None. | 231 |
| 37 | ISB | 32 | 基础 | 1 | None. | 235 |
| 38 | IT | 16 | 基础 | 1 | None. | 236 |
| 82 | MRS | 32 | 基础 | 1 | 见 B5 | 300 |
| 83 | MSR | 32 | 基础 | 1 | 见 B5 | 301 |
| 88 | NOP | 16/32 | 基础 | 2 | None. | 306 |
| 100 | PSSBB | 32 | 基础 | 1 | None | 321 |
| 129 | SEV | 16/32 | 基础 | 2 | None. | 352 |
| 155 | SSBB | 32 | 基础 | 1 | None | 378 |
| 178 | SVC | 16 | 基础 | 1 | SVCall. | 409 |
| 194 | UDF | 16/32 | 基础 | 2 | Undefined Instruction. | 425 |
| 261 | WFE | 16/32 | 基础 | 2 | None. | 504 |
| 262 | WFI | 16/32 | 基础 | 2 | None. | 505 |
| 263 | YIELD | 16/32 | 基础 | 2 | None. | 506 |

### 4.10 协处理器（8）

通用协处理器接口；CP10/CP11 被浮点扩展占用，访问前要由 `CPACR` 打开。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 22 | CDP, CDP2 | 32 | 基础 | 2 | UsageFault. | 217 |
| 39 | LDC, LDC2 (immediate) | 32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 238 |
| 40 | LDC, LDC2 (literal) | 32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 240 |
| 72 | MCR, MCR2 | 32 | 基础 | 2 | UsageFault. | 286 |
| 73 | MCRR, MCRR2 | 32 | 基础 | 2 | UsageFault. | 288 |
| 80 | MRC, MRC2 | 32 | 基础 | 2 | UsageFault. | 297 |
| 81 | MRRC, MRRC2 | 32 | 基础 | 2 | UsageFault. | 299 |
| 158 | STC, STC2 | 32 | 基础 | 2 | UsageFault, MemManage, BusFault. | 381 |

### 4.11 DSP 扩展（饱和与 SIMD）（69）

Armv7E-M 才有的饱和/并行 SIMD/乘累加指令；纯 Armv7-M 上执行会 UNDEFINED。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 93 | PKHBT, PKHTB | 32 | DSP | 1 | None. | 312 |
| 102 | QADD | 32 | DSP | 1 | None. | 324 |
| 103 | QADD16 | 32 | DSP | 1 | None. | 325 |
| 104 | QADD8 | 32 | DSP | 1 | None. | 326 |
| 105 | QASX | 32 | DSP | 1 | None. | 327 |
| 106 | QDADD | 32 | DSP | 1 | None. | 328 |
| 107 | QDSUB | 32 | DSP | 1 | None. | 329 |
| 108 | QSAX | 32 | DSP | 1 | None. | 330 |
| 109 | QSUB | 32 | DSP | 1 | None. | 331 |
| 110 | QSUB16 | 32 | DSP | 1 | None. | 332 |
| 111 | QSUB8 | 32 | DSP | 1 | None. | 333 |
| 121 | SADD16 | 32 | DSP | 1 | None. | 343 |
| 122 | SADD8 | 32 | DSP | 1 | None. | 344 |
| 123 | SASX | 32 | DSP | 1 | None. | 345 |
| 128 | SEL | 32 | DSP | 1 | None. | 351 |
| 130 | SHADD16 | 32 | DSP | 1 | None. | 353 |
| 131 | SHADD8 | 32 | DSP | 1 | None. | 354 |
| 132 | SHASX | 32 | DSP | 1 | None. | 355 |
| 133 | SHSAX | 32 | DSP | 1 | None. | 356 |
| 134 | SHSUB16 | 32 | DSP | 1 | None. | 357 |
| 135 | SHSUB8 | 32 | DSP | 1 | None. | 358 |
| 136 | SMLABB, SMLABT, SMLATB, SMLATT | 32 | DSP | 1 | None. | 359 |
| 137 | SMLAD, SMLADX | 32 | DSP | 1 | None. | 360 |
| 139 | SMLALBB, SMLALBT, SMLALTB, SMLALTT | 32 | DSP | 1 | None. | 362 |
| 140 | SMLALD, SMLALDX | 32 | DSP | 1 | None. | 363 |
| 141 | SMLAWB, SMLAWT | 32 | DSP | 1 | None. | 364 |
| 142 | SMLSD, SMLSDX | 32 | DSP | 1 | None. | 365 |
| 143 | SMLSLD, SMLSLDX | 32 | DSP | 1 | None. | 366 |
| 144 | SMMLA, SMMLAR | 32 | DSP | 1 | None. | 367 |
| 145 | SMMLS, SMMLSR | 32 | DSP | 1 | None. | 368 |
| 146 | SMMUL, SMMULR | 32 | DSP | 1 | None. | 369 |
| 147 | SMUAD, SMUADX | 32 | DSP | 1 | None. | 370 |
| 148 | SMULBB, SMULBT, SMULTB, SMULTT | 32 | DSP | 1 | None. | 371 |
| 150 | SMULWB, SMULWT | 32 | DSP | 1 | None. | 373 |
| 151 | SMUSD, SMUSDX | 32 | DSP | 1 | None. | 374 |
| 153 | SSAT16 | 32 | DSP | 1 | None. | 376 |
| 154 | SSAX | 32 | DSP | 1 | None. | 377 |
| 156 | SSUB16 | 32 | DSP | 1 | None. | 379 |
| 157 | SSUB8 | 32 | DSP | 1 | None. | 380 |
| 179 | SXTAB | 32 | DSP | 1 | None. | 410 |
| 180 | SXTAB16 | 32 | DSP | 1 | None. | 411 |
| 181 | SXTAH | 32 | DSP | 1 | None. | 412 |
| 183 | SXTB16 | 32 | DSP | 1 | None. | 414 |
| 190 | UADD16 | 32 | DSP | 1 | None. | 421 |
| 191 | UADD8 | 32 | DSP | 1 | None. | 422 |
| 192 | UASX | 32 | DSP | 1 | None. | 423 |
| 196 | UHADD16 | 32 | DSP | 1 | None. | 427 |
| 197 | UHADD8 | 32 | DSP | 1 | None. | 428 |
| 198 | UHASX | 32 | DSP | 1 | None. | 429 |
| 199 | UHSAX | 32 | DSP | 1 | None. | 430 |
| 200 | UHSUB16 | 32 | DSP | 1 | None. | 431 |
| 201 | UHSUB8 | 32 | DSP | 1 | None. | 432 |
| 202 | UMAAL | 32 | DSP | 1 | None. | 433 |
| 205 | UQADD16 | 32 | DSP | 1 | None. | 436 |
| 206 | UQADD8 | 32 | DSP | 1 | None. | 437 |
| 207 | UQASX | 32 | DSP | 1 | None. | 438 |
| 208 | UQSAX | 32 | DSP | 1 | None. | 439 |
| 209 | UQSUB16 | 32 | DSP | 1 | None. | 440 |
| 210 | UQSUB8 | 32 | DSP | 1 | None. | 441 |
| 211 | USAD8 | 32 | DSP | 1 | None. | 442 |
| 212 | USADA8 | 32 | DSP | 1 | None. | 443 |
| 214 | USAT16 | 32 | DSP | 1 | None. | 445 |
| 215 | USAX | 32 | DSP | 1 | None. | 446 |
| 216 | USUB16 | 32 | DSP | 1 | None. | 447 |
| 217 | USUB8 | 32 | DSP | 1 | None. | 448 |
| 218 | UXTAB | 32 | DSP | 1 | None. | 449 |
| 219 | UXTAB16 | 32 | DSP | 1 | None. | 450 |
| 220 | UXTAH | 32 | DSP | 1 | None. | 451 |
| 222 | UXTB16 | 32 | DSP | 1 | None. | 453 |

### 4.12 浮点扩展（37）

FPv4-SP（单精度）或 FPv5（可含双精度）；所有 FP 指令都是 32 位编码，使用 S0–S31/D0–D15。

| # | 指令 / 形式 | 位宽 | 扩展 | 编码 | 异常 | 页 |
| --- | --- | --- | --- | --- | --- | --- |
| 224 | VABS | 32 | FP | 1 | Undefined Instruction. | 455 |
| 225 | VADD | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, Overflow, Underflow, and Inexact. | 456 |
| 226 | VCMP, VCMPE | 32 | FP | 2 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Input Denormal. NaNs | 457 |
| 227 | VCVTA, VCVTN, VCVTP, and VCVTM | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Input Denormal, and Inexact. | 459 |
| 228 | VCVT, VCVTR (between floating-point and integer) | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, and Inexact. | 461 |
| 229 | VCVT (between floating-point and fixed-point) | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, and Inexact. | 463 |
| 230 | VCVT (between double-precision and single-precision) | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, Overflow, Underflow, and Inexact. | 465 |
| 231 | VCVTB, VCVTT | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Input Denormal, Overflow, Underflow, and Inexact. | 466 |
| 232 | VDIV | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Division by Zero, Overflow, Underflow, Inexact… | 468 |
| 233 | VFMA, VFMS | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, Overflow, Underflow, and Inexact. | 469 |
| 234 | VFNMA, VFNMS | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, Overflow, Underflow, and Inexact. | 470 |
| 235 | VLDM | 32 | FP | 2 | Undefined Instruction, UsageFault, MemManage fault, BusFault. | 471 |
| 236 | VLDR | 32 | FP | 2 | Undefined Instruction, UsageFault, MemManage fault, BusFault. | 473 |
| 237 | VMAXNM, VMINNM | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Inexact. | 475 |
| 238 | VMLA, VMLS | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, Overflow, Underflow, and Inexact. | 476 |
| 239 | VMOV (immediate) | 32 | FP | 1 | Undefined Instruction. | 478 |
| 240 | VMOV (register) | 32 | FP | 1 | Undefined Instruction. | 479 |
| 241 | VMOV (Arm core register to scalar) | 32 | FP | 1 | Undefined Instruction. | 480 |
| 242 | VMOV (scalar to Arm core register) | 32 | FP | 1 | Undefined Instruction. | 481 |
| 243 | VMOV (between Arm core register and single-precision register) | 32 | FP | 1 | Undefined Instruction. | 482 |
| 244 | VMOV (between two Arm core registers and two single-precision registers) | 32 | FP | 1 | Undefined Instruction. | 483 |
| 245 | VMOV (between two Arm core registers and a doubleword register) | 32 | FP | 1 | Undefined Instruction. | 484 |
| 246 | VMRS | 32 | FP | 1 | Undefined Instruction. | 485 |
| 247 | VMSR | 32 | FP | 1 | Undefined Instruction. | 486 |
| 248 | VMUL | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, Overflow, Underflow, and Inexact. | 487 |
| 249 | VNEG | 32 | FP | 1 | Undefined Instruction. | 488 |
| 250 | VNMLA, VNMLS, VNMUL | 32 | FP | 2 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Overflow, Underflow, Inexact, Input Denormal. | 489 |
| 251 | VPOP | 32 | FP | 2 | Undefined Instruction, UsageFault, MemManage fault, BusFault. | 491 |
| 252 | VPUSH | 32 | FP | 2 | Undefined Instruction, UsageFault, MemManage fault, BusFault. | 492 |
| 253 | VRINTA, VRINTN, VRINTP, and VRINTM | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Overflow, and Underflow. | 493 |
| 254 | VRINTX | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Overflow, Underflow. | 495 |
| 255 | VRINTZ, VRINTR | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Overflow, Underflow. | 496 |
| 256 | VSEL | 32 | FP | 1 | Undefined Instruction. | 497 |
| 257 | VSQRT | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Invalid Operation, Inexact, Input Denormal. | 498 |
| 258 | VSTM | 32 | FP | 2 | Undefined Instruction, UsageFault, MemManage fault, BusFault. | 499 |
| 259 | VSTR | 32 | FP | 2 | Undefined Instruction, UsageFault, MemManage fault, BusFault. | 501 |
| 260 | VSUB | 32 | FP | 1 | Undefined Instruction. Floating-point exceptions: Input Denormal, Invalid Operation, Overflow, Underflow, and Inexact. | 503 |

## 5. 别名、伪指令与废弃形式

A7.7 里有几条指令本身没有独立编码，只是别名：

- **`CPY`** = `MOV (register)`（pre-UAL 写法）；**`NEG`** = `RSB (immediate)` 且立即数为 0；**`MOV (shifted register)`** 是 `ASR`/`LSL`/`LSR`/`ROR`/`RRX` 的同义词（A7-227、A7-305、A7-295）。
- **`IT`** 的 `T`/`E` 组合与 `firstcond` 一起决定掩码；`IT` 的编码只有 16 位一种。

D3 列出了仍然保留但**强烈不建议使用**的形式（D3-778）：4 字节栈对齐（`CCR.STKALIGN`）、不压 `LR` 的上下文切换、同时置 `DWT_CTRL.PCSAMPLENA` 与 `CYCEVTENA`，以及 5 条 Thumb 特殊用法（16 位 `ADD`/`CMP` 用 `SP`/`PC`、16 位 `STM` 回写、`MSR` 的 `APSR` 简写等）。

## 6. 汇编器与反汇编器视角

**汇编时**，同一语义常有窄/宽两种编码，汇编器默认选窄的（代码密度优先），并允许用后缀干预：

- `.W` 强制 32 位宽编码，`.N` 强制 16 位窄编码（若不存在则报错）。
- `S` 后缀控制是否更新 APSR；`<c>` 条件后缀只在 IT 块内或分支上合法。
- 超出窄编码范围的立即数/偏移会自动改用宽编码，例如 `ADD r0, r0, #0x1234` 只能编成 32 位。

**反汇编时**，第一步不是查助记符，而是判断宽度：读半字，看 bits[15:11] 是否落在 `11101/11110/11111`；是则再读第二个半字组成 32 位指令，否则按 16 位表解码（A5-126）。之后才是按 opcode 分组查表。PC 相对指令（`B`/`BL`/`ADR`/`LDR literal`）要把当前 PC 对齐到 4 字节再加偏移，这是反汇编输出与源码地址对不上的常见原因。

## 7. 统计

- 只有 1 个编码的指令：177 条；2 个：63 条；3 个：14 条；≥4 个：6 条；0 个（纯别名）3 条：CPY、MOV (shifted register)、NEG。
- 编码最多的形式：ADD (immediate)、ADD (SP plus immediate)、B、LDR (immediate)、STR (immediate)、SUB (immediate)。
- 仅 16 位的 7 条：BKPT、BLX (register)、BX、CBNZ, CBZ、CPS、IT、SVC。
- 仅 32 位的条目占多数，原因是位域、屏障、DSP、FP、协处理器与大部分加载/存储变体都只有宽编码。

## 8. 数据清单与用法

源目录中的 `Armv7M_instruction_catalog.csv` 与本文表格同源，列为：`A7小节, 指令/形式, 位宽, 扩展, 编码数, 异常, 页`（CSV 未随笔记收录）。需要机器可读清单时，可按这七列从 §4 的分类表重建；原始 CSV 若在手边，也可以直接导入表格软件。它适合用来生成反汇编器的助记符表、写覆盖率工具、做指令选择统计。这些指令分别能触发哪类 ETM 事件（地址匹配 / 数据匹配 / 架构异常），属于 ETM 事件资源的配置问题，见《[Armv7-M ETM 事件与指令](<armv7-m-etm-events-and-instructions.md>)》。

> 说明：位宽由 A7 每条指令的编码图逐个判定（16 位/32 位），并与 A5 的编码表交叉核对；`扩展` 取自编码标注（`Armv7E-M` / `FPv4-SP, FPv5`）；`异常` 取自 A7 的 `Exceptions` 小节；别名条目按其目标指令的编码计。

## 9. 手册中的位置：Part A 与附录 D

本篇对应 A4–A7；A1–A3 提供指令运行的上下文，附录 D2/D3/D6–D8 是查表与语义工具。整本手册的四部分比例、Part C 调试与 Part B 异常模型的位置见《[Arm 外部调试](arm-external-debugging.md)》§9。

**Part A 的七章**（488 页，占正文 59%）：

| 章 | 页 | 页数 | 内容 |
| --- | --- | ---: | --- |
| A1 Introduction | A1-20 | 4 | A/R/M profile 分工；Armv7-M 是 Thumb-only；DSP 扩展叫 Armv7E-M，浮点扩展分 FPv4-SP/FPv5 |
| A2 Application Level Programmers' Model | A2-24 | 40 | 数据类型与算术、寄存器与执行状态、异常概览、FP 扩展、协处理器支持 |
| A3 Memory Model | A3-64 | 38 | 4 GB 地址空间、对齐、大小端、独占访问、内存类型、访问权限、内存序、cache 层次 |
| A4 Instruction Set | A4-102 | 24 | 指令分类总览、UAL 汇编语法、hint 指令、DSP/FP 指令清单 |
| A5 Thumb Encoding | A5-126 | 34 | 16/32 位 Thumb 编码；32 位指令由两个半字组成，第一个半字决定长度 |
| A6 FP Encoding | A6-160 | 12 | 浮点指令编码、寄存器编码、扩展寄存器传输 |
| A7 Instruction Details | A7-172 | 336 | 263 个指令小节；编码图 → 汇编语法 → 操作伪代码 → 异常 |

**A2/A3 里与读指令有关的点：**

- A2 的执行状态：Thread/Handler 两种模式、特权/非特权两级；`CONTROL`、`IPSR`、`EPSR` 合成 `xPSR`；FP 扩展把 `S0–S31`、`FPSCR` 纳入上下文，异常进出是否压栈由 `FPCCR` 控制。
- A3.4 的独占访问：`LDREX`/`STREX`/`CLREX` 的语义基础——local monitor 管本核，global monitor 管共享域，任何其它 observer 写同一地址都会让 `STREX` 失败。
- A3.5 只有三种内存类型（Normal、Device、Strongly-ordered）；A3.8 的 cache 是可选实现（M3/M4 通常没有，M7 有 I-cache/D-cache）。

**A7 怎么用**：每条指令一节，格式固定为**编码图 → 汇编语法 → 操作伪代码 → 异常**。写反汇编器/模拟器逐条读；写编译器后端读指令选择相关的那些；排查诡异行为当字典查。本篇 §4 已把 263 条按 12 类整理，不必通读 A7。

**附录 D 里与指令有关的：**

| 附录 | 页 | 内容 |
| --- | --- | --- |
| D2 Legacy Instruction Mnemonics | D2-770 | pre-UAL 与 UAL 的对照表 |
| D3 Deprecated Features | D3-778 | 已废弃但仍保留的特性（4 字节栈对齐、16 位 ADD/CMP 用 SP/PC 等） |
| D6 Pseudocode Definition | D6-804 | 伪代码语言定义（类型、表达式、语句） |
| D7 Pseudocode Index | D7-828 | 伪代码函数/运算符索引 |
| D8 Register Index | D8-842 | 寄存器索引（含调试寄存器），最快的查表入口 |

D6/D7 是“读语义”的工具：A7 的每条操作都用这套伪代码写，想精确理解未对齐访问、饱和、异常返回等边界行为，读伪代码比读散文可靠；D6 也足够实现一个指令级模拟器。

**写编译器/汇编器/反汇编器/模拟器的读法**：A4、A5、A6、A7（逐条）、D2、B4（CPUID）；模拟器再加 D6/D7、B2（内存模型）、B1.5（异常）。A2/A3 的细节与 D1/D4 可以跳过。

三个容易忽略的点：D3 的废弃特性每条都可能咬人；A7 用 “Armv7E-M” 标注 DSP 指令、用 `V` 前缀标 FP 指令；32 位 Thumb 指令是两个半字，反汇编器与断点设置都依赖这个规则（§3.2 已展开）。

## 10. Clang / LLD 交叉编译视角（实测摘录）

结合 Clang/LLD 23 面向 Cortex-M4F（`--target=thumbv7em-none-eabihf -mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard`）的实测，以下三条工具链行为与本篇指令集和系统模型直接对应：

1. **硬浮点 FMA 与 `-fno-math-errno`**：调用 `__builtin_fmaf` / `fmaf` 时，若未指定 `-fno-math-errno`，Clang 为维护 `errno` 会保守生成 `bl fmaf` 库调用；开启 `-fno-math-errno` 后直接下沉为单条硬件指令 `vfma.f32`，并与 Thumb-2 `IT` 条件块紧凑配合：
   ```asm
   vfma.f32      s2, s0, s1
   subs          r2, #3
   cmp           r0, #0
   it            gt
   addgt         r2, r1, #5
   vmov          s0, r2
   vcvt.f32.s32  s0, s0
   vadd.f32      s0, s2, s0
   bx            lr
   ```
2. **嵌入式链接脚本 Flash LMA vs RAM VMA**：经 `ld.lld -T stm32.ld` 链接裸机镜像后，`llvm-readelf -S -l` 可观测到入口点最低位 `bit[0]=1`（如 `0x08000019`，标识 Thumb 状态）、`.isr_vector` 固定于 Flash 起点 `0x08000000`，而 `.data` 的运行地址 `VMA = 0x20000000`（RAM）与加载地址 `LMA = 0x0800xxxx`（Flash）严格分离，由 `Reset_Handler` 启动时搬运。
3. **ROPI / RWPI 位置无关固件编码（`-fropi -frwpi`）**：无需 GOT 即可支持固件热补丁或独立加载——只读常量表经 `movw/movt` + `add r1, pc` 实现 PC 相对寻址（ROPI），读写数据经 `(sbrel)` 相对静态基址寄存器 **`r9`** 寻址（RWPI）：
   ```asm
   movw    r1, :lower16:(k_ro_table-(.LPC0_0+4))   @ ROPI: PC 相对定位只读表
   movt    r1, :upper16:(k_ro_table-(.LPC0_0+4))
   .LPC0_0:
   add     r1, pc
   ldr.w   r0, [r1, r0, lsl #2]
   movw    r1, :lower16:g_rw_state(sbrel)          @ RWPI: 相对静态基址 r9 寻址
   movt    r1, :upper16:g_rw_state(sbrel)
   ldr.w   r2, [r9, r1]
   ```

# 相关文档

- [Arm 外部调试](arm-external-debugging.md) — 调试架构与内核寄存器：`DHCSR`/`DCRSR` 的停机与取寄存器、FPB/DWT 的断点与观察点，最终都落在本篇的 `BKPT`、`LDR`/`STR` 与异常入口指令上。
- [Armv7-M Trace解析](<armv7-m-trace.md>) — 指令 trace 与事件 trace：ETM 解码要按本篇的指令长度与 IT 块前进，ITM/DWT 的异常与 PC 采样也要靠这里的编码表解释。
- [LLVM编译器分析](../../llvm/llvm-compiler-analysis.md) — 指令选择与后端：同一份 ISA 如何从 IR 变成机器码，可与本篇的编码分类对照。
- [嵌入式IDE可观测性](../embedded-ide-observability.md) — 反汇编视图与 ELF/DWARF：调试器把机器码还原成源码行时，宽度判定与 PC 相对寻址正是本篇 §6 的内容。
