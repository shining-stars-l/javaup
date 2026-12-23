---
slug: /insight-monitor/ai-workbench/readonly-sops-diagnostics-and-plugins
description: 按执行顺序完整讲解 AI 工作台只读 SOP 剧本调度、本机 MySQL 慢查询安全诊断、以及采集/告警事件插件的水位游标消费引擎与跨模块端口装配。
keywords: [洞察者, watch, AI工作台, WorkbenchSops, WorkbenchDiagnostics, WorkbenchPlugins, PluginEvidence, 只读SOP, 事件水位游标]
---

import VipInline from '@site/src/components/VipInline';

在工作台里，并非所有重复性的巡检和核验工作都需要每次花钱调大模型。有时候运维同学就想每天固定跑一套确定性的六信号体检，或者查一下 watch 自己这台 MySQL 最近有没有超过 100ms 的慢查询，又或者一直关注着 `practice-service` 的每一次采样和告警事件，只要采样状态不符合预期就自动记一笔告警核验流水。

这一篇我就把工作台里两套不依赖大模型的**确定性只读自动化引擎**按执行顺序讲清楚：

1. **只读 SOP 剧本与本机 MySQL 诊断**：`WorkbenchSopController` → `WorkbenchSops` → `WorkbenchSopsMapper` + `WorkbenchDiagnostics` / `WorkbenchDiagnosticsMapper`；
2. **采集与告警事件插件游标引擎**：`WorkbenchPluginController` → `WorkbenchPlugins` → `WorkbenchPluginsMapper` + `PluginEvidence`（衔接第 05 章 `WorkbenchAssembly` 跨模块桥接）。

## 只读 SOP 剧本、定时排程与本机 MySQL 诊断

先看工作台里「只读 SOP」页签的实际样子：前端展示内置剧本列表（比如「日常巡检」固定串联 `alerts → metrics → logs → traces → service → topology` 六步），提供「运行 SOP」手工触发、「配置定时任务」（走第 2 篇的 `sop.schedule` 审批动作）以及历史运行记录下拉查看：

![工作台只读SOP](/img/insight-monitor/功能如何使用/截图/33-工作台只读SOP.png)

<VipInline />
