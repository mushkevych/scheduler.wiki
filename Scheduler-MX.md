Scheduler MX is management extension mocked from JMX.
There are 3 main views of the MX: 

* Scheduler state snapshot, presenting running threads and next activation time for them
* Business logic views (for example: page consolidating traffic timeperiods or financial timeperiods)
* Filter to view all timeperiods for given time stamp

Additional features:

* Ability to change triggering interval 
* View log (32 last messages of the log are persistent)
* View related unit_of_work
* Request timeperiod to be skipped
* Request timeperiod to be reprocessed 
