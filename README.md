# DAPEX GCP · 黄金行情观察工具

**当 5 分钟、30 分钟和 60 分钟的黄金走势不一致时，如何快速看懂市场？**

DAPEX GCP 是为 Windows 电脑版 MetaTrader 5 设计的黄金行情观察工具。它把多周期变化、价格位置、行情变化与风险观察放在同一张图表上，帮助你在观察黄金时减少反复切换周期、比较数字和查找信息的步骤。

[下载中文版 3.73](https://github.com/liudapao880807-arch/dapex-gcp/releases/download/v3.73/DAPEX_GCP_3.73_CN.zip) · [Download English 3.73](https://github.com/liudapao880807-arch/dapex-gcp/releases/download/v3.73/DAPEX_GCP_3.73_EN.zip) · [版本说明 / Release notes](https://github.com/liudapao880807-arch/dapex-gcp/releases/tag/v3.73)

[中文介绍](#中文介绍) | [English](#english)

## 中文介绍

### 实际界面

![DAPEX GCP 3.73 中文界面](images/gcp-373-cn.png)

*图为 3.73 中文版实际运行画面，拍摄于 2026 年 12 月 23 日；图中价格是历史画面，不是实时报价。界面会随行情、券商数据及图表尺寸变化。*

### 它能帮你看什么？

**中央顶部：同时比较 5 分钟、30 分钟和 60 分钟。** 例如短周期价格净上涨，较长周期仍可能净下跌；如果净变化相对波幅很小，也会显示相应提示。先看已收盘数据，再看“若现在收盘”的试算。试算会随报价变化，不是预测或交易指令。

**围绕图表的六个区域：**

1. **行情方向** — 查看不同时间窗口的价格净变化，并进入详情了解依据。
2. **交易机会** — 观察价格在近期区间中的位置，查看相关详情与持仓页面。
3. **关键价格** — 查看近期高低点及当前报价与这些位置的距离。
4. **历史复盘** — 通过自然观察和认识留记回看市场资料。
5. **行情变化** — 比较近期价格区间、波幅与结构的变化。
6. **交易风险** — 查看点差、市场波动及相关风险信息。

具体内容会随行情数据、页面选择和数据是否就绪而变化。软件用于帮助观察市场，**不提供收益保证，也不构成买卖建议**。

### 适合怎样使用？

- **每天打开时**，先看顶部三个周期，再看价格位于近期区间的什么位置。
- **离开一段时间后**，重新查看报价时间、不同周期变化和行情是否有效。
- **需要进一步理解时**，点击卡片上的详情，查看当前显示内容的依据。
- **结束观察后**，进入历史复盘，回看可用的市场资料。

行情暂停、数据待核或缺失时，请先看界面提示，避免把旧数据当成实时数据。

### 下载与安装

每个压缩包包含一个对应语言的指标文件和一份同语言图文说明书。

1. 在 **Windows 64 位电脑端 MT5** 中，选择“文件 → 打开数据文件夹”，进入 `MQL5/Indicators`。
2. 下载并解压中文版压缩包，将 `DAPEX_GCP_CN.ex5` 复制到该目录，刷新导航器。
3. 打开券商提供的黄金 XAUUSD 图表，选择 **M5**，将指标挂到图表上。
4. 按包内说明使用有效体验码或授权码完成激活。

GCP 使用 DLL 导入。请确认文件来自可信来源后按说明设置权限；使用本指标无需开启算法交易。若手机打开本页面，可先查看界面，再把下载链接发送到电脑安装。

**当前为 3.73 预发布版本。** 已完成隔离环境的定向界面检查，首次安装和所有系统配置尚未全面验证。说明书中部分图片来自 3.71 历史画面，已在指南中标注。

需要安装帮助或想反馈问题？可以在本仓库的 [Issues](https://github.com/liudapao880807-arch/dapex-gcp/issues) 留言。请勿公开账户号码、密码或个人激活码。

## English

### Gold market context, in one chart

DAPEX GCP is a gold-market observation tool for Windows MetaTrader 5. It brings multiple time windows, price levels, market changes and risk information together on an XAUUSD M5 chart.

![DAPEX GCP 3.73 English interface](images/gcp-373-en.png)

*Actual 3.73 English interface captured on December 23, 2026. Prices shown are historical, not live. The display varies with market conditions, broker data and chart size.*

### What can you explore?

- **Top panel** — Compare closed 5-, 30- and 60-minute movements, then distinguish them from the live “if closed now” estimate.
- **Market** — Review net price changes across time windows and open details.
- **Opportunity** — Observe where price sits within a recent range and view related details.
- **Key prices** — See recent highs and lows and the distance from the current quote.
- **History** — Revisit available market observations and saved notes.
- **Market changes** — Compare recent ranges, movement and structure.
- **Trade risk** — Review spread, market range and related risk information.

The information shown depends on available data and the selected view. DAPEX GCP helps you observe market information. **It does not guarantee returns or provide trading advice.**

### Download and setup

[Download DAPEX GCP 3.73 for Windows MT5](https://github.com/liudapao880807-arch/dapex-gcp/releases/download/v3.73/DAPEX_GCP_3.73_EN.zip)

1. In desktop MT5, select **File → Open Data Folder** and open `MQL5/Indicators`.
2. Extract the ZIP, copy `DAPEX_GCP_EN.ex5` into that folder and refresh Navigator.
3. Open your broker's **XAUUSD** chart on **M5**, then attach the indicator.
4. Follow the included English guide and enter a valid trial or license code.

GCP uses DLL imports. Enable this permission only for trusted software, following the guide. Automated trading is not required. When quotes are delayed or data is pending, check the on-screen status before interpreting the display.

Version 3.73 is marked as a **pre-release**. Focused interface checks were completed in an isolated environment; first-time installation and every system configuration have not been fully tested. Some guide screenshots are labeled historical 3.71 images.

For setup help or feedback, open an [Issue](https://github.com/liudapao880807-arch/dapex-gcp/issues). Do not post account numbers, passwords or personal license codes.

## 文件校验 / File checksums

SHA-256 of the ZIP downloads:

```text
CN  4bd463420f272f8e290d85ac9120f037820c9d48119be4d1ad942a91290356be
EN  ea5c171d0eabb0bd6436c984bd7b2fcba64433f637bc232a71934693299c63f8
```

The public repository contains product information and screenshots. The GCP core source code is not included.
