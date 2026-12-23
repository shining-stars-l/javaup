---
slug: /insight-monitor/telemetry-query/logs-search-live-analysis-and-deletion
description: 深入解析 Watch 应用遥测日志读链路：24 小时窗口与扫描预算护栏、JSON 属性防注入筛选、元组比较日志上下文、JDK 虚拟线程 SSE 实时日志流、12 桶趋势与错因指纹聚类、多查询集公式对比以及带 SHA-256 范围锁的两阶段手工日志删除。
keywords: [应用遥测, OTLP日志检索, SSE实时日志流, JSON_EXTRACT, 日志聚合分析, QueryFormula, 手工日志删除, watch-observability]
---

import VipInline from '@site/src/components/VipInline';

第 15 章我们已经把 OTLP 日志、Trace Span 和指标全部稳稳写进了 MySQL。数据落库只是上半场，真正遇到线上报警、要排障找根因的时候，小伙伴每天打交道最多的其实是**读链路**。

从这一章开始，我带大家顺着接口入口把 `watch-observability` 的整个查询与拓扑层分开讲。这一篇先啃**日志读链路**，一共有五个环环相扣的部分：

1. **读链路公共护栏**：24 小时窗口限制、强制索引扫描预算（`scanLimit + 1`）与只读 `REPEATABLE_READ` 快照；
2. **日志多维筛选与前后上下文**：怎么用 `JSON_QUOTE` 安全查询带点号的 OTel 属性键，怎么用元组比较精准查出一条日志紧邻的前后上下文；
3. **SSE 实时日志流（`LiveLogs`）**：怎样回扣第 15 章的提交序行锁，实现虚拟线程 + `Last-Event-ID` 零漏读 tail；
4. **日志聚合分析与多查询对比引擎**：12 桶时间趋势、`SHA2(body, 256)` 错因指纹聚类、`JSON_TABLE` 属性键候选发现，以及手写递归下降 `QueryFormula` 做双窗口对比；
5. **两阶段防误删审计任务（`LogDeletions`）**：怎样靠 15 分钟预览 + `scope_hash` 指纹 + 双重 `FOR UPDATE` 行锁，保证运维删掉的每一条日志都和预览时一模一样。

先看一眼前端「应用遥测 → 日志与 Trace」的真实筛选面板，上面每一个表单项都会对应到下面讲的后端代码：

![应用遥测基础筛选面板](/img/insight-monitor/功能如何使用/截图/14-应用遥测日志与Trace筛选.png)

<VipInline />
