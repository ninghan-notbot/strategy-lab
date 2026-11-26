# Strategy Lab

**AI-powered investment strategy research platform.**
**In development; preparing for commercialization.**

[English](#english) · [中文](#中文)

---

## English

### What it is

Strategy Lab is a desktop application that lets individual investors and researchers describe trading ideas in plain language, turn them into verifiable rules, and run many strategies side by side in simulated (paper) trading — with an AI research director that compares results, studies factors and proposes improvements that must pass deterministic checks before anyone adopts them.

### The problem it addresses

- Strategy ideas are usually written in prose or scattered scripts, so they are hard to test consistently.
- Running several strategies at once, and comparing them fairly over the same dates and market rules, takes engineering work most investors do not have.
- AI assistants can generate ideas quickly, but their suggestions are rarely checked against data before they influence decisions.

Strategy Lab keeps the user's own data, models and judgment at the centre: the AI proposes, the software verifies with data, and the user approves.

### Representative capabilities (implemented in the current development build)

- **Natural-language strategy creation** — describe a strategy in a sentence; the software drafts structured rules, lists anything it did not understand, and asks for confirmation.
- **Parallel strategy management** — run multiple strategies in separate simulated accounts; pause, resume or close each one.
- **Backtesting and forward simulation** — the same rules drive historical backtests and day-by-day forward paper trading; missed days (e.g. computer off) are caught up in date order.
- **Performance comparison and visualisation** — side-by-side returns, risk and holdings views across strategies.
- **AI research director** — a single conversational agent that answers questions about strategies, summarises cross-strategy results and proposes research tasks; state-changing actions always require user confirmation.
- **Factor research and strategy evolution** — candidate factors and strategy revisions are tested with statistical checks before they can be adopted.
- **Bring your own data and models** — connect local files, a database or a data API under your own licence; choose among several AI model providers or local models, with optional independent cross-review by a second model.
- **Bilingual interface** (Chinese / English), local-first storage, automatic backup and in-app updates.

### Current status

- Core features are built and have passed internal engineering acceptance using **synthetic data and simulated model responses**.
- Validation with real market data, real AI models and long-running natural operation is **not yet complete**.
- macOS is the current development platform; Windows support has been written but **not yet tested on real Windows hardware**.
- The product is **not publicly released**. No installer or download is offered in this repository yet.
- Simulation only — Strategy Lab does not connect to brokers or place real trades, and nothing here is investment advice.

### What will be published here

Product updates, release notes, screenshots and demonstration materials will be published in this repository as they become ready for public review.

---

## 中文

### 产品定位

Strategy Lab 是一款面向个人投资者与研究者的桌面软件：用自然语言描述交易想法，转成可验证的规则，让多套策略在模拟账户中并行运行；由一个 AI 投资研究总监比较各策略表现、研究因子并提出改进方案——所有改进都必须先通过确定性的数据检验，再由用户决定是否采用。

### 解决的问题

- 策略想法往往停留在文字或零散脚本里，难以用统一标准检验。
- 同时运行多套策略、在同样的日期和交易规则下公平比较，需要大多数投资者不具备的工程能力。
- AI 能快速给出想法，但这些建议很少在影响决策之前先经过数据检验。

Strategy Lab 以用户自己的数据、模型和判断为中心：AI 提出，软件用数据验证，用户审批。

### 已实现的代表性功能（当前开发版本）

- **自然语言创建策略**：一句话描述策略，软件起草结构化规则，列出没有理解的部分，并请用户确认。
- **多策略并行管理**：每套策略使用独立的模拟账户，可分别暂停、恢复或关闭。
- **回测与前瞻模拟**：同一套规则既用于历史回测，也用于逐个交易日的前瞻模拟交易；关机等原因错过的交易日按日期顺序补跑。
- **绩效比较与可视化**：跨策略对比收益、风险与持仓。
- **AI 投资研究总监**：统一的对话式 Agent，可解答策略问题、总结跨策略结果、提出研究任务；任何改变状态的操作都需要用户确认。
- **因子研究与策略进化**：候选因子和策略修订须先通过统计检验，才能进入采用流程。
- **自带数据与模型**：可接入本地文件、数据库或数据服务 API（按用户自身授权使用）；可选择多家大模型服务商或本机模型，并可启用另一模型进行独立交叉审查。
- **中英双语界面**、本地优先存储、自动备份与应用内更新。

### 当前阶段

- 核心功能已完成开发，并使用**合成数据和模拟模型响应**通过内部工程验收。
- 真实行情数据、真实大模型以及长期自然运行的验证**尚未完成**。
- 当前开发平台为 macOS；Windows 适配已编写，**尚未在真实 Windows 电脑上测试**。
- 产品**尚未正式公开发布**，本仓库暂不提供安装包或下载。
- 仅限模拟交易：Strategy Lab 不连接券商、不进行真实交易，本仓库内容不构成投资建议。

### 后续发布

后续的产品更新、版本说明、界面截图与展示资料，将在准备好公开审阅后发布于本仓库。

---

© 2026 Han Ning. All rights reserved. This repository contains product information only; no source code is published.
