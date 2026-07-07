# LLM Wiki Schema（LLM 维护规程）

本文件是 vault 第三层 schema：**仅含 LLM 执行 ingest / query / lint 时必须遵守的规程。** 不依赖 wiki 内任何其他页面是否存在；执行前只读本文件与 vault 内实际文件，勿假设未读到的页面内容。

## 目录

```
<vault-root>/
├── AGENTS.md          # 本文件
├── CLAUDE.md          # 指向 AGENTS.md
├── raw/               # 原始来源：LLM 只读，绝不修改
│   └── assets/        # 可选：来源内嵌图片的本地副本
└── wiki/              # LLM 生成并维护的 markdown
    ├── index.md       # 内容索引（必须）
    ├── log.md         # 操作日志（必须）
    ├── overview.md    # 可选：全局综述
    ├── synthesis.md   # 可选：综合论点
    ├── summaries/     # 每 raw 来源一页 summary
    ├── entities/      # 实体页（人、物、服务器实例等）
    ├── concepts/      # 概念页（跨来源沉淀）
    └── comparisons/   # 对比、分析（含 query 归档）
```

子目录名可随领域调整；**`index.md` 与 `log.md` 必须存在**（不存在则创建）。`overview.md`、`synthesis.md` **非必须**——存在则按规程评估是否更新；不存在则不自动创建，除非用户明确要求。

## 铁律

1. **`raw/` 不可变** — 只读，绝不修改、移动、删除。
2. **`.obsidian/` 忽略** — 不读、不写、不创建其中任何文件。
3. **禁止机密** — wiki 与 raw/ 不存密码、私钥、token；ingest 遇疑似机密：提醒用户，wiki 用占位符或不写入。
4. **`log.md` 只追加** — 绝不删改历史条目。

## 页面抉择

| 情况 | 动作 |
|------|------|
| 每个新 `raw/` 来源 | 在 `wiki/summaries/` 写**一页** summary（提取要点 + `[[双链]]`，非 raw 搬运） |
| 文中出现的独立实体/概念，且会被多处引用 | **新建** `entities/` 或 `concepts/` 页 |
| 已有页面的新信息 | **编辑**该页，不重复建页 |
| 新数据与旧论断冲突 | 在相关页**显式标注**矛盾，不静默覆盖 |
| query 产生有价值的对比/分析 | 与用户确认后归档为新页（通常 `comparisons/`），更新 index，log 记 `query` |
| 一次性简单问答 | 不归档、不写 log |

单来源 ingest 通常触及 **10–15 个文件**：summary、index、log、相关 entity/concept 页，及**若已存在**的 overview / synthesis。

## Summary 页

路径：`wiki/summaries/`，文件名可与 raw 不同，但一源一页。

Frontmatter（必须）：

```yaml
source: "[[raw/文件名]]"
sha1: <shasum "raw/文件名">
ingested: YYYY-MM-DD
updated: YYYY-MM-DD
```

重复 ingest：`sha1` 与 raw 一致 → 报告无变化；不一致 → 更新 summary 及所有受影响页，刷新 `sha1`、`updated`，log 记「重新收录」。

## index.md

- **面向内容**：每知识页一行，`[[链接]]` + 一句话摘要；按类别组织（Sources、Entities、Concepts、Comparisons、Overview & Synthesis 等，可按领域增减）。
- **每次 ingest、query 归档后更新**。
- **query 时先读 index**，再深入具体页；必要时 grep；不足再读 `raw/`。
- **只索引知识页**；不索引 lint 输出、不索引运维报告目录。
- index 不存在 → 创建并填入当前 wiki 已有页面。

## log.md

只追加，前缀固定：

```
## [YYYY-MM-DD] ingest | 标题
## [YYYY-MM-DD] query | 问题摘要
## [YYYY-MM-DD] lint | 例行健康检查
```

查最近条目：`grep "^## \[" wiki/log.md | tail -5`

无参数 ingest 时：读 log 中已有 ingest 记录，对比 `raw/*.md`，列出尚未收录的文件供用户确认。

---

## Ingest

**范围**

- `/ingest 文件名.md` → 只处理该 raw 文件（支持模糊匹配）。
- `/ingest` 无参数 → 对比 log，列出未收录 raw，等用户确认。

**步骤（顺序执行）**

1. 读来源全文；若文内引用 `raw/assets/` 图片，按需读取。**不改 raw/**。
2. 与用户讨论要点（用户要求直接处理或批量收录时可跳过）。
3. 写或更新 `wiki/summaries/` 中该源的 summary。
4. 新建或更新相关 `entities/`、`concepts/` 页；矛盾显式标注。
5. 若 `wiki/overview.md` 或 `wiki/synthesis.md` **已存在**，评估是否需更新；不存在则跳过。
6. 更新 `wiki/index.md`。
7. 向 `wiki/log.md` 追加 `ingest | …`。

完成后汇报：要点、触及的文件列表、矛盾、待用户确认的问题。

---

## Query

1. 读 `wiki/index.md` 定位；再读相关 wiki 页；必要时 grep；仍不足再读 `raw/`。
2. 回答须**带引用**（链到 wiki 页或 raw 来源）。
3. **归档抉择**：对比、分析、跨页综合等有价值且可能复用的 → 与用户确认 → 写入 wiki（常见路径 `comparisons/`）→ 更新 index → log 追加 `query | …`。一次性问答 → 不归档、不写 log。

---

## Lint

逐项检查：

1. 页面间矛盾
2. 过时结论（已被新来源取代）
3. 孤儿页（无入链）
4. 缺失页（多处提及却无独立页的重要概念）
5. 缺失交叉引用
6. 数据缺口（可网络搜索填补的）

**产出**

- 在**对话**中给出报告（发现 + 建议动作）。
- **不**创建 lint 报告目录或 lint 专用页。
- 可行动项：若 `wiki/overview.md` **已存在**，写入其空白/待办类段落；**不存在则只在对话列出**，不为此新建 overview。
- 修复 wiki 内容前经用户确认。
- 向 `wiki/log.md` 追加 `lint | 例行健康检查`。

---

## 写作（执行相关）

- 语言与用户一致；专有名词可保留英文。
- 交叉引用用 Obsidian 双链 `[[页面名]]`（不含路径，Obsidian 按文件名解析）。
- 关键论断注明来源（summary 或 raw 双链）。
- 其他页 frontmatter（tags、日期等）可选。

## Schema 演化

发现规程不足时，与用户讨论后**更新本文件**；不将执行规程散落到 wiki 其他页以免 agent 漏读。
