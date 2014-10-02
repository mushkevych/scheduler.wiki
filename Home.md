### Scheduler wiki!

1. About
1. Use-cases

### About
Scheduler is production-grade Job Scheduling System. Here, "job" term corresponds to any system process (for example: Python process, Hadoop map-reduce job, etc) that is started and monitored by Scheduler means.

There are two types of processes:  
- cron-like jobs govern by timer. They are known to the system as *free-run*
- *managed* jobs that are govern by state machine. Such jobs could have multiple dependencies on other jobs

Synergy Scheduler hosts multiple **state-machines**. Each process is allowed to chose its governing state machine, that supervises job's life-cycle: from *STATE_EMBRYO* thru *STATE_IN_PROGRESS* and *STATE_FINAL_RUN* to *STATE_PROCESSED* (or *STATE_SKIPPED* in case of a failure). Most likely that multiple **tasks** (or unit_of_work) will be issued during job's life-span. They also have multiple states and cover task life-cycle: from state *STATE_REQUESTED* thru *STATE_IN_PROGRESS* to either *STATE_PROCESSED* or *STATE_CANCELED* or *STATE_INVALID*.


### Use-cases
1. Installation
[Go to](wiki/Installation)
1. General principles of work 
[Go to](wiki/Concept)
1. State Machine Diagram: continuous
[Go to](wiki/State-Machine-Diagram:-continuous)
1. State Machine Diagram: discrete
[Go to](wiki/State-Machine-Diagram:-discrete)
1. State Machine Diagram: simplified discrete
[Go to](wiki/State-Machine-Diagram:-simplified-discrete)
1. Lifecycle for unit_of_work
[Go to](wiki/Lifecycle:-unit_of_work)
1. Scheduler MX
[Go to](wiki/SchedulerMX)
1. Process Supervisor
[Go to](wiki/Supervisor)
1. Know-how: site_hourly_aggregator is configured and works
[Go to](wiki/Know-how:-site_hourly_aggregator-is-configured-and-works)
1. Know-how: add a new tree/process
[Go to](wiki/Know-how:-add-a-new-tree-and-process-to-the-Timetable)