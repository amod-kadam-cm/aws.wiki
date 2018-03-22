# Topics
* Developing Flexible NoSQL Solutions with Amazon DynamoDB
* Using DynamoDB locally
* Using DynamoDB from AWS
* Difference between using DynamoDB locally vs using directly in AWS
* Using DynamoDB with Command Line Interface
* Overview and Key Concepts
* Tables , Primary Key , Hash and Sort Keys , Items
* Performing CRUD operations
* Partitioning and Throughput
* Understanding RCU and WCU
* Indexing
* Global Secondary Index
* Local Secondary Index
* Best Practices
* Limits and Pricing

# Comparing RDBMS and NoSQL
[SQL or NoSQL ?](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SQLtoNoSQL.html)

# Lab - Setup DynamoDB locally

Setup dynamoDB locally using the instructions provided at 

[https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html)
And run following command 

`java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb`

To run on different port 

`java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb -port 9000`

Access the dynamodb shell as `http://localhost:8000/shell/`

Various options for dynamo db local is explained at the link provide at 
[https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html)

# Java - CRUD operations on movies 
## Using Document API
Our example is based on `[https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStarted.Java.html](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStarted.Java.html)`
1. Create table 'movies'
2. Load data from json files to 'movies'
3. Insert record in the movies with 'year=2011' and 'Don2' - Refer `MoviesItemOps01.java`
4. Read record from the movies Refer `MoviesItemOps02.java`
5. Update record - add `music_by` field with values as `Shankar-Ehsaan-Loy`
6. Query record 
7. Scan table 
8. Create GSI - Refer `MoviesCreateGSIIndex.java`. As soon as the index is created you will notice that `ItemCount=1`. This is because index is maintained automatically by DynamoDB in sync with underlying table.  This particular example also demonstrates 'sparse index' feature of DynamoDB. Though there are 4613 items in the table. GSI has only 1 itemcount as the index is only on the attribute 'language' which does not exist for 4612 records.
9. Query using GSI


# Lab - Create your first DynamoDB Table and Query it
* How to create table , Insert record, Query table, delete record 
[Getting Started Tutorial with DynamoDB](https://aws.amazon.com/getting-started/tutorials/create-nosql-table/)

**Partition Key**

* Used to spread data across partitions for scalability
* Choose an attribute with a **wide range of values** and that is likely to have evenly distributed access patterns

**Auto Scaling**
* Enable autoscaling. It will create a default role as AWSServiceRoleForApplicationAutoScaling_DynamoDBTable

# Lab - Using Node.js with DynamoDB
Based on 
[NodeJS and DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStarted.NodeJs.html)

* Create a table called Movies and load sample data in JSON format.

* Perform create, read, update, and delete operations on the table.

* Run simple queries
Download the sample movies database file from 

[Movies data](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/samples/moviedata.zip)
## Pre-reqisites

* Setup Access Keys and Secret keys
* Setup Node.js and AWS SDK 

# Lab - Using JAVA with DynamoDB

We will follow the examples provided at 

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStarted.Java.html


# Capacity Units (CU)
* User Provides the values so that DynamoDB service can provision necessary resources 
## Read Capacity Units (RCU)
* one strongly consistent rea/second or two eventual consistent read/second for an item up to 4 KB in size
* 
## Write Capacity Units(WCU)
* represents one write per second for an item up to 1 KB in size

# Best Practices
## Table Best Practices

[https://github.com/awsdocs/amazon-dynamodb-developer-guide/blob/master/doc_source/GuidelinesForTables.md](https://github.com/awsdocs/amazon-dynamodb-developer-guide/blob/master/doc_source/GuidelinesForTables.md)

* Tables are distributed across multiple partitions.
* Aim should be to 
- spread read and write activity evenly across items 
- avoid hotspots 

* Create table where partition key has a large number of distinct values and values are randomly distributed
### Choosing Partition Key

User ID, where the application has many users  - Good 

* Randomize Partition Key

## Lab -  DynamoDB Streams and Lambda Integration

[https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.Tutorial.html](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.Tutorial.html)


# FAQ

## Are the table names case sensitive ?
Yes 

# References and Links
DynamoDB Document API - [https://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/dynamodbv2/document/DynamoDB.html](https://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/dynamodbv2/document/DynamoDB.html)


