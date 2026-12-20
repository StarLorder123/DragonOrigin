# LLDB Analysis

## LLDB 架构概览

LLDB 是 LLVM 项目的高级调试器，采用模块化、可扩展的架构设计。

### 源代码结构

```
lldb/
├─ include/lldb/          # 公共头文件
│  ├─ Core/               # 核心类定义
│  ├─ Target/             # 目标相关类
│  ├─ Breakpoint/         # 断点相关
│  ├─ Symbol/             # 符号处理
│  ├─ ValueObject/        # 值对象系统
│  ├─ Expression/         # 表达式求值
│  └─ ...
├─ source/                # 源代码实现
│  ├─ API/                # 公共 API (SB* 类)
│  ├─ Core/               # 核心实现
│  ├─ Target/             # 目标实现
│  ├─ Breakpoint/         # 断点实现
│  ├─ Symbol/             # 符号实现
│  ├─ Expression/         # 表达式求值
│  ├─ ValueObject/        # 值对象实现
│  ├─ Commands/           # CLI 命令实现
│  ├─ Interpreter/        # 命令解释器
│  ├─ Plugins/            # 插件系统 (40+ 类别)
│  ├─ Host/               # 平台特定代码
│  ├─ Utility/            # 通用工具
│  └─ ...
└─ tools/                 # 工具（lldb 命令行）
```

### 插件目录 (`source/Plugins/`)

```
Plugins/
├── ABI/                    # 调用约定 (17 种架构)
├── Architecture/           # 架构特定逻辑
├── Disassembler/           # 基于 LLVM 的反汇编
├── DynamicLoader/          # 共享库加载
├── ExpressionParser/       # Clang 表达式解析器
├── ObjectContainer/        # 归档格式
├── ObjectFile/             # 可执行文件格式 (ELF, Mach-O, PE)
├── OperatingSystem/        # 操作系统插件
├── Platform/               # 平台支持
├── Process/                # 进程控制 (gdb-remote, native)
├── Register/               # 寄存器定义
├── SymbolFile/             # 调试信息解析 (DWARF, PDB)
├── SymbolLocator/          # 调试文件定位
├── TypeSystem/             # 类型系统 (Clang)
└── UnwindAssembly/         # 基于汇编的栈展开
```

## LLDB 核心类层次结构

### 1. Debugger（调试器）

**文件**: `lldb/include/lldb/Core/Debugger.h`

```cpp
class Debugger : public Broadcaster,
                 public Properties,
                 public IOHandlerDelegate,
                 public std::enable_shared_from_this<Debugger> {
  // 调试器实例管理
  static Debugger::CreateInstance();
  
  // 目标管理
  TargetList &GetTargetList();
  
  // 命令解释器
  CommandInterpreter &GetCommandInterpreter();
  
  // 设置管理
  Properties &GetSettings();
  
  // ...
};
```

### 2. Target（目标）

**文件**: `lldb/include/lldb/Target/Target.h`

```cpp
class Target : public std::enable_shared_from_this<Target>,
               public ExecutionContextScope,
               public Properties {
  // 进程管理
  Process *GetProcess();
  
  // 断点管理
  BreakpointList &GetBreakpointList();
  
  // 模块列表
  ModuleList &GetImages();
  
  // 搜索过滤
  SearchFilter &GetSearchFilter();
  
  // ...
};
```

### 3. Process（进程）

**文件**: `lldb/include/lldb/Target/Process.h`

```cpp
class Process : public std::enable_shared_from_this<Process>,
                public PluginInterface,
                public ExecutionContextScope,
                public Broadcaster,
                public ProcessProperties {
  // 进程状态
  StateType GetState();
  
  // 内存操作
  size_t ReadMemory(addr_t addr, void *buf, size_t size, ...);
  size_t WriteMemory(addr_t addr, const void *buf, size_t size, ...);
  
  // 线程管理
  ThreadList &GetThreadList();
  
  // 断点站点
  BreakpointSiteList &GetBreakpointSiteList();
  
  // 继续/停止
  Status Resume();
  Status Halt();
  
  // ...
};
```

### 4. Thread（线程）

**文件**: `lldb/include/lldb/Target/Thread.h`

```cpp
class Thread : public std::enable_shared_from_this<Thread>,
               public ThreadProperties,
               public UserID,
               public ExecutionContextScope,
               public Broadcaster {
  // 栈帧管理
  StackFrameList &GetStackFrameList();
  
  // 寄存器上下文
  RegisterContext *GetRegisterContext();
  
  // 线程计划
  ThreadPlanStack &GetThreadPlanStack();
  
  // 挂起/恢复
  void Suspend();
  void Resume();
  
  // ...
};
```

### 5. StackFrame（栈帧）

**文件**: `lldb/include/lldb/Target/StackFrame.h`

```cpp
class StackFrame : public ExecutionContextScope,
                   public std::enable_shared_from_this<StackFrame> {
  enum class Kind {
    Regular,     // 常规栈帧，可访问寄存器和局部变量
    History,     // 历史栈帧，可能没有 CFA 或寄存器
    Synthetic    // 合成栈帧（如脚本生成的）
  };
  
  // 获取符号上下文
  SymbolContext *GetSymbolContext();
  
  // 获取局部变量
  ValueObjectList *GetVariableList();
  
  // 表达式求值
  ValueObject *GetValueForVariablePath(const char *var_path, ...);
  
  // ...
};
```

### 6. Breakpoint（断点）

**文件**: `lldb/include/lldb/Breakpoint/Breakpoint.h`

```cpp
class Breakpoint : public std::enable_shared_from_this<Breakpoint>,
                   public WatchpointResourceDelegate {
  // 断点位置列表
  BreakpointLocationCollection &GetLocations();
  
  // 断点选项
  BreakpointOptions &GetOptions();
  
  // 回调函数
  void AddCallback(BreakpointHitCallback callback, void *baton);
  
  // 条件
  const char *GetCondition();
  void SetCondition(const char *condition);
  
  // ...
};
```

### 7. ValueObject（值对象）

**文件**: `lldb/include/lldb/ValueObject/ValueObject.h`

```cpp
class ValueObject : public std::enable_shared_from_this<ValueObject>,
                    public ExecutionContextScope {
  // 值类型
  CompilerType GetCompilerType();
  
  // 值表示
  Value GetValue();
  
  // 子元素访问
  ValueObject *GetChildMemberWithName(const char *name);
  
  // 合成子元素
  SyntheticChildren *GetSyntheticChildren();
  
  // ...
};
```

**派生类**:

| 类名 | 功能 |
|------|------|
| `ValueObjectVariable` | 源代码变量 |
| `ValueObjectRegister` | 寄存器值 |
| `ValueObjectMemory` | 内存内容 |
| `ValueObjectConstResult` | 表达式结果 |
| `ValueObjectSynthetic` | 合成子元素 |
| `ValueObjectDynamicValue` | 动态类型解析 |

## LLDB 核心算法分析

### 1. 栈展开算法（Stack Unwinding）

**关键文件**:
- `lldb/source/Target/UnwindLLDB.cpp` - 主展开器
- `lldb/include/lldb/Target/UnwindLLDB.h`
- `lldb/source/Target/RegisterContextUnwind.cpp`
- `lldb/include/lldb/Symbol/FuncUnwinders.h`
- `lldb/source/Target/StackFrameList.cpp`

栈展开是调试器的核心功能，用于构建调用栈。

#### 核心算法流程（源码对照）

**入口点 - DoGetFrameCount()**:
```cpp
// UnwindLLDB.cpp:42
uint32_t UnwindLLDB::DoGetFrameCount() {
  if (!m_unwind_complete) {
    // 1. 添加第一帧（第 0 帧）
    if (!AddFirstFrame())
      return 0;
    
    ProcessSP process_sp(m_thread.GetProcess());
    ABI *abi = process_sp ? process_sp->GetABI().get() : nullptr;
    
    // 2. 迭代添加更多帧
    while (AddOneMoreFrame(abi)) {
      // 继续展开直到无法继续
    }
  }
  return m_frames.size();
}
```

**添加第一帧 - AddFirstFrame()**:
```cpp
// UnwindLLDB.cpp:72
bool UnwindLLDB::AddFirstFrame() {
  if (m_frames.size() > 0)
    return true;
  
  // 创建第 0 帧的游标
  CursorSP first_cursor_sp(new Cursor());
  
  // 创建寄存器上下文
  RegisterContextLLDBSP reg_ctx_sp(new RegisterContextUnwind(
      m_thread, 
      RegisterContextLLDBSP(),  // 没有下一帧
      first_cursor_sp->sctx, 
      0,  // 帧号
      *this));
  
  if (reg_ctx_sp.get() == nullptr)
    goto unwind_done;
  
  if (!reg_ctx_sp->IsValid())
    goto unwind_done;
  
  // 获取 CFA（Canonical Frame Address）
  if (!reg_ctx_sp->GetCFA(first_cursor_sp->cfa))
    goto unwind_done;
  
  // 读取 PC（程序计数器）
  if (!reg_ctx_sp->ReadPC(first_cursor_sp->start_pc))
    goto unwind_done;
  
  // 成功，保存游标
  first_cursor_sp->reg_ctx_lldb_sp = reg_ctx_sp;
  m_frames.push_back(first_cursor_sp);
  
  // 更新展开计划
  UpdateUnwindPlanForFirstFrameIfInvalid(abi);
  
  return true;

unwind_done:
  m_unwind_complete = true;
  return false;
}
```

**添加后续帧 - GetOneMoreFrame()**:
```cpp
// UnwindLLDB.cpp:113
CursorSP UnwindLLDB::GetOneMoreFrame(ABI *abi) {
  if (m_unwind_complete)
    return nullptr;
  
  CursorSP prev_frame = m_frames.back();  // 获取上一帧
  uint32_t cur_idx = m_frames.size();
  
  // 创建新游标
  CursorSP cursor_sp(new Cursor());
  
  // 创建新的寄存器上下文
  RegisterContextLLDBSP reg_ctx_sp(new RegisterContextUnwind(
      m_thread,
      prev_frame->reg_ctx_lldb_sp,  // 传入上一帧的上下文
      cursor_sp->sctx,
      cur_idx,
      *this));
  
  // 检查最大栈深度（防止无限递归）
  uint64_t max_stack_depth = m_thread.GetMaxBacktraceDepth();
  if (cur_idx >= max_stack_depth) {
    LLDB_LOGF(log, "Frame %d unwound too many frames, assuming unwind has "
                   "gone astray, stopping.", cur_idx);
    return nullptr;
  }
  
  // 验证寄存器上下文
  if (reg_ctx_sp.get() == nullptr) {
    // 尝试回退展开计划
    if (prev_frame->reg_ctx_lldb_sp->TryFallbackUnwindPlan()) {
      // 成功回退，重新尝试
      return GetOneMoreFrame(abi);
    }
    return nullptr;
  }
  
  if (!reg_ctx_sp->IsValid()) {
    if (prev_frame->reg_ctx_lldb_sp->TryFallbackUnwindPlan()) {
      return GetOneMoreFrame(abi);
    }
    return nullptr;
  }
  
  // 获取 CFA
  if (!reg_ctx_sp->GetCFA(cursor_sp->cfa)) {
    if (prev_frame->reg_ctx_lldb_sp->TryFallbackUnwindPlan()) {
      return GetOneMoreFrame(abi);
    }
    return nullptr;
  }
  
  // 验证 CFA 有效性
  if (abi && !abi->CallFrameAddressIsValid(cursor_sp->cfa)) {
    if (!reg_ctx_sp->IsTrapHandlerFrame()) {
      // 尝试切换展开计划
      if (!reg_ctx_sp->TryFallbackUnwindPlan() ||
          !reg_ctx_sp->GetCFA(cursor_sp->cfa) ||
          !abi->CallFrameAddressIsValid(cursor_sp->cfa)) {
        if (prev_frame->reg_ctx_lldb_sp->TryFallbackUnwindPlan()) {
          return GetOneMoreFrame(abi);
        }
        return nullptr;
      }
    }
  }
  
  // 读取 PC
  if (!reg_ctx_sp->ReadPC(cursor_sp->start_pc)) {
    if (prev_frame->reg_ctx_lldb_sp->TryFallbackUnwindPlan()) {
      return GetOneMoreFrame(abi);
    }
    return nullptr;
  }
  
  // 验证 PC 有效性
  if (abi && !abi->CodeAddressIsValid(cursor_sp->start_pc) &&
      !prev_frame->reg_ctx_lldb_sp->IsTrapHandlerFrame()) {
    if (prev_frame->reg_ctx_lldb_sp->TryFallbackUnwindPlan()) {
      return GetOneMoreFrame(abi);
    }
    return nullptr;
  }
  
  // 检测无限循环
  if (prev_frame->start_pc == cursor_sp->start_pc &&
      prev_frame->cfa == cursor_sp->cfa) {
    LLDB_LOGF(log, "pc of this frame is the same as the previous frame and "
                   "CFAs for both frames are identical -- stopping unwind");
    return nullptr;
  }
  
  cursor_sp->reg_ctx_lldb_sp = reg_ctx_sp;
  return cursor_sp;
}
```

#### 栈帧找不到时的处理方案

当栈展开过程中遇到问题时，LLDB 有完整的回退和错误处理机制：

**1. 回退展开计划（Fallback Unwind Plan）**

```cpp
// RegisterContextUnwind.cpp
bool RegisterContextUnwind::TryFallbackUnwindPlan() {
  // 如果已经有回退计划并且已经尝试过，不再重复
  if (m_tried_fallback)
    return false;
  
  m_tried_fallback = true;
  
  // 获取回退展开计划
  if (m_fallback_unwind_plan_sp) {
    // 切换到回退计划
    m_full_unwind_plan_sp = m_fallback_unwind_plan_sp;
    m_fallback_unwind_plan_sp.reset();
    
    // 重新初始化
    return InitializeFrame();
  }
  
  return false;
}
```

**2. 展开计划来源优先级**

```cpp
// FuncUnwinders 提供多种展开计划，按优先级尝试
class FuncUnwinders {
  // 1. EH Frame（最可靠）
  UnwindPlan *GetEHFrameUnwindPlan();
  
  // 2. DWARF Debug Frame
  UnwindPlan *GetDebugFrameUnwindPlan();
  
  // 3. Compact Unwind（macOS）
  UnwindPlan *GetCompactUnwindPlan();
  
  // 4. ARM 展开表
  UnwindPlan *GetArmUnwindPlan();
  
  // 5. 汇编分析（通过反汇编序言）
  UnwindPlan *GetAssemblyUnwindPlan();
  
  // 6. 调用点展开计划
  UnwindPlan *GetUnwindPlanAtCallSite();
  
  // 7. 架构默认值（最后手段）
  UnwindPlan *GetDefaultUnwindPlan();
};
```

**3. 错误检测和恢复**

| 错误情况 | 检测方法 | 恢复策略 |
|----------|----------|----------|
| CFA 无效 | `abi->CallFrameAddressIsValid(cfa)` | 尝试回退展开计划 |
| PC 无效 | `abi->CodeAddressIsValid(pc)` | 尝试回退展开计划 |
| 无法读取 CFA | `GetCFA()` 返回 false | 尝试回退展开计划 |
| 无法读取 PC | `ReadPC()` 返回 false | 尝试回退展开计划 |
| 无限循环 | PC 和 CFA 与前帧相同 | 停止展开 |
| 栈深度过大 | `cur_idx >= max_stack_depth` | 停止展开 |
| 寄存器上下文无效 | `IsValid()` 返回 false | 尝试回退展开计划 |
| PC 为 0 | `pc == 0 \|\| pc == 1` | 检查是否在 trap handler 上方 |

**4. 特殊帧处理**

```cpp
// RegisterContextUnwind.cpp:418
// PC 为 0 时的特殊处理
if (pc == 0 || pc == 0x1) {
  // 检查是否在 trap handler 上方
  bool above_trap_handler = false;
  if (GetNextFrame().get() && GetNextFrame()->IsValid() &&
      GetNextFrame()->IsTrapHandlerFrame())
    above_trap_handler = true;
  
  if (!above_trap_handler) {
    // 不在 trap handler 上方，标记为无效帧
    m_frame_type = eNotAValidFrame;
    return;
  }
  // 在 trap handler 上方，允许继续展开
}
```

**5. Clang Outlined 函数处理**

```cpp
// RegisterContextUnwind.cpp:71
// Clang 的 outlined 函数可能有错误的展开信息
static bool IsClangOutlinedFunction(const SymbolContext &sym_ctx) {
  llvm::StringRef name = GetSymbolOrFunctionName(sym_ctx).GetStringRef();
  if (name.starts_with("OUTLINED_FUNCTION_"))
    return true;
  return false;
}

// 对于 outlined 函数，忽略指令模拟和编译器展开计划
// 回退到架构默认值
```

**6. 架构特定的修复**

```cpp
// RegisterContextUnwind.cpp:398
// ARM 架构需要修复代码地址（去除 bit 0）
ABISP abi_sp = process->GetABI();
if (abi_sp)
  pc = abi_sp->FixCodeAddress(pc);
```

**7. 帧类型枚举**

```cpp
// RegisterContextUnwind.h:96
enum FrameType {
  eNormalFrame,        // 正常帧
  eTrapHandlerFrame,   // 信号处理/trap handler 帧
  eDebuggerFrame,      // 调试器 inferior 函数调用帧
  eSkipFrame,          // 无效帧但可能恢复
  eNotAValidFrame      // 无效帧，通常是栈底
};
```

**8. 循环栈检测**

```cpp
// RegisterContextUnwind.cpp:743
bool RegisterContextUnwind::CheckIfLoopingStack() {
  // 比较当前帧的 CFA 与下两帧的 CFA
  // 允许两帧有相同 CFA（特殊情况如信号处理），但不允许更多
  RegisterContextUnwind::SharedPtr next_frame = GetNextFrame();
  if (next_frame) {
    RegisterContextUnwind::SharedPtr next_next_frame = next_frame->GetNextFrame();
    addr_t next_next_frame_cfa = LLDB_INVALID_ADDRESS;
    if (next_next_frame && next_next_frame->GetCFA(next_next_frame_cfa)) {
      if (next_next_frame_cfa == m_cfa) {
        return true;  // 检测到循环
      }
    }
  }
  return false;
}
```

**9. 强制切换到回退计划**

```cpp
// RegisterContextUnwind.cpp:2054
// 当展开计划完全错误时，无条件切换
bool RegisterContextUnwind::ForceSwitchToFallbackUnwindPlan() {
  if (m_fallback_unwind_plan_sp == nullptr)
    return false;
  
  const UnwindPlan::Row *active_row = 
      m_fallback_unwind_plan_sp->GetRowForFunctionOffset(m_current_offset);
  
  if (active_row && active_row->GetCFAValue().GetValueType() != unspecified) {
    addr_t new_cfa;
    if (!ReadFrameAddress(..., active_row->GetCFAValue(), new_cfa) ||
        !CallFrameAddressIsValid(abi_sp, new_cfa)) {
      return false;
    }
    
    m_full_unwind_plan_sp = m_fallback_unwind_plan_sp;
    m_fallback_unwind_plan_sp.reset();
    m_registers.clear();
    m_cfa = new_cfa;
    
    return true;
  }
  return false;
}
```

**10. 日志和诊断输出**

```cpp
// RegisterContextUnwind.cpp:78
#define UNWIND_LOG_IMPL(LOG_FN, log, ...)                                      \
  LOG_FN(log, "{0}th{1}/fr{2} {3}",                                            \
         llvm::indent(std::min(m_frame_number, 100U)), m_thread.GetIndexID(),  \
         m_frame_number, llvm::formatv(__VA_ARGS__))

#define UNWIND_LOG(log, ...) UNWIND_LOG_IMPL(LLDB_LOG, log, __VA_ARGS__)
```

**关键诊断点**:

| 位置 | 诊断内容 |
|-----|---------|
| `InitializeZerothFrame` | "frame does not have a register context" |
| `InitializeZerothFrame` | "could not read CFA value" |
| `InitializeNonZerothFrame` | "could not get pc value" |
| `InitializeNonZerothFrame` | "pc is in non-executable section" |
| `CheckIfLoopingStack` | "same CFA address as next frame, assuming unwind is looping" |
| `TryFallbackUnwindPlan` | "trying to unwind with '{0}' because '{1}' failed" |
| `GetOneMoreFrame` | "unwound too many frames" |
| `GetOneMoreFrame` | "did not get CFA/PC for this frame" |

#### 关键类详解

```cpp
class UnwindLLDB {
  // 帧游标（存储展开状态）
  struct Cursor {
    SymbolContext sctx;      // 符号上下文
    addr_t cfa;              // 规范帧地址
    addr_t start_pc;         // 起始 PC
    RegisterContextLLDBSP reg_ctx_lldb_sp;  // 寄存器上下文
  };
  
  // 帧列表
  std::vector<CursorSP> m_frames;
  
  // 展开是否完成
  bool m_unwind_complete;
  
  // 获取帧数量
  uint32_t DoGetFrameCount();
  
  // 添加第一帧
  bool AddFirstFrame();
  
  // 添加更多帧
  CursorSP GetOneMoreFrame(ABI *abi);
};

class StackFrameList {
  Thread &m_thread;
  std::vector<StackFrameSP> m_frames;
  
  // 构建栈帧列表
  void CalculateFramesInRange(uint32_t start_frame, uint32_t count);
  
  // 获取指定索引的栈帧
  StackFrame *GetFrameAtIndex(uint32_t idx);
  
  // 合成尾调用帧
  void SynthesizeTailCallFrames(StackFrame &next_frame);
};

class UnwindPlan {
  // 展开计划行（描述特定偏移处的寄存器位置）
  class Row {
    class AbstractRegisterLocation;  // 寄存器保存位置
    class FAValue;                    // 帧地址值
    
    // 获取 CFA 值
    FAValue &GetCFAValue();
    
    // 获取寄存器位置
    AbstractRegisterLocation *GetRegisterInfo(uint32_t reg_num);
  };
  
  // 根据偏移获取行
  Row *GetRowForOffset(addr_t offset);
  
  // 检查计划在指定地址是否有效
  bool PlanValidAtAddress(Address addr);
  
  // 计划来源名称
  const char *GetSourceName();
};

class FuncUnwinders {
  // 缓存各种展开计划
  UnwindPlanSP m_eh_frame_plan_sp;
  UnwindPlanSP m_debug_frame_plan_sp;
  UnwindPlanSP m_assembly_plan_sp;
  UnwindPlanSP m_compact_unwind_plan_sp;
  
  // 获取调用点展开计划
  UnwindPlan *GetUnwindPlanAtCallSite(Target &target, Thread &thread);
  
  // 获取非调用点展开计划
  UnwindPlan *GetUnwindPlanAtNonCallSite(Target &target, Thread &thread);
  
  // 获取 EH Frame 展开计划
  UnwindPlan *GetEHFrameUnwindPlan(Target &target, Thread &thread);
  
  // 获取 Debug Frame 展开计划
  UnwindPlan *GetDebugFrameUnwindPlan(Target &target, Thread &thread);
  
  // 获取汇编分析展开计划
  UnwindPlan *GetAssemblyUnwindPlan(Target &target, Thread &thread);
};
```

### 2. 断点管理算法

**位置**: `lldb/source/Breakpoint/`

#### 断点解析

断点可以通过多种方式解析：
- 地址（`BreakpointResolverAddress`）
- 文件名:行号（`BreakpointResolverFileLine`）
- 函数名（`BreakpointResolverName`）
- 正则表达式（`BreakpointResolverFileRegex`）

```cpp
class BreakpointResolver {
  // 解析断点位置
  virtual void ResolveBreakpoint(SearchFilter &filter) = 0;
  
  // 创建断点位置
  BreakpointLocation *CreateLocation(Address addr);
};
```

#### 断点站点

断点位置映射到实际的断点指令：

```cpp
class BreakpointSite : public StoppointSite {
  // 断点指令
  uint8_t GetTrapOpcode();
  
  // 启用/禁用
  bool IsEnabled();
  void Enable(Status &error);
  void Disable(Status &error);
  
  // 引用计数（多个逻辑断点可共享一个物理断点）
  size_t GetOwnerCount();
};
```

### 3. DWARF 解析算法

**位置**: `lldb/source/Plugins/SymbolFile/DWARF/`

DWARF 是最常用的调试信息格式，LLDB 使用专门的插件解析。

**核心组件**:

| 组件 | 功能 |
|------|------|
| `DWARFContext` | DWARF 上下文管理 |
| `DWARFDebugInfo` | 解析 .debug_info 节 |
| `DWARFDebugLine` | 解析 .debug_line 节（行号信息） |
| `DWARFASTParserClang` | 将 DWARF 类型转换为 Clang 类型 |
| `SymbolFileDWARF` | 符号文件主入口 |

**解析流程**:
```
1. 加载 DWARF 节（.debug_info, .debug_abbrev, ...）
2. 构建 DIE（Debugging Information Entry）树
3. 解析类型、函数、变量等
4. 创建 LLDB 符号表示
```

**关键数据结构**:
```cpp
class DWARFDIE {
  // 获取 DIE 的属性
  DWARFFormValue GetAttributeValue(dwarf_attr_t attr);
  
  // 获取子 DIE
  DWARFDIE GetFirstChild();
  DWARFDIE GetSibling();
  
  // 获取标签
  dwarf_tag_t Tag();
};

class SymbolFileDWARF {
  // 解析编译单元
  void ParseCompileUnit(DWARFCompileUnit &dwarf_cu);
  
  // 解析类型
  CompilerType GetCompilerType(const DWARFDIE &die);
  
  // 查找符号
  void FindFunctions(const ConstString &name, ...);
};
```

### 4. 表达式求值算法

**位置**: `lldb/source/Expression/`

LLDB 支持在调试时求值 C++/Objective-C 表达式。

**架构**:
```
表达式字符串
    ↓
ExpressionParser (解析)
    ↓
AST (抽象语法树)
    ↓
ClangCodeGenerator (代码生成)
    ↓
JIT 编译执行
    ↓
结果
```

**关键类**:
```cpp
class ExpressionParser {
  // 解析表达式
  Status Parse(Expression &expr, ...);
};

class ClangExpressionParser : public ExpressionParser {
  // 使用 Clang 解析和编译表达式
  Status Parse(Expression &expr, ...) override;
};

class ExpressionVariable {
  // 表达式中的变量
  ValueObject *GetValueObject();
};
```

### 5. 内存读取与缓存

**位置**: `lldb/source/Target/Memory.cpp`

```cpp
class Process {
  // 带缓存的内存读取
  size_t ReadMemory(addr_t addr, void *buf, size_t size, Status &error);
  
  // 内存缓存
  class MemoryCache {
    // 缓存行
    struct CacheLine {
      addr_t GetBaseAddress() const;
      size_t GetByteSize() const;
      const uint8_t *GetBytes() const;
    };
    
    // 查找缓存
    CacheLine *GetCacheLine(addr_t addr);
    
    // 添加到缓存
    void AddCacheLine(addr_t addr, const DataBufferSP &data);
  };
};
```

### 6. ThreadPlan 系统（调试操作控制）

**位置**: `lldb/include/lldb/Target/ThreadPlan.h`

ThreadPlan 是 LLDB 实现单步执行、继续等控制操作的核心机制。它采用**计划栈**（Plan Stack）的设计模式，每个线程维护一个计划栈，通过栈的组合实现复杂的调试行为。

#### ThreadPlan 计划栈机制

```
┌─────────────────────────────────────────────────────────────┐
│                    ThreadPlan 计划栈                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  当前计划 (Current Plan) ← 栈顶                      │   │
│  │  - 处理当前的调试操作                                │   │
│  └─────────────────────────────────────────────────────┘   │
│                         ↓                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  父计划 (Parent Plan)                                │   │
│  │  - 当子计划完成时恢复                                │   │
│  └─────────────────────────────────────────────────────┘   │
│                         ↓                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  基础计划 (Base Plan) ← 栈底（始终存在）             │   │
│  │  - 处理普通的 continue/run                           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  已完成计划栈 (Completed Plan Stack)                        │
│  已丢弃计划栈 (Discarded Plan Stack)                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 计划层次结构

```
ThreadPlan (基类)
├── ThreadPlanBase              - 默认运行计划（continue）
├── ThreadPlanStepRange         - 在源代码范围内单步
│   ├── ThreadPlanStepInRange   - 步入 (step into)
│   └── ThreadPlanStepOverRange - 步过 (step over)
├── ThreadPlanStepOut           - 步出 (step out / finish)
├── ThreadPlanStepInstruction   - 单指令步进
├── ThreadPlanCallFunction      - 在目标中调用函数
├── ThreadPlanRunToAddress      - 运行到特定地址
├── ThreadPlanRunToBreakpoint   - 运行到断点
├── ThreadPlanStepThrough       - 步进通过
├── ThreadPlanStepUntil         - 步进直到
├── ThreadPlanPython            - Python 实现的计划
└── ScriptedThreadPlan          - 脚本实现的计划
```

#### 调试操作详解

##### Step In（步入）

**命令**: `step` 或 `s`

**实现类**: `ThreadPlanStepInRange`

**工作原理**:
```cpp
class ThreadPlanStepInRange : public ThreadPlanStepRange {
  // 核心逻辑：在源代码行级别步进，遇到函数调用时进入
  bool DoPlanExplainsStop(Event *event_ptr) {
    // 1. 检查是否 stopped 在新的源代码行
    // 2. 如果仍在同一行，继续执行
    // 3. 如果到达新行，停止
    // 4. 如果进入函数，保持计划继续
  }
  
  bool DoShouldStop(Event *event_ptr) {
    // 检查是否已离开原始的源代码范围
    // 如果已离开，完成计划
    return !InRange();
  }
};
```

**状态转换**:
```
Step In 开始
    ↓
推入 ThreadPlanStepInRange
    ↓
执行到下一行（可能进入函数）
    ↓
检查：是否在新行？
    ├─ 是 → 停止，弹出计划
    └─ 否 → 继续执行
```

##### Step Over（步过）

**命令**: `next` 或 `n`

**实现类**: `ThreadPlanStepOverRange`

**工作原理**:
```cpp
class ThreadPlanStepOverRange : public ThreadPlanStepRange {
  // 核心逻辑：在当前函数范围内步进，遇到函数调用时不进入
  
  bool DoWillResume(lldb::StateType resume_state, bool current_plan) {
    // 1. 获取当前源代码范围
    // 2. 在范围内设置临时断点
    // 3. 运行到下一个行边界
  }
  
  bool DoPlanExplainsStop(Event *event_ptr) {
    // 检查停止原因
    StopInfoSP stop_info = GetThread().GetStopInfo();
    
    // 如果是断点命中
    if (stop_info->GetStopReason() == eStopReasonBreakpoint) {
      // 检查是否是我们的临时断点
      if (IsOurTemporaryBreakpoint(stop_info)) {
        return true;  // 我们处理这个停止
      }
    }
    return false;
  }
  
  bool DoShouldStop(Event *event_ptr) {
    // 如果到达目标行，完成
    if (ReachedTargetLine()) {
      SetPlanComplete(true);
      return true;
    }
    return false;
  }
};
```

**状态转换**:
```
Step Over 开始
    ↓
推入 ThreadPlanStepOverRange
    ↓
在当前函数设置临时断点
    ↓
执行（不进入函数调用）
    ↓
命中临时断点或到达目标行
    ↓
停止，弹出计划
```

##### Step Out（步出）

**命令**: `finish`

**实现类**: `ThreadPlanStepOut`

**工作原理**:
```cpp
class ThreadPlanStepOut : public ThreadPlan {
  // 核心逻辑：执行完当前函数并返回到调用者
  
  bool DoWillResume(lldb::StateType resume_state, bool current_plan) {
    // 1. 获取当前帧的返回地址
    // 2. 在返回地址设置临时断点
    // 3. 继续执行
    Address return_addr = GetReturnAddress();
    SetTemporaryBreakpoint(return_addr);
  }
  
  bool DoPlanExplainsStop(Event *event_ptr) {
    // 检查是否在返回地址处停止
    addr_t current_pc = GetThread().GetRegisterContext()->GetPC();
    return current_pc == m_return_address;
  }
  
  bool DoShouldStop(Event *event_ptr) {
    // 如果到达返回地址，完成
    if (AtReturnAddress()) {
      SetPlanComplete(true);
      return true;
    }
    return false;
  }
};
```

**状态转换**:
```
Step Out 开始
    ↓
推入 ThreadPlanStepOut
    ↓
获取返回地址，设置临时断点
    ↓
执行直到返回
    ↓
命中返回地址断点
    ↓
停止，弹出计划
```

##### Continue（继续）

**命令**: `continue` 或 `c`

**实现类**: `ThreadPlanBase`

**工作原理**:
```cpp
class ThreadPlanBase : public ThreadPlan {
  // 基础计划：只是继续执行，直到遇到断点或信号
  
  bool DoShouldStop(Event *event_ptr) {
    // 检查停止原因
    StopInfoSP stop_info = GetThread().GetStopInfo();
    
    switch (stop_info->GetStopReason()) {
      case eStopReasonBreakpoint:
      case eStopReasonSignal:
      case eStopReasonException:
        return true;  // 停止并报告给用户
      
      case eStopReasonNone:
      default:
        return false;  // 继续执行
    }
  }
  
  bool DoPlanExplainsStop(Event *event_ptr) {
    // 基础计划解释所有停止
    return true;
  }
};
```

##### Stop/Interrupt（停止/中断）

**命令**: `process interrupt` 或 Ctrl+C

**实现**: `Process::Halt()`

**工作原理**:
```cpp
// Process.cpp
bool Process::Halt() {
  // 1. 发送中断信号给目标进程
  // 2. 等待进程停止
  // 3. 更新线程状态
  
  if (IsRunning()) {
    // 发送信号
    DoHalt(error);
    
    // 等待停止
    WaitForProcessToStop();
    
    // 清理计划栈
    for (ThreadSP thread : GetThreadList()) {
      thread->DiscardPlanStack();
    }
  }
}
```

#### ThreadPlan 状态机

```
                    ┌──────────────┐
                    │   创建       │
                    │  (Created)   │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
         ┌─────────│   推入栈     │
         │         │  (DidPush)   │
         │         └──────┬───────┘
         │                │
         │                ▼
         │         ┌──────────────┐
         │         │   准备恢复   │
         │         │ (WillResume) │
         │         └──────┬───────┘
         │                │
         │                ▼
         │         ┌──────────────┐
         │    ┌────│    运行中    │◄───┐
         │    │    │  (Running)   │    │
         │    │    └──────┬───────┘    │
         │    │           │            │
         │    │           ▼            │
         │    │    ┌──────────────┐    │
         │    │    │   进程停止   │    │
         │    │    │  (Stopped)   │    │
         │    │    └──────┬───────┘    │
         │    │           │            │
         │    │           ▼            │
         │    │    ┌──────────────┐    │
         │    │    │ PlanExplains │    │
         │    │    │    Stop?     │    │
         │    │    └──────┬───────┘    │
         │    │           │            │
         │    │     ┌─────┴─────┐      │
         │    │     │           │      │
         │    │     ▼           ▼      │
         │    │   Yes           No     │
         │    │    │            │      │
         │    │    ▼            │      │
         │    │ ┌────────┐     │      │
         │    │ │Should  │     │      │
         │    │ │ Stop?  │     │      │
         │    │ └───┬────┘     │      │
         │    │     │          │      │
         │    │  ┌──┴──┐       │      │
         │    │  │     │       │      │
         │    │ Yes    No      │      │
         │    │  │     │       │      │
         │    │  ▼     └───────┼──────┘
         │    │ ┌────────┐    (继续)
         │    │ │弹出计划│
         │    │ │(DidPop)│
         │    │ └────────┘
         │    │
         │    └──► 计划完成
         │
         └──► 计划丢弃
```

#### ThreadPlan 核心方法

```cpp
class ThreadPlan {
  // ===== 生命周期方法 =====
  
  // 验证计划是否有效
  virtual bool ValidatePlan(Stream *error) = 0;
  
  // 计划被推入栈时调用
  virtual void DidPush();
  
  // 计划被弹出栈时调用
  virtual void DidPop();
  
  // ===== 恢复执行 =====
  
  // 恢复前的准备
  bool WillResume(lldb::StateType resume_state, bool current_plan);
  
  // 是否停止其他线程
  virtual bool StopOthers();
  
  // 运行状态
  lldb::StateType RunState();
  
  // ===== 处理停止 =====
  
  // 计划是否解释此次停止
  bool PlanExplainsStop(Event *event_ptr);
  virtual bool DoPlanExplainsStop(Event *event_ptr) = 0;
  
  // 是否应该停止（报告给用户）
  virtual bool ShouldStop(Event *event_ptr) = 0;
  
  // 是否自动继续
  virtual bool ShouldAutoContinue(Event *event_ptr);
  
  // 是否报告停止事件
  virtual Vote ShouldReportStop(Event *event_ptr);
  
  // 即将停止时调用
  virtual bool WillStop() = 0;
  
  // ===== 计划状态 =====
  
  // 计划是否完成
  virtual bool MischiefManaged();
  
  // 设置计划完成
  void SetPlanComplete(bool success = true);
  
  // 计划是否过时
  virtual bool IsPlanStale();
  
  // ===== 控制标志 =====
  
  // 是否是控制计划
  bool IsControllingPlan();
  bool SetIsControllingPlan(bool value);
  
  // 是否可以丢弃
  virtual bool OkayToDiscard();
  void SetOkayToDiscard(bool value);
  
  // 是否是叶子计划
  virtual bool IsLeafPlan();
  
  // 是否是私有计划
  bool GetPrivate();
  void SetPrivate(bool input);
};
```

#### 调试操作命令对照表

| 命令 | 缩写 | ThreadPlan | 说明 |
|------|------|------------|------|
| `step` | `s` | ThreadPlanStepInRange | 步入，进入函数 |
| `next` | `n` | ThreadPlanStepOverRange | 步过，不进入函数 |
| `finish` | - | ThreadPlanStepOut | 执行完当前函数 |
| `continue` | `c` | ThreadPlanBase | 继续执行 |
| `stepi` | `si` | ThreadPlanStepInstruction | 单指令步进 |
| `until` | - | ThreadPlanStepUntil | 执行到指定位置 |
| `return` | - | ThreadPlanReturnValue | 强制返回 |
| `process interrupt` | - | - | 中断进程 |

#### 计划交互示例

**示例：Step Over 遇到断点**

```
1. 用户执行 step over
   └─ 推入 ThreadPlanStepOverRange

2. 执行过程中命中用户断点
   └─ ThreadPlanStepOverRange::PlanExplainsStop() → false
   └─ ThreadPlanBase::PlanExplainsStop() → true

3. ThreadPlanBase::ShouldStop() → true
   └─ 停止，报告断点命中

4. ThreadPlanStepOverRange 仍留在栈上
   └─ 用户继续 continue
   └─ ThreadPlanStepOverRange 继续执行

5. 到达目标行
   └─ ThreadPlanStepOverRange::ShouldStop() → true
   └─ 弹出，完成 step over
```

**示例：嵌套 Step**

```
1. 用户执行 step in
   └─ 推入 ThreadPlanStepInRange

2. 进入函数后，用户再执行 step out
   └─ 推入 ThreadPlanStepOut

3. 计划栈：
   ┌─────────────────────────┐
   │ ThreadPlanStepOut       │ ← 当前
   ├─────────────────────────┤
   │ ThreadPlanStepInRange   │
   ├─────────────────────────┤
   │ ThreadPlanBase          │
   └─────────────────────────┘

4. Step out 完成
   └─ 弹出 ThreadPlanStepOut
   └─ ThreadPlanStepInRange 恢复为当前

5. Step in 完成
   └─ 弹出 ThreadPlanStepInRange
   └─ ThreadPlanBase 恢复为当前
```

## LLDB 插件系统

### 插件注册机制

**位置**: `lldb/source/Core/PluginManager.cpp`

插件通过静态初始化器自动注册：

```cpp
// 插件注册示例
class ProcessGDBRemote : public Process {
public:
  static void Initialize() {
    PluginManager::GetInstance().RegisterPlugin(
      CreateInstance,
      GetPluginNameStatic,
      GetPluginDescriptionStatic
    );
  }
};
```

### 主要插件类型

| 插件类型 | 功能 | 示例 |
|----------|------|------|
| ObjectFile | 可执行文件格式 | ELF, Mach-O, PE/COFF |
| SymbolFile | 调试信息解析 | DWARF, PDB |
| Process | 进程控制 | Native, GDB Remote |
| Platform | 平台支持 | Linux, macOS, Windows |
| ABI | 调用约定 | x86_64, ARM, AArch64 |
| Architecture | 架构逻辑 | x86, ARM, MIPS |
| DynamicLoader | 共享库加载 | POSIX, Windows |
| ExpressionParser | 表达式解析 | Clang |

## 代码组织与模块关系

### LLDB 模块关系

```
┌─────────────────────────────────────────────────────────────────┐
│                         lldb (命令行工具)                        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                           API Layer                              │
│                    (SBDebugger, SBTarget, ...)                   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                         Core Layer                               │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌─────────────┐ │
│  │ Debugger  │  │  Target   │  │  Process  │  │   Thread    │ │
│  └───────────┘  └───────────┘  └───────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                       Symbol Layer                               │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌─────────────┐ │
│  │ Module    │  │  Symbol   │  │  Type     │  │  Variable   │ │
│  └───────────┘  └───────────┘  └───────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      Plugin Layer                                │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌─────────────┐ │
│  │ObjectFile │  │SymbolFile │  │  Process  │  │  Platform   │ │
│  │  (ELF/PE) │  │  (DWARF)  │  │  (GDB-R)  │  │             │ │
│  └───────────┘  └───────────┘  └───────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      Utility Layer                               │
│         (FileSpec, ArchSpec, Stream, Status, ...)                │
└─────────────────────────────────────────────────────────────────┘
```

### LLDB 类关系图

```
Debugger (1) ---> (1..*) Target
Target (1) ---> (1) Process
Process (1) ---> (1..*) Thread
Thread (1) ---> (1) StackFrameList
StackFrameList (1) ---> (*) StackFrame
StackFrame (1) ---> (1) RegisterContext

Target (1) ---> (*) Breakpoint
Breakpoint (1) ---> (*) BreakpointLocation
BreakpointLocation ---> BreakpointSite

Target (1) ---> (*) Module
Module (1) ---> (1) ObjectFile
Module (1) ---> (0..1) SymbolFile
SymbolFile ---> TypeSystem

ExecutionContext:
  持有引用: Target, Process, Thread, StackFrame
  用于在整个系统中传播调试上下文
```

### LLDB 重要设计模式

1. **共享指针**: 广泛使用 `lldb::*SP` 类型定义进行内存管理
2. **插件架构**: `PluginInterface` 基类配合注册机制
3. **事件系统**: `Broadcaster`/`Listener` 模式处理异步事件
4. **ExecutionContext**: 贯穿整个系统维护调试上下文
5. **延迟加载**: 调试信息按需加载（`SymbolFileOnDemand`）
6. **集群内存管理**: `ValueObject` 使用共享集群管理生命周期

## 调试信息消费：与 LLVM Source Level Debugging 的衔接

LLDB 作为 LLVM 生态的原生调试器，其符号解析、变量求值与栈帧还原直接消费 LLVM 编译器（详见《[LLVM Compiler Analysis](../llvm/llvm-compiler-analysis.md)》的源码级调试机制与《[DWARF 5 调试信息与实践](dwarf-debug-info-and-practice.md)》的 6 组端到端实验）在 IR → CodeGen 阶段产出的调试产物：

| LLVM 编译器产物（生产端） | 二进制/对象文件载体 | LLDB 消费端组件与处理机制 |
| --- | --- | --- |
| **Debug Records (`#dbg_value` / `#dbg_declare` / `#dbg_assign`) + `LiveDebugValues`** | DWARF `.debug_loclists` / `.debug_loc`（PC 区间到寄存器/栈槽映射） | `SymbolFileDWARF` 解析 `DW_AT_location`；`ValueObjectVariable` 按当前栈帧 PC 查找命中的位置条目 |
| **`DIExpression`（含 `DW_OP_LLVM_fragment`、`DW_OP_stack_value`）** | DWARF 位置表达式字节码 | `DWARFExpression::Evaluate()` 栈式求值器还原寄存器、内存或只读隐式值；遇到碎片化变量（SROA）按 `DW_OP_piece` / `DW_OP_bit_piece` 拼接完整对象 |
| **内联位置链（`DILocation.inlinedAt`）** | `DW_TAG_inlined_subroutine` + `DW_AT_abstract_origin` | `StackFrameList` 与 `Block` 构造虚拟内联栈帧（Inlined Frame），使 `bt` / `step in` / `step over` 在无真实物理栈帧时仍呈现源级调用栈 |
| **Name Accelerator Tables** | DWARF 5 `.debug_names` 或 Apple `.apple_names` / `.apple_types` | `DebugNamesDWARFIndex` / `AppleDWARFIndex` 直接哈希查找基名，避免像传统 `.debug_pubnames` 那样被迫全量扫描所有 CU DIE |
| **CodeView 发射层（`CodeViewDebug`）** | Windows `.pdb` / COFF `.debug$S` & `.debug$T` | `SymbolFileNativePDB` / `SymbolFilePDB` 插件无缝加载类型、局部变量位置与源码行号 |

> **优化代码调试的典型现象归因**：在 LLDB 中看到 `<variable optimized out>`，通常对应 LLVM CodeGen 阶段某 SSA 值在 SelectionDAG 中被指令融合消除、或在寄存器分配/指令调度后 `LiveDebugValues` 无法在当前 PC 所在基本块建立有效位置断言，从而在该地址区间缺失有效的 DWARF Location List 条目。

## 专业术语表

### LLDB 调试器术语

| 术语 | 英文 | 释义 |
|------|------|------|
| **调试器** | Debugger | 用于调试程序的工具，可以控制程序执行、检查变量值等。 |
| **目标** | Target | LLDB 中表示被调试程序的抽象，包含可执行文件、断点等。 |
| **进程** | Process | 运行中的程序实例，调试器通过进程插件与其交互。 |
| **线程** | Thread | 进程中的执行流。 |
| **栈帧** | Stack Frame | 函数调用在调用栈中的记录，包含局部变量、参数等信息。 |
| **调用栈** | Call Stack | 当前执行路径上所有活动栈帧的列表。 |
| **栈展开** | Stack Unwinding | 从当前执行位置回溯构建调用栈的过程。 |
| **规范帧地址** | CFA (Canonical Frame Address) | DWARF 中定义的栈帧基准地址。 |
| **断点** | Breakpoint | 程序执行暂停的位置。 |
| **断点位置** | Breakpoint Location | 断点解析后的具体地址。 |
| **断点站点** | Breakpoint Site | 实际插入断点指令的物理位置。 |
| **监视点** | Watchpoint | 当特定内存位置被访问或修改时触发的断点。 |
| **单步执行** | Stepping | 逐行或逐指令执行程序的调试操作。 |
| **步入** | Step In | 进入函数内部的单步操作。 |
| **步过** | Step Over | 执行完当前函数但不进入其内部的单步操作。 |
| **步出** | Step Out / Finish | 执行完当前函数并返回到调用者的单步操作。 |
| **值对象** | Value Object | LLDB 中表示变量值的统一接口。 |
| **表达式求值** | Expression Evaluation | 在调试时计算用户输入的表达式。 |
| **合成子元素** | Synthetic Children | 为复杂类型提供友好显示的虚拟子元素。 |
| **调试信息** | Debug Info | 编译器生成的额外信息，用于将机器码映射回源代码。 |
| **DWARF** | DWARF | 最常用的调试信息格式。 |
| **PDB** | PDB | Microsoft 的调试信息格式。 |
| **调试信息条目** | DIE | DWARF 中的基本数据单元。 |
| **调用帧信息** | CFI | 用于栈展开的信息。 |
| **行号信息** | Line Table | 将机器码地址映射到源代码行号的信息。 |
| **符号文件** | Symbol File | 包含调试信息的文件。 |
| **线程计划** | Thread Plan | LLDB 中实现单步执行等控制操作的机制。 |

### LLDB 关键源文件索引

| 组件 | 头文件位置 | 源文件位置 |
|------|-----------|-----------|
| Debugger | `include/lldb/Core/Debugger.h` | `source/Core/Debugger.cpp` |
| Target | `include/lldb/Target/Target.h` | `source/Target/Target.cpp` |
| Process | `include/lldb/Target/Process.h` | `source/Target/Process.cpp` |
| Thread | `include/lldb/Target/Thread.h` | `source/Target/Thread.cpp` |
| StackFrame | `include/lldb/Target/StackFrame.h` | `source/Target/StackFrame.cpp` |
| UnwindLLDB | `include/lldb/Target/UnwindLLDB.h` | `source/Target/UnwindLLDB.cpp` |
| Breakpoint | `include/lldb/Breakpoint/Breakpoint.h` | `source/Breakpoint/Breakpoint.cpp` |
| ValueObject | `include/lldb/ValueObject/ValueObject.h` | `source/ValueObject/ValueObject.cpp` |
| SymbolFile | `include/lldb/Symbol/SymbolFile.h` | `source/Symbol/SymbolFile.cpp` |
| UnwindPlan | `include/lldb/Symbol/UnwindPlan.h` | `source/Symbol/UnwindPlan.cpp` |
| FuncUnwinders | `include/lldb/Symbol/FuncUnwinders.h` | `source/Symbol/FuncUnwinders.cpp` |
| DWARF Parser | N/A (插件) | `source/Plugins/SymbolFile/DWARF/` |
| Expression | `include/lldb/Expression/ExpressionParser.h` | `source/Expression/ExpressionParser.cpp` |
| ThreadPlan | `include/lldb/Target/ThreadPlan.h` | `source/Target/ThreadPlan*.cpp` |

### 参考资源

- [LLDB 架构文档](https://lldb.llvm.org/architecture.html)
- [LLDB 教程](https://lldb.llvm.org/use/tutorial.html)
- [DWARF 调试格式规范](https://dwarfstd.org/)
- [LLDB GitHub 仓库](https://github.com/llvm/llvm-project/tree/main/lldb)
- [LLDB Python 脚本](https://lldb.llvm.org/use/python.html)
