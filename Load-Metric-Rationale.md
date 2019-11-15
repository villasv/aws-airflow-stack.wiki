# The Problem

We define the load of the Airflow workers cluster in terms of messages queued for execution, **not observing the machine resource usages inside each worker**. We say the cluster is overloaded if there are no idle workers (but there are still messages waiting for execution), or it is underloaded if there are many idle workers.

# Previous Attempts

Initially we used the queue length - in AWS terms, the _Approximate Number of Messages Visible_ metric, or ANOMV for short - as a proxy for cluster load. This [didn't work well](https://github.com/villasv/aws-airflow-stack/issues/36) because there's really no way to tell when a task has finished execution just from that metric. When the ANOMV goes to zero it means that the last tasks are getting executed, but if they take too long the workers are going to get killed in the middle of the task because the queue stayed empty for a while. This only works if the AutoScaling Group cooldown is greater than the time the slowest task takes.



# Worker Survival and Graceful Shutdown

There's no way to control which instance in an ASG is chosen to die. If we have 10 idle workers and a very busy one, and we ask the cluster to scale down 1 instance, there's a chance that the instance getting murdered is the only one that should not. So in the end we had to be [prepared](https://github.com/villasv/aws-airflow-stack/issues/65) for tasks getting interrupted because their worker was killed unjustly.

Later on we were able to mitigate this issue by giving workers a little bit of extra time to finish their business, [thanks to Life-Cycle Hooks](https://github.com/villasv/aws-airflow-stack/pull/84).