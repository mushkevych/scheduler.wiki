Scheduler is state machine that works with concept of time-period. 

### Timeperiods
Timeperiod can be one of:
- hourly 
- daily
- monthly
- yearly

For example: 
* Statistics (number of page-views, number of unique visitors, etc) for particular domain **a.com** for period from 10:00:00 of 1 of Jan 2011 till 10:59:59 of 1 of Jan 2011 comprise **hourly period** of statistics.

* Statistics aggregation from 00:00:00 of 1 of Jan 2011 till 23:59:59 of 1 of Jan 2011 comprise **daily period** statistics

* Statistics aggregation from 00:00:00 of 1 of Jan 2011 till 23:59:59 of 31 of Jan 2011 comprise **monthly period** statistics

* All-year statistics result in **yearly period**

### Timetable 
Scheduler organize timperiods in tree-like structures.
root <- yearly periods <- monthly periods <- daily periods <- hourly periods

Each level of the tree can be considered as complete only if all nested timeperiods are in STATE_PROCESSED or STATE_SKIPPED states

