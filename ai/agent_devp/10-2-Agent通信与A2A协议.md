---
title: "Agent 通信与 A2A 协议"
date: "2026-12-08 00:00:00"
categories: ["AI Agent", "架构设计"]
tags: ["AI", "Agent", "A2A", "OAuth2", "mTLS", "Token Exchange"]
---

# 前言

A2A（Agent2Agent）是跨组织、跨运行时的 Agent 之间「怎么对话、怎么验身份、怎么交凭证」的开放协议：2025 年由 Google 提出后移交 Linux 基金会托管，本篇按 v0.3 规范写（公开规范，2025）。它与 MCP 分工不同——A2A 管 Agent 之间的协作，MCP 管 Agent 到工具的调用，系统常两者都要。

# 需求

**场景**：Agent A（编排者）要调 Agent B（执行者）做支付；两者分属不同组织，中间还有一个路由 Agent C。A 必须证明「我是谁、我被谁授权、能做什么」，且支付凭证绝不能被中间的 C 看到。

**边界**：

- MCP 的工具发现与网关见 06-4，本篇只讲 Agent 之间的通信与身份。
- 本篇给协议字段与端到端序列，工具权限分级与业务侧收窄规则见 12-2。

**术语三件套**：

- **Agent 卡片（AgentCard）**：声明自己「是谁、会什么、怎么认证」的开放描述文件；类比接口的 OpenAPI 文档加一页资质说明；英文 AgentCard。
- **授权码流程（authorizationCode flow）**：有终端用户参与时，Client 先拿授权码再换 Token 的 OAuth2 分支；类比先拿取件码再换快递；英文 authorization code flow。
- **带外通道（out-of-band channel）**：不走业务消息、另开的独立传输路径；类比由专人从后门亲手交接，不走前台快递柜；英文 out-of-band channel。

# 总体流程

> 一张时序图给出「发现 AgentCard→OAuth2 授权→带 Token 调 A2A→缺凭证时带外注入→续跑」的顺序。图下只解释时序节点，字段与安全机制在后面各节。

```mermaid
sequenceDiagram
    autonumber
    participant A as Client Agent（调用方）
    participant I as IdP（授权服务）
    participant U as 用户（浏览器）
    participant C as 中间 Agent（路由）
    participant B as Server Agent（被调方）
    participant V as 凭证库 / 带外接口

    A->>B: ① 发现 AgentCard（含 securitySchemes.oauth 声明）
    U->>I: ② 登录并同意授权（A 跳转，scope=tasks:write）
    A->>I: ③ POST /token（grant_type=authorization_code, code）
    I-->>A: ④ {access_token, refresh_token, expires_in}
    A->>C: ⑤ POST /a2a，Authorization: Bearer <token>（无凭证）
    C->>B: ⑥ 转发（C 只见业务指令，看不到凭证）
    B-->>C: ⑦ TASK_STATE_AUTH_REQUIRED（need_payment_credential）
    A->>V: ⑧ 带外 HTTPS/mTLS 注入（不经过 C）
    V-->>B: ⑨ 凭证绑定 taskId，短时效 5 分钟（经验值，2026）
    A->>B: ⑩ 重发原请求
    B-->>A: ⑪ Task 结果 + 审计留痕
```

说明：

- **发现**：AgentCard 是公开描述文件，客户端据此知道该走哪套认证，不必让 Agent 自己去点浏览器。
- **授权码流程**：有终端用户参与时走它，纯机器对机器改用 `clientCredentials`，原理相同但不经浏览器；两条路都得到 Bearer Token，放在 `Authorization` 头里。
- **AUTH_REQUIRED**：被调方缺凭证时返回该状态且不执行任何操作，不暴露内部信息，是协议级的「先问再给」。
- **带外注入**：A 经独立内网 HTTPS/mTLS 直连 B 注入凭证，完全不经过 C，凭证绑定 `taskId`、用完即焚。

# 设计

## 一、AgentCard 声明身份、能力与认证三件事

A2A 的结构中心是 AgentCard：至少声明身份、能力、传输方式与认证方案。认证方案用 `securitySchemes` 描述，其中 `oauth2.flows` 给出授权端点与可用 scope——这两个端点声明的是「调用方必须先走完这套流程拿到 Token，带在 HTTP 头里才能调我」。

**表 1　AgentCard 认证声明字段表**（字段名为公开协议规范，2026；示例值为示意）

| 字段 | 格式与范围 | 示例值 | 功能 | 判定问题 |
|---|---|---|---|---|
| `securitySchemes.oauth.type` | 枚举 | `oauth2` | 声明认证类型 | 是 OAuth2 还是 API Key？ |
| `flows.authorizationCode.authorizationUrl` | URL | `https://idp.example.com/authorize` | 用户授权端点 | 有终端用户参与吗？ |
| `flows.authorizationCode.tokenUrl` | URL | `https://idp.example.com/token` | Token 兑换端点 | 端点是否强制 HTTPS？ |
| `flows.*.scopes` | 键值映射 | `tasks:read` / `tasks:write` | 权限范围清单 | 写权限是否单独授权？ |
| `interfaces` | 数组，传输协议 | Streamable HTTP / JSON-RPC | 支持的传输方式 | 与 MCP 传输是否共用网关？ |

怎么读这张表：先按「功能」确认字段解决什么问题，再用「判定问题」评审——有用户用 `authorizationCode`，无用户用 `clientCredentials`，写操作单独列 `tasks:write`。

```json
{
  "securitySchemes": { "oauth": { "type": "oauth2", "flows": { "authorizationCode": {
    "authorizationUrl": "https://idp.example.com/authorize",
    "tokenUrl": "https://idp.example.com/token",
    "scopes": { "tasks:read": "读取任务", "tasks:write": "创建与取消任务" } } } } }
}
```

## 二、mTLS 管机器身份，Bearer 管用户授权

A2A 的安全是「机器身份 + 用户授权」两层叠加，缺一层就漏。传输层 mTLS 回答「你是哪台机器」，由服务端要求客户端证书、客户端信任服务端 CA；OAuth2 的 Bearer Token 回答「这个用户授权你做什么」。

mTLS 还能在 `/token` 端点替代 `client_secret` 做客户端认证（RFC 8705，公开标准，2026），这层最容易被漏掉。合成一层会导致机器冒充合法客户端，或合法机器拿到超出用户授权的权限。

**表 2　A2A 凭据载体与绑定点表**（RFC 为公开标准，2026）

| 层 | 回答的问题 | 凭据载体 | 校验位置 | 缺了会怎样 |
|---|---|---|---|---|
| 传输层 mTLS | 你是谁（机器身份） | 客户端证书 CN / Subject | 网关或服务 TLS 握手 | 任意客户端可连，防冒充失效 |
| OAuth2 客户端认证 | 客户端是不是注册的那个 | 证书替代 `client_secret`（RFC 8705） | `/token` 端点 IdP | Token 被冒领 |
| Bearer Token | 你能干什么（用户授权） | `Authorization: Bearer` | 被调方 / 资源服务 | 越权调用，无法追溯用户 |
| 任务级绑定 | 这次调用属于哪笔任务 | `taskId` + 短时效凭证 | 被调方运行时 | 凭证被挪用到别的任务 |

怎么读这张表：四行回答四个不同问题，不能互相替代；四者是协议层视角，与 12-2 的业务四层鉴权是两套编号。

```java
// ==== 机器身份 + 用户授权双层校验 ====
/**
* 做什么：TLS 握手验客户端证书，再由 OAuth2 Resource Server 校验 JWT，最后按角色放行 /a2a。
* 为什么：只有 Bearer 没有 mTLS 时任意客户端可连；只有 mTLS 时无法追溯用户授权。
* 企业常用：证书 CN 提取身份并要求 AGENT 角色，Token 校验 scope=task:write（厂商口径，2026）。
* 可选方案：内网服务间只用 mTLS；代价：无用户级授权粒度，适合纯机器调用。
 */
http.x509(x -> x.subjectPrincipalRegex("CN=(.*?)(?:,|$)")) // 从客户端证书提取机器身份
    .oauth2ResourceServer(o -> o.jwt(jwt -> jwt.decoder(jwtDecoder()))) // 校验 Bearer Token
    .authorizeHttpRequests(a -> a.requestMatchers("/a2a").hasRole("AGENT")); // 机器身份须有 AGENT 角色
```

## 三、凭证走带外，Token 收窄到最小

中间 Agent 会看到消息里的每一个字段，也会把消息写进任务历史与审计日志——所以凭证只能走另一条路。下表把常见错法与正确做法并排，验收只看一件事：中间节点能否看到凭证。

**表 3　凭证传递错误 / 正确对照表**（示例值为经验值，2026，需按业务自测）

| 问题 | 错误做法 | 正确做法 | 中间 Agent 可见性 |
|---|---|---|---|
| OAuth2 流程 | Agent 自己点浏览器 | Client 按标准流程拿 Token 带在头里 | 只见业务指令 |
| mTLS 位置 | 只在传输层或只在 OAuth 选一个 | 传输层机器身份 + Bearer 用户授权 | 证书身份隐含在握手 |
| 凭证传递 | 塞进 DataPart 经中间 Agent 转发 | 返回 AUTH_REQUIRED → 带外注入 → 重发 | 完全看不到 |
| 凭证形式 | 长期 API Key 明文 | 按 task 绑定的短期 Token，5 分钟时效（经验值） | 无凭证可见 |
| Token 范围 | 用原始全权 Token | RFC 8693 换 audience=B、scope 收窄的 Token | 只见收窄后的结果 |

怎么读这张表：按「问题」定位担心的一类，「错误做法」是反例别照抄，「可见性」是验收口径——中间节点能看到凭证的任何方案都不合格。

Token Exchange 把「全权 Token」换成「收窄 Token」，形状如下：

```java
// ==== Token Exchange：收窄 audience 与 scope ====
/**
* 做什么：把现有用户 Token 换成 audience=Agent B、scope 仅 payment:write 的短期 Token。
* 为什么：直接传全权 Token 时泄露后能干所有事，收窄后爆炸半径最小。
* 企业常用：audience 指向目标 Agent，scope 只留本次所需，act 记委派链（公开标准，2026）。
* 可选方案：传长期 API Key；代价：泄露即全权且无法吊销，生产不接受。
 */
TokenResponse narrowed = idpClient.exchangeToken(
    existingToken, "urn:agent:b", // audience 收窄到目标 Agent
    List.of("payment:write"), // scope 只留支付写，去掉读与其他权限
    Map.of("act", agentAId)); // 委派链可审计，出问题能定位到 A
injector.inject(taskId, narrowed.accessToken()); // 经带外通道注入，不进消息
```

RFC 8693 只定义 HTTP 请求字段（`grant_type=urn:ietf:params:oauth:grant-type:token-exchange`、`subject_token`、`audience`、`scope`），`idpClient.exchangeToken` 是应用侧封装的方法名，并非框架 API。

## 四、演进按解决问题的能力划段

早期 Agent 之间靠自定义 HTTP 接口点对点对接，能力发现靠人工约定；随后出现统一的能力声明与任务状态语义（如 `TASK_STATE_AUTH_REQUIRED` 这类明确状态，2025–2026），跨组织协作有了共同语言。

当前阶段把认证与凭证治理纳入协议层，`securitySchemes` 与 Token Exchange 成为标配（公开标准，2026）。每一段都解决了上一段解决不了的问题，代价是接入方要跟着升级。

# 说明

## 案例：跨组织支付的一次安全协作

Agent A 调 Agent B 做支付，中间经过路由 Agent C：

- **发现与授权**：A 读 B 的 AgentCard，看到 `securitySchemes.oauth`，确认有用户参与，走 `authorizationCode` 流程拿到 `code` 并换 `{access_token, refresh_token, expires_in}`，scope 只申请 `tasks:write`。
- **双层校验**：B 侧 TLS 握手验客户端证书，OAuth2 Resource Server 校验 JWT，`/a2a` 要求 AGENT 角色；只有 Bearer 没有 mTLS 的请求被拒。
- **缺凭证**：C 转发的消息只有业务指令 `{action:pay, amount:980}`，B 返回 `TASK_STATE_AUTH_REQUIRED`，不执行、不暴露内部信息。
- **带外注入**：A 用 RFC 8693 换出 audience=`urn:agent:b`、scope=`payment:write` 的短期 Token，经内网 HTTPS/mTLS 直连 B 注入，绑定 `taskId`、5 分钟时效，C 全程看不到。
- **续跑留痕**：A 重发原请求，B 校验后执行支付并返回结果；审计日志记审批人、时间、结论与委派链，不记凭证明文。

## 边界

- 与 06-4 的分工：工具注册发现与工具级授权在 06-4，本篇只讲 Agent 之间的消息与身份。
- 与 12-2 / 13-1 的分工：业务侧四层鉴权与收窄规则在 12-2，网关与端点部署在 13-1，本篇只给协议字段与交换形状。
