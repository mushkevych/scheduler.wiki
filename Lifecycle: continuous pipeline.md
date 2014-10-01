For every record in the **scheduler_managed_entry** table, Scheduler starts a handler thread that wakes at **trigger_time**, checks whether there are any pending updates, updates job, and fires an event for given process/aggregator if needed. This quantum of time is known to the system as "tick".

During the lifetime of a timeperiod processing Scheduler may issue thousands of unit_of_work. For example if we want to update a yearly statistics 3 times per day (every 8 hours) then 1095 units of work will be issued for every yearly timperiod (365 days * 3 times).

Every timeperiod is born in state STATE_EMBRYO. It means that no unit_of_work has ever been assigned to this timeperiod. Once assigned a timeperiod state switches to STATE_IN_PROGRESS and remains in this state until:

* timeperiod range crosses it time qualifier boundaries (for instance, if timeperiod time qualifier is **hourly** and equals to 201101012000 (20:00:00-20:59:59 of 2011-01-01) and current UTC time is 21:10 of the 2011-01-01 then timeperiod has crossed its boundary) and it has been successfully transferred to STATE_FINAL_RUN. 
This state indicates that this is final processing before Synergy Scheduler can move timeperiod to STATE_PROCESSED
* There are continuous problems with the timeperiod processing, that causes Synergy Scheduler to re-trigger it for more than 48 hours (life support time frame).
After crossing the life support time frame, Scheduler switches timeperiod state to STATE_SKIPPED. In this state timeperiod will never be assigned a new unit_of_work.
Any dependent timeperiods will be marked as STATE_SKIPPED too.
* In case a user requests to skip the timeperiod over UI, Scheduler moves timeperiod's state to STATE_SKIPPED.

Continuous state machine diagram
![Timeperiod state diagram](https://github.com/mushkevych/wiki_media/raw/master/timetable_record_states.png)

Few words about GarbageCollector's algorithm.
It selects all units of work satisfying next criteria and re-triggers them:

* Units of work must have **created_at** timestamp within last 48 hours
* Units of work must be in STATE_IN_PROGRESS, STATE_REQUESTED, STATE_INVALID states
During re-triggering state is changed to STATE_REQUESTED and unit_of_work ObjectId (record id in the DB) is placed into MQ destined to the proper worker/aggregator  
In case unit of work has crossed 48 hour-life-support time frame, GarbageCollector switches it to the STATE_CANCELED state.

As soon as Scheduler sees unit_of_work in state STATE_CANCELED, it marks the timeperiod as STATE_SKIPPED.  

unit_of_work state diagram  
![unit_of_work state diagram](https://github.com/mushkevych/wiki_media/raw/master/unit_of_work_states.png)
