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

# Deploying Lambda Based Applications

## Versioning and Aliases
![https://docs.aws.amazon.com/lambda/latest/dg/images/alias_intro_2_10.png](https://docs.aws.amazon.com/lambda/latest/dg/images/alias_intro_2_10.png)
* Think like 2 tier architecture
* Aliases - mutable , can point to different version , 
* Versions - immutable
* As a best practice Use Aliases in event source mapping 
* Rollback and Upgrade is easier
### Routing the ALIAS to two versions with Weighted Routing
Useful for testing the new versions. Similar to Route53 weighted routing.

![Routing in Lambda](https://github.com/amod-kadam-cm/aws/blob/master/images/lambda_routing_traffic_to_two_versions.png)
Demo using "amodnewtest:PROD"

## Using Serverless Application Model (SAM)

[AWS SAM Specification](https://github.com/awslabs/serverless-application-model/blob/master/versions/2016-10-31.md)

### Lab - Creating simple function using SAM 
1) Create a function `hellosamfunction.js`
2) Create a zip file `hellosamfunction.zip`
3) Create a bucket or use existing bucket and folder `amod.kadam/lambda/`
4) Upload the zip file to folder
5) Create or use existing role which should have all required permissions (amod_lambda_full_access)
6) Create SAMCreatedFunction.yml file and specify all the correct values.

Deploy the lambda function by executing following command.

`aws cloudformation deploy --template-file SAMCreatedFunction.yml --stack-name amod-sam-lambda --capabilities CAPABILITY_IAM`

You should see similar output as shown below.

![Output of deploy](https://github.com/amod-kadam-cm/aws/blob/master/images/creating_sam_function.png)

### Lab - Creating Function using SAM , Environment Varialbles
* How to use environment variables
* Packaging (creating zip + uploading it to s3 bucket)
* Deploying to AWS Account

Follow the instructions provided at [AWS CLI Deployment using SAM](https://docs.aws.amazon.com/lambda/latest/dg/serverless-deploy-wt.html)

**SAM** - for lambda - function, event source , permission (using role or managed policies ) + other resources
**Deployment Package** - code and dependencies

Tip : For YML editor use It is better to configure Notepad++ for showing whitespace and TAB (View|Show Symbol|Show Whitespace and TAB
# Lab - Integrating S3 and Lambda

1) `amod.kadam.lambda` bucket is creaeted
2) `amod.kadam.lambda.resized` is also created 
3) Create Lambda function code.
4) Create deployment package
5) Create Role or use existing role.
6) Crete Lambda function in AWS

`aws lambda create-function --region us-east-1 --function-name CreateThumbnail --zip-file fileb://CreateThumbnail.zip --role arn:aws:iam::123456789012:role/amod_lambda_full_access --handler CreateThumbnail.handler --runtime nodejs6.10 --profile default --timeout 10 --memory-size 1024`

7) Execute it using CLI 

`aws lambda invoke --invocation-type Event  --function-name CreateThumbnail  --region us-east-1  --payload file://inputfile.txt --profile default  outputfile.txt`

Did not work for me. However good enough to understand the concept.
8) Also configure permission for lambda to allow S3 to invoke function.

`aws lambda add-permission  --region us-east-1  --function-name CreateThumbnail  --statement-id 1  --principal s3.amazonaws.com  --action lambda:InvokeFunction  --source-arn arn:aws:s3:::amod.kadam --source-account 012345678358912 --profile default`
9) Configure S3 bucket permissions so as to fire event (Put) and Invoke Lambda function.
10) Upload the file to S3 bucket and see the CloudWatch logs and check various CloudWatch Monitoring metrics.

[S3 and Lambda Integration ](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html)

# Lab - Using Versions, Aliases and Traffic Policies

Run the `versionaliasdemo` which has 2 VERSIONS 3 (v1) and 4 (v2)

3-v1 prints - `Hello from Lambda`
4-v2 prints - `Hello from Lambda-v2`

Alias DEV is set with following settings

4 - 50%
3 - 50%

Now when you invoke lambda function using alias 'dev' you will see traffic shifting across two versions. 



# Best Practices
## Function Code
**Separate the Lambda handler (entry point) from your core logic.**

`exports.myHandler = function(event, context, callback) {`
	`var foo = event.foo;`
	`var bar = event.bar;`
	`var result = MyLambdaFunction (foo, bar);`
 
	`callback(null, result);`
`}`
 
`function MyLambdaFunction (foo, bar) {`
	`// MyLambdaFunction logic here`
`}`

**Use Environment Variables**
e.g Don't hard code values of bucket name

**Control dependencies in your package**
Put all dependencies with your deployment package.

**Minimize the runtime dependencies**
Similar to import.* vs import java.util.Date 

**Simplify the framework**
Use simpler IoC framework (Dagger ) instead of Spring

**Avoid using recursive code**

## Using DLQS

* By default, a failed Lambda function invoked asynchronously is retried twice, and then the event is discarded. 
* Using Dead Letter Queues (DLQ), you can indicate to Lambda that unprocessed events should be sent to an Amazon SQS queue or Amazon SNS topic instead, where you can take further action.

[Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)

# Using AWS SAM Locally (Serverless Application Model)

1) Connect to ec2 server
2) Ensure Docker is insalled
3) Ensure npm is installed
4) Install sam-local 
`npm install -g aws-sam-local`

## Install Docker 


 On Windows 10 [ https://store.docker.com/editions/community/docker-ce-desktop-windows]( https://store.docker.com/editions/community/docker-ce-desktop-windows)

I don't have Windows 10 and will skip this for time being.



