---
slug: /insight-monitor/remote-collector/assignment-lease-claim-and-result-ingestion
description: 按执行顺序详解监控目标 LOCAL/PRIVATE/POOL 三模式分配、SKIP LOCKED 无阻塞租约认领、五条件租约判活以及采集结果防死锁验收与统一落库全链路。
keywords: [租约接管, SKIP LOCKED, 独立采集器, 私有绑定, 公共采集池, 防死锁, 乐观锁版本校验]
---

import VipInline from '@site/src/components/VipInline';

上一篇我们已经把独立采集器进程拉起来了，也看到 `practice 本地采集器` 通过每秒一次的心跳顺利上线、拉取并应用了最新的轮询配置。

接下来按照真实的操作和执行顺序，就轮到最核心的业务闭环登场了：**管理员把一个监控目标分配给独立采集器之后，本机调度器怎么立刻放手？独立采集器怎么在多节点并发竞争下安全领走任务并拿到租约？测完之后结果怎么回传、怎么防死锁和陈旧脏写，并最终无缝写进我们第 09 章看过的采样表？**

这一篇我就带着小伙伴，沿着「分配模式切换 → 领单签租约 → 边缘执行与重试回传 → 管理端验收落库」这条主线，逐行讲解核心源码。

## 三种采集分配模式（`LOCAL / PRIVATE / POOL`）与切换机制

在 Watch 里，每一个监控目标都有三种采集归属方式，对应 `RemoteCollectors.Mode` 枚举：

| 模式 | 数据库 `watch_collector_target` 记录 | 谁来负责采集 | 典型适用场景 |
| --- | --- | --- | --- |
| **`LOCAL`（默认）** | 无记录（空） | 管理端进程本机 `MonitorCollectionScheduler` | 管理端网络直通的常规目标 |
| **`PRIVATE`（私有绑定）** | `mode='PRIVATE', collector_id='<id>'` | 仅限指定的某一台独立采集器 | 某隔离机房专属内网目标，只有固定那台节点连得通 |
| **`POOL`（公共采集池）** | `mode='POOL', collector_id=NULL` | 任意在线且未撤销令牌的独立采集器共同抢单 | 多节点水平扩展、高可用故障自动转移的公共目标 |

下面这张实测截图里，管理员就是把 `目标 #1（practice 独立采集）` 从默认的本机模式切换成了「私有绑定 → `practice 本地采集器 · 在线`」，并点击了「保存分配」：

![保存采集器分配与远程试探测](/img/insight-monitor/功能如何使用/截图/86-保存采集器分配与试探测.png)

<VipInline />
