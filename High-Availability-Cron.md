## About

In a high availability cluster, we may have a use case to run crons on a "master", i.e., only once for the whole cluster.

Some approaches are:
* designate one of the nodes as "master", e.g., ansible pushes our cron playbook only to this node;
  the downside of this approach is that if the "master" node goes down, we may need to manually re-push to a new "master"
* set-up a distributed cron; there are a variety of solutions, each of which requires analysis

In this example, we propose leveraging existing infrastructure (RabbitMQ). We will push the cron playbook to all nodes in the cluster. A process (e.g., daemon, supervisor worker, etc) on each node connects to a queue configured for single access consumer. As a result, only one consumer will be active. Cron jobs will be prefixed to check if the active consumer if running on the same node. If so, the cron job continues; otherwise the cron job terminates.

In this way, no node is explicitly designated as the master. If thr active consumer terminates, RabbitMQ automatically round-robins to another consumer.

References:
* RabbitMQ [Single Active Consumer](https://www.rabbitmq.com/consumers.html#single-active-consumer)

## Show Me the Code

