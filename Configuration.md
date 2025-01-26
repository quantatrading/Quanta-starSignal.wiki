# Quanta starSignal Configuration Settings

Quanta starSignal is designed to be a zero complexity, out of the box algorithm that requires the very minimum of user input. This document provides an overview of the configuration settings available for Quanta starSignal. Each setting includes a purpose and impact section to help traders understand how to best utilise the options to suit their trading style.

## Basic Strategy Settings

The basic strategy settings section includes parameters that define fundamental aspects of the trading strategy. These settings enable traders to customise their approach to maximise capital efficiency, profitability, and risk management. By changing parameters such as the trade limit and trading type, users can adapt the strategy to various market conditions and risk appetites.

**⚠️ IMPORTANT:** Set your Trade Limit to at least 1.6 times the Minimum Notional to ensure partial sell orders work correctly. If the partial sell amount is below the Minimum Notional, the order will fail, and you’ll see warning messages in both the console and trading interface.

You can find detailed guidance on calculating your Trade Limit in the [FAQ's](https://github.com/quantatrading/Quanta-starSignal/wiki/FAQ:-General#how-much-capital-should-i-use-as-the-trade-limit).

- **Trade Limit (`TRADE_LIMIT`) - Default: 0**
  - **Purpose**: Specifies the amount of the base asset to be used on each trade, allowing traders to control the size of their positions.
  - **Impact**: Adjusting the trade limit affects the capital allocation per trade, influencing the potential profit or loss per transaction. Higher limits allow for larger positions but increase risk exposure, while lower limits reduce risk but may limit profit potential.

- **Trading Type (`TRADE_STYLE`) - Default: dayTrader**
  - **Purpose**: Defines the trading style, with options including scalper, day trader, swing trader, and position trader.
  - **Impact**: The chosen style dictates the frequency and nature of trades. For example, scalpers benefit from rapid signals and smaller profits, while position traders focus on fewer trades with larger potential gains.

- **Minimum Notional (`MIN_VOLUME_TO_SELL`) - Default: 11**
  - **Purpose**: Ensures compliance with exchange rules by setting a minimum value for trades.
  - **Impact**: Adjusting this parameter ensures trades meet exchange requirements. Higher values reduce trading frequency but ensure compliance, while lower values allow for more frequent trading but risk order rejection if below the exchange threshold.

- **Ignore Trades Before (`IGNORE_TRADES_BEFORE`) - Default: 0**
  - **Purpose**: Specifies the timestamp before which historical trading data should be ignored, ensuring accurate analysis of recent market conditions.
  - **Impact**: Setting the ignore trades before timestamp ensures that historical data beyond a certain point is not considered in trading decisions. This helps prevent outdated information from influencing strategy performance and ensures that trades are based on current market conditions.

## Safety Settings

The safety settings section comprises of configurations related to risk management and trade safety. Traders can enable or disable trend protection and capital limits for soft reductions. These settings help traders mitigate risks associated with unfavorable market conditions, ensuring that buy orders are executed only during bullish trends and capital is protected. By utilising these safety features, traders can enhance the resilience of their trading strategy and protect capital from potential losses.

- **Trend Protection (`TREND_PROTECTION`) - Default: false**
  - **Purpose**: Enables or disables trend protection, allowing the algorithm to avoid buying in bearish market conditions.
  - **Impact**: When trend protection is enabled, the algorithm refrains from initiating buy orders if the macro trend (H4) is bearish, reducing the likelihood of entering positions during downtrends. Disabling trend protection may result in buy orders being executed regardless of the prevailing market direction, increasing the risk of losses during downtrends.

- **Max Capital Limit (`MAX_CAPITAL_LIMIT`) - Default: 0 (Disabled)**
  - **Purpose**: Defines the maximum amount of capital that can be allocated to a specific trading pair. If exceeded, the algorithm activates soft reduction mechanisms to bring capital usage back within the defined limit.
  - **Impact**: When the total capital invested surpasses this limit, the strategy automatically reduces the position size, prioritising capital preservation over profitability. This mechanism ensures that traders avoid overexposure to a single asset, even during periods of high volatility, but may result in trades being closed at less favourable conditions to meet the capital constraints.

## Back Testing

Backtesting is a vital tool that allows traders to evaluate the performance of their trading strategies using historical data. It provides insights into how the strategy would have behaved under various market conditions, enabling fine-tuning and optimisation before deploying it in live trading. Gunbot offers robust backtesting functionality, including an advanced **Deep Testing** mode for granular evaluation.

For detailed instructions on how to perform backtesting in Gunbot, visit the official [Gunbot Backtesting Guide](https://www.gunbot.com/support/guides/trading-logic-and-optimization/running-backtests/).

- **Backtesting Start (`BF_SINCE`) - Default: 1704067200000**
  - **Purpose**: Defines the starting point for backtesting by specifying an epoch timestamp. This ensures that only trading data from the given time onwards is used during the backtesting process.
  - **Impact**: By setting a clear starting point, traders can focus on specific market conditions or periods of interest. This is particularly useful for testing the strategy during significant market events or trends, allowing for a detailed evaluation of its behaviour and effectiveness.

- **Backtesting End (`BF_UNTIL`) - Default: 4070908800000**
  - **Purpose**: Defines the ending point for backtesting by specifying an epoch timestamp. This ensures that trading data beyond the given time is excluded from the backtesting process.
  - **Impact**: Setting an endpoint allows traders to confine the test to a precise time range, avoiding the influence of future data on historical simulations. This helps ensure the integrity and realism of backtesting results, reflecting how the strategy would have performed within a controlled period.

- **Deep Testing (`DEEP_TESTING`) - Default: false**
  - **Purpose**: Enables an enhanced backtesting mode that uses raw trading history instead of just candlestick data. By simulating trades at each price change within a candle, this mode provides a more granular and accurate evaluation of strategy performance.
  - **Impact**: Gunbot builds candles from raw trading history and evaluates the strategy multiple times per candle if price changes occur. This provides a highly detailed and realistic simulation, capturing micro price movements and trade opportunities that standard backtesting might overlook. While it delivers improved accuracy and deeper insights, this mode can be very resource-intensive and much slower than standard backtesting. It is ideal for validating high-frequency strategies or scenarios where intraday price dynamics play a critical role.


## Various

The various section encompasses miscellaneous settings and options for additional customisation and functionality. Traders can enable or disable buying and selling operations, store balance information for external analysis, enable verbose mode for detailed logging. These settings provide traders with flexibility and control over various aspects of strategy execution, data analysis, and user interface preferences. By configuring these settings according to their needs and preferences, traders can tailor the strategy to their trading style and optimise their overall trading experience.

- **Buy Enabled (`BUY_ENABLED`) - Default: true**
  - **Purpose**: Allows the trader to enable or disable the algorithm from buying.
  - **Impact**: Controls whether the strategy can initiate buy orders, useful for temporarily stopping purchases during unfavorable conditions.

- **Sell Enabled (`SELL_ENABLED`) - Default: true**
  - **Purpose**: Allows the trader to enable or disable the algorithm from selling.
  - **Impact**: Controls whether the strategy can initiate sell orders, useful for temporarily stopping sales during unfavorable conditions.

- **Stop After Full Sell (`STOP_AFTER_FULL_SELL`) - Default: false** (available from v1.7)
  - **Purpose**: Enables the algorithm to stop trading once the quote balance value goes below min volume to sell.
  - **Impact**: Enabling stop after full sell controls if the algorithm will re-enter a position once the all quote has been sold. Helpful for staying out of the market once all bags are closed.

- **Store Balances (`BALANCE_OUTPUT`) - Default: false**
  - **Purpose**: Determines whether to store account balance information on each tick for external analysis if required.
  - **Impact**: Enabling balance output allows traders to access account balances in a seperate json, providing the ability to use external tooling to monitor post-trade analysis.

- **Verbose Mode (`VERBOSE`) - Default: false**
  - **Purpose**: Enables additional logging in the console, helpful for diagnostics or detailed monitoring.
  - **Impact**: Enabling verbose mode provides more detailed information about strategy execution and market conditions, aiding in troubleshooting and performance analysis. Disabling verbose mode reduces console output, potentially improving performance and reducing clutter in the log files.