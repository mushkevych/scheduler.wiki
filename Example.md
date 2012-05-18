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
    db.scheduler_configuration_collection.ensureIndex( {process_name : 1}, {unique: true} );

    // *** VERTICAL AGGREGATORS ***
    db.scheduler_configuration_collection.insert({'process_name': 'SiteHourlyAggregator', 'state' : 'state_on', 'interval_seconds': 20});
    db.scheduler_configuration_collection.insert({'process_name': 'SiteDailyAggregator', 'state' : 'state_on', 'interval_seconds': 40});
    db.scheduler_configuration_collection.insert({'process_name': 'SiteMonthlyAggregator', 'state' : 'state_on', 'interval_seconds': 10800});
    db.scheduler_configuration_collection.insert({'process_name': 'SiteYearlyAggregator', 'state' : 'state_on', 'interval_seconds': 21600});

    db.scheduler_configuration_collection.insert({'process_name': 'ClientMonthlyAggregator', 'state' : 'state_on', 'interval_seconds': 10800});
    db.scheduler_configuration_collection.insert({'process_name': 'ClientMonthlyAggregator', 'state' : 'state_on', 'interval_seconds': 21600});
    db.scheduler_configuration_collection.insert({'process_name': 'ClientYearlyAggregator', 'state' : 'state_on', 'interval_seconds': 43200});

    db.scheduler_configuration_collection.insert({'process_name': 'AlertDailyWorker', 'state' : 'state_on', 'interval_seconds': 10800});
    db.scheduler_configuration_collection.insert({'process_name': 'GarbageCollectorWorker', 'state' : 'state_on', 'interval_seconds': 60});
    

For every record in the DB, Scheduler starts a thread that wakes up every **interval_seconds**. In presented case, we have SiteHourlyAggregator being triggered every 600 secs (10 min) to sum-up all information for given hourly time-period. The same triggering time frame has GarbageCollector.

As soon as Scheduler thread, associated with SiteHourlyAggregator, wakes up - it computes timeperiod that is currently being computed and either:

* Fires new unit_of_work for this timeperiod 
* Updated current unit_of_work, if its state is STATE_REQUESTED or STATE_INVALID and publishes to MQ only ObjectId of the existing unit_of_work
* Marks this timeperiod as STATE_PROCESSED and STATE_SKIPPED (in this case no new unit_of_work are published)

Special case is when worker/aggregator is busy with processing previous unit_of_work and Scheduler sends in new one. In this case aggregator/worker will:

* Keep processing its current unit_of_work
* All units of work that were issues by Scheduler meanwhile - are subject to GarbageCollector life-support time frame.
I.e. they can be canceled by Scheduler if they are not processed in 48 hours - thus - taking our excessive computational overhead in case of improper Scheduler configuration or underestimated hardware provision.
* Under normal circumstances, Scheduler will issue one new unit_of_work, and will keep updating it until either GarbageCollector marks it as STATE_SKIPPED or worker/aggregator finally process it.