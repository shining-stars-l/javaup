---
slug: /insight-monitor/model-invocation/three-protocol-adapters-and-sse-state-machines
description: 沿着 ProtocolModelClient 的协议分发入口，按执行顺序完整讲解 AnthropicMessagesClient、OpenAiChatCompletionsClient 与 OpenAiResponsesClient 的请求编解码、思考链无损回传、DeepSeek 关思考与推理模型温度省略，以及三套 SSE 流式状态机实现。
keywords: [ProtocolModelClient, AnthropicMessagesClient, OpenAiChatCompletionsClient, OpenAiResponsesClient, SSE状态机, 工具调用, 思考链回传, DeepSeek]
---

import VipInline from '@site/src/components/VipInline';

上一篇我们已经把 `watch-ai-core` 的跨协议底座（`ModelProtocol`、`ModelClient`/`ModelException`、`ModelText`、`ModelHttp`）全部看完了。这一篇我带着小伙伴沿着调用链继续往下走，看唯一暴露给 Spring 容器的 `ProtocolModelClient` 怎么按协议把请求路由到三个具体适配器，再逐个讲解 Anthropic Messages、OpenAI Chat Completions 和 OpenAI Responses 这三套协议的报文编解码与 SSE 流式状态机。

<VipInline />
