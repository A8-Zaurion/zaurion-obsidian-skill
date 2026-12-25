# Zaurion Obsidian Skill Pack

这是一个面向 Zaurion 的专用 Obsidian skill 包，也可以作为任意 AI / AI Agent 接入 Zaurion 第二大脑的底层框架。

核心目标：

- AI 每次开始重要任务前，先检查并读取用户的第二大脑。
- AI 每次对话结束或阶段性完成时，主动判断是否有长期价值内容需要沉淀。
- 需要沉淀时，优先写入 Obsidian / 本地 Markdown 库，并明确告诉用户已经写入哪里。
- 这不是单次技巧，而是用户与 AI 协作的底层工作流：读库 → 工作 → 蒸馏 → 写回 → 告知。

## 安装到 Codex

把下面这个目录复制到 Codex skills 目录：

```text
Skills/zaurion-obsidian-skill
```

例如复制到：

```text
%USERPROFILE%\.codex\skills\zaurion-obsidian-skill
```

## 给其他 AI 使用

如果某个 AI 不支持 Codex skill，就直接把 `GLOBAL_FRAMEWORK.md` 发给它，或放进它的系统提示 / 项目说明 / 知识库必读文件。

## 默认 Obsidian / AI文档 路径

当前默认路径：

```text
%USERPROFILE%\Documents\AI文档
```

如果以后确认真正 Obsidian vault 是别的目录，以真实 vault 为准。

