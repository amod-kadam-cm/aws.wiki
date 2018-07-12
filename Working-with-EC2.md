
## Setup Tomcat9

`wget http://www-eu.apache.org/dist/tomcat/tomcat-9/v9.0.10/bin/apache-tom cat-9.0.10.tar.gz`

`tar -xvf apache-tomcat-9.0.10.tar.gz`

## Setup JAVA 

`sudo yum install java-1.8.0-openjdk-devel`

# Download the WAR file from s3 bucket

https://s3.amazonaws.com/cloudmanthan.info/sysops/com.cloudmanthan.jersey.auth.war

http://<34.200.230.154>:8080/com.cloudmanthan.jersey.auth/loginjsp.html

## Setup MySQL

`wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm`

`sudo rpm -ivh mysql-community-release-el7-5.noarch.rpm`

`yum update`

However there is an issue that your DB server is not running in PUBLIC subnet and cannot route traffic to Internet. For this we need to add NAT gateway.

sudo yum install mysql-server
sudo systemctl start mysqld

Start mysql server : sudo service mysqld start

Connect to mysql : mysql -u root 
(no pass for first connect)

Create database 
CREATE database cmtraining

Switch to created database

USE cmtraining

Create Table

`CREATE TABLE employee (`
	`username VARCHAR(20),`
	`password VARCHAR(20),`
	`firstname VARCHAR(20),`
	`lastname VARCHAR(20),`
	`leaves VARCHAR(20)`
`) ENGINE=InnoDB;`

#describe table 
desc employee

Insert record into table

INSERT INTO employee VALUES ('amod.kadam','password','amod','kadam','10');

INSERT INTO employee VALUES ('priyanka.chopra','password','priyanka','chopra','20');


Create one more table for storing ‘training’ related data.
--<ScriptOptions statementTerminator=";"/>


`use cmtraining`

`CREATE TABLE training (`
	`id INT NOT NULL AUTO_INCREMENT,`
	`topic VARCHAR(100) NOT NULL,`
	`email VARCHAR(100) NOT NULL,`
	`duration VARCHAR(100) NOT NULL,`
	`client VARCHAR(100) NOT NULL,`
	`PRIMARY KEY (id)`
`) ENGINE=InnoDB;`

Create new user in mysql

`CREATE USER 'amodkadam'@'localhost' IDENTIFIED BY 'some_pass';`
`GRANT ALL PRIVILEGES ON *.* TO 'amodkadam'@'localhost'`
`WITH GRANT OPTION;`

`CREATE USER 'amodkadam'@'%' IDENTIFIED BY 'some_pass';`
`GRANT ALL PRIVILEGES ON *.* TO 'amodkadam'@'%'`
  `WITH GRANT OPTION;`


We have changed the password for the provided user and will be using this username/password.

`SET PASSWORD FOR  'amodkadam'@'localhost' = PASSWORD('cloudmanthan');`


` SET PASSWORD FOR  'amodkadam'@'%' = PASSWORD('cloudmanthan');`

Set the Environment variables on Web Server

Now we need to go to our web server and set appropriate environment variables for making database connection.

Add following to .bash_profile
And open another session so as that these environment variables are set.

#for mysqldb
DB_HOST=172.30.35.149
DB_PORT=3306
DB_NAME=cmtraining
DB_USER=amodkadam
DB_PASSWORD=cloudmanthan

export DB_HOST DB_PORT DB_NAME DB_USER DB_PASSWORD


The AMI already have the above environment variables so we need to set the appropriate value for DB_HOST.

export DB_HOST=10.0.19.190

Now Restart your tomcat server.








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


