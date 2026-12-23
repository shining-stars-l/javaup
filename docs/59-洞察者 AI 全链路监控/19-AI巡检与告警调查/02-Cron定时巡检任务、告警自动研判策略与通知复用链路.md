---
slug: /insight-monitor/ai-inspection/scheduled-tasks-alert-policies-and-delivery
description: 按执行顺序剖析 Watch 的两类自动化 AI 巡检触发器：InspectionTasks 的六字段时区 Cron 行锁推进、确定性回查窗口与通知渠道复用，以及 InspectionPolicies 的告警事件分组聚合、SHA-256 冷却期与单调事件水位防风暴、跨命名空间权限收窄安全护栏。
keywords: [AI定时巡检, InspectionTasks, CronExpression, 自动研判策略, InspectionPolicies, 防风暴冷却期, 通知队列复用, watch-ai-workbench]
---

import VipInline from '@site/src/components/VipInline';

上一篇咱们把 AI 只读巡检的核心执行引擎 `InspectionRuns` 和范围沙箱 `InspectionEvidence` 全部讲完了。但值班同学不可能每天守在电脑前手工点「发起只读巡检」，更常见的需求其实是这两种自动化场景：

1. **周期性定时巡检（`InspectionTasks`）**：比如每天早上 8 点半或者每隔 15 分钟，自动对 `practice-service` 跑一次只读巡检，跑完把报告链接顺手推到已经配好的 Webhook、邮件或者飞书群里；
2. **告警触发自动研判（`InspectionPolicies`）**：平时风平浪静的时候不浪费一分钱大模型 Token，一旦某个工作区、服务或者带特定标签的告警在 5 分钟内连爆 3 条以上，系统自动把这批触发告警打包送进 `InspectionRuns` 跑一份根因分析，而且必须做好冷却和防风暴，绝不能告警一多就把模型额度瞬间打穿。

新建定时巡检任务时，上面配置目标服务三元组和回查分钟数（默认 15 分钟），下面填六字段 Cron 表达式（留空就只支持手动点「立即运行」）和结果通知渠道：

![新建 AI 巡检任务表单](/img/insight-monitor/功能如何使用/截图/26-AI巡检任务表单.png)

<VipInline />
