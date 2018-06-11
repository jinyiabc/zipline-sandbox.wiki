## initialize(context)

**initialize** is called exactly once when our algorithm starts running and requires context as input. Any parameter initialization and one-time startup logic should go here.

**context** is an augmented Python dictionary used for maintaining state throughout the simulation process, and can be referenced in different parts of our algorithm. Any variables that we want to persist between function calls should be stored in context instead of using global variables. Context variables can be accessed and initialized using dot notation (context.some_attribute).

## before_trading_start(context, data)

**before_trading_start** is called once per day before the market opens and requires **context** and **data** as input. **context** is a reference to the same dictionary from initialize, and **data** is an object that stores several API functions that allow us to look up current or historical pricing and volume data for any asset.
**before_trading_start** is also where we get our pipeline's output, and do any pre-processing of the resulting data before using it for portfolio construction. We will cover this in the next lesson.

## schedule_function(func, day_rule, time_rule)
On Quantopian, algorithms can trade equities between 9:30AM-4PM Eastern Time on regular trading days, following the **NYSE** trading calendar. **schedule_function** allows us to execute custom functions at specified dates and times. For example, we can schedule a function to rebalance our portfolio at market open on the first day of each week as follows:

`schedule_function(`
    `rebalance,`
    `date_rule=date_rules.week_start(),`
    `time_rule=time_rules.market_open()`
`)  `

Scheduling functions should be done in initialize, and custom functions scheduled with this method need to take context and data as arguments. For a full list of date_rules and time_rules available, check out the [documentation](https://www.quantopian.com/help#ide-schedulefunction).