---
slug: /insight-monitor/telemetry-ingestion/metrics-pushgateway-and-intake-verification
description: 结合真实演练数据与源码，讲清楚 OTLP 五类指标（Gauge/Sum/Histogram/ExponentialHistogram/Summary）扁平解码与 SHA-256 序列幂等落库、Pushgateway 五秒摘要防重推送、接入向导三信号五态诊断以及本机托管 OTel Collector 生命周期管理。
keywords: [OtlpMetricDecoder, OtlpMetrics, PushgatewayController, PushMetrics, TelemetryIntakeStatus, OtelRuntime, OTLP指标解码]
---

import VipInline from '@site/src/components/VipInline';

在前面两篇里，我们已经把 OTLP 协议接入、限流审计以及日志和 Trace 的落库全过程讲完了。这一篇接着看 OTLP 指标如何落库、短任务如何推送指标，以及怎么验证接入是否成功。

<VipInline />
