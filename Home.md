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

In my case it is in 'D:\Program Files\nodejs' folder. 

[aws/images/install_aws_sdk_using_npm.png](aws/images/install_aws_sdk_using_npm.png)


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

In another example we will understand how to use **shared credentials file** 

Run s3sharedcreds.js [aws/s3/s3sample.js](aws/s3/s3sample.js)

# Reference Links
* AWS SDK for Node.js API Documentation - [https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html)






