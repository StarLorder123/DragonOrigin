# DWARF 5 Debug Info and Practice

> 本笔记将 DWARF 5 规范体系、LLVM 源码级调试元数据格式与六组端到端实测实验（最小示例、IR metadata 与 `dbg.declare`、`-O0`/`-O2` 优化丢失与 `debugify`/Assignment Tracking、MIR `DBG_VALUE` 与 `LiveDebugValues` 位置时间线、`-g`/`-g1`/`-gline-tables-only`/`-gsplit-dwarf` 体积与覆盖率实测、ASan+`llvm-symbolizer`/LLDB/AutoFDO 消费链）整合为一篇完整专题。
>
> **相关文档**：《[LLVM编译器分析](../llvm/llvm-compiler-analysis.md)》（编译器 IR/Pass/CodeGen 与 DWARF 5/源码级调试机制）、《[LLDB解析](lldb.md)》（调试器消费 DWARF、名称加速表与栈展开）、《[嵌入式IDE可观测性](embedded-ide-observability.md)》（第 5 章 ELF/DWARF 与栈回溯）。

## 文档结构

- **上篇：DWARF 5 标准与 LLVM 调试信息原理** — 概览、CU 与 DIE 树、属性与编码、全量 DWARF Sections、LLVM 调试元数据、变量片段、Debug Records、`DIExpression`、CodeGen 调试信息及 C/C++ 前端生成细节
- **下篇：DWARF 调试信息全链路实践报告（6 组实验实证）** — 从源文件到 DIE 树、IR metadata 与 `dbg.declare`、优化后变量去向与 Assignment Tracking、MIR 到 `.debug_loclists` 位置列表、调试信息体积 vs 覆盖率权衡、消费者实战（ASan/LLDB/AutoFDO）、综合结论及复现命令与术语表

---

## 上篇：DWARF 5 标准与 LLVM 调试信息原理

### DWARF 5 概览

#### 什么是 DWARF

DWARF (Debugging With Attributed Record Formats) 是一种标准的调试信息格式，广泛用于 Unix 系统和调试器（如 GDB、LLDB）。它定义了源代码与目标机器代码之间的映射关系。

#### DWARF 的设计目标

- **语言无关性**：支持任意编程语言
- **平台无关性**：跨平台兼容
- **可扩展性**：支持新的语言特性和调试需求
- **高效性**：优化的存储和快速的查找

#### DWARF 版本演进

| 版本 | 主要特性 |
|------|----------|
| DWARF 2 | 基础框架，64位支持 |
| DWARF 3 | 改进的类型系统，命名空间支持 |
| DWARF 4 | 压缩行号信息，优化的 DIE 编码 |
| DWARF 5 | 统一的字符串表，改进的范围列表，位置列表 |

---

### 核心概念

#### 编译单元 (Compilation Unit, CU)

编译单元是 DWARF 信息的基本组织单位，对应于一个源文件的编译结果。

```
+---------------------------+
|   Compilation Unit        |
|  +---------------------+  |
|  | DIE Tree            |  |
|  | (调试信息入口树)     |  |
|  +---------------------+  |
|  | .debug_abbrev       |  |
|  | .debug_info         |  |
|  | .debug_line         |  |
|  | ...                 |  |
+---------------------------+
```

#### 调试器的工作流程

```
源代码 → 编译器前端 → LLVM IR (含调试元数据) → 优化 → 代码生成 → DWARF/CodeView
                                    ↓
                            调试器消费 (GDB/LLDB)
```

---

### DIE (Debugging Information Entry)

#### DIE 的结构

DIE 是 DWARF 的基本数据单元，采用树形结构组织：

```
DW_TAG_compile_unit (编译单元)
├── DW_TAG_subprogram (函数)
│   ├── DW_TAG_formal_parameter (参数)
│   ├── DW_TAG_variable (局部变量)
│   └── DW_TAG_lexical_block (词法块)
│       └── DW_TAG_variable
├── DW_TAG_base_type (基本类型)
├── DW_TAG_pointer_type (指针类型)
└── DW_TAG_structure_type (结构体类型)
    ├── DW_TAG_member (成员)
    └── DW_TAG_subprogram (成员函数)
```

#### 常见的 DW_TAG

| Tag | 值 | 描述 |
|-----|-----|------|
| DW_TAG_null | 0x00 | 空标记 |
| DW_TAG_array_type | 0x01 | 数组类型 |
| DW_TAG_class_type | 0x02 | 类类型 |
| DW_TAG_entry_point | 0x03 | 入口点 |
| DW_TAG_enumeration_type | 0x04 | 枚举类型 |
| DW_TAG_formal_parameter | 0x05 | 形式参数 |
| DW_TAG_subprogram | 0x2e | 子程序/函数 |
| DW_TAG_variable | 0x34 | 变量 |
| DW_TAG_compile_unit | 0x11 | 编译单元 |
| DW_TAG_base_type | 0x24 | 基本类型 |
| DW_TAG_pointer_type | 0x0f | 指针类型 |
| DW_TAG_structure_type | 0x13 | 结构体类型 |
| DW_TAG_typedef | 0x16 | 类型定义 |
| DW_TAG_union_type | 0x17 | 联合体类型 |
| DW_TAG_lexical_block | 0x0b | 词法块 |

#### DIE 示例

```
0x00000067:     DW_TAG_base_type
                DW_AT_encoding( DW_ATE_signed )
                DW_AT_name( "int" )
                DW_AT_byte_size( 0x04 )

0x0000006e:     DW_TAG_pointer_type
                DW_AT_type( {0x00000067} ( int ) )
                DW_AT_byte_size( 0x08 )
```

---

### 属性 (Attributes)

#### 属性概述

每个 DIE 包含零个或多个属性，用于描述该调试对象的具体信息。

#### 常见的 DW_AT

| 属性 | 描述 |
|------|------|
| DW_AT_name | 名称 |
| DW_AT_comp_dir | 编译目录 |
| DW_AT_producer | 编译器信息 |
| DW_AT_language | 源语言 |
| DW_AT_low_pc | 起始地址 |
| DW_AT_high_pc | 结束地址 |
| DW_AT_stmt_list | 行号信息偏移 |
| DW_AT_type | 类型引用 |
| DW_AT_location | 位置描述 |
| DW_AT_decl_file | 声明文件 |
| DW_AT_decl_line | 声明行号 |
| DW_AT_decl_column | 声明列号 |
| DW_AT_external | 是否外部可见 |
| DW_AT_artificial | 是否人工生成 |

#### DWARF 5 新增属性

| 属性 | 描述 |
|------|------|
| DW_AT_deleted | C++ 删除的函数 (= delete) |
| DW_AT_elemental | Fortran ELEMENTAL 函数 |
| DW_AT_pure | Fortran PURE 函数 |
| DW_AT_recursive | Fortran RECURSIVE 函数 |
| DW_AT_string_length | 字符串长度 |
| DW_AT_data_location | 数据位置 (Fortran) |
| DW_AT_trampoline | 跳板函数目标 |

#### 属性编码形式 (DW_FORM)

| 形式 | 描述 |
|------|------|
| DW_FORM_addr | 地址 |
| DW_FORM_data1/2/4/8 | 1/2/4/8 字节数据 |
| DW_FORM_string | 内联字符串 |
| DW_FORM_strp | 字符串表偏移 |
| DW_FORM_strx | 字符串索引 (DWARF 5) |
| DW_FORM_ref1/2/4/8 | CU 内引用 |
| DW_FORM_ref_addr | 绝对引用 |
| DW_FORM_sec_offset | Section 偏移 |
| DW_FORM_exprloc | 表达式位置 |
| DW_FORM_flag_present | 布尔标志 (存在即 true) |

---

### DWARF Sections 详解

DWARF 调试信息存储在 ELF 文件的特殊 section 中：

#### Section 总览

```
ELF Object File
├── .text              (代码段)
├── .data              (数据段)
├── .debug_info        (调试信息)
├── .debug_abbrev      (缩写表)
├── .debug_line        (行号信息)
├── .debug_str         (字符串表)
├── .debug_str_offsets (字符串偏移表 - DWARF 5)
├── .debug_loc         (位置列表 - DWARF 2-4)
├── .debug_loclists    (位置列表 - DWARF 5)
├── .debug_ranges      (范围列表 - DWARF 2-4)
├── .debug_rnglists    (范围列表 - DWARF 5)
├── .debug_frame       (帧信息)
├── .debug_pubnames    (公开名称)
├── .debug_pubtypes    (公开类型)
├── .debug_macinfo     (宏信息)
└── .debug_aranges     (快速地址查找)
```

---

#### .debug_info

**用途**：存储主要的调试信息入口 (DIE) 树。

**结构**：
```
+------------------+
| CU Header        |  包含版本号、缩写表偏移等
+------------------+
| DIE 1            |  第一个调试信息入口
+------------------+
| DIE 2            |
+------------------+
| ...              |
+------------------+
```

**CU Header (DWARF 5)**：
```c
struct CompilationUnitHeader {
    uint32_t unit_length;      // 单元长度
    uint16_t version;          // 版本 (5)
    uint8_t  unit_type;        // 单元类型
    uint8_t  address_size;     // 地址大小
    uint32_t debug_abbrev_offset; // 缩写表偏移
};
```

---

#### .debug_abbrev

**用途**：定义 DIE 的缩写表，减少重复数据。

**结构**：
```
+------------------+
| 缩写声明 1       |  包含 tag、属性列表
+------------------+
| 缩写声明 2       |
+------------------+
| ...              |
+------------------+
| 0 (终止符)       |
+------------------+
```

**示例**：
```
缩写 1:
  Tag: DW_TAG_compile_unit
  Children: DW_CHILDREN_yes
  Attributes:
    - DW_AT_producer   (DW_FORM_strp)
    - DW_AT_language   (DW_FORM_data2)
    - DW_AT_name       (DW_FORM_strp)
    - DW_AT_comp_dir   (DW_FORM_strp)
    - DW_AT_low_pc     (DW_FORM_addr)
    - DW_AT_high_pc    (DW_FORM_data8)
    - DW_AT_stmt_list  (DW_FORM_sec_offset)
```

---

#### .debug_line

**用途**：存储源代码位置与机器指令地址的映射关系。

**行号程序状态机**：
```
寄存器              描述
------------------------------------------------------
address             当前目标机器地址
op_index            操作码索引 (用于 VLIW)
file                当前文件
line                当前行号
column              当前列号
is_stmt             是否为语句起点
basic_block         是否为基本块起点
end_sequence        是否为序列结束
```

**行号程序操作码**：
| 操作码 | 描述 |
|--------|------|
| DW_LNS_copy | 复制当前状态到行号矩阵 |
| DW_LNS_advance_pc | 增加地址 |
| DW_LNS_fixed_advance_pc | 固定地址增量 |
| DW_LNS_advance_line | 增加行号 |
| DW_LNS_set_file | 设置文件 |
| DW_LNS_set_column | 设置列号 |
| DW_LNS_negate_stmt | 翻转 is_stmt |
| DW_LNS_set_basic_block | 设置 basic_block |
| DW_LNS_const_add_pc | 常量地址增加 |
| DW_LNS_set_prologue_end | 设置序言结束标记 |
| DW_LNS_set_epilogue_begin | 设置尾声开始标记 |

---

#### .debug_str

**用途**：全局字符串表，存储所有调试信息中使用的字符串。

**DWARF 5 改进**：
- 每个 CU 有独立的字符串偏移表 (`.debug_str_offsets`)
- 支持字符串索引形式 (DW_FORM_strx)
- 字符串去重由链接器处理

**示例**：
```
偏移    字符串
------------------------------------------------------
0x0000  "clang version 4.0.0"
0x0014  "/dev/stdin"
0x001f  "int"
0x0023  "main"
0x0028  "/Users/dexonsmith/data/llvm/debug-info"
```

---

#### .debug_loclists (DWARF 5)

**用途**：描述变量在不同程序位置的不同存储位置。

**结构**：
```
+------------------+
| 表头             |
+------------------+
| 位置列表条目 0   |  描述变量在地址范围 0 的位置
+------------------+
| 位置列表条目 1   |  描述变量在地址范围 1 的位置
+------------------+
| ...              |
+------------------+
| DW_LLE_end_of_list | 列表结束
+------------------+
```

**位置列表条目类型 (DW_LLE)**：
| 类型 | 描述 |
|------|------|
| DW_LLE_end_of_list | 列表结束 |
| DW_LLE_base_addressx | 基础地址索引 |
| DW_LLE_startx_endx | 起始/结束地址索引 |
| DW_LLE_startx_length | 起始地址+长度 |
| DW_LLE_offset_pair | 偏移对 (相对于 CU 基址) |
| DW_LLE_default_location | 默认位置 |
| DW_LLE_base_address | 基础地址 |
| DW_LLE_start_end | 起始/结束地址 |
| DW_LLE_start_length | 起始地址+长度 |
| DW_LLE_GNU_view_pair | GNU 视图对 |

---

#### .debug_rnglists (DWARF 5)

**用途**：描述非连续地址范围 (如优化后的函数)。

**结构**：
```
+------------------+
| 表头             |
+------------------+
| 范围列表条目 0   |  地址范围 0
+------------------+
| 范围列表条目 1   |  地址范围 1
+------------------+
| ...              |
+------------------+
| DW_RLE_end_of_list | 列表结束
+------------------+
```

**范围列表条目类型 (DW_RLE)**：
| 类型 | 描述 |
|------|------|
| DW_RLE_end_of_list | 列表结束 |
| DW_RLE_base_addressx | 基础地址索引 |
| DW_RLE_startx_endx | 起始/结束地址索引 |
| DW_RLE_startx_length | 起始地址+长度 |
| DW_RLE_offset_pair | 偏移对 |
| DW_RLE_base_address | 基础地址 |
| DW_RLE_start_end | 起始/结束地址 |
| DW_RLE_start_length | 起始地址+长度 |

---

#### .debug_frame

**用途**：存储调用帧信息 (Call Frame Information, CFI)，用于栈回溯。

**结构**：
```
+------------------+
| CIE              |  通用帧信息 (公共信息)
+------------------+
| FDE 0            |  函数 0 的特定帧信息
+------------------+
| FDE 1            |  函数 1 的特定帧信息
+------------------+
| ...              |
+------------------+
```

**CIE (Common Information Entry)**：
```c
struct CIE {
    uint32_t length;           // 长度
    uint32_t CIE_id;           // 0xffffffff (64位: 0xffffffffffffffff)
    uint8_t  version;          // 版本
    uint8_t  augmentation[];   // 增强字符串 (如 "eh\0")
    uint8_t  code_alignment_factor;  // 代码对齐因子
    int8_t   data_alignment_factor;  // 数据对齐因子
    uint8_t  return_address_register; // 返回地址寄存器
    // 初始指令...
};
```

**FDE (Frame Description Entry)**：
```c
struct FDE {
    uint32_t length;           // 长度
    uint32_t CIE_pointer;      // 指向 CIE 的偏移
    uint32_t initial_location; // 初始地址
    uint32_t address_range;    // 地址范围
    // 指令...
};
```

**帧指令**：
| 指令 | 描述 |
|------|------|
| DW_CFA_nop | 空操作 |
| DW_CFA_set_loc | 设置位置 |
| DW_CFA_advance_loc1/2/4 | 地址前进 |
| DW_CFA_offset | 设置寄存器偏移 |
| DW_CFA_restore | 恢复寄存器 |
| DW_CFA_def_cfa | 定义 CFA |
| DW_CFA_def_cfa_register | 定义 CFA 寄存器 |
| DW_CFA_def_cfa_offset | 定义 CFA 偏移 |
| DW_CFA_same_value | 相同值 |
| DW_CFA_register | 寄存器映射 |

---

### LLVM 调试信息格式

#### 设计哲学

LLVM 调试信息的设计遵循以下原则：

1. **最小化影响**：调试信息不应影响编译器的其他部分
2. **优化友好**：优化可以与调试信息正确交互
3. **语言无关**：LLVM 工具不需要了解源语言语义
4. **通用性**：支持任意源语言
5. **兼容性**：可生成标准调试格式 (DWARF/CodeView)

#### 调试信息消费者

| 消费者 | 描述 |
|--------|------|
| DwarfDebug | 生成 DWARF 格式，供 GDB/LLDB 使用 |
| CodeViewDebug | 生成 CodeView 格式，供 Visual Studio/WinDBG 使用 |
| SamplePGO | 使用调试信息进行性能引导优化 |

#### 调试信息与优化

LLVM 保证：
- **始终可读**：无论运行何种优化，都能准确读取源级状态
- **可更新**：优化可以感知并更新调试信息
- **不阻碍优化**：调试信息不会阻止内联、基本块重排等优化
- **自动优化**：调试信息随程序一起被优化

---

### 变量与变量片段

#### 变量定义

在 LLVM 中，"变量"泛指任何可以有值的源语言对象：
- 局部变量
- 全局变量
- 常量
- 形式参数

#### 变量片段 (Variable Fragment)

变量片段是变量的连续位范围，用于描述部分优化的变量：

```
变量 x (32位)
├── 片段 0: 位 0-15  (在寄存器 %rax 中)
└── 片段 1: 位 16-31 (在内存中)
```

使用 `DW_OP_LLVM_fragment` 操作编码：
```llvm
!DIExpression(DW_OP_LLVM_fragment, 0, 16)   ; 位 0-15
!DIExpression(DW_OP_LLVM_fragment, 16, 16)  ; 位 16-31
```

---

### 调试记录 (Debug Records)

#### 调试记录类型

LLVM 使用调试记录定义源变量在程序执行过程中的值：

##### #dbg_declare
描述局部变量的地址：
```llvm
%i.addr = alloca i32, align 4
  #dbg_declare(ptr %i.addr, !1, !DIExpression(), !2)
!1 = !DILocalVariable(name: "i", ...)
!2 = !DILocation(...)
```

##### #dbg_value
描述变量的新值：
```llvm
  #dbg_value(i32 %newval, !1, !DIExpression(), !2)
```

##### #dbg_declare_value
描述变量在整个函数中的值：
```llvm
  #dbg_declare_value(i32 %val, !1, !DIExpression(), !2)
```

##### #dbg_assign
标记源赋值发生的位置：
```llvm
  #dbg_assign(i32 %val, !1, !DIExpression(), !2, ptr %addr, !DIExpression(), !3)
```

#### 调试记录 vs 调试内联函数

| 特性 | 调试记录 (#dbg_*) | 内联函数 (@llvm.dbg.*) |
|------|------------------|----------------------|
| 语法 | `#dbg_declare(...)` | `call void @llvm.dbg.declare(...)` |
| 位置 | 与指令交错 | 作为 call 指令 |
| 状态 | 当前默认 | 已弃用 (向后兼容) |

---

### DIExpression 详解

#### 概述

DIExpression 用于描述复杂的位置计算：

```llvm
!DIExpression(DW_OP_plus_uconst, 4, DW_OP_stack_value)
```

#### 执行模型

1. 将值/地址操作数压入栈
2. 从左到右执行 DIExpression 中的操作码
3. 生成最终的变量描述

#### DWARF 操作码

| 操作码 | 描述 |
|--------|------|
| DW_OP_deref | 解引用栈顶 |
| DW_OP_plus | 弹出两值，相加，压入结果 |
| DW_OP_minus | 弹出两值，相减，压入结果 |
| DW_OP_plus_uconst, N | 栈顶加常量 N |
| DW_OP_swap | 交换栈顶两项 |
| DW_OP_xderef | 扩展解引用 |
| DW_OP_lit0 - DW_OP_lit31 | 压入字面量 0-31 |
| DW_OP_stack_value | 创建隐式值位置 |
| DW_OP_breg, REG, OFFSET | 寄存器+偏移 |
| DW_OP_push_object_address | 压入对象地址 |
| DW_OP_over | 复制栈第二项到栈顶 |

#### LLVM 内部操作码

| 操作码 | 描述 |
|--------|------|
| DW_OP_LLVM_fragment, offset, size | 指定变量片段 |
| DW_OP_LLVM_convert, bits, encoding | 类型转换 |
| DW_OP_LLVM_tag_offset, tag | 内存标签 |
| DW_OP_LLVM_entry_value, N | 入口值 |
| DW_OP_LLVM_implicit_pointer | 隐式指针 |
| DW_OP_LLVM_arg, N | 引用第 N 个参数 |
| DW_OP_LLVM_extract_bits_sext | 提取并符号扩展位 |
| DW_OP_LLVM_extract_bits_zext | 提取并零扩展位 |

---

### 代码生成过程中的调试信息

#### 指令选择阶段

```
LLVM IR                     MIR
#dbg_value(i32 %val, ...)  →  DBG_VALUE %reg, $noreg, ...
```

变量位置类型：
- 寄存器
- 帧索引
- 立即数
- 基址寄存器

#### 指令调度

指令调度可能重排指令顺序，LLVM 遵循原则：
- 宁可显示较少状态，也不显示误导性状态
- 延迟的指令使用未定义位置
- 保持原始程序的赋值顺序

#### 寄存器分配

```
LiveDebugVariables pass:
  1. 提取变量位置
  2. 删除 DBG_VALUE 指令
  3. 执行局部复制传播

VirtRegRewriter pass:
  1. 重新插入 DBG_VALUE 指令
  2. 将虚拟寄存器转换为物理寄存器
```

#### LiveDebugValues 扩展

在代码生成接近完成时运行，目标：
1. 通过复制和溢出传播变量位置
2. 记录每个块中所有有效的变量位置

数据流分析：
- 当控制流合并时，如果变量在所有前驱中位置相同，则传播到后继
- 如果前驱位置不一致，则位置变为未定义

---

### 附录：C/C++ 前端调试信息

#### 源文件信息

```llvm
!0 = !DICompileUnit(
  language: DW_LANG_C99,
  file: !1,
  producer: "clang version 4.0.0",
  isOptimized: false,
  runtimeVersion: 0,
  emissionKind: FullDebug
)
!1 = !DIFile(filename: "/dev/stdin", directory: "/path/to/dir")
```

#### 全局变量信息

```llvm
@MyGlobal = global i32 100, align 8, !dbg !0
!0 = distinct !DIGlobalVariable(
  name: "MyGlobal",
  scope: !1,
  file: !2,
  line: 1,
  type: !5,
  isLocal: false,
  isDefinition: true,
  align: 64
)
```

#### 函数信息

```llvm
!4 = !DISubprogram(
  name: "main",
  scope: !1,
  file: !1,
  line: 1,
  type: !5,
  isLocal: false,
  isDefinition: true,
  scopeLine: 1,
  flags: DIFlagPrototyped,
  isOptimized: false
)
```

---


---

## 下篇：DWARF 调试信息全链路实践报告

### 前言

这六组实验是陆续做的，每一组单独看都只回答一个小问题：`dbg.declare` 的操作数是什么意思、
`-O2` 下变量为什么变成 `<optimized out>`、`-g1` 到底省掉了什么、ASan 的报告是怎么把地址翻回源码行的。

但这些问题其实是**同一个对象在不同阶段的样子**。一个局部变量从进入编译器到被调试器打印，
要经过一条很长的流水线：

```text
  源码          int x = 1;
    |  clang -g
    v
  IR metadata   DILocalVariable / DILocation / #dbg_value
    |  中端优化：mem2reg、SROA、InstCombine、Inliner ...
    v
  MIR           DBG_VALUE / DBG_INSTR_REF / DBG_PHI
    |  RegAlloc + LiveDebugValues
    v
  DWARF         .debug_info / .debug_line / .debug_loclists
    |
    v
  消费者        LLDB / ASan+symbolizer / AutoFDO / 崩溃栈
```

这条流水线上任何一环"没接住"，用户看到的就是 `<optimized out>`；而每一环的表示形式、
失效机理、体积成本又完全不同。分开写，读者看到的是六个知识点；放在一起，才看得出
**调试信息是一条有损的、逐段协商的契约**：前端承诺"这个变量在这里"，
每个优化 pass 承诺"我改了指令但会把承诺迁移过去"，后端承诺"我把值放在这个寄存器或栈槽"，
最后由 `DwarfDebug` 把所有这些承诺写成段里的字节。

所以本文不是六份报告的装订，而是按这条流水线重排、按统一口径重算、并删掉互相重复的背景介绍。
原始报告仍保留在各目录里，作为证据索引（见附录 A）。

#### 整理原则

1. **证据优先**：数字来自各目录 `out/` 下的实测产物，正文标注证据文件名。
2. **口径统一**：体积统一用 KB（1 KB = 1024 B），并区分"exe 内调试段"与"含 .dwo 的总载荷"。
3. **环境如实标注**：六组实验的工具链版本并不相同（clang 21.1.8 / 23.1.5 / 23.1.6），
   因此**跨实验的绝对值不可直接比较**，可比较的是规律与比例。
4. **冲突处理**：原始报告之间若有矛盾，以可复核的产物为准，并在正文或附录 A 注明。
5. **不重复叙述**：背景知识只讲一次；同一结论只在它最该出现的那一章展开。

### 第 1 章 总览：六个实验与一条流水线

#### 1.1 六个实验各自回答什么

| 编号 | 目录 | 核心问题 | 一句话结论 |
|---|---|---|---|
| E1 | 根目录（`hello.c`） | DWARF 里究竟存了什么？ | DIE 树描述"程序长什么样"，行号表描述"地址对应哪一行"，两者互不替代 |
| E2 | 根目录（`demo.c`） | `clang -g -S -emit-llvm` 的 metadata 如何落到 DWARF？ | 四类节点编码"结构 + 坐标"；变量位置不在 `DILocalVariable` 里，而在 `dbg.declare` |
| E3 | `optdemo/` | `-O2` 之后变量为什么打印不出来？ | 常量折叠、变量消除、位置区间收缩，三种机理对应三种 DWARF 形态 |
| E4 | `optdemo/ldv/` | 位置列表是怎么生成的？能修吗？ | `DBG_VALUE` 是锚点，`LiveDebugValues` 做传播/合并；Assignment Tracking 把"选位置"推迟 |
| E5 | `sizedemo/` | 调试信息到底多贵？ | `-g1` 省掉的是变量，`-gsplit-dwarf` 省掉的是发布物体积，DWARF 5 同时省体积且不降体验 |
| E6 | `crashlab/` | 谁在消费这些字节？ | 断点、符号化、AutoFDO 依赖的段各不相同，缺一段就退化一种能力 |

六组实验的执行顺序与规模：

| 编号 | 完成日期 | 工具链 | 规模（源码 / 产物） | 主要产物 |
|---|---|---|---|---|
| E1 | 11-15 | clang 23.1.5 | `hello.c` 31 行 | `hello.o`、`hello.ll`、`analysis.md`、`die_tree.md` |
| E2 | 11-16 | clang 21.1.8（WSL2） | `demo.c` 28 行，7 个变量 | 5 份 `.ll`、2 份 dwarfdump、3 份 diff、2 张图 |
| E3 | 11-21 | clang 23.1.6 + lldb 23.1.5 | `loop_debug.c` 55 行，8 个变量 | 2 个 exe、LLDB 日志、debugify 产物 |
| E4 | 11-21 | 同上 | 手工 IR + `spill_demo` | MIR、位置列表、`#dbg_assign` 样本 |
| E5 | 11-22 | clang 23.1.6 | `sizedemo.c` 约 120 行 / `bigdemo.c` 约 2400 行、400 函数 | 5 变体 × 2 优化级 × 2 程序的体积与覆盖率数据 |
| E6 | 11-22 | clang 23.1.5 + lldb 23.1.5 | 3 个目标程序 | ASan 报告、LLDB 会话、discriminator 统计 |

#### 1.2 环境与工具链

| 组件 | 版本 / 位置 | 备注 |
|---|---|---|
| clang / LLVM | 23.1.6，`..\.toolchain\bin` | E3、E4、E5 的主力；官方 Windows 发行包 |
| clang | 21.1.8，WSL2 Ubuntu 26.04 | E2 使用；Windows 侧 `D:\LLVM\bin\clang.exe` 被应用控制策略拦截 |
| clang / ASan | 23.1.5，`D:\LLVM\bin` | E6 使用，自带 ASan runtime |
| lldb | 23.1.5，`D:\LLVM\bin` | 23.1.6 的 Windows 发行包不含 `lldb.exe` |
| llvm-dwarfdump / llvm-size | 23.1.6 | 23.1.5 版本的 `llvm-dwarfdump` 不支持 `--statistics` |
| 链接器 | VS 2022 的 `lld-link` + MSVC/UCRT | 用 `-Wl,/debug:dwarf` 把 DWARF 写进 PE/COFF |

两个环境限制值得记住，它们影响了后续所有实验的做法：

1. **Windows 的 clang 被应用控制策略拦截**（`An Application Control policy has blocked this file`），
   所以 E2 整体搬到 WSL2 里做。LLVM metadata 的格式与宿主无关，差异只有 `target triple`
   和 `DIFile.directory` 的路径。
2. **PE/COFF 默认不带 DWARF**。要生成 `.debug_*` 段必须同时给编译器和链接器加
   `-gdwarf` 与 `-Wl,/debug:dwarf`；否则只有 PDB（CodeView），`llvm-dwarfdump` 读不到。

由于版本不同，**跨实验的绝对数字不可直接比较**（例如 E2 的 `-O1` 与 E3 的 `-O2` 不是同一条流水线），
可以比较的是结构、比例和因果关系。本文在所有跨实验引用处都标了来源。

#### 1.3 同一件事的三种表示

调试信息在整条流水线上有三次"换皮"，但描述的是同一组关系。把这张表记住，
后面每一章都只是它的一个切片：

| 概念 | LLVM IR metadata | DWARF（段 / DIE） | 谁在用 |
|---|---|---|---|
| 编译单元 | `DICompileUnit` | `.debug_info` 的 `DW_TAG_compile_unit` | 调试器建索引 |
| 函数 | `DISubprogram` | `DW_TAG_subprogram` | 帧名、函数边界、AutoFDO 归因 |
| 局部变量 | `DILocalVariable` | `DW_TAG_variable` / `DW_TAG_formal_parameter` | `frame variable`、表达式求值 |
| 类型 | `DIBasicType`、`DICompositeType` | `DW_TAG_base_type`、`DW_TAG_structure_type` | `p *w`、`type lookup` |
| 源码坐标 | `DILocation` | `.debug_line` 的行号表 | 断点、单步、符号化、采样归因 |
| 变量在哪 | `#dbg_declare` / `#dbg_value` | `DW_AT_location`（表达式或位置列表） | 读取变量值 |
| 赋值语义 | `#dbg_assign` + `DIAssignID` | 同上（后端统一 lowering） | Assignment Tracking |
| 内联 | `inlinedAt` 链、`DILexicalBlockFile` | `DW_TAG_inlined_subroutine`、`DW_AT_call_line` | 内联栈还原 |

这张表也解释了一个常见困惑：**为什么改了源码里的一个数字，DWARF 几乎不变，但改了行号就全变**。
因为调试信息编码的是"结构 + 坐标"，不是"内容"——第 3 章会用三组对照实验把这件事钉死。

### 第 2 章 从源文件到 DIE 树

> **实验 E1** ｜ `hello.c`（31 行）｜ clang 23.1.5 ｜ 证据：`analysis.md`、`die_tree.md`、`hello.ll`

#### 2.1 一个够小的起点

`hello.c` 包含一个全局变量、一个结构体、两个函数，刚好覆盖 DWARF 最常用的几类 DIE：

```c
int global_var = 42;

struct Point {
    int x;
    int y;
};

int add(int a, int b) {
    int result = a + b;
    return result;
}

int main() {
    int local_x = 10;
    int local_y = 20;
    struct Point p;
    p.x = local_x;  p.y = local_y;
    int sum = add(local_x, local_y);
    printf("Point: (%d, %d)\n", p.x, p.y);
    return 0;
}
```

```bash
clang -g -O0 -c -o hello.o hello.c                 # 目标文件（含 DWARF）
clang -g -O0 -S -emit-llvm -o hello.ll hello.c     # IR（含调试 metadata）
```

#### 2.2 DIE 树：编译单元是一棵树

`.debug_info` 的主体是一棵 **DIE（Debugging Information Entry）树**。每个节点有一个
`DW_TAG_*` 标签、一组 `DW_AT_*` 属性，父子的嵌套关系直接表达**作用域**：

```text
DW_TAG_compile_unit  ("hello.c", DW_LANG_C11)
|-- DW_TAG_base_type            "int"   32 bit, DW_ATE_signed
|-- DW_TAG_structure_type       "Point" size 64 bit
|   |-- DW_TAG_member "x"   offset 0,  type -> int
|   `-- DW_TAG_member "y"   offset 32, type -> int
`-- DW_TAG_subprogram "main"   decl_line 16
    |-- DW_TAG_variable "local_x"  line 17, DW_OP_fbreg -4
    |-- DW_TAG_variable "local_y"  line 18, DW_OP_fbreg -8
    |-- DW_TAG_variable "p"        line 19, DW_OP_fbreg -24 -> Point
    |-- DW_TAG_variable "sum"      line 24, DW_OP_fbreg -28
    `-- DW_TAG_lexical_block ...
```

`DW_TAG_subprogram` 的 `add` 与 `main` 是兄弟节点，`main` 的局部变量是它的子节点——
**"变量属于哪个函数"不需要额外字段，树形结构本身就是作用域**。这是 DIE 与"扁平表"最大的区别，
也是调试器做"当前 PC 可见哪些变量"时可以直接沿树查找的原因。

#### 2.3 局部变量与它们的"位置"

| 变量 | 声明行 | 类型 | 位置（`DW_AT_location`） |
|---|---:|---|---|
| `local_x` | 17 | `int` | `DW_OP_fbreg -4` |
| `local_y` | 18 | `int` | `DW_OP_fbreg -8` |
| `p` | 19 | `struct Point` | `DW_OP_fbreg -24` |
| `sum` | 24 | `int` | `DW_OP_fbreg -28` |

`DW_OP_fbreg` 的意思是"相对于帧基址（frame base）偏移若干字节"。`-O0` 下每个变量都有一个
固定栈槽，整个函数生命周期内都不变，所以调试器在任何一行都能读到值——这是后文 `-O2`
对比的基准：**`-O2` 的麻烦不是"没有 DIE"，而是"没有覆盖当前 PC 的位置"**（第 4 章）。

#### 2.4 行号表：地址 → 源码坐标

| 地址偏移 | 行 | 列 | 源码 |
|---|---:|---:|---|
| `main+0x00` | 16 | 1 | `int main() {` |
| `main+0x04` | 17 | 9 | `int local_x = 10;` |
| `main+0x08` | 18 | 9 | `int local_y = 20;` |
| `main+0x0c` | 19 | 16 | `struct Point p;` |
| `main+0x10` | 21 | 9 | `p.x = local_x;` |

`.debug_line` 不是一张"行号数组"，而是一台**状态机**编译出来的结果：`DW_LNS_advance_pc`、
`DW_LNS_advance_line`、`DW_LNS_copy` 等操作码按顺序推进
（地址、文件、行、列、`is_stmt`）寄存器，每执行一次 `copy` 就产出一行矩阵记录。
调试器把 PC 代进去做二分查找，就得到"停在哪一行"。

所以 `is_stmt` 的意义是"这里是语句起点"——断点只应该落在 `is_stmt` 的行上，
这也是为什么在 `if`/`for` 的行上下断点，实际地址可能落在下一行。

#### 2.5 段的分工

| 段 | 存什么 | 谁读它 |
|---|---|---|
| `.debug_info` | DIE 树：类型、作用域、函数、变量、声明行 | 所有调试器（结构） |
| `.debug_line` | 地址 ↔ 文件/行/列/`is_stmt` 的映射 | 断点、单步、符号化 |
| `.debug_abbrev` | DIE 的二进制 schema（每个 tag 有哪些属性、什么编码） | 解析 `.debug_info` 的前提 |
| `.debug_str` | 所有名字字符串（`"main"`、`"local_x"`、`"int"`） | 通过偏移引用，去重省空间 |

#### 2.6 小结：两种信息，两条通路

E1 只确立了两个事实，但它们是后面所有章节的地基：

1. **DIE 树回答"程序长什么样"**：类型、作用域、变量名、声明行。它没有"值"，也没有"地址"。
2. **行号表回答"这条指令对应哪一行"**：它没有变量，也不管类型。

调试器把两者拼起来，才有"停在第 24 行，此时 `sum = 30`"这种体验。
一旦其中一条断了——比如 `-gline-tables-only` 只保留行号表——调试器仍然能断点、能显示函数名，
但一个变量也看不到。这就是第 6 章 `-g1` 的量化结论。

### 第 3 章 IR metadata 与 `dbg.declare`

> **实验 E2** ｜ `demo.c`（28 行，7 个变量）｜ clang 21.1.8 / LLVM 21（WSL2 Ubuntu 26.04）
> 证据：`demo_O0.ll`、`demo_O1.ll`、`metadata_diff.txt`、`metadata_line_shift.txt`、`metadata_const_diff.txt`

E1 从 DWARF 往回看，E2 换一个方向：从 **LLVM IR** 往前看。问题是——`clang -g -S -emit-llvm`
在 `.ll` 末尾生成的那一堆 `!N = !DI...` 到底是什么？它和最终的 DWARF 是什么关系？

#### 3.1 实验对象

```c
extern int printf(const char *fmt, ...);

int global_counter = 7;

struct Point { int x; int y; };

int add(int a, int b) {
    int result = a + b;
    return result;
}

int main(void) {
    int base = 10;
    int step = 20;
    struct Point p;
    p.x = base;
    p.y = step;
    int sum = add(base, step);
    printf("(%d, %d) sum=%d\n", p.x, p.y, sum);
    return 0;
}
```

```bash
clang -g -S -emit-llvm demo.c -o demo_O0.ll          # -O0 是默认
clang -g -O1 -S -emit-llvm demo.c -o demo_O1.ll      # 用于对比 dbg.declare → dbg.value
clang -g -O0 -c demo.c -o demo.o                     # DWARF 交叉验证
llvm-dwarfdump --debug-info demo.o
```

#### 3.2 四类核心节点

| 节点 | 回答的问题 | 关键字段 | 本例数量 |
|---|---|---|---|
| `DICompileUnit` | 这是哪个源文件、用什么编译的 | `language`、`file`、`producer`、`isOptimized` | 1 |
| `DISubprogram` | 这是哪个函数、从哪行开始 | `name`、`line`、`scopeLine`、`type`、`retainedNodes` | 2（`add`、`main`） |
| `DILocalVariable` | 这是哪个变量、什么类型、声明在哪 | `name`、`scope`、`file`、`line`、`type`、`arg` | 7 |
| `DILocation` | 这条指令对应源码哪里 | `line`、`column`、`scope`、`inlinedAt` | 26 |

入口是 `!llvm.dbg.cu = !{!2}`，再配合模块标志：

```llvm
!12 = !{i32 7, !"Dwarf Version", i32 5}
!13 = !{i32 2, !"Debug Info Version", i32 3}
```

即 DWARF 5、LLVM debug info 版本 3。`DIFile` 里还有一个容易被忽略的字段：

```llvm
!3 = !DIFile(filename: "demo.c",
             directory: "/mnt/e/code/test/dwarf_demo",
             checksumkind: CSK_MD5,
             checksum: "c5a09315ece4af638f2860181afc50ff")
```

`checksum` 是**源文件内容的 MD5**。它不参与任何调试功能，却会在第 3.6 节成为
"只改一个常量和改一行结构"的唯一区分点。

#### 3.3 `dbg.declare` 的四个操作数

到 `-O0` 的 `main` 里，`base` 的调试记录长这样：

```llvm
%2 = alloca i32, align 4
#dbg_declare(ptr %2, !38, !DIExpression(), !39)

!38 = !DILocalVariable(name: "base", scope: !35, file: !3, line: 17, type: !11)
!39 = !DILocation(line: 17, column: 9, scope: !35)
```

| 操作数 | 本例 | 作用 |
|---|---|---|
| ① 存储地址 | `ptr %2` | 变量值放在哪个栈槽（`%2 = alloca i32`） |
| ② 变量身份 | `!38` | 名字、作用域、声明行、类型 |
| ③ 取值方式 | `!DIExpression()` | 如何从 ① 算出变量的值；空 = 该地址里直接就是值 |
| ④ 生效位置 | `!39` | 从源码 `17:9` 起，这条声明生效 |

```text
        +-------------------------------+
        | !35 DISubprogram(main)        |
        |   line: 16, file: !3, unit: !2|
        +---------------+---------------+
                scope   |
                        v
%2 = alloca i32 --(1)--> #dbg_declare(ptr %2, !38, !DIExpression(), !39)
                        |  (2)                    |  (4)
                        v                         v
        !38 DILocalVariable(base)      !39 DILocation(17:9)
           |        |                        |
      type |        | file            scope  |
           v        v                        v
     !11 int    !3 DIFile(demo.c)      !35 DISubprogram(main)
```

这张图的重点在"三个东西被绑在一起"：

- **`DILocalVariable` 是身份证**：名字、类型、声明行、属于哪个函数；
- **`dbg.declare` 是住址登记**：在某个程序点，这个变量的值在某个地址里；
- **`DILocation` 是时间戳**：这条登记从源码哪一行哪一列开始生效。

三者用 metadata ID 相连。**`DILocalVariable` 本身没有 `location` 字段**——这是最常见的误解，
也是第 4 章"变量还在、值没了"能够发生的原因：身份证可以留着，住址登记可以被删除。

![dbg.declare 的四个操作数与引用链](../../assets/dwarf-debug-info-and-practice/dbg_declare_breakdown.png)

#### 3.4 从 `-O0` 到 `-O1`：`dbg.declare` 消失

`-O1` 的 `mem2reg`/SROA 把 alloca 提升成 SSA 值后，`#dbg_declare` 全部换成 `#dbg_value`：

```llvm
; -O1 main
#dbg_value(i32 10, !34, !DIExpression(), !42)                            ; base = 10
#dbg_value(i32 20, !35, !DIExpression(), !42)                            ; step = 20
#dbg_value(i32 10, !36, !DIExpression(DW_OP_LLVM_fragment, 0, 32), !42)  ; p.x
#dbg_value(i32 20, !36, !DIExpression(DW_OP_LLVM_fragment, 32, 32), !42) ; p.y
#dbg_value(i32 30, !41, !DIExpression(), !42)                            ; sum = 30
```

| 维度 | `-O0` | `-O1` |
|---|---|---|
| 变量存储 | `alloca` + 内存 | SSA 值 / 常量 |
| 记录 | `#dbg_declare(ptr %2, !38, …)` | `#dbg_value(i32 10, !34, …)` |
| 第一个操作数 | 地址 | 值 |
| `DIExpression` | 通常为空 | 可带 `DW_OP_LLVM_fragment` |
| `DISubprogram.retainedNodes` | 空 | `!{!34, !35, !36, !41}` |

两个细节值得记：

1. **结构体被拆成片段**：`p` 的 `x`、`y` 各是一条带 `DW_OP_LLVM_fragment` 的 `dbg.value`，
   片段偏移分别是 0 和 32。这是"一个变量 → 多个 SSA 值"的最简单例子。
2. **`line: 0` 是合法的**：`-O1` 里出现 `!42 = !DILocation(line: 0, scope: !30)`。
   当优化后指令不再精确对应某一行时，行号可以退化为 0（函数入口），调试器通常显示为"函数入口"。

#### 3.5 三组对照：改一行源码，元数据怎么变

这是 E2 的核心设计：在同一份 `demo.c` 上做三种**互不相同**的改动，观察 metadata 的响应。

##### 改动 A：只改常量值（`step = 20` → `30`）

IR 里只有一条指令的立即数变了：

```diff
-  store i32 20, ptr %3, align 4, !dbg !41
+  store i32 30, ptr %3, align 4, !dbg !41
```

而全部 metadata 定义中**只有 `DIFile.checksum` 变了**：

```diff
-!3 = !DIFile(..., checksum: "c5a09315ece4af638f2860181afc50ff")
+!3 = !DIFile(..., checksum: "1a8f98d30b1a806c379eb1158ba57fb2")
```

`DILocalVariable(step)`、`DILocation(18:9)`、`DISubprogram(main)` 全部原样。
→ 调试信息记录的是"变量在哪、什么类型、对应哪一行"，**不记录值**；值在 IR 指令里。

##### 改动 B：文件顶部插入一行注释

| 元素 | 改前 | 改后 |
|---|---:|---:|
| `global_counter` | 4 | 5 |
| `add` 的 `line` / `scopeLine` | 11 / 11 | 12 / 12 |
| `main` 的 `line` / `scopeLine` | 16 / 16 | 17 / 17 |
| `p.x` 的行 | 21 | 22 |
| `sum` 的行 | 24 | 25 |
| metadata 编号 | `!0–!63` | **完全不变** |
| `column` | 各列 | **完全不变** |

规律非常干净：**所有 `line:` 数字 +1，ID 与列号不变**。因为 `line` 是源文件的物理行号，
和 `.ll` 文件自身的行号无关。

##### 改动 C：同一条语句里增加一个变量

把第 24 行改成 `int sum = add(base, step), doubled = sum * 2;`，新增：

```diff
+!59 = !DILocalVariable(name: "doubled", scope: !35, file: !3, line: 24, type: !11)
+!60 = !DILocation(line: 24, column: 32, scope: !35)
+!61 = !DILocation(line: 24, column: 42, scope: !35)
+!62 = !DILocation(line: 24, column: 46, scope: !35)
```

| 观察点 | 改前 | 改后 |
|---|---|---|
| `alloca` | 5 | 6 |
| `DILocalVariable` | 7 | 8 |
| `dbg.declare` | 7 | 8 |
| `DILocation` | 26 | 29 |
| 既有位置节点 `!59–!63` | — | 变成 `!63–!67` |
| `DIFile.checksum` | `c5a09315…` | `d5363e6b…` |

**为什么只多一个变量，后面的编号会变？** 因为 `!N` 是 metadata 的**创建/输出顺序编号**，
不是稳定 ABI。新变量插在原有第 26 行位置节点之前，那些节点就整体后移。
这也是为什么工具和脚本里不能硬编码 `!38` 这类编号——第 4 章的 debugify 分析脚本
全部按 `scope`、`type`、`file` 这些字段遍历，而不是按 ID 匹配。

##### 三组改动的归纳

| 改动 | IR 指令 | 调试元数据 |
|---|---|---|
| 改常量值 | `store` 的立即数变 | 除 `DIFile.checksum` 外不变 |
| 插入一行注释 | 不变 | 所有 `line` +1，ID/结构不变 |
| 同一行加变量 | 多 `alloca`/`load`/`mul`/`store` | 多一个 `DILocalVariable`、一条 `dbg.declare`、三个 `DILocation` |

> **结论**：LLVM 调试元数据是**源码结构的镜像**，不是源码文本或数值的副本。
> 它忠实记录"谁在哪一行被声明"，但不关心"那一行的常量是 20 还是 30"。

#### 3.6 三层对照：源码 → metadata → DWARF

把 `-O0` 的 7 个变量一路追到 DWARF，可以验证每一层的对应关系：

| 变量 | 函数 | 行 | `DILocalVariable` | `dbg.declare`（槽 → 变量 → 位置） | `DILocation` | DWARF 位置 |
|---|---|---:|---|---|---|---|
| `a` | add | 11 | `!24`（`arg:1`） | `%3 → !24 → !25` | `11:13` | `DW_OP_fbreg -4` |
| `b` | add | 11 | `!26`（`arg:2`） | `%4 → !26 → !27` | `11:20` | `DW_OP_fbreg -8` |
| `result` | add | 12 | `!28` | `%5 → !28 → !29` | `12:9` | `DW_OP_fbreg -12` |
| `base` | main | 17 | `!38` | `%2 → !38 → !39` | `17:9` | `DW_OP_fbreg -8` |
| `step` | main | 18 | `!40` | `%3 → !40 → !41` | `18:9` | `DW_OP_fbreg -12` |
| `p` | main | 19 | `!42` | `%4 → !42 → !47` | `19:18` | `DW_OP_fbreg -20` |
| `sum` | main | 24 | `!54` | `%5 → !54 → !55` | `24:9` | `DW_OP_fbreg -24` |

注意最后一列：`-O0` 的 alloca 在栈上是 `%2`、`%3`……，到 DWARF 就变成
`DW_OP_fbreg -8`、`-12`。**`%N` 与 `fbreg` 偏移之间没有简单公式**，是后端按目标 ABI、
栈布局和帧基址重新计算的。所以 `.ll` 里能读到的"变量在哪个 alloca"不能直接当成
"DWARF 里的偏移"来推理。

三层对齐后，DWARF 侧的落点如下：

| `.ll` 中的节点 | DWARF 中的落点 |
|---|---|
| `DICompileUnit` | `DW_TAG_compile_unit` |
| `DISubprogram` | `DW_TAG_subprogram` |
| `DILocalVariable`（有 `arg:`） | `DW_TAG_formal_parameter` + `DW_AT_name/decl_line/type` |
| `DILocalVariable`（普通局部） | `DW_TAG_variable` + 同上 |
| `dbg.declare(ptr %N, …)` | `DW_AT_location`，如 `DW_OP_fbreg -8` |
| `DILocation` | `.debug_line` 行号表（地址 → 行:列） |

还有一个"反例"值得记住：`struct Point p;`（第 19 行）**没有机器指令**，
所以行号表里没有 19 这一行；但 `!42 DILocalVariable(p)` 仍然存在。
**变量声明与可执行代码是两件事**，这也是 `-g1` 只保留行号表后变量会全部消失的原因。

![源码、dbg.declare 与 DILocation 的逐行对照](../../assets/dwarf-debug-info-and-practice/source_metadata_map.png)

#### 3.7 小结

1. `-g -S -emit-llvm` 的输出是一张 metadata 图：`DICompileUnit`（文件）→ `DISubprogram`（函数）
   → `DILocalVariable`（变量）→ `DILocation`（坐标）。
2. 变量"在哪"由 `dbg.declare` / `dbg.value` 承载，`DILocalVariable` 只负责身份。
3. `-O0` 用 `dbg.declare`（地址），`-O1` 用 `dbg.value`（值），聚合体会拆成带 fragment 的多条记录。
4. 源码改动的影响是**局部的**：改值几乎不动 metadata，改行号全体平移，改结构才新增节点。
5. `!N` 编号不稳定，按图遍历才是正确用法。

### 第 4 章 优化之后：变量去哪了

> **实验 E3** ｜ `loop_debug.c`（8 个局部变量）｜ clang 23.1.6 + lldb 23.1.5
> 证据：`optdemo\out\lldb_O0.txt`、`lldb_O2.txt`、`dwarf_O0_info.txt`、`dwarf_O2_info.txt`

第 3 章结束时，`-O0` 的世界很美好：每个变量都有一个固定栈槽，任何一行都能读到值。
这一章把优化打开，看这份美好是怎么一步步失去的。

#### 4.1 实验设置

```c
int loop_debug(int n, int seed)
{
    int sum = 0;          /* 循环外累加，值被 printf 观察 */
    int t = 0;            /* 每次迭代的临时量，被观察     */
    int first_q = 0;      /* 第一次迭代的 q，被观察       */
    int last_t = 0;       /* 最后一次的 t，被观察         */
    int q;                /* 归纳变量，循环后不再使用     */

    for (q = 0; q < n; ++q) {
        int scratch = seed + q;      /* 只用一次，从不打印   */
        t = scratch * scratch;
        sum += t;
        if (q == 0)
            first_q = q;
        last_t = t;
    }
    printf("n=%d sum=%d first_q=%d last_t=%d\n", n, sum, first_q, last_t);
    return sum;
}
```

设计要点：

- `main` 从 **stdin** 读两个数再调用 `loop_debug`，编译器不能把参数当常量折叠；
  输入固定为 `6 5`（`input.txt`）。
- 断点设在 `first_q = q;`（第一次迭代），此时 `sum`、`t` 已有确切值，`scratch` 也刚算出来。
- 同一份源码编两个版本：`clang -gdwarf -O0/-O2 -Wl,/debug:dwarf`。

#### 4.2 实测：8 个变量只剩 2 个

`-O0` 断点命中后 `frame variable`：

```text
(int) n = 6          (int) seed = 5        (int) sum = 25
(int) t = 25         (int) first_q = 0     (int) last_t = 0
(int) q = 0          (int) scratch = 5
```

`-O2` 同一位置（`frame #0 ... [inlined]`，命中的是内联进 `main` 的副本）：

```text
(int) n = 6
(int) seed = <variable not available>
(int) sum = <variable not available>
(int) t = <variable not available>
(int) first_q = 0
(int) last_t = <variable not available>
(int) q = <variable not available>
```

| 变量 | `-O0` | `-O2` | 原因归类 |
|---|---|---|---|
| `n` | 6 | 6 | 形参，始终在寄存器（`DW_OP_reg4 RSI`） |
| `seed` | 5 | 不可用 | 闭式化后只在入口/出口有寄存器位置 |
| `sum` | 25 | 不可用 | 累加被折成闭式公式/PHI，循环体内无位置 |
| `t` | 25 | 不可用 | 每轮值被折进公式，只剩入口的 `DW_OP_consts 0` 片段 |
| `first_q` | 0 | 0 | **常量折叠**为 `DW_AT_const_value 0`，不是"有位置" |
| `last_t` | 0 | 不可用 | 同 `t` |
| `q` | 0 | 不可用 | 归纳变量被闭式化，DIE 还在但循环体内无位置 |
| `scratch` | 5 | **名字都不显示** | DIE 只剩声明，没有任何 `DW_AT_location` |

注意 `-O2` 的断点显示 `[inlined]`：编译器把 `loop_debug` 内联进了 `main`，
二进制里另有一份 out-of-line 副本，但那份副本的变量位置同样只覆盖入口/出口的 16 字节。
**内联不是"变量丢失"的直接原因，但它让"同一个变量有多个实例、各自有独立位置列表"成为常态**，
调试器必须挑选当前 PC 对应的那个实例。

#### 4.3 DWARF 证据：名字还在，位置没了

`-O0` 的每个变量都是一个固定 `DW_OP_fbreg`：

```text
0x000001b7:  DW_TAG_formal_parameter
               DW_AT_location (DW_OP_fbreg +64)    ; n
0x000001d5:  DW_TAG_variable
               DW_AT_location (DW_OP_fbreg +60)    ; sum
0x0000021b:  DW_TAG_lexical_block
0x00000228:    DW_TAG_variable
                 DW_AT_location (DW_OP_fbreg +40)  ; scratch（块作用域）
```

`-O2` 的内联实例（`DW_TAG_inlined_subroutine`，`DW_AT_abstract_origin (0x1fa "loop_debug")`）：

```text
0x000002b2:  DW_TAG_formal_parameter          ; n
               DW_AT_location (DW_OP_reg4 RSI)
0x000002b9:  DW_TAG_formal_parameter          ; seed
               DW_AT_location (0x33b: [0x140001104,0x14000111c): DW_OP_reg0 RAX)
0x000002c2:  DW_TAG_variable                  ; sum
               DW_AT_location (0x36e: [0x1400010f0,0x1400010fa):
                               DW_OP_consts +0, DW_OP_stack_value)
0x000002d4:  DW_TAG_variable                  ; first_q
               DW_AT_const_value (0)          ; 没有 location
0x000002da:  DW_TAG_variable                  ; last_t
               DW_AT_location (0x3d8: [0x1400010f0,0x1400010fa): … )
0x000002e3:  DW_TAG_variable                  ; q
               DW_AT_location (0x40d: [0x1400010f0,0x1400010fa): … )
```

四个关键事实：

1. **`scratch` 只剩"声明"没有"位置"**：`DW_TAG_lexical_block` 和它下面的
   `DW_TAG_variable("scratch")` 都还在，但没有任何 `DW_AT_location`；`-O2` 的 IR 里
   也没有它的 `#dbg_value`。LLDB 在循环体里干脆不显示这个名字。
2. **`sum/t/last_t/q` 的位置列表只覆盖 `[0x1400010f0, 0x1400010fa)`**，即函数入口的 10 字节；
   而循环体在 `[0x1400010f6,0x1400010fa) ∪ [0x140001104,0x140001175)`。PC 落不进任何区间，
   LLDB 只能报 `<variable not available>`。
3. **`first_q` 是 `DW_AT_const_value 0`**：LLDB 能打印 `0`，但那是编译期常量，
   不是"读到了内存里的变量"。
4. **`q` 的抽象 DIE（`0x248 "q"`）没有 `DW_AT_location`**：位置都挂在具体的内联实例上。
   这是 DWARF 表达内联的标准方式——抽象 DIE 描述"是什么"，实例 DIE 描述"这一份在哪"。

> 在 IR 层看更直白：`opt -O2 -S` 之后 `loop_debug` 的循环被整段替换成闭式公式
> （`%5..%33` 全是 `mul/add/zext/lshr` 的算术链），`q`、`scratch` 所在的那条 SSA 链根本不存在了。

#### 4.4 三种失效机理

把 8 个变量归类，正好覆盖三种完全不同的失败模式：

| | 机理 | 代表变量 | IR 表现 | DWARF 表现 | 调试器表现 |
|---|---|---|---|---|---|
| ① | 常量折叠 | `first_q`（`q==0` 时赋 0） | 常量直接替换 | `DW_AT_const_value` | 打印 `0`，但不是变量 |
| ② | 变量被消除 | `scratch`（只用一次、从不打印） | 无 `#dbg_value`，alloca/store/load 全没 | DIE 在，无 `DW_AT_location` | 名字都不显示 |
| ③ | 位置区间收缩 | `sum`、`t`、`last_t`、`q`、`seed` | 值被拆进 SSA/PHI/闭式公式 | location list 只覆盖入口 | `<variable not available>` |

对应的常见 pass：

- ①：`InstCombine`、`SCCP`、`CorrelatedValuePropagation`、`GVN`。
- ②：`SROA` + `mem2reg`（拆栈槽）、`EarlyCSE`/`GVN`（消冗余 load）、`InstCombine`（折叠算术）、
  `Inliner`（调用点合并）。
- ③：`LoopRotate`、`LCSSA`、`LoopVectorize`、`SROA`、`RegAlloc`（位置变成区间）、
  `LiveDebugValues`（把 `dbg.value` 转成 location list）。

> 一句话区分：**① 值已知（常量）；② 值/变量不存在（无位置）；③ 值存在但当前 PC 查不到（无覆盖）**。

#### 4.5 debugify：PASS 不等于变量可用

`debugify` 会给 IR 里**每条指令**伪造一个 `DILocalVariable`（名字用行/列号，如 `"8"`、`"31"`）
并附上 `#dbg_value`；`check-debugify` 再检查经过 pass 之后这些记录还在不在。
它测的不是源码变量名，而是"**这条指令描述的值，优化后还能不能被描述**"。

```bat
:: A. 含真实 DWARF 的 IR 直接跑：debugify 会跳过
opt -passes="debugify,instcombine,check-debugify" -S loop_O0_full.ll -o out\dbg_ic_real.ll
::   -> ModuleDebugify: Skipping module with debug info

:: B. 先剥掉真实调试信息，再 debugify
opt -strip-debug -S loop_O0_full.ll -o nodbg\loop_O0.ll
opt -passes="debugify,instcombine,check-debugify" -S nodbg\loop_O0.ll -o out\dbg_ic_O0.ll
```

实测输出：

```text
WARNING: Missing line 8
WARNING: Missing line 15
...
WARNING: Missing line 83
CheckModuleDebugify: PASS
```

两个 IR 都是 **PASS**。这正是最容易误读的地方：

- `PASS` 只说明"调试记录结构合法、没有引用被删变量的悬空记录、行号没有缺"，
  **不保证源码变量还能取到值**。
- 本实验里 `instcombine` 删掉两条 `alloca` 后，对应 `#dbg_value` 被写成 `ptr poison`，
  `check-debugify` 依然 PASS——`poison` 是合法 SSA 值，不算"记录损坏"。
- `Missing line 8/15/…/83` 也不是变量丢失，而是 debugify 给部分指令生成的行号超出源文件
  （55 行）造成的测试夹具噪声。

真正的证据是把 debugify 后的 IR 再编译回可执行文件、看 DWARF（`out\no_location.txt`）：

```text
-- debugify only:
DW_TAG_variable          name=31
DW_TAG_variable          name=46
-- debugify+instcombine:
DW_TAG_variable          name=31
DW_TAG_variable          name=51
```

即两份二进制里恒有 2 个合成变量没有任何 DWARF location；对比编号可见 `46` 在 instcombine 后消失、
换成了 `51`。另有 2 个变量的 `#dbg_value` 变成 `ptr poison`：

```llvm
#dbg_value(ptr poison, !22, !DIExpression(), !56)    ; var "8"  —— 原 alloca 没了
#dbg_value(ptr poison, !106, !DIExpression(), !127)  ; var "36" —— 原 alloca 没了
```

`poison` 在这里的含义是：**这条变量的定义指令已经不存在，且没有等价的值可以替换**。
调试器读到 poison 或没有 location，就只能报 `<optimized out>`。

#### 4.6 追踪到具体 pass

`-print-after-all` 配合一个小脚本，可以精确看到 `scratch` 的调试记录在哪一步消失
（`out\run_all.log` 第 6 步，`trace_scratch3.py`）：

```text
start: ALIVE | MemProfRemoveInfo on [module]
GONE  <- EntryExitInstrumenterPass on loop_debug
ALIVE <- OpenMPOptPass on [module]
GONE  <- PromotePass on loop_debug
ALIVE <- AlwaysInlinerPass on [module]
GONE  <- InlinerPass on (loop_debug)
ALIVE <- LoopDeletionPass on loop %.lr.ph in function loop_debug (invalidated)
GONE  <- SROAPass on loop_debug      <-- 从此不再出现
final: GONE
```

`SROA` 把 `alloca i32`（`scratch` 的栈槽）拆成 SSA 值后，原来的 `#dbg_declare` 必须改写成
`#dbg_value`；如果某个片段没有任何 SSA 值对应，就只能留下"没有位置的变量"。

`instcombine` 的路径更直接——代数化简 + 死代码消除：

```llvm
; 输入（-O0，mem2reg 之后）
%scratch = add i32 %seed, %q          ; int scratch = seed + q;
%t       = mul i32 %scratch, %scratch ; t = scratch * scratch

; instcombine 看到 %scratch 只有一个使用者、且是纯算术：
;   1) 把 %scratch 内联进 mul：%t = (seed+q) * (seed+q)
;   2) %scratch 无人使用 → 删除 add 指令
```

指令一删，挂在它上面的 `#dbg_value` 就没有"值"可指。LLVM 在替换指令时会调用
`replaceInstUsesWith` / `substituteDebugValuesForInst`，但对"整条指令消失且没有替代值"
的情况只能写 `poison`（或让记录失配）。

> 不是 pass 故意丢调试信息，而是 pass 的**语义变换**与调试信息的**"变量 = 值 + 位置"模型**
> 之间没有一一对应关系：优化把 1 个变量拆成 N 个 SSA 值、或把 N 条指令合成 1 条时，
> 调试信息只能近似。第 5 章会看到 LLVM 如何用 Assignment Tracking 把这件事变成"有结构的约定"。

#### 4.7 拿到 `<optimized out>` 后的排查顺序

1. **看 DIE 在不在**：`llvm-dwarfdump --debug-info exe | grep -A3 '"变量名"'`。
   没有 DIE → 属于机理 ②，变量被彻底消除。
2. **看有没有 `DW_AT_const_value`**：有 → 机理 ①，值在编译期已知，不是 bug。
3. **看 `DW_AT_location` 的区间**：把当前 PC（`frame #0` 的地址）代进去，
   不在任何区间 → 机理 ③，位置列表没覆盖到这里。
4. **回 IR 看 `#dbg_value`**：`-O2` 的 `.ll` 里该变量是否还有记录、是否变成 `poison`/`undef`。
5. **定位 pass**：`-print-after-all` + 按变量名过滤，找到记录第一次消失的那一步。
6. **判断是否可修**：如果是 pass 没有调用 `salvageDebugInfo`/`replaceAllDbgUsesWith`，
   那就是上游可改进项；如果是常量折叠或死代码，则属于优化本身的语义。

### 第 5 章 从 MIR 到位置列表

> **实验 E4** ｜ `optdemo/ldv/` ｜ clang/llc 23.1.6 ｜ 证据：`out\ldv_isel.log`、`ldv_regalloc.mir`、
> `ldv_before.log`、`ldv_after.log`、`ldv_demo.dwarf.txt`

第 4 章停在"位置列表只覆盖入口 10 字节"这个现象上。这一章往下走一层：**位置列表是谁算出来的、
为什么算出来是这样**。

#### 5.1 问题：IR 里的"值"到机器码里的"位置"

IR 层的 `#dbg_value(i32 %16, !30, …)` 说的是"变量 = SSA 值 `%16`"。可是机器码里没有 SSA 值，
只有寄存器和栈槽；而且 `%16` 可能被寄存器分配器放进 `%edi`、又在函数调用前被 spill 到 `[rsp+4]`、
调用后再 load 回 `%eax`。**同一个变量在一条指令流上会搬家多次**，DWARF 的位置列表就是这些
"搬家记录"压缩后的结果。

#### 5.2 `DBG_VALUE` 的三种形态

用一个最小例子（`ldv_demo.ll`，`llc -O0`）观察同一份 IR 在流水线下游的样子：

```c
int spill_demo(int n) {
    int x = n + 42;      // x 需要跨过对 use() 的调用
    int y = use(x);
    return x + y;
}
```

**① ISel 之后**（`out\ldv_isel.log`）：`DBG_VALUE` 引用虚拟寄存器：

```text
%7:gr32 = ADD32ri %1:gr32(tied-def 0), 42, ...
DBG_VALUE %7:gr32, $noreg, !"x", !DIExpression(), debug-location !7
CALL64pcrel32 ... @use, ...
```

`$noreg` 表示"无额外基址寄存器"，值就在 `%7` 里。

**② 寄存器分配之后**（`out\ldv_regalloc.mir`）：因为调用会破坏 `%edi`，x 被 spill 到 `%stack.0`：

```text
MOV32mr $rsp, 1, $noreg, 4, $noreg, $edi :: (store (s32) into %stack.0)
DBG_VALUE $rsp, 0, !8, !DIExpression(DW_OP_plus_uconst, 4), debug-location !7
MOV32rm $rsp, 1, $noreg, 4, $noreg :: (load (s32) from %stack.0)
```

`DBG_VALUE $rsp, DW_OP_plus_uconst 4` 就是"x 在 `[rsp+4]`"。

**③ LiveDebugValues 之后**：它把零散的 `DBG_VALUE` 沿 CFG 传播、在 join 点合并、
在 clobber 处截断，最后交给 `DwarfDebug` 写成 `.debug_loc` 的区间。

> 顺带一个实用细节：本机 LLVM 是 release 构建，`-debug-only=livedebugvalues` **不可用**
> （`LLVM_DEBUG()` 被编译掉），只能用 `-print-before/-print-after=livedebugvalues` 看 MIR 前后对比。
> 要看内部日志得自己编一个 `-DLLVM_ENABLE_ASSERTIONS=ON` 的 `llc`。

#### 5.3 变量 x 的位置时间线

![变量 x 在机器码上的位置时间线](../../assets/dwarf-debug-info-and-practice/timeline_x86_location.png)

| PC | 指令 | x 的实际位置 | DWARF 是否知道 |
|---|---|---|---|
| `0x0` | `pushq %rax` | —（未定义） | 否 |
| `0x1` | `addl $42, %edi` | `%edi` | **否**（没有 `DBG_VALUE` 指向寄存器） |
| `0x4` | `movl %edi, 4(%rsp)` | 写 `[rsp+4]` | 否 |
| `0x8` | `callq use` | `[rsp+4]` | **是**：`DBG_VALUE $rsp + 4` |
| `0xd` | `movl %eax, %ecx` | `[rsp+4]` | 是（区间延续） |
| `0xf` | `movl 4(%rsp), %eax` | 读回 `%eax` | 是（仍报栈槽） |
| `0x13` | `addl %ecx, %eax` | `%eax` | 是（仍报栈槽） |
| `0x15` | `popq %rcx; retq` | `%eax`（返回值） | 是（仍报栈槽） |

最终 DWARF（`out\ldv_demo.dwarf.txt`）：

```text
DW_TAG_variable
  DW_AT_location (0x00000000:
    [0x0000000000000008, 0x0000000000000017): DW_OP_breg7 RSP+4)
  DW_AT_name ("x")
```

两个反直觉但重要的点：

1. **`0x1`–`0x8` 没有区间**。x 明明在 `%edi` 里，但 MIR 里没有任何 `DBG_VALUE %edi`，
   所以位置列表不覆盖它——调试器在这个区间会说 `x = <optimized out>`。
   这不是 `-O2` 的专利，**`-O0` 也有"可用但不可见"的窗口**。
2. **reload 回 `%eax` 之后，DWARF 仍报 `[rsp+4]`**。因为 `DBG_VALUE` 只有一条、在 store 之后，
   LiveDebugValues 把它的有效范围延伸到变量死亡为止，它不知道 `%eax` 里也有一份。
   对调试器来说这是"保守但正确"（栈槽里的值没被改写），只是不是最优位置。

对照指令引用（InstrRef）路径，同一份 IR 走 `DBG_INSTR_REF` 时 x 根本不 spill，
位置变成 `[0x6,0xb): DW_OP_reg5 RDI`——**能覆盖更精确的寄存器区间，但覆盖范围仍取决于
`DBG_INSTR_REF` 锚在哪几条指令上**。

#### 5.4 位置列表怎么算出来：两张 SSA 图拼起来

InstrRef 文档把算法拆成两个互相独立的"值到值"与"值到位置"图，最后合并：

**阶段 A：变量名 ↔ 值**

```text
对每个基本块，从入口状态开始：
  遇到 DBG_VALUE(v, Var)  → state[Var] = v
  遇到 def/use            → 记录 v 的流动
在每个 join 点，若各前驱的 state[Var] 不同 → 建 PHI
```

**阶段 B：值 ↔ 物理位置**

```text
逐条指令跟踪每个 SSA 值在哪个 reg / stack slot：
  COPY        → 值跟着复制
  CALL        → 被 clobber 的 reg 里的值失效（或按 spill 找栈槽）
  STORE/LOAD  → 值与栈槽互相映射
  regalloc 后 → 每个 vreg 已有确定的物理位置
```

**合并**：`state[Var] = v` 加上 `v → reg/slot`，得到 `Var @ PC → reg/slot`；
连续相同的 PC 合并成一个区间，不同就切段——这就是位置列表。

用本实验的 MIR 走一遍：

| 位置 | MIR 事件 | 变量 x 的抽象状态 |
|---|---|---|
| `0x1` 后 | `%7 = ADD32ri …` | x = `%7`（`DBG_VALUE` 还没出现） |
| `0x8` 前 | `MOV32mr [rsp+4], %edi`；`DBG_VALUE $rsp+4` | x = mem(`$rsp+4`) |
| `call` | `$edi` 被 clobber | 位置不变（x 已在内存里） |
| `0xf` | `%eax = MOV32rm [rsp+4]` | 仍 = mem(`$rsp+4`)（load 不改变"老家"） |
| 函数尾 | 没有新的 `DBG_VALUE` | 沿用 mem(`$rsp+4`) |

状态在 `0x8` 之后没有变化，所以整个 `[0x8,0x17)` 合成一个区间。

#### 5.5 什么时候会"断"

| MIR 事件 | 对位置列表的影响 |
|---|---|
| 寄存器被 clobber 且没有 spill 记录 | 区间结束（后续 PC 不可见） |
| 出现新的 `DBG_VALUE`（换了位置） | 旧区间结束，新区间开始 |
| `DBG_VALUE $noreg, …, undef` / poison | 变量在该点之后"死亡" |
| 变量离开词法作用域 | 区间结束 |
| 没有 `DBG_VALUE` 覆盖的 PC | 不产生区间（本例 `0x1`–`0x8`） |

> **一句话**：`DBG_VALUE` 是锚点，LiveDebugValues 沿 CFG **向前传播**、在 join 点**合并**、
> 在 clobber/死亡处**截断**，最后把连续相同的状态压成区间。
> 所以位置列表的质量 = 锚点密度 × 传播/合并精度。

#### 5.6 `dbg.value` 的六个结构性缺点

第 4 章看到的 `poison`、无位置、区间收缩，不是某个 pass 的 bug，而是 `dbg.value` 模型的固有摩擦：

| # | 缺点 | 后果 |
|---|---|---|
| 1 | 它是**真指令**（`CallInst`），混在普通指令流里 | 不期望它的 pass 会误删/误移；`TailCallElim` 甚至会因尾部多出 `dbg.value` 放弃 tail call |
| 2 | 语义是"某点的值"，不是"一次源码赋值" | 一次赋值对应多条指令（store/memcpy/memset/逐字段写）时无法表达 |
| 3 | **位置决策过早** | `-O0` 就钉在 alloca 或某个 SSA 值上，中端每改一次都要手工维护，容易不准确或不完整 |
| 4 | 丢指令 = 丢变量 | 删除指令后 debug use 变 `undef`/`poison`，只能靠 pass 作者主动 salvage |
| 5 | 没有"赋值 ↔ store"的反向索引 | DSE 删 store 时找不到该失效哪条调试记录；store 合并/拆分也跟不动 |
| 6 | 与 SSA/regalloc 天然有张力 | SSA 值在 MIR 消失，必须靠 `DBG_INSTR_REF`/`DBG_PHI`/`LiveDebugValues` 重建映射，每个 target 都要实现 hook |

#### 5.7 两个正交的改进：Debug Records 与 Assignment Tracking

LLVM 正在用两个互不依赖的改动来修补上面的摩擦：

| 改动 | 换掉的是什么 | 机制 |
|---|---|---|
| **Debug Records** | "调试信息怎么放在 IR 里"（指令 → 附着在指令上的非指令记录） | `#dbg_value` / `#dbg_declare` / `#dbg_assign` 不占指令链表，pass 默认看不到 |
| **Assignment Tracking** | "变量位置什么时候、依据什么决定"（早决定 → 推迟） | `#dbg_assign` + `DIAssignID` 记录源码赋值并关联 store，位置留到中端之后用数据流分析定 |

Assignment Tracking 的本机样本（`out\at_o1.ll`，`-O1` + `-fexperimental-assignment-tracking=forced`）：

```llvm
%2 = alloca ptr, align 8, !DIAssignID !64
#dbg_assign(i1 poison, !60, !DIExpression(), !64, ptr %2, !DIExpression(), !65)
%1 = alloca [64 x i8], align 1, !DIAssignID !117
#dbg_assign(i1 poison, !111, !DIExpression(), !117, ptr %1, !DIExpression(), !118)

!26 = !{i32 7, !"debug-info-assignment-tracking", i1 true}
!64 = distinct !DIAssignID()
```

两个观察：

1. `#dbg_assign` 只出现在 **`main` 里仍由栈槽承载的变量**（`n`、`seed`、`buf`）；
   `loop_debug` 内的变量在 `-O1` 已被提升成 SSA，只剩 `#dbg_value`。
   **Assignment Tracking 管"有存储的赋值"**，与 SSA 值追踪分工。
2. `i1 poison` 是"要赋的值"——对 alloca 来说地址里还没有有意义的值，所以先记 `poison`；
   真正的赋值由后面 store 的 `DIAssignID` 关联。这就是"延迟决策"的载体。
   `-O0` 不跑优化流水线，即使 `forced` 也不产生 `#dbg_assign`（实测计数为 0）。

它如何逐条对付 5.6 的缺点：

| 缺点 | Assignment Tracking 的做法 |
|---|---|
| 2（只记某点的值） | `#dbg_assign` 显式标记一次源码赋值（Variable + Address + 值表达式） |
| 5（无反向索引） | `DIAssignID` 让 marker 与 store 双向可查；store 删除则 marker 失效，合并则 `mergeDIAssignID` |
| 3（决策过早） | marker 只记"赋值发生了"，用内存/寄存器/常量留到 ISel 之后的数据流分析决定 |
| 1（是指令） | 与 Debug Records 一起变成非指令记录 |
| 4（丢指令即丢变量） | store-like fallback：marker 没了，只要 store 目标仍是变量存储，就算一次赋值 |
| 6（后端映射复杂） | 在 MIR 层 lower 成 `DBG_INSTR_REF`，与指令引用机制对接 |

**状态与边界**：Clang 默认启用，但 LTO/ThinLTO、指定 LLDB debugger tuning 时默认关闭；
`opt` 不会自动跑，需要显式 `-passes=declare-to-assign`。文档里的 TODO 还包括
sret/byval 传进来的存储地址、被 `DIExpression` 修饰过地址的 `#dbg_declare` 等。

> `dbg.value` 是"在某点声明值"的**弱契约**，靠每个 pass 自觉维护；
> Assignment Tracking 把它换成"记录源码赋值 + 关联 store + 延迟选位置"的**强契约**。
> 两者合起来，才让"优化后变量还在不在"从"靠 pass 作者良心"变成"有结构可依"。

#### 5.8 小结

1. 位置列表不是"编译时一次写死"，而是 `DBG_VALUE` 锚点在 CFG 上传播、合并、截断的结果。
2. `-O0` 也可能出现位置空洞（`0x1`–`0x8`），`<optimized out>` 不等于"开了优化"。
3. `dbg.value` 的六个结构性缺点是第 4 章所有现象的共同根因。
4. Assignment Tracking 与 Debug Records 分别修"决策时机"与"承载形式"，
   是理解新版 LLVM 调试信息行为的关键背景。

### 第 6 章 体积与覆盖率：调试信息的成本

> **实验 E5** ｜ `sizedemo/` ｜ clang 23.1.6 ｜ 证据：`out\metrics.json`、`out\metrics.csv`、`out\tables.md`

前五章都在问"调试信息对不对"。这一章换成"调试信息贵不贵"：把同一份程序按
`-g0 / -g1 / -gline-tables-only / -g / -gsplit-dwarf` 编五遍，量体积、量覆盖率。

#### 6.1 方法与口径

**两个被测程序**：

| 程序 | 规模 | 作用 |
|---|---|---|
| `sizedemo.c` | 1 个 TU，几个函数 + struct/数组/循环，约 120 行 | 小程序的真实比例（PE 对齐和 CRT 会淹没调试段） |
| `bigdemo.c` | 由 `gen_big.py` 生成，**400 个相似函数**，约 2400 行 | 让调试信息的**比例**显现出来 |

**四个变体**，每个再各来一份 `-O0` / `-O2`：

```bat
clang -gdwarf -g                -O0 -Wl,/debug:dwarf -o ...
clang -gdwarf -g1               -O0 -Wl,/debug:dwarf -o ...
clang -gdwarf -gline-tables-only -O0 -Wl,/debug:dwarf -o ...
clang -gdwarf -gsplit-dwarf     -O0 -Wl,/debug:dwarf -o ...
```

**三个口径**：

1. **文件体积**：`Get-Item` 的 `Length`，含 PE 对齐与 CRT，所以比各段之和大。
2. **调试段体积**：`llvm-size -A`，把 `.debug_*` 段求和；split 还要加 `.dwo`。
3. **覆盖率**：
   - `llvm-dwarfdump --statistics`：`#source variables`、`#source variables with location`、
     以及 `DW_AT_location` 覆盖的字节数；
   - `llvm-locstats`：把字节覆盖换算成 **PC 覆盖率**和**变量分桶**。

> `llvm-locstats.py` 会去找**与自己同目录**的 `llvm-dwarfdump`，所以复现时要把它复制到
> `.toolchain\bin\`。本文统一用 `payload = exe 内 .debug_* 之和 (+ .dwo 大小)`。

#### 6.2 bigdemo：400 个函数下的比例

**`-O0`**

| 变体 | exe 文件 | exe 调试段 | `.dwo` | 总载荷 | 变量 DIE | PC 覆盖 |
|---|---:|---:|---:|---:|---:|---:|
| `-g0` | 1262.5 KB | 0 | – | 0 | 0 | – |
| `-g1` | 1314.5 KB | 49.5 KB | – | 49.5 KB | 0 | – |
| `-gline-tables-only` | 1314.5 KB | 49.5 KB | – | 49.5 KB | 0 | – |
| `-g` | 1368.5 KB | 104.5 KB | – | 104.5 KB | 2,438 | 100% |
| `-gsplit-dwarf` | 1326.0 KB | 60.1 KB | 46.6 KB | 106.7 KB | 2,438 | 100% |

**`-O2`**

| 变体 | exe 文件 | exe 调试段 | `.dwo` | 总载荷 | 变量 DIE | PC 覆盖 |
|---|---:|---:|---:|---:|---:|---:|
| `-g0` | 1204.0 KB | 0 | – | 0 | 0 | – |
| `-g1` | 1233.5 KB | 27.3 KB | – | 27.3 KB | 0 | – |
| `-gline-tables-only` | 1233.5 KB | 27.3 KB | – | 27.3 KB | 0 | – |
| `-g` | 1397.0 KB | 191.1 KB | – | 191.1 KB | 1,382 | **62%** |
| `-gsplit-dwarf` | 1249.0 KB | 41.8 KB | 93.5 KB | 135.2 KB | 1,382 | **62%** |

三个立刻能读出的结论：

- `-g1` 与 `-gline-tables-only` **逐字节相同**：两者都只保留行号/函数名，**0 个变量 DIE**。
- `-O2 -g` 的调试载荷（191.1 KB）反而比 `-O0 -g`（104.5 KB）**更大**，因为位置列表膨胀：
  `.debug_loc` 一项就占 **61%**（119.5 KB / 191.1 KB）。
- `-gsplit-dwarf` 把 exe 里的调试段从 191.1 KB 降到 41.8 KB（**-78%**），
  但 `.dwo` 还有 93.5 KB，总载荷只比 `-g` 少 **29%**。

#### 6.3 sizedemo：小 TU 上看不出差别

| 变体 | `-O0` exe | `-O0` 调试段 | `-O2` exe | `-O2` 调试段 | 变量 DIE（O0/O2） | `-O2` PC 覆盖 |
|---|---:|---:|---:|---:|---|---:|
| `-g0` | 1172.0 KB | 0 | 1178.5 KB | 0 | 0 / 0 | – |
| `-g1` | 1176.0 KB | 1.8 KB | 1182.0 KB | 1.2 KB | 0 / 0 | – |
| `-gline-tables-only` | 1176.0 KB | 1.8 KB | 1182.0 KB | 1.2 KB | 0 / 0 | – |
| `-g` | 1179.0 KB | 5.2 KB | 1186.5 KB | 5.7 KB | 85 / 47 | 81% |
| `-gsplit-dwarf` | 1178.0 KB | 2.7 + 3.6 KB | 1183.5 KB | 1.9 + 3.9 KB | 85 / 47 | 81% |

小程序里 `-g` 只占文件体积的 **0.4%**，`-g1` 只占 0.15%。
**调试信息成本随函数/变量数量增长，不是固定百分比**——所以评估体积必须用接近真实规模的
程序（这就是 `bigdemo` 存在的理由），否则会被 PE 对齐与 CRT 淹没。

#### 6.4 覆盖率：1382 个变量，只有 62% 的 PC 能读到

`llvm-locstats` 对 `bigdemo -O2 -g` 的分桶：

```text
0%          682  (33%)     <- 完全不可用的变量
(0%,10%)      2
[30%,40%)   342  (16%)
[50%,60%)     1
[60%,70%)   341  (16%)
[80%,90%)   342  (16%)
[90%,100%)  340  (16%)
100%         13
```

读法很关键：

- **DIE 层面**：1382 个变量全都有 `DW_AT_location`，`vars w/ loc` 也是 1382/1382；
- **PC 层面**：整体覆盖只有 **62%**，且 **33% 的变量落在 0% 桶**。

这正是第 4 章"`<variable not available>`"的量化版本：**"DIE 挂了 location"与"断点处能读到"
是两件事**。只看 `--statistics` 的 `vars with location` 会得出"100% 覆盖"的错误结论，
必须看 `llvm-locstats` 的 PC 覆盖率。

#### 6.5 DWARF 4 与 DWARF 5：位置列表的重做

同一份 `bigdemo.c -O2 -g`，只换 `-gdwarf-4` / `-gdwarf-5`：

| 段 | DWARF 4 | DWARF 5 |
|---|---:|---:|
| 位置相关 | `.debug_loc` **119,517** | `.debug_loclists` **47,411** |
| `.debug_info` | 56,690 | 42,025 |
| `.debug_addr` | – | 2,824 |
| 范围 | `.debug_ranges` 64 | `.debug_rnglists` 30 |
| 字符串索引 | – | `.debug_str_offsets` 1,548 |
| **调试段合计** | **195,731** | **113,689** |

DWARF 5 省了 **42%**，其中 `.debug_loc` → `.debug_loclists` 一项就省了 **60%**。
原因是结构不同：

- DWARF 4 的 `.debug_loc` 是"裸"的区间表：每项 `(low_pc, high_pc, expr)` 用**绝对地址**，
  没有版本头、没有索引表、没有压缩。
- DWARF 5 的 `.debug_loclists` 增加段头 + **偏移表**，条目支持
  `DW_LLE_base_addressx` + `DW_LLE_offset_pair`，地址相对基址、复用 `.debug_addr` 的地址池。

```text
locations list header: length = 0xB92F, version = 0x0005, addr_size = 0x08,
                        seg_size = 0x00, offset_entry_count = 0x055C  (1372 项)
0x0000157C:
  DW_LLE_base_addressx   (0x0000000000000000)
  DW_LLE_offset_pair     (0x13, 0xBD):
      DW_OP_consts +0, DW_OP_stack_value
```

**DWARF 5 是六组实验里唯一"体积下降、调试体验不变"的选项**，所以新版工具链默认 DWARF 5。

#### 6.6 Split DWARF：把成本从发布物挪到调试时

`-gsplit-dwarf` 把调试信息拆成两半：

| 产物 | 内容 | 谁需要 |
|---|---|---|
| `<exe>` | 机器码 + **skeleton unit** + `.debug_line` + `.debug_addr` + `.debug_rnglists` | 运行时不需要；调试器需要它定位地址 |
| `<exe>-<name>.dwo` | 所有类型/变量/函数 DIE（`.debug_info.dwo`、`.debug_loclists.dwo` …） | **只有调试器**需要 |

exe 里的 skeleton（`bigdemo_-O2_split5.exe`）：

```text
0x00000000: Compile Unit: length = 0x2c, version = 0x0005,
            unit_type = DW_UT_skeleton, DWO_id = 0x5496c4ad6396e21a
0x00000014: DW_TAG_skeleton_unit
              DW_AT_dwo_name   ("…-bigdemo.dwo")
              DW_AT_stmt_list  (0x0)        ; 行号表仍在 exe
              DW_AT_addr_base  (0x8)        ; .debug_addr 的基址
              DW_AT_rnglists_base (0xc)
              DW_AT_low_pc / DW_AT_ranges   ; 函数地址范围仍在 exe
```

`.dwo` 里的 split CU 用同一个 `DWO_id` 配对；**调试器靠它把 skeleton 和 `.dwo` 关联起来**，
找不到匹配的 `.dwo` 就只剩行号。

`.dwo` 的段（`bigdemo -O2 -g -gsplit-dwarf`，DWARF 5 版，100,655 B）：

| 段 | 大小 | 说明 |
|---|---:|---|
| `.debug_loclists.dwo` | 47,409 | 位置列表（大头） |
| `.debug_info.dwo` | 39,382 | 主 DIE 树 |
| `.debug_rnglists.dwo` | 8,923 | 范围 |
| `.debug_str.dwo` | 2,140 | 字符串 |
| `.debug_str_offsets.dwo` | 1,548 | 字符串索引 |
| `.debug_abbrev.dwo` | 661 | 缩写表 |

> 注意 `.debug_addr`（exe）与 `.debug_loclists.dwo`（dwo）是一对：
> **地址放 exe（链接时才定），位置放 dwo（编译时就定）**。

多个 `.dwo` 可以打包成一个 `.dwp`（`.debug_cu_index`/`.debug_tu_index` 按 `DWO_id` 建索引）：

```bat
llvm-dwp -e app.exe -o app.dwp     :: 从 exe 的 skeleton 找 .dwo 并打包
```

本实验只有 1 个 `.dwo`，`.dwp` 大小约等于 `.dwo`；真实项目里"exe + N 个 `.dwo`"可以收敛成
"exe + 1 个 `.dwp`"，代价是随机访问要查索引表。

#### 6.7 取舍：三个维度，不是一条曲线

| 维度 | `-g1` / line-tables-only | `-g` | `-gsplit-dwarf` |
|---|---|---|---|
| 可下断点/看调用栈 | ✅ | ✅ | ✅ |
| 看局部变量 | ❌（0 个变量 DIE） | ✅ | ✅（需能访问 `.dwo`） |
| 发布物体积 | 最小 | 最大 | exe 小，但总载荷≈`-g` |
| 调试器加载 | 最快 | 慢（解析全部 DIE） | 首次按需加载 `.dwo` |
| 构建时间 | 快 | 慢 | **编译更快**（调试信息不进目标文件） |
| 仓库/缓存 | 小 | 大 | exe 小，`.dwo` 需另存（否则丢变量） |

量化（`bigdemo -O2`）：

- **每多 1 KB 买到什么**：`-g` 比 `-g1` 多 **163.8 KB**（191.1 vs 27.3），
  换来 1,382 个变量的 location，平均 **约 121 B/变量**。
- **`-O2` 的有效覆盖**：2,063 个样本里 682 个（33%）PC 覆盖为 0%；
  `-O0` 时 100% 的变量都在 100% 桶。**`-O0 -g` 是体验最好但体积最大，`-O2 -g` 是体积更大但体验打折。**
- **split 的收益**：exe 内调试段 -78%，但总载荷只少 29%。真正省的是**发布物/安装包**里的字节。
- **DWARF 5 的收益**：总调试段 -42%，是唯一"体积↓、体验不变"的开关。

| 场景 | 建议 |
|---|---|
| 发布版、只需崩溃栈符号化 | `-g1` 或 `-gline-tables-only` |
| 发布版、要能 attach 调试变量 | `-g -gsplit-dwarf`，保留 `.dwo`（或打包 `.dwp`） |
| 开发/CI 调试 | `-O0 -g`（覆盖率 100%，别用 `-O2` 折磨自己） |
| 性能分析但仍想看变量 | `-O2 -g -gdwarf-5`，接受 33% 变量不可用 |
| 体积敏感（嵌入式/大仓） | `-gline-tables-only` + 独立符号服务器 |

![五种编译变体的体积与覆盖率对比](../../assets/dwarf-debug-info-and-practice/size_coverage.png)

> **一句话**：调试信息大小和调试体验不是线性关系。`-g1` 用约 25% 的体积买到"能断点但不能看变量"；
> `-g` 用 100% 买到"变量可见"，但 `-O2` 下只有约 67% 的变量真正可用；
> `-gsplit-dwarf` 不改变总量，只把成本从"发布物"挪到"调试时"；
> `-gdwarf-5` 是唯一同时改善体积和体验的开关。

### 第 7 章 消费者：谁在读这些字节

> **实验 E6** ｜ `crashlab/` ｜ clang 23.1.5 + lldb 23.1.5 ｜ 证据：`out\asan_report_raw.txt`、
> `pc_symbols_pretty.txt`、`lldb_add.log`、`prof_disc.exe` 行号表

前六章站在生产者的角度：前端生成、优化维护、后端写出。这一章换成消费者：**同样的字节，
LLDB 拿它设断点，ASan 拿它符号化，AutoFDO 拿它归因**。三者的需求并不相同。

#### 7.1 ASan + llvm-symbolizer：地址怎么变回 `file:line`

故意越界写 8 字节：

```c
static void process(int n)
{
    unsigned char *buf = (unsigned char *)malloc(8);
    for (int i = 0; i < n; ++i)   /* n=16，越界 8 字节 */
        buf[i] = (unsigned char)(i * 7);
    ...
}
```

```bat
clang -fsanitize=address -gdwarf -O1 ^
      -Wl,/debug:dwarf -Wl,/DYNAMICBASE:NO ^
      -o out\asan_crash.exe asan_crash.c
```

两个设置决定了这个实验能不能做成：

1. **`ASAN_SYMBOLIZER_PATH`** 指向 `llvm-symbolizer.exe`。Windows 上 ASan 默认只打印
   `module+offset`；设了它之后报告里直接出现 `process ... asan_crash.c:24:16`。
2. **`-Wl,/DYNAMICBASE:NO`** 固定 image base，让报告里的 `0x140002a15` 与文件地址一致，
   方便手工把地址喂给 symbolizer 复核。

报告（`out\asan_report_raw.txt` 节选）：

```text
==23296==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x100540120138
WRITE of size 1 at 0x100540120138 thread T0
    #0 0x000140002a15 in process E:\...\asan_crash.c:24:16
    #1 0x000140002a15 in main E:\...\asan_crash.c:32:5
    #2 0x000140002f2f in __scrt_common_main_seh(void) (...)

0x100540120138 is located 0 bytes after 8-byte region [0x100540120130,0x100540120138)
allocated by thread T0 here:
    #1 0x000140002493 in malloc (...)
    #2 0x0001400029a0 in process E:\...\asan_crash.c:16:43
```

手工复核（`out/pc_symbols_pretty.txt`）：

```text
0x000140002a15 | llvm-symbolizer --obj=out\asan_crash.exe --functions=short --inlines
process
E:\...\asan_crash.c:24:16
main
E:\...\asan_crash.c:32:5
```

一个地址展开成**两帧**，因为 `-O1` 把 `process` 内联进了 `main`；
`--inlines` 让 symbolizer 用 `DW_TAG_inlined_subroutine` / `DW_AT_call_line` 还原内联栈。

对照实验：**同样的地址、`-g0` 版本**（`out/pc_symbols_nodebug.txt`）全部是 `??:0:0`。
→ symbolizer 的"名字 + 行号"完全依赖 DWARF，不是靠符号表猜出来的。
而 `__scrt_common_main_seh` 这类 CRT 地址没有 DWARF，只能给 `module+offset`——
**没调试信息的模块，symbolizer 也只能到函数名/偏移**。

| 报告里的元素 | 来源 |
|---|---|
| 崩溃类型、地址、shadow | ASan runtime（插桩 + shadow memory） |
| `#0 process …:24:16` | `.debug_line` 行号表 + `.debug_info` 的 `DW_TAG_subprogram` |
| `#1 main …:32:5`（与 #0 同地址） | DWARF 内联信息（`DW_TAG_inlined_subroutine` + `DW_AT_call_line`） |
| 分配点 `process …:16:43` | 同上（malloc 调用点的行号表） |
| `__scrt_common_main_seh` 只有名字 | 符号表，无 DWARF |

#### 7.2 LLDB：断点、变量、表达式

`debug_target.c` 准备了 `Point` / `Walker` 两个结构体和 `add()` / `walk()` 两个函数，
`walk()` 通过指针修改结构体，便于演示 `p *w`、`p w->cur.x`、`expr w->cur.x = 42`。

**Session A：在 `add()` 里断点**（`out/lldb_add.log`）：

```text
(lldb) breakpoint set --file debug_target.c --line 27
Breakpoint 1: where = debug_target.exe`add + 12 at debug_target.c:27:18,
              address = 0x000000014000119c
(lldb) frame variable
(int) a = 0
(int) b = 4
(int) result = 69
(lldb) expr (int)(a * 10 + b)
(int) $0 = 4
(lldb) expr a = 100
(int) $1 = 100
(lldb) memory read --size 4 --format d --count 3 &a
0x45a8bcf890: 100
0x45a8bcf894: 4
0x45a8bcf898: 2078085217      <- result 未初始化，读到的是栈垃圾
```

**Session B：在 `walk()` 里看结构体**（`out/lldb_walk.log`）：

```text
(lldb) breakpoint set --file debug_target.c --line 44
(lldb) frame variable
(Walker *) w = 0x...
(int) n = 6
(lldb) p w->cur.x
(int) 0
(lldb) expr w->cur.x = 42
(int) $1 = 42
(lldb) type lookup Walker
struct  { Point origin; Point cur; int steps; long dist2; }
(lldb) image lookup -t Walker
id = {0x0000052a}, name = "Walker", byte-size = 24, decl = debug_target.c:23
```

要点：

- **断点地址 `0x14000119c` 是行号表把 `27:18` 映射出来的，不是函数入口**；
- `frame variable` 的 `a / b / result` 依赖 **DIE 的名字 + 类型 + location list**；
- `expr` 是 LLDB 的 **JIT 表达式**：把 `a * 10 + b` 编成机器码在当前 frame 执行，
  读 `a/b` 用的仍是同一份 location list；`expr a = 100` 会**真的改内存**（`memory read` 验证）；
- `result = 69` 是未初始化栈槽，说明 `-O0` 下 `DW_OP_fbreg` 指向的栈槽确实存在、且没有清零魔法；
- `p w->cur.x` 需要 **`Walker` 的成员布局**（`DW_TAG_member` + `DW_AT_data_member_location`），
  `image lookup -t` 的 `byte-size = 24` 来自 `DW_AT_byte_size`。

LLDB 从断点命中倒推的读取顺序（对应官方 Symbolication 文档的 `SymbolContext`）：

```text
PC
 |-- ModuleList: load address - slide -> file address
 |-- GetLineEntryForAddress(file_addr)      <- .debug_line
 |     -> LineEntry(file, line, column, discriminator)
 |-- GetFunction(file_addr)                 <- .debug_info: DW_TAG_subprogram
 |     -> Function{name, range, frame_base}
 |-- GetBlockContainingLocation(file_addr)  <- DW_TAG_lexical_block / inlined_subroutine
 |-- GetVariables(file_addr)                <- DW_TAG_variable/formal_parameter + .debug_loclists
 |     -> Variable{name, type, location}
 `-- ValueObject：按 location 读寄存器/内存 -> SBValue -> frame variable / expr
```

#### 7.3 AutoFDO：为什么离不开行号和 discriminator

AutoFDO 的输入是**采样**（Linux `perf` 等），不是插桩计数器。采样只能告诉你"PC 落在哪条指令"，
要变成"哪个源码位置的权重"，必须靠行号表；同一行有多个分支时，还要靠 **discriminator** 区分。

Clang 用户手册里给出的文本格式：

```text
function1:total_samples:total_head_samples
 offset1[.discriminator]: number_of_samples [fn1:num fn2:num ... ]
 offset2[.discriminator]: number_of_samples [fn3:num fn4:num ... ]
```

本机实测：`prof_target.c` 里 `if (cond) acc += foo(i); else acc += bar(i);` 两个分支在**同一行**。

```bat
clang -gdwarf -O1 -Wl,/debug:dwarf -o out\prof_plain.exe prof_target.c
clang -gdwarf -O1 -fdebug-info-for-profiling -Wl,/debug:dwarf -o out\prof_disc.exe prof_target.c
```

IR 层：`-fdebug-info-for-profiling` 产生 5 个带 discriminator 的 `DILexicalBlockFile`，普通 `-g` 为 0：

```llvm
!41 = !DILexicalBlockFile(scope: !42, file: !2, discriminator: 2)
!44 = !DILexicalBlockFile(scope: !37, file: !2, discriminator: 2)
```

行号表（`llvm-dwarfdump --debug-line out\prof_disc.exe`）：

```text
Address            Line   Column File   ISA Discriminator OpIndex Flags
0x0000000140001000     15     23      2   0             2       0  is_stmt prologue_end
0x0000000140001002     15      5      2   0             2       0  is_stmt
0x0000000140001004      0      5      2   0             0       0
```

同一个 `line 15` 上出现 **discriminator 2**，`foo`/`bar` 两个调用点因此可以被采样区分——
这正是 AutoFDO 把"同一行 80% 走 then 分支"翻译成 edge weight 的依据。

`count_discriminators.py` 的统计：

```text
out\line_plain.txt: 22 line rows, 0 with discriminator != 0
out\line_disc.txt:  22 line rows, 5 with discriminator != 0
```

AutoFDO 对调试信息的三个依赖：

1. **行号表**：采样 PC → 源码行；内联函数要靠 `DW_TAG_inlined_subroutine` 还原调用栈
   （profile 文本里用缩进表达 inline stack）。
2. **discriminator**：同一行多路径的消歧；没有它，profile 只能把整行样本平均分给两条边。
3. **函数边界**：`DW_TAG_subprogram` 的 `low_pc/high_pc` 用来把 PC 归到函数。

> 注意：AutoFDO 的**输入构建**需要调试信息，但**最终产物**可以不保留调试信息。
> 调试信息在这里是**编译期的一次性输入**，不是运行时成本。

#### 7.4 消费链全景

```text
  #dbg_value / #dbg_assign / DILocalVariable / DILocation
                    |  中端 pass 维护（debugify 检查）
                    v
        DBG_VALUE / DBG_INSTR_REF / DBG_PHI
                    |  LiveDebugValues（位置列表）
                    v
            DwarfDebug / CodeViewDebug
                    |
     +--------------+----------------+
     |              |                |
     v              v                v
 .debug_line   .debug_info    .debug_loclists
     |              |                |
     +--------------+----------------+
                    |
                    v
       LLDB / ASan+symbolizer / AutoFDO / 崩溃栈
```

| 消费者 | 用到的调试信息 | 缺失后果 |
|---|---|---|
| LLDB / GDB | 行号表、`DW_TAG_subprogram`、变量 DIE + 位置列表、类型 DIE、inline DIE | 只能按符号断点；变量全是 `<optimized out>` |
| ASan / llvm-symbolizer | 行号表 + subprogram + inline 信息 | 只给 `module+offset` 或 `??:0:0`（`-g0` 实测） |
| AutoFDO / llvm-profgen | 行号表、discriminator、函数边界、inline 栈 | 采样无法归因到源码行/边 |
| 崩溃栈 / 符号服务器 | 行号表 + 函数范围 | 只有地址，人工反汇编 |
| LLDB `expr` | 变量 DIE + 类型 + 位置列表（读），必要时写回 | 表达式编译不出正确的变量访问 |
| debugify / 测试 | 合成 DIE + `#dbg_value` | 无法验证 pass 是否丢调试信息 |

**一次断点命中的完整链路**（值得背下来）：

1. `b file:line` → 读 `.debug_line` → 得到 PC（可能有多个，因为内联/多实例）；
2. 写入断点（x86 上是 `int3`/`0xCC`，由 LLDB 的 BreakpointSite 管理）；
3. 程序执行到该 PC → SIGTRAP → LLDB 收到 stop；
4. `frame #0`：用 PC 反查 `.debug_line`（行/列）+ `.debug_info`（函数名/参数）；
5. `frame variable`：用 PC 查该函数的变量 DIE + 位置列表 → 读寄存器/栈；
6. `expr`：用 DIE 的类型信息把表达式编译成机器码，在当前 frame 执行。

#### 7.5 小结

1. **同一个 PC，不同消费者读不同段**：断点读行号表，帧名读 subprogram，变量读 DIE + 位置列表，
   内联栈读 inline DIE。缺一段就退化一种能力。
2. **`-g0` 的地址不是"没名字"，而是"只剩 module+offset"**；符号表能给函数名，给不了行号。
3. **discriminator 是采样归因的关键**：没有它，同一行的多条边无法区分，
   `-fdebug-info-for-profiling` 就是为它开的开关。

### 第 8 章 综合结论

#### 8.1 十条结论

**关于表示**

1. **调试信息编码的是"结构 + 坐标"，不是"内容"**。改常量值，metadata 一个字节都不变
   （除文件 MD5）；改行号，所有 `line` 平移；只有改结构才新增节点（第 3 章）。
2. **变量身份与变量位置是两条记录**。`DILocalVariable` 只回答"是谁"，`dbg.declare`/`dbg.value`
   才回答"在哪"。所以"名字还在、位置没了"是完全合法的状态（第 3、4 章）。

**关于优化**

3. **`<optimized out>` 有三种完全不同的成因**：常量折叠（值已知）、变量消除（无位置）、
   位置区间收缩（值在但 PC 查不到）。三者的排查手段与可修复性都不同（第 4 章）。
4. **`-O0` 也不是"变量必然可见"**。位置列表只覆盖有 `DBG_VALUE` 锚点的区间，
   本例 `0x1`–`0x8` 就是空洞（第 5 章）。
5. **位置列表的质量 = 锚点密度 × 传播/合并精度**。它由 `LiveDebugValues` 在 CFG 上推导，
   不是编译器一次写死的（第 5 章）。

**关于指标**

6. **`check-debugify: PASS` 与 `vars with location = 100%` 都是弱指标**。
   前者容忍 `poison`，后者只看 DIE 不看 PC；真正的可用性要看 `llvm-locstats` 的 PC 覆盖率
   （`-O2` 下 62%，33% 的变量在 0% 桶，第 4、6 章）。
7. **metadata 的 `!N` 是输出顺序编号，不是稳定 ID**。任何按编号匹配的脚本都会在源码小改后失效（第 3 章）。

**关于成本**

8. **`-g1`/`-gline-tables-only` 省掉的是变量，不是"一部分变量信息"**：0 个变量 DIE，
   只剩行号与函数名；`-gsplit-dwarf` 不减少总载荷，只把成本从发布物挪到调试时；
   `-gdwarf-5` 是唯一"体积↓、体验不变"的开关（-42% 调试段，第 6 章）。

**关于消费**

9. **同一个 PC，不同消费者读不同段**：断点读行号表，帧名读 subprogram，变量读 DIE + 位置列表，
   内联栈读 inline DIE，采样归因读 discriminator。缺一段就退化一种能力（第 7 章）。

**关于方法**

10. **这套东西可以按"证据链"排查**：调试器现象 → DIE → location 区间 → IR 的 `#dbg_value`
    → `-print-after-all` 定位 pass。每一步都有对应的工具与文件格式，不靠猜（第 4.7 节）。

#### 8.2 工程决策清单

| 场景 | 建议 | 理由 |
|---|---|---|
| 日常开发、要断点看变量 | `-O0 -g` | 覆盖率 100%，没有优化带来的位置问题 |
| CI 上的 Debug 构建 | `-O0 -g -gdwarf-5` | DWARF 5 省 42% 体积与解析时间 |
| 发布版 + 崩溃栈符号化 | `-g1` 或 `-gline-tables-only`，符号另存 | 只需行号/函数名，体积最小 |
| 发布版 + 线上可 attach 调试 | `-g -gsplit-dwarf`，保留 `.dwo`/`.dwp` | exe 内调试段 -78%，变量仍可见 |
| 性能分析（AutoFDO/PGO） | `-O2 -fdebug-info-for-profiling` | 需要 discriminator；产物可去调试信息 |
| 体积敏感（嵌入式/大仓） | `-gline-tables-only` + 独立符号服务器 | 变量按需从符号服务器取 |
| 排查"变量看不到" | 按 4.7 的六步证据链 | 先分清三种机理，再决定是否上游修 |

#### 8.3 常见误解与纠正

| 误解 | 事实 | 出处 |
|---|---|---|
| "加了 `-g` 程序会变慢" | 调试段运行时根本不加载；成本在体积、构建时间和调试器解析 | 第 6 章 |
| "`-O2` 下变量看不到是调试器的 bug" | 编译期就没有覆盖该 PC 的位置信息，调试器无从可读 | 第 4 章 |
| "DIE 有 `DW_AT_location` 就是 100% 可用" | `-O2` 下 1382/1382 都有 location，但 PC 覆盖只有 62% | 第 6.4 节 |
| "`check-debugify` PASS 说明调试信息完好" | `poison` 是合法 SSA 值，PASS 不代表变量可用 | 第 4.5 节 |
| "`!38` 是变量 ID，可以写进脚本" | 它是输出顺序编号，插一个变量就整体后移 | 第 3.5 节 |
| "`-gsplit-dwarf` 能显著减小总调试体积" | 总载荷只少约 29%；省的是发布物里的字节 | 第 6.6 节 |
| "`-gline-tables-only` 还能看变量" | 0 个变量 DIE，`frame variable` 为空 | 第 6.2 节 |
| "调试信息是编译器的事，与优化 pass 无关" | 每个 pass 都必须维护 `#dbg_value`，忘了就 `poison` | 第 4、5 章 |

#### 8.4 没做完的部分

- **LTO / ThinLTO 与 BOLT**：本实验全部是单 TU、非 LTO。LTO 会改变 `DIFile` 路径、
  `.dwo` 的组织方式，也影响 Assignment Tracking 的默认开关。
- **CodeView / PDB 对照**：Windows 上 clang 默认生成 CodeView，本实验用
  `-gdwarf -Wl,/debug:dwarf` 强制 DWARF，没有做两套格式的逐段对比。
- **DWARF64 与 `.debug_names`**：超过 4 GB 的调试信息、以及按名查找的加速索引（`.debug_names`）
  都没有覆盖。
- **跨平台**：macOS 的 dSYM、Linux 的 `.gnu_debuglink`/debuginfod 未实测。
- **大规模真实项目**：`bigdemo` 是生成代码，函数形态高度相似，覆盖率分布（四个 16% 桶）
  可能不具代表性。

### 附录 A　原始材料索引

#### A.1 文档

| 原始文件 | 内容 | 本文对应 |
|---|---|---|
| `README.md` | E1 概述、编译命令、关键发现 | 第 2 章 |
| `analysis.md` | E1 的 DIE 树、变量与段详解 | 2.2–2.5 |
| `die_tree.md` | E1 的 DIE 树 ASCII 可视化 | 2.2 |
| `REPORT.md` | E2：四类节点、`dbg.declare`、三组改动 | 第 3 章 |
| `optdemo/REPORT.md` | E3：`-O0/-O2`、LLDB、debugify | 第 4 章 |
| `optdemo/ldv/README.md` | E4：MIR、`DBG_VALUE`、位置列表 | 5.2–5.5 |
| `optdemo/ASSIGNMENT_TRACKING.md` | `dbg.value` 缺点、AT/Debug Records | 5.6–5.7 |
| `sizedemo/REPORT.md` | E5：体积、覆盖率、DWARF 5、split | 第 6 章 |
| `sizedemo/out/tables.md` | E5 的四张原始数据表 | 6.2–6.3 |
| `crashlab/REPORT.md` | E6：ASan、LLDB、AutoFDO | 第 7 章 |

#### A.2 口径与修订说明

整理时做了三处统一/修订，特此记录：

1. **体积单位统一为 KB（1 KB = 1024 B）**。`sizedemo` 原始表用字节，本文换算后保留一位小数；
   需要精确字节时以 `sizedemo/out/metrics.json` 为准。
2. **E1 的段级数据未采用**。复核时 `llvm-dwarfdump --debug-info hello.o` 未列出任何 DIE
   （该目标文件可能已被重编为不含 DWARF 的版本）。因此第 2 章的 DIE 树与行号表取自
   `hello.ll` 的 metadata 与 `die_tree.md`、`analysis.md` 的原始记录，不引用 `hello.o` 的段内容。
3. **E2 的 `-O1` 与 E3 的 `-O2` 不是同一条流水线**（clang 21 与 clang 23，WSL 与 Windows），
   本文只比较结构差异，不比较具体的 pass 顺序或节点编号。

#### A.3 关键证据文件

| 实验 | 文件 | 用途 |
|---|---|---|
| E2 | `metadata_diff.txt` | 加变量前后的完整 diff |
| E2 | `metadata_line_shift.txt` | 插注释行前后的完整 diff |
| E2 | `metadata_const_diff.txt` | 只改常量前后的 diff |
| E3 | `optdemo/out/lldb_O0.txt` / `lldb_O2.txt` | `frame variable` 原始输出 |
| E3 | `optdemo/out/dwarf_O0_info.txt` / `dwarf_O2_info.txt` | `llvm-dwarfdump` 全量输出 |
| E3 | `optdemo/out/dbg_ic_O0.ll` | 含 2 处 `ptr poison` 的 IR |
| E4 | `optdemo/out/ldv_regalloc.mir` | spill + `DBG_VALUE` |
| E4 | `optdemo/out/ldv_demo.dwarf.txt` | 最终位置列表 |
| E5 | `sizedemo/out/metrics.json` | 全部体积/覆盖率原始数据 |
| E6 | `crashlab/out/asan_report_raw.txt` | ASan 报告 |
| E6 | `crashlab/out/pc_symbols_nodebug.txt` | `-g0` 对照（全 `??`） |

### 附录 B　复现命令总表

```bash
# E1：最小示例
clang -g -O0 -c -o hello.o hello.c
clang -g -O0 -S -emit-llvm -o hello.ll hello.c

# E2：metadata 与 dbg.declare（-O0 是默认优化级别）
clang -g -S -emit-llvm demo.c -o demo_O0.ll
clang -g -O1 -S -emit-llvm demo.c -o demo_O1.ll
clang -g -O0 -c demo.c -o demo.o
llvm-dwarfdump --debug-info demo.o
llvm-dwarfdump --debug-line demo.o
diff -u demo_O0.ll demo_after.ll

# E3：-O0/-O2 对比（PE/COFF 需要 /debug:dwarf）
clang -gdwarf -O0 -Wl,/debug:dwarf -o loop_O0.exe loop_debug.c
clang -gdwarf -O2 -Wl,/debug:dwarf -o loop_O2.exe loop_debug.c
lldb --batch -o "b loop_debug.c:40" -o "process launch -i input.txt" ^
     -o "frame variable" -o "continue" loop_O0.exe

# E3：debugify
opt -strip-debug -S loop_O0_full.ll -o nodbg/loop_O0.ll
opt -passes="debugify,instcombine,check-debugify" -S nodbg/loop_O0.ll -o out/dbg_ic_O0.ll

# E4：MIR 与位置列表
llc -O0 -print-after=finalize-isel out/ldv_demo.ll -o NUL 2> out/ldv_isel.log
llc -O0 -stop-after=virtregrewriter out/ldv_demo.ll -o out/ldv_regalloc.mir
llc -O0 -print-before=livedebugvalues out/ldv_demo.ll -o NUL 2> out/ldv_before.log
llc -O0 -print-after=livedebugvalues  out/ldv_demo.ll -o NUL 2> out/ldv_after.log

# E4：Assignment Tracking
clang -gdwarf -O1 -S -emit-llvm ^
  -Xclang -fexperimental-assignment-tracking=forced -o out/at_o1.ll loop_debug.c

# E5：五种变体（每条再各来一份 -O0 / -O2）
clang -gdwarf -g                 -O2 -Wl,/debug:dwarf -o out/bigdemo_-O2_g.exe   bigdemo.c
clang -gdwarf -g1                -O2 -Wl,/debug:dwarf -o out/bigdemo_-O2_g1.exe  bigdemo.c
clang -gdwarf -gline-tables-only -O2 -Wl,/debug:dwarf -o out/bigdemo_-O2_lines.exe bigdemo.c
clang -gdwarf -gsplit-dwarf      -O2 -Wl,/debug:dwarf -o out/bigdemo_-O2_split.exe bigdemo.c
llvm-size -A out/bigdemo_-O2_g.exe
llvm-dwarfdump --statistics out/bigdemo_-O2_g.exe
llvm-locstats out/bigdemo_-O2_g.exe

# E6：ASan + 符号化
clang -fsanitize=address -gdwarf -O1 -Wl,/debug:dwarf -Wl,/DYNAMICBASE:NO ^
      -o out/asan_crash.exe asan_crash.c
llvm-symbolizer --obj=out/asan_crash.exe --functions=short --inlines --demangle 0x140002a15

# E6：discriminator
clang -gdwarf -O1 -fdebug-info-for-profiling -Wl,/debug:dwarf -o out/prof_disc.exe prof_target.c
llvm-dwarfdump --debug-line out/prof_disc.exe
```

> 各目录的一键脚本：`optdemo/run_all.cmd`、`sizedemo/run.cmd`、`crashlab/run.cmd`、
> `optdemo/ldv/run_ldv.cmd`。

### 附录 C　术语表

| 术语 | 含义 |
|---|---|
| **DIE** | Debugging Information Entry，`.debug_info` 里的一个节点（一个 tag + 一组属性） |
| **CU** | Compile Unit，通常对应一个源文件；`DICompileUnit` ↔ `DW_TAG_compile_unit` |
| **DIE 树** | DIE 按父子嵌套形成的树，嵌套关系即作用域关系 |
| **行号表** | `.debug_line` 里的"地址 → 文件:行:列 + `is_stmt`"映射矩阵 |
| **`is_stmt`** | 该记录是否为语句起点；断点只会落在 `is_stmt` 的行上 |
| **`DW_OP_fbreg`** | 位置表达式："相对帧基址偏移 N 字节" |
| **位置列表（location list）** | 变量在不同 PC 区间的位置集合，DWARF 4 在 `.debug_loc`，DWARF 5 在 `.debug_loclists` |
| **discriminator** | 同一行上区分多个执行路径的整数，采样归因（AutoFDO）依赖它 |
| **`#dbg_value` / `#dbg_declare`** | LLVM 19+ 的调试记录写法（旧写法是 `llvm.dbg.value`/`llvm.dbg.declare` intrinsic） |
| **`#dbg_assign` / `DIAssignID`** | Assignment Tracking 的赋值标记与 store 关联标识 |
| **LiveDebugValues** | 后端 pass：把 `DBG_VALUE` 沿 CFG 传播/合并，生成位置列表 |
| **InstrRef** | 指令引用机制：变量位置表达为"指令号 + 操作数"，而不是虚拟寄存器 |
| **debugify / check-debugify** | 给每条指令伪造调试记录，再检查 pass 之后是否丢失 |
| **split DWARF / `.dwo`** | 把 DIE 与位置列表拆到独立文件，exe 只留 skeleton unit |
| **skeleton unit** | split DWARF 中留在 exe 的轻量 CU，提供 `DWO_id` 与地址基址 |
| **`DWO_id`** | skeleton 与 `.dwo` 的配对标识，必须一致 |
| **`.dwp`** | 多个 `.dwo` 的打包文件，用 `llvm-dwp` 生成 |
| **PC 覆盖率** | `llvm-locstats` 统计的"变量在多少比例的代码地址上可读" |

### 附录 D　参考资料

**DWARF 标准**

- DWARF 5 标准：<https://dwarfstd.org/dwarf5.php>
- DWARF Debugging Information Format：<https://dwarfstd.org/>

**LLVM 文档**

- Source Level Debugging with LLVM（`#dbg_value`/`#dbg_declare`/`#dbg_assign` 语义）：
  <https://llvm.org/docs/SourceLevelDebugging.html>
- How to Update Debug Info（pass 作者指南）：
  <https://llvm.org/docs/HowToUpdateDebugInfo.html>
- Instruction referencing for debug info：
  <https://llvm.org/docs/InstrRefDebugInfo.html>
- Assignment Tracking：<https://llvm.org/docs/AssignmentTracking.html>
- Debug info migration: From intrinsics to records：
  <https://llvm.org/docs/RemoveDIsDebugInfo.html>
- Key Instructions：<https://llvm.org/docs/KeyInstructionsDebugInfo.html>
- MIR 文本格式：<https://llvm.org/docs/MIRLangRef.html>

**LLDB 文档**

- Symbolication：<https://lldb.llvm.org/use/symbolication.html>
- GDB to LLDB command map：<https://lldb.llvm.org/use/map.html>
- On-demand symbols：<https://lldb.llvm.org/use/ondemand.html>
- LLDB 架构：<https://lldb.llvm.org/resources/architecture.html>

**采样与归因**

- Clang Users Manual, Sample Profile 章节：
  <https://clang.llvm.org/docs/UsersManual.html>
- AutoFDO：<https://github.com/google/autofdo>

