---
slug: /insight-monitor/telemetry-ingestion/logs-and-traces-persistence
description: 按执行顺序剖析 TelemetryIngestion 与 TelemetryAttributes 源码，讲清楚 OTLP Resource 服务身份三元组核验、七类属性递归脱敏与 16 KiB 上限、日志写入前 recordIntake 提交序排他行锁防漏读防空洞以及 Trace Span 复合主键幂等落库。
keywords: [TelemetryIngestion, TelemetryAttributes, 服务身份核验, 属性脱敏, recordIntake行锁, OTLP日志入库, OTLP Trace幂等]
---

import VipInline from '@site/src/components/VipInline';

在第 1 篇里，一条 OTLP 请求已经顺利闯过了 Gzip 双重防炸弹、JSON/Protobuf 解码、采集令牌验签、信号权限检查和双层准入限流，正式拿到一个 `OtlpReceiver.Context(identity, policy)` 和反序列化好的 Protobuf 请求体，交给了核心入库服务 **`TelemetryIngestion`**。

<VipInline />
