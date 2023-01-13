## Rules Structure
Rules are broken down into 2 parts, indicator and trigger. Let's see an example:
`'RSI': '<30'`
Here, `'RSI'` is the indicator. `'<30'` is the trigger. When, you define this rule, the simulator will compare the data of the indicator to the trigger. If the expression evaluates to either true or false.

Based on the rule structure you set up in the strategy, if the correct conditions are met, the simulator buys and sells.

For more information on triggers and indicators, check out their dedicated pages:

- [Triggers](https://github.com/jocon15/StockBench/wiki/Triggers) 
- [Indicators](https://github.com/jocon15/StockBench/wiki/Indicators)



## Indicators
Indicators are essentially different analytical algorithms to run on the market data.

### Price

### Simple Moving Average (SMA)
SMA is one of the most popular indicators used in asset analysis.

The indicator for SMA allows you to define a custom SMA size, which gets put as the suffix of the indicator.
```
'SMA20': '>256'

'SMA200': '=312'
```

### Relative Strength Index (RSI)
RSI is another popular indicator.

The indicator has a default size of 14, but you can specify your own size in the indicator suffix.
```
'RSI': '<=30'

'RSI22': '>60'
```

### Candle Stick Colors

### Stop Profit

### Stop Loss