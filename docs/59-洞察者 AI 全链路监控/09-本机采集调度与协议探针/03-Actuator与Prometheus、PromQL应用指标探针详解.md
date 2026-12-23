---
slug: /insight-monitor/local-collection/actuator-prometheus-and-promql-probes
description: 结合 watch-collector 源码与 practice-service 真实采样截图，按执行顺序详细讲解 ActuatorProbe 五路并发与 JVM/Gateway 钻取、PrometheusProbe 文本暴露基数守门以及 PromqlProbe 多查询截止时间预算与解析全流程。
keywords: [ActuatorProbe, Spring Boot Actuator, Spring Cloud Gateway, PrometheusProbe, PromqlProbe, JVM监控, 基数限流]
---

import VipInline from '@site/src/components/VipInline';

如果说上一篇讲的 HTTP / Sitemap / TCP / TLS 探针是在看服务“外部通不通、接口对不对”，那这一篇咱们要聊的 **Actuator、Prometheus 和 PromQL** 三大探针，就是直接把视角伸进了 Java 应用和云原生组件的肚子里——把 JVM 线程、堆内存池、微服务组件健康树、Spring Cloud Gateway 路由表，还有 Prometheus / Kafka 业务指标统统采回来。

这三个探针在 `practice-service` 和咱们本机 Docker 中间件体系里都属于最高频的核心链路。咱们依然先看真实采样截图，再顺着代码执行顺序把每一行设计拆解明白。

## Spring Boot Actuator 综合探针：`ActuatorProbe`

先放一张 `practice-service` 真实跑出来的 `practice Actuator` 最新采样截图，小伙伴仔细看里面都有哪些数据：

![Actuator 模板真实采样截图](/img/insight-monitor/功能如何使用/截图/72-Actuator模板采样.png)

<VipInline />
