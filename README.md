# Work Daily

面向存量项目开发与维护的个人工作记录、项目记忆和通用工程经验仓库。用于在不同电脑与 Codex 会话之间延续工作，而不是替代业务代码仓库。

## 入口

- [AGENTS.md](AGENTS.md)：协作规范 V1，Codex 开始工作前阅读。
- [projects/](projects/README.md)：各项目独立的记忆与每日工作进展。
- [engineering-experience/](engineering-experience/README.md)：跨项目复用的排查和工程经验。
- [templates/](templates/README.md)：项目登记、每日任务记录、经验记录模板。

## 目录结构

```text
work-daily/
├── AGENTS.md
├── README.md
├── projects/
│   └── <project-slug>/
│       ├── PROJECT.md
│       ├── memory/
│       │   ├── facts.md
│       │   └── decisions.md
│       └── daily/
│           └── YYYY-MM-DD.md
├── engineering-experience/
│   ├── debugging.md
│   ├── development.md
│   ├── architecture.md
│   └── testing.md
└── templates/
```

项目目录按真实任务需要建立，不预先创建虚假的项目和进度。Skills 继续由独立技能仓库管理，不在本仓库重复保存；现阶段仅在用户明确指定或确认时调用。

## 跨电脑续接

1. Clone 或更新本仓库，先阅读根目录 AGENTS.md。
2. 确认当前业务项目，读取对应项目的记忆和最新工作进展。
3. 按用户任务工作；任务结束后更新该项目当日记录，提炼可复用经验。
4. 同步前检查差异及敏感信息；只有明确授权或已建立明确的本仓库同步规则时，才提交和推送。

## 安全

本仓库初始化时为公开仓库。只提交允许公开、脱敏且不涉及保密义务的资料。不要存入公司业务源码、客户数据、内网地址、凭据、真实业务日志、未授权的内部架构或项目细节。若后续需要保存不宜公开的工作记录，先确认仓库可见性及公司授权；设为私有也不自动意味着允许存放公司资料。
