# Siyuan Sisyphus Skill

来源仓库：<https://github.com/yangtaihong59/siyuan-plugins-mcp-sisyphus>

## 作用

这个 skill 用来识别 `sy` / `siyuan` / `SiYuan` / `思源` / `思源笔记` 相关请求，并按 `siyuan-sisyphus` 的 CLI 规则处理。

## 使用前提

先安装并初始化 `siyuan-sisyphus` CLI，再让你的 AI agent 读取这个 skill。

```bash
npm i -g siyuan-sisyphus
siyuan-sisyphus init
```

`init` 会写入 SiYuan 的 API 地址和 Token；如果后续改了配置，请重新执行 `init`。

## 安装这个 skill

直接对你的 AI agent 说这句提示词即可：

> 安装 `https://github.com/gofulljs/siyuan-sisyphus-skill` 这个 skill

如果你的 agent 不支持自动安装 skill，请按它的 skill / capabilities / extensions 文档，把这个仓库安装到对应的本地 skill 目录。

## 安装后检查

- 确认 `SKILL.md` 仍在 `siyuan-sisyphus/` 目录下
- 按你的 agent 要求重新加载或重启，让新 skill 生效
- 先用只读命令验证，比如 `siyuan-sisyphus notebook list --json`

## 备注

- `sy` 只是触发词，不是默认存在的命令名
- 具体能力说明以 `SKILL.md` 为准
