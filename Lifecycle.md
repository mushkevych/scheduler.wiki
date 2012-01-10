For every record in the DB, Scheduler starts a thread that wakes up every **interval_seconds**, checks if there are results from the sleep time, updates timeperiod, and fires an event for given process/aggregator. This quantum of time is also called "tick".

During lifetime of timeperiod processing Scheduler may issue thousands of the units_of_work. For example if we want to update yearly statistics 3 times per day (every 8 hours) then 1095 units of work will be issued for every yearly timperiod (365 days * 3 times).

Every timeperiod is born in state STATE_EMBRYO. It means that no unit_of_work has ever been assigned to this timeperiod. Once assigned timeperiod state switches to STATE_IN_PROGRESS and remains in this state until:

* Hourly timeperiod range crosses it timely range (for instance, if timeperiod is 20:00 of the 2011-01-01 and currently it is 21:10 of the the 2011-01-01, then timeperiod has crossed it time boundaries) and it has been successfully transferred to STATE_FINAL_RUN. 
This state indicates that this is final processing before Scheduler can move timeperiod to STATE_PROCESSED
* There are continuous problems with timeperiod processing, what causes Scheduler to re-trigger it for more than 48 hours (life support time frame).
After crossing life support time frame, Scheduler switches state to STATE_SKIPPED. In this state timeperiod will never trigger new unit_of_work.
Any dependent timeperiods will be marked as STATE_SKIPPED too.
* In case user requests to skip timeperiod Scheduler moves state to STATE_SKIPPED.

Few words about algorithm of the GarbageCollector.
It selects all units of work satisfying next criteria and re-triggers them:

* Units of work must have created_at timestamp within last 48 hours
* Units of work must be in STATE_IN_PROGRESS, STATE_REQUESTED, STATE_INVALID states
During re-triggering state is changed to STATE_REQUESTED and unit_of_work ObjectId (record id in the MongoDB) is placed into MQ destined to the proper worker/aggregator
In case unit of work has crossed 48 hour-life-support time frame, GarbageCollector switches it to state STATE_CANCELED.

As soon as Scheduler sees unit_of_work in state STATE_CANCELED, it marks timeperiod as STATE_SKIPPED.