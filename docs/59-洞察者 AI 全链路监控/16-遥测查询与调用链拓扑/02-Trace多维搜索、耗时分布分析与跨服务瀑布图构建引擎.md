---
slug: /insight-monitor/telemetry-query/trace-search-and-waterfall-investigation
description: 深入解析 Watch 应用遥测的 Trace 与 Span 双粒度检索、耗时直方图与分位统计、同服务父子 Span 结构搜索、单服务分页自动跳页、跨服务五态瀑布图重建引擎以及同请求日志与告警证据联动。
keywords: [Trace检索, Span分析, 跨服务瀑布图, TraceInvestigation, TraceSearch, 同请求日志, OTLP调用链, practice-service]
---

import VipInline from '@site/src/components/VipInline';

第 1 篇我们把日志检索、实时流和分析讲完了。实际排障里，单看一条服务日志往往只能看到“报错了”，想看清**请求从网关进来以后究竟卡在哪一跳、是哪个下游抛的 503**，就必须切到分布式 Trace 链路里看全貌。

在 Watch 的演示环境里，我特意跑了两个协作的 `practice-service` 实例来模拟真实微服务调用：
- 入口服务 **`practice-entry / local / practice`**（暴露 `GET /api/chain`），收到请求后通过 HTTP 调用下游；
- 下游服务 **`practice-downstream / local / practice`**（暴露 `GET /api/probe`），支持按场景模拟正常 `200` 或下游故障 `503`。

图里是一次正常请求（Trace ID `7516835630dee55ba0a7f2d1488b6382`）：日志里打出了 `DOWNSTREAM_OK status=200`，点开 Trace 详情后，瀑布图清清楚楚展开了跨 `practice-entry` 和 `practice-downstream` 两个服务的 **3 个 Span（1 个根，总耗时 7.066 毫秒）**：

![practice-entry 调用 practice-downstream 的正常跨服务 Trace 瀑布图](/img/insight-monitor/功能如何使用/截图/104-应用遥测正常跨服务Trace.png)

<VipInline />
