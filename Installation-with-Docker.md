Synergy Scheduler supports Docker deployments.

OS-level dependencies:
>     sudo apt install docker

Synergy Scheduler level dependencies:

1. Install and start RabbitMQ used by Scheduler as a communication bus between its components  
(more details at [docker.com](https://hub.docker.com/_/rabbitmq/))  
>     docker run -d --hostname syn-rabbit --name syn-rabbit -p 5672:5672 rabbitmq:3
>     docker run -d --hostname syn-rabbit --name syn-rabbit-mgr -p 15672:15672 rabbitmq:3-management

1. Install and start MongoDB, where Scheduler stores its information  
(more details at [docker.com](https://hub.docker.com/_/mongo/))  
>     docker run --name syn-mongo -d mongo

1. Install and start Synergy Scheduler  
>     docker run --name syn-scheduler --link syn-mongo:mongo -d synergy-scheduler
