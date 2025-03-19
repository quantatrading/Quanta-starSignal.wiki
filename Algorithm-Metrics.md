# Quanta starSignal Sidebar Metrics
This document provides a comprehensive overview of the sidebar metrics and operational indicators used in the Quanta starSignal trading strategy. Each section of the document details specific financial metrics, performance and risk metrics, volume and exposure metrics, sidebar signals, and additional operational metrics. It outlines the value, purpose, and impact of each metric and indicator, equipping traders with crucial insights into how each component contributes to the overall effectiveness of the trading strategy. These detailed descriptions ensure traders understand the implications of these metrics on their trading decisions, optimising strategy execution and risk management.

The structured approach of the documentation helps traders grasp the complex interactions and dependencies within the trading environment facilitated by the Quanta starSignal. By offering a deep dive into operational metrics such as refresh speed, code processing times, and the timing of API calls, the document highlights the strategy’s operational efficiency and responsiveness. This clarity aids traders in maximising their use of the platform, ensuring that they are making informed decisions based on the latest market data and the strategic insights provided by the comprehensive array of trading metrics and indicators.

## Profit Metrics
Profit metrics provide a clear representation of the strategy’s financial outcomes. They include realised profit, which reflects gains secured from closed trades, unrealised profit, indicating potential gains or losses from open positions, and total profit, which combines both. These metrics help traders evaluate overall performance, track profitability trends, and make informed adjustments to their trading approach.

### Realised Profit
- **Value**: `Realised Profit`
- **Purpose**: Represents the net gain secured from selling the quote asset back to the base asset above its cost basis, accounting for all associated fees.
- **Impact**: Demonstrates the effectiveness of closed trades, helping traders evaluate profitability and adjust their strategy accordingly.

### Unrealised Profit
- **Value**: `Unrealised Profit`
- **Purpose**: Reflects the potential gains or losses on open positions, calculated by comparing the current price with the average acquisition cost of the asset.
- **Impact**: Offers visibility into the value of ongoing trades, guiding traders in deciding whether to hold or exit based on market conditions.

### Total Profit
- **Value**: `Total Profit`
- **Purpose**: Combines realised and unrealised profits to provide a complete measure of the strategy’s profitability.
- **Impact**: Enables traders to assess overall performance at a glance, facilitating strategic adjustments and goal alignment.

## Performance Metrics
Performance metrics assess the efficiency and effectiveness of the strategy in generating returns. Metrics such as Daily Profit per $1,000 (DP1k) and its adjusted counterpart (DP1k - Adj) offer standardised views of daily performance, while Compound Annual Growth Rate (CAGR) and its adjusted version provide a long-term measure of profitability. Monthly and yearly earnings projections further aid traders in understanding the sustainability and growth potential of their strategy.

### Daily Profit per $1,000 (DP1k)
- **Value**: `DP1k`
- **Purpose**: Calculates the daily realised profit generated for every $1,000 of average capital actively utilised.
- **Impact**: Provides a standardised benchmark for evaluating daily performance, helping traders refine their strategy to maximise efficiency.

### Adjusted Daily Profit per $1,000 (DP1k - Adj)
- **Value**: `DP1k (Adj)`
- **Purpose**: Adjusts the Daily Profit per $1,000 metric by factoring in the actual average capital utilised during the trading period.
- **Impact**: Offers a more accurate performance evaluation, enabling traders to align their expectations with actual capital deployment.

### Annualised Return on Capital (ROC)
- **Value**: `ROC`
- **Purpose**: Measures the annualised return from realised profits over the trading period, based on the maximum capital utilised, accounting for all closed trades and fees.
- **Impact**: Enables traders to evaluate the strategy’s performance and efficiency in generating returns relative to the maximum capital deployed, supporting informed decisions for long-term growth.

### Adjusted Annualised Return on Capital (ROC - Adj)
- **Value**: `ROC (Adj)`
- **Purpose**: Combines realised profits, unrealised gains or losses, and average capital utilised to offer a comprehensive annualised return metric reflecting the strategy’s overall performance.
- **Impact**: Provides traders with a broader perspective on the strategy’s current and potential returns, aiding in assessing its effectiveness and future scalability.

### Earnings (Monthly)
- **Value**: `Earnings (Mth)`
- **Purpose**: Estimates the realised profit generated over a month based on the current Adjusted Daily Profit per $1,000 (DP1k - Adj).
- **Impact**: Offers traders a short-term profitability forecast, aiding in financial planning and target-setting.

### Earnings (Yearly)
- **Value**: `Earnings (Yr)`
- **Purpose**: Projects the realised profit over a year using the current Adjusted Daily Profit per $1,000 (DP1k - Adj).
- **Impact**: Provides a long-term profitability outlook, supporting goal-setting and strategic development.

## Risk Metrics
Risk metrics focus on capital allocation and exposure, providing insight into how effectively the strategy manages risk. Metrics such as Average Capital Used and Maximum Capital Used highlight resource utilisation, while settings like Trend Protection and Soft Reducing ensure the strategy adapts to market conditions to preserve capital. These metrics allow traders to align their risk tolerance with the strategy’s operational behaviour.

### Average Capital Used
- **Value**: `Avg Cap Used`
- **Purpose**: Represents the average amount of capital actively utilised during the trading period.
- **Impact**: Allows traders to evaluate how consistently capital is deployed, ensuring resources are effectively allocated to maximise returns.

### Trend Protection
- **Value**: `Trend Protection`
- **Purpose**: Prevents buying during a macro downtrend, determined by the relationship between the price and SMA200 on the H4 timeframe.
- **Impact**: Reduces the likelihood of entering trades in unfavourable market conditions, aligning trades with positive trends.

### Maximum Capital Used
- **Value**: `Max Cap Used`
- **Purpose**: Reflects the peak capital exposure during the trading period, showing the highest level of investment at any point.
- **Impact**: Enables traders to understand their risk tolerance and refine capital allocation strategies to align with their overall goals.

### Capital Cost
- **Value**: `Capital Cost`
- **Purpose**: Indicates the total capital currently invested in the trading asset, calculated based on the asset balance and unit cost.
- **Impact**: Offers a clear picture of capital allocation, enabling traders to monitor and manage their exposure effectively.

### Soft Reducing
- **Value**: `Soft Reducing`
- **Purpose**: Automatically reduces position sizes when capital usage exceeds a predefined limit, prioritising risk management.
- **Impact**: Protects traders from overexposure by gradually reducing investments, even if minor losses occur during the adjustment.

### Capital Pressure
- **Value**: `Capital Pressure`
- **Purpose**: Reflects the percentage of allocated capital actively used for trading, indicating utilisation efficiency.
- **Impact**: Helps traders avoid over-allocation, promoting balanced resource usage and mitigating risk.

## Partial Sell Metrics
Partial sell metrics offer a granular view of profitability management by enabling traders to execute profitable partial sell orders. Metrics such as Active, Amount, Rate, Distance, and NPU help traders assess market conditions and the feasibility of partial sell strategies. This ensures controlled risk management while maximising profitability, even during volatile market conditions.

### Active
- **Value**: `Active`
- **Purpose**: Indicates whether the partial sell functionality is enabled and conditions for execution are met.
- **Impact**: Ensures traders can take advantage of profitable partial sell opportunities while managing exposure.

### Amount
- **Value**: `Amount`
- **Purpose**: Represents the quantity of units eligible for a profitable partial sell.
- **Impact**: Helps traders optimise trade sizes, balancing risk and profit-taking effectively.

### Rate
- **Value**: `Rate`
- **Purpose**: Displays the target price required for executing a profitable partial sell.
- **Impact**: Informs traders about alignment with market conditions, facilitating timely decisions.

### Distance
- **Value**: `Distance`
- **Purpose**: Measures the percentage gap between the current price and the partial sell target.
- **Impact**: Keeps traders aware of proximity to profit targets, enhancing decision-making precision.

### NPU (Profitable Units)
- **Value**: `NPU`
- **Purpose**: Quantifies the number of units that can be sold profitably under current market conditions.
- **Impact**: Ensures partial sell decisions align with profitability goals, even in volatile markets.

## Pressure and Market Indicators
Pressure and market indicators provide real-time insights into market dynamics, guiding traders on entry and exit points. Metrics like Buy Signal, Sell Signal, Buy Pressure, and Sell Pressure help evaluate market sentiment, while Cumulative Buy Pressure (Cumulative BP) and Cumulative Sell Pressure (Cumulative SP) offer broader views of market strength. These indicators empower traders to align their strategies with prevailing market conditions for optimal outcomes.

### Buy Signal
- **Value**: `Buy Signal`
- **Purpose**: Indicates whether the current conditions meet the algorithm's criteria for purchasing the trading pair, such as the price being below the break-even point.
- **Impact**: Helps traders identify optimal entry points based on the algorithm's analysis, ensuring trades are executed under favourable conditions.

### Trend
- **Value**: `Trend`
- **Purpose**: Displays the current market trend on a macro timeframe, determined by the SMA200 on the H4 chart. A green trend indicates an uptrend, while a red trend suggests a downtrend.
- **Impact**: Guides traders in aligning their strategies with prevailing market momentum, reducing the risk of trading against the trend.

### Sell Signal
- **Value**: `Sell Signal`
- **Purpose**: Indicates whether the algorithm's conditions for selling are met, such as achieving dynamic profit targets.
- **Impact**: Supports traders in identifying optimal exit points to secure profits or limit losses, based on real-time market conditions.

### Buy Pressure
- **Value**: `Buy Pressure`
- **Purpose**: Represents the difference between close and open prices when the close is higher, indicating positive (buying) pressure during the trading period.
- **Impact**: Highlights the strength of buying activity in the market, helping traders identify bullish momentum and potential entry points.

### BMPI (Buy Market Percentage Indicator)
- **Value**: `BMPI`
- **Purpose**: Indicates the percentage of total market pressure attributed to buying activity.
- **Impact**: Provides insight into the dominance of buyers in the market, guiding trading decisions based on current market sentiment.

### Sell Pressure
- **Value**: `Sell Pressure`
- **Purpose**: Represents the difference between open and close prices when the open is higher, indicating negative (selling) pressure during the trading period.
- **Impact**: Highlights the strength of selling activity, helping traders identify bearish momentum and potential exit points.

### Cumulative BP (Cumulative Buy Pressure)
- **Value**: `Cumulative BP`
- **Purpose**: Aggregates buy pressure values across the specified period length to measure overall buying strength.
- **Impact**: Allows traders to evaluate long-term buying trends and assess market confidence.

### Cumulative Delta
- **Value**: `Cumulative Delta`
- **Purpose**: Represents the cumulative difference between buy and sell pressures over the specified period, showing net market pressure.
- **Impact**: Provides a high-level view of market sentiment, helping traders gauge overall momentum and trend direction.

### Cumulative SP (Cumulative Sell Pressure)
- **Value**: `Cumulative SP`
- **Purpose**: Aggregates sell pressure values across the specified period length to measure overall selling strength.
- **Impact**: Assists in evaluating long-term selling trends, enabling traders to anticipate potential downtrends and manage risk effectively.

## Operational Metrics
Operational metrics highlight the strategy’s efficiency and responsiveness. Metrics such as Refresh Speed and Code Proc Time measure system performance, while Last API Call ensures traders operate with the most recent market data. These indicators help maintain the smooth operation of the strategy, supporting timely and accurate decision-making.

### Refresh Speed
- **Value**: `Refresh Speed`
- **Purpose**: Measures the time taken for the current cycle to complete, including delays.
- **Impact**: Assesses system efficiency, critical for timely decision-making.

### Code Proc Time
- **Value**: `Code Proc Time`
- **Purpose**: Indicates the execution time of the main strategy logic.
- **Impact**: Reflects algorithm processing speed, influencing responsiveness to market changes.

### Last API Call
- **Value**: `Last API Call`
- **Purpose**: Tracks the most recent data fetch or API interaction timestamp.
- **Impact**: Ensures trading decisions are made using the latest market data.

---