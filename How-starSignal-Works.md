# How It Works: A Beginner's Guide to Quanta starSignal

Welcome to Quanta starSignal. This guide aims to detail the key features and settings of starSignal, ensuring even those new to trading can understand and effectively use the algorithm.

## Managing Risk with Safety Settings - The Trader is the ultimate safety

Trading requires careful planning, responsibility, and an understanding of the associated risks. While tools like Quanta's algorithms are designed to assist your trading, they do not guarantee specific results. **Past performance is not indicative of future outcomes**, and trading involves significant risk, including the potential loss of all invested capital. Technical issues such as software bugs, API errors, hardware failures, or downtime in third-party platforms and exchanges may also impact performance. Traders must be aware that these dependencies, including data accuracy and latency, are beyond Quanta’s control.

As a trader, you are fully responsible for the setup, configuration, and monitoring of the algorithm. Quanta provides the strategy as a tool, but all trading decisions remain at your discretion and risk. To minimise potential issues, it is strongly recommended to test the algorithm in a **simulation or demo environment** before using it with live funds. This testing phase ensures that the configuration aligns with your trading strategy and allows you to identify potential issues. Additionally, Quanta does not provide financial, investment, tax, or legal advice, and you should consult qualified professionals before making any investment decisions. Always trade responsibly and ensure compliance with the laws and regulations in your jurisdiction.

The digital currency market is the most volatile market in the world, managing your risk is as crucial as seeking profit. starSignal has inbuilt safeties with some additions a trader can use based on their risk profile:

- **Market Trend Awareness**: `TREND_PROTECTION` stops you from buying when the market trend is going down. It's like having a weather app that tells you to carry an umbrella when it's likely to rain, avoiding unnecessary exposure.

- **Maximum Capital Limit**: `MAX_CAPITAL_LIMIT` gives the algorithm a capital ceiling that once exceeded will trigger a soft reduction system. starSignal will automatically start reducing the position size, prioritising capital preservation over profitability.

- **Dont Enter New Position**: `STOP_AFTER_FULL_SELL` is a setting that when turned on, allows the algorithm to stop further trading once all quote is sold. Useful for exiting a spot position and awaiting the traders input before continuing trading.

## The Maths Behind Buy and Sell Signals

At the core of Quanta's algorithm lies a mathematical framework designed to identify optimal buy and sell opportunities in the market. By leveraging advanced statistical models and technical indicators, the algorithm analyses market data to generate precise signals while minimising noise. These calculations are central to ensuring that trading decisions are based on quantitative logic rather than subjective judgment.

### **Buy Signal Framework**
The algorithm identifies buy signals by assessing **oversold conditions** and price momentum. It uses statistical models and volatility metrics to detect when the price is undervalued relative to recent trends and also what the market sentiment is along with 'who' is in control, the bull or the bear. The focus is on identifying price points where market conditions indicate potential upward movement. 

Additional factors like market depth, order book analysis, and capital allocation are also integrated to refine buy signals. These ensure that buying occurs not just at a "good price" but within a risk-managed framework, accounting for factors like available capital and current market trends.

---

### **Sell Signal Framework**
Sell signals are derived using a combination of **overbought conditions**, profit targets, and market volatility. The algorithm continuously monitors the relationship between the current price and the break-even cost to determine when selling is profitable. Additionally, dynamic profit-taking models ensure that gains are secured without missing opportunities for further upward movement.

The sell decision-making process also incorporates risk management metrics, such as stop-loss and partial sell mechanisms, to protect against sudden price reversals. This ensures that even in volatile markets, the algorithm can adapt and maximise realised profits while minimising exposure.

---

### **High-Level Methodology**
1. **Signal Scoring**: The algorithm scores potential buy and sell conditions based on a weighted combination of models and market variables. This scoring system ensures that signals are generated only when multiple conditions align, increasing reliability.
2. **Trend Confirmation**: Before executing a trade, the algorithm evaluates market trends to confirm the validity of the signal. This involves analysing longer-term price movements to avoid reacting to short-term fluctuations or false signals.
3. **Dynamic Adjustments**: The algorithm dynamically adjusts its thresholds for buy and sell signals based on real-time market conditions. For example, it may raise profit targets during periods of high volatility or lower risk tolerance in uncertain markets.

---

### **Why This Matters**
By basing its trading logic on mathematical and statistical principles, the algorithm reduces the impact of emotions and biases in trading. It provides a systematic, repeatable approach that can adapt to various market conditions, ensuring traders benefit from data-driven decision-making. The maths behind buy and sell signals is what makes Quanta's algorithm a powerful tool for achieving consistent, risk-adjusted returns.

## Understanding Trading Personas

Every trader approaches the digital currency market with unique goals, risk tolerance, and wallet balance. **Trading Personas** are essential for aligning a strategy with these individual characteristics, ensuring the approach fits the trader's style and preferences. Whether you're aiming for quick profits, steady daily returns, or long-term growth, your trading persona influences the decisions you make and the tools you use. 

By identifying your trading persona, you can select the most effective trading style—whether it's the rapid precision of a Scalper, the balanced approach of a Day Trader, the patience of a Swing Trader, or the long-term focus of a Position Trader. Understanding these personas helps optimise the algorithm’s settings, ensuring your strategy aligns with your financial goals and market behaviour. 

Recognising your trading persona is the first step in building a strategy that works for you.

## TRADE_TYPES

Quanta starSignal offers four distinct **TRADE_TYPES** that adapt the algorithm to suit different trading styles. Each type focuses on a unique trading timeframe and trading approach, allowing traders to align the strategy with their goals and market conditions.

---

### **1. Scalper**
- **What it is**: A fast-paced trading style designed for capturing quick profits from small price movements.
- **How it works**: The algorithm uses the shortest timeframe (`PERIOD: 1`), allowing it to respond almost instantly to changes in the market. It prioritises frequent trades and small profit margins, making it effective in highly volatile or actively traded markets.
- **Impact on performance**: Scalper maximises trade frequency and attempts to profit from rapid price fluctuations. While it can generate multiple small gains, it also increases exposure to fees and the potential for losses in choppy or illiquid markets.

---

### **2. Day Trader**
- **What it is**: A balanced trading style that targets trends forming within a single day.
- **How it works**: The algorithm operates on a slightly longer timeframe (`PERIOD: 5`), focusing on capturing steady price movements over several hours. This timeframe allows it to avoid noise from very short-term fluctuations while still being responsive to intraday trends.
- **Impact on performance**: Day Trader strikes a balance between trade frequency and profitability. It is versatile, adapting well to both volatile and stable market conditions, and is ideal for traders who monitor markets throughout the day but prefer fewer trades than scalping.

---

### **3. Swing Trader**
- **What it is**: A medium-term trading style aimed at profiting from price swings over multiple days.
- **How it works**: The algorithm extends its timeframe to a moderate level (`PERIOD: 15`), enabling it to evaluate larger trends and filter out short-term noise. This approach is suited to markets with clear directional movements over days rather than hours.
- **Impact on performance**: Swing Trader trades less frequently but targets larger profits per trade. It performs well in trending markets and reduces the need for constant monitoring, making it a good option for traders who prefer a hands-off approach.

---

### **4. Position Trader**
- **What it is**: A long-term strategy designed to capture major trends over weeks or months.
- **How it works**: The algorithm operates on the longest timeframe (`PERIOD: 60`), focusing on big-picture market movements. This approach avoids reacting to minor fluctuations, aiming to maximise gains from sustained trends.
- **Impact on performance**: Position Trader trades infrequently, making it less active but highly focused on capturing significant profits over time. It is ideal for markets with strong, consistent trends and for traders who prioritise long-term growth over frequent activity.

---

### **Context and Selection**
- **PERIOD**: The key variable, `PERIOD`, defines how much historical market data the algorithm uses to evaluate trends. Shorter periods are highly reactive and best for short-term trading, while longer periods are more deliberate, focusing on long-term trends.
- **Trade Frequency**: Scalper and Day Trader are suitable for frequent trading, while Swing and Position Trader focus on fewer but potentially more profitable trades.
- **Market Fit**: 
  - **Scalper** thrives in volatile, fast-moving markets.
  - **Day Trader** and **Swing Trader** are versatile across most conditions.
  - **Position Trader** excels in stable, trending markets.

Choosing the right **TRADE_TYPE** depends on your trading goals, market conditions, and how much time you can dedicate to monitoring the strategy.

## Profit Taking

starSignal uses statisitical measurement to create profit floors for both partial and full sells. This removed the arbitraty x% above break even and aligns targets to actual market performance increasing statistical edge of closing the position in profit at the right time

## Miscellaneous Settings for Enhanced Control

Beyond the core trading functions, starSignal provides additional settings to personalise your trading experience:

- **Enable/Disable Trades (`BUY_ENABLED` and `SELL_ENABLED`)**: Sometimes, you might want to pause buying or selling; toggling these lets you do that without altering your other settings.

- **Verbose and Charting (`VERBOSE` and `DISPLAY_CHART_SHAPES`)**: Turning on Verbose Mode gives you a detailed play-by-play of the trading algorithm’s decisions, great for learning or troubleshooting. Displaying Chart Shapes can visually map out trading signals directly on the charts, enhancing your understanding of the strategy's actions.

![Verbose logging](https://github.com/quantatrading/Quanta-starSignal/assets/3750100/6933516d-4ca7-4fda-8ae6-39ac195c55b3)
**Example of verbose logging, outputting detailed information in console for headless operation or diagnostics.**

By configuring these settings, traders can customise their trading experience to align perfectly with their financial goals, risk tolerance, and market conditions. This flexibility makes Quanta starSignal a powerful tool in your trading kit, enabling both novice and experienced traders to navigate the complexities of cryptocurrency markets with greater confidence and control.



# Quanta starSignal
## Quick Links
- [Home](https://github.com/quantatrading/Quanta-starSignal/wiki)
- [Getting Started](https://github.com/quantatrading/Quanta-starSignal/wiki/Getting-Started)
- [How starSignal Works](https://github.com/quantatrading/Quanta-starSignal/wiki/How-starSignal-Works)

## Detailed Resources
- [Configuring starSignal](https://github.com/quantatrading/Quanta-starSignal/wiki/Configuration)
- [Tuning starSignal](https://github.com/quantatrading/Quanta-starSignal/wiki/Algorithm-Tuning)
- [starSignal Metrics](https://github.com/quantatrading/Quanta-starSignal/wiki/Algorithm-Metrics)

## Issues & Work In Progress
- [Raise Issue or Feature](https://github.com/quantatrading/Quanta-starSignal/issues)
- [View Work In Progress](https://github.com/users/quantatrading/projects/2)

## FAQ & Terms
- [General FAQ](https://github.com/quantatrading/Quanta-starSignal/wiki/FAQ:-General)
- [Terms](https://github.com/quantatrading/Quanta-starSignal/wiki/Terms)

## Gunbot Trading Platform
- [Gunbot](https://www.gunbot.com)
- [Documentation](https://www.gunbot.com/support/docs/)

## Coming Soon
- [TradingView Backtesting](https://github.com/quantatrading/Quanta-starSignal/wiki/TradingView-Backtesting)
- [Algorithm Visualisation](https://github.com/quantatrading/Quanta-starSignal/wiki/Algorithm-Visualisation)