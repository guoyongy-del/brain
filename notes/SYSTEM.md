# 🧠 龙爪记忆系统 - 自动归档机制

## 文件结构
```
memory/
├── SYSTEM.md              ← 本文件
├── YYYY-MM-DD.md          ← 每日笔记（原始记录）
├── summaries/             ← 周/月摘要
│   ├── YYYY-WXX.md        ← 周摘要（每周日 23:00 生成）
│   └── YYYY-MM.md         ← 月摘要（每月末 23:00 生成）
├── archive/               ← 归档
│   └── YYYY-MM/           ← 按月归档旧日记
└── task-queue/            ← 任务队列
    ├── inbox.md           ← 待办收件箱
    ├── active.md          ← 进行中任务
    └── README.md          ← 任务队列说明
```

## 自动归档规则

| 触发条件 | 动作 | 执行者 |
|---------|------|--------|
| 心跳检查 | 检查并追加当日笔记 | main |
| 每日 23:30 | 任务队列整理 | cron: task-queue-daily-cleanup |
| 周日 23:00 | 周摘要生成 + 日记归档 | cron: memory-weekly-summary |
| 月末 23:00 | 月摘要生成 + 日记归档 | cron: memory-monthly-summary |
| 周一 09:00 | 本周任务计划生成 | cron: task-queue-weekly-plan |

## MEMORY.md 维护原则

- **只保留精炼内容**：重要决策、关键关系、核心经验
- **超过 50 行时压缩**：合并相似条目，删除过时信息
- **每周审查**：周日摘要时同步审查 MEMORY.md
- **老板可随时要求更新**：说"记住这个"就直接写入
