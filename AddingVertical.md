New vertical can be added to the Scheduler in next steps:

1. Declare new vertical as the descendant from AbstractTree (scheduler/tree.py). 
Let it be "NewVertical".

1. Describe the processes fuelling the vertical at system/process_context.py
Let it be PROCESS_NEW_VERTICAL

1. Add declaration of the NewVertical instance in TimeTable (scheduler/time_table.py) class:

>     def __init__(self, logger):
>         ...
>         # declaring the vertical
>         self.new_vertical = NewVertical(process_context.PROCESS_NEW_VERTICAL)
>         # enlisting the vertical into the list of trees 
>         self.trees.append(self.new_vertical)

1. In case new vertical have any dependencies on other verticals, register it in 
`TimeTable._register_dependents` method

1. Edit db/mongodb_box_configuration.js to include PROCESS_NEW_VERTICAL in list of processes controlled by Scheduler:

>     db.box_configuration_collection.insert({'box_id': 'DEV',
>         'process_list' : {
>             ...
>             'ProcessNewVertical' : {'state' : 'state_on', 'pid' : null},

1. Edit db/mongodb_scheduler_configuration.js to specify triggering frequency for PROCESS_NEW_VERTICAL:

>     db.scheduler_configuration_collection.insert({'entry_name': 'new_vertical', 'interval_seconds': 1800, 'type': 'type_vertical_aggregator', 'process_name': 'ProcessNewVertical'});

1. Update mongodb configuration:
`sh setup.sh`

1. Start the Scheduler, as advices in 
[Go to](wiki/Installation)