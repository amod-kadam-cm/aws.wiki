Welcome to the aws wiki!

# Note

This is verified on 64 bit Windows 7, node-v8.9.4-x64.msi

# Downloading node.js and Installing

1) Go to https://nodejs.org/en/download/

2) For Windows select the approprite version and download it on your machine.

This should download the node-v8.9.4-x64.msi on your local machine.

3) Run the installable

# Verifying node.js installation

If node.js installation completed successfully open node.js command prompt. This should take to the directory where node.js
is installed.

In my case it is in `D:\Program Files\nodejs` folder. 


[[https://github.com/amod-kadam-cm/aws/blob/master/images/install_aws_sdk_using_npm.png]]


Run` node --version` and it should show output as` v8.9.4 `

# Configure AWS SDK for Node.js

## Install 

`npm install aws-sdk`

## Configure security credentials

`[default]`

`aws_access_key_id = your_access_key`

`aws_secret_access_key = your_secret_key`

# S3 Samples

Now we will run the simple s3 code to understand how it works.

Run s3sample.js as 

`node s3sample.js` [aws/s3sample.js](aws/s3sample.js)

In another example we will understand how to use **profiles ** 

Run `s3profiles.js `

## Using profiles

You can keep your AWS credentials data in a shared file used by SDKs and the command line interface. The SDK for JavaScript automatically searches the shared credentials file for credentials when loading. Where you keep the shared credentials file depends on your operating system:

Linux, Unix, and macOS users: ~/.aws/credentials

Windows users: C:\Users\USER_NAME\.aws\credentials

If you do not already have a shared credentials file, you can create one in the designated directory. Add the following text to the credentials file, replacing <YOUR_ACCESS_KEY_ID> and <YOUR_SECRET_ACCESS_KEY> values:

`[default]`
`aws_access_key_id = YOUR_ACCESS_KEY_ID`
`aws_secret_access_key = YOUR_SECRET_ACCESS_KEY`

Create one more profile by opening the credentials file and adding following entries

`[amod_profile]`
`aws_access_key_id = <access_key>`
`aws_secret_access_key =<secret_key>`

For further details visit [https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/loading-node-credentials-shared.html](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/loading-node-credentials-shared.html)

## Using environment variables

* Before running this example remove the credentials from ~/.aws/credentials file or simply rename the file.
* Set the environment variables and use it

 `set AWS_ACCESS_KEY_ID=AKIAIGVLAWUHEPQWLATQ`

 `set AWS_SECRET_ACCESS_KEY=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`

 `run s3sample.js `

## Using config.json 

Read the credentials from configuration file.

Run node `s3config.js`

## Using API Versions
By default AWS client will use latest version. 
So it is better to lock your client to specific version of API in PRODUCTION to avoid any surprises due to changes in the API.

`var dynamodb = new AWS.DynamoDB({apiVersion: '2011-12-05'});`

`AWS.config.apiVersions = {`

`dynamodb: '2011-12-05',`

`ec2: '2013-02-01',`

`redshift: 'latest'Best Practices for Managing AWS Access Keys`

`};`




For further details refer [https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/locking-api-versions.html](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/locking-api-versions.html)

# Configuring Max Connections
In Node.js, you can set the maximum number of connections per origin. If maxSockets is set, the low-level HTTP client queues requests and assigns them to sockets as they become available.

This lets you set an upper bound on the number of concurrent requests to a given origin at a time.

`var AWS = require('aws-sdk');`

`var https = require('https');`

`var agent = new https.Agent({`

   `maxSockets: 25`

`});`


`AWS.config.update({`

   `httpOptions:{`

      `agent: agent`

   `}`
`});`

The same can be done per service.

`var AWS = require('aws-sdk');`

`var https = require('https');`

`var agent = new https.Agent({`
   `maxSockets: 25`
`});`

`var dynamodb = new AWS.DynamoDB({`

   `apiVersion: '2012-08-10'`

   `httpOptions:{`

      `agent: agent`

   `}`

`});`


# Reference Links
* AWS SDK for Node.js API Documentation - [https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html)






