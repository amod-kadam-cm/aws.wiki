
Execute the following on local machine 

-------- with earlier version of MySQL 5.6

`docker run -p3306:3306 --env  MYSQL_ROOT_HOST=% --name=mysql1 -d mysql/mysql-server:5.6`

--get the password generated

`docker logs mysql1 2>&1 | grep GENERATED`

E.g. password looks like -- pySqyHePomafW@kEw(UjiGBOg9Y
       Or Ad9iGESaN@n4xHoMElunukniDynO

Connect to mysql on local machine by executing following command

`docker exec -it <containerid> bash`



Connect to mysql by executing following command.

`mysql -uroot -p<generatedpassword>`

Execute following command to reset the password 
 

`SET PASSWORD FOR 'root'@'localhost' = PASSWORD('password');`



Also to allow  remote connections execute following

`SET PASSWORD FOR 'root'@'%' = PASSWORD('password');`

Now one should be able to connect to MySQL container using any third party tool.

We will create the database in mysql. 

`mysql> CREATE DATABASE k8sworkshop;`

After creating the database ensure that you are working in the newly created  database. One can switch to the database by executing following command. 

`USE k8sworkshop`

Create registration table by executing following command

`CREATE TABLE registration (firstname varchar(50) NOT NULL, lastname varchar(50) NOT NULL)`


