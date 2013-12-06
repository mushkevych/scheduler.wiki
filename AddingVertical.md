New vertical can be added to the Scheduler in next steps:

1. Declare new vertical as the descendant from AbstractTree (scheduler/tree.py). 
For illustration purposes, let's reuse TwoLevelTree.

1. Describe the processes fuelling the vertical at system/process_context.py
Let it be PROCESS_NEW_VERTICAL

        PROCESS_NEW_VERTICAL: _create_context_entry(
            process_name=PROCESS_NEW_VERTICAL,
            classname='your_module_name.your_class_name.starter_method_name',
            token='new_vertical',
            time_qualifier=QUALIFIER_REAL_TIME,
            queue=QUEUE_RAW_DATA,
            routing=ROUTING_IRRELEVANT,
            exchange=EXCHANGE_RAW_DATA),

1. Add declaration of the PROCESS_NEW_VERTICAL instance in TimeTable (scheduler/time_table.py) class:

        def __init__(self, logger):
                ...
                # declaring the vertical
                self.new_vertical = TwoLevelTree(process_context.PROCESS_NEW_VERTICAL, # process name
                'new_vertical',  # string name used at MX Web page for this process
                MX_PAGE_TRAFFIC) # name of the MX Web page itself

                # enlisting the vertical into the list of trees 
                self.trees.append(self.new_vertical)

1. In case new vertical have any dependencies on other verticals, register it in 
`TimeTable._register_dependents` method

1. Edit db/mongodb_box_configuration.js to include PROCESS_NEW_VERTICAL in list of processes controlled by Scheduler:

        db.box_configuration.insert({'box_id': 'DEV',
                'process_list' : {
                ...
                'ProcessNewVertical' : {'state' : 'state_on', 'pid' : null},

1. Edit db/mongodb_scheduler_configuration.js to specify triggering frequency for PROCESS_NEW_VERTICAL:

        db.scheduler_configuration.insert({'process_name': 'ProcessNewVertical', 'state' : 'state_on', 'interval_seconds': 1800});

1. Update mongodb configuration:
        `sh setup.sh`

1. Start the Scheduler, as advices in 
[Go to](wiki/Installation)