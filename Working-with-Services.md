In this we will focus on essential elements of using Node.js with AWS Services.
Primary reference is [https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/working-with-services.html](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/working-with-services.html)

1. Initialize AWS object.

`var AWS = require('aws-sdk');`

2. Create service interface objects a.k.a. _Service Objects_

`var s3 = new AWS.S3();`

3. Use low level APIs to interact further.

`s3.createBucket(...)`

## Passing Parameters
Pass Parameters as JSON 
`s3.getObject({Bucket: 'bucketName', Key: 'keyName'});`

Pass parameters using 'params' parameter.

`var s3bucket = new AWS.S3({params: {Bucket: 'myBucket'}, apiVersion: '2006-03-01' });`

`myBucket` is used a a default value in case caller does not pass it.
 
It can be overridden if required.

`var s3bucket = new AWS.S3({ params: {Bucket: 'myBucket'}, apiVersion: '2006-03-01' });`

`s3bucket.getObject({Key: 'keyName'});`


`s3bucket.getObject({Bucket: 'myOtherBucket', Key: 'keyOtherName'});`


`s3bucket.getObject({Bucket: 'myOtherBucket', Key: 'keyOtherName'});`

# Logging 
* Built in logger supported.

`AWS.config.logger = console;`

* Third party logger can be integrated

`// Require logplease`

`Const myLogger = require(‘logplease’);`

`// Set external log file option`

`myLogger.setLogFile(‘debug.log’);`

`// Set log level`

`myLogger.setLogLevel(‘DEBUG’);`

`// Assign logger to SDK`

`AWS.Config.logger = myLogger;`

# Calling Services Asynchronously 
All requests made through SDK are asynchronous.

1. Using Anonymous Callback function.

`function(error, data) {`

    `if (error) {`

        `// error handling code`

        `console.log(error);`

    `} 
else 
{`

       `// data handling code`
        `console.log(data);`

    `}`
`}`

## Using a Request Object Event Listener
Run `s3requestobjevtlistener.js` 

## Using Promise
Run `s3promise.js`