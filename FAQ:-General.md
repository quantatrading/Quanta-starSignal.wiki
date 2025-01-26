# Frequently Asked Questions (FAQ) for Quanta starSignal

Welcome to the comprehensive FAQ section for Quanta starSignal. This section aims to assist new and existing users by providing detailed answers to a range of common questions about setting up, configuring, and effectively using Quanta starSignal in cryptocurrency trading.

## General Setup

### What is Quanta starSignal?
Quanta starSignal is an advanced cryptocurrency trading algorithm designed to optimise trading through automation and detailed technical analysis, suitable for novice traders.

### How do I obtain a Quanta starSignal license?
Licenses can be obtained by joining the Quanta channel through the Gunbot telegram group. There, you can also engage with a community of traders, get real-time assistance and share trading parameters with other Quanta starSignal users. Detailed information is available [here](https://github.com/quantatrading/Quanta-starSignal/wiki/Getting-Started#obtaining-an-starsignal-licence).

## Configuration and Customisation

### How can I configure the trade limit to match my investment preferences?
Adjust the `TRADE_LIMIT` parameter within the basic strategy settings to set the amount of the base asset you wish to allocate per trade. This helps manage risk and customise the trading size according to your investment strategy.

### What are the different trading personas?
Trading persona's are [documented here](https://github.com/quantatrading/Quanta-starSignal/wiki/How-starSignal-Works#understanding-trading-personas)

### Can I start Quanta starSignal with only quote balance?
It is best that you manage your quote balance before starting starSignal. Quanta starSignal should start with base balance only as it creates a wide ranging price averageing over time.

## Safety Features

### What is the impact of enabling Trend Protection?
Enabling `TREND_PROTECTION` helps prevent purchasing during a bearish trend, which can protect against significant losses during market downturns. It's especially useful in volatile markets. This means that no buy orders will be placed if active and price is in a macro down trend. Sell orders will continue to be posted at profitable opportunities.

## Performance and Troubleshooting

### Why aren't my trades executing?
Check the following:
- Ensure your API keys are correctly configured and have trading permissions.
- Verify that your `TRADE_LIMIT` and `MIN_VOLUME_TO_SELL` settings comply with the exchange's minimum trade requirements.
- Ensure there are no active safety settings like `TREND_PROTECTION` preventing trades under current market conditions.
- Check your console logs for any exchange returns which typically contain codes or descriptions of why the exchange did not post your order - you can search or grep for `Posting`.

![image](https://github.com/user-attachments/assets/556aad51-c0b4-416d-a68b-d35f90f14419)
**Example of PM2 logs where `Posting` was searched for in a different strategy posting the order and the exchange returning a descriptive error.**

### Partial sell orders are not being posted?
Ensure that your trade limit is correct against the minimum notional transaction size in your exchange. More information [here](https://github.com/quantatrading/Quanta-starSignal/wiki/Configuration#basic-strategy-settings).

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
Comprehensive resources, including step-by-step tutorials and user guides, are available on the Quanta starSignal [wiki page](https://github.com/quantatrading/Quanta-starSignal/wiki).
