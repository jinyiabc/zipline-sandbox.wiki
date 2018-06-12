schedule_function(func=myfunc, date_rule=date_rule, time_rule=time_rule, calendar=calendar, half_days=True)

Automatically run a function on a predetermined schedule. Can only be called from inside initialize.

Parameters
func: The name of the function to run. This function must accept context and data as parameters, which will be the same as those passed to handle_data.

date_rule: Specifies the date portion of the schedule. This can be every day, week, or month and has an offset parameter to indicate days from the first or last of the month. The default is daily, and the default offset is 0 days. In other words, if no date rule is specified, the function will run every day.

The valid values for date_rule are:

date_rules.every_day()
date_rules.week_start(days_offset=0)
date_rules.week_end(days_offset=0)
date_rules.month_start(days_offset=0)
date_rules.month_end(days_offset=0)
time_rule: Specifies the time portion of the schedule. This can be set as market_open or market_close and has an offset parameter to indicate how many hours or minutes from the market open or close. The default is market open, and 1 minute before close.

The valid values for time_rule are:

time_rules.market_open(hours=0, minutes=1)
time_rules.market_close(hours=0, minutes=1)
calendar: Specifies the calendar on which the time rules will be based. To set a calendar, you must first import calendars from the quantopian.algorithm module. calendars.US_EQUITIES or calendars.US_FUTURES. The default is the calendar on which a backtest is run. The US Equities calendar day opens at 9:30AM and closes at 4:00PM (ET) while the US Future calendar day opens at 6:30AM and closes at 5:00PM (ET).

The valid values for calendar are:

calendars.US_EQUITIES
calendars.US_FUTURES
half_days: Boolean value specifying whether half-days should be included in the schedule. If false, the function will not be called on days with an early market close. The default is True. If your function execution lands on a half day and this value is false, your function will not get run during that week or month cycle.

Returns
None
