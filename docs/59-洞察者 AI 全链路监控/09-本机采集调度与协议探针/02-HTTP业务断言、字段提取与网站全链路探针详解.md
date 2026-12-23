---
slug: /insight-monitor/local-collection/http-assertion-extraction-and-web-probes
description: 结合 watch-collector 源码与 practice-service 真实采样截图，按执行顺序详细讲解 HttpProbe 23 类协议总路由、HTTP 轻量与有界断言双路径、防凭据回显过滤、ResponseExtraction 多格式字段提取以及 Sitemap、TCP 与 TLS 证书探针。
keywords: [HttpProbe, HTTP业务断言, JSONPath提取, XPath防XXE, 防凭据回显, SitemapProbe, TlsCertificateProbe, TcpProbe]
---

import VipInline from '@site/src/components/VipInline';

上一篇咱们走到虚拟线程调用 `probe.probe(task.type(), ...)` 这一步。这一篇我们就直接推开 `HttpProbe` 的大门——它既是整个平台 **23 类主动探测协议的总路由器**，同时自己也直接承接最核心的标准 HTTP / HTTPS 探测、正文关键词断言、JSON Pointer 断言和 JSONPath / XPath / Key-Value 多字段业务提取。

<VipInline />
