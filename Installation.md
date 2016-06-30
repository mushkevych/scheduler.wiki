Synergy Scheduler is written in Python and uses virtual environment for managing its interpreter and dependencies.

OS-level dependencies:
>     sudo apt-get install python-setuptools python-dev build-essential checkinstall

Synergy Scheduler level dependencies:

1. Install and start MongoDB, where Scheduler holds of the system-level information  
>     sudo apt-get install mongodb
>     mongod

1. Install and start RabbitMQ used by Scheduler as a communication bus between its components  
>     sudo apt-get install rabbitmq-server
>     # rabbitmq should be started automatically by the package 
>     # validate the status by:
>     sudo rabbitmqctl status
>     # enable rabbit mq web console
>     sudo rabbitmq-plugins enable rabbitmq_management


1. Checkout project from git to **directory**

1. Go to **directory** and invoke installation:
`python launch.py install`

1. Create log folder:
>     sudo mkdir -p /mnt/logs/synergy-scheduler  
>     sudo chmod 777 /mnt/logs/synergy-scheduler  

1. Verify installation, by running:
`python launch.py test`

1. Initialize Scheduler DB:
`python launch.py db --reset`

1. Mark current machine with BOX_ID (here as **dev**):  
`sudo python launch.py super --boxid dev`

1. Initialize Supervisor DB:
`python launch.py super --reset`

1. Start the whole system:
`python launch.py start Supervisor`

1. Check number of started processes:
`ps aux | grep Synergy` 

1. Monitor the logs in /mnt/logs/synergy-scheduler for errors and navigate to: [localhost:5000](http://localhost:5000) for Scheduler MX page.

1. You can kill all of the spawn processes by:  
`ps aux | grep Synergy | grep -v grep | awk '{print$2}' | xargs kill`  
or by executing shell script:  
`sh scripts/kill_all.sh` 
