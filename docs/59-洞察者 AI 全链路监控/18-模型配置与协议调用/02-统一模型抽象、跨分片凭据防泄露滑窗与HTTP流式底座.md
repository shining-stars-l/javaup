---
slug: /insight-monitor/model-invocation/model-client-credential-window-and-http-stream
description: 详细讲解 Watch 纯 JDK HttpClient 驱动的 watch-ai-core 基础层：ModelProtocol 的三协议端点归一化与安全约束、ModelClient 统一端口与递归凭据回显校验、ModelException 六类标准故障码、ModelText 跨 SSE 分片凭据防泄露滑动缓冲器，以及 ModelHttp 单调截止时钟强杀与非流式回退解析机制。
keywords: [watch-ai-core, ModelProtocol, ModelClient, ModelException, ModelText, ModelHttp, SSE流式读取, 凭据防泄露, HttpClient]
---

import VipInline from '@site/src/components/VipInline';

上一篇里，`AgentModels.connection()` 把数据库里存好的模型配置装配成了一个运行时 `Connection` 对象，`AgentModels.test()` 拿到这个 `Connection` 之后，只调了一句 `models.test(connection)` 就把探活请求发出去了。

<VipInline />
