# 🏆 institutional-smc-scalper-mt5 - Smart Money Gold Scalping Made Simple

[![Download Now](https://img.shields.io/badge/⬇️_DOWNLOAD_NOW-Latest_Release-success?style=for-the-badge&logo=github&logoColor=white)](https://github.com/enromero/institutional-smc-scalper-mt5/releases)

An institutional-grade Smart Money Concepts (SMC) and ICT scalping Expert Advisor built for Gold (XAUUSD) on MetaTrader 5. It trades like the big players do, keeps your risk under control with a non-martingale approach, and comes backed by a verified 6.5-year backtest.

## 📖 What This Application Does

This software is an automated trading assistant, often called an Expert Advisor or "bot," that runs inside MetaTrader 5 (MT5) on your Windows computer. Once you attach it to a Gold (XAUUSD) chart, it watches the market for you around the clock and places trades according to a set of rules borrowed from how large financial institutions trade.

Instead of guessing or reacting to emotions, the application looks for specific price patterns that professional traders call "Smart Money Concepts." When it spots one of these patterns, it acts automatically, with predefined risk limits already in place.

In plain language: you install it, you set your risk preferences, you turn it on, and it handles the watching, waiting, and execution for you. You stay in control of the account, the risk settings, and when the bot is switched on or off.

## 🎯 Who This Is For

This application is designed for:

- Gold traders who want a systematic, rule-based approach instead of manual chart watching.
- People who are curious about automated trading but do not want to write a single line of code.
- Traders who prefer a conservative risk model and specifically want to avoid martingale strategies.
- Anyone who values transparency and wants to review a long-term verified backtest before committing real money.
- Experienced MT5 users looking to add an SMC/ICT-based tool to their existing setup.

You do not need programming knowledge to use this application. If you can follow a few simple steps on your computer, you can run it.

## ✨ Key Features

📊 **Smart Money Concepts Engine** — The core logic identifies institutional-style market structures, including order blocks and fair value gaps, and uses them to time entries.

🏅 **Gold (XAUUSD) Specialization** — Tuned specifically for the volatility and behaviour of Gold on the M5 and M15 timeframes, rather than being a generic all-purpose bot.

🛡️ **Non-Martingale Risk Model** — Position sizing does not double up after losses. Every trade uses a consistent, predefined risk percentage so that a bad streak cannot spiral out of control.

📈 **Verified 6.5-Year Backtest** — Historical performance has been tested across 6.5 years of Gold price data, giving you a realistic picture of how the strategy behaves in different market conditions.

⚙️ **Simple Input Controls** — Adjust risk percentage, trade direction, session filters, and target distances from a clear settings panel inside MetaTrader 5. No configuration files to edit by hand.

🕒 **Session Awareness** — The application understands trading sessions and can be configured to trade only during the hours you prefer, such as the London and New York opens.

📉 **Automatic Stop Loss and Take Profit** — Every position is opened with a defined stop loss and take profit, so no trade is ever left unprotected.

🔔 **Built-In Alerts** — Optional on-screen and sound notifications let you know when a trade is opened or closed without needing to stare at the screen.

## 🚀 Getting Started

Getting the application onto your computer takes just a few minutes. Follow these steps in order.

### Step 1: Download the Application

Visit this link to download the application:

[**➡️ Go to the Releases Page**](https://github.com/enromero/institutional-smc-scalper-mt5/releases)

On that page you will see a list of available releases. Pick the most recent one at the top of the list and download the files attached to it. Save the downloaded files to a folder you can easily find again, such as your Downloads folder or your Desktop.

### Step 2: Prepare MetaTrader 5

Make sure MetaTrader 5 is installed and that you can log in to your trading account. If you do not yet have MT5, download it from your broker's website and complete the standard installation first. Once MT5 opens and shows your account balance, you are ready to continue.

### Step 3: Place the Application Files in MetaTrader 5

Inside MetaTrader 5, open the File menu and choose "Open Data Folder." A folder window will appear. Navigate into the MQL5 folder, and then into the Experts folder. Copy the downloaded application files from Step 1 into this Experts folder.

### Step 4: Refresh MetaTrader 5

Close MetaTrader 5 completely and open it again. This allows the platform to recognise the newly added application. When it reopens, look in the Navigator panel on the left side of the screen. You should see the application listed under Expert Advisors.

### Step 5: Enable Automated Trading

In the top toolbar of MetaTrader 5, find the "Algo Trading" button and make sure it is switched on. If it is greyed out or shows a red icon, click it once to enable automated trading. Without this step, the application cannot place any trades.

### Step 6: Attach the Application to a Gold Chart

Open an XAUUSD chart from the Market Watch panel. Drag the application from the Navigator panel onto the chart, or right-click it and choose "Attach to a chart." A settings window will appear.

Review the settings, especially the risk percentage, and make sure it matches the amount of risk you are comfortable with. Click OK when you are ready.

### Step 7: Confirm It Is Running

In the top-right corner of the chart, you should see a small icon with a smiley face, which confirms the application is active. Any trades it opens will appear in the Trade tab at the bottom of the screen, just like manual trades.

## 🧠 How the Strategy Works in Plain Language

Large institutions cannot buy or sell in one big order, because doing so would move the price against them. Instead, they leave footprints in the market. Smart Money Concepts is a way of reading those footprints.

The application watches for three main things:

**Order Blocks** — These are areas on the chart where a strong move began after a pause. They often act as support or resistance when price returns to them later. The application looks for these zones and waits for price to come back.

**Fair Value Gaps** — Sometimes price moves so quickly that it leaves an imbalance on the chart. Price often returns to fill that gap. The application uses these gaps as targets and entry points.

**Market Structure Shifts** — When the market changes direction in a meaningful way, it signals that control has switched from buyers to sellers, or the reverse. The application waits for confirmation of this shift before taking a position.

All of this happens automatically. You do not need to identify anything on the chart yourself.

## ⚙️ Settings You Can Adjust

The settings panel is written in plain English and grouped logically. The most useful options are:

- **Risk Percent** — The portion of your account balance risked on each trade. A conservative value such as 0.5 to 1 percent is a common starting point.
- **Trade Direction** — Choose whether the application may take both buy and sell trades, or only one direction.
- **Trading Sessions** — Limit activity to specific hours of the day if you prefer.
- **Stop Loss and Take Profit** — Adjust the distance of protective levels from the entry price.
- **Maximum Daily Trades** — Cap how many positions can be opened in a single day.
- **Alerts** — Turn on-screen and sound notifications on or off.

If you are unsure about a setting, leave it at the default value. The defaults are chosen to be balanced and safe.

## 📈 Understanding the Verified Backtest

A backtest is a simulation that runs the strategy over historical price data to show how it would have performed in the past. This application has been tested across 6.5 years of Gold data, which includes quiet markets, trending markets, and periods of high volatility.

The purpose of the backtest is not to promise future results. Markets change, and past performance never guarantees future outcomes. The purpose is to show you that the strategy has been tested thoroughly and that its behaviour over a long period is understood and documented.

You are encouraged to run your own backtest inside MetaTrader 5 using the Strategy Tester, and to run the application on a demo account for a period of time before using real money.

## 🛡️ Safety and Risk Management

This application was deliberately built without martingale. Martingale systems double the position size after every loss, which can destroy an account very quickly during a losing streak. This application does the opposite: every trade risks the same small percentage of your account, so a run of losses stays manageable.

Additional safeguards include:

- Every open position has a stop loss attached.
- Position sizing is calculated automatically from your risk percentage and account balance.
- Daily trade caps prevent over-trading on volatile days.
- No grid or averaging-down logic is used to hide losses.

Even with these safeguards, trading Gold carries real risk. Only trade with money you can afford to lose.

## 🔧 Troubleshooting

**The application does not appear in the Navigator panel.** Make sure the files were copied into the Experts folder inside the MQL5 data folder, then fully restart MetaTrader 5.

**No trades are being opened.** Confirm that the "Algo Trading" button in the toolbar is enabled. Also check that the application is attached to an XAUUSD chart and that the smiley face icon appears in the top-right corner of that chart.

**The smiley face is grey or sad.** This usually means automated trading is disabled, or the chart is paused. Re-enable Algo Trading and reattach the application.

**Trades open but nothing happens after that.** Check the Experts tab at the bottom of MetaTrader 5 for messages. They will explain what the application is waiting for.

**I want to stop it completely.** Right-click the chart, choose Expert Advisors, then Remove. You can also switch off Algo Trading in the toolbar.

## ❓ Frequently Asked Questions

**Do I need to know how to code?** No. Everything is controlled through a settings panel inside MetaTrader 5.

**Does it work on any broker?** It works on any MT5 account that offers XAUUSD. Results can vary slightly between brokers because of spreads and execution speed.

**Can I run it on more than one chart?** It is designed for a single XAUUSD chart. Running it on multiple charts multiplies your risk exposure.

**Does it need my computer to stay on?** Yes, MetaTrader 5 must be running for the application to trade. Many users run it on a VPS, which is a small rented computer that stays online continuously.

**Is there a minimum account size?** The application works with any account size, but a larger balance gives you more room for proper position sizing. A few hundred dollars is generally the practical minimum for Gold trading.

## 💬 Support and Feedback

If you run into a problem, open an issue on the repository page and describe what happened, including the messages shown in the Experts tab. Feedback and feature suggestions are welcome.

## 📥 Download Again

[**⬇️ Visit the Releases Page to Download the Application**](https://github.com/enromero/institutional-smc-scalper-mt5/releases)

Keywords: algorithmic-trading, expert-advisor, fair-value-gap, gold-trading, metatrader5, mql5, order-block, quantitative-finance, scalping-strategy, smart-money-concepts, smc, trading-bot, xauusd