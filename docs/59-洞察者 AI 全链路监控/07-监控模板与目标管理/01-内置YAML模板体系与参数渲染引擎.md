---
slug: /insight-monitor/monitor-management/builtin-yaml-templates-and-rendering
description: 结合 practice-service 与本机 Docker 中间件，逐行讲解 Watch 24 种监控类型、50 份内置 YAML 模板的复用机制，以及 MonitorDefinitionCatalog 的加载、参数强校验、配置渲染和脱敏预览全流程。
keywords: [洞察者, Watch, 监控模板, YAML, MonitorDefinitionCatalog, MonitorType, 参数渲染, 脱敏预览]
---

import VipInline from '@site/src/components/VipInline';

在前面两章里，我带着小伙伴把整个 Watch 后端的模块装配、首次安装初始化、登录会话和权限拦截都走了一遍。系统就绪、管理员也登录进后台之后，真正干活的第一个核心业务模块就是<span style={{color:'#213BC0'}}>**监控模板与目标管理**</span>（代码集中在 `watch-manager` 模块的 `monitor.definition`、`monitor.controller`、`monitor.service`、`monitor.entity` 和 `labels` 这几个包里）。

<VipInline />
