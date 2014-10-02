Let's review an example, that comes with Synergy Scheduler.
We will use next components:

* Supervisor: daemon that starts and monitors synergy processes; kills/restarts them if needed
* Event Generator: publishes messages to RabbitMQ simulating users activity on the web-site
* Single Session Worker: listens to RabbitMQ and forms Session object out of separated user's actions
* Site Hourly Aggregator: parses session objects for a particular hourly timeperiod and aggregates them into a \<site hourly\> statistics 
* Site Hourly Aggregator: parses session objects for a particular hourly timeperiod and aggregates them into a \<site hourly\> statistics 
* GarbageCollector: reviews if any unit_of_work have failed and needs to be re-triggered 
* Synergy Scheduler: responsible for triggering data processing and updating job state

Synergy Scheduler starts with building each tree in the timetable. This information is taken from context.py. For instance:  

    TREE_SITE_VERTICAL: _timetable_context_entry(
        tree_name=TREE_SITE_VERTICAL,
        tree_classname='synergy.scheduler.tree.FourLevelTree',
        enclosed_processes=[PROCESS_SITE_YEARLY, PROCESS_SITE_MONTHLY, PROCESS_SITE_DAILY, PROCESS_SITE_HOURLY],
        dependent_on=[],
        mx_name=TOKEN_SITE,
        mx_page=MX_PAGE_TRAFFIC),

Above block instructs scheduler to construct a FourLevelTree with site yearly, monthly, daily and hourly processes.  
Each of referenced processes must be declared in the context.py as in the following example:  

    PROCESS_SITE_HOURLY: _process_context_entry(
        process_name=PROCESS_SITE_HOURLY,
        classname='workers.site_hourly_aggregator.SiteHourlyAggregator.start',
        token=TOKEN_SITE,
        time_qualifier=QUALIFIER_HOURLY,
        exchange=EXCHANGE_MANAGED_WORKER,
        process_type=TYPE_MANAGED,
        source=COLLECTION_SINGLE_SESSION,
        sink=COLLECTION_SITE_HOURLY),

Next, process has to be assigned state machine and the triggering frequency. This is done in a separate file *mongodb_workers_schema.js* since frequency, governing state machine and other settings could be changed in run-time over UI:  
```db.scheduler_managed_entry.insert({'process_name': 'SiteHourlyAggregator', 'state' : 'state_on', 'trigger_time': 'every 600', 'pipeline_name': 'continuous', 'process_type': 'type_managed'}); ```

Above block will starts a Scheduler thread that wakes at the **trigger_time**. In presented case, we have SiteHourlyAggregator being triggered every 600 secs (10 min) to sum-up all information for given hourly time-period. 

As soon as Scheduler thread, associated with SiteHourlyAggregator wakes up - it identifies most current timeperiod for this process (i.e. most recent that has not been yet finalized), computes its LOWER and UPPER boundaries (in terms of object in the source table) and either:

* Fires a new unit_of_work for this timeperiod  
This happens if for given timeperiod there are no associated unit_of_work or they are in STATE_IN_PROGRESS, STATE_PROCESSED, STATE_CANCELED.
* Updates existing unit_of_work, if its state is STATE_REQUESTED or STATE_INVALID and publishes its ObjectId only to MQ  
* No new unit_of_work are published. This happens if there are no unresolved dependencies and its latest unit_of_work is resolved. Timeperiod is mared as either STATE_PROCESSED or STATE_SKIPPED.  

Special case is when worker/aggregator is busy with processing previous unit_of_work and Scheduler sends in new one. In this case aggregator/worker will:

* Keep processing its current unit_of_work  
* All units of work that were issued by Synergy Scheduler in the meanwhile - are subjects to GarbageCollector life-support time window  
I.e. they can be canceled by Scheduler if they are not processed in 48 hours - thus taking our excessive computational overhead in case of improper Scheduler configuration or underestimated hardware provisioning.
* Under normal circumstances Synergy Scheduler will issue one new unit_of_work, and will keep updating it until either GarbageCollector marks it as STATE_SKIPPED or worker/aggregator finally process it.  
