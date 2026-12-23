---
slug: /insight-monitor/telemetry-ingestion/schema-protocols-and-admission
description: 梳理 watch-observability 模块边界与八张遥测接入表从 V11 到 V56 的演进脉络，结合源码讲清楚 OTLP/HTTP（Protobuf/JSON 与 Gzip 防炸弹）、OTLP/gRPC 非回环强制 TLS、统一收口中枢 OtlpReceiver、双层准入限流 OtlpAdmission 与策略审计全链路。
keywords: [OTLP接入, OtlpController, OtlpJson, OtlpGrpcServer, OtlpReceiver, OtlpAdmission, IntakePolicy, 限流审计]
---

import VipInline from '@site/src/components/VipInline';

前面第 07～14 章，我们一直在走「主动探测 → 采集分发 → 告警计算 → 通知降噪投递」这条监控主线。从这一章开始，咱们正式跨入洞察者 AI 全链路监控的另一大半江山——**应用遥测与可观测性模块 `watch-observability`**。

<VipInline />
