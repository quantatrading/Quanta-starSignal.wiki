# Frequently Asked Questions (FAQ) for Quanta starSignal

Welcome to the comprehensive FAQ section for Quanta starSignal. This section aims to assist new and existing users by providing detailed answers to a range of common questions about setting up, configuring, and effectively using Quanta starSignal in cryptocurrency trading.

## General Setup

### What is Quanta starSignal?
Quanta starSignal is an advanced cryptocurrency trading algorithm designed to optimise trading through automation and detailed technical analysis, suitable for novice traders.

### How do I obtain a Quanta starSignal license?
Licenses can be obtained by joining the Quanta channel through the Gunbot telegram group. There, you can also engage with a community of traders, get real-time assistance and share trading parameters with other Quanta starSignal users.

### What are the prerequisites for running Quanta starSignal?
You will need:
- A computer or VPS/VDS with Windows 10/11, macOS, or Linux.
- A stable internet connection.
- An exchange account on a platform supported by Gunbot with API trading enabled.
- Basic knowledge of cryptocurrency trading and risk management.

## Configuration and Customisation

### How can I configure the trade limit to match my investment preferences?
Adjust the `TRADE_LIMIT` parameter within the basic strategy settings to set the amount of the base asset you wish to allocate per trade. This helps manage risk and customise the trading size according to your investment strategy.

### What are the different trading personas?
- **Scalper**

  - The scalper persona is for those who thrive on fast-paced, high-frequency trading. With a PERIOD of 1, the algorithm reacts to the smallest market fluctuations, designed for traders who want to maximise opportunities from short, sharp price movements. If you’re someone who prefers to stay actively engaged and is comfortable with rapid decisions, scalping is your style. It’s built for precision and speed, where each trade captures quick profits while minimising exposure.

- **Day Trader**

  - The day trader persona is ideal for those who want a more balanced approach to trading. With a PERIOD of 5, the algorithm extends its focus to broader market activity, allowing for a slightly steadier rhythm of trades. This is suited to traders who don’t want to act on every small fluctuation but still wish to capture meaningful opportunities as they emerge. If you value a mix of activity and structure, the day trader persona provides a reliable pace that aligns with intraday trends.

- **Swing Trader**

  - Swing traders prefer to let their trades play out over a slightly longer horizon. With a PERIOD of 15, the algorithm becomes more deliberate, taking into account patterns that require a touch more patience to develop. This persona is well-suited for traders who don’t mind waiting for clearer signals and want to reduce overtrading by focusing on stronger, more decisive movements in the market. It’s a great option for those who want to trade less frequently but with greater confidence.

- **Position Trader**

  - The position trader persona caters to those who are methodical and calculated in their approach. With a PERIOD of 60, the algorithm takes the most measured stance, carefully evaluating market conditions before acting. This persona is perfect for traders who prioritise thoughtful decision-making and want to minimise noise from frequent changes in the market. It’s best for those who prefer to let the algorithm work in a more conservative, steady manner, focusing on maximising impact with fewer trades.

### Can I start Quanta starSignal with only quote balance?
You can, but you must set `BOUGHT_PRICE` as an override on your trading pair so starSignal knows the price the quote was acquired at AND you must start with a new state file with `IGNORE_TRADES_BEFORE` set.

For example: I have 10 SOL with an average buy price of $150 - `BOUGHT_PRICE: 150,` must be set in your overrides before you start trading. `BOUGHT_PRICE` will automatically be disabled as soon as a valid price is available at the exchange. The trading pair state file must be removed after `IGNORE_TRADES_BEFORE`. You can do this by setting `IGNORE_TRADES_BEFORE`, stopping Gunbot core process and removing the pair state file from the root/json and root/json/backup directory.

## Safety Features

### What is the impact of enabling Trend Protection?
Enabling `TREND_PROTECTION` helps prevent purchasing during a bearish trend, which can protect against significant losses during market downturns. It's especially useful in volatile markets.

![Example of `TREND_PROTECTION` protecting capital during a bearish trend](https://github.com/quantatrading/Quanta-starSignal/assets/3750100/e7d2cc5c-dafd-485b-98c3-fc9607dcafd0)
**Practical example of `TREND_PROTECTION` protecting capital during a bearish trend.**

## Performance and Troubleshooting

### Why aren't my trades executing?
Check the following:
- Ensure your API keys are correctly configured and have trading permissions.
- Verify that your `TRADE_LIMIT` and `MIN_VOLUME_TO_SELL` settings comply with the exchange's minimum trade requirements.
- Ensure there are no active safety settings like `TREND_PROTECTION` preventing trades under current market conditions.
- Check your console logs for any exchange returns which typically contain codes or descriptions of why the exchange did not post your order - you can search or grep for `Posting`.

![image](https://github.com/user-attachments/assets/556aad51-c0b4-416d-a68b-d35f90f14419)
**Example of PM2 logs where `Posting` was searched for to see starSignal posting the order and the exchange returning a descriptive error.**

### What should I do if refresh speed is slow?
Cycle speed is complex and depends on variables such as how many pairs you are trading, how much order history do you have, what exchange delay and rate limit are you running.

Consider the following steps to understand cycle performance:

- The right hand side bar has [3 metrics](https://github.com/quantatrading/Quanta-starSignal/wiki/5.-Algorithm-Metrics#operational-metrics) - `Refresh Speed`, `Code Proc Time` and `Last API Call`. `Code Proc Time` is the end to end time in seconds that Quanta starSignal code took to run.
- `Refresh Speed` will naturally be much longer, this is normal and is the round trip for Gunbot core to get to the exchange, gather and process the data.
- Check your `DELAY` and `RATELIMIT` in Gunbot exchange settings.
- Websockets are in beta and will help with overall refresh speed. **Do your research before activating websockets, beta can come with unintended consequences.**

## Bugs & Features

### How do I request a new feature?
Features can be requested by completing the `Feature Request` [report](https://github.com/quantatrading/Quanta-starSignal/issues/new/choose). Please include all supporting information with a clear and concise description of what the feature is, how it would work etc.

### How do I raise a bug fix?
Bug fixes can be raised by completing the `Bug Report` [report](https://github.com/quantatrading/Quanta-starSignal/issues/new/choose). Bug reports must contain a concise description of what the observed problem is and must also contain a safeconfig, state file (both state.json and starSignal-state.json) and logs (pm2 or whatever your favourite log capture is). **Bug reports raised without supporting information will not be progressed.**

## Legal and Regulatory

### Is Quanta starSignal compliant with cryptocurrency trading regulations?
While Quanta starSignal provides a method for trading, compliance with local laws and regulations is the responsibility of the user. It's crucial to understand and adhere to the legal frameworks governing cryptocurrency trading in your jurisdiction.

### How do I ensure my trading activity is secure?
- Use strong, unique passwords for all trading-related accounts.
- Enable two-factor authentication (2FA) on your exchange and trading accounts.
- Regularly update Gunbot and your operating system to receive the latest security enhancements.
- Be cautious with API key permissions; restrict them to trading only, without withdrawal rights.

## Additional Resources

### Where can I find tutorials or user guides for Quanta starSignal?
Comprehensive resources, including step-by-step tutorials and user guides, are available on the Quanta starSignal [wiki page](https://github.com/quantatrading/Quanta-starSignal/wiki). Additionally, tutorial videos and community support can be accessed through the Quanta Telegram channel.

We hope this FAQ provides you with the clarity and support needed to enhance your trading experience with Quanta starSignal. For further assistance, do not hesitate to reach out to the community or check the detailed documentation available online.
