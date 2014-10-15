Flow diagram presenting how the Freerun State Machine works. Its main duty is to make sure that worker is not bombarded with new requests before it has finished existing ones. 
This is archived by associating a unit_of_work with the Freerun trigger representing a process. State Machine checks the unit_of_work before assigning/creating a new one request for/to the worker. Should the worker be still busy with the existing one - Synergy Scheduler will send the worker a reminder, rather than issuing a brand new work order.

Freerun state machine diagram:
![Freerun state machine flow diagram](https://github.com/mushkevych/wiki_media/raw/master/sm_freerun_flow.png)
