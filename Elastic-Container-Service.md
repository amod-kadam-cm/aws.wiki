# Lab - Running Simple Container

* In this lab we will understand how to run the following using Amazon ECS

`docker run -p 4000:80 amodkadamcm/get-started:part2`

* If you stop the docker container ECS service will ensure that another docker container is started by Service.
* If you stop the 'ec2 instance' the ec2 instance is 'terminated' and  ECS service will ensure that another EC2 instance is launched and 'new docker container' is launched on this new ec2 instance.

Now if you want to SCALE ECS cluster one scale it by using Scale ECS Instance dialog box - Change the value to 2.

This should launch one more ec2 instance and should be reflected in the cluster.

![https://github.com/amod-kadam-cm/aws/blob/master/images/ecs-new-instance-added.png](https://github.com/amod-kadam-cm/aws/blob/master/images/ecs-new-instance-added.png)

However note that this does not have any TASK running on it. So if you want to scale the TASKS from 1 to 2 you should scale tasks and this run the new container as a 'task' on 2nd node.

Now Run the new task using **docker-get-started** task definition. You will see that new task is created on 2nd node.

![https://github.com/amod-kadam-cm/aws/blob/master/images/ecs-new-instance-added-with-new-task.png](https://github.com/amod-kadam-cm/aws/blob/master/images/ecs-new-instance-added-with-new-task.png)

Thus we have seen - how to scale ECS instances, how to run new tasks, how to stop the tasks, 


