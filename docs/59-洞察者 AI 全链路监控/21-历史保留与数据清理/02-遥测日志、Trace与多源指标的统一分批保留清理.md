---
slug: /insight-monitor/data-retention/telemetry-logs-spans-and-metrics-retention
description: 讲解 watch-observability 模块的 HistoryRetention 五表分流调度、遥测日志与 Span 事务锁协同 AI 证据 410 过期协议、6 列覆盖索引无回表删除，以及 Pushgateway、OTLP 指标与审计表的快速分批清理源码。
keywords: [HistoryRetention, 遥测日志清理, Span覆盖索引, OTLP指标清理, Pushgateway清理, HTTP 410, 数据保留]
---

import VipInline from '@site/src/components/VipInline';

上一篇我们讲完了全局保留配置以及 `watch-manager` 模块里的监控采样表和实时事件表。这一篇我们把视角切到 `watch-observability` 模块，把剩下的 **5 张遥测与观测数据表** 的保留清理全链路讲完：

1. `watch_telemetry_log`（OTLP 遥测日志）
2. `watch_telemetry_span`（OTLP 调用链 Span）
3. `watch_push_metric`（Pushgateway 推送指标历史）
4. `watch_otlp_metric`（OTLP 推送指标历史）
5. `watch_otlp_audit`（OTLP 接收审计记录）

这 5 张表虽然都在同一个类 `HistoryRetention` 里做定时调度，但我当时并没有把它们全都按同一种方式去清理，因为它们的业务关联深度不一样：

- **遥测日志和调用链 Span** 会被第 19 章的告警 AI 调查作为原始证据直接引用，所以删之前必须先抢 `watch_retention_lock`、把本批记录加 `FOR UPDATE` 锁住、通知 AI 证据模块把对应引用标成 `expired = TRUE`，最后再精准物理删除；
- **Pushgateway 指标、OTLP 指标和 OTLP 审计日志** 没有被 AI 证据留痕表引用，所以不需要跟 `watch_retention_lock` 排队竞争，直接走各自的时间联合索引一句 `DELETE ... ORDER BY ... LIMIT` 快速切批即可。

## 一、跨模块角色装配与五表分流总览

在进入源码细节之前，我先放一张整体流程图，帮小伙伴把 `HistoryRetention` 的角色注入、双路径分流和跨模块联动关系看清楚：

![HistoryRetention五类遥测与观测数据分流清理及锁隔离架构](/img/insight-monitor/讲解/21-历史保留与数据清理/03-HistoryRetention五类遥测与观测数据分流清理及锁隔离架构.drawio.png)

<VipInline />
