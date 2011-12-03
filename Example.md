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
    db.scheduler_configuration_collection.insert({'entry_name': 'site_hourly_agg', 'interval_seconds': 20, 'type': 'type_vertical_aggregator', 'process_name': 'SiteHourlyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'site_daily_agg', 'interval_seconds': 40, 'type': 'type_vertical_aggregator', 'process_name': 'SiteDailyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'site_monthly_agg', 'interval_seconds': 10800, 'type': 'type_vertical_aggregator', 'process_name': 'SiteMonthlyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'site_yearly_agg', 'interval_seconds': 21600, 'type': 'type_vertical_aggregator', 'process_name': 'SiteYearlyAggregator'});

    db.scheduler_configuration_collection.insert({'entry_name': 'client_daily_agg', 'interval_seconds': 10800, 'type': 'type_horizontal_aggregator', 'process_name': 'ClientDailyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'client_monthly_agg', 'interval_seconds': 21600, 'type': 'type_horizontal_aggregator', 'process_name': 'ClientMonthlyAggregator'});
    db.scheduler_configuration_collection.insert({'entry_name': 'client_yearly_agg', 'interval_seconds': 43200, 'type': 'type_horizontal_aggregator', 'process_name': 'ClientYearlyAggregator'});

    db.scheduler_configuration_collection.insert({'entry_name': 'alert_daily_worker', 'interval_seconds': 10800, 'type': 'type_alert', 'process_name': 'AlertDailyWorker'});
    db.scheduler_configuration_collection.insert({'entry_name': 'garbage_collector', 'interval_seconds': 60, 'type': 'type_garbage_collector', 'process_name': 'GarbageCollectorWorker'});


For every record in the DB, Scheduler starts a thread that wakes up every **interval_seconds**, checks if there are results from the sleep time, updates timeperiod, and fires an event for given process/aggregator. This quantum of time is also called "tick".

During lifetime of timeperiod processing Scheduler may issue thousands of the units_of_work. For example if we want to update yearly statistics 3 times per day (every 8 hours) then 1095 units of work will be issued for every yearly timperiod (365 days * 3 times)
