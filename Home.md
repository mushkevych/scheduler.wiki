### Scheduler wiki!

1. About
1. Use-cases

### About
Scheduler is production-grade Job Scheduling System. Here, "job" term can correspond to any system process (for example: Python process, Hadoop map-reduce job, etc) that is started and monitored by Scheduler means.

In fact its a state-machine, that allow each job to be in one of STATE_SKIPPED, STATE_PROCESSED, STATE_FINAL_RUN, STATE_IN_PROGRESS and STATE_EMBRYO states. Each job can issue multiple units_of_work, that can be in one of STATE_PROCESSED, STATE_IN_PROGRESS, STATE_REQUESTED, STATE_CANCELED, STATE_INVALID states. 


### Use-cases
1. Installation
[Go to](wiki/Installation)
1. General principles of work 
[Go to](wiki/Concept)
1. Examples: site hourly aggregator
[Go to](wiki/Example)
1. Lifecycle for timeperiods and unit_of_work
[Go to](wiki/Lifecycle)
1. Scheduler MX
[Go to](wiki/SchedulerMX)
1. Process Supervisor
[Go to](wiki/Supervisor)
1. Instruction: adding new vertical to the Scheduler
[Go to](wiki/AddingVertical)