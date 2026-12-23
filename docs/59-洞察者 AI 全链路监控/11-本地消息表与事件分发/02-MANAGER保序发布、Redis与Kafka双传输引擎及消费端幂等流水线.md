---
slug: /insight-monitor/event-dispatch/worker-loop-dual-transport-and-idempotent-consumption
description: 深入 watch-dispatch 核心引擎，按执行顺序逐行讲解 CollectionEventWorker 生命周期、MANAGER 严格保序发布、Redis Streams 与 Kafka 单分区双传输引擎，以及消费端游标 CAS、回执去重、抗乱序选单与 2 秒退避重试流水线。
keywords: [CollectionEventWorker, EventTransport, Redis Streams, Kafka单分区, 游标CAS, 消费幂等, 抗乱序, 队头阻塞, 退避重试]
---

import VipInline from '@site/src/components/VipInline';

上一篇我们已经把 `SAMPLE` 和 `ALERT` 两类事件，连同防 MVCC 自增 ID 空洞的单行锁一起，稳稳当当写进了 `watch_collection_outbox`。

<VipInline />
