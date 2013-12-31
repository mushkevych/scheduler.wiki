Let's review example, that comes with Scheduler.
We will use next components:

* Supervisor: daemon that starts and monitors system processes; kills/restarts them if needed
* Event Generator: publishes to RabbitMQ messages simulating user clicks on the web-site
* Single Session Worker: listens to RabbitMQ and forms Session object out of separated messages
* Site Hourly Aggregator: parses session objects for a particular hourly timeperiod and aggregates them into <site hourly> statistics 
* GarbageCollector: reviews if any of the units_of_work have failed and needs to be re-triggered 
* Scheduler: responsible for triggering data processing and updating time-period

Scheduler starts with building timetable for every vertical. Instructions are stored in scheduler_configuration_collection in MongoDB. It is populated as following:

    db.createCollection('scheduler_configuration');
    db.scheduler_configuration.ensureIndex( {process_name : 1}, {unique: true} );

    // *** Scheduler Settings ***
    db.scheduler_configuration.insert({'process_name': 'SiteHourlyAggregator', 'state' : 'state_on', 'interval_seconds': 20});
    db.scheduler_configuration.insert({'process_name': 'SiteDailyAggregator', 'state' : 'state_on', 'interval_seconds': 40});
    db.scheduler_configuration.insert({'process_name': 'SiteMonthlyAggregator', 'state' : 'state_on', 'interval_seconds': 10800});
    db.scheduler_configuration.insert({'process_name': 'SiteYearlyAggregator', 'state' : 'state_on', 'interval_seconds': 21600});

    db.scheduler_configuration.insert({'process_name': 'ClientMonthlyAggregator', 'state' : 'state_on', 'interval_seconds': 10800});
    db.scheduler_configuration.insert({'process_name': 'ClientMonthlyAggregator', 'state' : 'state_on', 'interval_seconds': 21600});
    db.scheduler_configuration.insert({'process_name': 'ClientYearlyAggregator', 'state' : 'state_on', 'interval_seconds': 43200});

    db.scheduler_configuration.insert({'process_name': 'AlertDailyWorker', 'state' : 'state_on', 'interval_seconds': 10800});
    db.scheduler_configuration.insert({'process_name': 'GarbageCollectorWorker', 'state' : 'state_on', 'interval_seconds': 60});

For every record in the DB, Scheduler starts a thread that wakes up every **interval_seconds**. In presented case, we have SiteHourlyAggregator being triggered every 600 secs (10 min) to sum-up all information for given hourly time-period. The same triggering time frame has GarbageCollector.

As soon as Scheduler thread, associated with SiteHourlyAggregator, wakes up - it identifies most current timeperiod for this process (i.e. most recent that has not been finalized yet), computes its LOW and HIGH boundaries (in terms of object in the source table) and either:

* Fires a new unit_of_work for this timeperiod  
This happens if for given timeperiod there are no associated unit_of_work or they are in STATE_IN_PROGRESS, STATE_PROCESSED, STATE_CANCELED.
* Updates existing unit_of_work, if its state is STATE_REQUESTED or STATE_INVALID and publishes its ObjectId only to MQ  
* No new unit_of_work are published. This happens if there are no unresolved dependencies and its latest unit_of_work is resolved. Timeperiod is mared as either STATE_PROCESSED or STATE_SKIPPED.  

Special case is when worker/aggregator is busy with processing previous unit_of_work and Scheduler sends in new one. In this case aggregator/worker will:

* Keep processing its current unit_of_work  
* All units of work that were issued by Scheduler in the meanwhile - are subjects to GarbageCollector life-support time window.  
I.e. they can be canceled by Scheduler if they are not processed in 48 hours - thus - taking our excessive computational overhead in case of improper Scheduler configuration or underestimated hardware provision.
* Under normal circumstances, Scheduler will issue one new unit_of_work, and will keep updating it until either GarbageCollector marks it as STATE_SKIPPED or worker/aggregator finally process it.  
