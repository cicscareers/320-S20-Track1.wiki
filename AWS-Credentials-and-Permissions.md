# 5 Guys
**~~BURGERS and FRIES~~**

*If you need any help with*
* API Gateway: ***@Kyle Noring***
* Permissions: ***@Gary Wei @Andrew Maldonado***
* Database: ***@Agam Sandhu***  
  
*We are on Slack and will response asap!*

## Getting started?
1. Go to [AWS Console](https://massit-umass-career-services.signin.aws.amazon.com/console).
2. Type in your `IAM user name` and `Password` from `.cvs` file we gave you.
3. ***Be Aware***: these are the password policies you need to pay attention to when you are asked to change the password during 1st-time login.
    >1. Minimum password length is 14 characters
    >2. Require at least one uppercase letter from Latin alphabet (A-Z)
    >3. Require at least one lowercase letter from Latin alphabet (a-Z)
    >4. Require at least one number
    >5. Require at least one non-alphanumeric character (!@#$%^&*()_+-=[]{}|')
    >6. Password expires in 90 day(s)
    >7. Allow users to change their own password
    >8. Remember last 24 password(s) and prevent reuse
4. `Sign in`
5. Find the service you are looking for.
6. ***Congs!*** You made it!


## Permissions
|                 Team                |  Group   |                                                                                                                                                  Permissions                                                                                                                                                  |                                                         Remark                                                        |
|-------------------------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Big Hero 6 <br> King Codras**     | Frontend | *S3FullAccess <br> AmazonAPIGatewayInvokeFullAccess <br> AmazonAPIGatewayPushToCloudWatchLogs <br> AWSWAFReadOnlyAccess <br> CloudFrontFullAccess <br> AmazonAPIGatewayAdministrator <br> AmazonRDSDataFullAccess <br> AmazonRDSReadOnlyAccess <br> AWSLambdaReadOnlyAccess <br> AWSWAFConsoleReadOnlyAccess* | *None*                                                                                                                |
| **Segfault Line <br> Team Kakashi** | Lambda   | *AmazonRDSFullAccess <br> AWSLambdaFullAccess <br> AmazonRDSDataFullAccess <br> AWSWAFConsoleReadOnlyAccess <br> **RoleCreateWithBounds** <br> **CreatePolicy***                                                                                                                                              | For information regarding the creation of roles to use with services, please refer to [Role Creation](#Role-Creation) |
| ***5 Guys***                        | Cloud    | *AdministratorAccess*                                                                                                                                                                                                                                                                                         | *None*                                                                                                                |

## Role Policies
|          Role         |                                                             Permissions                                                             |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **T1LambdaFullAcess** | *AWSLambdaFullAccess <br> AmazonAPIGatewayInvokeFullAccess <br> AmazonRDSDataFullAccess <br> **CognitoPolicies** <br> **sesPerms*** |

***Remark***: To simplify the process of development, we combine all Lambda related permission policies into one giant Role. It works well so far, but may lead to security concerns.

## Role Creation
**For the Lambda teams only:** Any policy can be written and attached to roles you create. However, you may only create roles that also have the T1LambdaPermissions policy set as their PermissionBoundary. This ensures that any role you create cannot have more permissions than your account has **REGARDLESS OF THE POLICY ATTACHED**. To do this, ensure that you create the roles needed before the creation of lambdas, and ensure that at the bottom of the creation menu you set the RoleBoundary to T1LambdaPermissions. If you do not do this, you **WILL NOT BE ABLE TO CREATE THE ROLE**.

The content of Permissions should be as straightforward as its name. But  
* *If there is any issue with credentials or permissions, pls __Slack__ me `@Gary Wei`. glhf*
