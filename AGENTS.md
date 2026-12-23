# Agent Guide

本文档面向在本仓库中工作的 AI 助手（Claude Code、IDE 内智能体等），说明仓库结构、约定与维护流程。

## 仓库是什么

个人技术知识库（DragonOrigin），当前 **60 篇** Markdown 笔记，按「领域 → 小类」两级目录组织。笔记正文是中文，目录名 / 文件名 / H1 标题是英文。

## 目录结构

```
DragonOrigin/
├── 01-programming-languages/    # 编程语言（C、Dart、Go、JS/TS、Python、Rust）
├── 02-application-development/  # 应用开发（前端框架/构建工具/后端架构/软件工程/软件测试/项目管理）
├── 03-toolchain-debuggers/      # 工具链与调试器（VSCode/调试器/编译原理/LLVM）
├── 04-computer-systems/         # 计算机基础与系统（OS/网络/Linux/安全）
├── 05-ai-and-data/              # 人工智能与数据（机器学习/数据仓库）
├── assets/                      # 图片，按笔记英文名分目录
├── README.md                    # 项目说明与笔记索引（唯一目录）
├── CHANGELOG.md                 # 变更记录
└── .claude/skills/git-commit/   # 提交规范 skill
```

## 命名约定

- 目录名与笔记文件名：英文 kebab-case（如 `python-basics.md`、`javascript-typescript/`）。
- H1 标题：英文，与文件名语义一致。
- 笔记正文：中文，保持不变——本仓库只英文化了「结构与标题」，**不要**把正文翻译成英文（除非用户明确要求）。
- 图片目录：`assets/<笔记英文名>/`；目录内的图片文件名沿用原命名（可能含中文，无需英文化）。

## 新增一篇笔记

1. 放入对应的「领域 / 小类」目录，文件名用英文 kebab-case。
2. 文件以 `# English Title` 开头。
3. 在 `README.md` 的「笔记索引」对应小类下登记（标题 + 一句话中文描述），并更新笔记计数。
4. 如有配图：放入 `assets/<笔记英文名>/`，笔记内以 `../../assets/<笔记英文名>/<文件名>` 引用。
5. 在 `CHANGELOG.md` 当月「新增」小节追加一条（中文）。

## 链接约定

- 笔记间互引用相对 Markdown 链接：`[标题](相对路径.md)`。
- 链接目标里的空格写成 `%20`；图片路径里的空格保持原样、不编码。
- 图片统一走 `../../assets/...`，不引用外部图床。
- 改动目录或文件名后，**必须**同步修正所有指向它的站内链接与图片引用，并同步改名 `assets/<名>/` 目录。

## 维护规则

- `README.md` 的「笔记索引」是唯一目录：新增 / 删除 / 改名笔记后必须同步，并保持计数准确。
- 改名或移动笔记时，同步改 `assets/<名>/` 目录和笔记内 `../../assets/...` 引用。
- 保持 H1 为英文；不要反向把结构改回中文。
- 提交前检查无断链：`[](...)`、`![](...)` 指向的文件必须真实存在（相对路径按笔记所在目录解析）。

## 提交

遵循本地 `git-commit` skill（`.claude/skills/git-commit/`）：conventional commit 前缀 + 祈使语气 + 更新 `CHANGELOG.md`。改动多时用 `git diff` 逐文件确认，不要只看文件名。
