---
slug: /insight-monitor/alert-sources/promql-periodic-query-and-window-retry
description: 深入源码解析 watch 的 PromQL 周期查询告警引擎：从 V91 版本与窗口表设计、PromqlQueryClient 的 512 KiB 响应限幅与八态严格解析、虚拟线程非阻塞异步调度与停机槽位对齐，到双版本行锁落库校验、最近有效窗口豁免清理以及单窗口幂等重试全链路。
keywords: [PromqlQueryClient, PromqlAlertWindows, PromqlAlertQueries, PromQL周期告警, 虚拟线程非阻塞查询, 八态Outcome, 窗口重试, 双版本校验]
---

import VipInline from '@site/src/components/VipInline';

在不少生产环境里，团队手里往往已经有一套现成的 Prometheus、VictoriaMetrics 或者 Thanos，里面沉淀了大量跨实例聚合指标（比如 `max(practice_queue_depth{job="practice-service"})` 或者 `sum(rate(http_requests_total{status=~"5.."}[5m]))`）。如果为了给这些聚合表达式配告警，还得让 watch 重新把所有原始指标再抓一遍，成本实在太高了。

所以我把 **PromQL 兼容查询数据源** 直接接入了监控目标体系，并在此之上构建了独立的 **PromQL 周期查询告警引擎**。先带小伙伴看四张 `practice-service` 真实联调截图，把配置、试查和周期执行记录对上号：

第一步，在监控目标里新建一个类型为「PromQL 数据源」的目标（指向本机 Prometheus 的 `http://127.0.0.1:19090/api/v1/query`）：

![新增 practice-service PromQL 数据源监控目标](/img/insight-monitor/功能如何使用/截图/135-practice-servicePromQL数据源.png)

<VipInline />
