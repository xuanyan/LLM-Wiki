# LLM Wiki 脚手架

基于 [Karpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 思路的个人知识库模板：**原始来源只读存放，LLM 增量编译并维护结构化 wiki**。

## 目录结构

```
.
├── AGENTS.md          # LLM 维护规程（ingest / query / lint）
├── CLAUDE.md          # 指向 AGENTS.md
├── raw/               # 原始来源（LLM 只读，绝不修改）
│   └── assets/        # 来源内嵌图片的本地副本（可选）
└── wiki/              # LLM 生成并维护的知识层
    ├── index.md       # 内容索引（必须）
    ├── log.md         # 操作日志（必须）
    ├── overview.md    # 可选：全局综述（脚手架含初始模板）
    ├── synthesis.md   # 可选：综合论点（脚手架含初始模板）
    ├── summaries/     # 每 raw 来源一页 summary
    ├── entities/      # 实体页
    ├── concepts/      # 概念页
    └── comparisons/   # 对比与分析
```

`overview.md`、`synthesis.md` 为可选页；脚手架已含空模板，不需要时可删除，ingest 不会自动重建。

## 快速开始

1. **克隆或复制**本仓库，用 Obsidian（或其他编辑器）打开 vault 根目录。
2. **放入原始材料**：将 markdown、剪藏等写入 `raw/`（勿放密码、私钥、token）。
3. **配置 LLM Agent**：确保 Agent 能读取根目录 `AGENTS.md`（Cursor 已通过 `CLAUDE.md` 指向；其他工具可将 AGENTS.md 加入 System Prompt 或规则）。
4. **运行三大操作**：
   - `/ingest` — 收录 `raw/` 新来源，编译进 wiki
   - `/query` — 基于 wiki 问答（先读 index）
   - `/lint` — 例行健康检查

## Agent 命令

本仓库预置了 Cursor、Claude Code、Trae 的 slash 命令（均指向 AGENTS.md 对应规程）：

| 命令 | 说明 |
|------|------|
| `/ingest` | 对比 log，列出未收录 raw；或 `/ingest 文件名.md` 收录指定文件 |
| `/query` | 读 wiki 回答，有价值分析可归档 |
| `/lint` | 检查矛盾、孤儿页、缺失交叉引用等 |

其他 Agent 可直接阅读 `AGENTS.md` 执行相同流程。

## 铁律

- **`raw/` 不可变** — LLM 只读，不修改、移动、删除
- **禁止机密** — wiki 与 raw 不存密码、私钥、token
- **`log.md` 只追加** — 不删改历史条目
- **`.obsidian/` 已 gitignore** — 本地 Obsidian 配置不入库

## 参考

- Karpathy 原文：[LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- 维护规程：本仓库 **AGENTS.md**
