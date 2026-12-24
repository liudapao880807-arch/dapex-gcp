# DAPEX GCP for MT5 | XAUUSD Gold Market Analysis

**Gold rose over the last five minutes. It fell over the last hour. What changed while you were away?**

DAPEX GCP puts three rolling time windows, nearby price levels and trading costs around one XAUUSD chart in MetaTrader 5. Keep your M5 candles in view as you compare the latest move with the past hour, check how much ground gold actually covered and see what could change at the next minute close.

**[Download English 3.73](https://github.com/liudapao880807-arch/dapex-gcp/releases/download/v3.73/DAPEX_GCP_3.73_EN.zip)** · [Download Chinese 3.73](https://github.com/liudapao880807-arch/dapex-gcp/releases/download/v3.73/DAPEX_GCP_3.73_CN.zip) · [Release notes](https://github.com/liudapao880807-arch/dapex-gcp/releases/tag/v3.73)

Windows 64-bit · MetaTrader 5 desktop · XAUUSD M5 · Pre-release · Valid trial or license code required

[![DAPEX GCP 3.73 on an XAUUSD M5 chart with a five-minute rise, a small thirty-minute net move and an hourly decline](images/gcp-373-en.png)](images/gcp-373-en.png)

*English edition, captured on December 23, 2026. Click the image to inspect the original chart. All prices below come from this historical example and are in USD per troy ounce.*

## Read the chart in three steps

### 1. Put the latest bounce in context

Start with **Closed** at the top of the chart. Read across the row to compare three periods ending at the same completed minute.

| Window | Net change | Label | What it tells you |
| --- | ---: | --- | --- |
| 5 minutes | +0.32 | Up | Gold finished slightly above its starting price. |
| 30 minutes | −0.22 | Low share | The small net decline tells you little about how far price moved within the range. |
| 60 minutes | −5.83 | Down | Gold still finished well below where it started an hour earlier. |

The five-minute rise and the hourly decline can both be true. The chart also shows a **two-hour low of 3,602.04**. At 3,602.32, the bid was just **0.28 above that low**. That detail puts the bounce in perspective.

### 2. Separate a finished move from one still forming

Look just above the closed readings. Why does the screen say **“If closed now: 5m Down”** while the closed five-minute result still says **Up**?

The last completed window gained 0.32. The current minute was still open. The panel showed that a one-minute close at or below **3,602.70** would put the next five-minute reading in Down territory. The bid was already below that level, but it could move again before the minute ended.

Use **Closed** to review what happened. Use **If closed now** to see what the current quote would imply. The threshold can change while the minute is open. It does not predict the closing price.

### 3. Check whether the spread matters more than it did a few minutes ago

On the right, **Market changes** shows the five-minute high–low range shrinking from **2.40 to 1.19**. Just below it, **Trade risk** shows a spread of **0.30**.

That spread was about **a quarter of the entire recent range**. You can see why the same spread deserves a second look when the market gets quieter. This comparison measures the spread against recent movement. It excludes other trading costs.

## Six panels, six questions

| When you want to know… | Open | What to look for |
| --- | --- | --- |
| Did the last few minutes change the bigger picture? | **Market** | Compare the net moves, then open **Detail** to read the figures behind them. |
| Where is price within the recent range? | **Opportunity** | Check which end of the range is closer and inspect the condition being watched. |
| How far away are the recent extremes? | **Key prices** | Compare the bid and ask with the two-hour low and high. These are historical reference levels. |
| What can I learn from an earlier move? | **History** | Explore available examples in **Natural** or revisit saved observations in **Memory**. |
| Is the range expanding, narrowing or shifting? | **Market changes** | Compare the previous and current highs, lows, range and midpoint. |
| How large is the spread relative to recent movement? | **Trade risk** | Review the spread, recent range and available cash-risk information. |

**Want more room for candles?** Collapse either side panel with its arrow. Reopen it to return to the selected view. For a closer read, open **Market → Detail → Click to read analysis** and page through the snapshot with **Next** and **Prev**.

## When you come back to the screen

1. **Check the quote time first.** If you see *Quote Delayed* or *Live pending*, wait for fresh quotes before reading the live estimate. Completed values may still be visible.
2. **Look for disagreement across the three windows.** A positive net change can still carry a *Low share* label when it is small relative to the high–low range. A busy market can end very close to where it began.
3. **Check what rolled out of the window.** Each minute brings a new closing price and a new starting point. Even when the latest close rises, the five-minute net move can fall if the starting price rises by more. Check the change explanation above the chart when a label switches.

## Install on Windows

Choose one edition. Each ZIP includes the compiled indicator and an illustrated offline HTML guide in the same language. GitHub’s automatic *Source code* archives do not contain the indicator.

| Edition | Download | Indicator |
| --- | --- | --- |
| English | [English ZIP](https://github.com/liudapao880807-arch/dapex-gcp/releases/download/v3.73/DAPEX_GCP_3.73_EN.zip) | `DAPEX_GCP_EN.ex5` |
| Chinese | [Chinese ZIP](https://github.com/liudapao880807-arch/dapex-gcp/releases/download/v3.73/DAPEX_GCP_3.73_CN.zip) | `DAPEX_GCP_CN.ex5` |

1. Extract the ZIP and open the HTML guide. Have your trial or license code ready. Activation codes are issued separately.
2. In MT5 desktop, select **File → Open Data Folder**. Copy the `.ex5` file into `MQL5/Indicators`.
3. Refresh **Indicators** in the Navigator. Open your broker’s **XAUUSD** chart and select **M5**.
4. Attach DAPEX GCP and follow the guide to activate it. GCP requires DLL imports. Allow them only if you trust the software and its source. You can leave algorithmic trading off.
5. Check the symbol, quote status and time before exploring the panels. Open **Guide** on the top panel for help.

**Version 3.73 is a pre-release.** Focused checks covered reading pages and sidebar controls in both editions. First-time setup and display scaling have not been tested across all configurations. Some guide images are labeled as historical 3.71 screenshots. The former *Live* tab is now called *Flow*.

[Get installation help or report an issue](https://github.com/liudapao880807-arch/dapex-gcp/issues) · Include your edition, MT5 build and the steps that led to the issue. Remove account details from screenshots. Never post passwords or activation codes.

<details>
<summary>Verify your download with SHA-256</summary>

```text
ea5c171d0eabb0bd6436c984bd7b2fcba64433f637bc232a71934693299c63f8  DAPEX_GCP_3.73_EN.zip
4bd463420f272f8e290d85ac9120f037820c9d48119be4d1ad942a91290356be  DAPEX_GCP_3.73_CN.zip
```

</details>

DAPEX GCP is a proprietary, read-only market analysis indicator. It does not place trades, provide investment advice or guarantee returns. Quotes and readings depend on your broker’s data. This repository hosts public documentation and downloads. The core source code remains private.
