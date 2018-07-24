Working with Kinesis Reference Material

* Since 2013
* Part of Big data ecosystem

## Lab - Getting started with Kinesis Streams

1) Create a stream using AWS Console

2) Using CLI

`aws kinesis list-streams`

describe stream

`aws kinesis describe-stream --stream-name amod-kinesis-stream`

put record into stream

`aws kinesis put-record --stream-name amod-kinesis-stream --partition-key 123 --data testdata`

**For Reading **
* Get the shard iterator Valid for 300 secods

`aws kinesis get-shard-iterator --shard-id shardId-000000000000 --shard-iterator-type TRIM_HORIZON --stream-name amod-kinesis-stream`

* Get the shard data by using shard iterator

`aws kinesis get-records --shard-iterator AAAAAAAAAAGIVVhAXAzNVICI9aqqXtNrPCfQj9ceFIpy0B5eIGLR/N+qUal+sCsrxf+/cEUS1ALRHn9PwARN8Yn7hW3zuPLf0pfBP9G/jamw0Z++hMQGUckmHWCldpN5eqOVU+wHbUAREpzZW8nfBovjsR6jqrq1j00vaiGt17TuR60J0k4AJYYIf+2rbJf2W1n3PN0vl02wK5NqP4IXavwopTk4dpALEmdXutfO0Kv7DAC0At9CfQ==`

As the data is base64 encoded use the URL to decode it [https://www.base64decode.org/](https://www.base64decode.org/)

## Duplicate Records
* May arise due to Producer Retries or Consumer Retries
### Producer Retries
* PutRecord did not get an ACK so producer tries to Put the record again resulting in duplicate
* Introduce 'Primary Key' attribute in PAYLOAD and handle duplication in Consumer

### Consumer Retries
* Consumer Restart

## Encryption
* Using KMS - use AWS provided master key or user defined key
* Data at REST is encrypted

In depth explanation - multi-shard Kinesis Streams
-
To go further into this for multi-sharded streams, please note that Record Sequence Numbers (RSNs) are not globally tracked in the stream and are instead only tracked per shard.

What this means is, in a stream with 2 or more shards, it is perfectly possible to have multiple records in separate shards with the same RSNs. The hashed partition key is the uniquely identifying parameter with the record and not the RSN.

What this also means is that users applications that rely solely on an increasing RSN value can potentially miss records in a stream. For example, if I have 2 records in 2 different streams, if the 2 records have the same RSN (but a different partition key of course) then after my application reads the first record I may accidentally increment the searched RSN value and miss out on the record in the second shard.

---
Record Sequence Numbers and shard splitting/merging.
-

While the Record Sequence Numbers (RSNs) will always increase within a specific shard, it is important to know that the RSNs will not read on from the last RSN value in the split shards parent shard. The RSNs are NOT a tracked list of values of records as they enter the stream which always increment past the last value recorded in the parent shard.

For example, lets pretend for a moment that the maximum RSNs per-shard range from 1 to N. Our initial parent shard reaches the top range value of N and at this point as a pure co-incidence, you decide that you need more throughput in your Kinesis Stream. As such, you decide to split the shard in 2. The 2 child shards RSNs do not pick up from N+1 and continue to increment upon this value. Rather they would start again possibly using a lower RSN value within the new shard. While it is true that the RSNs would then always increase within these new child shards, they do not necessarily increment on the parents last recorded RSN value.

-

Please note that in actual events, RSNs are not assigned a limit range in a shard and they can technically go on until infinity. The reason to split a shard is based solely on the desired throughput of your stream as shards can only handle a certain amount of data throughput each, as outlined in the Kinesis Streams Limits link below [1]. I used this purely as an example to show that the child shards do not iterate on from the parent shards last RSN value.

As a shard splits, the data available in the parent shard does not split across the various spawned child shards. The data remains in the parent shard, but new records are instead added to the child shards based on the new hash key value. The RSNs are not unique to each shard but the partition keys are. Therefore it is possible to have 2 difference records with the same RSN in 2 different shards. Their partition keys would be their unique identifying factor in this case. Sequence numbers for the same partition key generally increase over time; the longer the time period between write requests, the larger the sequence numbers become (note "for the same partition key" is the important part).

You can read more information on splitting a shard in [2] below.

For merging shards, the same principals apply. The 2 shards would be closed off and a single child shard would be created with a new partition key based on the values of the 2 parent shards. The new shards RSN would start at a new value which could be higher or lower than the parent shards RSNs, but from this point it is guaranteed to increase within this new child shard.
Please note that the parent shards are not removed from the stream as they still potentially contain records. The shards are only deleted after 24 hours by default. You can extend your Kinesis Streams data retention period to up to 168 hours as outlined in [3]. Please note that increasing the data retention period will incur addition AWS charges.

-
---
Reading through a stream - the KCL
-

Therefore, in order to read all of the data in a stream, your read iterator would have to:
1 - Describe your Kinesis Stream to determine what shards are in the stream, 
2 - Read through each parent shard until they reached the end of the shard (a null value),
3 - Read through each of the parents child nodes in order to read the records within the child shards.

While this does seem like a lot of effort (and it is), AWS provides the Kinesis Client Library (KCL) in order to manage most of this for you [4]. The Amazon Kinesis Client Library (KCL) helps you consume and process data from an Amazon Kinesis stream. This type of application is also referred to as a consumer. The KCL takes care of many of the complex tasks associated with distributed computing, such as load-balancing across multiple instances, responding to instance failures, checkpointing processed records, and reacting to resharding. The KCL enables you to focus on writing record processing logic.

-

From [4]:
"The role of the KCL is to act an intermediary between your record processing logic and Streams.
When you start a KCL application, it calls the KCL to instantiate a worker. This call provides the KCL with configuration information for the application, such as the stream name and AWS credentials.

The KCL performs the following tasks:
- Connects to the stream
- Enumerates the shards
- Coordinates shard associations with other workers (if any)
- Instantiates a record processor for every shard it manages
- Pulls data records from the stream
- Pushes the records to the corresponding record processor
- Checkpoints processed records
- Balances shard-worker associations when the worker instance count changes
- Balances shard-worker associations when shards are split or merged"

As you can see, using the KCL means that there is a lot less management for you to do in terms of reading through your stream and I would strongly advise you to consider using it to make your application less complex and easier to maintain.
While the KCL is by default a Java Library [5], we do provide support for it in Node.js [6], .NET [7], Python [8] and Ruby [9] also. There are also code examples within most of these links that you can use within your application to get you started. There are also more examples within the various GitHub pages linked within each of these links 5-9 that you can also use.

-
---
Use-case requirements for record sequence numbers - guarantee strict ordering per partition.
-

If your application has a strict requirement for increasing ordered sequence numbers, you can use the parameter "SequenceNumberForOrdering". When you put a record in to a Kinesis Stream using the putRecord API call 10, you can specifically state an option parameter "SequenceNumberForOrdering" which guarantees the strict increasing of RSNs for puts from the same client to the same partition key (or shard). While you cannot specifically guarantee that the starting RSN will be greater than the parent shards last RSN, you can use the "SequenceNumberForOrdering" parameter to strictly ensure that your records are entered in order per shard. Without this setting set, the default ordering of records will be based on their arrival time. This can help alleviate race conditions as pointed out by my colleague previously.
Unfortunately, there is no way to guarantee strict ordering between shard splits and merges at this time with Kinesis Streams.

You can see an example implementation of the SequenceNumberForOrdering" parameter in link 11 below (see "PutRecord Example" section).

Links:
[1] Amazon Kinesis Streams Limits: http://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html
[2] Splitting a Shard: http://docs.aws.amazon.com/streams/latest/dev/kinesis-using-sdk-java-resharding-split.html
[3] Changing the Data Retention Period: http://docs.aws.amazon.com/streams/latest/dev/kinesis-extended-retention.html
[4] Developing Amazon Kinesis Streams Consumers Using the Amazon Kinesis Client Library: http://docs.aws.amazon.com/streams/latest/dev/developing-consumers-with-kcl.html
[5] KCL - Java: http://docs.aws.amazon.com/streams/latest/dev/kinesis-record-processor-implementation-app-java.html
[6] KCL - Node.js: http://docs.aws.amazon.com/streams/latest/dev/kinesis-record-processor-implementation-app-nodejs.html
[7] KCL - .NET: http://docs.aws.amazon.com/streams/latest/dev/kinesis-record-processor-implementation-app-dotnet.html
[8] KCL - Python: http://docs.aws.amazon.com/streams/latest/dev/kinesis-record-processor-implementation-app-py.html
[9] KCL - Ruby: http://docs.aws.amazon.com/streams/latest/dev/kinesis-record-processor-implementation-app-ruby.html
10 PutRecord API: http://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutRecord.html
11 Developing Amazon Kinesis Streams Producers Using the Amazon Kinesis Streams API with the AWS SDK for Java- PutRecord Example: http://docs.aws.amazon.com/streams/latest/dev/developing-producers-with-sdk.html

# FAQ 