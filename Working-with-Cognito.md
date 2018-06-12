# Key Concepts
## User

* User - create user, search user, disable user, delete user , import users

## Group
* Groups is assigned a Role
* Group have precedence value
* User can be part of multiple groups at the same time


**App**
* An app is an entity within user pool 
* App has a permission to call unauthenticated APIs (e.g. APIs to Register, Sign In , Forgot Password )
* Each App has an _application id_ and _optional secret_
* Any user with application_id can invoke unauthenticated APIS.
* Securing _application_id_  and _secret_ is developer's responsibilty
* User pool can have multiple applications

# Managing Users

**User Confirmation Flow**

![https://docs.aws.amazon.com/cognito/latest/developerguide/images/amazon-cognito-sign-in-confirm-user.png](https://docs.aws.amazon.com/cognito/latest/developerguide/images/amazon-cognito-sign-in-confirm-user.png)


**Using Java API with Cognito **

[https://github.com/aws-samples/aws-cognito-java-desktop-app](https://github.com/aws-samples/aws-cognito-java-desktop-app)

* Cognito provides services which can be invoked without any authentication.
* SDK provides classes such as 'AnonymousAWSCredentials' to work with Cognito API 


# Labs
## Lab - Using Cognito with Sign-up and Sign-in Page and Hosted UI

We will demonstrate how to use Cognito User Pool for registering user (signup), verify email of the user, sign in flow.

In this we will be doing following.

1) Create user pool
2) Create application 
3) Configure Application
4) Sign-up as a user and verify user
5) Sign-in 

**Step 1 - Create User Pool**

For creating user pool we follow the instructions provided at [https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-as-user-directory.html](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-as-user-directory.html)

**Step 2 - Create and Configure application**

Follow the instructions provided at 

[https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-configuring-app-integration.html](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-configuring-app-integration.html)

On Step 12 choose 'Allowed OAuth Scopes of (phone no, email , openid)

To view the sign-in page modify the following URL accordingly.

[https://your_domain/login?response_type=code&client_id=your_app_client_id&redirect_uri=your_callback_url](https://your_domain/login?response_type=code&client_id=your_app_client_id&redirect_uri=your_callback_url)

To view the sign-in page modify the following URL accordingly (uses response_type=JWT)

https://www.example.com/#id_token=123456789tokens123456789&expires_in=3600&token_type=Bearer  


## Lab - Using Amazon Login 

Follow the steps provided at [https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-configuring-federation-with-social-idp.html](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-configuring-federation-with-social-idp.html)

In this case use Login with Amazon API.


## Lab - Using Identity Pool to provide access to AWS Resources




# FAQ
**If user is not confirmed ? Can that user sign in ?**
No.



**Is it possible to delete user from UserPool ?**
Yes. 

For this user have to be 'disabled' first and then DELETE option is provided in AWS console. 
Refer [https://github.com/aws/aws-amplify/issues/469](https://github.com/aws/aws-amplify/issues/469) for further details.

# FAQ
**Comparing OpenId, OAuth2**

* Allows user to use logins from google, amazon , facebook , twitter and so on 

**OpenID **
* earlier protocol 
* limited to 'authentication'

**OAuth2**
* Extended to 'Authrorization'
* Third Party (Relying Party) can request data such as email,first name , last name , occupation based on user's consent

Please refer URL for quick comparison - [https://www.youtube.com/watch?v=1M6gqoGiO2s](https://www.youtube.com/watch?v=1M6gqoGiO2s)

**Comparing Authentication and Authorization Protocols**

**SAML/Shibboleth**

* Security Assertion Markup Language
* Created in 2001
* High level protocol for "exchanging security assertions"
* Complicated = difficult to implement
* Shibboleth - Java Implementation of SAML

OpenId
* Open Source Authentication protocol
* Created in 2005
* De-centralized = trust issues
* Discovery Prtocol

**OAuth/OAuth2**
* An _authorization protocol_ designed for API access
* Not authentication protocol
* Allows unattended access without authentication
* Not compatible
* Vague Implementation

**OAuth2 + OpenID Connect**
* Best parts of OpenID on OAuth2
* OAuth flows
* Standardized


Refer [https://www.youtube.com/watch?v=ZwYlPPN3ZrE](https://www.youtube.com/watch?v=ZwYlPPN3ZrE) for further details

**What are OAuth flows and when to use which one ?**

Refer [https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2] (https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2) for details



