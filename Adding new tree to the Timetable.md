New tree/set of processes can be added to the Synergy Scheduler in next steps:

1. Define a process that in the **context.py**. Let us call it **PROCESS_ALPHA**
```
process_context = {
    ...
    PROCESS_ALPHA: _process_context_entry(
        process_name=PROCESS_ALPHA,
        classname='workers.process_alpha_module.ProcessAlphaModule.start',
        token=TOKEN_ALPHA,
        time_qualifier=QUALIFIER_DAILY,
        exchange=EXCHANGE_MANAGED_WORKER,
        process_type=TYPE_MANAGED),
    ...
}
```

1. Define constants in **constants.py**:
```
PROCESS_ALPHA = 'ProcessAlpha'
TOKEN_ALPHA = 'alpha'
TREE_ALPHA = 'tree_alpha'
```

1. Declare new tree as the descendant from AbstractTree (synergy/scheduler/tree.py). 
For illustration purposes, let's reuse TwoLevelTree. Let us call the tree **TREE_ALPHA** and assume that it will enclose PROCESS_ALPHA.  
Should TREE_ALPHA has any dependencies on other trees, list them by tree name in **dependent_on** field:  
```
timetable_context = {
    ...
    TREE_ALPHA: _timetable_context_entry(
        tree_name=TREE_ALPHA,
        tree_classname='synergy.scheduler.tree.TwoLevelTree',
        enclosed_processes=[PROCESS_ALPHA],
        dependent_on=[],
        mx_name=TOKEN_APHA,
        mx_page=MX_PAGE_TRAFFIC)
    ...
}
```

1. Edit db/schema/mongodb_supervisor_schema.js to include PROCESS_ALPHA in list of processes managed by Synergy Supervisor:  
```
db.box_configuration.insert({'box_id': 'DEV', list' : {
         ...
         'ProcessAlpha' : {'state' : 'state_on', 'pid' : null},
         ...
}})
```

1. Edit db/schema/mongodb_workers_schema.js to specify triggering frequency and UI-relevant fields for the PROCESS_ALPHA:
```
db.scheduler_managed_entry.insert({'process_name': 'ProcessAlpha', 'state' : 'state_on', 'trigger_time': 'every 1200', 'pipeline_name': 'continuous', 'process_type': 'type_managed'});
```

1. Run `sh setup.sh` to update mongodb with latest schema changes:

1. Start the Scheduler, as advices in 
[Go to](wiki/Installation)
