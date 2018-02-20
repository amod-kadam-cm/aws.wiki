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

# Using AWS SAM (Serverless Application Model)

## Install Docker 

 On Windows 10 [ https://store.docker.com/editions/community/docker-ce-desktop-windows]( https://store.docker.com/editions/community/docker-ce-desktop-windows)

I don't have Windows 10 and will skip this.

# Using Lambda function from console

