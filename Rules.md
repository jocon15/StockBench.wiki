## Rules Structure
Rules are broken down into 2 parts, indicator and trigger. Let's see an example:
`'RSI': '<30'`
Here, `'RSI'` is the indicator. `'<30'` is the trigger. When, you define this rule, the simulator will compare the data of the indicator to the trigger. If the expression evaluates to either true or false.

Based on the rule structure you set up in the strategy, if the correct conditions are met, the simulator buys and sells.

For more information on triggers and indicators, check out their dedicated pages:

- [Triggers](https://github.com/jocon15/StockBench/wiki/Triggers) 
- [Indicators](https://github.com/jocon15/StockBench/wiki/Indicators)


## Triggers
Triggers are generally the same for each rule, but there are some exceptions. For trigger specifics, find the indicator you want below. It'll have trigger specifics if they deviate from the generic here.

During a simulation, the indicator is going to be matched with the value of that indicator for that specific day in the window. Then, the comparison is going to be made between the indicator value and the trigger.

The trigger should start with the operator. The supported operator types are:

- '<'
- '>'
- '<='
- '>='
- '=' (equality)

The trigger value should immediately follow the the operator value. Decimal trigger values are not currently supported, so use integer values.

#### Variable Triggers
StockBench currently offers support for '$price' variable trigger value. An example of the usage is `'SMA20': '>$price'`. The simulator maps the current price of the asset to the comparison for that specific date in the window.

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