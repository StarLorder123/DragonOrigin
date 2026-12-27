# Linking, Loading and Runtime ABI

本篇打通「编译器后端产出目标文件（`.o`）」与「操作系统/裸机装载进程、调试器接管运行时」之间的底层链路，系统讲解 **ELF 结构、符号决议、重定位与松弛、动态链接（PIC/GOT/PLT）、装载与 LMA/VMA 启动、TLS 模型以及跨架构调用约定（ABI）**。

全文所有关键机制均配有基于 **LLVM 23.1.6（`clang` / `ld.lld` / `llvm-readelf` / `llvm-objdump` / `llvm-nm` / `llvm-dwarfdump`）** 与 **RISC-V 白盒模拟器** 的实测证据（汇总自 `llvm_gap_lab` Suite A/F/H 与 `riscv_lab` Suite B）。

> 本文承上启下：上游衔接《[LLVM编译器分析](llvm-compiler-analysis.md)》（IR 优化与目标文件发射），下游衔接《[DWARF 5 调试信息与实践](../debuggers/dwarf-debug-info-and-practice.md)》《[LLDB解析](../debuggers/lldb.md)》与《[RISC-V架构与实验实践](../debuggers/risc-v/risc-v-architecture-and-lab-practice.md)》。

---

## 1. 全景视角：从目标文件到运行进程

单个 `.c` 文件经编译只生成孤立的可重定位目标文件（Relocatable Object，`.o`），外部函数和全局变量的真实地址此时全部是占位符 `0`。把多个 `.o` 拼装成可执行文件并最终在 CPU 上跑起来，要经过**链接（Linking）→ 装载（Loading）→ 运行时契约（Runtime ABI）**三道关卡：

```mermaid
flowchart LR
    OBJ["多个 .o / .a\n(Section 视图 · 未决重定位)"] --> LINK["静态链接器 ld.lld\n符号决议 · 节合并 · 重定位修补\n松弛(Relax) · GC/ICF · LTO"]
    LINK --> BIN["可执行 ELF / 共享库 .so\n(Segment 视图 · PT_LOAD)"]
    BIN --> LOAD["装载器 (OS ld.so / 裸机 crt0)\n映射虚拟页 · LMA->VMA 搬运\nGOT/PLT 绑定 · .init_array"]
    LOAD --> RUN["进程 / 裸机运行时\n调用约定(ABI) · 栈帧 · TLS"]
```

| 阶段 | 核心输入/输出 | 关注的核心问题 |
| --- | --- | --- |
| **链接期（Link-time）** | `.o` / `.a` / `.so` → 可执行 ELF / `.so` | 符号归谁定义？指令里的占位符填什么偏移？哪些死代码可裁剪？ |
| **装载期（Load-time）** | ELF `PT_LOAD` → 进程虚拟地址空间 / RAM | 权限如何按页隔离（`R E` vs `RW`）？动态符号何时绑定？`.data`/`.bss` 如何就位？ |
| **运行期（Runtime）** | 函数调用、跨模块调用、多线程访问 | 参数放寄存器还是栈？大结构体怎么返回？线程局部变量（TLS）如何寻址？ |

---

## 2. ELF 的双重视角：节（Section）与段（Segment）

ELF 文件同时维护两张表，服务于两个不同消费者：
- **节头表（Section Header Table，链接视图）**：供编译器、链接器和调试器使用，按语义细分为 `.text`（代码）、`.rodata`（只读常量）、`.data`（已初始化读写数据）、`.bss`（未初始化/零初始化数据）、`.symtab`（符号表）、`.rela.*`（重定位表）及自定义节（如 `__attribute__((section(".mysec")))`）。
- **程序头表（Program Header Table，执行视图）**：供 OS 内核或嵌入式装载器使用，将**相同内存权限**的多个节合并为少量 `PT_LOAD` **段（Segment）**，以 4KB 页对齐映射进内存，防止代码段被篡改（`W^X`）。

### 实证（A1：`llvm-readelf -S -l`）

对包含已初始化全局变量、4KB 未初始化数组 `int g_zero_buf[1024]`、只读字符串与自定义段 `.mysec` 的目标程序链接后观测：
- **权限严格分离**：代码与常量归入 `R E`（可读可执行）的 `PT_LOAD` 段；可写数据归入 `RW`（可读可写、不可执行）的 `PT_LOAD` 段。
- **`.bss` 不占磁盘空间**：含 `.bss` 的 `RW` 段实测 `FileSiz = 0x4 < MemSiz = 0x100c`（差值 **4104 字节**，精确对应 `g_zero_buf[1024]` 的 4096 字节加对齐）。装载器只需按 `MemSiz - FileSiz` 将尾部内存清零，无需在磁盘镜像中存储成千上万个 `0`。

---

## 3. 静态链接核心：符号决议、重定位与松弛

### 3.1 强/弱符号决议与静态库扫描规则（实证 A2）

链接器在合并所有 `.o` 的符号表时遵循以下决议规则：
1. **不允许多个强符号同名**：两个 `.o` 同时强定义 `int hook()` 时，`ld.lld` 直接报错 `duplicate symbol: hook`。
2. **强符号覆盖弱符号**：`strong.o` 中的强符号（`llvm-nm` 标记为 `T hook`）无告警覆盖 `weak.o` 中 `__attribute__((weak))` 定义的弱符号（`W hook`）——这是嵌入式中断向量表提供默认 `Default_Handler`、允许用户按需覆写的底层原理。
3. **静态库（`.a`）的扫描顺序差异**：
   - 传统 **GNU `ld`** 采用严格单向从左到右扫描：只有当前面已解析的 `.o` 存在未决符号（`U`）时，才会从后面的 `.a` 中提取成员；因此 `libfoo.a main.o` 会触发 `undefined reference`，必须写成 `main.o libfoo.a`（或加 `--start-group ... --end-group`）。
   - **实测发现**：**LLD（`ld.lld`）** 默认维护全局符号索引，允许单个 `.a` 排在 `.o` 之前成功解析（无须回溯参数），在从 LLD 迁回 GNU `ld` 的跨平台构建中需特别警惕这一行为差异。

### 3.2 静态重定位字节码修补（实证 A3）

编译器在编译 `caller.c` 时不知道外部函数 `callee` 的最终地址，只能在机器码中填入 `00 00 00 00` 占位，并在 `.rela.text` 中记录一条重定位项：

**链接前**（`llvm-objdump -dr caller.o`）：

```text
  1: 48 8b 05 00 00 00 00    movq (%rip), %rax      # R_X86_64_REX_GOTPCRELX ext_val-0x4
  d: e8 00 00 00 00          callq 0x12             # R_X86_64_PLT32 callee-0x4
 12: 89 05 00 00 00 00       movl %eax, (%rip)      # R_X86_64_PC32 g_res-0x4
```

**链接后**（`llvm-objdump -d a3.elf`）：

```text
  2011d1: 48 8d 05 38 20 00 00   leaq 0x2038(%rip), %rax   # 0x203210 <ext_val>
  2011dd: e8 1e 00 00 00         callq 0x201200 <callee>
  2011e2: 89 05 2c 20 00 00      movl %eax, 0x202c(%rip)   # 0x203214 <g_res>
```

对 `R_X86_64_PLT32` / `R_X86_64_PC32`，重定位公式为 $S + A - P$：
- `callq` 指令位于 `0x2011dd`（长 5 字节），重定位偏移位于 `P = 0x2011de`，加数 `A = -4`，目标 `<callee>` 地址 `S = 0x201200`；
- 写入的 4 字节小端偏移 = `0x201200 + (-4) - 0x2011de = 0x1e (30)`；
- CPU 执行时下一条指令 `RIP = 0x2011e2`，`0x2011e2 + 0x1e = 0x201200 == <callee>`，逐字节吻合。

### 3.3 链接器松弛（Linker Relaxation）：跨架构对照

链接器不仅“填空”，在确定最终布局后还会**原地重写甚至删除指令**以消除多余开销：

| 架构 | 触发重定位项 | 链接前保守序列 | 链接后松弛结果 | 收益 |
| --- | --- | --- | --- | --- |
| **x86-64**（A3 实测） | `R_X86_64_REX_GOTPCRELX` | `48 8b 05 ...`（`movq` 经 GOT 间接读指针） | `48 8d 05 ...`（`leaq` 直接 PC 相对算址） | 消除 1 次内存访存 |
| **RISC-V**（B2 实测） | `R_RISCV_HI20/LO12_I` + `R_RISCV_RELAX` | `lui a0, 0; lw a0, 0(a0)`（8 字节） | `lw a0, -0x800(gp)`（4 字节，`--relax-gp`） | 体积减半 + 少执行 1 条指令 |
| **RISC-V**（B2 实测） | `R_RISCV_CALL_PLT` + `R_RISCV_RELAX` | `auipc t1, 0; jr t1`（8 字节） | `j 0x80000000 <read_counter>`（4 字节） | 体积减半 + 少执行 1 条指令 |

> RISC-V 的松弛会真正改变代码段长度，因此链接器必须同步调整该点之后的所有符号地址与跳转偏移。

### 3.4 链接期瘦身（GC / ICF）与跨模块优化（LTO）

- **死代码裁剪与同构函数折叠（实证 H4）**：编译期加 `-ffunction-sections -fdata-sections` 将每个函数/数据放入独立节；链接期加 `--gc-sections` 从入口可达图出发直接剔除未被引用的 `dead_blob`；加 `--icf=all`（Identical Code Folding）将机器码完全相同的 `dup_fn_a` 与 `dup_fn_b` 折叠至**同一地址 `0x201160`**。
- **FullLTO vs ThinLTO（实证 A6）**：
  - 无 LTO 时跨翻译单元调用保留 `call <scale_add>`；
  - `-flto=full`（合并全部 IR bitcode 统一优化）与 `-flto=thin`（并行摘要导入）均能实现**跨模块内联**并彻底消除 `call`；
  - 配合 `-g` 时，DWARF 5 中完整生成 `DW_TAG_inlined_subroutine`、`DW_AT_abstract_origin` 与 `DW_OP_stack_value` 隐式表达式，确保调试器仍能还原被内联的调用栈与变量值。

---

## 4. 动态链接与位置无关代码（PIC / GOT / PLT）

### 4.1 为什么共享库需要 GOT 与 PLT

多个进程共享同一份 `.so` 的只读代码段（`.text`），但每个进程加载该 `.so` 的虚拟基址不同（ASLR）。如果 `.text` 中硬编码绝对地址，修改重定位会触发写时拷贝（COW）破坏共享。因此编译共享库必须开启 `-fPIC`（Position-Independent Code）：
- **数据访问走 GOT（Global Offset Table）**：`.text` 到 `.got` 的相对偏移在链接时即固定（PC 相对寻址），动态链接器 `ld.so` 只需在装载时往可写的 `.got` 表项填入真实地址。
- **函数调用走 PLT（Procedure Linkage Table）**：跨模块函数调用跳向 `.plt` 桩代码，桩代码从 `.got.plt` 取出目标函数地址并间接跳转。

### 4.2 延迟绑定（`-z lazy`）vs 立即绑定（`-z now` / Full RELRO）（实证 A4）

| 模式 | 链接选项 | 动态段特征（`llvm-readelf -d -r`） | 运行时行为与安全权衡 |
| --- | --- | --- | --- |
| **延迟绑定（Lazy）** | `-Wl,-z,lazy`（传统默认） | 存在 `.plt` 与 `R_X86_64_JUMP_SLOT`，无 `BIND_NOW` | 首次调用函数时由 `_dl_runtime_resolve` 解析并回写 `.got.plt`；启动快，但 `.got.plt` 运行期可写，存在 GOT 劫持风险 |
| **立即绑定（Now）** | `-Wl,-z,now`（配合 `-z,relro` 即 Full RELRO） | 动态段写入 `BIND_NOW` / `DF_1_NOW` | 进程启动时一次性解析全部外部符号，随后将 GOT 所在页 `mprotect` 为只读，彻底防御 GOT 覆写攻击 |

### 4.3 符号可见性与内部 PLT 消除（实证 A7）

ELF 动态链接遵循**符号介入（Symbol Interposition）**规则：即便 `public_api()` 调用的是同一个 `.so` 内的 `internal_helper()`，只要该符号默认导出（`default` visibility），主程序就有权用同名符号（或 `LD_PRELOAD`）劫持它，因此编译器被迫生成 `@plt` 间接跳转。

- **默认可见性**：`internal_helper` 进入 `.dynsym`，`public_api` 生成 `callq <internal_helper@plt>`。
- **开启 `-fvisibility=hidden`**（仅对公开 API 标 `__attribute__((visibility("default")))`）：`internal_helper` 从 `.dynsym` 移除，`.plt` 节被彻底消除，直接生成 5 字节 PC 相对调用 `callq 0x1240 <internal_helper>`——既提升性能又减小导出表攻击面。

### 4.4 嵌入式无 MMU 的位置无关模型：ROPI / RWPI（实证 F4）

在无 MMU 的 Cortex-M 微控制器上无法使用传统的动态链接器 + GOT 页映射，LLVM/ARM 提供两套独立选项：
- **`-fropi`（Read-Only Position Independence）**：只读代码与常量表通过 `movw/movt` + `add r1, pc` 进行 PC 相对寻址，固件可放在 Flash 任意偏移执行（支持 A/B 分区 OTA）。
- **`-frwpi`（Read-Write Position Independence）**：读写全局变量通过 `SBREL` 重定位配合静态基址寄存器 **`r9`** 偏移寻址，允许同一份代码对应多份独立 RAM 数据实例。

---

## 5. 程序装载、初始化段与嵌入式 LMA/VMA 启动

### 5.1 宿主环境启动链与 `.init_array` 优先级（实证 H2）

在 Linux ELF 可执行程序中，入口点并非 `main()`，而是 `_start`（由 `crt1.o` 提供）→ `__libc_start_main` → 遍历 `.init_array` 执行全局构造函数 → `main()` → 遍历 `.fini_array` 执行析构函数。

对 `__attribute__((constructor(101)))`、`constructor(200)` 与 `destructor(101)` 实测：
- 编译阶段 `.o` 中分别生成独立优先级节 `.init_array.101`、`.init_array.200` 与 `.fini_array.101`；
- 链接阶段 `ld.lld` 按优先级数字升序将它们合并进最终的 `.init_array` 与 `.fini_array`（0–100 保留给系统运行时）。

### 5.2 嵌入式裸机启动：LMA ≠ VMA 的双地址机制（实证 F2 & B3）

嵌入式固件烧录在只读的 **Flash / ROM** 中，但可写全局变量（`.data`）运行时必须在 **RAM** 中，因此链接脚本使用 `> RAM AT > ROM` 语法让 `.data` 同时拥有两个地址：
- **LMA（Load Memory Address，对应 ELF `PhysAddr`）**：镜像烧录在 Flash/ROM 中的初始值存放位置；
- **VMA（Virtual Memory Address，对应 ELF `VirtAddr`）**：程序运行时 CPU 实际读写的 RAM 地址。

**双架构实测对比**：
- **ARMv7-M（F2，`stm32.ld`）**：入口 `0x08000019`（Thumb 模式最低位 `bit[0]=1`）；中断向量表 `.isr_vector @ 0x08000000`；`.data` 的 `VMA = 0x20000000`（RAM）≠ `LMA = 0x080000ac`（Flash）。
- **RISC-V（B3，`bare_rom_ram.ld` + `crt0.S`）**：`llvm-readelf -l` 清晰显示 `.data` 段 `VirtAddr = 0x80000000`（RAM）而 `PhysAddr = 0x200000cc`（ROM）。在模拟器中按 `PhysAddr` 装载镜像并往 RAM `.bss` 预填脏数据 `0xDEADBEEF` 后，`crt0.S` 在 **71 条指令**内完成：
  1. 初始化栈指针 `sp` 与全局指针 `gp`（`__global_pointer$`，需包裹 `.option norelax` 防止自身被松弛）；
  2. 将 `.data` 从 `_sidata`（ROM）逐字搬运到 `_sdata.._edata`（RAM）；
  3. 将 `_sbss.._ebss`（RAM）清零；
  4. 跳转 C 入口 `bare_main()`，精确返回 `0x12345678`。

---

## 6. 线程局部存储（TLS）的三种访问模型（实证 H1）

对于 `_Thread_local` / `__thread` 变量，不同链接形态决定了寻址开销（x86-64 下由 `%fs` 段基址指向当前线程控制块 TCB）：

| TLS 模型 | 适用场景 | 实测 x86-64 汇编 | 访问开销 |
| --- | --- | --- | --- |
| **`local-exec`（LE）** | 主可执行程序直接访问自身 TLS 变量 | `movl %fs:g_tls_var@TPOFF, %eax` | **最低**：1 条指令，链接期直接算死相对 TCB 偏移 |
| **`initial-exec`（IE）** | 主程序或启动时即加载的 `.so` 访问外部 TLS | `movq g_tls_var@GOTTPOFF(%rip), %rax; movl %fs:(%rax), %eax` | **次低**：1 次 GOT 查表 + 1 次 `%fs` 寻址（不支持 `dlopen` 动态加载后扩展） |
| **`global-dynamic`（GD）** | 通用 `.so`（支持任意 `dlopen`） | `leaq g_tls_var@TLSGD(%rip), %rdi; callq __tls_get_addr@PLT` | **最高**：走 PLT 调用运行时函数按 `(module_id, offset)` 查表 |

> **性能实战**：若确定某动态库不会通过 `dlopen` 延迟加载，使用 `-ftls-model=initial-exec` 可消除 `__tls_get_addr@PLT` 调用，在高频日志/内存分配器（如 jemalloc/tcmalloc）热路径中收益显著。

---

## 7. 跨平台运行时 ABI 与调用约定对照（实证 A5 & B1）

ABI（Application Binary Interface）规定了**二进制层面的函数调用契约**，使不同编译器（GCC/Clang/MSVC）甚至不同语言（C/Rust/汇编）编译的目标文件可以无缝互调。

下表汇总 `llvm_gap_lab`（A5）与 `riscv_lab`（B1）对 4 大主流平台的实测对照：

| 维度 | System V AMD64（Linux/macOS） | Windows x64（Win64） | ARMv7-M Hard-Float（AAPCS） | RISC-V ILP32（psABI） |
| --- | --- | --- | --- | --- |
| **整型参数寄存器** | 6 个：`rdi, rsi, rdx, rcx, r8, r9` | 4 个：`rcx, rdx, r8, r9` | 4 个：`r0–r3` | 8 个：`a0–a7`（`x10–x17`） |
| **浮点参数寄存器** | 独立 8 个：`xmm0–xmm7` | **与整型共享前 4 槽**：`xmm0–xmm3` | 独立 16 个：`s0–s15`（硬浮点） | 独立 8 个：`fa0–fa7`（F/D 扩展） |
| **混合传参实测** | `sum_mixed(a1..a8, f1..f4)`：`a1..a6` 进整型寄存器，`f1..f4` 进 `xmm0..3` | `a1..a4` 占满前 4 槽后，`a5..a8` 落 `40..64(%rsp)`，**`f1` 被挤到栈上 `72(%rsp)`** | `a1..a4` 进 `r0..r3`，`f1..f4` 进 `s0..s3` | `sum10`：`a0..a7` 进寄存器，第 9–10 参落 `0(sp)`/`4(sp)` |
| **Shadow Space** | 无（有 128B Red Zone） | **调用者必须预留 32B**（位于返回地址之上） | 无 | 无 |
| **大结构体返回（`sret`）** | >16B 时由调用者经隐式 `rdi` 传出参指针 | >8B 时经隐式 `rcx` 传出参指针 | >4B 时经隐式 `r0` 传出参指针 | >2×XLEN（RV32 为 >8B）时经隐式 `a0` 传出参指针 |
| **Callee-saved（被调用者保存）** | `rbx, rbp, r12–r15` | `rbx, rbp, rdi, rsi, r12–r15, xmm6–xmm15` | `r4–r11, s16–s31`（及非叶子保存 `lr`） | `s0–s11`（及非叶子保存 `ra`） |
| **栈指针对齐** | `call` 前 16 字节对齐 | `call` 前 16 字节对齐 | 公共接口 8 字节对齐 | 16 字节对齐 |

---

## 8. 常用二进制诊断命令速查与相关文档

### 诊断命令速查

```bash
# 1. 查看 ELF 节表（Section）与程序头段映射（Segment / LMA vs VMA）
llvm-readelf -S -l target.elf

# 2. 查看动态段（NEEDED / BIND_NOW / INIT_ARRAY）与重定位表（GOT / PLT / TLS）
llvm-readelf -d -r target.so

# 3. 对比链接前 .o 重定位占位符与链接后实际修补字节码
llvm-objdump -dr caller.o
llvm-objdump -d target.elf

# 4. 查看符号表与强/弱/未定义状态（T=强定义, W=弱定义, U=未定义）
llvm-nm --defined-only -S target.elf

# 5. 检查跨模块 LTO 内联后的 DWARF 5 调试信息保留情况
llvm-dwarfdump --debug-info target.elf
```

### 相关文档

- [LLVM编译器分析](llvm-compiler-analysis.md) — 编译三段式、LLVM IR 优化 Pass、后端代码生成与 LLD 链接器源码机制
- [DWARF 5 调试信息与实践](../debuggers/dwarf-debug-info-and-practice.md) — 调试信息节布局、优化变量丢失与 `DW_OP_stack_value` 实证
- [LLDB解析](../debuggers/lldb.md) — 运行时进程装载、符号解析与栈展开引擎实现
- [Armv7-M 指令集解析](../debuggers/arm/armv7-m-instruction-set.md) — Cortex-M4F 交叉编译、Flash LMA/RAM VMA 与 ROPI/RWPI 实测
- [RISC-V架构与实验实践](../debuggers/risc-v/risc-v-architecture-and-lab-practice.md) — RISC-V ILP32 ABI、链接器松弛与裸机 `crt0.S` 完整实验
- [操作系统](../../04-computer-systems/operating-systems/operating-systems.md) — 进程地址空间、虚拟内存与系统启动基础
