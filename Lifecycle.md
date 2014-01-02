For every record in the scheduler_configuration table, Scheduler starts a thread that wakes up every **interval_seconds**, checks if there are results from the sleep time, updates timeperiod, and fires an event for given process/aggregator. This quantum of time is also called "tick".

During the lifetime of a timeperiod processing Scheduler may issue thousands of units_of_work. For example if we want to update a yearly statistics 3 times per day (every 8 hours) then 1095 units of work will be issued for every yearly timperiod (365 days * 3 times).

Every timeperiod is born in state STATE_EMBRYO. It means that no unit_of_work has ever been assigned to this timeperiod. Once assigned a timeperiod state switches to STATE_IN_PROGRESS and remains in this state until:

* Hourly timeperiod range crosses it timely range (for instance, if timeperiod is 20:00 of the 2011-01-01 and currently it is 21:10 of the the 2011-01-01, then timeperiod has crossed its time boundaries) and it has been successfully transferred to STATE_FINAL_RUN. 
This state indicates that this is final processing before Scheduler can move timeperiod to STATE_PROCESSED
* There are continuous problems with the timeperiod processing, that causes Scheduler to re-trigger it for more than 48 hours (life support time frame).
After crossing the life support time frame, Scheduler switches timeperiod state to STATE_SKIPPED. In this state timeperiod will never assigned new unit_of_work.
Any dependent timeperiods will be marked as STATE_SKIPPED too.
* In case a user requests to skip the timeperiod, Scheduler moves state to STATE_SKIPPED.

Timeperiod state diagram  
![Timeperiod state diagram](https://github.com/mushkevych/wiki_media/raw/master/timetable_record_states.png)

Few words about GarbageCollector's algorithm.
It selects all units of work satisfying next criteria and re-triggers them:

* Units of work must have **created_at** timestamp within last 48 hours
* Units of work must be in STATE_IN_PROGRESS, STATE_REQUESTED, STATE_INVALID states
During re-triggering state is changed to STATE_REQUESTED and unit_of_work ObjectId (record id in the DB) is placed into MQ destined to the proper worker/aggregator  
In case unit of work has crossed 48 hour-life-support time frame, GarbageCollector switches it to the STATE_CANCELED state.

As soon as Scheduler sees unit_of_work in state STATE_CANCELED, it marks timeperiod as STATE_SKIPPED.  

unit_of_work state diagram  
![unit_of_work state diagram](https://github.com/mushkevych/wiki_media/raw/master/unit_of_work_states.png)
