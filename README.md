# MyAiSKILLS

我的 Claude Code 自定义 Skill 集合。

## Skills

| Skill | 说明 |
|-------|------|
| [note-assistant](skills/note-assistant/SKILL.md) | 学习笔记助手 - 自动写入日志、格式优化、错误修正 |

## 安装方式

将 skill 文件复制到 `~/.claude/commands/` 目录即可使用：

```bash
cp skills/note-assistant/SKILL.md ~/.claude/commands/note-assistant.md
```

或创建符号链接：

```bash
ln -s /path/to/MyAiSKILLS/skills/note-assistant/SKILL.md ~/.claude/commands/note-assistant.md
```
