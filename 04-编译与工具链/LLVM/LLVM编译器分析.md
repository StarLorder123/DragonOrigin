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
2. 生成 `llvm.asm` intrinsic 调用
3. 后端解析汇编字符串
4. 生成 `MCInst` 并执行约束处理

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
# 汇编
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
