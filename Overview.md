Scheduler is production-grade Job Scheduling System. Here, "job" term corresponds to any system process (for example: Python process, Hadoop map-reduce job, etc) that is started and monitored by Scheduler means.

There are two types of processes:

- cron-like jobs govern by timer. They are known to the system as free-run  
- managed jobs that are govern by state machine. Such jobs could have multiple dependencies on other jobs  

Synergy Scheduler hosts multiple state-machines. Each process is allowed to chose its governing state machine, that supervises job's life-cycle: from STATE_EMBRYO thru STATE_IN_PROGRESS and STATE_FINAL_RUN to STATE_PROCESSED (or STATE_SKIPPED in case of a failure). Most likely that multiple tasks (or unit_of_work) will be issued during job's life-span. They also have multiple states and cover task life-cycle: from state STATE_REQUESTED thru STATE_IN_PROGRESS to either STATE_PROCESSED or STATE_CANCELED or STATE_INVALID.