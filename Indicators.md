Indicators are essentially different analytical algorithms to run on the market data.

## Price
Price is a fundamental aspect of assent analysis. In face, almost all analysis algorithms are based off price.

```
'price': '=20'

'price': '>30'
```

Price is charted as candlesticks. Candlesticks (otherwise known as OHLC) are commonly used to showcase the Open, High, Low, and Close prices for a specific interval. In this case, the interval is 1 day. StockBench does not currently support any other intervals of data.

- [ ] image of just a price chart here

## Simple Moving Average (SMA)
SMA is one of the most popular indicators used in asset analysis.

The indicator for SMA allows you to define a custom SMA size, which gets put as the suffix of the indicator.
```
'SMA20': '>256'

'SMA200': '=312'
```

When SMA is charted, it will appear as a line on top of the price data.

- [ ] add image of sma chart

## Relative Strength Index (RSI)
RSI is another popular indicator.

The indicator has a default size of 14, but you can specify your own size in the indicator suffix.
```
'RSI': '<=30'

'RSI22': '>60'
```

When RSI is charted, the RSI will be plotted on a chart below the price data. Any trigger values defined in the strategy will be plotted as horizontal lines on the RSI chart.

- [ ] add image of rsi chart

## Candle Stick Colors

## Stop Profit

## Stop Loss