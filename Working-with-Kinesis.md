Working with Kinesis Reference Material

* Since 2013
* Part of Big data ecosystem

# Key Concepts

## Lab - Getting started with Kinesis Streams

1) Create a stream using AWS Console

2) Using CLI

`aws kinesis list-streams`

describe stream

`aws kinesis describe-stream --stream-name amod-kinesis-stream`

put record into stream

`__aws kinesis put-record --stream-name amod-kinesis-stream --partition-key 123 --data testdata__`

