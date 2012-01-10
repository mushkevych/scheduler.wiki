Let's review example, that comes with Scheduler.
We will use next components:

* Supervisor: daemon that starts and monitors system processes; kills/restarts them if needed
* Event Generator: publishes to RabbitMQ messages simulating user clicks on the web-site
* Single Session Worker: listens to RabbitMQ and forms Session object out of separated messages
* Site Hourly Aggregator: parses session objects for a particular hourly timeperiod and aggregates them into <site hourly> statistics 
* GarbageCollector: reviews if any of the units_of_work have failed and needs to be re-triggered 
* Scheduler: responsible for triggering data processing and updating time-period

Scheduler starts with building timetable for every vertical. Instructions are stored in scheduler_configuration_collection in MongoDB. It is populated as following:

    db.createCollection('scheduler_configuration_collection');
    db.scheduler_configuration_collection.ensureIndex( {entry_name : 1}, {unique: true} );

    // *** VERTICAL AGGREGATORS ***
    db.scheduler_configuration_collection.insert({'entry_name': 'site_hourly_agg', 'interval_seconds': 600, 'type': 'type_vertical_aggregator', 'process_name': 'SiteHourlyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'site_daily_agg', 'interval_seconds': 1800, 'type': 'type_vertical_aggregator', 'process_name': 'SiteDailyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'site_monthly_agg', 'interval_seconds': 10800, 'type': 'type_vertical_aggregator', 'process_name': 'SiteMonthlyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'site_yearly_agg', 'interval_seconds': 21600, 'type': 'type_vertical_aggregator', 'process_name': 'SiteYearlyAggregator'});

    db.scheduler_configuration_collection.insert({'entry_name': 'client_daily_agg', 'interval_seconds': 10800, 'type': 'type_horizontal_aggregator', 'process_name': 'ClientDailyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'client_monthly_agg', 'interval_seconds': 21600, 'type': 'type_horizontal_aggregator', 'process_name': 'ClientMonthlyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'client_yearly_agg', 'interval_seconds': 43200, 'type': 'type_horizontal_aggregator', 'process_name': 'ClientYearlyAggregator'});

    db.scheduler_configuration_collection.insert({'entry_name': 'alert_daily_worker', 'interval_seconds': 10800, 'type': 'type_alert', 'process_name': 'AlertDailyWorker'});
    db.scheduler_configuration_collection.insert({'entry_name': 'garbage_collector', 'interval_seconds': 600, 'type': 'type_garbage_collector', 'process_name': 'GarbageCollectorWorker'});


For every record in the DB, Scheduler starts a thread that wakes up every **interval_seconds**, checks if there are results from the sleep time, updates timeperiod, and fires an event for given process/aggregator. This quantum of time is also called "tick".

During lifetime of timeperiod processing Scheduler may issue thousands of the units_of_work. For example if we want to update yearly statistics 3 times per day (every 8 hours) then 1095 units of work will be issued for every yearly timperiod (365 days * 3 times).

In presented case, we have SiteHourlyAggregator being triggered every 600 secs (10 min) to sum-up all information for given hourly time-period.
Every timeperiod is born in state STATE_EMBRYO. It means that no unit_of_work has ever been assigned to this timeperiod. Once assigned timeperiod state switches to STATE_IN_PROGRESS and remains in this state until:
- Hourly timeperiod range crosses it timely range (for instance, if timeperiod is 20:00 of the 2011-01-01 and currently it is 21:10 of the the 2011-01-01, then timeperiod has crossed it time boundaries) and it has been successfully transferred to STATE_FINAL_RUN. 
This state indicates that this is final processing before Scheduler can move timeperiod to STATE_PROCESSED
- There are continuous problems with timeperiod processing, what causes Scheduler to re-trigger it for more than 48 hours (life support time frame).
After crossing life support time frame, Scheduler switches state to STATE_SKIPPED. In this state timeperiod will never trigger new unit_of_work.
Any dependent timeperiods will be marked as STATE_SKIPPED too.
- In case user requests to skip timeperiod Scheduler moves state to STATE_SKIPPED.

Few words about algorithm of the GarbageCollector.
It selects all units of work satisfying next criteria and re-triggers them:
- Units of work must have created_at timestamp within last 48 hours
- Units of work must be in STATE_IN_PROGRESS, STATE_REQUESTED, STATE_INVALID states
During re-triggering state is changed to STATE_REQUESTED and unit_of_work ObjectId (record id in the MongoDB) is placed into MQ destined to the proper worker/aggregator
In case unit of work has crossed 48 hour-life-support time frame, GarbageCollector switches it to state STATE_CANCELED.

As soon as Scheduler sees unit_of_work in state STATE_CANCELED, it marks timeperiod as STATE_SKIPPED.



