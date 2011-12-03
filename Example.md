Let's review example, that comes with Scheduler.
We will use next components:

* Supervisor: daemon that starts and monitors system processes; kills/restarts them if needed
* Event Generator: publishes to RabbitMQ messages simulating user clicks on the web-site
* Single Session Worker: listens to RabbitMQ and forms Session object out of separated messages
* Site Hourly Aggregator: parses session objects for a particular hourly timeperiod and aggregates them into <site hourly> statistics 
* GarbageCollector: reviews if any of the units_of_work have failed and needs to be re-triggered 
* Scheduler: responsible for triggering data processing and updating time-period

