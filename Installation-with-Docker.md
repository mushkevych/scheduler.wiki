Synergy Scheduler supports Docker deployments.

OS-level dependencies:
>     sudo apt install docker

Synergy Scheduler level dependencies:

1. Pull and start RabbitMQ Container for communication between Scheduler and its components  
(more details at [docker.com](https://hub.docker.com/_/rabbitmq/))  
>     docker pull rabbitmq
>     docker run -d --hostname syn-rabbit --name syn-rabbit -p 5672:5672 rabbitmq:3
>     docker run -d --hostname syn-rabbit --name syn-rabbit-mgr -p 15672:15672 rabbitmq:3-management

1. Pull and start MongoDB Container for Scheduler persistence  
`/data/db/` on the host environment is used by the MongoDB to store data  
(more details at [docker.com](https://hub.docker.com/_/mongo/))  
>     docker pull mongo
>     sudo mkdir --mode=755 -p /data/db/
>     docker run -d --name syn-mongo -v /data/db/:/data/db -p 27017:27017 mongo --storageEngine wiredTiger

1. Pull and start Synergy Scheduler  
>     docker pull mushkevych/synergy-scheduler
>     docker run -d --name syn-scheduler -p 5000:5000 synergy-scheduler
