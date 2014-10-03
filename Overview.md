Scheduler is production-grade Job Scheduling System. Here, "job" term corresponds to an execution of any system process (for example: Python process, Hadoop map-reduce job, etc) with a set of particular arguments, started and monitored by the Scheduler means.

There are two types of processes:

* cron-like jobs govern by timer. They are known to the system as **free-run**  
* **managed** jobs that are govern by state machine. Such jobs could have multiple dependencies on other jobs  

Free-run process have following features:
* No dependencies on other processes, and could not serve as a dependency themselves
i.e. you can't tell Scheduler: `wait for Process A to succeed on timeperiod T before running Process B on T`, should either of two be a free-run process
* No re-triggering of invalid/abandoned unit_of_work
i.e. GarbageCollector will not skip all unit_of_work that belongs to free-run process

Managed processes have following features:
* They chose state machine to govern their execution
* They could have dependencies or serve as a dependency-provider for other processes
* Garbage Collector provides fail-over mechanism for failed and abandoned unit_of_work
* Each process has a comprehensive history of its runs and state transfers
