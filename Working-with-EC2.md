
## Setup Tomcat9

`wget http://www-eu.apache.org/dist/tomcat/tomcat-9/v9.0.10/bin/apache-tom cat-9.0.10.tar.gz`

`tar -xvf apache-tomcat-9.0.10.tar.gz`

## Setup JAVA 

`sudo yum install java-1.8.0-openjdk-devel`

## Setup MySQL





# FAQ

### What are Dedicated Instances and the use case for the same ?
* Dedicated instances ensure your instances are running on hardware dedicated to you. i.e. NO OTHER CUSTOMER WILL BE ABLE TO SHARE THE UNDERLYING HARDWARE

* Dedicated Host also run it on dedicated hardware however you have visibility of underlying Socket/Core which is beneficial for porting existing licences from on-premise world to cloud

[https://aws.amazon.com/blogs/aws/amazon-ec2-dedicated-instances/](https://aws.amazon.com/blogs/aws/amazon-ec2-dedicated-instances/)

### What are placement groups?

* Determines how instances are placed on physical location
* Single AZ (Cluster Strategy)
* Multi AZ ( spread )

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html)


