---
slug: /insight-monitor/backend-architecture/maven-modules-and-startup
description: 从根目录 pom.xml 的 13 个 Maven 模块分层讲起，顺着 WatchApplication 入口、MyBatis-Plus 分页配置、Flyway 启动防崩溃拦截、Installation 初始化状态机以及存储与部署体检接口，把 Watch 后端启动的完整流程讲清楚。
keywords: [洞察者 AI 全链路监控, Watch, Maven模块, WatchApplication, FlywayMigrationStrategy, SmartInitializingSingleton, Spring Boot 4, 后端启动]
---

import VipInline from '@site/src/components/VipInline';

# 从Maven模块到后端启动

## 先看清楚根 POM 里的 13 个模块

小伙伴第一次把 `watch` 仓库拉下来，在 IDEA 里展开目录，大概率会看到十几个模块排成一列，一下子有点摸不着头脑：这么多模块，到底哪几个是真正要跑起来的进程，它们之间又是谁依赖谁呢？

<VipInline />
