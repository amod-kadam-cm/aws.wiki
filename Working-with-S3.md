# S3 Transfer Acceleration

Use the following to check the difference 

http://s3-accelerate-speedtest.s3-accelerate.amazonaws.com/en/accelerate-speed-comparsion.html

Use the following link to check the speed at specific region and for your bucket name
http://s3-accelerate-speedtest.s3-accelerate.amazonaws.com/en/accelerate-speed-comparsion.html?region=region&origBucketName=yourBucketName

Transfer acceleration is enabled for https://s3.console.aws.amazon.com/s3/ `akmybucket`

## Lab - Using S3 endpoint for website configuration

The following domain is configured to be served from S3. 

s3.cloudmanthan.info 

# Note(s)

* Object can be made public individually. 
* Object1 can be made public and Object2 can be still be private.
* If entire bucket is made public all objects within bucket will be public.