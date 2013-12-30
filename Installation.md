Scheduler is written in Python and uses virtual environment for deploying its environment.

To install Scheduler:

1. Install MongoDB, where Scheduler holds of the system-level information
Refer to [this page](http://docs.mongodb.org/manual/administration/install-on-linux/)

1. Install RabbitMQ that is used by Scheduler as communication bus between its components. 
Refer to [this page](http://www.rabbitmq.com/download.html)

1. Checkout project from git to <directory>

1. Go to <directory> and invoke installation:
`python launch.py -i`

1. Verify installation, by running:
`python launch.py -t`

1. Setup MongoDB schema and initial system properties:

>     cd db
>     sh setup.sh
>     cd ..

1. Create log folder:

>     sudo mkdir /var/log/synergy-data
>     sudo chmod 777 /var/log/synergy-data

1. Start the whole system:
`python launch.py -r`

1. Monitor the logs in /var/log/synergy-data for errors and navigate to: localhost:5000 for Scheduler MX page

1. You can kill all of the spawn processes by:
`ps aux | grep Synergy | grep -v grep | awk '{print$2}' | xargs kill`
