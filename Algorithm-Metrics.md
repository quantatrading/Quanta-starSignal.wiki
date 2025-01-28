# Quanta starSignal Sidebar Metrics
This document provides a comprehensive overview of the sidebar metrics and operational indicators used in the Quanta starSignal trading strategy. Each section of the document details specific financial metrics, performance and risk metrics, volume and exposure metrics, sidebar signals, and additional operational metrics. It outlines the value, purpose, and impact of each metric and indicator, equipping traders with crucial insights into how each component contributes to the overall effectiveness of the trading strategy. These detailed descriptions ensure traders understand the implications of these metrics on their trading decisions, optimising strategy execution and risk management.

The structured approach of the documentation helps traders grasp the complex interactions and dependencies within the trading environment facilitated by the Quanta starSignal. By offering a deep dive into operational metrics such as refresh speed, code processing times, and the timing of API calls, the document highlights the strategy’s operational efficiency and responsiveness. This clarity aids traders in maximising their use of the platform, ensuring that they are making informed decisions based on the latest market data and the strategic insights provided by the comprehensive array of trading metrics and indicators.

## Profit Metrics
Profit metrics provide a clear representation of the strategy’s financial outcomes. They include realised profit, which reflects gains secured from closed trades, unrealised profit, indicating potential gains or losses from open positions, and total profit, which combines both. These metrics help traders evaluate overall performance, track profitability trends, and make informed adjustments to their trading approach.

### Realised Profit
- **Value**: `Realised Profit`
- **Purpose**: Represents the net gain secured from selling the quote asset back to the base asset above its cost basis, including fees.
- **Impact**: Reflects closed trade profitability. Positive values indicate effective trading execution and realised financial gains.

### Unrealised Profit
- **Value**: `Unrealised Profit`
- **Purpose**: Shows the potential gains or losses on the current open position, based on the difference between the current price and the average cost of open assets.
- **Impact**: Helps monitor the value of open positions, assisting traders in deciding whether to hold or sell.

### Total Profit
- **Value**: `Total Profit`
- **Purpose**: Combines realised and unrealised profits to provide an overall measure of the strategy's profitability.
- **Impact**: Gives traders a clear view of total performance, informing strategic adjustments.

## Performance Metrics
Performance metrics assess the efficiency and effectiveness of the strategy in generating returns. Metrics such as Daily Profit per $1,000 (DP1K) and its adjusted counterpart (DP1K - Adj) offer standardised views of daily performance, while Compound Annual Growth Rate (CAGR) and its adjusted version provide a long-term measure of profitability. Monthly and yearly earnings projections further aid traders in understanding the sustainability and growth potential of their strategy.

### **Daily Profit per $1,000 (DP1K)**
- **Value**: `DP1k`
- **Purpose**: Measures the realised profit generated daily for every $1,000 of average capital utilised.
- **Impact**: Provides a straightforward and standardised benchmark for daily performance, enabling traders to evaluate profitability and refine their strategies.

### **Adjusted Daily Profit per $1,000 (DP1K - Adj)**
- **Value**: `DP1k (Adj)`
- **Purpose**: Normalises the realised profit generated daily for $1,000 of average capital utilised, adjusted for the actual average capital utilised.
- **Impact**: Offers a more accurate performance measure by factoring in actual capital usage, enabling traders to better understand strategy efficiency.

### **Compound Annual Growth Rate (CAGR)**
- **Value**: `CAGR`
- **Purpose**: Reflects the annualised return based on realised profits from trading. This calculation considers all closed trades, including fees, to deliver a precise measure of long-term performance.
- **Impact**: Helps traders assess the sustainability and overall effectiveness of their strategy over time.

### **Adjusted Compound Annual Growth Rate (CAGR - Adj)**
- **Value**: `CAGR (Adj)`
- **Purpose**: Provides a forward-looking measure of performance by incorporating realised profits, unrealised profit or loss on open positions, and the maximum capital utilised. This metric calculates the annualised return, combining realised and unrealised performance for a comprehensive growth outlook.
- **Impact**: Equips traders with a holistic view of the strategy's current and potential growth, supporting informed decision-making.

### **Earnings (Monthly)**
- **Value**: `Earnings (Mth)`
- **Purpose**: Estimates the total realised profit generated over a month based on the current Adjusted Daily Profit per $1,000 (DP1K (Adj)) of average capital utilised.
- **Impact**: Gives traders a projected view of monthly returns, useful for planning and performance evaluation.

### **Earnings (Yearly)**
- **Value**: `Earnings (Yr)`
- **Purpose**: Estimates the total realised profit generated over a year based on the current Adjusted Daily Profit per $1,000 (DP1K (Adj)) of average capital utilised.
- **Impact**: Provides a long-term projection of profitability, aiding traders in strategic planning and setting realistic expectations.

## Risk Metrics
Risk metrics focus on capital allocation and exposure, providing insight into how effectively the strategy manages risk. Metrics such as Average Capital Used and Maximum Capital Used highlight resource utilisation, while settings like Trend Protection and Soft Reducing ensure the strategy adapts to market conditions to preserve capital. These metrics allow traders to align their risk tolerance with the strategy’s operational behaviour.

### **Average Capital Used**
- **Value**: `Avg Cap Used`
- **Purpose**: Represents the average amount of capital actively utilised during the trading period. This metric highlights how efficiently the strategy is allocating funds to execute trades and generate returns.
- **Impact**: Offers insight into the consistency of capital deployment, helping traders evaluate whether their strategy is effectively utilising available resources to maximise profitability.

### Trend Protection
- **Value**: `Trend Protection`
- **Purpose**: Prevents buying during a macro downtrend, determined by the relationship between the price and SMA200 on the H4 timeframe.
- **Impact**: Reduces the likelihood of entering trades in unfavourable market conditions, aligning trades with positive trends.

### **Maximum Capital Used**
- **Value**: `Max Cap Used`
- **Purpose**: Reflects the highest level of capital exposure during the trading period. This metric provides a snapshot of the peak capital deployed by the strategy, offering insight into the risk and capacity utilisation.
- **Impact**: Helps traders assess the strategy's risk tolerance by understanding the maximum capital committed at any point. This enables them to refine capital allocation limits and ensure the strategy aligns with their overall risk management goals.

### Capital Cost
- **Value**: `Capital Cost`
- **Purpose**: Indicates the total amount currently invested in the trading asset.
- **Impact**: Provides a clear understanding of capital allocation and exposure.

### Soft Reducing
- **Value**: `Soft Reducing`
- **Purpose**: Triggers when invested capital exceeds a predefined limit, allowing for a controlled reduction of positions.
- **Impact**: Ensures capital is not overexposed, managing risk even if reductions incur losses.

### Capital Pressure
- **Value**: `Capital Pressure`
- **Purpose**: Shows the percentage of allocated capital used for investments.
- **Impact**: Helps assess over-allocation risks, promoting better capital management.

## Partial Sell Metrics
Partial sell metrics offer a granular view of profitability management by enabling traders to execute profitable partial sell orders. Metrics such as Active, Amount, Rate, Distance, and NPU help traders assess market conditions and the feasibility of partial sell strategies. This ensures controlled risk management while maximising profitability, even during volatile market conditions.

### Active
- **Value**: `Active`
- **Purpose**: Indicates whether partial sell functionality is enabled and conditions are met.
- **Impact**: Ensures profitable partial sell execution when the market conditions align with the strategy.

### Amount
- **Value**: `Amount`
- **Purpose**: Reflects the quantity of units eligible for profitable partial sell.
- **Impact**: Assists in optimising trade size, reducing risk while realising profits.

### Rate
- **Value**: `Rate`
- **Purpose**: Indicates whether the current market price aligns with partial sell targets.
- **Impact**: Helps identify opportune moments for partial sell execution.

### Distance
- **Value**: `Distance`
- **Purpose**: Represents the percentage gap between the current price and the partial sell target.
- **Impact**: Informs traders of proximity to profit-taking opportunities.

### NPU (Profitable Units)
- **Value**: `NPU`
- **Purpose**: Quantifies the amount of profitable units that can be sold below the unit cost.
- **Impact**: Ensures trades align with profitability goals, even in challenging market conditions.

### Rate
- **Value**: `Rate`
- **Purpose**: Represents the unit cost rate of the potential partial sell.
- **Impact**: Informs traders of price relative to the required partial sell rate.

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