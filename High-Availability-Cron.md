## About

In a high availability cluster, we may have a use case to run crons on a "master", i.e., only once for the whole cluster.

Some approaches are:
* designate one of the nodes as "master", e.g., ansible pushes our cron playbook only to this node;
  the downside of this approach is that if the "master" node goes down, we may need to re-push to a new "master"
* set-up a distributed cron


We could:
* deploy using 
References:
* RabbitMQ [Single Active Consumer](https://www.rabbitmq.com/consumers.html#single-active-consumer)