# Lab - Running Simple Container

* In this lab we will understand how to run the following using Amazon ECS

`docker run -p 4000:80 amodkadamcm/get-started:part2`

* If you stop the docker container ECS service will ensure that another docker container is started by Service.
* If you stop the 'ec2 instance' the ec2 instance is 'terminated' and  ECS service will ensure that another EC2 instance is launched and 'new docker container' is launched on this new ec2 instance.


