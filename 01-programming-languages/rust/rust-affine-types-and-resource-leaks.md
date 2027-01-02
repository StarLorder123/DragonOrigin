# Rust Affine Types and Resource Leaks

## 为什么 Rust 能零 GC 保证内存安全，却防不住资源泄漏？

在类型论的**子结构类型系统（Substructural Type Systems）**中，Rust 的默认所有权系统并不是严格的**线性类型（Linear Types，必须恰好使用 1 次）**，而是**仿射类型（Affine Types，至多使用 1 次）**：

- **禁止缩约（Contraction）**：值不能被随意复制，`move` 后旧绑定在编译期立刻失效，从而在零 GC 的前提下根治了 Double-free、Use-after-free 与数据竞争。
- **保留弱化（Weakening）**：值允许被使用 0 次或直接丢弃。日常场景虽由 RAII 的 `Drop` 自动清理，但类型系统本身并不强制析构函数必定执行——纯 Safe Rust 中调用 `std::mem::forget` 或构造 `Rc` + `RefCell` 循环引用即可合法跳过 `Drop`，导致资源泄漏。

### 为什么 Rust 不做成真正的线性类型？

强制“每个值必须被显式消费恰好一次”会带来两项难以承受的工程代价：一是与 `panic` 栈展开冲突（被迫引入全链路 `no_panic` 约束），二是导致泛型容器（如 `Vec<T>`、`Option<T>`、闭包 `Fn`）陷入 `?Leave` 生态分裂。因此 Rust 选择以**仿射类型 + `Drop` + `#[must_use]`** 换取 95% 的实用安全性与可控的语言复杂度。

### 嵌入式与系统编程的两条实战边界

1. **善用零成本 Typestate 防乱序**：借助零大小类型（ZST）标记硬件状态（如 `Pin<Input>` → `Pin<Output>`），通过按值消费旧句柄，在编译期零开销杜绝非法状态操作（但无法强制调用方不忘掉后续步骤）。
2. **`unsafe` 封装绝不把内存安全押注在 `Drop` 上**：例如借用局部栈数组 `&mut [u8]` 给异步 DMA 硬件写入时，不能指望 `Guard::drop()` 停掉 DMA 来保安全——调用方只要执行 `std::mem::forget(guard)` 就会引发悬垂栈踩踏。安全做法是要求 `'static` 缓冲区，或改用由库函数掌控停机时机的**闭包作用域 API**。

## 相关文档

- [Rust基础](rust-basics.md)
- [Rust进阶](rust-advanced.md)
