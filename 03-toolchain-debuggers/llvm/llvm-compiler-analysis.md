## LLVM 编译流程概述

LLVM 编译器的整体架构采用经典的三阶段设计，将前端、优化器和后端解耦，使得不同的语言前端可以共享同一套优化和代码生成基础设施。

### 整体编译流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   源代码    │────▶│   前端      │────▶│   优化器    │────▶│   后端      │
│  (C/C++等)  │     │  (Clang)    │     │    (LLVM)   │     │  (LLVM)     │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                           │                    │                    │
                           ▼                    ▼                    ▼
                     ┌─────────┐          ┌─────────┐          ┌─────────┐
                     │  AST    │          │ LLVM IR │          │机器代码 │
                     └─────────┘          └─────────┘          └─────────┘
```

### 阶段一：前端（Frontend）

**代表**: Clang (C/C++/Objective-C)

**职责**:
1. **词法分析** (Lexical Analysis): 将源代码字符流转换为标记 (Token)
2. **语法分析** (Syntax Analysis): 根据语法规则构建抽象语法树 (AST)
3. **语义分析** (Semantic Analysis): 类型检查、名称解析、常量折叠等
4. **代码生成**: 将 AST 转换为 LLVM IR

**关键文件**:
- `clang/lib/Lex/` - 词法分析器
- `clang/lib/Parse/` - 语法分析器
- `clang/lib/Sema/` - 语义分析器
- `clang/lib/CodeGen/` - LLVM IR 代码生成

### 阶段二：优化器（Middle-end）

**核心**: LLVM Pass 系统

**职责**:
1. **平台无关优化**: 执行各种优化转换
2. **中间表示操作**: 在 LLVM IR 层面进行优化
3. **分析构建**: 构建控制流图、依赖关系等分析结果

**输入**: LLVM IR (文本形式 `.ll` 或二进制形式 `.bc`)
**输出**: 优化后的 LLVM IR

### 阶段三：后端（Backend）

**职责**:
1. **指令选择** (Instruction Selection): 将 LLVM IR 转换为目标机器指令
2. **寄存器分配** (Register Allocation): 将虚拟寄存器映射到物理寄存器
3. **指令调度** (Instruction Scheduling): 重排指令以提高流水线效率
4. **代码发射** (Code Emission): 生成机器码或汇编代码
5. **调试信息生成**: 生成 DWARF 或其他格式的调试信息

**关键组件**:
- `SelectionDAG` - 指令选择有向无环图
- `RegisterAllocators` - 寄存器分配器
- `MC Layer` - 机器码层
- `AsmPrinter` - 汇编打印器，负责生成汇编和调试信息

### LLVM IR 表示

LLVM IR 有三种等价形式：

| 形式 | 扩展名 | 说明 |
|------|--------|------|
| 文本形式 | `.ll` | 可读的文本格式，用于调试 |
| 二进制形式 | `.bc` | Bitcode，紧凑的二进制格式 |
| 内存形式 | - | LLVM 内部数据结构 |

**示例**:
```llvm
; 文本形式的 LLVM IR
define i32 @add(i32 %a, i32 %b) {
entry:
  %result = add i32 %a, %b
  ret i32 %result
}
```

### 编译流程图

```
源代码 (.c/.cpp)
       │
       ▼
┌──────────────────┐
│    Clang 前端    │
│  ┌────────────┐  │
│  │ 词法分析   │  │
│  └─────┬──────┘  │
│        ▼         │
│  ┌────────────┐  │
│  │ 语法分析   │  │
│  └─────┬──────┘  │
│        ▼         │
│  ┌────────────┐  │
│  │ 语义分析   │  │
│  └─────┬──────┘  │
│        ▼         │
│  ┌────────────┐  │
│  │ AST → IR   │  │
│  └────────────┘  │
└────────┬─────────┘
         │ LLVM IR
         ▼
┌──────────────────┐
│   LLVM 优化器    │
│  ┌────────────┐  │
│  │ 分析 Pass  │  │
│  │(Dominators,│  │
│  │ AliasAnal) │  │
│  └─────┬──────┘  │
│        ▼         │
│  ┌────────────┐  │
│  │ 转换 Pass  │  │
│  │(InstCombine,│ │
│  │ GVN, SCCP) │  │
│  └────────────┘  │
└────────┬─────────┘
         │ 优化后 IR
         ▼
┌──────────────────┐
│   LLVM 后端      │
│  ┌────────────┐  │
│  │ 指令选择   │  │
│  │(SelectionDAG)│ │
│  └─────┬──────┘  │
│        ▼         │
│  ┌────────────┐  │
│  │ 寄存器分配 │  │
│  └─────┬──────┘  │
│        ▼         │
│  ┌────────────┐  │
│  │ 指令调度   │  │
│  └─────┬──────┘  │
│        ▼         │
│  ┌────────────┐  │
│  │ 代码发射   │  │
│  │ + 调试信息 │  │
│  └────────────┘  │
└────────┬─────────┘
         │
         ▼
    机器码 (.o/.exe) + 调试信息 (.dwarf/.pdb)
```

### JIT 编译

LLVM 还支持即时编译 (Just-In-Time Compilation)，通过 ORC (On-Request Compilation) 框架实现：

```
┌─────────────────────────────────────┐
│         ORC JIT 框架                │
├─────────────────────────────────────┤
│  ┌──────────┐  ┌──────────────────┐ │
│  │ IRTransforms│  │ObjectTransforms│ │
│  └──────────┘  └──────────────────┘ │
│  ┌──────────┐  ┌──────────────────┐ │
│  │  Compile │  │   Materialize    │ │
│  │  (IR→Obj)│  │   (Obj→Memory)   │ │
│  └──────────┘  └──────────────────┘ │
└─────────────────────────────────────┘
```

## LLVM IR 语言参考

LLVM IR 是 LLVM 编译器的核心表示形式，是一种类型化、静态单赋值（SSA）的中间表示。本节基于 LLVM 语言参考手册，介绍 LLVM IR 的关键概念。

### LLVM IR 的设计目标

LLVM IR 的设计目标包括：

1. **轻量级和低层次**：足够接近硬件，便于代码生成和优化
2. **类型安全**：提供类型信息，支持高级优化
3. **表达能力**：能够干净地表示所有高级语言
4. **可扩展性**：易于添加新的操作和优化

### 标识符

LLVM 标识符分为两种基本类型：

| 类型 | 前缀 | 示例 | 说明 |
|------|------|------|------|
| **全局标识符** | `@` | `@main`, `@global_var` | 函数、全局变量 |
| **局部标识符** | `%` | `%result`, `%x` | 寄存器名称、类型 |

标识符格式：
- **命名标识符**: `%foo`, `@DivisionByZero`
- **未命名标识符**: `%12`, `@2`（自动编号的临时变量）

### 类型系统

LLVM IR 支持丰富的类型系统：

```llvm
; 基本类型
void                           ; 空类型
i1                             ; 1位整数（布尔）
i8, i16, i32, i64, i128        ; 整数类型
float, double, half, bfloat    ; 浮点类型
x86_fp80, fp128, ppc_fp128     ; 特殊浮点类型

; 复合类型
[10 x i32]                     ; 数组：10个i32
{i32, i64, float}              ; 结构体
{i32, [4 x i8]}                ; 嵌套结构体
ptr                            ; 指针类型（opaque pointer）
<4 x i32>                      ; 向量：4个i32

; 函数类型
i32 (i32, i32)                 ; 接受2个i32，返回i32
ptr (ptr)                      ; 接受指针，返回指针
```

### 常量

```llvm
; 整数常量
42                             ; 十进制
0x2A                           ; 十六进制（需要类型上下文）

; 浮点常量
3.14159
1.0E+0                         ; 科学计数法

; 全局字符串
@.str = private constant [12 x i8] c"hello world\00"

; 数组常量
@arr = global [3 x i32] [i32 1, i32 2, i32 3]

; 结构体常量
@point = global {i32, i32} {i32 10, i32 20}

; undef 和 poison
undef                          ; 未定义值
poison                         ; 毒值（使用会导致未定义行为）

; null 指针
ptr null                       ; 空指针
```

### 指令示例

**算术指令**:
```llvm
; 整数算术
%sum = add i32 %a, %b          ; 加法
%diff = sub i32 %a, %b         ; 减法
%prod = mul i32 %a, %b         ; 乘法
%quot = sdiv i32 %a, %b        ; 有符号除法
%rem = srem i32 %a, %b         ; 有符号取余

; 位运算
%and = and i32 %a, %b          ; 按位与
%or = or i32 %a, %b            ; 按位或
%xor = xor i32 %a, %b          ; 按位异或
%shl = shl i32 %a, %b          ; 左移
%shr = ashr i32 %a, %b         ; 算术右移
```

**内存指令**:
```llvm
; 分配
%ptr = alloca i32              ; 在栈上分配 i32
%arr = alloca [10 x i32]       ; 在栈上分配数组

; 加载和存储
%val = load i32, ptr %ptr      ; 从指针加载
store i32 %val, ptr %ptr       ; 存储到指针

; 内存操作
call void @llvm.memcpy.p0.p0.i64(ptr %dst, ptr %src, i64 %n, i1 false)
call void @llvm.memset.p0.i64(ptr %dst, i8 %val, i64 %n, i1 false)
```

**控制流指令**:
```llvm
; 条件分支
br i1 %cond, label %then, label %else

; 无条件分支
br label %next

; 多路分支
switch i32 %val, label %default [
  i32 0, label %case0
  i32 1, label %case1
  i32 2, label %case2
]

; PHI 节点（SSA 汇合点）
%result = phi i32 [%a, %bb1], [%b, %bb2]
```

**函数调用**:
```llvm
; 普通调用
%result = call i32 @foo(i32 %arg1, i32 %arg2)

; 尾调用（优化调用帧）
%result = tail call i32 @foo(i32 %arg)

; 内联调用
%result = musttail call i32 @foo(i32 %arg)

; 通过指针调用
%result = call i32 %funcptr(i32 %arg)
```

### 函数定义

```llvm
; 函数定义
define i32 @add(i32 %a, i32 %b) {
entry:
  %result = add i32 %a, %b
  ret i32 %result
}

; 带属性的函数
define i32 @fast_add(i32 %a, i32 %b) #0 {
  %result = add i32 %a, %b
  ret i32 %result
}

; 声明外部函数
declare i32 @printf(ptr nocapture readonly, ...)

; 属性组
attributes #0 = { nounwind readnone "target-cpu"="haswell" }
```

### 模块结构

```llvm
; 完整的 LLVM 模块示例

; 目标信息
target datalayout = "e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-f80:128-n8:16:32:64-S128"
target triple = "x86_64-pc-linux-gnu"

; 全局变量
@global_counter = global i32 0, align 4
@.str = private unnamed_addr constant [13 x i8] c"hello world\0A\00"

; 函数声明
declare i32 @puts(ptr)

; 函数定义
define i32 @main() {
entry:
  %call = call i32 @puts(ptr @.str)
  ret i32 0
}

; 元数据
!llvm.module.flags = !{!0}
!0 = !{i32 1, !"wchar_size", i32 4}
```

### Well-Formedness（良好形成性）

LLVM IR 有一些"良好形成"的要求：

1. **支配性**: 值的定义必须支配所有使用
2. **类型一致性**: 操作数和结果类型必须匹配
3. **SSA 形式**: 每个虚拟寄存器只定义一次
4. **控制流完整性**: 基本块必须有正确的终止符

```llvm
; 错误示例：定义不支配使用
%result = add i32 1, %x        ; 错误：%x 在此处未定义
%x = add i32 %a, %b

; 正确示例
%x = add i32 %a, %b
%result = add i32 1, %x        ; 正确：%x 已定义
```

## LLVM 优化算法概述

LLVM 的优化系统基于 **Pass** 的概念，每个 Pass 执行特定的优化任务。优化 Pass 分布在以下几个主要目录：

| 目录 | 功能 | 典型 Pass |
|------|------|-----------|
| `llvm/lib/Transforms/Scalar` | 标量优化 | GVN, SCCP, DSE, LICM, SROA, EarlyCSE |
| `llvm/lib/Transforms/Vectorize` | 向量化优化 | LoopVectorize, SLPVectorizer, LoadStoreVectorizer |
| `llvm/lib/Transforms/IPO` | 过程间优化 | Inliner, GlobalOpt, GlobalDCE, FunctionAttrs |
| `llvm/lib/Transforms/InstCombine` | 指令合并 | InstCombine |
| `llvm/lib/Transforms/Utils` | 优化工具 | 各种辅助转换 |

### 优化级别

LLVM 支持多个优化级别（-O0 到 -O3, -Os, -Oz），每个级别启用不同的 Pass 组合：

```
-O0: 不优化（调试模式）
-O1: 基础优化，减少编译时间
-O2: 标准优化级别，平衡编译时间和性能
-O3: 激进优化，最大化性能
-Os: 优化代码大小
-Oz: 最小化代码大小
```

## Pass 管理器架构

### 新 Pass 管理器 (New Pass Manager)

LLVM 使用新 Pass 管理器（NPM）来组织和执行优化 Pass。核心类位于：

**关键文件**:
- `llvm/include/llvm/Passes/PassBuilder.h` - PassBuilder 头文件
- `llvm/lib/Passes/PassBuilder.cpp` - PassBuilder 实现
- `llvm/lib/Passes/PassBuilderPipelines.cpp` - 优化流水线定义
- `llvm/include/llvm/Passes/OptimizationLevel.h` - 优化级别定义

**文件**: `llvm/include/llvm/Passes/PassBuilder.h`

```cpp
class PassBuilder {
  LLVMContext &Context;
  const PassesOptions &Opts;
  TargetMachine *TM;
  PipelineTuningOptions PTO;
  std::optional<PGOOptions> PGOOpt;
  PassInstrumentationCallbacks *PIC;
  // ...
};
```

### PipelineTuningOptions 结构

控制各种优化的开关：

```cpp
class PipelineTuningOptions {
public:
  bool LoopInterleaving = true;      // 循环交织
  bool LoopVectorization = true;     // 循环向量化
  bool SLPVectorization = false;     // SLP 向量化
  bool LoopUnrolling = true;         // 循环展开
  bool LoopInterchange = true;       // 循环交换
  bool LoopFusion = false;           // 循环融合
  bool MergeFunctions;               // 函数合并
  int InlinerThreshold = -1;         // 内联阈值
  // ...
};
```

### Pass 执行流程

```
Module
  ├─ ModulePass
  │    └─ 处理整个模块
  ├─ CGSCCPass (Call Graph SCC Pass)
  │    └─ 处理调用图的强连通分量
  │         └─ FunctionPass
  │              └─ 处理单个函数
  │                   ├─ LoopPass
  │                   │    └─ 处理单个循环
  │                   └─ 各种分析 Pass
  └─ 各种模块级 Pass
```

## 核心优化 Pass 详解

### 1. InstCombine（指令合并）

**位置**: `llvm/lib/Transforms/InstCombine/`

**功能**: 将指令合并为更简单或更标准的形式，消除冗余计算。这是 LLVM 中最重要的优化 Pass 之一。

**设计原则**（来自源码注释）:
```cpp
// InstructionCombining.cpp 头部注释
// This pass combines things like:
//    %Y = add i32 %X, 1
//    %Z = add i32 %Y, 1
// into:
//    %Z = add i32 %X, 2
//
// This is a simple worklist driven algorithm.
```

**规范化保证**:
```cpp
// 1. 二元运算符的常量操作数移到 RHS
// 2. 位运算与常量：先移位，再 or，再 and，最后 xor
// 3. 比较指令从 <,>,<=,>= 转换为 ==,!= (如果可能)
// 4. 布尔值上的 cmp 转换为逻辑运算
// 5. add X, X 表示为 (X*2) => (X << 1)
// 6. 乘以 2 的幂转换为移位
```

**核心类**（源码对照）:
```cpp
// llvm/lib/Transforms/InstCombine/InstructionCombining.cpp

class InstCombiner {
  // 工作列表驱动的算法
  InstructionWorklist Worklist;
  
  // 主入口 - 运行指令合并
  bool run();
  
  // 访问者模式 - 各类指令的简化方法
  Instruction *visitAdd(BinaryOperator &I);
  Instruction *visitMul(BinaryOperator &I);
  Instruction *visitCall(CallInst &I);
  Instruction *visitPHI(PHINode &I);
  Instruction *visitSelect(SelectInst &I);
  // ...
  
  // 插入指令时自动添加到工作列表
  void InsertHelper(Instruction *I, ...) {
    Worklist.add(I);
  }
};
```

**统计信息**（源码）:
```cpp
STATISTIC(NumWorklistIterations, "Number of instruction combining iterations");
STATISTIC(NumCombined, "Number of insts combined");
STATISTIC(NumConstProp, "Number of constant folds");
STATISTIC(NumDeadInst, "Number of dead inst eliminated");
STATISTIC(NumSunkInst, "Number of instructions sunk");
STATISTIC(NumExpand, "Number of expansions");
STATISTIC(NumFactor, "Number of factorizations");
STATISTIC(NumReassoc, "Number of reassociations");
```

**实现文件结构**:

| 文件 | 功能 |
|------|------|
| `InstructionCombining.cpp` | 主入口，工作列表算法 |
| `InstCombineAddSub.cpp` | 加减法优化：`(X+C1)+C2 => X+(C1+C2)` |
| `InstCombineAndOrXor.cpp` | 位运算优化：`(X&Y)\|(X&Z) => X&(Y\|Z)` |
| `InstCombineCalls.cpp` | 调用指令优化 |
| `InstCombineCasts.cpp` | 类型转换优化：`trunc(sext(X)) => X` |
| `InstCombineCompares.cpp` | 比较指令优化 |
| `InstCombineLoadStoreAlloca.cpp` | 内存操作优化 |
| `InstCombineMulDivRem.cpp` | 乘除法优化：`X*8 => X<<3` |
| `InstCombinePHI.cpp` | PHI 节点优化 |
| `InstCombineSelect.cpp` | select 优化：`sel(X>0, X, 0) => max(X, 0)` |
| `InstCombineShifts.cpp` | 移位优化：`(X<<C1)>>C2 => X<<(C1-C2)` |

### 2. GVN（全局值编号）

**位置**: `llvm/lib/Transforms/Scalar/GVN.cpp`

**功能**: 消除完全冗余的指令，执行简单的死代码消除和部分冗余消除（PRE）。

**核心数据结构**（源码对照）:
```cpp
// llvm/lib/Transforms/Scalar/GVN.cpp

// 值编号表 - 为表达式分配唯一编号
class GVNValueTable {
  struct Expression {
    uint32_t Opcode;
    bool Commutative = false;
    Type *Ty = nullptr;
    SmallVector<uint32_t, 4> VarArgs;  // 操作数的值编号
    AttributeList Attrs;
    
    bool operator==(const Expression &Other) const {
      if (Opcode != Other.Opcode) return false;
      if (Ty != Other.Ty) return false;
      if (VarArgs != Other.VarArgs) return false;
      // ...
    }
    
    friend hash_code hash_value(const Expression &E) {
      return hash_combine(E.Opcode, E.Ty, 
                         hash_combine_range(E.VarArgs));
    }
  };
  
  DenseMap<Expression, uint32_t> ExpressionToValueNumber;
};

// 领导者表 - 记录每个值编号对应的值
class GVNLeaderMap {
  struct LeaderTableEntry {
    AssertingVH<Value> Val;
    const BasicBlock *BB;
  };
  
  // 值编号 -> 领导者列表
  DenseMap<uint32_t, LeaderListNode> NumToLeaders;
};
```

**统计信息**（源码）:
```cpp
STATISTIC(NumGVNInstr, "Number of instructions deleted");
STATISTIC(NumGVNLoad, "Number of loads deleted");
STATISTIC(NumGVNPRE, "Number of instructions PRE'd");
STATISTIC(NumGVNBlocks, "Number of blocks merged");
STATISTIC(NumGVNSimpl, "Number of instructions simplified");
STATISTIC(NumGVNEqProp, "Number of equalities propagated");
STATISTIC(NumPRELoad, "Number of loads PRE'd");
```

**GVNPass 核心实现**（源码）:
```cpp
class GVNPassImpl {
  // 值编号表
  GVNValueTable VN;
  
  // 领导者映射
  GVNLeaderMap LeaderMap;
  
  // 执行 GVN
  bool runGVN(Function &F) {
    // 1. 为每条指令计算值编号
    // 2. 查找已有的领导者
    // 3. 如果找到相同的值编号，用领导者替换
    // 4. 否则，添加新的领导者
  }
  
  // 检查值是否在块中完全可用
  bool isValueFullyAvailableInBlock(Value *V, BasicBlock *BB);
  
  // PRE: 部分冗余消除
  bool performPRE(Function &F);
};
```

**关键依赖**:
- `MemoryDependenceAnalysis`: 内存依赖分析
- `AliasAnalysis`: 别名分析
- `DominatorTree`: 支配树
- `TargetLibraryInfo`: 目标库信息

### 3. SCCP（稀疏条件常量传播）

**位置**: `llvm/lib/Transforms/Scalar/SCCP.cpp`

**功能**: 假设值为常量，除非证明 otherwise；假设基本块不可达，除非证明 otherwise。

**核心算法**（源码对照）:
```cpp
// llvm/lib/Transforms/Scalar/SCCP.cpp

static bool runSCCP(Function &F, const DataLayout &DL,
                    const TargetLibraryInfo *TLI, 
                    DominatorTree &DT, AssumptionCache &AC) {
  SCCPSolver Solver(DL, ...);
  
  // 添加谓词信息（用于更精确的分析）
  Solver.addPredicateInfo(F, DT, AC);
  
  // 标记函数入口块可达
  Solver.markBlockExecutable(&F.front());
  
  // 跟踪参数值（基于属性）
  for (Argument &AI : F.args())
    Solver.trackValueOfArgument(&AI);
  
  // 求解直到不动点
  bool ResolvedUndefs = true;
  while (ResolvedUndefs) {
    Solver.solve();
    ResolvedUndefs = Solver.resolvedUndefsIn(F);
  }
  
  // 应用结果
  for (BasicBlock &BB : F) {
    if (!Solver.isBlockExecutable(&BB)) {
      // 将不可达块转为 unreachable
      changeToUnreachable(&*BB.getFirstNonPHIIt(), ...);
    }
  }
  
  // 移除不可达块
  for (BasicBlock *DeadBB : BlocksToErase)
    DTU.deleteBB(DeadBB);
}
```

**SCCPSolver 核心逻辑**:
```cpp
class SCCPSolver {
  // 值的状态
  enum LatticeState {
    Undefined,    // 未定义（初始状态）
    Constant,     // 已知常量
    Overdefined   // 非常量（多个可能值）
  };
  
  // 值格
  DenseMap<Value*, LatticeVal> StateMap;
  
  // 可执行块集合
  SmallPtrSet<BasicBlock*, 16> ExecutableBlocks;
  
  // 核心操作
  void markBlockExecutable(BasicBlock *BB);
  void markConstant(Value *V, Constant *C);
  void markOverdefined(Value *V);
  
  // 获取格的值
  LatticeVal getLatticeValue(Value *V);
};
```

**统计**:
```cpp
STATISTIC(NumInstRemoved, "Number of instructions removed");
STATISTIC(NumDeadBlocks, "Number of basic blocks unreachable");
STATISTIC(NumInstReplaced, "Number of instructions replaced");
```

### 4. DSE（死存储消除）

**位置**: `llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp`

**功能**: 基于 MemorySSA 消除不会被读取的存储。

**核心算法**（源码注释）:
```cpp
// DeadStoreElimination.cpp 头部注释
// The code below implements dead store elimination using MemorySSA.
//
// For all MemoryDefs StartDef:
// 1. Get the next dominating clobbering MemoryDef (MaybeDeadAccess)
// 2. Check that there are no reads between MaybeDeadAccess and StartDef
// 3. For each found CurrentDef, check:
//    a. No barrier instructions between CurrentDef and StartDef
//    b. StartDef is executed whenever CurrentDef is executed
//    c. StartDef completely overwrites CurrentDef
// 4. Erase CurrentDef from the function and MemorySSA
```

**覆盖结果枚举**（源码）:
```cpp
enum OverwriteResult {
  OW_Begin,                        // 部分覆盖（开头）
  OW_Complete,                     // 完全覆盖
  OW_End,                          // 部分覆盖（结尾）
  OW_PartialEarlierWithFullLater,  // 部分覆盖
  OW_MaybePartial,                 // 可能部分覆盖
  OW_None,                         // 无覆盖
  OW_Unknown                       // 未知
};
```

**统计**（源码）:
```cpp
STATISTIC(NumRemainingStores, "Number of stores remaining after DSE");
STATISTIC(NumRedundantStores, "Number of redundant stores deleted");
STATISTIC(NumFastStores, "Number of stores deleted");
STATISTIC(NumCompletePartials, "Number of stores dead by later partials");
STATISTIC(NumModifiedStores, "Number of stores modified");
STATISTIC(NumGetDomMemoryDefPassed, "Number of valid candidates");
STATISTIC(NumDomMemDefChecks, "Number of iterations in getDomMemoryDef");
```

**关键依赖**:
- `MemorySSA`: 内存静态单赋值形式
- `AliasAnalysis`: 别名分析
- `PostDominators`: 后支配树
- `MustExecute`: 必须执行分析

### 5. LoopVectorize（循环向量化）

**位置**: `llvm/lib/Transforms/Vectorize/LoopVectorize.cpp`

**功能**: 将循环的连续迭代合并为单次"宽"迭代，使用 SIMD 指令。

**源码注释**（设计说明）:
```cpp
// LoopVectorize.cpp 头部注释
// This is the LLVM loop vectorizer. This pass modifies 'vectorizable' loops
// and generates target-independent LLVM-IR.
// The vectorizer uses the TargetTransformInfo analysis to estimate the costs
// of instructions in order to estimate the profitability of vectorization.
//
// The loop vectorizer combines consecutive loop iterations into a single
// 'wide' iteration. After this transformation the index is incremented
// by the SIMD vector width, and not by one.
//
// This pass has four parts:
// 1. The main loop pass that drives the different parts.
// 2. LoopVectorizationLegality - A unit that checks for the legality
//    of the vectorization.
// 3. LoopVectorizationPlanner - A unit that builds VPlans for the candidate
//    vectorization factors, selects the best one and executes it.
// 4. LoopVectorizationCostModel - A unit that checks for the profitability
//    of vectorization.
```

**统计信息**（源码）:
```cpp
STATISTIC(LoopsVectorized, "Number of loops vectorized");
STATISTIC(LoopsAnalyzed, "Number of loops analyzed for vectorization");
STATISTIC(LoopsEpilogueVectorized, "Number of epilogues vectorized");
STATISTIC(LoopsEarlyExitVectorized, "Number of early exit loops vectorized");
STATISTIC(LoopsPartialAliasVectorized, 
          "Number of partial aliasing loops vectorized");
```

**架构**（四个主要部分）:

```
LoopVectorize Pass
├─ LoopVectorizationLegality    // 检查向量化合法性
├─ LoopVectorizationPlanner     // 构建 VPlan，选择最优方案
├─ LoopVectorizationCostModel   // 评估向量化收益
└─ VPlan Infrastructure         // 向量化计划基础设施
```

**关键类**（源码对照）:
```cpp
// 主 Pass
class LoopVectorizePass : public PassInfoMixin<LoopVectorizePass> {
  // 运行向量化
  PreservedAnalyses run(Loop *L, LoopAnalysisManager &AM, ...) {
    // 1. 检查合法性
    LoopVectorizationLegality LVL(L, ...);
    if (!LVL.canVectorize()) return PreservedAnalyses::all();
    
    // 2. 评估成本
    LoopVectorizationCostModel CM(L, ...);
    unsigned VF = CM.selectVectorizationFactor();
    if (VF == 1) return PreservedAnalyses::all();  // 不向量化
    
    // 3. 构建并执行计划
    LoopVectorizationPlanner Planner(L, ...);
    Planner.plan(VF);
    Planner.execute();
    
    return PreservedAnalyses::none();
  }
};

// 合法性检查
class LoopVectorizationLegality {
  // 检查循环是否可以向量化
  bool canVectorize() {
    // 检查条件：
    // - 循环有已知的.trip count
    // - 没有不可向量化的指令
    // - 内存访问可以分析
    // - 没有复杂的控制流
    return hasKnownTripCount() && 
           allInstructionsVectorizable() &&
           canAnalyzeMemoryAccesses();
  }
};

// 成本模型
class LoopVectorizationCostModel {
  // 计算向量化成本
  InstructionCost getInstructionCost(Instruction *I) {
    // 使用 TTI 获取目标特定的成本
    return TTI.getInstructionCost(I, TTI.TCK_RecipThroughput);
  }
  
  // 选择最优向量宽度
  unsigned selectVectorizationFactor() {
    // 尝试不同的 VF（2, 4, 8, ...）
    // 选择成本最低的
    for (unsigned VF = MaxVF; VF >= 2; VF /= 2) {
      Cost = calculateCost(VF);
      if (Cost < BestCost) BestVF = VF;
    }
    return BestVF;
  }
};
```

> **实测补充（指针别名守卫与 `restrict`）**：在 `-O3 -mavx2 -mfma` 下实测 `a[i] = b[i] * k + c[i]`，无论是否加 `restrict` 均能向量化为 `<4 x double>` 与 `vfmadd`；但**无 `restrict` 时编译器必须生成 `vector.memcheck` 运行时指针重叠检查分支**（若重叠则回退标量循环），加 `restrict` 后该运行时守卫开销彻底消除。可通过 `-Rpass=loop-vectorize -Rpass-missed=loop-vectorize` 直观观测向量化决策。

**参考论文**:
- D. Nuzman and R. Henderson. *Multi-platform Auto-vectorization*
- Karrenberg, R. and Hack, S. *Whole Function Vectorization*
- Dorit Nuzman, Ira Rosen and Ayal Zaks. *Auto-Vectorization of Interleaved Data for SIMD*

### 6. SROA（聚合体标量化）

**位置**: `llvm/lib/Transforms/Scalar/SROA.cpp`

**功能**: 将结构体/数组拆分为标量，便于后续优化。

**源码注释**（设计说明）:
```cpp
// SROA.cpp 头部注释
// This transformation implements the well known scalar replacement of
// aggregates transformation. It tries to identify promotable elements of an
// aggregate alloca, and promote them to registers. It will also try to
// convert uses of an element (or set of elements) of an alloca into a vector
// or bitfield-style integer scalar if appropriate.
//
// It works to do this with minimal slicing of the alloca so that regions
// which are merely transferred in and out of external memory remain unchanged
// and are not decomposed to scalar code.
//
// Because this also performs alloca promotion, it can be thought of as also
// serving the purpose of SSA formation.
```

**统计信息**（源码）:
```cpp
STATISTIC(NumAllocasAnalyzed, "Number of allocas analyzed for replacement");
STATISTIC(NumAllocaPartitions, "Number of alloca partitions formed");
STATISTIC(MaxPartitionsPerAlloca, "Maximum number of partitions per alloca");
STATISTIC(NumAllocaPartitionUses, "Number of alloca partition uses rewritten");
STATISTIC(MaxUsesPerAllocaPartition, "Maximum number of uses of a partition");
STATISTIC(NumNewAllocas, "Number of new, smaller allocas introduced");
STATISTIC(NumPromoted, "Number of allocas promoted to SSA values");
STATISTIC(NumLoadsSpeculated, "Number of loads speculated to allow promotion");
STATISTIC(NumLoadsPredicated, "Number of loads rewritten into predicated loads");
STATISTIC(NumStoresPredicated, "Number of stores rewritten into predicated stores");
STATISTIC(NumDeleted, "Number of instructions deleted");
STATISTIC(NumVectorized, "Number of vectorized aggregates");
```

**核心算法**:
```cpp
class SROAPass {
  // 运行 SROA
  bool run(Function &F) {
    // 1. 找到所有 alloca 指令
    // 2. 分析每个 alloca 的使用
    // 3. 将 alloca 分割为分区（partitions）
    // 4. 尝试提升每个分区到 SSA 值
    // 5. 迭代直到无法继续
    
    bool Changed = false;
    do {
      Changed = false;
      for (AllocaInst *AI : Allocas) {
        Changed |= splitAlloca(AI);
        Changed |= promotePartition(AI);
      }
    } while (Changed);
  }
  
  // 分割 alloca
  bool splitAlloca(AllocaInst *AI) {
    // 分析 alloca 的所有使用
    // 找出不重叠的访问区域
    // 为每个区域创建新的 alloca
  }
  
  // 提升分区到 SSA
  bool promotePartition(AllocaInst *AI) {
    // 使用 PromoteMemToReg 提升
    return PromoteMemToReg({AI}, DT);
  }
};
```

### 7. SLPVectorizer（SLP 向量化）

**位置**: `llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

**功能**: 超级线性并行（Superword Level Parallelism）向量化，识别基本块内的独立操作并打包成向量。

**与 LoopVectorize 的区别**:
- LoopVectorize: 向量化循环迭代
- SLPVectorizer: 向量化基本块内的独立指令

### 8. Inliner（函数内联）

**位置**: `llvm/lib/Transforms/IPO/Inliner.cpp`

**功能**: 将函数调用替换为函数体，减少调用开销，暴露更多优化机会。

**核心算法**:
1. 计算调用图的 SCC（强连通分量）
2. 对每个 SCC 应用内联决策
3. 使用 `InlineAdvisor` 决定是否内联
4. 考虑因素：函数大小、调用频率、优化级别

**关键组件**:
```cpp
class InlinerPass {
  // 获取内联顾问
  InlineAdvisor &getAdvisor(...);
  
  // 运行内联 Pass
  PreservedAnalyses run(...);
};

class InlineAdvisor {
  // 获取内联建议
  virtual InlineAdvice getAdvice(CallBase &CB) = 0;
};

class DefaultInlineAdvisor : public InlineAdvisor {
  // 基于成本和启发式的默认顾问
};
```

### 9. LICM（循环不变代码移动）

**位置**: `llvm/lib/Transforms/Scalar/LICM.cpp`

**功能**: 将循环不变的计算移到循环外部。

**核心算法**:
```
对于循环中的每个指令 I:
1. 如果 I 的所有操作数在循环外定义
2. 如果 I 没有副作用（或副作用可以安全移动）
3. 将 I 移到循环的前置块（preheader）
```

### 10. LoopStrengthReduce（循环强度削减）

**位置**: `llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp`

**功能**: 将昂贵的操作（如乘法）替换为便宜的操作（如加法）。

**示例**:
```c
// 优化前
for (i = 0; i < n; i++)
  a[i*4] = ...;

// 优化后
for (i = 0, j = 0; i < n; i++, j += 4)
  a[j] = ...;
```

### 11. 其他重要优化 Pass

#### EarlyCSE（早期公共子表达式消除）

**位置**: `llvm/lib/Transforms/Scalar/EarlyCSE.cpp`

**功能**: 简单快速的公共子表达式消除，基于支配树。

**特点**: 比 GVN 更快，但功能较弱，适合在优化流水线早期运行。

#### SROA（聚合体标量化）

**位置**: `llvm/lib/Transforms/Scalar/SROA.cpp`

**功能**: 将结构体/数组拆分为标量，便于后续优化。

**示例**:
```c
// 优化前
struct { int x, y; } s;
s.x = 1;
s.y = 2;

// 优化后
int s_x = 1;
int s_y = 2;
```

#### SimplifyCFG（控制流图简化）

**位置**: `llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp`

**功能**: 简化和规范化控制流图，消除冗余基本块。

#### Reassociate（重新关联）

**位置**: `llvm/lib/Transforms/Scalar/Reassociate.cpp`

**功能**: 重新关联表达式树，优化乘法树等。

**示例**:
```c
// 优化前: (a + b) + c
// 优化后: a + (b + c)  // 更好地利用指令级并行
```

#### 循环优化 Pass 汇总

| Pass 名称 | 文件位置 | 功能描述 |
|-----------|----------|----------|
| LoopUnroll | `LoopUnrollPass.cpp` | 循环展开 |
| LoopRotation | `LoopRotation.cpp` | 循环旋转，减少循环头代码 |
| LoopIdiomRecognize | `LoopIdiomRecognize.cpp` | 循环习语识别（如将循环转为 memset） |
| IndVarSimplify | `IndVarSimplify.cpp` | 归纳变量简化 |
| LoopInterchange | `LoopInterchange.cpp` | 循环交换 |
| LoopFuse | `LoopFuse.cpp` | 循环融合 |
| LoopFlatten | `LoopFlatten.cpp` | 嵌套循环展平 |
| SimpleLoopUnswitch | `SimpleLoopUnswitch.cpp` | 循环不变条件外提 |

## 优化流水线结构

### 函数简化流水线

在 `PassBuilderPipelines.cpp` 中定义了标准的优化流水线 `buildFunctionSimplificationPipeline`：

```
1. SROA - 聚合体标量化
2. EarlyCSE - 快速 CSE
3. GVNHoist/GVNSink (可选) - GVN 外提/下沉
4. JumpThreading - 跳转线程化
5. SimplifyCFG + InstCombine - CFG 简化 + 指令合并
6. Reassociate - 重新关联
7. 循环优化流水线
   ├─ LICM - 循环不变代码移动
   ├─ LoopRotate - 循环旋转
   ├─ LoopUnswitch - 循环不变条件外提
   ├─ LoopVectorize - 循环向量化
   └─ LoopUnroll - 循环展开
8. SCCP - 常量传播
9. ADCE - 死代码消除
```

### 内联流水线

在 `buildInlinerPipeline` 中定义：

```
ModuleInlinerWrapperPass
└─ CGSCC Pass Manager
   └─ InlinerPass (核心内联 Pass)
```

## 汇编编译与优化

LLVM 的汇编处理包含两个方向：**汇编生成**（从 IR 到汇编代码）和**汇编解析**（从汇编代码到机器码）。这两个过程都涉及复杂的优化和处理。

### 汇编生成流程

```
┌─────────────────────────────────────────────────────────────┐
│                    LLVM IR (优化后)                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 指令选择 (Instruction Selection)             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  SelectionDAG:                                       │  │
│  │  1. 构建 DAG (有向无环图)                            │  │
│  │  2. 优化 DAG ( legalize, combine )                   │  │
│  │  3. 选择机器指令                                     │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 寄存器分配 (Register Allocation)             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  1. 构建活跃间隔 (Live Intervals)                    │  │
│  │  2. 计算溢出权重 (Spill Weights)                     │  │
│  │  3. 分配物理寄存器                                   │  │
│  │  4. 插入溢出/加载代码                                │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 指令调度 (Instruction Scheduling)            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  1. 计算依赖关系 (Dependency Analysis)               │  │
│  │  2. 列表调度 (List Scheduling)                       │  │
│  │  3. 资源约束调度 (Resource-Scheduled)                │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 指令优化 (Machine Instruction Opts)          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  - 分支折叠 (Branch Folding)                         │  │
│  │  - 伪指令展开 (Pseudo Expansion)                     │  │
│  │  - 延迟槽填充 (Delay Slot Filling)                   │  │
│  │  - 指令压缩 (Instruction Compression)                │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 AsmPrinter (汇编打印)                        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  1. 将 MachineInstr 转换为汇编文本                   │  │
│  │  2. 生成调试信息 (DWARF/CodeView)                    │  │
│  │  3. 生成异常处理信息                                 │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                         汇编代码 (.s/.asm)
```

### MC 层 (Machine Code Layer)

MC 层是 LLVM 后端的核心组件，负责处理机器码级别的操作。

**位置**: `llvm/lib/MC/`

**核心类**:

```cpp
// MC 上下文
class MCContext {
  // 管理符号、节、重定位等
  MCSymbol *CreateSymbol(StringRef Name);
  MCSection *GetELFSection(StringRef Section, ...);
  MCSection *GetCOFFSection(StringRef Section, ...);
};

// MC 指令
class MCInst {
  unsigned Opcode;           // 操作码
  SmallVector<MCOperand, 8> Operands;  // 操作数
  
  // 添加操作数
  void addOperand(const MCOperand &Op);
};

// MC 操作数
class MCOperand {
  enum { Invalid, Register, Imm, Expr, Inst };
  
  // 获取寄存器/立即数/表达式
  unsigned getReg() const;
  int64_t getImm() const;
  const MCExpr *getExpr() const;
};

// MC 流器 (Streamer)
class MCStreamer {
  // 发射指令
  virtual void EmitInstruction(const MCInst &Inst, const MCSubtargetInfo &STI);
  
  // 发射符号
  virtual void EmitSymbol(MCSymbol *Symbol);
  
  // 发射值
  virtual void EmitValue(const MCExpr *Value, unsigned Size);
  
  // 发射节
  virtual void SwitchSection(MCSection *Section);
};

// MC 汇编后端
class MCAsmBackend {
  // 应用修复
  virtual void applyFixup(const MCAssembler &Asm, const MCFixup &Fixup, ...);
  
  // 生成目标无关的目标文件
  virtual bool writeObject(raw_ostream &OS);
};

// MC 代码发射器
class MCCodeEmitter {
  // 将指令编码为字节
  virtual void encodeInstruction(const MCInst &MI, SmallVectorImpl<char> &CB, ...);
};
```

### MC 层组件关系

```
┌─────────────────────────────────────────────────────────────┐
│                        MCContext                             │
│  (管理符号、节、重定位、子目标信息等)                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       MCStreamer                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │  MCAsmStreamer  │  │ MCObjectStreamer│  │MCMachOStream│ │
│  │ (生成汇编文本)  │  │ (生成目标文件)  │  │ (Mach-O)    │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     MCAssembler                              │
│  (组装器核心，管理符号解析、重定位、布局等)                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    MCObjectWriter                            │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │ELFObjectWriter  │  │COFFObjectWriter │  │MachOWriter  │ │
│  │   (ELF 格式)    │  │  (PE/COFF 格式) │  │ (Mach-O)    │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 汇编解析流程

```
汇编源代码 (.s/.asm)
       │
       ▼
┌──────────────────┐
│   词法分析器     │
│   (MCAsmLexer)   │
└────────┬─────────┘
         │ 标记 (Tokens)
         ▼
┌──────────────────┐
│   语法分析器     │
│  (MCAsmParser)   │
└────────┬─────────┘
         │ 解析结果
         ▼
┌──────────────────┐
│   指令解析       │
│  (MCTargetAsm-   │
│   Parser)        │
└────────┬─────────┘
         │ MCInst
         ▼
┌──────────────────┐
│   MCAssembler    │
│   (组装)         │
└────────┬─────────┘
         │
         ▼
    目标文件 (.o)
```

### 汇编相关 Pass

LLVM 在机器码级别执行多种优化 Pass：

**位置**: `llvm/lib/CodeGen/`

| Pass 名称 | 文件 | 功能 |
|-----------|------|------|
| **BranchFolding** | `BranchFolding.cpp` | 折叠相同尾部的分支 |
| **BranchRelaxation** | `BranchRelaxation.cpp` | 扩展超出范围的分支 |
| **BreakFalseDeps** | `BreakFalseDeps.cpp` | 打破假依赖 |
| **CFIFixup** | `CFIFixup.cpp` | 修复 CFI 指令 |
| **DeadMachineInstructionElim** | `DeadMachineInstructionElim.cpp` | 消除死机器指令 |
| **DetectDeadLanes** | `DetectDeadLanes.cpp` | 检测死通道 |
| **ExecutionDomainFix** | `ExecutionDomainFix.cpp` | 修复执行域 |
| **EarlyIfConversion** | `EarlyIfConversion.cpp` | 早期条件转换 |
| **IfConverter** | `IfConverter.cpp` | 条件转换 |
| **LoopPreheaderInsertion** | `LoopPreheaderInsertion.cpp` | 插入循环前置块 |
| **MachineBlockPlacement** | `MachineBlockPlacement.cpp` | 块布局优化 |
| **MachineLICM** | `MachineLICM.cpp` | 机器码级循环不变代码移动 |
| **MachineSink** | `MachineSink.cpp` | 机器码下沉 |
| **PeepholeOptimizer** | `PeepholeOptimizer.cpp` | 窥孔优化 |
| **PHIElimination** | `PHIElimination.cpp` | PHI 消除 |
| **StackSlotColoring** | `StackSlotColoring.cpp` | 栈槽着色 |
| **TwoAddressInstructionPass** | `TwoAddressInstructionPass.cpp` | 二地址指令处理 |

### 目标特定后端

**位置**: `llvm/lib/Target/<arch>/`

以 X86 后端为例：

**位置**: `llvm/lib/Target/X86/`

**关键文件**:

| 文件 | 功能 |
|------|------|
| `X86AsmPrinter.cpp` | X86 汇编打印器 |
| `X86ISelLowering.cpp` | 指令选择底层 |
| `X86InstrInfo.cpp` | 指令信息 |
| `X86RegisterInfo.cpp` | 寄存器信息 |
| `X86Subtarget.cpp` | 子目标信息 |
| `X86.td` | TableGen 指令定义 |

**X86 特定优化**:
- `X86CallFrameOptimization.cpp` - 调用帧优化
- `X86CmovConversion.cpp` - CMOV 转换
- `X86DomainReassignment.cpp` - 域重分配
- `X86FixupBWInsts.cpp` - 修复 BW 指令
- `X86FixupLEAs.cpp` - 修复 LEA 指令
- `X86FixupSetCC.cpp` - 修复 SETCC 指令
- `X86AvoidStoreForwardingBlocks.cpp` - 避免存储转发阻塞

### 内联汇编

LLVM 支持在 IR 中嵌入内联汇编：

```llvm
; 内联汇编示例
%result = call i32 asm "add $1, $0", "=r,r,0"(i32 %a, i32 %b)
```

**处理流程**:
1. 前端解析 `__asm__` 语句
2. 生成以 `InlineAsm` 常量为被调对象的 `call` 指令（而非 `@llvm.asm` intrinsic）：`call i32 asm [sideeffect] "...", "..."(...)`
3. 后端解析汇编字符串与约束（`"=r"`, `"r"`, `"~{memory}"` 等）
4. 生成 `MCInst` 并交由寄存器分配器完成约束绑定

> **实测补充（`memory` Clobber 对优化的影响）**：非 `volatile` 的纯计算内联汇编默认携带 `memory(none)` 属性，LLVM 会将跨内联汇编的全局变量读取通过 CSE 合并为单次 `load`；一旦声明 `"memory"` clobber（`~{memory}`）或使用 `volatile`（`asm sideeffect`），则会强制在汇编后重新从内存 `load`（LLVM 23 实测验证）。

**关键类**:
```cpp
class InlineAsm {
  // 获取汇编字符串
  StringRef getAsmString() const;
  
  // 获取约束字符串
  StringRef getConstraintString() const;
  
  // 解析约束
  static bool ParseConstraints(StringRef ConstraintStr, ...);
};
```

### 汇编指令编码

**位置**: `llvm/lib/MC/MCCodeEmitter.cpp`

指令编码将 `MCInst` 转换为机器码字节：

```cpp
class MCCodeEmitter {
  // 编码指令
  void encodeInstruction(const MCInst &MI, 
                         SmallVectorImpl<char> &CB,
                         SmallVectorImpl<MCFixup> &Fixups,
                         const MCSubtargetInfo &STI) {
    // 1. 编码操作码
    uint64_t OpBits = getBinaryCodeForInstr(MI, Fixups, STI);
    
    // 2. 编码操作数
    for (const MCOperand &MO : MI) {
      if (MO.isReg()) {
        encodeRegister(MO, CB);
      } else if (MO.isImm()) {
        encodeImmediate(MO, CB);
      } else if (MO.isExpr()) {
        // 需要重定位
        encodeExpression(MO, Fixups, CB);
      }
    }
  }
};
```

### 重定位处理

重定位用于处理地址引用：

```cpp
class MCFixup {
  uint64_t Offset;      // 重定位偏移
  MCValue Value;        // 重定位值
  MCFixupKind Kind;     // 重定位类型
  
  // 常见重定位类型
  // FK_Data_4    - 4 字节数据
  // FK_PCRel_4   - 4 字节 PC 相对
  // FK_SecRel_4  - 4 字节节相对
};

class MCRelocationInfo {
  // 创建 ELF 重定位
  virtual std::unique_ptr<ELFRelocationEntry> 
  createELFRelocation(const MCFixup &Fixup, ...);
  
  // 创建 COFF 重定位
  virtual std::unique_ptr<COFFRelocationEntry>
  createCOFFRelocation(const MCFixup &Fixup, ...);
};
```

### 汇编优化示例

#### 分支折叠

```asm
; 优化前
  cmp eax, ebx
  jle .L1
  ; 代码块 A
  jmp .L2
.L1:
  ; 代码块 B
.L2:

; 优化后（分支折叠）
  cmp eax, ebx
  jg .LA
  ; 代码块 B
  jmp .L2
.LA:
  ; 代码块 A
.L2:
```

#### 窥孔优化

```asm
; 优化前
  mov eax, [esp+4]
  add eax, 0
  mov [esp+4], eax

; 优化后（窥孔优化）
  mov eax, [esp+4]
  ; 删除 add eax, 0
  ; 删除冗余的 mov
```

#### 寄存器重命名

```asm
; 优化前
  mov eax, ebx    ; eax = ebx
  add eax, ecx    ; eax += ecx
  mov edx, eax    ; edx = eax

; 优化后（寄存器重命名）
  mov eax, ebx
  add eax, ecx
  mov edx, eax    ; 可以通过寄存器分配优化
```

### 汇编器命令行工具

**位置**: `llvm/tools/llvm-mc/`

`llvm-mc` 是 LLVM 的机器码工具，可以：
- 汇编：`.s` → `.o`
- 反汇编：`.o` → `.s`
- 编码/解码指令

```bash
# LLVM Compiler Analysis
llvm-mc -filetype=obj -triple=x86_64-pc-linux input.s -o output.o

# 反汇编
llvm-mc -disassemble -triple=x86_64-pc-linux input.o

# 仅预处理
llvm-mc -assemble -triple=x86_64-pc-linux input.s
```

## TableGen 与目标描述

TableGen 是 LLVM 用于维护领域特定信息的工具。它帮助开发者以灵活的方式描述大量记录，并自动提取共同特性，减少重复和错误。

### TableGen 概述

**位置**: `llvm/include/llvm/TableGen/`, `llvm/utils/TableGen/`

TableGen 的主要用途：
1. **目标无关代码生成器**: 定义寄存器、指令、调度模型等
2. **Clang 诊断和属性**: 定义编译器警告、错误和代码属性
3. **其他领域特定信息**: 任何需要结构化描述的领域

### TableGen 文件结构

TableGen 文件（`.td` 后缀）包含以下元素：

```tablegen
// 1. 类定义（可继承）
class Instruction {
  string Namespace = "";
  dag OutOperandList;
  dag InOperandList;
  string AsmString = "";
  list<dag> Pattern = [];
}

// 2. 记录定义（类的实例）
def ADD32rr : Instruction {
  let Namespace = "X86";
  let OutOperandList = (outs GR32:$dst);
  let InOperandList = (ins GR32:$src1, GR32:$src2);
  let AsmString = "add{l}\t{$src2, $dst|$dst, $src2}";
  let Pattern = [(set GR32:$dst, (add GR32:$src1, GR32:$src2))];
}

// 3. 位域定义
bits<8> Opcode;
bit isCommutable = 0;

// 4. 枚举和标志
enum Format {
  MRMDestReg = 0;
  MRMDestMem = 1;
}
```

### 目标描述示例

以 X86 目标为例，展示如何使用 TableGen 定义寄存器和指令：

**寄存器定义** (`X86RegisterInfo.td`):
```tablegen
// 定义寄存器类
class X86Reg<string n, bits<16> Enc> : Register<n> {
  let Namespace = "X86";
  let HWEncoding = Enc;
}

// 定义具体寄存器
def AL : X86Reg<"al", 0>, DwarfRegAlias<[0]>;
def AH : X86Reg<"ah", 4>, DwarfRegAlias<[0]>;
def AX : X86Reg<"ax", 0>, DwarfRegAlias<[0]>;
def EAX : X86Reg<"eax", 0>, DwarfRegAlias<[0]>;
def RAX : X86Reg<"rax", 0>, DwarfRegAlias<[0]>;

// 寄存器类
def GR8 : RegisterClass<"X86", [i8], 8, (add AL, AH, BL, BH, CL, CH, DL, DH)>;
def GR32 : RegisterClass<"X86", [i32], 32, (add EAX, ECX, EDX, EBX, ESP, EBP, ESI, EDI)>;
```

**指令定义** (`X86InstrInfo.td`):
```tablegen
// 基础指令类
class X86Inst<string m, dag outs, dag ins, string asm, list<dag> pat>
    : Instruction {
  let Namespace = "X86";
  let OutOperandList = outs;
  let InOperandList = ins;
  let AsmString = asm;
  let Pattern = pat;
}

// 具体指令定义
def ADD32rr : X86Inst<
  "add",
  (outs GR32:$dst),
  (ins GR32:$src1, GR32:$src2),
  "add{l}\t{$src2, $dst|$dst, $src2}",
  [(set GR32:$dst, (add GR32:$src1, GR32:$src2))]
>;

// 使用 let 表达式简化
class ArithBinOp<dag oops, dag iops, string asm, list<dag> pat>
    : X86Inst<asm, oops, iops, asm, pat> {
  let isCommutable = 1;
}

def ADD32rm : ArithBinOp<
  (outs GR32:$dst),
  (ins GR32:$src1, i32mem:$src2),
  "add{l}\t{$src2, $dst|$dst, $src2}",
  [(set GR32:$dst, (add GR32:$src1, (load addr:$src2)))]
>;
```

### TableGen 后端

TableGen 通过后端将 `.td` 文件转换为 C++ 代码：

| 后端 | 命令 | 输出 |
|------|------|------|
| `-gen-register-info` | `llvm-tblgen -gen-register-info` | 寄存器信息 |
| `-gen-instr-info` | `llvm-tblgen -gen-instr-info` | 指令信息 |
| `-gen-disassembler` | `llvm-tblgen -gen-disassembler` | 反汇编器 |
| `-gen-asm-writer` | `llvm-tblgen -gen-asm-writer` | 汇编写入器 |
| `-gen-asm-matcher` | `llvm-tblgen -gen-asm-matcher` | 汇编匹配器 |
| `-gen-dag-isel` | `llvm-tblgen -gen-dag-isel` | DAG 指令选择 |
| `-gen-subtarget` | `llvm-tblgen -gen-subtarget` | 子目标信息 |
| `-gen-intrinsic` | `llvm-tblgen -gen-intrinsic` | 内联函数枚举 |

### 使用 TableGen

```bash
# 生成寄存器信息
llvm-tblgen X86.td -gen-register-info -o X86GenRegisterInfo.inc

# 生成指令信息
llvm-tblgen X86.td -gen-instr-info -o X86GenInstrInfo.inc

# 列出所有寄存器
llvm-tblgen X86.td -print-enums -class=Register

# 列出所有指令
llvm-tblgen X86.td -print-enums -class=Instruction
```

### 指令选择模式

TableGen 使用模式匹配来描述指令选择：

```tablegen
// 模式匹配语法
// (set dst, (operation src1, src2))

// 简单模式
def ADD32rr : ... [(set GR32:$dst, (add GR32:$src1, GR32:$src2))];

// 带地址模式的模式
def ADD32rm : ... [(set GR32:$dst, (add GR32:$src1, (load addr:$src2)))];

// 复杂模式（使用 Fragments）
def : Pat<(add GR32:$src, (load addr:$addr)),
          (ADD32rm GR32:$src, addr:$addr)>;

// 条件模式
def : Pat<(select GR32:$cond, GR32:$t, GR32:$f),
          (CMOV32rr GR32:$cond, GR32:$t, GR32:$f)>;
```

### TableGen 在 LLVM 中的重要性

TableGen 是 LLVM 后端开发的核心工具，它：

1. **减少样板代码**: 自动生成寄存器、指令等定义
2. **集中化描述**: 所有目标相关信息在一个地方定义
3. **一致性保证**: 自动处理跨组件的一致性
4. **易于维护**: 修改 `.td` 文件，重新生成代码即可

## DWARF 5 标准实现

DWARF (Debugging With Attributed Record Formats) 是用于调试信息的标准格式。LLVM 完整实现了 DWARF 5 标准，提供了更紧凑、更强大的调试信息表示。

### DWARF 5 概述

DWARF 5 是 DWARF 标准的最新版本，相比 DWARF 4 有以下主要改进：

1. **更紧凑的格式**: 减少调试信息大小
2. **改进的字符串处理**: 字符串偏移表（.debug_str_offsets）
3. **统一的地址表**: .debug_addr 节
4. **改进的范围列表**: .debug_rnglists 替代 .debug_ranges
5. **改进的位置列表**: .debug_loclists 替代 .debug_loc
6. **更好的命名空间支持**
7. **改进的行号表格式**

### DIE（Debugging Information Entry）详解

DIE 是 DWARF 调试信息的基本构建单元。每个 DIE 描述程序的一个实体（如变量、函数、类型等）。

#### DIE 数据结构（LLVM 源码对照）

**位置**: `llvm/include/llvm/CodeGen/DIE.h`

```cpp
// DIE 类的核心定义
class DIE {
  // DWARF 标签（如 DW_TAG_subprogram, DW_TAG_variable）
  dwarf::Tag Tag;
  
  // 缩写编号（指向 .debug_abbrev 的条目）
  unsigned AbbrevNumber;
  
  // 在 .debug_info 中的偏移
  unsigned Offset;
  
  // DIE 的大小（字节）
  unsigned Size;
  
  // 属性值列表
  DIEValueList Values;
  
  // 子 DIE 列表（树形结构）
  IntrusiveBackList<DIE> Children;
  
  // 父节点或所属单元
  PointerUnion<DIE *, DIEUnit *> Owner;

public:
  // 访问器
  dwarf::Tag getTag() const;
  unsigned getAbbrevNumber() const;
  unsigned getOffset() const;
  bool hasChildren() const;
  
  // 添加子 DIE
  DIE &addChild(DIE *Child);
  
  // 添加属性值
  DIEValueList::value_iterator addValue(BumpPtrAllocator &Alloc, 
                                         dwarf::Attribute Attribute,
                                         dwarf::Form Form, 
                                         const DIEValue &Value);
  
  // 查找属性
  DIEValue findAttribute(dwarf::Attribute Attribute) const;
};
```

#### DIE 属性值类型

```cpp
// DIEValue 可以存储多种类型
class DIEValue {
  enum Type {
    isNone,        // 无值
    isInteger,     // 整数值
    isString,      // 字符串值
    isExprloc,     // 表达式位置
    isLabel,       // 标签（地址）
    isReference,   // 引用其他 DIE
    isFlag,        // 布尔标志
    isBlock        // 数据块
  };
  
  Type Ty;
  dwarf::Attribute Attribute;  // 属性类型（如 DW_AT_name）
  dwarf::Form Form;            // 编码形式（如 DW_FORM_string）
};
```

#### DIE 示例

一个函数的 DIE 可能如下所示：

```
DW_TAG_subprogram
├── DW_AT_name: "main"                    // 函数名
├── DW_AT_decl_file: 1                    // 声明文件
├── DW_AT_decl_line: 10                   // 声明行号
├── DW_AT_low_pc: 0x1000                  // 起始地址
├── DW_AT_high_pc: 0x1100                 // 结束地址
├── DW_AT_frame_base: DW_OP_reg6          // 帧基址（RBP）
└── DW_TAG_formal_parameter               // 子 DIE：参数
    ├── DW_AT_name: "argc"
    ├── DW_AT_type: -> DW_TAG_base_type (int)
    └── DW_AT_location: DW_OP_fbreg +16
```

### 调试节详解

LLVM 生成多个调试节，每个节存储不同类型的调试信息：

#### 1. .debug_info - 调试信息主节

**存储内容**: 所有 DIE 的序列化数据

```
┌─────────────────────────────────────────────────────────────┐
│                    .debug_info 节                           │
├─────────────────────────────────────────────────────────────┤
│  编译单元 1 (CU1)                                           │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  CU Header (11 bytes)                                 │  │
│  │  - Unit Length: 4 或 12 字节                          │  │
│  │  - Version: 5                                         │  │
│  │  - Unit Type: DW_UT_compile (1)                       │  │
│  │  - Address Size: 8 (64位)                             │  │
│  │  - Debug Abbrev Offset: 0                             │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │  DIE 1: DW_TAG_compile_unit                           │  │
│  │  - DW_AT_producer: "clang version 18.0.0"             │  │
│  │  - DW_AT_language: DW_LANG_C_plus_plus_14             │  │
│  │  - DW_AT_name: "example.cpp"                          │  │
│  │  - DW_AT_comp_dir: "/home/user/project"               │  │
│  │  - DW_AT_low_pc: 0x1000                               │  │
│  │  - DW_AT_high_pc: 0x2000                              │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │  DIE 2: DW_TAG_subprogram (函数 foo)                  │  │
│  │  - DW_AT_name: "foo"                                  │  │
│  │  - DW_AT_decl_file: 1                                 │  │
│  │  - DW_AT_decl_line: 5                                 │  │
│  │  - DW_AT_low_pc: 0x1100                               │  │
│  │  - DW_AT_high_pc: 0x1200                              │  │
│  │  └── DW_TAG_formal_parameter                          │  │
│  │      - DW_AT_name: "x"                                │  │
│  │      - DW_AT_type: -> 0x50 (int)                      │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │  DIE 3: DW_TAG_base_type (int)                        │  │
│  │  - DW_AT_name: "int"                                  │  │
│  │  - DW_AT_byte_size: 4                                 │  │
│  │  - DW_AT_encoding: DW_ATE_signed                      │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

**关键内容**:
- 所有类型定义（DW_TAG_structure_type, DW_TAG_class_type 等）
- 函数定义（DW_TAG_subprogram）
- 变量定义（DW_TAG_variable）
- 内联信息（DW_TAG_inlined_subroutine）

#### 2. .debug_abbrev - 缩写表

**存储内容**: DIE 属性的编码模板

```
┌─────────────────────────────────────────────────────────────┐
│                    .debug_abbrev 节                         │
├─────────────────────────────────────────────────────────────┤
│  缩写 1 (编号 = 1)                                          │
│  DW_TAG_compile_unit                                        │
│  DW_CHILDREN_yes                                            │
│  - DW_AT_producer, DW_FORM_strx                             │
│  - DW_AT_language, DW_FORM_data1                            │
│  - DW_AT_name, DW_FORM_strx                                 │
│  - DW_AT_low_pc, DW_FORM_addrx                              │
│  - DW_AT_high_pc, DW_FORM_data8                             │
│  0, 0  (结束标记)                                           │
├─────────────────────────────────────────────────────────────┤
│  缩写 2 (编号 = 2)                                          │
│  DW_TAG_subprogram                                          │
│  DW_CHILDREN_yes                                            │
│  - DW_AT_name, DW_FORM_strx                                 │
│  - DW_AT_decl_file, DW_FORM_data1                           │
│  - DW_AT_decl_line, DW_FORM_data2                           │
│  - DW_AT_low_pc, DW_FORM_addrx                              │
│  - DW_AT_high_pc, DW_FORM_data8                             │
│  0, 0                                                       │
├─────────────────────────────────────────────────────────────┤
│  0  (缩写表结束)                                            │
└─────────────────────────────────────────────────────────────┘
```

**作用**:
- 定义每种 DIE 的属性列表
- 减少 .debug_info 的大小（只需存储值，不需重复属性名）

#### 3. .debug_line - 行号表

**存储内容**: 机器指令地址到源代码行号的映射

```
┌─────────────────────────────────────────────────────────────┐
│                    .debug_line 节                           │
├─────────────────────────────────────────────────────────────┤
│  行号表头                                                   │
│  - Unit Length: 100                                         │
│  - Version: 5                                               │
│  - Address Size: 8                                          │
│  - Minimum Instruction Length: 1                            │
│  - Line Base: -5                                            │
│  - Line Range: 14                                           │
├─────────────────────────────────────────────────────────────┤
│  目录表: 源文件目录列表                                      │
├─────────────────────────────────────────────────────────────┤
│  文件表: 源文件列表                                          │
├─────────────────────────────────────────────────────────────┤
│  行号程序 (字节码)                                          │
│  DW_LNS_set_file 1          // 设置文件为 example.cpp       │
│  DW_LNS_advance_line 10     // 设置行号为 10                │
│  DW_LNE_set_address 0x1100  // 设置地址为 0x1100            │
│  DW_LNS_copy                  // 记录 (0x1100, 10, 1)       │
│  DW_LNS_advance_pc 4        // 地址 +4                      │
│  DW_LNS_advance_line 1      // 行号 +1                      │
│  DW_LNS_copy                  // 记录 (0x1104, 11, 1)       │
└─────────────────────────────────────────────────────────────┘
```

**用途**:
- 调试器显示当前执行的源代码行
- 栈回溯时显示行号信息
- 支持断点设置

#### 4. .debug_str - 字符串表

**存储内容**: 所有调试信息中使用的字符串

```
┌─────────────────────────────────────────────────────────────┐
│                    .debug_str 节                            │
├─────────────────────────────────────────────────────────────┤
│  偏移 0:  "clang version 18.0.0\0"                          │
│  偏移 22: "example.cpp\0"                                   │
│  偏移 34: "/home/user/project\0"                            │
│  偏移 54: "main\0"                                          │
│  偏移 59: "argc\0"                                          │
│  偏移 64: "int\0"                                           │
│  偏移 68: "x\0"                                             │
└─────────────────────────────────────────────────────────────┘
```

**作用**:
- 集中存储所有字符串
- DIE 通过偏移引用字符串（DW_FORM_strp 或 DW_FORM_strx）
- 减少重复字符串的存储

### 为什么优化 Pass 会丢失调试信息

优化 Pass 可能导致调试信息丢失或损坏，主要原因如下：

#### 1. 指令删除

当优化 Pass 删除指令时，与该指令关联的调试信息（`#dbg_value`）会变为 `undef`：

```llvm
; 优化前
%a = add i32 %x, 1
#dbg_value(i32 %a, !10, ...)  ; 变量 var 的值是 %a

; 优化后（如果 %a 被删除）
#dbg_value(i32 undef, !10, ...)  ; 变量 var 的值丢失
```

**解决方案**:
- 使用 `replaceAllUsesWith` 替换被删除指令的用户
- 使用 `salvageDebugInfo` 尝试挽救调试信息
- 使用 `replaceAllDbgUsesWith` 将调试用户重定向到其他值

#### 2. 指令移动（代码提升/下沉）

当指令被移动到不同的基本块时，其调试位置可能不再准确：

```llvm
; 优化前
loop:
  %a = load i32, ptr %p  ; 行号 10
  store i32 %a, ptr %q
  br loop

; 优化后（LICM 将 load 提升到循环外）
preheader:
  %a = load i32, ptr %p  ; 行号 10 - 但现在可能在不执行的位置
loop:
  store i32 %a, ptr %q
  br loop
```

**问题**: 如果循环不执行，`%a` 的 load 不会执行，但调试信息仍指向行号 10。

**解决方案**: 对于 LICM 等移动指令的 Pass，应该丢弃调试位置，使用 `Instruction::dropLocation()`。

#### 3. 指令合并

当多个指令合并为一个时，需要合并它们的调试位置：

```llvm
; 优化前
%a = add i32 %x, 1   ; 行号 10
%b = add i32 %a, 2   ; 行号 11

; 优化后（合并为一条指令）
%b = add i32 %x, 3   ; 应该使用哪个行号？
```

**解决方案**: 使用 `Instruction::applyMergedLocation` 合并位置。

#### 4. 变量优化

当变量被优化掉（如提升到寄存器或完全消除）时：

```llvm
; 优化前
%a = alloca i32
store i32 42, ptr %a
call void @llvm.dbg.declare(metadata ptr %a, metadata !10, ...)

; 优化后（SROA 将 alloca 替换为 SSA 值）
%a.val = add i32 %x, 1
call void @llvm.dbg.value(metadata i32 %a.val, metadata !10, ...)
```

#### 调试信息丢失的后果

1. **断点无法设置**: 调试器无法在优化后的代码中找到对应的源代码位置
2. **变量值不可用**: 无法查看被优化掉的变量的值
3. **栈回溯不准确**: 调用栈可能缺少内联函数的信息
4. **单步执行混乱**: 执行位置可能跳跃或不准确

#### LLVM 的调试信息保护机制

1. **DebugLoc 特殊值**:
   - `DebugLoc::getCompilerGenerated()`: 编译器生成的指令
   - `DebugLoc::getDropped()`: 故意丢弃的位置
   - `DebugLoc::getUnknown()`: 未知位置

2. **调试信息挽救**:
   - `llvm::salvageDebugInfo()`: 尝试挽救被删除指令的调试信息
   - `llvm::replaceAllDbgUsesWith()`: 重定向调试用户

### DWARF 5 关键特性

#### 1. 字符串偏移表 (.debug_str_offsets)

DWARF 5 引入字符串偏移表，允许多个 DIE 共享字符串引用：

```
┌─────────────────────────────────────┐
│      .debug_str_offsets             │
├─────────────────────────────────────┤
│  偏移量  │  字符串偏移              │
├─────────────────────────────────────┤
│  0       │  0 (第一个字符串)        │
│  4       │  10 (第二个字符串)       │
│  8       │  25 (第三个字符串)       │
└─────────────────────────────────────┘
```

**优点**:
- 减少重复字符串的存储
- 加快字符串查找速度
- 减小调试信息体积

#### 2. 地址表 (.debug_addr)

统一的地址存储，支持地址索引：

```cpp
// DWARF 5 使用 DW_FORM_addrx 引用地址表
DW_AT_low_pc  DW_FORM_addrx  0  // 索引到 .debug_addr
DW_AT_high_pc DW_FORM_addrx  1
```

#### 3. 范围列表改进 (.debug_rnglists)

新的范围列表格式支持更高效的编码：

```
.debug_rnglists 格式:
┌─────────────────────────────────────┐
│  长度                               │
├─────────────────────────────────────┐
│  版本 (5)                           │
├─────────────────────────────────────┤
│  地址大小                           │
├─────────────────────────────────────┤
│  段选择器大小                       │
├─────────────────────────────────────┤
│  偏移数量                           │
├─────────────────────────────────────┤
│  范围条目...                        │
│  - DW_RLE_base_address             │
│  - DW_RLE_offset_pair              │
│  - DW_RLE_start_end                │
│  - DW_RLE_start_length             │
└─────────────────────────────────────┘
```

#### 4. 位置列表改进 (.debug_loclists)

类似范围列表，位置列表也采用更高效的格式：

```
位置列表条目类型:
- DW_LLE_end_of_list      (0x00)
- DW_LLE_base_address     (0x01)
- DW_LLE_start_end        (0x02)
- DW_LLE_start_length     (0x03)
- DW_LLE_offset_pair      (0x04)
- DW_LLE_default_location (0x05)
```

#### 5. 行号表改进

DWARF 5 行号表格式更加紧凑：

```
.debug_line 表头:
┌─────────────────────────────────────┐
│  总长度                             │
├─────────────────────────────────────┤
│  版本 (5)                           │
├─────────────────────────────────────┤
│  地址大小                           │
├─────────────────────────────────────┤
│  段选择器大小                       │
├─────────────────────────────────────┤
│  最小指令长度                       │
├─────────────────────────────────────┤
│  最大操作数长度                     │
├─────────────────────────────────────┤
│  默认 is_stmt                       │
├─────────────────────────────────────┤
│  line_base                          │
├─────────────────────────────────────┤
│  line_range                         │
├─────────────────────────────────────┤
│  opcode_base                        │
├─────────────────────────────────────┤
│  标准操作码长度...                  │
├─────────────────────────────────────┤
│  目录表 (使用 DW_LNCT_* 编码)      │
├─────────────────────────────────────┤
│  文件名表 (使用 DW_LNCT_* 编码)    │
└─────────────────────────────────────┘
```

### LLVM DWARF 5 实现架构

#### 核心类

**位置**: `llvm/lib/CodeGen/AsmPrinter/`

```cpp
// 主调试信息生成器
class DwarfDebug : public DebugHandlerBase {
  // DWARF 版本
  unsigned DwarfVersion;
  
  // 编译单元列表
  SmallVector<std::unique_ptr<DwarfCompileUnit>, 1> CompileUnits;
  
  // 生成调试信息
  void endModule();
  
  // 创建编译单元
  DwarfCompileUnit *constructCompileUnit(const Module *M);
};

// DWARF 编译单元
class DwarfCompileUnit : public DwarfUnit {
  // 添加行号信息
  void addLine(GloballyUniqueID, DISubprogram *SP);
  
  // 添加变量
  void addGlobalVariable(const DIGlobalVariable *GV);
  
  // 构建 DIE
  void constructBaseTypeDIE(DIE &Buffer, const DIBasicType *BT);
  void constructSubprogramDIE(DIE &Buffer, const DISubprogram *SP);
};

// 通用 DWARF 单元
class DwarfUnit {
  // 缩写表
  AbbreviationVector Abbrevs;
  
  // DIE 树
  DIE RootDie;
  
  // 添加属性
  void addString(DIE &Die, dwarf::Attribute Attribute, StringRef Str);
  void addUInt(DIE &Die, dwarf::Attribute Attribute, 
               std::optional<dwarf::Form> Form, uint64_t Integer);
  void addExpr(DIE &Die, dwarf::Attribute Attribute, 
               dwarf::Form Form, const MCExpr *Expr);
};
```

#### DWARF 5 节生成

**关键文件**:
- `DwarfDebug.cpp` - 主调试信息生成
- `DwarfCompileUnit.cpp` - 编译单元处理
- `DwarfUnit.cpp` - 通用单元处理
- `DWARFExpression.cpp` - DWARF 表达式处理

**生成的节**:
```cpp
// 主要调试节
MCSection *getDebugInfoSection();    // .debug_info
MCSection *getDebugAbbrevSection();  // .debug_abbrev
MCSection *getDebugLineSection();    // .debug_line
MCSection *getDebugStrSection();     // .debug_str

// DWARF 5 新增节
MCSection *getDebugStrOffSection();  // .debug_str_offsets
MCSection *getDebugAddrSection();    // .debug_addr
MCSection *getDebugRngListsSection();// .debug_rnglists
MCSection *getDebugLocListsSection();// .debug_loclists
```

#### DWARF 常量定义

**位置**: `llvm/include/llvm/BinaryFormat/Dwarf.h`

```cpp
// DWARF 标签
enum Tag : uint16_t {
  DW_TAG_array_type = 0x01,
  DW_TAG_class_type = 0x02,
  DW_TAG_entry_point = 0x03,
  DW_TAG_enumeration_type = 0x04,
  DW_TAG_formal_parameter = 0x05,
  // ... DWARF 5 新增标签
  DW_TAG_atomic_type = 0x47,
  DW_TAG_call_site = 0x48,
  DW_TAG_call_site_parameter = 0x49,
  DW_TAG_immutable_type = 0x50,
};

// DWARF 属性
enum Attribute : uint16_t {
  DW_AT_sibling = 0x01,
  DW_AT_location = 0x02,
  DW_AT_name = 0x03,
  // ... DWARF 5 新增属性
  DW_AT_addr_base = 0x73,
  DW_AT_str_offsets_base = 0x74,
  DW_AT_rnglists_base = 0x75,
  DW_AT_loclists_base = 0x76,
};

// DWARF 表单
enum Form : uint16_t {
  DW_FORM_addr = 0x01,
  DW_FORM_block2 = 0x03,
  // ... DWARF 5 新增表单
  DW_FORM_strx = 0x1a,      // 字符串索引
  DW_FORM_addrx = 0x1b,     // 地址索引
  DW_FORM_ref_sup4 = 0x1c,  // 引用补充
  DW_FORM_strp_sup = 0x1d,  // 字符串指针补充
};
```

### DWARF 5 与 DWARF 4 对比

| 特性 | DWARF 4 | DWARF 5 | 优势 |
|------|---------|---------|------|
| 字符串引用 | `DW_FORM_strp` | `DW_FORM_strx` | 共享字符串，减少冗余 |
| 地址引用 | `DW_FORM_addr` | `DW_FORM_addrx` | 统一地址表 |
| 范围列表 | `.debug_ranges` | `.debug_rnglists` | 更紧凑的编码 |
| 位置列表 | `.debug_loc` | `.debug_loclists` | 更高效的格式 |
| 行号表 | 版本 4 | 版本 5 | 更小的体积 |
| 调用信息 | 有限 | DW_TAG_call_site | 更好的内联支持 |
| 命名空间 | 基础 | 完整支持 | 更好的 C++ 支持 |

### 启用 DWARF 5

在 Clang 中使用 DWARF 5：

```bash
# 生成 DWARF 5 调试信息
clang -g -gdwarf-5 source.c -o output

# 或使用 -ggnu-pubnames 加速链接
clang -g -gdwarf-5 -ggnu-pubnames source.c -o output
```

在 LLVM 后端中：

```cpp
// 设置 DWARF 版本
TM->Options.MCOptions.DwarfVersion = 5;
```

## 源码级调试机制

LLVM 提供了完整的源码级调试支持，从前端到后端贯穿整个编译流程。

### 调试信息生成流程

```
源代码 + 调试标志 (-g)
       │
       ▼
┌──────────────────┐
│   Clang 前端     │
│  ┌────────────┐  │
│  │ 生成调试   │  │
│  │ 元数据     │  │
│  │(DI* 类)    │  │
│  └────────────┘  │
└────────┬─────────┘
         │ LLVM IR + 调试元数据
         ▼
┌──────────────────┐
│   LLVM 优化器    │
│  ┌────────────┐  │
│  │ 保留调试   │  │
│  │ 信息       │  │
│  │(DebugLoc)  │  │
│  └────────────┘  │
└────────┬─────────┘
         │ 优化后 IR + 调试元数据
         ▼
┌──────────────────┐
│   LLVM 后端      │
│  ┌────────────┐  │
│  │ 生成 DWARF │  │
│  │ 调试信息   │  │
│  │(DwarfDebug)│  │
│  └────────────┘  │
└────────┬─────────┘
         │
         ▼
    目标文件 + .debug_* 节
```

### 调试元数据

LLVM 使用专门的元数据节点来表示调试信息：

#### DICompileUnit

**位置**: `llvm/include/llvm/IR/DebugInfoMetadata.h`

```cpp
class DICompileUnit : public DIScope {
  // 源文件名
  StringRef getFilename() const;
  
  // 编译目录
  StringRef getDirectory() const;
  
  // 产生者（编译器）
  StringRef getProducer() const;
  
  // 是否优化
  bool isOptimized() const;
  
  // 调试标志
  StringRef getFlags() const;
  
  // DWARF 语言
  unsigned getSourceLanguage() const;
};
```

#### DISubprogram

```cpp
class DISubprogram : public DIScope {
  // 函数名
  StringRef getName() const;
  
  // 链接名
  StringRef getLinkageName() const;
  
  // 源文件
  DIFile *getFile() const;
  
  // 行号
  unsigned getLine() const;
  
  // 类型
  DISubroutineType *getType() const;
  
  // 是否内联
  bool isDefinition() const;
  
  // 作用域
  DIScope *getScope() const;
};
```

#### DILocation

```cpp
class DILocation : public MDNode {
  // 行号
  unsigned getLine() const;
  
  // 列号
  unsigned getColumn() const;
  
  // 作用域
  DIScope *getScope() const;
  
  // 内联位置
  DILocation *getInlinedAt() const;
};
```

#### DIVariable

```cpp
// 局部变量
class DILocalVariable : public DIVariable {
  // 变量名
  StringRef getName() const;
  
  // 参数索引
  unsigned getArg() const;
  
  // 作用域
  DIScope *getScope() const;
  
  // 源文件
  DIFile *getFile() const;
  
  // 行号
  unsigned getLine() const;
  
  // 类型
  DIType *getType() const;
};

// 全局变量
class DIGlobalVariable : public DIVariable {
  StringRef getName() const;
  StringRef getLinkageName() const;
  DIFile *getFile() const;
  unsigned getLine() const;
  DIType *getType() const;
};
```

#### DIExpression

```cpp
class DIExpression : public MDNode {
  // 表达式操作数
  iterator expr_op_begin() const;
  iterator expr_op_end() const;
  
  // 常见操作
  // DW_OP_stack_value - 值在栈顶
  // DW_OP_plus_uconst - 加常量偏移
  // DW_OP_LLVM_fragment - 片段位置
};
```

### DIBuilder

**位置**: `llvm/include/llvm/IR/DIBuilder.h`

DIBuilder 是创建调试元数据的辅助类：

```cpp
class DIBuilder {
public:
  DIBuilder(Module &M, bool AllowUnresolved = true,
            DICompileUnit *CU = nullptr);
  
  // 创建编译单元
  DICompileUnit *createCompileUnit(unsigned Language,
                                    StringRef Filename,
                                    StringRef Directory,
                                    StringRef Producer,
                                    bool isOptimized,
                                    StringRef Flags,
                                    unsigned RuntimeVersion);
  
  // 创建文件
  DIFile *createFile(StringRef Filename, StringRef Directory);
  
  // 创建函数
  DISubprogram *createFunction(DIScope *Scope,
                                StringRef Name,
                                StringRef LinkageName,
                                DIFile *File,
                                unsigned LineNo,
                                DISubroutineType *Ty,
                                bool IsLocalToUnit,
                                bool IsDefinition,
                                unsigned ScopeLine);
  
  // 创建局部变量
  DILocalVariable *createAutoVariable(DIScope *Scope,
                                       StringRef Name,
                                       DIFile *File,
                                       unsigned LineNo,
                                       DIType *Ty,
                                       bool AlwaysPreserve = false);
  
  // 创建参数
  DILocalVariable *createParameterVariable(DIScope *Scope,
                                            StringRef Name,
                                            unsigned ArgNo,
                                            DIFile *File,
                                            unsigned LineNo,
                                            DIType *Ty,
                                            bool AlwaysPreserve = false);
  
  // 插入声明标记
  void insertDeclare(Instruction *Storage,
                     DILocalVariable *Var,
                     DIExpression *Expr,
                     const DILocation *DL,
                     BasicBlock *InsertBB);
  
  // 插入调试值标记
  void insertDbgValueIntrinsic(Value *Val,
                               DILocalVariable *Var,
                               DIExpression *Expr,
                               const DILocation *DL,
                               BasicBlock *InsertBB);
  
  // 创建位置
  DILocation *createDebugLocation(unsigned Line, 
                                   unsigned Column,
                                   DIScope *Scope,
                                   DILocation *InlinedAt = nullptr);
  
  // 完成调试信息
  void finalizeSubprogram(DISubprogram *SP);
  void finalize();
};
```

### 使用示例

```cpp
// 创建调试信息
DIBuilder Builder(M);
auto *File = Builder.createFile("example.c", "/src");
auto *CU = Builder.createCompileUnit(dwarf::DW_LANG_C,
                                      "example.c",
                                      "/src",
                                      "LLVM",
                                      false,
                                      "",
                                      0);

// 创建函数类型
auto *Int32Ty = Builder.createBasicType("int", 32, 
                                         dwarf::DW_ATE_signed);
auto *FuncTy = Builder.createSubroutineType(
    Builder.getOrCreateTypeArray({Int32Ty, Int32Ty}));

// 创建函数
auto *SP = Builder.createFunction(File, "add", "add",
                                   File, 1, FuncTy,
                                   false, true, 1);

// 创建参数
auto *ParamX = Builder.createParameterVariable(
    SP, "x", 1, File, 1, Int32Ty);
auto *ParamY = Builder.createParameterVariable(
    SP, "y", 2, File, 1, Int32Ty);

// 在 IR 中插入调试信息
auto *DL = DILocation::get(Context, 2, 10, SP);
Inst->setDebugLoc(DL);

// 插入变量声明
Builder.insertDeclare(Alloca, ParamX, 
                      Builder.createExpression(),
                      DL, EntryBB);

// 完成
Builder.finalize();
```

### 调试信息传递

**DebugLoc** 是 LLVM IR 中传递调试位置的机制：

```cpp
// 每条指令都可以有调试位置
class Instruction {
  DebugLoc DebugLoc;
  
public:
  const DebugLoc &getDebugLoc() const;
  void setDebugLoc(const DebugLoc &Loc);
};

// DebugLoc 包含 DILocation
class DebugLoc {
  DebugLocMDRef NodeRef;
  
public:
  // 获取行号
  unsigned getLine() const;
  
  // 获取列号
  unsigned getCol() const;
  
  // 获取作用域
  DIScope *getScope() const;
  
  // 获取内联位置
  DebugLoc getInlinedAt() const;
};
```

### 内联函数的调试信息

LLVM 支持内联函数的调试信息，使用 `DW_AT_inline` 属性：

```
┌─────────────────────────────────────┐
│  原始函数 (foo)                     │
│  DW_AT_inline = DW_INL_inlined     │
├─────────────────────────────────────┤
│  调用点                            │
│  DW_AT_abstract_origin → foo       │
│  DW_AT_call_file                   │
│  DW_AT_call_line                   │
└─────────────────────────────────────┘
```

### 变量位置描述

使用 `DW_AT_location` 和 `DIExpression` 描述变量位置：

```cpp
// 寄存器中的变量
// DW_OP_reg0 (RAX)

// 栈上的变量
// DW_OP_fbreg -8 (帧指针偏移)

// 复合位置
// DW_OP_piece 4 DW_OP_piece 8

// 片段位置
// DW_OP_LLVM_fragment offset size
```

### Debug Records（RemoveDIs）与传统 Intrinsics 对照

依据 LLVM 官方 *Source Level Debugging with LLVM* 规范，现代 LLVM 正在将变量调试表示从“伪指令（`llvm.dbg.*` intrinsic calls）”全面迁移至**非指令形态的 Debug Records（RemoveDIs）**，从而彻底避免调试元数据干扰优化 Pass 对指令计数、基本块遍历与迭代器失效的判断：

```llvm
; 现代 Debug Record 语法（非指令，打印时比普通指令多一级缩进）
    #dbg_declare(ptr %x.addr, !12, !DIExpression(), !15)
    #dbg_value(i32 %val, !12, !DIExpression(), !16)
    #dbg_assign(i32 %val, !12, !DIExpression(), !17, ptr %x.addr, !DIExpression(), !18)

; 等价的传统 Intrinsic 语法
call void @llvm.dbg.declare(metadata ptr %x.addr, metadata !12, metadata !DIExpression()), !dbg !15
call void @llvm.dbg.value(metadata i32 %val, metadata !12, metadata !DIExpression()), !dbg !16
```

| 记录类型 | 语义与适用场景 | 与其他记录的交互规则 |
| --- | --- | --- |
| `#dbg_declare` | 描述局部变量（通常是入口块静态 `alloca`）的**固定内存地址** | 贯穿整个函数生命周期有效，CodeGen 中记录在 `MachineFunction` 侧表而不随指令流变换 |
| `#dbg_value` | 描述优化后被提升为 SSA 值（寄存器/常量）的变量在指令流某点起的新值 | **终止此前所有记录对该变量重叠位的生效状态**（当前实现通常整体终止前一条记录） |
| `#dbg_assign` | **Debug Info Assignment Tracking** 核心记录，同时绑定 SSA 值与内存地址（通过 `DIAssignID` 关联 store） | 解决“变量同时存在于栈内存与寄存器”时的优化后位置跟踪精度问题，允许在部分场景延续内存位置 |

### 变量片段（Variable Fragments）与 `DIExpression` 栈式求值

- **变量片段（Variable Fragment）**：指源变量中一段连续的比特区间（例如结构体经 SROA 标量替换拆成多个独立 SSA 值时）。通过在 `DIExpression` 末尾附加 `DW_OP_LLVM_fragment(offset_bits, size_bits)` 标记，该操作码仅编码片段归属，**不改变表达式本身的计算语义**。
- **`DIExpression` 栈式求值模型**：按**从左到右**解释——先将记录的值/地址操作数压栈，再依次执行操作码直至产出最终 DWARF 位置描述：
  - **Register / Memory Location（具体位置）**：描述变量实际存放的寄存器或内存地址，调试器不仅可读，还可以修改变量值（`#dbg_declare` 首参数必为地址，属于间接寻址）。
  - **Implicit Location（隐式位置）**：以 `DW_OP_stack_value` 结尾，仅表示经运算还原出的变量值（例如被常量折叠或强度削减后，变量本身已不占据寄存器或内存），调试器只读不可写。

### CodeGen 阶段的变量位置变换流水线

在优化代码中，IR 中的每一条 `#dbg_value` 相当于嵌入了一段微型的命令式赋值程序；CodeGen 负责将其转化为“指令地址区间 → 物理寄存器/栈槽”的映射，关键经历四个阶段：

```text
LLVM IR (#dbg_value / #dbg_declare)
   │
   ▼  1. Instruction Selection (SelectionDAG / GlobalISel)
   │     • 常量/静态栈槽直接保留；依赖计算的 SSA 值绑定到 SDNode
   │     • 若 SDNode 被融合（如乘加融合）或消除，变量位置变为不可用（undef）
   ▼  2. MIR (DBG_VALUE / DBG_VALUE_LIST / DBG_INSTR_REF)
   │     • DBG_VALUE_LIST 支持多操作数复合表达；DBG_INSTR_REF 通过指令定义点追踪值，抗调度乱序
   ▼  3. Instruction Scheduling & Register Allocation
   │     • 指令重排可能打乱源级赋值顺序；寄存器分配后虚拟寄存器映射为物理寄存器或栈溢出槽（Spill）
   ▼  4. LiveDebugValues Pass（发射前关键收口）
         • 跨拷贝与寄存器溢出传播位置；基于数据流分析为每个基本块计算并记录所有存活变量位置
         • 语义切换：经 LiveDebugValues 后，DBG_VALUE 从“源级赋值点”变为“当前基本块内的位置断言”
   │
   ▼  DWARF (.debug_loclists) / CodeView 发射
```

### 名称加速表（Name Accelerator Tables）与 CodeView 格式

1. **名称加速表为何取代 `.debug_pubnames` / `.debug_pubtypes`**：
   - 传统 `.debug_pubnames`/`.debug_pubtypes` 仅收录 `public` 符号（缺失 `static` 函数与私有类成员），且 DWARF 规范要求成员函数填入全限定签名（如 `a::b::c(int, const Foo&) const`），而调试器用户输入往往是简名 `c` 或 `b::c`，导致无法直接命中。
   - LLVM 支持发射 **DWARF 5 `.debug_names`** 及 **Apple Accelerator Tables（`.apple_names` / `.apple_types` / `.apple_namespaces` / `.apple_objc`）**，以哈希表索引非限定基名（demangled base name）并包含私有/静态实体，使 LLDB 无需全量解析所有 CU DIE 即可毫秒级定位符号。
2. **CodeView 调试格式支持（Windows / PDB）**：
   - LLVM 后端完整支持 Microsoft **CodeView** 格式（经 `lld-link` 链接生成 `.pdb`），复用了与 DWARF 相同的 IR 级 `DI*` 元数据与 `Debug Records`，仅在 CodeGen 发射层（`CodeViewDebug`）将类型图、符号记录与行号表转换为 CodeView 记录流，从而实现对 WinDbg、Visual Studio 与 Windows 版 LLDB 的原生支持。

## 代码组织与模块关系

### LLVM 编译器模块关系

```
┌─────────────────────────────────────────────────────────────┐
│                        Clang 前端                            │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐│
│  │  Lexer  │  │ Parser  │  │  Sema   │  │   CodeGen       ││
│  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      LLVM 核心 (IR)                          │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐│
│  │  Value  │  │   Type  │  │Instrumen│  │ DebugInfoMetadata││
│  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    LLVM 优化器 (Passes)                      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐│
│  │ InstCom │  │   GVN   │  │  SCCP   │  │ LoopVectorize   ││
│  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     LLVM 后端                                │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐│
│  │SelectDAG│  │RegAlloc │  │ AsmPrint│  │  DwarfDebug     ││
│  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       MC 层                                  │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐│
│  │MCInst   │  │MCStreamer│  │MCTarget │  │  MCObjectWriter ││
│  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

### 调试信息模块关系

```
┌─────────────────────────────────────────────────────────────┐
│                   调试信息生成流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Clang CodeGen ──────► DIBuilder ──────► DebugInfoMetadata │
│                              │                              │
│                              ▼                              │
│   AsmPrinter ──────► DwarfDebug ──────► DwarfCompileUnit    │
│                              │                              │
│                              ▼                              │
│   MCStreamer ◄───── DwarfUnit ──────► DIE (Debug Info Entry)│
│                              │                              │
│                              ▼                              │
│   MCObjectWriter ◄── AsmPrinter ──► .debug_* 节             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## LLVM 子项目概览

LLVM 项目是一个庞大的编译器基础设施生态系统，包含多个相互协作的子项目：

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         LLVM 项目生态系统                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │   Clang     │  │    LLD      │  │   MLIR      │  │   LLDB      │   │
│  │  (前端)     │  │  (链接器)   │  │  (多层IR)   │  │  (调试器)   │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │ compiler-rt │  │   Polly     │  │    BOLT     │  │   Flang     │   │
│  │ (运行时库)  │  │ (多面体优化)│  │(二进制优化) │  │ (Fortran)   │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │   libcxx    │  │    libc     │  │   OpenMP    │  │    LTO      │   │
│  │ (C++标准库) │  │ (C标准库)   │  │ (并行支持)  │  │ (链接时优化)│   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Clang 前端

### 概述

Clang 是 LLVM 项目的 C/C++/Objective-C 前端，负责将源代码编译为 LLVM IR。

**位置**: `clang/`

### 核心架构

```
源代码 (.c/.cpp/.m)
       │
       ▼
┌──────────────────┐
│     词法分析     │  clang/lib/Lex/
│    (Lexer)       │  - Preprocessing
│                  │  - Tokenization
└────────┬─────────┘
         │ Tokens
         ▼
┌──────────────────┐
│     语法分析     │  clang/lib/Parse/
│    (Parser)      │  - Recursive descent
│                  │  - AST 构建
└────────┬─────────┘
         │ AST
         ▼
┌──────────────────┐
│     语义分析     │  clang/lib/Sema/
│    (Sema)        │  - Type checking
│                  │  - Name resolution
│                  │  - Template instantiation
└────────┬─────────┘
         │ 注解的 AST
         ▼
┌──────────────────┐
│     代码生成     │  clang/lib/CodeGen/
│   (CodeGen)      │  - AST → LLVM IR
│                  │  - CGBuilder
└────────┬─────────┘
         │ LLVM IR
         ▼
    LLVM 优化和后端
```

### 关键模块详解

| 模块 | 位置 | 功能 | 关键文件 |
|------|------|------|----------|
| **Lex** | `clang/lib/Lex/` | 词法分析、预处理 | `Lexer.cpp`, `Preprocessor.cpp`, `HeaderSearch.cpp` |
| **Parse** | `clang/lib/Parse/` | 语法分析、AST 构建 | `Parser.cpp`, `ParseAST.cpp`, `ParseTemplate.cpp` |
| **Sema** | `clang/lib/Sema/` | 语义分析、类型检查 | `Sema.cpp`, `SemaDecl.cpp`, `SemaExpr.cpp`, `SemaTemplate.cpp` |
| **CodeGen** | `clang/lib/CodeGen/` | LLVM IR 生成 | `CodeGenModule.cpp`, `CodeGenFunction.cpp`, `CGDebugInfo.cpp` |
| **AST** | `clang/lib/AST/` | AST 节点定义和操作 | `Decl.cpp`, `Stmt.cpp`, `Type.cpp`, `Expr.cpp` |
| **Basic** | `clang/lib/Basic/` | 基础数据结构和工具 | `SourceManager.cpp`, `FileManager.cpp` |
| **Driver** | `clang/lib/Driver/` | 编译器驱动、命令行处理 | `Driver.cpp`, `ToolChains/` |
| **Frontend** | `clang/lib/Frontend/` | 前端协调 | `CompilerInstance.cpp`, `FrontendActions.cpp` |
| **Serialization** | `clang/lib/Serialization/` | AST 序列化和模块 | `ASTReader.cpp`, `ASTWriter.cpp` |

### 关键算法

- **递归下降解析**: Clang 使用递归下降解析器处理 C/C++ 的复杂语法
- **模板两阶段查找**: 实现 C++ 模板的名称查找规则
- **重载决议**: C++ 最复杂的算法之一，处理函数重载匹配
- **常量折叠和表达式求值**: 在编译时计算常量表达式

### 核心类

```cpp
// AST 节点基类
class Decl {
  // 声明节点（函数、变量、类等）
};

class Stmt {
  // 语句节点（if、for、return 等）
};

class Type {
  // 类型节点（int、struct、pointer 等）
};

class Expr : public Stmt {
  // 表达式节点（二元操作、函数调用等）
};

// 语义分析器
class Sema {
  // 类型检查
  bool CheckUnaryExprConversion(Expr *E, ...);

  // 名称查找
  LookupResult LookupName(LookupResult &R, Scope *S);

  // 模板实例化
  void InstantiateFunctionDefinition(...);
};

// 代码生成器
class CodeGenFunction {
  // 生成函数体
  void GenerateCode(CodeGenModule &CGM, ...);

  // 生成表达式
  llvm::Value *EmitExpr(const Expr *E, ...);

  // 生成语句
  void EmitStmt(const Stmt *S);
};
```

### Clang 工具

| 工具 | 功能 |
|------|------|
| `clang` | C/C++/Objective-C 编译器 |
| `clang++` | C++ 编译器 |
| `clang-cl` | MSVC 兼容编译器 |
| `clang-format` | 代码格式化工具 |
| `clang-tidy` | 代码检查和修复工具 |
| `clang-query` | AST 查询工具 |
| `clangd` | 语言服务器 |

## LLD 链接器

### 概述

LLD 是 LLVM 项目的链接器，支持多种目标格式。

**位置**: `lld/`

### 支持的格式

| 格式 | 目录 | 说明 | 关键文件 |
|------|------|------|----------|
| **ELF** | `lld/ELF/` | Linux/Unix 目标格式 | `Writer.cpp`, `SymbolTable.cpp`, `ICF.cpp`, `Relocations.cpp` |
| **COFF** | `lld/COFF/` | Windows PE/COFF 格式 | `Writer.cpp`, `PDB.cpp`, `DLL.cpp` |
| **MachO** | `lld/MachO/` | macOS/iOS 目标格式 | `Writer.cpp`, `ExportTrie.cpp`, `ObjC.cpp` |
| **Wasm** | `lld/Wasm/` | WebAssembly 格式 | `Writer.cpp`, `InputFiles.cpp` |

**ELF 链接器关键源文件**:

| 文件 | 功能 |
|------|------|
| `Writer.cpp` | 输出文件生成、节布局 |
| `SymbolTable.cpp` | 符号表管理和解析 |
| `InputFiles.cpp` | 输入目标文件处理 |
| `Relocations.cpp` | 重定位计算 |
| `ICF.cpp` | 相同代码折叠优化 |
| `LinkerScript.cpp` | 链接脚本解析 |
| `MarkLive.cpp` | 垃圾回收（`--gc-sections`） |
| `Thunks.cpp` | Thunk 生成（长跳转） |
| `CallGraphSort.cpp` | 调用图排序优化 |

**Common 通用组件**:
- `CommonLinkerContext.cpp` - 链接上下文
- `Parallel.cpp` - 并行处理支持
- `DWARF.cpp` - DWARF 调试信息处理

### 链接流程

```
目标文件 (.o/.obj)
       │
       ▼
┌──────────────────┐
│     解析         │  读取目标文件
│   (Parsing)      │  解析符号、节、重定位
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     符号解析     │  解析符号引用
│ (Symbol Resolve) │  处理弱符号、COMMON
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     布局         │  确定节的地址
│   (Layout)       │  对齐、填充
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     重定位       │  解析重定位
│ (Relocations)    │  计算最终地址
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     写入         │  生成输出文件
│   (Writing)      │  写入头、节、符号表
└────────┬─────────┘
         │
         ▼
    可执行文件/共享库
```

### 关键特性

- **链接时优化 (LTO)**: 与 LLVM 集成进行跨模块优化（FullLTO 与 ThinLTO 均支持跨翻译单元内联并保留 DWARF 5 `DW_TAG_inlined_subroutine` 与 `DW_OP_stack_value` 隐式位置表达）
- **增量链接**: 支持快速增量构建
- **响应文件**: 支持长命令行
- **脚本**: 支持链接器脚本（如嵌入式场景将 `.data` 的运行地址 RAM VMA `0x20000000` 与加载地址 Flash LMA `0x0800xxxx` 分离）

### LLD 链接机制与底层实证（基于 LLVM 23 实测）

| 机制 | 核心行为与实测结论 |
| --- | --- |
| **节到段映射与 `.bss`** | 按权限聚类进独立 `PT_LOAD` 段（`R E` 代码段与 `RW` 数据段）；`.bss` 在 `RW` 段中表现为 `FileSiz < MemSiz`，磁盘零占用 |
| **强/弱符号与归档顺序** | 强符号（`T`）静默覆盖弱符号（`W`），双强符号报 `duplicate symbol`；**与传统 GNU `ld` 单向扫描不同，LLD 默认全局记录归档符号表**，单 `.a` 排在 `.o` 前也能解析（跨库向后引用建议开 `--warn-backrefs` 检查） |
| **重定位修补与 GOT 松弛** | 静态调用 `e8 00 00 00 00`（`R_X86_64_PLT32`）按 `PC + 5 + disp32 == Target` 精确回填；对同模块全局符号，LLD 会将 `R_X86_64_REX_GOTPCRELX` 的 `movq (%rip), %rax` 直接**松弛优化（Relaxation）**为 `leaq (%rip), %rax`，省去一次内存访存 |
| **PIC 绑定与符号可见性** | `-z lazy` 生成 `.plt` 与 `R_X86_64_JUMP_SLOT`；`-z now` 置 `BIND_NOW`/`DF_1_NOW` 立即绑定；共享库开启 `-fvisibility=hidden` 可将内部函数移出 `.dynsym` 并**彻底消除内部 `@plt` 间接跳转** |
| **构造优先级与二进制瘦身** | `constructor(101/200)` 生成 `.init_array.101`/`.200` 并按序合并至 `.init_array`；配合 `-ffunction-sections -fdata-sections`，`--gc-sections` 裁剪死函数，`--icf=all` 将同构函数折叠至同一代码地址 |
| **三平台 ABI 与 TLS 模型** | System V（6 整型 + `xmm0..3`）、Win64（4 统一槽 + 32B Shadow Space，超槽浮点全压栈）、ARMv7-M（`r0–r3` + `s0–s3`，`-fropi -frwpi` 支持 PC 相对与 `r9` SBREL）；TLS 寻址开销按 `local-exec`（`%fs:@TPOFF`）< `initial-exec`（`@GOTTPOFF(%rip)`）< `global-dynamic`（`@TLSGD + __tls_get_addr@PLT`）递增 |

**关键实测字节码与汇编对照**：

```text
; 1) 静态重定位修补 + LLD GOT 松弛优化（链接前 caller.o -> 链接后 a3.elf）
1:      48 8b 05 00 00 00 00  movq (%rip), %rax          [R_X86_64_REX_GOTPCRELX ext_val-0x4]
2011d1: 48 8d 05 38 20 00 00  leaq 0x2038(%rip), %rax    # LLD 将 movq 松弛为 leaq，省去一次 GOT 访存

d:      e8 00 00 00 00        callq 0x12                 [R_X86_64_PLT32 callee-0x4]
2011dd: e8 1e 00 00 00        callq 0x201200 <callee>    # 精确校验：0x2011dd + 5 + 0x1e == 0x201200
```

```asm
; 2) TLS 三种寻址模型实测汇编对照（extern __thread int g_tls_var）
; local-exec（主程序静态链接，最快：单条段寄存器偏移）
movl    %fs:g_tls_var@TPOFF, %eax

; initial-exec（启动即加载的共享库：一次 GOT 间接寻址）
movq    g_tls_var@GOTTPOFF(%rip), %rax
movl    %fs:(%rax), %eax

; global-dynamic（dlopen 动态库，最通用也最慢：完整函数调用）
leaq    g_tls_var@TLSGD(%rip), %rdi
callq   __tls_get_addr@PLT
movl    (%rax), %eax
```

> **LTO 内联帧消失避坑提示**：在 FullLTO 跨模块内联实测中，若被内联的短函数没有外部可观测副作用，后续 `IndVarSimplify` + `LoopDeletion` 可能把整个循环折叠为闭式代数公式，导致目标指令与 DWARF 中的 `DW_TAG_inlined_subroutine` 一并消失。
- **符号版本控制**: 支持 GNU 和 Sun 风格

### ICF 相同代码折叠算法

ICF（Identical Code Folding）是 LLD 的重要优化，用于合并相同的代码以减小二进制体积：

```
1. 哈希分组
   └─ 使用节区内容的哈希值进行初步分组

2. 内容比较
   └─ 比较节区数据和重定位信息

3. 迭代细化
   └─ 根据重定位目标的分组不断细化等价类
   └─ 直到等价类不再变化（不动点）

4. 合并
   └─ 将相同内容的节区合并，只保留一份
```

**并行处理**: LLD 广泛使用并行算法加速链接过程（`lld/Common/Parallel.cpp`）

### 核心类

```cpp
// ELF 链接器
class Writer {
  // 写入 ELF 文件
  void write();

  // 布局节
  void assignAddresses();

  // 解析重定位
  void scanRelocations();
};

// 符号表
class SymbolTable {
  // 添加符号
  void addFile(ObjectFile *File);

  // 查找符号
  Symbol *find(StringRef Name);

  // 解析符号
  void resolve();
};

// 输入节
class InputSection {
  // 节数据
  ArrayRef<uint8_t> Data;

  // 重定位
  ArrayRef<RelTy> Relocations;

  // 输出节
  OutputSection *OutSec;
};
```

## MLIR 多层次中间表示

### 概述

MLIR (Multi-Level Intermediate Representation) 是 LLVM 的子项目，提供多层次 IR 的基础设施。

**位置**: `mlir/`

### 设计理念

传统的编译器通常使用单一层次的 IR，而 MLIR 支持多个抽象层次的 IR 共存：

```
┌─────────────────────────────────────────────────────────────┐
│                    MLIR 多层次 IR                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  高层次                                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  TensorFlow Graph / Affine Loop Nest                │   │
│  │  - 高级语义                                         │   │
│  │  - 领域特定优化                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                         ↓  lowering                         │
│  中层次                                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Loop / Vector / MemRef                             │   │
│  │  - 循环优化                                         │   │
│  │  - 向量化                                           │   │
│  └─────────────────────────────────────────────────────┘   │
│                         ↓  lowering                         │
│  低层次                                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  LLVM Dialect / Standard Dialect                    │   │
│  │  - 接近硬件                                         │   │
│  │  - 可转换为 LLVM IR                                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 核心概念

| 概念 | 说明 |
|------|------|
| **Dialect** | 方言，定义一组操作和类型 |
| **Operation** | 操作，IR 的基本节点 |
| **Value** | 操作产生的结果（SSA 值） |
| **Type** | 类型系统 |
| **Attribute** | 属性，编译时常量 |
| **Block** | 基本块，操作的序列 |
| **Region** | 区域，Block 的集合（支持嵌套） |

### 源码组织

**MLIR 核心 IR 实现** (`mlir/lib/IR/`):

| 文件 | 功能 |
|------|------|
| `Operation.cpp` | 操作（指令）抽象 |
| `Block.cpp` | 基本块 |
| `Region.cpp` | 区域（支持嵌套） |
| `MLIRContext.cpp` | 全局上下文 |
| `Types.cpp` | 类型系统 |
| `Attributes.cpp` | 属性系统 |
| `AffineMap.cpp` | 仿射映射（多面体优化基础） |

**主要 Dialect** (`mlir/lib/Dialect/`):

| Dialect | 功能 |
|---------|------|
| `Affine/` | 仿射循环方言 |
| `LLVMIR/` | LLVM IR 方言 |
| `Func/` | 函数方言 |
| `MemRef/` | 内存引用方言 |
| `Tensor/` | 张量方言 |
| `SCF/` | 结构化控制流方言 |
| `Linalg/` | 线性代数方言 |
| `GPU/` | GPU 方言 |
| `Arith/` | 算术方言 |

**其他关键目录**:
- `mlir/lib/Transforms/` - 变换 Pass
- `mlir/lib/Conversion/` - 方言间转换
- `mlir/lib/Pass/` - Pass 基础设施

### 核心设计理念

- **可扩展性**: 支持自定义操作、类型、属性
- **多层次**: 从高层抽象到底层硬件的多级表示
- **方言系统**: 不同抽象层次使用不同方言
- **可组合性**: 支持操作的嵌套和组合

### Dialect 示例

```mlir
// Affine 方言（循环优化）
func @matmul(%A: memref<?x?xf32>, %B: memref<?x?xf32>, %C: memref<?x?xf32>) {
  affine.for %i = 0 to %M {
    affine.for %j = 0 to %N {
      affine.for %k = 0 to %K {
        %a = affine.load %A[%i, %k] : memref<?x?xf32>
        %b = affine.load %B[%k, %j] : memref<?x?xf32>
        %c = affine.load %C[%i, %j] : memref<?x?xf32>
        %prod = arith.mulf %a, %b : f32
        %sum = arith.addf %c, %prod : f32
        affine.store %sum, %C[%i, %j] : memref<?x?xf32>
      }
    }
  }
  return
}

// LLVM 方言（底层）
func @add(%a: i32, %b: i32) -> i32 {
  %c = llvm.add %a, %b : i32
  llvm.return %c : i32
}
```

### 核心类

```cpp
// MLIR 上下文
class MLIRContext {
  // 注册方言
  void loadDialect<DialectT>();

  // 获取方言
  Dialect *getLoadedDialect(StringRef name);
};

// 操作
class Operation {
  // 操作名
  OperationName getName();

  // 操作数
  OperandRange getOperands();

  // 结果
  ResultRange getResults();

  // 属性
  DictionaryAttr getAttrs();

  // 区域
  RegionRange getRegions();
};

// 方言
class Dialect {
  // 方言名
  StringRef getNamespace();

  // 注册操作
  void registerOperations();

  // 注册类型
  void registerTypes();
};

// Pass
class Pass {
  // 运行 Pass
  virtual void runOnOperation() = 0;
};
```

### MLIR 工具

| 工具 | 功能 |
|------|------|
| `mlir-opt` | MLIR 优化工具 |
| `mlir-translate` | MLIR 转换工具 |
| `mlir-tblgen` | MLIR 表生成器 |
| `mlir-pdll` | MLIR 模式定义语言 |

## Compiler-RT 运行时库

### 概述

Compiler-RT 提供编译器生成的底层运行时支持。

**位置**: `compiler-rt/`

### 主要组件

| 组件 | 功能 |
|------|------|
| **builtins** | 底层运算（如 64 位除法） |
| **asan** | AddressSanitizer（内存错误检测） |
| **msan** | MemorySanitizer（未初始化内存检测） |
| **tsan** | ThreadSanitizer（数据竞争检测） |
| **ubsan** | UndefinedBehaviorSanitizer（未定义行为检测） |
| **hwasan** | Hardware-assisted AddressSanitizer |
| **cfi** | Control Flow Integrity |
| **xray** | XRay 动态分析 |
| **profile** | 性能分析支持 |
| **fuzzer** | LibFuzzer 模糊测试 |
| **safestack** | SafeStack 安全栈 |
| **scudo** | Scudo 分配器 |

### Sanitizer 工作原理

#### AddressSanitizer (ASan)

> **机制勘误说明**：ASan 在访存热路径（fast path）**不会**每次都调用运行时函数检查，而是直接内联影子内存（Shadow Memory）位运算（每 8 字节应用内存映射到 1 字节影子内存：`shadow = (addr >> 3) + ShadowOffset`，IR 中表现为 `lshr i64 %addr, 3`）；仅当影子字节非 0（越界/释放后使用）的慢路径才跳转调用 `@__asan_report_storeN` / `@__asan_report_loadN`。

```c
// 原始代码
int buffer[10];
buffer[10] = 42;  // 越界访问

// ASan 内联影子检查逻辑（热路径无函数调用）
uintptr_t addr = (uintptr_t)&buffer[10];
int8_t shadow = *(int8_t *)((addr >> 3) + SHADOW_OFFSET);
if (shadow != 0 && (int8_t)((addr & 7) + 3) >= shadow) {
  __asan_report_store4(addr); // 仅异常慢路径进入运行时
}
buffer[10] = 42;
```

#### ThreadSanitizer (TSan) / UBSan / MemorySanitizer (MSan)

```c
// TSan：每次读写插桩记录访问向量时钟以检测数据竞争
__tsan_write4(&x);
__tsan_read4(&x);

// UBSan：在可能溢出的算术运算后插入慢路径报告钩子
// IR 中出现 @__ubsan_handle_add_overflow

// MSan：通过异或影子偏移（x86_64 实测 xor i64 %addr, 87960930222080）追踪未初始化比特，
// 读取脏影子时跳转调用 @__msan_warning_noreturn()
```

#### PGO、AutoFDO 与源码级覆盖率（`llvm-cov`）

- **Instrumentation PGO**：`-fprofile-instr-generate` 运行采集 `.profraw` → `llvm-profdata merge` 合并为 `.profdata` → `-fprofile-instr-use` 重编译，IR 自动挂载 `!prof !"branch_weights"` 引导热/冷基本块布局与内联。
- **Sample PGO（AutoFDO）**：编译加 `-fdebug-info-for-profiling` 在 `.debug_line` 中为同行多分支生成非零 `Discriminator`（如三元表达式），防止采样计数错误归因。
- **源码级覆盖率**：`-fprofile-instr-generate -fcoverage-mapping` + `llvm-cov report/show` 可同时输出 Region / Function / Line / Branch 四维精准覆盖率。
- **BOLT 准备与内联符号化**：链接加 `ld.lld --emit-relocs` 保留 `.rela.text` 供 `llvm-bolt` 消费；采样地址配合 `llvm-symbolizer --inlines` 可从单一 PC 还原多层内联调用栈。

### 核心实现

```cpp
// ASan 运行时
namespace __asan {

// 初始化
void AsanInit() {
  // 初始化影子内存
  // 设置拦截器
}

// 报告错误
void __asan_report_error(void *pc, void *bp, void *sp,
                         uptr addr, bool is_write, uptr access_size) {
  // 打印错误信息
  // 打印栈回溯
  // 终止程序
}

// 影子内存操作
bool __asan_address_is_poisoned(void *addr) {
  // 检查影子内存
}

}  // namespace __asan
```

### 源码组织

**Sanitizer 实现** (`compiler-rt/lib/`):

| 目录 | 功能 | 关键文件 |
|------|------|----------|
| `asan/` | AddressSanitizer | `asan_allocator.cpp`, `asan_interceptors.cpp`, `asan_poisoning.cpp`, `asan_report.cpp`, `asan_mapping.h` |
| `msan/` | MemorySanitizer | 未初始化内存检测 |
| `tsan/` | ThreadSanitizer | 数据竞争检测 |
| `ubsan/` | UndefinedBehaviorSanitizer | 未定义行为检测 |
| `hwasan/` | HWAddressSanitizer | 硬件辅助 ASan |
| `lsan/` | LeakSanitizer | 内存泄漏检测 |
| `cfi/` | Control Flow Integrity | 控制流完整性 |
| `safestack/` | SafeStack | 栈安全 |

**共享基础设施** (`sanitizer_common/`):
- 内存分配器
- 栈回溯
- 符号化
- 拦截器框架

**其他运行时**:

| 目录 | 功能 |
|------|------|
| `builtins/` | 编译器内建函数（浮点/整数运算） |
| `profile/` | 性能分析（InstrProfiling） |
| `fuzzer/` | LibFuzzer 覆盖率引导模糊测试 |
| `xray/` | XRay 动态追踪 |
| `orc/` | ORC JIT 运行时 |
| `gwp_asan/` | GWP-ASan 采样式内存错误检测 |

### ASan 内存布局

- **影子内存**: 每 8 字节应用内存对应 1 字节影子内存
- **红区（Redzone）**: 检测越界访问
- **ChunkHeader**: 记录分配信息

**工作原理**:
1. 编译器插桩（编译时）
2. 运行时拦截内存操作
3. 检查影子内存验证访问合法性
4. 报告违规

## BOLT 二进制优化

### 概述

BOLT (Binary Optimization and Layout Tool) 是 LLVM 的二进制优化工具，可以直接优化已编译的可执行文件。

**位置**: `bolt/`

### 工作原理

```
┌─────────────────────────────────────────────────────────────┐
│                      BOLT 优化流程                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  输入: 已编译的二进制文件                                    │
│         │                                                   │
│         ▼                                                   │
│  ┌──────────────────┐                                       │
│  │   反汇编         │  解析二进制，构建 CFG                 │
│  └────────┬─────────┘                                       │
│           │                                                 │
│           ▼                                                 │
│  ┌──────────────────┐                                       │
│  │   分析           │  Profile 分析、热点识别               │
│  └────────┬─────────┘                                       │
│           │                                                 │
│           ▼                                                 │
│  ┌──────────────────┐                                       │
│  │   优化           │  代码布局、热冷分离、ICF             │
│  └────────┬─────────┘                                       │
│           │                                                 │
│           ▼                                                 │
│  ┌──────────────────┐                                       │
│  │   重写           │  生成优化后的二进制                   │
│  └────────┬─────────┘                                       │
│           │                                                 │
│           ▼                                                 │
│  输出: 优化后的二进制文件                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 主要优化

| 优化 | 说明 | 源文件 |
|------|------|--------|
| **代码布局优化** | 重新排列函数和代码块，提高缓存局部性 | `ReorderFunctions.cpp` |
| **基本块重排序** | 基于执行频率聚类基本块 | `ReorderAlgorithm.cpp` |
| **热冷分离** | 将热代码和冷代码分离到不同区域 | `SplitFunctions.cpp` |
| **ICF** | Identical Code Folding，合并相同代码 | `IdenticalCodeFolding.cpp` |
| **插桩** | 收集运行时执行信息 | `Instrumentation.cpp` |
| **间接调用提升** | 间接调用转直接调用 | `IndirectCallPromotion.cpp` |
| **尾部复制** | 尾部复制优化 | `TailDuplication.cpp` |
| **栈帧优化** | 栈帧布局优化 | `FrameOptimizer.cpp` |

### 关键算法

**基本块重排序**:
- 基于执行频率将基本块聚类
- 使用算法（如 Pettis-Hansen、ext-tsp）优化代码布局
- 最大化指令缓存命中率

**函数拆分**:
- 将函数分为热点部分和冷点部分
- 减少代码体积，提高指令缓存利用率

### 源码组织

**核心数据结构** (`bolt/lib/Core/`):

| 文件 | 功能 |
|------|------|
| `BinaryFunction.cpp` | 二进制函数表示 |
| `BinaryBasicBlock.cpp` | 基本块表示 |
| `BinaryContext.cpp` | 全局上下文 |
| `BinarySection.cpp` | 节区表示 |
| `JumpTable.cpp` | 跳转表处理 |
| `MCPlusBuilder.cpp` | 指令构建器 |
| `CallGraph.cpp` | 调用图 |

**优化 Pass** (`bolt/lib/Passes/`):
- `SplitFunctions.cpp` - 函数拆分
- `ReorderFunctions.cpp` - 函数重排序
- `ReorderAlgorithm.cpp` - 基本块重排序算法
- `Instrumentation.cpp` - 插桩
- `IndirectCallPromotion.cpp` - 间接调用提升
- `IdenticalCodeFolding.cpp` - 相同代码折叠
- `CacheMetrics.cpp` - 缓存性能分析
- `FrameOptimizer.cpp` - 栈帧优化
- `TailDuplication.cpp` - 尾部复制

### 使用方式

```bash
# 生成 profile
perf record -F 99 -a -g -- ./my_program

# 运行 BOLT 优化
llvm-bolt ./my_program -data=perf.data -o ./my_program.bolt \
  -reorder-blocks=ext-tsp -reorder-functions=cdsort \
  -split-functions -split-all-cold

# 运行优化后的程序
./my_program.bolt
```

### 核心类

```cpp
// 二进制函数
class BinaryFunction {
  // 函数名
  StringRef getName();

  // 基本块
  ArrayRef<BinaryBasicBlock*> getBasicBlocks();

  // CFG
  BinaryBasicBlock *getEntryBlock();

  // 优化
  void optimize();
};

// 二进制上下文
class BinaryContext {
  // 所有函数
  BinaryFunction *getBinaryFunction(StringRef Name);

  // Profile 数据
  ProfileData &getProfileData();
};

// 重写实例
class BinaryEmitter {
  // 发射优化后的代码
  void emitFunction(BinaryFunction *BF);
};
```

## Polly 多面体优化

### 概述

Polly 是 LLVM 的多面体优化框架，用于循环嵌套的高级优化。

**位置**: `polly/`

### 多面体模型

多面体优化使用数学模型表示循环嵌套：

```c
// 原始代码
for (i = 0; i < N; i++)
  for (j = 0; j < M; j++)
    A[i][j] = A[i-1][j] + A[i][j-1];

// 多面体表示
// 迭代域: { [i,j] : 0 <= i < N && 0 <= j < M }
// 访问函数: A[i,j] -> { read: [i,j]; write: [i,j] }
// 依赖关系: RAW: [i,j] -> [i+1,j], WAR: [i,j] -> [i,j+1]
```

### 优化类型

| 优化 | 说明 |
|------|------|
| **循环交换** | 交换循环顺序，改善数据局部性 |
| **循环融合** | 合并可融合的循环 |
| **循环分块** | 将大循环分成小块，适配缓存 |
| **循环并行化** | 检测并行机会 |
| **依赖分析** | 精确的依赖分析 |

### 源码组织

**分析** (`polly/lib/Analysis/`):

| 文件 | 功能 |
|------|------|
| `ScopDetection.cpp` | SCoP（静态控制部分）检测 |
| `ScopInfo.cpp` | SCoP 信息收集 |
| `DependenceInfo.cpp` | 数据依赖分析（使用 ISL） |

**变换** (`polly/lib/Transform/`):

| 文件 | 功能 |
|------|------|
| `ScheduleOptimizer.cpp` | 调度优化（Pluto 算法） |
| `Canonicalization.cpp` | 规范化 |
| `DeadCodeElimination.cpp` | 死代码消除 |
| `DeLICM.cpp` | 循环不变量外提 |
| `FlattenSchedule.cpp` | 调度扁平化 |
| `MatmulOptimizer.cpp` | 矩阵乘法优化 |
| `ZoneAlgo.cpp` | 区域算法 |

**其他目录**:
- `polly/lib/CodeGen/` - 多面体代码生成
- `polly/lib/Exchange/` - 数据交换格式（JSON）

### 关键算法

**多面体模型**:
- 使用 ISL（Integer Set Library）表示迭代空间
- SCoP（Static Control Part）：静态控制部分
- 依赖分析：RAW、WAR、WAW、RED（归约依赖）

**Pluto 调度算法**:
- 最大化并行性
- 最大化可平铺性
- 最小化数据依赖距离

**优化目标**:
- 循环并行化
- 缓存局部性优化
- 向量化驱动
- 软件流水线

### 使用方式

```bash
# 使用 Polly 优化
clang -O3 -mllvm -polly -mllvm -polly-vectorizer=stripmine \
  -mllvm -polly-tiling input.c -o output
```

## OpenMP 支持

### 概述

LLVM 提供完整的 OpenMP 支持，包括前端、运行时和后端。

**位置**: `openmp/`

### 组件

| 组件 | 位置 | 功能 |
|------|------|------|
| **Runtime** | `openmp/runtime/` | OpenMP 运行时库 |
| **Frontend** | `clang/lib/CodeGen/CGOpenMP*` | 前端支持 |
| **Backend** | `llvm/lib/Transforms/IPO/OpenMPOpt*` | 后端优化 |

### OpenMP 代码生成

```c
// OpenMP 源代码
#pragma omp parallel for
for (int i = 0; i < N; i++) {
  A[i] = B[i] + C[i];
}

// 生成的代码（简化）
void .omp_outlined(int *tid, int *nthreads, int *N) {
  int lower, upper;
  __kmpc_for_static_init_4(..., &lower, &upper, ...);
  for (int i = lower; i <= upper; i++) {
    A[i] = B[i] + C[i];
  }
  __kmpc_for_static_fini(...);
}

// 调用运行时
__kmpc_fork_call(..., .omp_outlined, ...);
```

### 运行时函数

| 函数 | 功能 |
|------|------|
| `__kmpc_fork_call` | 创建线程团队 |
| `__kmpc_for_static_init_*` | 初始化静态循环调度 |
| `__kmpc_barrier` | 屏障同步 |
| `__kmpc_critical` | 临界区 |
| `__kmpc_atomic_*` | 原子操作 |

### 运行时源码组织

**OpenMP 运行时** (`openmp/runtime/src/`):

| 文件 | 功能 |
|------|------|
| `kmp.h` | 主头文件 |
| `kmp_runtime.cpp` | 运行时核心 |
| `kmp_alloc.cpp` | 内存分配 |
| `kmp_barrier.cpp` | 屏障同步 |
| `kmp_dispatch.cpp` | 工作分配 |
| `kmp_tasking.cpp` | 任务管理 |
| `kmp_affinity.cpp` | CPU 亲和性 |
| `kmp_atomic.cpp` | 原子操作 |
| `kmp_cancel.cpp` | 取消支持 |

**其他目录**:
- `openmp/libompd/` - 调试支持
- `openmp/libomptarget/` - 设备（GPU）支持
- `openmp/runtime/src/` - 运行时库（libomp）

### 关键功能

- 线程创建和管理
- 工作共享（worksharing）
- 同步原语（barrier、critical、atomic）
- 任务并行
- CPU 亲和性和 NUMA 支持
- 内存分配

## 其他重要组件

### libcxx - C++ 标准库

**位置**: `libcxx/`

LLVM 的 C++ 标准库实现，包括：
- 容器（vector, map, set 等）
- 算法（sort, find 等）
- 字符串（string）
- 线程支持
- 原子操作

**源码组织**:

| 目录 | 功能 |
|------|------|
| `include/` | 头文件（大量模板实现） |
| `src/` | 非模板实现 |
| `modules/` | C++20 模块支持 |
| `test/` | 测试套件 |

**src 关键文件**:
- `locale.cpp` - 本地化支持
- `iostream.cpp` - I/O 流
- `string.cpp` - 字符串
- `regex.cpp` - 正则表达式
- `thread.cpp` - 线程
- `mutex.cpp` - 互斥锁
- `filesystem/` - 文件系统
- `debugging/` - 调试支持
- `ryu/` - 浮点数转换算法

**特点**:
- 高度优化的模板实现
- 支持多种硬化模式（none/fast/extensive/debug）
- 完整支持 C++11/14/17/20/23 标准

### libc - C 标准库

**位置**: `libc/`

LLVM 的 C 标准库实现，纯 C 实现，专注于：
- 清晰的实现
- 良好的测试覆盖
- 可移植性

**源码组织** (`libc/src/`):

| 目录 | 功能 |
|------|------|
| `math/` | 数学函数 |
| `string/` | 字符串操作 |
| `stdio/` | 标准 I/O |
| `stdlib/` | 标准工具 |
| `pthread/` | POSIX 线程 |
| `signal/` | 信号处理 |
| `errno/` | 错误处理 |

**其他目录**:
- `include/` - 内部头文件
- `config/` - 目标平台配置
- `startup/` - 启动代码
- `fuzzing/` - 模糊测试

**特点**:
- 纯 C 实现，无外部依赖
- 使用 TableGen 风格的配置系统
- 针对性能和安全性优化

### Flang - Fortran 前端

**位置**: `flang/`

LLVM 的 Fortran 前端，支持 Fortran 2018 标准。

**源码组织** (`flang/lib/`):

| 目录 | 功能 |
|------|------|
| `Parser/` | 语法分析 |
| `Semantics/` | 语义分析 |
| `Optimizer/` | FIR 优化 |
| `Lower/` | 解析树降低到 FIR |

**编译流程**:
```
1. Prescan/Preprocess - 预处理，生成 "cooked" 字符流
2. Parsing - 生成解析树
3. Semantic Processing - 语义分析，构建符号表
4. Lowering - 将解析树转换为 FIR（MLIR 方言）
5. Transformation Passes - 优化 FIR
6. LLVM IR 生成 - 转换为 LLVM IR
7. 代码生成和链接 - 生成目标代码
```

**Parser 关键文件**:
- `parsing.cpp` - 解析入口
- `prescan.cpp` - 预扫描和预处理
- `Fortran-parsers.cpp` - Fortran 语法规则
- `expr-parsers.cpp` - 表达式解析
- `openmp-parsers.cpp` - OpenMP 指令解析

**Semantics 关键文件**:
- `semantics.cpp` - 语义分析入口
- `resolve-names.cpp` - 名称解析
- `expression.cpp` - 表达式求值
- `symbol.cpp` - 符号表管理
- `mod-file.cpp` - 模块文件处理

**Optimizer**:
- `Dialect/` - FIR（Fortran IR）方言定义
- `Transforms/` - FIR 优化变换
- `HLFIR/` - 高层 FIR

### LTO - 链接时优化

**位置**: `llvm/lib/LTO/`

跨模块优化，在链接时进行全局优化。

### ORC - JIT 编译框架

**位置**: `llvm/lib/ExecutionEngine/Orc/`

LLVM 的 JIT 编译框架，支持：
- 延迟编译
- 模块热替换
- 并发编译

### runtimes - 运行时构建

**位置**: `runtimes/`

统一构建所有运行时库（compiler-rt、libcxx、libcxxabi、libunwind 等）。

### llvm-libgcc - GCC 兼容库

**位置**: `llvm-libgcc/`

提供与 GCC libgcc 兼容的库，用于在需要 libgcc 的环境中替代。

## 子项目关系图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        LLVM 项目组件关系                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────┐     ┌─────────┐     ┌─────────┐                          │
│   │  Clang  │────▶│   LLVM  │◄────│  Flang  │                          │
│   │ (C/C++) │     │  Core   │     │(Fortran)│                          │
│   └────┬────┘     └────┬────┘     └────┬────┘                          │
│        │               │               │                                │
│        ▼               ▼               ▼                                │
│   ┌─────────┐     ┌─────────┐     ┌─────────┐                          │
│   │   LLD   │     │   LLD   │     │   LLD   │                          │
│   │ (ELF)   │     │ (COFF)  │     │(MachO)  │                          │
│   └─────────┘     └─────────┘     └─────────┘                          │
│        │               │               │                                │
│        └───────────────┼───────────────┘                                │
│                        ▼                                                │
│                 ┌─────────────┐                                         │
│                 │ 可执行文件  │                                         │
│                 └──────┬──────┘                                         │
│                        │                                                │
│        ┌───────────────┼───────────────┐                                │
│        ▼               ▼               ▼                                │
│   ┌─────────┐     ┌─────────┐     ┌─────────┐                          │
│   │   LLDB  │     │  BOLT   │     │  Polly  │                          │
│   │(调试器) │     │(二进制  │     │(多面体) │                          │
│   │         │     │ 优化)   │     │         │                          │
│   └─────────┘     └─────────┘     └─────────┘                          │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                      运行时库                                    │   │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐          │   │
│   │  │libcxx   │  │  libc   │  │compiler-rt│ │ OpenMP  │          │   │
│   │  │(C++ 库) │  │ (C 库)  │  │(运行时库)│ │(并行库) │          │   │
│   │  └─────────┘  └─────────┘  └─────────┘  └─────────┘          │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                        MLIR                                     │   │
│   │   多层次 IR 基础设施，可集成到任何组件                          │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 子项目总结

| 子项目 | 功能 | 核心技术 | 关键源文件 |
|--------|------|----------|------------|
| **Clang** | C/C++/ObjC 前端 | 递归下降解析、语义分析、代码生成 | `clang/lib/{Lex,Parse,Sema,CodeGen}/` |
| **LLD** | 链接器 | ICF、并行链接、多格式支持 | `lld/ELF/ICF.cpp`, `lld/Common/Parallel.cpp` |
| **MLIR** | 中间表示框架 | 可扩展 IR、方言系统、多面体优化基础 | `mlir/lib/IR/Operation.cpp`, `mlir/lib/Dialect/` |
| **Flang** | Fortran 前端 | 解析器组合子、MLIR 方言（FIR） | `flang/lib/Parser/`, `flang/lib/Optimizer/` |
| **BOLT** | 二进制优化 | 热点分离、代码布局优化、CFG 重建 | `bolt/lib/Core/`, `bolt/lib/Passes/` |
| **Polly** | 多面体优化 | ISL、Pluto 算法、循环变换 | `polly/lib/Analysis/`, `polly/lib/Transform/` |
| **compiler-rt** | 运行时库 | Sanitizer、内建函数、性能分析 | `compiler-rt/lib/asan/`, `compiler-rt/lib/builtins/` |
| **libcxx** | C++ 标准库 | 模板元编程、硬化模式 | `libcxx/include/`, `libcxx/src/` |
| **libc** | C 标准库 | 纯 C 实现、TableGen 配置 | `libc/src/{math,string,stdio}/` |
| **OpenMP** | 并行运行时 | 线程管理、工作分配、同步 | `openmp/runtime/src/kmp_runtime.cpp` |

## 代码正确性验证概述

### 为什么需要验证不同优化等级

编译器优化可能会引入以下问题：

1. **功能错误**: 优化改变了程序的语义行为
2. **调试信息丢失**: 优化导致调试信息不准确或缺失
3. **未定义行为暴露**: 优化可能暴露源代码中的未定义行为
4. **性能回归**: 某些优化可能导致性能下降

### 验证的层次

```
┌─────────────────────────────────────────────────────────────┐
│                    验证层次金字塔                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    ┌─────────────┐                          │
│                    │  单元测试   │  ← 验证单个函数/模块     │
│                    └─────────────┘                          │
│                  ┌─────────────────┐                        │
│                  │   集成测试      │  ← 验证模块间交互      │
│                  └─────────────────┘                        │
│              ┌─────────────────────┐                        │
│              │    系统测试         │  ← 验证完整程序        │
│              └─────────────────────┘                        │
│          ┌─────────────────────────┐                        │
│          │   回归测试              │  ← 防止修复后再次出现  │
│          └─────────────────────────┘                        │
│      ┌─────────────────────────────┐                        │
│      │    模糊测试                 │  ← 发现边界情况        │
│      └─────────────────────────────┘                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 功能正确性验证

### 1. 使用 opt 工具验证 IR 转换

`opt` 是 LLVM 的优化器命令行工具，可以用于验证 IR 级别的转换。

#### 基本用法

> **版本勘误说明（New Pass Manager）**：现代 LLVM（16+ / 23）已移除 Legacy Pass Manager 的旧式短参数，推荐使用 `-passes='default<O2>'` 指定优化流水线，用 `-passes=verify` 校验 SSA 支配等 IR 结构不变量，用 `-print-changed` 精确定位修改 IR 的具体 Pass。

```bash
# 使用 New Pass Manager 运行标准 O2 流水线（文本形式）
opt -passes='default<O2>' -S input.ll -o output.ll

# 追踪整个 O2 流水线中实际修改了 IR 的 Pass（排查误优化/折叠源头利器）
opt -passes='default<O2>' -print-changed -disable-output input.ll

# 显式运行 IR Verifier 检查 SSA 支配与类型不变量
opt -passes=verify -disable-output input.ll

# 运行特定的 Pass
opt -passes=instcombine -S input.ll -o output.ll
```

#### 验证 Pass 的正确性

```bash
# 验证 Pass 后的 IR 是否良好形成
opt -passes=instcombine -verify-each -S input.ll -o output.ll

# 运行多个 Pass 并逐步验证
opt -passes='function(instcombine,gvn)' -verify-each -S input.ll
```

#### 比较不同优化级别的输出（跨优化级蜕变测试）

```bash
# 对无 UB 的确定性程序分别编译 -O0/-O1/-O2/-O3/-Os，比对运行输出哈希（Metamorphic Testing）
# IR 级对比：
opt -passes='default<O0>' -S input.ll -o O0.ll
opt -passes='default<O2>' -S input.ll -o O2.ll
diff O0.ll O2.ll
```

### 2. 使用 llc 工具验证代码生成

`llc` 是 LLVM 的静态编译器，将 LLVM IR 编译为汇编或机器码。

#### 基本用法

```bash
# 生成汇编代码
llc -O2 input.ll -o output.s

# 生成目标文件
llc -O2 -filetype=obj input.ll -o output.o

# 指定目标架构
llc -march=x86-64 -O2 input.ll -o output.s
```

#### 验证机器码

```bash
# 使用 -verify-machineinstrs 验证机器指令
llc -verify-machineinstrs -O2 input.ll -o output.s

# 打印机器指令信息
llc -print-machineinstrs -O2 input.ll 2>&1 | head -100
```

### 3. 执行测试

#### 使用 lli 执行 IR

```bash
# 直接执行 LLVM IR
lli input.ll

# 使用不同优化级别执行
lli -O0 input.ll
lli -O2 input.ll
```

#### 编译并执行

```bash
# 编译为可执行文件
clang -O2 input.c -o output
./output

# 对比不同优化级别的输出
clang -O0 input.c -o output_O0 && ./output_O0 > result_O0.txt
clang -O2 input.c -o output_O2 && ./output_O2 > result_O2.txt
diff result_O0.txt result_O2.txt
```

## 调试信息验证

### 1. 使用 llvm-dwarfdump 验证 DWARF 信息

`llvm-dwarfdump` 是查看和验证 DWARF 调试信息的主要工具。

#### 基本用法

```bash
# 查看所有调试信息
llvm-dwarfdump output.o

# 只查看 .debug_info 节
llvm-dwarfdump --debug-info output.o

# 只查看行号信息
llvm-dwarfdump --debug-line output.o

# 查看特定函数
llvm-dwarfdump --name=main output.o
```

#### 验证调试信息完整性

```bash
# 验证 DWARF 格式正确性
llvm-dwarfdump --verify output.o

# 检查行号表
llvm-dwarfdump --debug-line -v output.o

# 检查地址范围
llvm-dwarfdump --debug-ranges output.o
```

#### 比较不同优化级别的调试信息

```bash
# 生成不同优化级别的目标文件
clang -g -O0 input.c -c -o O0.o
clang -g -O2 input.c -c -o O2.o

# 比较调试信息
llvm-dwarfdump O0.o > O0.dwarf
llvm-dwarfdump O2.o > O2.dwarf
diff O0.dwarf O2.dwarf
```

### 2. 使用 debugify 工具

`debugify` 是 LLVM 的调试信息验证工具，用于检测优化 Pass 是否丢失调试信息。

#### 基本用法

```bash
# 运行 debugify 附加调试信息
opt -passes=debugify -S input.ll -o debugified.ll

# 运行优化并验证调试信息
opt -passes='debugify,instcombine,verify-each' -S input.ll

# 使用 debugify-each 逐个 Pass 验证
opt -passes=debugify-each -S input.ll
```

#### debugify 的工作原理

```llvm
; debugify 会为每个指令添加调试位置
; 优化前
%a = add i32 %x, 1

; debugify 后
%a = add i32 %x, 1, !dbg !10  ; 添加调试位置

; 如果优化后调试位置丢失，验证会失败
```

### 3. 使用 Source-Level Debugging 测试

LLVM 提供了专门的测试框架来验证源码级调试。

#### 测试文件结构

```llvm
; 测试文件示例：test/DebugInfo/example.ll
; RUN: llc -O2 %s -filetype=obj -o %t.o
; RUN: llvm-dwarfdump %t.o | FileCheck %s

; CHECK: DW_TAG_structure_type
; CHECK: DW_AT_name
; CHECK: "MyStruct"

%struct.MyStruct = type { i32, i32 }

define i32 @test() {
  ; 测试代码
  ret i32 0
}
```

## 自动化测试框架

### 1. LLVM 测试基础设施 (lit)

LLVM 使用 `lit`（LLVM Integrated Tester）作为测试框架。

#### 运行测试

```bash
# 运行所有 LLVM 测试
llvm-lit llvm/test

# 运行特定目录的测试
llvm-lit llvm/test/DebugInfo

# 运行特定测试
llvm-lit llvm/test/DebugInfo/example.ll
```

#### 测试文件格式

```llvm
; 测试指令使用 RUN: 前缀
; RUN: opt -O2 %s -S | FileCheck %s

; 检查点使用 CHECK: 前缀
; CHECK: define i32 @main

define i32 @main() {
  ret i32 0
}
```

### 2. FileCheck 工具

`FileCheck` 是 LLVM 的文本模式匹配工具，用于验证输出。

#### 基本用法

```bash
# 使用 FileCheck 验证输出
opt -O2 input.ll -S | FileCheck input.ll

; 在测试文件中
; RUN: opt -O2 %s -S | FileCheck %s
; CHECK: define
; CHECK: ret
```

#### 高级匹配

```llvm
; 使用正则表达式
; CHECK: define {{.*}} @{{[a-zA-Z_]+}}

; 使用变量捕获
; CHECK: define {{.*}} @[[FUNCNAME:[a-zA-Z_]+]]
; CHECK: call {{.*}} @[[FUNCNAME]]

; 使用计数器
; CHECK-COUNT-3: add  ; 匹配恰好 3 次
; CHECK-NOT: div      ; 确保不出现
; CHECK-DAG: a        ; 无序匹配
; CHECK-DAG: b
```

### 3. 测试目录结构

```
llvm/test/
├── DebugInfo/          # 调试信息测试
├── CodeGen/            # 代码生成测试（按架构）
├── Transforms/         # 优化 Pass 测试
├── Verifier/           # IR 验证器测试
├── MachineVerifier/    # 机器指令验证器测试
└── ...

llvm/unittests/         # Google Test 单元测试
cross-project-tests/    # 跨项目测试
```

### 4. 测试检查自动生成

| 脚本 | 用途 |
|------|------|
| `utils/update_test_checks.py` | opt 测试检查生成 |
| `utils/update_llc_test_checks.py` | llc 汇编输出检查生成 |
| `utils/update_mir_test_checks.py` | MIR 格式检查生成 |
| `utils/update_cc_test_checks.py` | C/C++ 源码测试检查生成 |

## 常用验证工具详解

### 1. opt - LLVM 优化器

**文档**: `llvm/docs/CommandGuide/opt.md`

`opt` 是 LLVM 的优化器命令行工具，用于运行优化 Pass 和分析。

#### 关键选项

```bash
# 运行特定优化 passes
opt -passes="sroa,instcombine" -S input.ll -o output.ll

# 在每个 pass 后添加验证 pass
opt -verify-each -passes=instcombine -S input.ll

# 去除调试信息
opt -strip-debug -passes=instcombine -S input.ll

# 打印 pass 执行时间
opt -time-passes -passes=O3 -o /dev/null input.ll

# 打印统计信息
opt -stats -passes=instcombine -o /dev/null input.ll

# 不同优化级别
opt -O0 -S input.ll -o O0.ll
opt -O1 -S input.ll -o O1.ll
opt -O2 -S input.ll -o O2.ll
opt -O3 -S input.ll -o O3.ll
opt -Os -S input.ll -o Os.ll
opt -Oz -S input.ll -o Oz.ll
```

### 2. llc - LLVM 静态编译器

**文档**: `llvm/docs/CommandGuide/llc.md`

`llc` 将 LLVM IR 编译为特定目标的汇编或机器码。

#### 关键选项

```bash
# 不同优化级别
llc -O0 input.ll -o output.s
llc -O2 input.ll -o output.s

# 指定目标架构
llc -march=x86-64 input.ll
llc -march=aarch64 input.ll

# 验证机器指令（重要！）
llc -verify-machineinstrs input.ll

# 生成不同输出类型
llc -filetype=asm input.ll   # 文本汇编
llc -filetype=obj input.ll   # 目标文件
llc -filetype=null input.ll  # 不输出（性能测试）

# 打印机器指令
llc -print-machineinstrs input.ll
```

### 3. llvm-dwarfdump - DWARF 调试信息验证

**文档**: `llvm/docs/CommandGuide/llvm-dwarfdump.md`

`llvm-dwarfdump` 是查看和验证 DWARF 调试信息的主要工具。

#### 关键选项

```bash
# 验证 DWARF 结构完整性
llvm-dwarfdump --verify executable.o

# 详细验证输出
llvm-dwarfdump --verify --error-display=full executable.o

# 输出 JSON 格式验证结果
llvm-dwarfdump --verify-json=errors.json executable.o

# 转储所有 DWARF 段
llvm-dwarfdump --all executable.o

# 收集调试信息质量统计
llvm-dwarfdump --statistics executable.o

# 查看变量覆盖率
llvm-dwarfdump --show-variable-coverage executable.o

# 比较两个文件的 DWARF 输出
llvm-dwarfdump --diff file1.o file2.o

# 按名称查找调试信息
llvm-dwarfdump --name=function_name executable.o

# 地址查找
llvm-dwarfdump --lookup=0x1234 executable.o
```

### 4. FileCheck - 模式匹配验证器

**文档**: `llvm/docs/CommandGuide/FileCheck.md`

`FileCheck` 是 LLVM 的文本模式匹配工具，用于验证输出。

#### CHECK 指令类型

| 指令 | 说明 |
|------|------|
| `CHECK:` | 顺序匹配 |
| `CHECK-NEXT:` | 紧接上一行匹配 |
| `CHECK-NOT:` | 负向匹配 |
| `CHECK-DAG:` | 无序匹配 |
| `CHECK-LABEL:` | 标签分隔 |
| `CHECK-SAME:` | 同一行匹配 |
| `CHECK-EMPTY:` | 匹配空行 |
| `CHECK-COUNT-N:` | 匹配恰好 N 次 |

#### 高级用法

```bash
# 使用多个 check 前缀测试不同配置
llc -mtriple=i686 input.ll | FileCheck test.ll -check-prefix=X32
llc -mtriple=x86_64 input.ll | FileCheck test.ll -check-prefix=X64

# 隐式负向检查
FileCheck --implicit-check-not="warning:" test.ll

# 严格空白匹配
FileCheck --strict-whitespace test.ll
```

### 5. lit - LLVM 集成测试工具

**文档**: `llvm/docs/CommandGuide/lit.md`

`lit` 是 LLVM 的测试运行器。

```bash
# 运行所有 LLVM 测试
make check-llvm

# 运行单元测试
make check-llvm-unit

# 运行所有测试（包括 Clang）
make check-all

# 并行运行测试
llvm-lit -j8 path/to/tests

# 详细输出
llvm-lit -v path/to/test.ll
```

### 6. 其他工具

| 工具 | 用途 | 命令示例 |
|------|------|----------|
| `llvm-diff` | 比较两个 IR 文件 | `llvm-diff file1.ll file2.ll` |
| `llvm-stress` | 随机 IR 生成 | `llvm-stress -seed=12345` |
| `bugpoint` | 错误精简 | `bugpoint test.bc -find-bugs` |
| `llvm-reduce` | 测试用例精简 | `llvm-reduce --test=script.sh test.ll` |
| `lli` | IR 执行 | `lli input.ll` |

### 验证命令示例

```bash
# 完整的验证流程
# 1. 编译源码
clang -g -O2 -emit-llvm input.c -S -o input.ll

# 2. 验证 IR 良好形成
opt -verify input.ll -o /dev/null

# 3. 运行优化并验证
opt -O2 -verify-each input.ll -o optimized.bc

# 4. 生成目标文件
llc -verify-machineinstrs optimized.bc -o output.o

# 5. 验证调试信息
llvm-dwarfdump --verify output.o

# 6. 反汇编查看
objdump -d output.o | less
```

## 验证最佳实践

### 1. 建立测试基线

在开始开发前，建立不同优化级别的测试基线：

```bash
# 创建基线脚本
#!/bin/bash
# baseline.sh

OPT_LEVELS=("O0" "O1" "O2" "O3" "Os" "Oz")

for level in "${OPT_LEVELS[@]}"; do
    clang -g -$level input.c -o "output_$level"
    ./output_$level > "result_$level.txt"
    llvm-dwarfdump "output_$level" > "debug_$level.txt"
done

echo "基线建立完成"
```

### 2. 持续集成测试

在 CI/CD 流程中加入验证步骤：

```yaml
# .github/workflows/verify.yml
name: Verify Optimization Correctness

on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build LLVM
        run: |
          mkdir build && cd build
          cmake ../llvm -DLLVM_ENABLE_PROJECTS="clang"
          make -j$(nproc)

      - name: Run Tests
        run: |
          cd build
          make check-all

      - name: Verify Debug Info
        run: |
          # 验证调试信息
          ./bin/llvm-dwarfdump --verify test.o
```

### 3. 使用 Sanitizer 检测问题

```bash
# 使用 AddressSanitizer 检测内存错误
clang -fsanitize=address -g -O2 input.c -o output
./output

# 使用 UndefinedBehaviorSanitizer
clang -fsanitize=undefined -g -O2 input.c -o output
./output

# 使用 ThreadSanitizer 检测数据竞争
clang -fsanitize=thread -g -O2 input.c -o output
./output
```

### 4. 模糊测试

使用模糊测试发现边界情况：

```bash
# 使用 llvm-stress 生成随机 IR
llvm-stress -seed=12345 | opt -O2 -verify -o /dev/null

# 使用 libFuzzer 进行测试
clang -fsanitize=fuzzer input.c -o fuzzer
./fuzzer
```

### 5. 比较测试

比较不同优化级别的输出，确保一致性：

```bash
#!/bin/bash
# compare_test.sh

# 编译
clang -O0 input.c -o ref
clang -O2 input.c -o test

# 运行并比较
./ref > ref.txt
./test > test.txt

if diff ref.txt test.txt > /dev/null; then
    echo "通过：O0 和 O2 输出一致"
else
    echo "失败：输出不一致"
    diff ref.txt test.txt
fi
```

## 验证常见问题与解决方案

### 1. 调试信息丢失

**问题**: 优化后无法设置断点或查看变量

**诊断**:
```bash
# 检查调试信息是否存在
llvm-dwarfdump output.o | grep -A5 "DW_TAG_variable"

# 使用 debugify 检测丢失
opt -passes='debugify,instcombine' -S input.ll 2>&1 | grep "warning"
```

**解决方案**:
- 使用 `-g` 编译确保生成调试信息
- 使用 `-O0` 或 `-Og` 进行调试
- 检查优化 Pass 是否正确保留调试位置

### 2. 未定义行为（UB）被优化利用导致语义分歧

> **概念勘误**：并非“优化制造了未定义行为”，而是**源码存在 UB 时，LLVM 优化 Pass 依据语言标准假定 UB 永不发生，从而合法地折叠或删除代码**。

**问题**: 代码在 `-O0` 下正常，在 `-O2` 下逻辑消失或崩溃。

**典型实证（LLVM 23 实测）**:
- **有符号整数溢出（`nsw`）**：`(x + 1) > x` 在 `-O2` 下经 `add nsw` 直接折叠为 `ret i32 1`（加 `-fwrapv` 保留 `icmp`）。
- **解引用后判空消除**：先 `*p` 再 `if (p == NULL)`，`-O2` 推导出 `p` 必非空，直接删除整个空指针分支。
- **Strict Aliasing（`!tbaa`）**：`float*` 改写 `int*` 同地址内容，`-O2` 凭 `!tbaa` 直接返回旧常量（加 `-fno-strict-aliasing` 恢复真实 `load`；工程上应改用 `memcpy` 或 C++20 `std::bit_cast`）。
- **未初始化读（`undef`/`poison`）**：`if (cond) x = 42; return x;` 在 `-O2` 下因 `cond==0` 路径读取 `undef`/`poison`，整个条件分支被折叠为 `ret i32 42`。

**诊断与解决方案**:
```bash
# 使用 UBSan 检测未定义行为，或用 libFuzzer 覆盖率引导模糊测试自动挖掘边界崩溃
clang -fsanitize=undefined -O2 input.c -o output
clang -g -O1 -fsanitize=fuzzer,address fuzz_target.c -o fuzzer
```
- 修复源代码中的未定义行为；用 `opt -passes='default<O2>' -print-changed` 定位具体触发折叠的 Pass；临时排查可用 `-fwrapv` / `-fno-strict-aliasing` 对照。

### 3. 浮点数精度、FMA 与嵌入式硬件指令

**问题**: 不同优化级别下浮点数计算结果不同，或嵌入式硬浮点目标未生成单条 FMA 指令。

**原因**:
- 编译器可能重排浮点运算或启用 FMA 融合（`-ffp-contract=fast`）
- 调用 `fmaf` / `__builtin_fmaf` 时，若未指定 `-fno-math-errno`，编译器为维护 `errno` 会保守生成 `bl fmaf` 库调用而非硬件 `vfma.f32`（Cortex-M4F 实测验证）

**解决方案**:
```bash
# 需要严格 IEEE 754 两次舍入一致性时关闭 FMA 融合
clang -ffp-contract=off -O2 input.c -o output

# 嵌入式 ARMv7-M 硬浮点释放单条 vfma.f32 硬件指令
clang --target=thumbv7em-none-eabihf -mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard -fno-math-errno -O2 -S input.c
```

### 4. 多线程内存模型、硬件屏障与伪共享

**问题**: 优化后多线程程序在 ARM64/ARMv7-M 上出现乱序异常，或高并发计数器扩展性极差。

**底层实证（LLVM 23 实测）**:
- **跨架构屏障差异**：同一份 C11 原子代码，x86_64（TSO 强序）的 `acquire`/`release` 退化为普通 `mov`；AArch64 下沉为 `ldar`/`stlr`/`dmb`；ARMv7-M 下沉为 `ldrex`/`strex` + `dmb`。因此 x86 上被掩盖的并发 Bug 在 ARM 上极易暴露。
- **编译器屏障 vs 硬件屏障**：`atomic_signal_fence` 下沉为 `fence syncscope("singlethread") seq_cst`（AArch64 发射 **0 条 `dmb`**）；`atomic_thread_fence` 下沉为真实硬件 **`dmb ish`**。
- **Cache 伪共享（False Sharing）**：双线程高频递增同一 64B 缓存行内相邻原子变量实测耗时 `321.6ms`，仅加 `alignas(64)` 隔离即降至 `58.3ms`（**5.5×+ 加速**）。

**诊断与解决方案**:
```bash
# 使用 ThreadSanitizer 检测数据竞争
clang -fsanitize=thread -O2 input.c -o output
```
- 正确选用 C11/C++11 原子内存序，高频跨线程写字段按 `alignas(64)` 对齐隔离。

### 5. 常见中后端优化决策与 C++/安全 ABI 速览

- **尾调用优化（TCO）与 SROA**：`-O2` 将尾递归消除为循环、同级尾调用降级为 `jmp`；非逃逸局部结构体经 `SROAPass` 拆散为纯 SSA 寄存器（0 `alloca`），指针逃逸则保留栈分配。
- **强度削减与寄存器溢出**：常量无符号除法（如 `/ 10u`）被强度削减为魔数乘法（`0xCCCCCCCD` + `imulq` + `shrq`）；活跃变量超出寄存器上限时自动保存 callee-saved 寄存器（`%rbx/%rbp/%r12–%r15`）并分配栈溢出槽（`# 4-byte Spill`）。
- **C++ 多继承与零成本异常**：经由第二基类指针调用重写虚函数时，编译器生成 `non-virtual thunk` 调整 `this` 指针偏移；零成本异常在 IR 中体现为 `invoke` + `landingpad cleanup`，依赖 `.eh_frame` CIE/FDE 查表栈展开。
- **编译器安全加固**：`-fstack-protector-strong` 插入 `__stack_chk_fail` 栈金丝雀；`-flto -fsanitize=cfi -fvisibility=hidden` 在虚调用前插入 `llvm.type.test` + `llvm.ubsantrap`。

### 6. 内联导致调试困难

**问题**: 函数被内联后无法单独调试

**解决方案**:
```c
// 使用 noinline 属性
__attribute__((noinline)) void debug_function() {
    // ...
}
```

```bash
# 或使用编译选项
clang -fno-inline -O2 input.c -o output
```

## 公开测试集

LLVM 项目提供了多种公开测试集用于验证编译器的正确性和性能。以下是可用的主要测试集：

### 1. LLVM Test Suite（LLVM 测试套件）

**仓库**: https://github.com/llvm/llvm-test-suite

**描述**: LLVM 官方的完整程序测试套件，包含基准测试和正确性测试。

**获取方式**:
```bash
git clone https://github.com/llvm/llvm-test-suite.git
```

**目录结构**:

| 目录 | 说明 |
|------|------|
| `SingleSource/` | 单文件测试程序 |
| `MultiSource/` | 多文件完整程序 |
| `MicroBenchmarks/` | 微基准测试（使用 google-benchmark） |
| `External/` | 外部测试套件（如 SPEC CPU） |
| `Bitcode/` | LLVM bitcode 测试 |
| `CTMark/` | 编译性能代表性样本 |

**运行方式**:
```bash
# 配置
mkdir test-suite-build && cd test-suite-build
cmake -DCMAKE_C_COMPILER=<path-to-clang> \
      -C../llvm-test-suite/cmake/caches/O3.cmake \
      ../llvm-test-suite

# 构建
make

# 运行测试
llvm-lit -v -j1 -o results.json .

# 比较结果
llvm-test-suite/utils/compare.py results_a.json results_b.json
```

**MultiSource 基准测试列表**:

| 名称 | 语言 | 应用领域 |
|------|------|----------|
| 7zip | C/C++ | 压缩/解压 |
| Bullet | C++ | 物理引擎 |
| mafft | C | 生物信息学 |
| MiBench | C | 嵌入式基准 |
| NPB-serial | C | 并行计算 |
| Rodinia | C | 科学计算 |
| SciMark2-C | C | 科学计算 |
| tramp3d-v4 | C++ | 数值分析 |
| TSVC | C | 向量化测试 |

### 2. SPEC CPU 基准测试套件

**网站**: https://www.spec.org/cpu/

**描述**: 工业标准的 CPU 基准测试套件，需要购买许可证。

**包含内容**:
- SPEC CPU 2017（最新版本）
- SPEC CPU 2006（旧版本）
- SPEC CPU 2000（更早版本）

**集成方式**:
```bash
# SPEC CPU 测试位于 test-suite/External/
# 需要单独获取 SPEC CPU 并配置路径
cmake -DSPEC2017_ROOT=/path/to/spec2017 ../llvm-test-suite
```

### 3. LLVM 回归测试（llvm/test）

**位置**: `llvm/test/`（LLVM 源码树内）

**描述**: LLVM 内置的回归测试，包含数十万个测试用例。

**主要测试类别**:

| 目录 | 说明 | 测试数量 |
|------|------|----------|
| `DebugInfo/` | 调试信息测试 | 168+ 文件 |
| `CodeGen/` | 代码生成测试（按架构） | 34 个架构目录 |
| `Transforms/` | 优化 Pass 测试 | 大量 |
| `Verifier/` | IR 验证器测试 | 大量 |
| `Analysis/` | 分析 Pass 测试 | 大量 |
| `MC/` | MC 层测试 | 大量 |

**运行方式**:
```bash
# 运行所有 LLVM 测试
make check-llvm

# 或使用 llvm-lit
llvm-lit llvm/test

# 运行特定目录
llvm-lit llvm/test/DebugInfo
llvm-lit llvm/test/CodeGen/X86
```

### 4. 跨项目调试信息测试（cross-project-tests）

**位置**: `cross-project-tests/debuginfo-tests/`

**描述**: 跨项目（Clang、LLVM、LLDB）的调试信息测试。

**测试类型**:

| 目录 | 说明 |
|------|------|
| `llgdb-tests/` | GDB 调试器输出测试 |
| `dexter-tests/` | Dexter 调试器测试框架 |
| `clang_llvm_roundtrip/` | Clang/LLVM 往返测试 |
| `win_cdb-tests/` | Windows CDB 调试器测试 |

**Dexter 测试示例**:
```c
void __attribute__((noinline, optnone)) bar(int *test) {}
int main() {
  int test;
  test = 23;
  bar(&test); // DexLabel('before_bar')
  return test; // DexLabel('after_bar')
}

// DexExpectWatchValue('test', '23', on_line='before_bar')
// DexExpectWatchValue('test', '23', on_line='after_bar')
```

### 5. 单元测试（llvm/unittests）

**位置**: `llvm/unittests/`

**描述**: 基于 Google Test 框架的单元测试。

**主要测试模块**:

| 目录 | 说明 |
|------|------|
| `ADT/` | 抽象数据类型测试 |
| `Analysis/` | 分析 Pass 测试 |
| `CodeGen/` | 代码生成测试 |
| `DebugInfo/` | 调试信息测试（DWARF、PDB、CodeView） |
| `IR/` | IR 测试 |
| `Support/` | 支持库测试 |
| `Transforms/` | 转换 Pass 测试 |

**运行方式**:
```bash
# 运行所有单元测试
make check-llvm-unit

# 或使用 ctest
cd build && ctest -R unittests
```

### 6. NIST 测试套件

**描述**: NIST（美国国家标准与技术研究院）提供的 C 语言验证测试。

**获取方式**: 通过 LLVM test-suite 的 External 目录或独立获取。

### 7. OpenMP 测试套件

**描述**: 用于测试 OpenMP 并行支持的测试。

**位置**: `llvm/test/CodeGen/X86/OpenMP/` 等目录

### 8. 其他子项目的测试

| 子项目 | 测试位置 | 说明 |
|--------|----------|------|
| **clang** | `clang/test/`, `clang/unittests/` | AST/C/C++/DebugInfo/Driver/Format/Headers/Modules/Parser 等 |
| **lld** | `lld/test/` | ELF/COFF/MachO/wasm/MinGW 链接器测试 |
| **lldb** | `lldb/test/` | API 测试、Shell 测试、单元测试 |
| **mlir** | `mlir/test/`, `mlir/unittests/` | MLIR 框架测试 |
| **flang** | `flang/test/` | Fortran 前端/编译器测试 |
| **compiler-rt** | `compiler-rt/test/` | 运行时库测试（asan/msan/tsan/ubsan/cfi/hwasan/fuzzer 等） |
| **libc** | `libc/test/` | C 标准库实现测试 |
| **libcxx** | `libcxx/test/` | C++ 标准库测试 |
| **polly** | `polly/test/` | 多面体优化测试 |
| **bolt** | `bolt/test/` | BOLT 二进制优化测试 |

### 9. OpenCL / CUDA / HIP / GPU 相关测试

| 位置 | 说明 |
|------|------|
| `clang/test/CodeGenOpenCL/` | OpenCL 代码生成测试 |
| `clang/test/CodeGenCUDA/` | CUDA 代码生成测试 |
| `clang/test/CodeGenHIP/` | HIP 代码生成测试 |
| `clang/test/CodeGenDirectX/` | DirectX 代码生成测试 |
| `clang/test/CodeGenHLSL/` | HLSL 代码生成测试 |
| `clang/test/CodeGenSYCL/` | SYCL 代码生成测试 |
| `clang/test/CodeGenSPIRV/` | SPIR-V 代码生成测试 |
| `llvm/test/CodeGen/AMDGPU/` | AMD GPU 后端测试 |
| `llvm/test/CodeGen/NVPTX/` | NVIDIA PTX 后端测试 |

### 10. 其他外部测试集

| 测试集 | 说明 | 获取方式 |
|--------|------|----------|
| **PolyBench** | 多面体优化基准 | https://sourceforge.net/projects/polybench/ |
| **RODINIA** | 科学计算基准（部分已集成） | https://rodinia.github.io/ |
| **Parboil** | GPU/CPU 基准 | http://impact.crhc.illinois.edu/parboil/ |
| **MachSuite** | 硬件/软件协同基准 | https://breagen.github.io/MachSuite/ |
| **NAS Parallel Benchmarks (NPB)** | 并行计算基准 | https://www.nas.nasa.gov/publications/npb.html |
| **PARSEC** | 并行工程/科学计算基准 | http://parsec.cs.princeton.edu/ |
| **Graph500** | 图计算基准 | https://github.com/graph500/graph500 |
| **Kokkos** | 性能可移植编程模型基准 | https://github.com/kokkos/kokkos |
| **RAJA Performance Suite** | LLNL 性能基准 | https://github.com/LLNL/RAJAPerf |
| **CORAL-2 Benchmarks** | DOE 超算基准 | https://asc.llnl.gov/coral-2-benchmarks/ |
| **OpenCV** | 计算机视觉库 | https://opencv.org/ |
| **SLAMBench** | SLAM 基准 | https://github.com/pamela-project/slambench |
| **Phoronix Test Suite** | 综合测试框架 | https://www.phoronix-test-suite.com/ |
| **SPEC OMP2012** | OpenMP 基准测试 | https://www.spec.org/omp2012/ |

### 11. 性能跟踪工具

| 工具 | 说明 |
|------|------|
| **LNT (LLVM Nightly Test)** | LLVM 性能跟踪系统 |
| **llvm.org/docs/lnt** | LNT 文档 |
| **http://lnt.llvm.org** | LNT 结果展示 |

### 测试集选择建议

| 使用场景 | 推荐测试集 |
|----------|-----------|
| 快速回归验证 | `llvm/test/` + `llvm/unittests/`（内置，`make check-all`） |
| 性能基准测试 | `llvm-test-suite` 的 MultiSource/ 基准 |
| 目标架构代码生成 | `llvm/test/CodeGen/<arch>/` |
| 调试信息验证 | `cross-project-tests/debuginfo-tests/` |
| OpenMP 功能测试 | `clang/test/OpenMP/` + `openmp/runtime/test/` |
| GPU/OpenCL 测试 | `clang/test/CodeGenOpenCL/` + `clang/test/CodeGenCUDA/` |
| 运行时/插桩测试 | `compiler-rt/test/`（asan/tsan/msan/ubsan 等） |
| 工业标准测试 | SPEC CPU 2017（需购买许可证） |
| 科学计算测试 | Rodinia / NPB / SciMark2（已集成于 test-suite） |
| Fortran 测试 | llvm-test-suite/Fortran/ + SPEC CPU 2017 Fortran |
| 持续性能跟踪 | LNT (https://llvm.org/docs/lnt) + http://lnt.llvm.org |
| 链接器测试 | `lld/test/` |
| C++ 标准库测试 | `libcxx/test/` |
| 多面体优化测试 | `polly/test/` + PolyBench |

## 完整验证工作流

```
源代码 (.c/.cpp)
      ↓ clang -g -O2
LLVM IR (.ll/.bc)
      ↓ opt -verify-each    ← 每个 pass 后验证 IR
优化后的 IR
      ↓ llc -verify-machineinstrs  ← 验证机器指令
汇编代码 (.s)
      ↓ as
目标文件 (.o)
      ↓ llvm-dwarfdump --verify   ← 验证 DWARF 调试信息
可执行文件
      ↓ test-suite / ninja check  ← 运行完整测试套件
验证正确性
```

### 进阶验证门禁与避坑要点

- **libFuzzer 覆盖率卡死在 `cov: 1` 的典型坑**：使用 `-fsanitize=fuzzer,address` 进行覆盖率引导模糊测试时，若 `LLVMFuzzerTestOneInput` 调用的被测函数返回值或局部缓冲区缺乏可观测副作用，`-O1` 下的 DCE/DSE 会直接把被测解析逻辑整段消除，导致 fuzzer 空转在 `cov: 1`；需确保结果写入 `volatile` 槽位或产生可观测输出。
- **调试信息门禁与形式化等价验证（Alive2）**：在 CI 中可串联 `opt -passes="debugify,sroa,instcombine,check-debugify"` 监控 Pass 调试信息丢损，配合 `llvm-dwarfdump --statistics` 量化变量 PC 覆盖率；对涉及 `nsw`/`nuw`/`undef`/`poison` 的精妙 IR 变换（如 `(x + 1) > x → true`），可使用 **Alive2（`alive-tv src.ll tgt.ll`）** 做 SMT 形式化翻译验证。

### LLVM 底层诊断常用命令速查表

| 排查目标 | 推荐命令 |
| --- | --- |
| 查看 ELF 节、段权限与 VMA/LMA 分离 | `llvm-readelf -S -l <file.elf>` |
| 查看未链接重定位项与反汇编对照 | `llvm-objdump -dr <file.o>` |
| 检查共享库导出符号与 PLT/BIND_NOW | `llvm-readelf --dyn-syms -r -d <file.so>` |
| Dump C++ 对象内存布局与虚表结构 | `clang++ -Xclang -fdump-record-layouts -Xclang -fdump-vtable-layouts -c <file.cpp>` |
| 检查零成本异常 `.eh_frame` 展开表 | `llvm-dwarfdump --eh-frame <file.o>` |
| 追踪哪一个优化 Pass 改写了代码 | `opt -passes='default<O2>' -print-changed -disable-output <file.ll>` |
| 检查优化 Pass 是否丢弃调试信息 | `opt -passes="debugify,sroa,instcombine,check-debugify" -disable-output <file.ll>` |
| 将采样/崩溃地址还原为多层内联栈 | `llvm-symbolizer --obj=<file> --functions=short --inlines <addr>` |
| 生成源码级行/区域/分支覆盖率报告 | `llvm-cov report <exe> -instr-profile=<profdata>` |
| 验证死代码裁剪与同构代码折叠（ICF） | `ld.lld --gc-sections --icf=all` + `llvm-nm <file.elf>` |
| 检查静态构造/析构函数优先级段 | `llvm-readelf -S <file.o>`（查看 `.init_array.<prio>`） |

## 专业术语表

### 编译流程相关术语

| 术语 | 英文 | 释义 |
|------|------|------|
| **前端** | Frontend | 编译器的一部分，负责解析源代码并生成中间表示。例如 Clang 是 C/C++ 的前端。 |
| **后端** | Backend | 编译器的一部分，负责将中间表示转换为特定目标的机器码。 |
| **中端** | Middle-end | 编译器的优化部分，执行平台无关的优化转换。 |
| **抽象语法树** | AST (Abstract Syntax Tree) | 源代码结构的树状表示，忽略括号等语法细节。 |
| **中间表示** | IR (Intermediate Representation) | 编译器内部使用的程序表示形式，便于分析和优化。LLVM IR 是 LLVM 的核心。 |
| **Bitcode** | Bitcode | LLVM IR 的二进制序列化格式，扩展名为 `.bc`。 |
| **词法分析** | Lexical Analysis / Lexing | 将源代码字符流转换为标记（Token）的过程。 |
| **语法分析** | Syntax Analysis / Parsing | 根据语法规则分析标记流，构建语法结构的过程。 |
| **语义分析** | Semantic Analysis | 检查程序的语义正确性，如类型检查、名称绑定等。 |
| **代码生成** | Code Generation | 将中间表示转换为目标代码（机器码或汇编）的过程。 |
| **目标代码** | Object Code | 编译器输出的机器码，通常是可重定位的目标文件（.o 文件）。 |
| **即时编译** | JIT (Just-In-Time) Compilation | 在程序运行时动态编译代码的技术，LLVM 通过 ORC 框架支持。 |

### LLVM 核心概念术语

| 术语 | 英文 | 释义 |
|------|------|------|
| **Pass** | Pass | LLVM 中的优化单元，执行特定的转换或分析。 |
| **Pass 管理器** | Pass Manager | 管理和执行 Pass 的框架，负责 Pass 的调度、分析缓存等。 |
| **分析 Pass** | Analysis Pass | 不修改代码，只计算和分析程序属性的 Pass。如支配树分析、别名分析等。 |
| **转换 Pass** | Transform Pass | 修改 IR 的 Pass，执行各种优化转换。 |
| **指令合并** | InstCombine | 将多个指令合并为更少、更简单的指令的优化过程。 |
| **死代码消除** | DCE (Dead Code Elimination) | 删除不会影响程序行为的代码。 |
| **公共子表达式消除** | CSE (Common Subexpression Elimination) | 识别并消除重复计算相同值的表达式。 |
| **常量传播** | Constant Propagation | 将计算结果已知的变量替换为其常量值。 |
| **稀疏条件常量传播** | SCCP (Sparse Conditional Constant Propagation) | 结合常量传播和死代码消除的优化，假设值非常量除非证明为常量。 |
| **全局值编号** | GVN (Global Value Numbering) | 为计算值分配唯一编号，消除冗余计算。 |
| **部分冗余消除** | PRE (Partial Redundancy Elimination) | 将计算移动到更通用的位置，减少重复计算。 |
| **死存储消除** | DSE (Dead Store Elimination) | 删除不会被读取的内存存储操作。 |
| **循环不变代码移动** | LICM (Loop Invariant Code Motion) | 将循环内不变的计算移到循环外部。 |
| **循环展开** | Loop Unrolling | 增加循环体的迭代次数，减少循环控制开销。 |
| **循环向量化** | Loop Vectorization | 使用 SIMD 指令同时处理多个循环迭代。 |
| **函数内联** | Function Inlining | 将函数调用替换为函数体，减少调用开销。 |
| **强度削减** | Strength Reduction | 将昂贵操作（如乘法）替换为便宜操作（如加法）。 |
| **聚合体标量化** | SROA (Scalar Replacement of Aggregates) | 将结构体/数组拆分为独立的标量变量。 |
| **支配树** | Dominator Tree | 表示基本块支配关系的树结构。 |
| **控制流图** | CFG (Control Flow Graph) | 表示程序控制流的有向图。 |
| **静态单赋值形式** | SSA (Static Single Assignment) | 每个变量只被赋值一次的 IR 形式。 |
| **PHI 节点** | PHI Node | SSA 形式中的特殊指令。 |
| **别名分析** | Alias Analysis | 分析两个指针是否可能指向同一内存位置。 |
| **内存 SSA** | MemorySSA | 将 SSA 形式扩展到内存操作。 |

### DWARF 调试信息术语

| 术语 | 英文 | 释义 |
|------|------|------|
| **DWARF** | DWARF (Debugging With Attributed Record Formats) | 调试信息格式标准。 |
| **DIE** | DIE (Debugging Information Entry) | DWARF 中的基本数据单元。 |
| **编译单元** | CU (Compilation Unit) | 一个源文件编译产生的调试信息集合。 |
| **属性** | Attribute | DWARF 标签的键值对。 |
| **表单** | Form | 属性值的编码方式。 |
| **位置列表** | Location List | 描述变量在不同位置的存储方式。 |
| **范围列表** | Range List | 描述代码的地址范围。 |
| **行号表** | Line Table | 代码地址到源文件行号的映射。 |
| **调试信息条目** | DIE Offset | DIE 在 .debug_info 节中的偏移。 |
| **CFI** | CFI (Call Frame Information) | 调用帧信息，用于栈展开。 |
| **字符串偏移表** | String Offsets Table | DWARF 5 中共享字符串引用的表。 |
| **地址表** | Address Table | DWARF 5 中统一存储地址的表。 |

### 代码生成术语

| 术语 | 英文 | 释义 |
|------|------|------|
| **指令选择** | Instruction Selection | 将 LLVM IR 转换为目标机器指令的过程。 |
| **寄存器分配** | Register Allocation | 将虚拟寄存器映射到物理寄存器。 |
| **指令调度** | Instruction Scheduling | 重排指令以提高 CPU 流水线效率。 |
| **选择 DAG** | SelectionDAG | LLVM 后端用于指令选择的有向无环图。 |
| **基本块** | Basic Block | 具有单入口单出口的指令序列。 |
| **调用图** | Call Graph | 表示函数间调用关系的图。 |
| **强连通分量** | SCC (Strongly Connected Component) | 调用图中相互可达的函数集合。 |
| **过程间优化** | IPO (Interprocedural Optimization) | 跨函数边界的优化。 |
| **链接时优化** | LTO (Link-Time Optimization) | 在链接阶段进行的优化。 |

### 汇编相关术语

| 术语 | 英文 | 释义 |
|------|------|------|
| **汇编器** | Assembler | 将汇编代码转换为机器码的程序。 |
| **反汇编器** | Disassembler | 将机器码转换为汇编代码的程序。 |
| **汇编语法** | Assembly Syntax | 汇编语言的语法规则，如 Intel 语法或 AT&T 语法。 |
| **操作码** | Opcode | 指令的操作码部分，指定要执行的操作。 |
| **操作数** | Operand | 指令的操作数，可以是寄存器、内存地址或立即数。 |
| **立即数** | Immediate | 指令中直接包含的常数值。 |
| **寄存器** | Register | CPU 内部的快速存储单元。 |
| **寻址模式** | Addressing Mode | 计算操作数有效地址的方法。 |
| **重定位** | Relocation | 在链接时修正地址引用的过程。 |
| **符号** | Symbol | 代码或数据中标记位置的标识符。 |
| **节** | Section | 目标文件中具有相同属性的代码或数据区域。 |
| **MC 层** | MC Layer (Machine Code) | LLVM 处理机器码的底层组件。 |
| **MCInst** | MCInst | LLVM 中表示机器指令的类。 |
| **MCStreamer** | MCStreamer | LLVM 中用于输出机器码或汇编的流式接口。 |
| **AsmPrinter** | AsmPrinter | LLVM 后端中负责生成汇编代码的组件。 |
| **内联汇编** | Inline Assembly | 嵌入在高级语言源代码中的汇编代码。 |
| **分支折叠** | Branch Folding | 将具有相同尾部的分支合并的优化。 |
| **窥孔优化** | Peephole Optimization | 在小的指令窗口内进行的局部优化。 |
| **延迟槽** | Delay Slot | 某些架构中分支指令后仍可执行的指令槽。 |
| **伪指令** | Pseudo Instruction | 汇编器处理的特殊指令，不直接对应机器码。 |
| **指令编码** | Instruction Encoding | 将指令转换为二进制格式的过程。 |
| **子目标** | Subtarget | 特定 CPU 型号的特性集合（如 SSE4.2、AVX2）。 |
| **TableGen** | TableGen | LLVM 的表生成工具，用于定义指令集和寄存器。 |
| **活跃间隔** | Live Interval | 变量从定义到最后使用之间的范围。 |
| **溢出** | Spill | 将寄存器值临时存储到内存的操作。 |
| **加载** | Reload | 从内存恢复之前溢出的值。 |

### LLVM 子项目与工具链术语

| 术语 | 英文 | 释义 |
|------|------|------|
| **链接器** | Linker | 将多个目标文件组合为可执行文件或共享库的工具，LLVM 中的实现是 LLD。 |
| **ICF** | ICF (Identical Code Folding) | 合并内容完全相同的代码节以减小二进制体积，LLD 与 BOLT 均实现了该优化。 |
| **运行时库** | Runtime Library | 编译器生成的代码在运行时依赖的库，如 compiler-rt、libc++、libc 与 OpenMP 运行时。 |
| **Sanitizer** | Sanitizer | 通过编译期插桩配合运行时库，检测内存、线程与未定义行为错误的工具集。 |
| **多面体优化** | Polyhedral Optimization | 用整数集合与仿射变换刻画循环迭代空间，进而做分块、交换与并行化的优化方法，对应 Polly。 |
| **二进制优化** | Binary Optimization | 不重新编译、直接对已生成的二进制做布局与重写优化，对应 BOLT。 |
| **方言** | Dialect | MLIR 中一组操作、类型与属性的集合，用来承载某个抽象层次的语义。 |

### 测试与验证术语

| 术语 | 英文 | 释义 |
|------|------|------|
| **lit** | lit (LLVM Integrated Tester) | LLVM 的测试运行器，解析测试文件里的 `RUN:` 行并调度执行。 |
| **FileCheck** | FileCheck | 基于 `CHECK` 系列指令的文本模式匹配工具，用来断言工具输出。 |
| **debugify** | debugify | 为 IR 人工附加调试信息、优化后再校验是否丢失的测试工具。 |
| **LNT** | LNT (LLVM Nightly Test) | LLVM 的性能跟踪与测试结果对比系统。 |
| **test-suite** | test-suite | 由真实程序组成的编译正确性与性能测试套件。 |
| **bugpoint** | bugpoint | 自动缩减触发崩溃或错误的测试用例。 |
| **llvm-reduce** | llvm-reduce | 按自定义脚本判定并缩减 IR 测试用例。 |
| **差分测试** | Differential Testing | 比较不同优化级别或不同编译器的输出，以发现语义偏差的验证方法。 |

## 参考资源详解

本节详细介绍 LLVM 编译器相关的官方文档和参考资源，帮助读者深入理解各个组件。

### 1. LLVM 语言参考手册 (LangRef)

**链接**: [https://llvm.org/docs/LangRef.html](https://llvm.org/docs/LangRef.html)

**内容概述**:
- LLVM IR 的完整语法和语义规范
- 类型系统详解（基本类型、复合类型、向量类型）
- 常量表示方法
- 所有指令的详细说明
- 元数据和调试信息格式
- 模块结构和全局标识符

**关键章节**:

| 章节 | 内容 |
|------|------|
| Introduction | LLVM IR 设计目标和三种表示形式 |
| Identifiers | 全局和局部标识符命名规则 |
| Type System | 完整的类型系统说明 |
| Constants | 常量表示和语法 |
| Instructions | 所有 IR 指令的详细文档 |
| Metadata | 元数据节点和调试信息 |

**适用场景**: 编写或理解 LLVM IR 代码、开发前端、编写转换 Pass

### 2. LLVM Pass 文档

**链接**: [https://llvm.org/docs/Passes.html](https://llvm.org/docs/Passes.html)

**内容概述**:
- 所有 LLVM 分析和转换 Pass 的列表
- 每个 Pass 的功能描述
- Pass 的分类（分析、转换、工具）

**重要 Pass 示例**:

| Pass 名称 | 类型 | 功能 |
|-----------|------|------|
| `aa-eval` | 分析 | 别名分析精度评估 |
| `basic-aa` | 分析 | 基础别名分析 |
| `domtree` | 分析 | 支配树构建 |
| `instcount` | 分析 | 指令计数统计 |
| `lint` | 分析 | 静态检查 IR 正确性 |
| `da` | 分析 | 依赖分析 |

**使用方法**:
```bash
# 列出所有可用 Pass
opt -print-passes

# 运行特定 Pass
opt -passes=instcombine input.ll -o output.ll
```

### 3. LLVM 新 Pass 管理器

**链接**: [https://llvm.org/docs/NewPassManager.html](https://llvm.org/docs/NewPassManager.html)

**内容概述**:
- 新 Pass 管理器（NPM）的架构设计
- 如何使用 PassBuilder 构建优化流水线
- 分析管理器（AnalysisManager）的工作原理
- Pass 适配器和 IR 层次结构

**核心代码示例**:
```cpp
// 创建分析管理器
LoopAnalysisManager LAM;
FunctionAnalysisManager FAM;
CGSCCAnalysisManager CGAM;
ModuleAnalysisManager MAM;

// 创建 PassBuilder
PassBuilder PB(Context);

// 注册分析
PB.registerModuleAnalyses(MAM);
PB.registerFunctionAnalyses(FAM);
PB.crossRegisterProxies(LAM, FAM, CGAM, MAM);

// 构建优化流水线
ModulePassManager MPM = PB.buildPerModuleDefaultPipeline(OptimizationLevel::O2);

// 运行优化
MPM.run(Module, MAM);
```

**IR 层次结构**:
```
Module
  └─ CGSCC (可选)
      └─ Function
          └─ Loop
```

### 4. LLVM 后端编写指南

**链接**: [https://llvm.org/docs/WritingAnLLVMBackend.html](https://llvm.org/docs/WritingAnLLVMBackend.html)

**内容概述**:
- 如何为 LLVM 开发新的目标后端
- 后端的必要组件和可选组件
- 目标描述文件的结构
- 测试和验证方法

**后端组件清单**:

| 组件 | 必需 | 说明 |
|------|------|------|
| `TargetMachine` | 是 | 目标机器描述 |
| `TargetInfo` | 是 | 目标基本信息 |
| `RegisterInfo` | 是 | 寄存器定义和属性 |
| `InstrInfo` | 是 | 指令定义和属性 |
| `MCTargetDesc` | 是 | MC 层目标描述 |
| `AsmPrinter` | 是 | 汇编打印器 |
| `SelectionDAG` | 是 | 指令选择 |
| `CallingConv` | 可选 | 调用约定 |
| `Subtarget` | 可选 | 子目标特性 |

### 5. LLVM 源码级调试

**链接**: [https://llvm.org/docs/SourceLevelDebugging.html](https://llvm.org/docs/SourceLevelDebugging.html)

**内容概述**:
- 如何在 LLVM 中生成调试信息
- 调试元数据（DI* 类）的使用
- DIBuilder 接口详解
- 调试信息的传递和优化
- DWARF 和 CodeView 格式支持

**关键概念**:

| 概念 | 说明 |
|------|------|
| DICompileUnit | 编译单元信息 |
| DISubprogram | 函数调试信息 |
| DILocalVariable | 局部变量描述 |
| DIExpression | 位置表达式 |
| DILocation | 源码位置信息 |
| DebugLoc | 指令的调试位置 |

**相关文档**:
- `HowToUpdateDebugInfo.md` - 调试信息更新指南
- `InstrRefDebugInfo.md` - 指令引用调试信息
- `AssignmentTracking.md` - 赋值跟踪

### 6. LLVM MC 层文档

**链接**: [https://llvm.org/docs/MCLayer.html](https://llvm.org/docs/MCLayer.html)

**内容概述**:
- MC（Machine Code）层的架构设计
- MC 层组件的职责划分
- 如何扩展 MC 层支持新格式
- 汇编器和反汇编器的实现

**MC 层组件**:
```
MCContext          - 上下文管理
MCInst             - 机器指令
MCStreamer         - 流式输出接口
MCAssembler        - 组装器核心
MCCodeEmitter      - 指令编码
MCAsmBackend       - 汇编后端
MCObjectWriter     - 目标文件写入
```

### 7. TableGen 文档

**链接**: [https://llvm.org/docs/TableGen/index.html](https://llvm.org/docs/TableGen/index.html)

**内容概述**:
- TableGen 语言和语法
- 如何编写 `.td` 文件
- 后端开发和扩展
- 目标描述的最佳实践

**文档结构**:

| 文档 | 内容 |
|------|------|
| `ProgRef.md` | TableGen 编程参考 |
| `BackEnds.md` | 可用后端列表 |
| `BackGuide.md` | 后端开发指南 |

### 8. DWARF 标准规范

**链接**: [https://dwarfstd.org/dwarf5.php](https://dwarfstd.org/dwarf5.php)

**内容概述**:
- DWARF 5 标准的完整规范
- 调试信息格式定义
- 标签、属性、表单的详细说明
- 与 DWARF 4 的差异

**重要章节**:

| 章节 | 内容 |
|------|------|
| Section 2 | DWARF 描述的基本概念 |
| Section 3 | 通用数据描述 |
| Section 4 | 程序作用域描述 |
| Section 5 | 类型描述 |
| Section 6 | 其他调试信息 |
| Section 7 | 数据表示 |

### 9. 其他重要资源

| 资源 | 链接 | 说明 |
|------|------|------|
| LLVM 编程手册 | [llvm.org/docs](https://llvm.org/docs) | 所有 LLVM 文档索引 |
| CodeGenerator.md | [CodeGenerator](https://llvm.org/docs/CodeGenerator.html) | 代码生成器详解 |
| MIRLangRef.md | [MIRLangRef](https://llvm.org/docs/MIRLangRef.html) | MIR 语言参考 |
| BitCodeFormat.md | [BitCodeFormat](https://llvm.org/docs/BitCodeFormat.html) | Bitcode 格式说明 |
| AliasAnalysis.md | [AliasAnalysis](https://llvm.org/docs/AliasAnalysis.html) | 别名分析详解 |
| Atomics.md | [Atomics](https://llvm.org/docs/Atomics.html) | 原子操作支持 |

### 10. 子项目与工具链文档

LLVM 各子项目的官方文档入口：

| 子项目 | 链接 | 说明 |
|--------|------|------|
| LLVM 项目 | [llvm.org/docs](https://llvm.org/docs/) | 全部子项目文档索引 |
| Clang | [clang.llvm.org](https://clang.llvm.org/docs/) | C/C++/Objective-C 前端 |
| LLD | [lld.llvm.org](https://lld.llvm.org/) | ELF/COFF/MachO/Wasm 链接器 |
| MLIR | [mlir.llvm.org](https://mlir.llvm.org/) | 多层次 IR 与方言基础设施 |
| compiler-rt | [compiler-rt.llvm.org](https://compiler-rt.llvm.org/) | 内建函数、Sanitizer 与性能分析运行时 |
| BOLT | [BOLT](https://github.com/llvm/llvm-project/tree/main/bolt) | 二进制优化与代码布局 |
| Polly | [polly.llvm.org](https://polly.llvm.org/) | 多面体循环优化 |
| OpenMP | [openmp.llvm.org](https://openmp.llvm.org/) | OpenMP 运行时与设备卸载支持 |
| libc++ | [libcxx.llvm.org](https://libcxx.llvm.org/) | C++ 标准库 |
| libc | [libc.llvm.org](https://libc.llvm.org/) | C 标准库 |
| Flang | [flang.llvm.org](https://flang.llvm.org/) | Fortran 前端 |

### 11. 测试与验证资源

LLVM 测试基础设施、验证工具与测试套件的官方文档：

| 文档 | 路径 | 内容 |
|------|------|------|
| 测试指南 | `llvm/docs/TestingGuide.md` | 测试基础设施完整说明 |
| test-suite 指南 | `llvm/docs/TestSuiteGuide.md` | 完整程序测试套件使用 |
| FileCheck 手册 | `llvm/docs/CommandGuide/FileCheck.md` | 模式匹配验证工具 |
| lit 手册 | `llvm/docs/CommandGuide/lit.md` | 测试运行器 |
| opt 手册 | `llvm/docs/CommandGuide/opt.md` | 优化器选项 |
| llc 手册 | `llvm/docs/CommandGuide/llc.md` | 静态编译器选项 |
| llvm-dwarfdump | `llvm/docs/CommandGuide/llvm-dwarfdump.md` | DWARF 验证 |
| 调试信息更新 | `llvm/docs/HowToUpdateDebugInfo.md` | Pass 作者调试信息指南 |
| 源码级调试 | `llvm/docs/SourceLevelDebugging.md` | 调试信息格式和设计 |

**在线资源**：

- [LLVM 测试框架文档](https://llvm.org/docs/TestingGuide.html)
- [LLVM 源码级调试](https://llvm.org/docs/SourceLevelDebugging.html)
- [FileCheck 文档](https://llvm.org/docs/CommandGuide/FileCheck.html)
- [LLVM 测试套件](https://github.com/llvm/llvm-test-suite)
- [Sanitizer 文档](https://github.com/google/sanitizers/wiki)
