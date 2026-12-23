---
slug: /insight-monitor/telemetry-query/service-directory-red-and-topology
description: 深入解析 Watch 服务目录实体化表结构、三源候选服务自动发现与治理决策、防死锁监控目标绑定、服务 RED 性能黄金指标计算、基于父子 Span 的自动调用链拓扑还原以及融合人工依赖边的焦点 BFS 子图裁剪。
keywords: [服务目录, 候选服务治理, RED性能指标, 服务调用链拓扑, ServiceDirectory, ServicePerformance, ServiceTopology, BFS裁剪]
---

import VipInline from '@site/src/components/VipInline';

前两篇我们把单服务日志和单条 Trace 瀑布图讲清楚了。再往上站一层，运维和架构师更关心的是全局视图：
- 平台里到底跑着多少个服务？哪些服务已经通过主动监控或 OTLP 报上了数据，但还没登记责任人和 Runbook？
- 过去 15 分钟里，每个服务的 **RED 黄金指标**（请求速率 **R**ate、错误率 **E**rrors、P95 耗时 **D**uration）跟前一个 15 分钟比是变好了还是恶化了？
- 服务之间实际发生了哪些调用？哪些是架构师声明的静态依赖，哪些是 OTLP Trace 真实观测出来的调用边，出错的那条边背后具体是哪几条 Span？

这些能力全部收在前端「应用遥测 → 服务目录与依赖」这一块，包含**服务实体、候选治理、性能与拓扑、共享标签**四个标签页：

![服务目录与依赖主界面](/img/insight-monitor/功能如何使用/截图/18-服务目录与依赖.png)

<VipInline />
