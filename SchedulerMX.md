Scheduler MX is a management Web UI extension for Synergy Scheduler.
There are 5 **types** of tabs in the MX: 

* **scheduler managed entries** tab representing registered managed processes details of their setup
* **scheduler freerun entries** tab representing freerun processes details of their setup
* **processing statements** tab allows to filter out/slice all jobs for particular timeperiod
* **timetable details** tab represents timetable trees known to the system and dependencies between them
* Business logic views (for example: page consolidating traffic timeperiods or financial timeperiods)

Additional features:

* Switch On/Off timer for particular process
* Change time interval between calls for particular process
* View log (32 last messages of the log are persistent)
* View related unit_of_work
* Request timeperiod to be skipped
* Request timeperiod to be reprocessed. All dependant timeperiods in this and other dependent trees will be marked for re-processing.  

Screenshots:
Scheduler state snapshot
![Scheduler state snapshot](https://github.com/mushkevych/wiki_media/raw/master/scheduler-1.png)

Business view: traffic timeperiods
![Business view: traffic timeperiods](https://github.com/mushkevych/wiki_media/raw/master/scheduler-2.png)

Business view: financial timeperiods
![Business view: financial timeperiods](https://github.com/mushkevych/wiki_media/raw/master/scheduler-3.png)

Log Viewer
![Log Viewer](https://github.com/mushkevych/wiki_media/raw/master/scheduler-4.png)

Unit Of Work Viewer
![Unit Of Work Viewer](https://github.com/mushkevych/wiki_media/raw/master/scheduler-5.png)

Timeperiods filter
![Timeperiods filter](https://github.com/mushkevych/wiki_media/raw/master/scheduler-6.png)
