Synergy Supervisor is a Python daemon that starts, monitors, restarts and if necessary kills other Python processes.

Supervisor is started from launch.py script by:
`python launch.py -r --app Supervisor`

At this point, newly created Supervisor daemon performs two actions:

* Navigates to **/etc/synergy.conf** (property defines by **config_file** setting) and reads **box_id** from there  
* Communicates with MongoDB and reads entry for box_id from **box_configuration**

It can be in form of:

    {'box_id': 'DEV',
    'process_list' : {
        'SiteHourlyAggregator' : {'state' : 'state_on', 'pid' : null},
        'SiteDailyAggregator' : {'state' : 'state_on', 'pid' : null},
        'SingleSessionWorker_00' : {'state' : 'state_on', 'pid' : null},
        'EventStreamGenerator' : {'state' : 'state_on', 'pid' : null},
        'GarbageCollectorWorker' : {'state' : 'state_on', 'pid' : null},
        'Scheduler' : {'state' : 'state_on', 'pid' : null}
    }}

After initialization, Supervisor starts all relevant Python processes. For this, it reads process name and retrieves (for example **SiteDailyAggregator**) its fully qualified classname starter from **context.py**.
In our example it is: 'workers.site_daily_aggregator.SiteDailyAggregator.start'.

As soon as the process is started, Supervisor updates MongoDB entry with Process ID (pid). By doing so Supervisor could itself be restarted multiple times without interrupting work of the existing synergy processes or spawning another copy of such processes, and to relay and continue work of its predecessor. 

Every 5 seconds Supervisor checks processes by their pid, and performs one of:

* Do nothing, if process is alive and healthy 
* Kill, if user has changed process state in MongoDB entry to **state_off**
* Start process, if user has changed process state in MongoDB entry from **state_off** to **state_on**
* Clean (purge IO) and restart if process state in MongoDB is **state_on** and current process has terminated

Since Supervisor is a daemon, there is no way to perform direct interaction with it: stdio, stderr and stdout are muted. However Synergy Supervisor has build in functionality to change process' state in corresponding MongoDB entry:

* `python launch.py -r --app Supervisor` starts Supervisor. All processes started by its predecessors and still healthy and running will be kept alive. All processes marked as **state_on** and not running - will be started; all processes currently running, but marked as **state_off** will be killed and cleaned.
* `python launch.py -k --app Supervisor` stops/kills Supervisor. No processes started by Supervisor will be effected - they will continue to operate unsupervised.
* `python launch.py -k --supervisor --app SiteDailyAggregator` marks SiteDailyAggregator to be killed and never started again.
Note: works only if Supervisor daemon is running.
* `python launch.py -r --supervisor --app SiteDailyAggregator` marks SiteDailyAggregator to be started (if not running already). 
Note: works only if Supervisor daemon is running.
