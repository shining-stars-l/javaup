---
slug: /insight-monitor/usage/agent-capabilities
description: 了解 Watch 的告警研判、巡检和工作台如何查询监控证据，以及 SOP、MCP、插件和人工审批的权限边界。
keywords: ["Watch Agent", "告警研判", "巡检策略", "证据引用", "配置审批", "MCP"]
title: Watch 的 Agent 能力说明
sidebar_position: 6
---

import VipInline from '@site/src/components/VipInline';

## Agent 的使用范围

本文依据 Watch 当前源码说明项目里的 Agent 能做什么、从哪里进入、会读取哪些数据、结果如何产生，以及哪些操作需要人工确认。文中“Agent”指 Watch 中调用语言模型或为 Agent 提供工具的功能集合，不代表每项功能都由语言模型自主完成。

**用途**：当你想了解 Agent 功能实际能做什么、使用哪些监控证据、哪些操作需要模型或管理员确认时，阅读本文。它补充说明告警 AI 研判、AI 巡检和 AI 工作台的对话、审批、SOP、MCP 与插件。按页面配置和使用模型请看[系统管理指南的 Agent 模型章节](<05-Agent 模型、系统设置与账号令牌.md#agent-模型>)，按菜单执行调查请看[看板、巡检与 AI 工作台](<03-看板、巡检与 AI 工作台.md#ai-工作台>)。

## Agent 功能与入口

Watch 的 Agent 能力主要用于读取已有监控证据并生成带引用的调查结论、执行限定范围的巡检、为配置变更生成待审核草稿，以及把受控的只读工具提供给 MCP 客户端。监控采集、告警计算和 SOP 步骤执行本身仍由 Watch 的确定性代码负责。 <code title="watch-ai-workbench/src/main/java/chat/javaup/watch/ai/workbench/WorkbenchModel.java#L125">WorkbenchModel.java:125</code> · <code title="watch-ai-workbench/src/main/java/chat/javaup/watch/ai/workbench/WorkbenchSops.java#L172">WorkbenchSops.java:172</code> · <code title="watch-ai-workbench/src/main/java/chat/javaup/watch/ai/workbench/WorkbenchPlugins.java#L132">WorkbenchPlugins.java:132</code>

| 能力 | 主要入口 | 是否调用语言模型 | 主要结果 |
| --- | --- | --- | --- |
| 告警 AI 研判 | 告警详情中的「AI 研判」 | 是 | 针对一条告警生成观测事实、可能原因和建议检查，并引用采样、日志或 Span |
| AI 巡检 | 「AI 巡检」中的临时巡检、巡检任务、自动研判策略 | 是 | 对指定范围内的数据执行只读查询并生成结构化巡检结果 |
| AI 工作台调查对话 | 「AI 工作台」中的调查会话 | 是 | 通过只读工具多轮查询，形成可回查证据的回答 |
| 动作草稿与审批 | AI 工作台会话中的「动作与审批」 | 草稿建议会调用模型，执行由 Watch 原生代码完成 | 生成待审核参数、预览；管理员批准后才应用注册动作 |
| 只读 SOP | AI 工作台会话中的「只读 SOP」 | 否 | 按固定步骤查询证据并保存运行状态 |
| MCP 工具 | AI 工作台会话中的「MCP 工具」或外部 MCP 客户端 | 否 | 对外提供或调用有限范围的只读工具 |
| 采集与告警插件 | AI 工作台会话中的插件配置 | 否 | 按采样或告警事件校验预设状态并记录结果 |

<VipInline />