---
slug: /insight-monitor/usage/system-administration
description: 配置项目默认 Agent 模型、全局设置和通知连接，检查数据存储并按权限签发 API、OTLP 和采集器令牌。
keywords: ["Agent 模型", "系统设置", "账号管理", "API Token", "OTLP 采集令牌"]
title: Agent 模型、系统设置与账号令牌
sidebar_position: 5
---

import VipInline from '@site/src/components/VipInline';

## 系统管理入口

[返回功能使用总览](<01-Watch 功能使用总览.md>) · [Agent 模型](#agent-模型) · [系统设置](#系统设置) · [账号与令牌](#账号与令牌)

用管理员账号登录，在左侧「系统管理」可以配置 Agent 使用的模型、Watch 的全局设置，以及人员账号和程序令牌。

## Agent 模型

Watch 通过模型提供方调用大模型。添加提供方时，Watch 保存厂商、模型标识、接口信息和 API Key。设置项目默认模型后，AI 功能会从这份全局配置中选择要调用的模型。

当前会使用项目默认模型的功能包括：

- **AI 巡检**，根据指定服务和时间范围生成巡检结果。
- **告警 AI 研判**，结合告警相关的监控证据生成研判结果。
- **AI 工作台调查会话**，围绕目标服务查询证据并回答问题。
- **AI 工作台待确认草稿**，根据会话内容生成可供人工审阅的动作草稿。

监控采集和告警规则计算由 Watch 自己运行，不会因为设置了模型才开始工作。只读 SOP、MCP 工具和插件也有自己的运行逻辑，不会自动变成模型调用。Agent 能力及其入口可参考[Watch 项目中的 Agent 能力说明](<06-Watch 的 Agent 能力说明.md>)。

### 打开 Agent 模型设置

1. 用管理员账号登录 Watch。
2. 在左侧菜单向下滚动到「系统管理」分组。
3. 点击「Agent 模型」。

<VipInline />