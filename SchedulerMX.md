Scheduler MX is a management Web UI extension for Synergy Scheduler.
There are 5 **types** of tabs in the MX: 

* **job dashboard** allows to get summary for all jobs for a today/this week/last 30 days
* **freerun dashboard** allows to get summary for all freerun tasks triggered today/this week/last 30 days
* **scheduler managed entries** tab representing registered managed processes and details of their setup
* **scheduler freerun entries** tab representing freerun triggers and details of their setup
* **business logic views** - tab allows to browse timetable tree for process or set of processes (for instance: traffic or financial timeperiods)

Additional features:

* Activate/Deactivate a Trigger for a particular process
* Change Trigger Interval for a particular process
* View Timeline - last 128 Job events are persisted and available via UI
* View related unit_of_work - allows to peek behind the scenes and check system-level information
* View unit_of_work Log - if activated, allow to access the UOW output via UI
* Request job for a particular timeperiod to be Skipped
* Request job for a particular timeperiod to be Reprocessed. All dependant jobs/timeperiods in this and other trees will be marked for re-processing  

Screenshots:
Job Dashboard  
![Job Dashboard screenshot](https://github.com/mushkevych/wiki_media/raw/master/ss_dashboard_jobs.png)

Scheduler Managed Entries tab  
![Scheduler Managed Entries screenshot](https://github.com/mushkevych/wiki_media/raw/master/ss_managed_entries.png)

Scheduler Freerun Entries tab  
![Scheduler Freerun Entries screenshot](https://github.com/mushkevych/wiki_media/raw/master/ss_freerun_entries.png)

Business view: linear tree    
![Business view: linear tree](https://github.com/mushkevych/wiki_media/raw/master/ss_two_level_tree.png)

Business view: multi-level tree  
![Business view: multi-level tree](https://github.com/mushkevych/wiki_media/raw/master/ss_three_level_tree.png)

Business view: multi-level tree  
![Business view: multi-level tree](https://github.com/mushkevych/wiki_media/raw/master/ss_four_level_tree.png)

Event Log Viewer: timeline of event for given job  
![Event Log Viewer](https://github.com/mushkevych/wiki_media/raw/master/ss_event_log_viewer.png)  

Unit Of Work Viewer  
![Unit Of Work Viewer](https://github.com/mushkevych/wiki_media/raw/master/ss_uow_viewer.png)

UOW Log Viewer: actual worker output  
![UOW Log Viewer](https://github.com/mushkevych/wiki_media/raw/master/ss_uow_log_viewer.png)
