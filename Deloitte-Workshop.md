# Setup Docker

Update the installed packages and package cache on your instance.

`sudo yum update -y`

Install the most recent Docker Community Edition package.

`sudo yum install -y docker`

Start the Docker service.

`sudo service docker start`

Add the ec2-user to the docker group so you can execute Docker commands without using sudo.

`sudo usermod -a -G docker ec2-user`

Log out and log back in again to pick up the new docker group permissions. 


Verify that the ec2-user can run Docker commands without sudo.

`docker info`


# Run the registration application
## Setup environment variables

Create regappenv.list with following values which will be passed to Docker run command.

We are using IP address of the host i.e. 192.168.0.2 as a DB_HOSt value.

DB_HOST=192.168.0.2 

DB_PORT=3306

DB_NAME=k8sworkshop

DB_USER=root

DB_PASSWORD=password


This will enable web application to make appropriate connection to DB server.

**Run Docker container**

`docker run --restart unless-stopped -itd  --env-file ./regappenv.list -p 8080:8080 --name regapp amodkadamcm/k8swebapp`


The application should be accessible on  `http://<public-ip>:8080/workshop/register.html`


So we have 2 services running on single node as httpd is on 80 and tomcat on port 8080


