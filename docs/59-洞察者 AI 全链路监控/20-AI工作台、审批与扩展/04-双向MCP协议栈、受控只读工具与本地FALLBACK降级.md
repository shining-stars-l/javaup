---
slug: /insight-monitor/ai-workbench/bidirectional-mcp-protocol-and-local-fallback
description: 完整讲解 watch AI 工作台的双向 MCP（Model Context Protocol）协议实现：审批化配置与地址护栏、MCP Server 的令牌鉴权与 JSON-RPC 2.0 路由、三类受控只读工具与 /usr/bin/uptime 进程沙箱，以及 MCP Client 的 Streamable HTTP 握手、凭据防泄露与本地 FALLBACK 降级。
keywords: [洞察者, watch, AI工作台, MCP, Model Context Protocol, WorkbenchMcpController, WorkbenchMcpClient, WorkbenchMcpTools, JSON-RPC, FALLBACK降级]
---

import VipInline from '@site/src/components/VipInline';

在前面三篇里，watch 的 AI 能力主要服务于自己的浏览器工作台。不过现在很多团队手里已经有顺手的外部 AI 客户端（比如 IDE 里的 Agent 或内部值班助手），他们希望直接通过标准的 **MCP（Model Context Protocol）** 协议把 watch 当作一个安全的只读监控数据源；反过来，watch 自己的工作台会话也希望能作为 **MCP Client** 去对接外部只读 MCP Server，并在远端挂掉时兜底回退到本机工具不耽误排障。

这一篇我就把工作台里的**双向 MCP 协议栈**从配置表到协议握手、工具沙箱、本地降级完整讲解给小伙伴看。

## 双端定位、数据表与全局协作关系

先看看工作台里「MCP 工具」页签的实际形态：顶部展示 MCP Server 和 MCP 客户端的启用状态（两者默认都处于关闭态，且必须通过第 2 篇的审批流显式打开），下方允许管理员在当前调查会话范围内发起「发现工具」和「调用只读工具」：

![工作台MCP工具](/img/insight-monitor/功能如何使用/截图/33-工作台MCP工具.png)

<VipInline />
