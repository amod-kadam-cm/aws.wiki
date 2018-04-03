# Consolidated Billing
* AWS Inc and AISPL cannot be consolidated together. For that you need to have either account with AWS Inc or AISPL.
* Master Account 
- Single Payer Account
* Member Account 
- Added to Master Account for billing purpose
* Benefits of total pricing - Volume Discount is provided at Master Account 

![AWS Organization](https://docs.aws.amazon.com/organizations/latest/userguide/images/BasicOrganization.png)

# Organization
* Account can have only single Organization
* Account Management Capabilites
* Consolidated Billing Management
* Hierarchical Grouping for better structure 
* Nesting of OUs 
* Control over API access at member account level. Even member account Admin cannot override the policy
* Integrated with IAM - both should allow i.e. at organization level and at IAM level.
* No charges


# Organization Unit (OU)
* Policy can be applied to OU
* 1 organization can have many OUs
* Member account can be only part of single OU at a time
* Supported Operations - Rename, Delete

# Service Control Policies (SCP)
* Can be applied at OU or Account level
* Controls what is allowed 
* Concept of **Whitelisting** and **Blacklisting**
* Master Account is not affected by SCP
* SCP are **filters** and not actual permissions. Those permissions must be set explicitly in respective account.

![https://github.com/amod-kadam-cm/aws/blob/master/images/SCP_All_FeatureSet_Enabled.png](https://github.com/amod-kadam-cm/aws/blob/master/images/SCP_All_FeatureSet_Enabled.png)
* For applying SCP MASTER account need to 'finalize the process'
![https://github.com/amod-kadam-cm/aws/blob/master/images/enable_disable_scp.png](https://github.com/amod-kadam-cm/aws/blob/master/images/enable_disable_scp.png)

# Questions
**Do we need credit card for creating account through Organizations ?**

When you create an account in an organization using the AWS Organizations console, API, or CLI commands, the information required for the account to operate as a standalone account, such as a payment method and signing the End User Licence Agreement (EULA) is not automatically collected. 