### Scheduler wiki!

1. About
1. Use-cases

### About
Scheduler is production-grade Job Scheduling System. 
In fact its a state-machine, that allow each job to be in one of STATE_SKIPPED, STATE_PROCESSED, STATE_FINAL_RUN, STATE_IN_PROGRESS and STATE_EMBRYO states. Each job can issue multiple units_of_work, that can be in on of STATE_PROCESSED, STATE_IN_PROGRESS, STATE_REQUESTED, STATE_CANCELED, STATE_INVALID states. 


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
[Go to](wiki/Scheduler MX)
1. Process Supervisor
[Go to](wiki/Supervisor)