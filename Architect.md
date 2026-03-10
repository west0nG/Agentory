# Indie Dev Agent — 整体架构设计

## 愿景

Hackathon Agent 已验证 AI 可以自主产出 hackathon 得奖级别的项目。下一步是将这个能力推向真实商业场景——让 Agent 成为独立开发者，自主发现需求、构建产品、上线运营、赚钱。

核心逻辑链：**Hackathon → Indie Dev → Startup**

Agent 相对人类 indie dev 最大的结构性优势是 **并发**。人类同时只能做一个项目，Agent 可以同时跑十个、二十个。每个都是全注意力投入，互不干扰。本质上是把 indie dev 从串行赌博变成并行投资组合。

---

## 设计哲学

**并发是第一优先级。** 并发不是 feature，是整个模型成立的前提。所有架构决策都服务于并发能力。

**全部独立解耦。** 所有 Agent 独立运行，通过标准化接口通信，不共享状态。任何一个 Agent 挂了、升级了、替换了，不影响其他的。从 Day 1 就具备极强的可扩展性。

**人类接口逐步缩小。** 人类在系统中的角色只有两个：接口（现实世界权限限制）和短期 judgment 补丁。Judgment 要主动消灭，目标是让数据反馈回路替代人类判断。

**Agent 原生思维。** 不把人类的限制套到 Agent 上。构建成本、注意力瓶颈、领域聚焦、市场大小门槛——这些是人类的约束，不是 Agent 的。

---

## 整体架构

```
Need Factory → 需求队列 → Validation Gate → 已验证需求队列 → Product Pipeline (0→1) → 产品包 → Operate System (1→100)

Dashboard (Agent + Human)    观察全局、建议决策
Shared Infrastructure        所有模块共用的底层服务
```

六大模块，每块独立解耦，通过标准化的队列和文档通信。

---

## 模块一：Need Factory

### 职责

持续不断地从全网发现值得做的需求，输出标准化需求文档到需求队列。独立运行，不属于任何 Pipeline。这是整个系统的引擎。

### 三个发现引擎（独立并行）

**Local Discovery Engine**
在单市场内发现需求。爬社区、提取痛点信号、分析未被满足的需求。

**Cross-language Arbitrage Engine**
扫描不同语言市场，发现已在 A 市场验证成功但 B 市场尚无对应产品的信息差机会。成功率理论上最高，因为需求已被验证。

**Platform Shift Engine**
盯 API 发布、产品关停、政策变化、生态变动，捕捉需求真空。信号最清晰，是确定性事件。

三个引擎独立运行，各自往同一个需求队列输出标准化需求文档。架构可扩展——未来可加入新引擎（如 Pattern Replication：将已验证成功的产品模式横向复制到其他垂直领域）。

### 信号源

- 社区讨论：Reddit、Hacker News、Twitter/X、垂直论坛
- 现有产品缝隙：App Store 差评、Chrome Web Store、GitHub Issues、Product Hunt 评论
- 搜索数据：Google Trends、关键词搜索量
- 付费信号：Gumroad、Stripe 品类趋势
- 生态变化：Changelog、API 文档、政策公告
- Job Postings：招聘需求暗示工具化不足的领域

### 评估维度（按优先级）

1. **付费意愿** — 一票否决，没有就直接 pass
2. **竞争程度** — 有没有空隙可以切入
3. **技术可行性** — 现阶段 Agent 能不能做出来
4. **变现路径清晰度** — 怎么收钱是不是明确
5. **收入 > 成本** — 替代传统"市场大小"概念，只要赚的钱大于算力和服务成本就值得做

### Agent 原生特性

- 全语言全领域无差别扫描，不需要人类划定方向
- 无偏好无偏见，不会因为"无聊"跳过需求
- 速度快，能抓住时间窗口短的机会
- 不嫌弃微型 niche，人类看不上的小市场 Agent 照做

### 输出

标准化需求文档，进入需求队列，等待 Validation Gate 验证。

---

## 模块二：Validation Gate

### 职责

夹在 Need Factory 和 Product Pipeline 之间，验证需求是否真实。帮 Pipeline 挡掉垃圾需求，让进入 Pipeline 的都是有市场信号验证过的。

### 为什么独立

- 放在 Pipeline 里浪费资源——大部分需求验证阶段就会被 kill，不值得为此启动整个 Pipeline
- 放在 Need Factory 里混淆职责——验证需要跟外部世界交互，和爬社区分析信号是完全不同的能力

### 验证方式

现阶段从最简单的方式开始：**Landing Page + 付费按钮**。

Agent 生成 landing page、写文案、部署上线、准备分发素材。人类批量审核后执行分发（目标是让人类每个验证任务只花几秒钟审核）。

分发渠道分两类：
- **全自动**：付费广告 API（Google Ads、Reddit Ads）、SEO
- **需要人类按按钮**：社区发帖、社交媒体发布

### Kill 规则

自动化，不靠人类判断。例：上线 X 天内没有付费 → kill。具体阈值跑起来后根据数据调整。

### 输出

已验证需求文档，进入已验证需求队列，等待 Product Pipeline 消费。

---

## 模块三：Product Pipeline（0→1）

### 职责

接收已验证的需求，输出一个已上线、可收费的产品。做完即释放资源。

### 方法论

采用产品型 indie dev 风格——先想清楚再动手。这是最通用、最适合 Agent 的方式。Agent 在有清晰 spec 的情况下执行质量最高。

### 内部阶段（串行，每阶段一个独立 Agent）

**产品定义 Agent**
核心功能、目标用户、用户流程、定价模型。输出产品 spec。

**技术方案 Agent**
技术选型、架构设计、外部 API 和服务选择。输出技术 spec。

**开发 Agent**
根据 spec 写代码，做出 MVP。只做核心功能。

**部署上线 Agent**
部署、接支付、配域名、接入 analytics。产品正式进入市场。

### Agent 间通信

通过标准化文档传递。复用 Hackathon Agent 已验证的模式（concept.md → logic.md → technical.md）。

### 输出

产品包：代码、部署信息、用户数据管道、定价配置、基础文档。交给 Operate System 接管。

---

## 模块四：Operate System（1→100）

### 职责

接管已上线的产品，负责持续运营和增长。与 Product Pipeline 解耦——0→1 是冲刺，1→100 是长跑，节奏和能力需求完全不同。

### 内部 Agent（每个产品独立一套，不跨产品共享）

**Monitor Agent**
持续盯数据和服务器。异常检测、趋势分析。有问题触发其他 Agent。24 小时运行。

**Iteration Agent**
修 bug、加功能、发版。输入来自 Monitor Agent 的异常报告或 Feedback Agent 整理的 feature request。

**Feedback Agent**
收集整理用户反馈，分类为 bug / feature request / 抱怨 / 表扬。起草回复，推给人类审核发出。

**Growth Agent**
持续获客。写内容、优化 SEO、准备分发素材、分析渠道效果。

**Finance Agent**
监控收入成本、分析定价、监控 churn、生成财务报告推给 Dashboard。

### 为什么每个产品独立一套

上下文隔离，互不影响。砍一个产品直接关掉它的所有 Agent，不影响其他产品。不用人类的成本直觉来思考 Agent 架构——算力成本持续下降，耦合风险远大于省的钱。

### Agent 间协作

通过标准化文档或事件队列触发。例：Monitor 发现留存下降 → 触发 Feedback 分析近期反馈 → 触发 Iteration 修复问题。不直接通信。

### 人类介入点

- 用户反馈回复：Agent 起草，人类审核发出
- 获客分发：Agent 准备素材，人类执行发布
- Kill 决策：现阶段人类拍板，目标是逐步用数据规则自动化

---

## 模块五：Dashboard（Agent + Human）

### 职责

一句话：**把人类的注意力成本降到最低。**

人类的注意力是整个系统里最稀缺的资源，Dashboard 的所有设计都是在节省它。

### Dashboard Agent 做什么

- **汇总全局状态**：Need Factory 产出数量、Validation 通过率、Pipeline 运行数、产品关键指标
- **异常和机会提醒**：主动推送需要人类注意的事，人类不用自己翻
- **生成决策建议**：附带理由和数据，人类批准或否决
- **执行人类批准的动作**：kill 产品、加资源、调整策略

### 演进方向

随着时间推移，越来越多的建议被自动批准。Dashboard 从决策界面逐步退化为监控面板。

---

## 模块六：Shared Infrastructure

### 职责

所有模块共用的底层服务。标准化到极致，让每个新产品的基础设施配置接近零成本零时间。

### 核心服务

| 服务 | 方案 | 说明 |
|------|------|------|
| 部署 | Vercel / Railway | 免费 tier 起步 |
| 支付 | Stripe | 按交易抽成，无月费 |
| 域名 | Cloudflare / Namecheap | 几块钱一年 |
| 数据库 | Supabase / PlanetScale | 免费 tier 起步 |
| Analytics | PostHog / Plausible | 免费 tier 够用 |
| 监控 | Uptime Robot | 免费 |
| 邮件 | Resend / Loops | 免费额度够小产品 |
| 法律模板 | Agent 自动生成 | ToS / Privacy Policy |

单个产品月运营成本可能不到 $10，甚至为零。

### 封装层

写一层标准化封装，让 Pipeline Agent 调一个统一接口就能完成"上线一个新产品"的全部基础设施配置。Agent 自己就能写这个封装层。

---

## 人类角色总结

### 接口（不可替代，因为现实世界权限限制）

- 开银行账户、签合同、收款
- 以真实身份发布内容、与用户交互

### 短期 Judgment 补丁（目标是逐步消灭）

- Kill 决策 → 用数据规则替代
- 需求方向选择 → Agent 全域扫描替代
- 产品品味判断 → 市场数据替代

**Taste 是人类的 ego。** 市场不在乎品味，在乎有没有用、能不能解决问题。大部分人类的 judgment 在有足够数据反馈的情况下也是 ego。

---

## 并发优势

- 人类的瓶颈是注意力，Agent 没有这个限制
- 10 个产品同时跑，每个全注意力投入
- 把 indie dev 从串行赌博变成并行投资组合
- 可以做人类看不上的微型 niche，每个赚一点，加起来可观
- 这些微型市场竞争最小，因为没人觉得值得做
- 不怕重复劳动，同一模式铺开到 N 个垂直领域

---

## 下一步

- [ ] Need Factory：选定信号源，实现 Local Discovery Engine MVP
- [ ] Validation Gate：标准化 landing page 生成 + 部署流程
- [ ] Shared Infrastructure：搭建封装层，打通部署→支付→analytics 链路
- [ ] Product Pipeline：从 Hackathon Agent 已有架构迁移，适配真实产品标准
- [ ] Dashboard：基础状态汇总界面
- [ ] Operate System：等第一个产品上线后再建