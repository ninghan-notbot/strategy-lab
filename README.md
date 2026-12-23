# Strategy Lab

**A strategy research and validation platform for individual quantitative investors.**
面向个人量化投资者的策略研发与验证平台

[English](#english) · [中文](#中文)

![Strategy Lab — strategy center](docs/screenshots/01-strategy-center-en.png)

<sub>All screenshots come from the real software running a built-in demo workspace with **synthetic, program-generated prices**. The numbers shown are not market data and say nothing about real investment returns.</sub>

---

## English

### Why it exists

Individual investors often have strategy ideas but lack a dependable way to test them:

- Ideas live in notes or scattered scripts, so they are hard to define precisely and test consistently.
- Running several strategies at once — and comparing them fairly over the same dates, costs and market rules — normally takes engineering work.
- AI assistants can generate ideas quickly, but their suggestions are rarely checked against data before they influence a decision.

Strategy Lab turns an idea into explicit rules, runs each strategy in its own simulated account, and checks every proposed improvement against data before the user decides whether to adopt it. **The AI proposes, the software verifies, the user approves.**

### What it does

**Natural-language strategy building.** Describe a strategy in a sentence. Strategy Lab drafts structured rules — universe, signal, holdings, rebalancing, stop loss, costs — shows how it understood the request, and saves nothing until the user confirms.

![Natural-language strategy builder](docs/screenshots/02-natural-language-builder-en.png)

**A separate simulated account for every strategy.** Each strategy keeps its own books, trades, positions and version history. The same rules drive historical backtests and day-by-day forward simulation.

**Strategy health checks.** Each strategy is checked continuously for run continuity, data health, concentration, turnover cost, unfilled orders and recent factor effectiveness — and the checks say plainly when there is not yet enough data to judge.

![Strategy health check](docs/screenshots/03-strategy-health-check-en.png)

**Multi-strategy evaluation and factor research.** Strategies are compared over a common window with the same engine and costs: return, volatility, Sharpe, drawdown, turnover, correlation and behaviour on up and down days, alongside the factors each strategy uses.

![Multi-strategy comparison](docs/screenshots/04-multi-strategy-comparison-en.png)

**Strategy iteration and risk management.** Research findings become candidate strategies with pre-registered criteria. Each candidate is validated on held-out data, waits for the user's approval and then runs in a new, independent account; the parent strategy is never modified. The evolution genealogy records where every version came from.

![Evolution genealogy](docs/screenshots/05-evolution-genealogy-en.png)

### Designed around the user's own data and models

- **Bring your own data.** Connect local files, a database or a data service under your own licence. The software records each dataset's source and permitted use and does not assume results may be redistributed.
- **Bring your own models.** Choose among multiple AI model providers or local models; an optional second model can independently review the first.
- **Local-first and simulation-only.** Data, strategies and results are stored on the user's own computer. Strategy Lab does not connect to brokers or place real trades, and model actions that change anything require the user's confirmation.
- Bilingual interface (English / Chinese).

### How it was built

Strategy Lab was designed and built independently by Han Ning with AI assistance. Development used a cross-model workflow: U.S. and Chinese large language models and AI coding tools took separate roles in planning, development and independent audits.

### Invitation prerelease · 0.11.29

[Official NotBot Labs downloads](https://notbotlabs.com/downloads/#strategy-lab) · [GitHub mirror & status](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.29) · [User guide](https://github.com/ninghan-notbot/strategy-lab-releases/blob/main/Guide-0.11.29-en.md)

The evidence view records data coverage, execution assumptions and the limits of a historical replay. This screenshot uses synthetic data from an earlier interface.

![Synthetic research evidence](research-evidence-en.png)

- Core features are built and have passed internal acceptance using **synthetic data and simulated model responses**.
- Validation with real market data, real AI models and long-running operation is **not yet complete**.
- The Apple silicon Mac ZIP is available as an invitation prerelease. Windows x64 is pending verification on the original failure device. See the release page for platform status.
- Nothing here is investment advice.

---

## 中文

### 为什么做这个产品

个人投资者常常有策略想法，却缺少可靠的检验方式：

- 想法停留在笔记或零散脚本里，难以精确定义，也难以用统一标准检验。
- 同时运行多套策略，并在同样的日期、费用和交易规则下公平比较，通常需要工程能力。
- AI 能快速给出想法，但这些建议很少在影响决策之前先经过数据检验。

Strategy Lab 把想法转成明确的规则，让每套策略在各自的模拟账户里运行，并且在用户决定是否采用之前，用数据检验每一项改进建议。**AI 提出，软件验证，用户审批。**

![Strategy Lab 策略中心](docs/screenshots/01-strategy-center-zh.png)

<sub>所有截图均来自真实软件，运行的是内置演示工作区，行情为**程序生成的合成数据**；图中数字不是市场行情，也不代表任何真实投资收益。</sub>

### 主要功能

**自然语言策略构建**：用一句话描述策略，软件起草结构化规则（证券范围、信号、持仓、调仓、止损与成本），展示自己的理解，用户确认后才保存。

![自然语言策略构建](docs/screenshots/02-natural-language-builder-zh.png)

**多策略独立模拟账户**：每套策略拥有独立的账本、交易、持仓和版本记录；同一套规则既用于历史回测，也用于逐个交易日的前瞻模拟。

**策略体检**：持续检查运行连续性、数据健康、行业集中度、换手成本、未成交订单和因子近期有效性；数据不足时会如实标注，不勉强下结论。

![策略体检](docs/screenshots/03-strategy-health-check-zh.png)

**多策略绩效评估与因子研究**：在共同窗口内，以同一引擎、同样费用比较各策略的收益、波动、夏普、回撤、换手、相关性及涨跌日表现，并列出每套策略使用的因子。

![多策略对比](docs/screenshots/04-multi-strategy-comparison-zh.png)

**策略迭代与风险管理**：研究结论转化为带有预注册判据的候选策略，先在保留数据上验证，再由用户审批；批准后在新的独立账户中运行，母策略始终保持不变。演化谱系记录每个版本的来源。

![演化谱系](docs/screenshots/05-evolution-genealogy-zh.png)

### 以用户自己的数据与模型为中心

- **自带数据**：按用户自身授权接入本地文件、数据库或数据服务；软件记录每份数据的来源与使用范围，不假定结果可以再分发。
- **自带模型**：可选择多家大模型服务商或本机模型，并可启用另一模型进行独立复核。
- **本地优先、仅限模拟**：数据、策略与结果保存在用户自己的电脑上；不连接券商、不进行真实交易；模型的任何改动都需要用户确认。
- 中英双语界面。

### 开发方式

Strategy Lab 由宁晗借助 AI 独立完成产品设计与开发。开发过程采用跨模型协作：中美大模型及 AI 编程工具分别承担规划、开发与独立审计。

### 0.11.29 邀请预发布

[NotBot Labs 官方下载中心](https://notbotlabs.com/zh/downloads/#strategy-lab) · [GitHub 镜像与验收状态](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.29) · [中文使用说明](https://github.com/ninghan-notbot/strategy-lab-releases/blob/main/Guide-0.11.29-zh.md)

研究证据页列明数据覆盖、模拟成交假设及历史回放的适用范围。下图为早期版本界面，全部行情为合成数据。

![合成数据研究证据](research-evidence-zh.png)

- 核心功能已完成开发，并使用**合成数据和模拟模型响应**通过内部验收。
- 真实行情数据、真实大模型以及长期运行的验证**尚未完成**。
- Mac Apple 芯片版已提供邀请预发布下载。Windows x64 正在等待原故障机验证，尚未放行。各平台进展见发行页。
- 本仓库内容不构成投资建议。

---

© 2026 Han Ning. All rights reserved. This repository contains product information and screenshots only; no source code is published.
