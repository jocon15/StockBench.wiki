# Strategies
With StockBench, we give you the freedom to create and test different strategies. There are some pretty basic rules 

In this tutorial, we'll show you how to create a strategy from scratch and provide some pointers to help you create your own.

## Imports
Before we build a strategy, you'll need these imports.
```
import time
from StockBench.simulator import Simulator
import StockBench.constants as const
```

## Python Dictionaries
The strategy is defined inside of a Python dictionary. 
`my_strategy = {}`

## Picking a Start Date
StockBench provides support for selecting a start and end date so you can simulate over any size window where data is available. Let's suppose that we want our simulation window to be 1 year. The simulation uses UNIX timestamps. We use the `time.time()` fragment to get the today's date in UNIX. StockBench's const file provides some helpful conversions that you can use. In this example, we use the `const.SECONDS_1_YEAR` to get the UNIX date a year ago. 
```
my_strategy = {
    'start': int(time.time()) - const.SECONDS_1_YEAR
}
```

## Picking an End Date
Similar to the start date, the end date is also a UNIX timestamp. In this example, we're going to to set the end date of the simulation to today's date converted to UNIX, once again using `time.time()`. 
```
my_strategy = {
    'start': int(time.time()) - const.SECONDS_1_YEAR,
    'end': int(time.time())
}
```

## Buying vs. Selling

## OR Rules

## AND Rules