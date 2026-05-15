---
name: siyuan-sisyphus
description: Use when the user mentions sy, siyuan, SiYuan, 思源, 思源笔记, or asks to search, read, import, create, edit, append, move, delete, tag, query, or manage SiYuan notes with siyuan-sisyphus.
---

# Siyuan Sisyphus

## 概览

当用户提到 `sy`、`siyuan`、`SiYuan`、`思源`、`思源笔记` 时，按思源笔记任务处理，并优先使用本机命令 `siyuan-sisyphus`。`sy` 是触发关键词，不是假定可执行命令；实际执行前用 `command -v siyuan-sisyphus` 或 `command -v siyuan` 确认。

核心原则：先只读确认目标和影响范围，再执行写入；会修改或删除内容的操作必须获得用户明确确认。

## 快速参考

| 任务 | 优先命令 |
| --- | --- |
| 查看帮助 | `siyuan-sisyphus --help`、`siyuan-sisyphus list`、`siyuan-sisyphus help <tool> <action>` |
| 普通文档路径操作 | `siyuan-sisyphus fs ls/tree/read/write/replace/search` |
| 导入本地 Markdown | `siyuan-sisyphus fs write --path "/笔记本/标题" --markdown "$(< "file.md")" --json` |
| 搜索正文 | `siyuan-sisyphus search fulltext --query "关键词" --page-size 10 --json` |
| 结构化查询 | `siyuan-sisyphus search query-sql --stmt "SELECT ... LIMIT 20" --json` |
| 新建文档 | `siyuan-sisyphus document create --notebook <id> --path "/路径/标题" --markdown "..."` |
| 追加块 | `siyuan-sisyphus block append --parent-id <id> --data-type markdown --data "..."` |
| 读块内容 | `siyuan-sisyphus block get-kramdown --id <id>` |
| 标签 | 在 Markdown 中使用 `#标签#`，需要查询时用 `search fulltext` 或 `tag` 工具 |

## 操作流程

1. 识别意图：搜索、读取、新建、追加、替换、移动、删除、标签、SQL、反链、数据库或闪卡。
2. 查询能力：不确定字段或动作时先运行 `siyuan-sisyphus list <tool>` 或 `siyuan-sisyphus help <tool> <action>`。
3. 只读定位：优先用 `fs read/search` 或 `search fulltext` 确认路径、文档、块 ID 和匹配结果。
4. 展示计划：对 `write`、`replace`、`append`、`move`、`rm`、`find_replace` 等写操作，先说明将修改的位置和内容。
5. 等待确认：没有用户明确确认，不执行修改、删除、批量替换或移动。
6. 执行验证：写入后用只读命令检查结果，必要时说明思源索引可能短暂延迟。

## 常用命令形态

```bash
siyuan-sisyphus fs read --path "/Inbox/Weekly Note"
siyuan-sisyphus fs search --path "/Inbox" --query "周报" --json
siyuan-sisyphus notebook list --json
siyuan-sisyphus fs write --path "/其他/携程美食" --markdown "$(< "raws/携程美食.md")" --json
siyuan-sisyphus search fulltext --query "周报" --page-size 10 --json
siyuan-sisyphus document lookup --hpath "/Inbox/Weekly Note" --json
siyuan-sisyphus block append --parent-id <document-or-block-id> --data-type markdown --data "- 总结内容"
```

## 示例：导入本地 Markdown

用户：`'/root/tmp/siyuantmp/raws/携程美食.md' sy 把这个文件 加到 其他 笔记本里`

正确做法：

1. 只读确认源文件：用文件读取工具或 `test -f "raws/携程美食.md"` 确认存在，必要时抽读开头内容。
2. 只读确认笔记本：`siyuan-sisyphus notebook list --json`，确认存在名为 `其他` 的笔记本。
3. 推导目标路径：文件名去掉 `.md`，写入 `/其他/携程美食`。
4. 检查目标是否存在：`siyuan-sisyphus fs read --path "/其他/携程美食" --json`。存在时先询问覆盖、改名或跳过；不存在才创建。
5. 创建文档：`siyuan-sisyphus fs write --path "/其他/携程美食" --markdown "$(< "raws/携程美食.md")" --json`。
6. 写后验证：`siyuan-sisyphus fs read --path "/其他/携程美食" --json`。

注意：不要猜测 `--file` 参数；`fs write` 的真实形态是 `--path + --markdown`。从本地文件传入 Markdown 时，用 shell 的 `$(< "file.md")` 或先放入变量，路径含空格或中文必须加引号。

## 示例：查找并追加总结

用户：`sy 帮我查思源里关于周报的内容，并追加一条总结到 /Inbox/Weekly Note`

正确做法：

1. 只读搜索：`siyuan-sisyphus search fulltext --query "周报" --page-size 10 --json`
2. 只读确认目标：`siyuan-sisyphus fs read --path "/Inbox/Weekly Note"`
3. 需要块追加时解析文档 ID：`siyuan-sisyphus document lookup --hpath "/Inbox/Weekly Note" --json`
4. 向用户展示拟追加的 Markdown 内容并请求确认。
5. 确认后执行：`siyuan-sisyphus block append --parent-id <id> --data-type markdown --data "- 总结：..."`
6. 再读目标文档或块，确认追加成功。

## 常见错误

| 错误 | 正确做法 |
| --- | --- |
| 把 `sy` 当成必然存在的命令 | 把 `sy` 当触发词；执行前确认 `siyuan-sisyphus` 或 `siyuan` |
| 猜测 `siyuan-sisyphus search "关键词"` 这种简写 | 使用真实形态：`siyuan-sisyphus search fulltext --query "关键词"` |
| 猜测 `fs write --file` 或 `import` 命令 | 使用 `fs write --path ... --markdown "$(< "file.md")"` |
| 写入本地文件前不检查目标是否存在 | 先 `fs read --path`；存在则询问覆盖、改名或跳过 |
| 查询不存在的 `notebook ls` 帮助 | 用 `siyuan-sisyphus notebook list --json` 或 `siyuan-sisyphus list notebook` |
| 直接写入或删除 | 先只读定位，再请求确认 |
| 对普通路径过早使用 ID 级 API | 优先用 `fs`；只有块级、元数据、SQL、反链等高级需求再用专用工具 |
| SQL 查询不加限制 | `query-sql` 必须写 `LIMIT`，且只允许 `SELECT` |
| 忽略索引延迟 | 创建或编辑后搜索可能短暂滞后，必要时重试或改用直接读取 |

## 红旗

- 想在未确认路径或 ID 时写入。
- 想执行 `rm`、`mv`、`find_replace` 但用户未明确确认。
- 想把 API token 输出到回复、日志或命令示例中。
- 想编造不存在的简化命令。
- 想导入本地 Markdown 但没确认源文件和目标文档是否存在。
- 想覆盖已有文档但用户未明确同意。
- 搜索结果太多却继续批量修改。

## 基线失败与反制

| 基线表现 | 反制 |
| --- | --- |
| 能识别思源，但猜测不存在的简化命令 | 每次不确定都查 `list` 或 `help` |
| 准备先追加再验证 | 写操作前必须只读确认并请求确认 |
| 把目标路径和块 ID 混用 | 普通路径用 `fs`；块追加先 `document lookup --hpath` 获取 ID |
| 导入本地 Markdown 时猜测 `--file` 或忘记目标存在检查 | 使用 `fs write --path ... --markdown ...`，写入前 `fs read` 检查目标 |

## 配置与安全

- 配置优先级：`--url/--token` > `--profile` > 环境变量 > 当前配置 profile > 默认值。
- 常用环境变量：`SIYUAN_API_URL`、`SIYUAN_TOKEN`。
- 不要在回复中泄露 token；示例中使用 `xxx` 或环境变量。
- 自动化脚本优先加 `--json`，避免分页交互。
