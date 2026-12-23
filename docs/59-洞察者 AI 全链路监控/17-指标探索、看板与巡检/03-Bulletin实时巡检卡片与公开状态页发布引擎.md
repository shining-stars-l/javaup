---
slug: /insight-monitor/metrics-dashboard/bulletin-and-public-status-page
description: 详细讲解 Watch 的 Bulletin 实时巡检卡片与对外公开状态页后端实现：五态单卡隔离状态机、匿名公开双门禁与信息脱敏边界、多目标最坏状态优先级聚合、近 N 天 UTC 按日可用率计算，以及带悲观锁递增版本号与草稿零泄露的不可变故障公告修订快照引擎。
keywords: [Bulletin巡检, BulletinController, 公开状态页, StatusPageController, StatusComponents, StatusIncidents, 可用率计算, 不可变修订快照]
---

import VipInline from '@site/src/components/VipInline';

前两篇我们已经把指标 Explore、组合公式、保存查询、自定义看板和首页值守概览全部跑通了。这一篇我们收尾第 17 章的最后两块运维展示能力——**Bulletin 实时巡检卡片**和**对外公开状态页**。

在动源码之前，我先帮小伙伴划清一个最容易看混的概念：

:::info 区分「Bulletin 巡检」和第 19 章的「AI 巡检」
左侧菜单里「Bulletin 巡检」和「AI 巡检」挨在一起，但两者的定位完全不同：
- **Bulletin 巡检**（本篇讲解，`watch-observability`）：完全不调大模型！它把运维高频查看的监控目标指标（比如 `practice-service` 的响应耗时和 HTTP 状态码）固定成一张张实时读数卡片，前端每 5 秒刷新一次，特点就是低延迟、零成本、开屏即看；
- **AI 巡检**（第 19 章讲解，`watch-ai-workbench`）：按服务三元组汇聚告警、OTLP 指标、日志、Trace 和拓扑证据，再交给配置好的 Agent 模型生成带原始证据引用的诊断报告。
:::

## Bulletin 实时巡检卡片：五态单卡隔离状态机

先看一眼真实跑起来的 `practice-service` Bulletin 巡检界面，图里挂着 `#1` 目标的两张卡片：左边是 `Practice API 响应耗时`（`probe / elapsedMillis` = `5 ms`），右边是 `Practice HTTP 状态码`（`probe / statusCode` = `200`），两张卡片底下都标着精确到秒的采样时间：

![Bulletin 巡检菜单、读数配置表单和 practice-service 两项真实读数](/img/insight-monitor/功能如何使用/截图/109-Bulletin巡检真实读数.png)

<VipInline />
