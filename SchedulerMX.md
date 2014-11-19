Scheduler MX is a management Web UI extension for Synergy Scheduler.
There are 5 **types** of tabs in the MX: 

* **scheduler managed entries** tab representing registered managed processes and details of their setup
* **scheduler freerun entries** tab representing freerun triggers and details of their setup
* business logic views - tab allows to browse timetable tree for process or set of processes (for instance: traffic or financial timeperiods)
* **processing statements** tab allows to get slice of all jobs for a given timeperiod or wild-card
* **timetable details** tab represents timetable trees known to the system and dependencies between them

Additional features:

* Activate/Deactivate a Trigger for a particular process
* Change Trigger Interval for a particular process
* View Log - last 32 Synergy Scheduler log entries per process are persistent and available via UI
* View related unit_of_work - allows to peek behind the scenes and check system-level information
* Request job for a particular timeperiod to be Skipped
* Request job for a particular timeperiod to be Reprocessed. All dependant jobs/timeperiods in this and other trees will be marked for re-processing  

Screenshots:
Scheduler Managed Entries tab  
![Scheduler Managed Entries screenshot](https://github.com/mushkevych/wiki_media/raw/master/scheduler-1.png)

Scheduler Freerun Entries tab  
![Scheduler Freerun Entries screenshot](https://github.com/mushkevych/wiki_media/raw/master/scheduler-2.png)

Business view: linear tree (filtering demonstrated)  
![Business view: linear tree](https://github.com/mushkevych/wiki_media/raw/master/scheduler-3l.png)

Business view: multi-level tree  
![Business view: multi-level tree](https://github.com/mushkevych/wiki_media/raw/master/scheduler-3m.png)

Log Viewer  
![Log Viewer](https://github.com/mushkevych/wiki_media/raw/master/scheduler-4a.png)  
![Log Viewer](https://github.com/mushkevych/wiki_media/raw/master/scheduler-4b.png)  

Unit Of Work Viewer  
![Unit Of Work Viewer](https://github.com/mushkevych/wiki_media/raw/master/scheduler-5.png)

Processing Statements  
![Processing Statements](https://github.com/mushkevych/wiki_media/raw/master/scheduler-6.png)

Timetable Details  
![Timetable Details](https://github.com/mushkevych/wiki_media/raw/master/scheduler-7.png)
