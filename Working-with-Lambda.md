# Topics
* What is serverless model ?
* Consequences of serverless model
* Lambda in the context of serverless
* Writing simple lambda function using AWS Console and testing it
* Concept of Environment, CPU and Memory 
* Development Life-cycle - author , deploy, test , monitor and troubleshoot
* Programming Model 


# Programming Model
* Handler 
* Event & Context objects
* Logging 
* Exception handling
## Programming Model with Node.js
[https://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-handler.html](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-handler.html)

Role should be created with AWS Lambda full access

## Lab - Executing basic lambda function

Perform _Lab 1 - Executing basic 'Hello from Lambda'_ from AWS console

`exports.handler = (event, context, callback) => {`
    `console.log("hi");`

    `console.error("Erro");`

    `callback(null, 'Hello from Lambda');`

    `console.log("LoggroupName " + context.logGroupName + "LogstreamName" + context.logStreamName );`
`};`

## Lab - Error Handling 
[https://github.com/amod-kadam-cm/aws/blob/master/lambda/index.js](https://github.com/amod-kadam-cm/aws/blob/master/lambda/index.js)

[https://github.com/amod-kadam-cm/aws/blob/master/lambda/error.js](https://github.com/amod-kadam-cm/aws/blob/master/lambda/error.js)

## Lab - Creating Deployment Package

1) When creating the zip, include only the code and its dependencies, not the containing folder.
2) Create lambdareadme.txt with some content. e.g.  (lambda - can you read me ?
3) Create readfile.js which should read the content of this file.

Ensure that the code is working in local environment.
If tested OK then we will create a deployment package. It is a simple zip file which includes only the code and its dependencies and not the containing folder.

lambdadeployment.zip

4) Specify the .zip file name as your deployment package at the time you create your Lambda function.

Execute following command from console to upload the package file 

`aws lambda create-function --region us-east-1 --function-name lambdadeploymendemo --zip-file fileb://lambdadeployment.zip --role arn:aws:iam::123456789012:role/amod_lambda_full_access --handler readfile.handler --runtime nodejs6.10 --profile default --timeout 10 --memory-size 1024`

# Using AWS SAM (Serverless Application Model)

## Install Docker 

 On Windows 10 [ https://store.docker.com/editions/community/docker-ce-desktop-windows]( https://store.docker.com/editions/community/docker-ce-desktop-windows)

I don't have Windows 10 and will skip this.

# Using Lambda function from console

