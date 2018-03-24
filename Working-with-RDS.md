# Lab - Create Aurora Cluster

Based on  [https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Aurora.CreateInstance.html#Aurora.CreateInstance.Console](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Aurora.CreateInstance.html#Aurora.CreateInstance.Console)

## Pre-requisites
* VPC must be created with at least 1 subnet each  in at least two AZs
* DB Subnet group also must be created

Specify the values 
instance :cminstance
cluster:cmcluster
databasename :cmdb
database port : 3306


# FAQ
What is an example of options group ?

Memcached plugin wih MySQL is an example where one can use Options Group.

The InnoDB memcached plugin (daemon_memcached) provides an integrated memcached daemon that automatically stores and retrieves data from InnoDB tables, turning the MySQL server into a fast “key-value store”. Instead of formulating queries in SQL, you can use simple get, set, and incr operations that avoid the performance overhead associated with SQL parsing and constructing a query optimization plan. You can also access the same InnoDB tables through SQL for convenience, complex queries, bulk operations, and other strengths of traditional database software.

This “NoSQL-style” interface uses the memcached API to speed up database operations, letting InnoDB handle memory caching using its buffer pool mechanism. Data modified through memcached operations such as add, set, and incr are stored to disk, in InnoDB tables