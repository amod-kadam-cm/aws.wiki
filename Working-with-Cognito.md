**Using Java API**

* Cognito provides services which can be invoked without any authentication.
* SDK provides classes such as 'AnonymousAWSCredentials' to work with Cognito API 


# FAQ
**Is it possible to delete user from UserPool ?**
Yes. 

For this user have to be 'disabled' and then DELETE option is provided in AWS console. 
Refer [https://github.com/aws/aws-amplify/issues/469](https://github.com/aws/aws-amplify/issues/469) for further details.