In this we will focus on essential elements of using Node.js with AWS Services.
Primary reference is [https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/working-with-services.html](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/working-with-services.html)

1. Initialize AWS object.

`var AWS = require('aws-sdk');`

2. Create service interface objects a.k.a. _Service Objects_

`var s3 = new AWS.S3();`

3. Use low level APIs to interact further.

`s3.createBucket(...)`

