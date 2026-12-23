---
slug: /insight-monitor/notification/delivery-transports-and-practice-e2e
description: 结合源码讲清楚 WebhookNotifications 的虚拟线程并发投递与 10 秒 CAS 租约重试、分组载荷出站拼装、标准 Webhook 与 practice-service 联调、Angus Mail SMTP 与 Docker Mailpit 邮件实战、15 类第三方渠道签名与业务响应验收以及 AI 巡检通知复用。
keywords: [WebhookNotifications, 虚拟线程, CAS租约, WebhookSender, NoticeTransport, SMTP, Mailpit, ProviderNoticeTransport, NoticeSigning]
---

import VipInline from '@site/src/components/VipInline';

走完第 2 篇的路由与降噪引擎之后，所有需要发出去的告警（无论是逐条即时通知、还在等关窗的分组聚合通知，还是 250ms 打包好的周期重复提醒）都已经稳稳落进 `watch_webhook_delivery` 表里了。

这一篇我们就来看最后一公里——**投递执行层**。把一条数据库里的 `PENDING` 记录真正送到外网 HTTP 接收端、本地 Docker 里的 Mailpit SMTP 邮箱、或者飞书/钉钉/企业微信等 15 类第三方平台上，后端必须把五个工程问题处理妥当：

1. **多节点防重与防慢端拖垮**：两个 `NOTIFICATIONS` 进程同时扫 `watch_webhook_delivery` 怎么保证不重复发？遇到一个响应极慢甚至无响应的接收端卡住不返回，怎么保证不把整个投递线程池占满？
2. **分组窗口关窗瞬间的并发一致性**：如果某条告警刚好在窗口关闭前最后一毫秒合入 `payload`，投递线程怎么保证一定能把这条刚提交的新成员带上？
3. **精准重试分类**：哪些失败该 500ms 后自动重试，哪些失败（比如 HTTP 400、SMTP 550 邮箱不存在、人工试发 `TEST`）应该立刻停止重试标成 `FAILED`？
4. **“假 HTTP 200”陷阱**：国内很多 IM 机器人（飞书、钉钉、企业微信）即使签名错了或参数不对，HTTP 状态码依然返回 `200 OK`，真正的错误藏在 JSON 响应体里的 `errcode` / `code` 字段里，怎么统一验收？
5. **重点场景的真实闭环**：`practice-service` 内置 Webhook 接收端和本机 Docker 跑起来的 Mailpit SMTP 邮箱，真实投递一遍从数据库到收件箱到底长什么样？

下面我们照旧按真实执行顺序，把源码一段一段讲清楚。

## 虚拟线程并发、信号量背压与 10 秒 CAS 租约投递

后台异步投递的调度入口就在 `WebhookNotifications` 里：每 100ms 跑一次 `sendPending()`，结合 `Semaphore(8)` 做背压、用 JDK 虚拟线程执行器并发发请求、用乐观 CAS 抢占 10 秒租约并在投递结束后带版本号回写。

![虚拟线程并发、CAS 租约与失败重试投递机制](/img/insight-monitor/讲解/14-通知路由降噪与多渠道投递/05-虚拟线程并发、CAS租约与失败重试投递机制.drawio.png)

<VipInline />
