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

`__aws kinesis put-record --stream-name amod-kinesis-stream --partition-key 123 --data testdata__`

**For Reading **
* Get the shard iterator Valid for 300 secods

`aws kinesis get-shard-iterator --shard-id shardId-000000000000 --shard-iterator-type TRIM_HORIZON --stream-name amod-kinesis-stream`

* Get the shard data by using shard iterator

`__aws kinesis get-records --shard-iterator AAAAAAAAAAGIVVhAXAzNVICI9aqqXtNrPCfQj9ceFIpy0B5eIGLR/N+qUal+sCsrxf+/cEUS1ALRHn9PwARN8Yn7hW3zuPLf0pfBP9G/jamw0Z++hMQGUckmHWCldpN5eqOVU+wHbUAREpzZW8nfBovjsR6jqrq1j00vaiGt17TuR60J0k4AJYYIf+2rbJf2W1n3PN0vl02wK5NqP4IXavwopTk4dpALEmdXutfO0Kv7DAC0At9CfQ==__`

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