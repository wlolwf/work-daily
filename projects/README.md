# 独立项目记忆

在用户首次明确某个项目并允许记录时，创建一个独立项目目录。不要根据猜测认领任务归属，不要把其他项目的业务记忆用于当前项目。

```text
projects/<project-slug>/
├── PROJECT.md
├── memory/
│   ├── facts.md
│   └── decisions.md
└── daily/
    └── YYYY-MM-DD.md
```

- 登记：使用 [PROJECT.md](../templates/PROJECT.md)。
- 记忆事实：[FACTS.md](../templates/FACTS.md)。
- 技术决策：[DECISIONS.md](../templates/DECISIONS.md)。
- 每日记录：[DAILY.md](../templates/DAILY.md)。

同一项目、同一天只维护一个日报。记录当前任务的分支或版本，合并当日不同任务；下一次工作从最近进度续接。不要预建虚拟项目或虚报完成状态。业务敏感内容未经授权不得进入本仓库。跨项目可迁移的方法提炼到 [engineering-experience](../engineering-experience/README.md)。
