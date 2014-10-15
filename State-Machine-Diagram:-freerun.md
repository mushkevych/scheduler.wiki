Flow diagram presenting how the Freerun State Machine (aka pipeline) works. Its main duty is to make sure that worker is not bombarded with the new requests even it has finished existing ones. 
This is archived by associating with Freerun trigger a unit_of_work. State Machine checks it before assigning/creating a new one. 

Freerun state machine diagram:
![Freerun state machine flow diagram](https://github.com/mushkevych/wiki_media/raw/master/sm_freerun_flow.png)
