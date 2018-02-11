Synergy Scheduler supports Docker deployments.

OS-level dependencies:
>     sudo apt install docker  

Synergy Scheduler level dependencies:

1. Create docker network
>    docker network create syn-network

1. Pull and start RabbitMQ Container for communication between Scheduler and its components  
(more details at [docker.com](https://hub.docker.com/_/rabbitmq/))  
>     docker pull rabbitmq:3
>     docker run -d --hostname syn-rabbit --name syn-rabbit --net syn-network -p 5672:5672 rabbitmq:3
>     docker run -d --hostname syn-rabbit --name syn-rabbit-mgr --net syn-network -p 15672:15672 rabbitmq:3-management
>     wget http://127.0.0.1:15672/cli/rabbitmqadmin -O /tmp/rabbitmqadmin
>     python3 /tmp/rabbitmqadmin declare exchange name=ex_utils type=direct
>     python3 /tmp/rabbitmqadmin declare exchange name=ex_managed_worker type=direct
>     python3 /tmp/rabbitmqadmin declare exchange name=ex_freerun_worker type=direct
>     python3 /tmp/rabbitmqadmin declare vhost name=/unit_test
>     python3 /tmp/rabbitmqadmin declare exchange --vhost=/unit_test name=ex_utils type=direct
>     python3 /tmp/rabbitmqadmin declare exchange --vhost=/unit_test name=ex_managed_worker type=direct
>     python3 /tmp/rabbitmqadmin declare exchange --vhost=/unit_test name=ex_freerun_worker type=direct

1. Pull and start MongoDB Container for Scheduler persistence  
`/data/db/` on the host environment is used by the MongoDB to store data  
(more details at [docker.com](https://hub.docker.com/_/mongo/))  
>     docker pull mongo:3
>     sudo mkdir --mode=777 -p /data/db/
>     docker run -d --name syn-mongo --net syn-network -v /data/db/:/data/db -p 27017:27017 mongo:3 --storageEngine wiredTiger

1. Pull and start Synergy Scheduler  
>     docker pull mushkevych/scheduler
>     docker run -d --name syn-scheduler --net syn-network -p 5000:5000 mushkevych/synergy-scheduler

To run MongoDB shell:
>    docker run -it --link syn-mongo:mongo --rm mongo:3 sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT"'
