# 📋 龙爪任务队列管理系统

## 任务状态流转
```
[INBOX] → [ACTIVE] → [DONE]
    │         │
    └→ [WAITING] (等待外部依赖)
```

## 任务格式
```markdown
## Task: [任务名]
- ID: [唯一ID]
- 状态: inbox|active|waiting|done
- 优先级: HIGH/MEDIUM/LOW
- 创建时间: YYYY-MM-DD HH:MM
- 截止时间: YYYY-MM-DD (可选)
- 负责人: [Agent ID]
- 依赖: [前置任务ID]
- 描述: [任务描述]
```

## 自动整理规则
| 触发条件 | 动作 | 频率 |
|---------|------|------|
| inbox 有新任务 | 通知龙爪 | 即时 |
| active 任务超时 | 标记警告 | 心跳检查 |
| 每日结束 | 生成任务日报 | cron 23:00 |
| 周一 09:00 | 生成本周任务计划 | cron |
