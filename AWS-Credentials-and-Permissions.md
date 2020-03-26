# 5 Guys
**~~BURGERS and FRIES~~**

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
|                 Team                |  Group   |                                                   Permissions                                                    |                                                                  Remark                                                                 |
|-------------------------------------|----------|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| **Big Hero 6 <br> King Codras**     | Frontend | *S3FullAccess <br> APIGatewayInvokeFullAccess <br> APIGatewayPushToCloudWatchLogs <br> CloudFrontReadOnlyAccess* | *None*                                                                                                                                  |
| **Segfault Line <br> Team Kakashi** | Lambda   | *LambdaFullAccess <br> S3FullAccess <br> RDSDataFullAccess*                                                      | Andy's working on boundary policies so <br> Lambda teams would have permissions to <br> create roles needed by Lambda Functions <br> on their own soon |
| ***5 Guys***                        | Cloud    | *AdministratorAccess*                                                                                            | *None*                                                                                                                                  |
  
  
The content of Permissions should be as straightforward as its name. But  
* *If there is any issue with credentials or permissions, pls __Slack__ me `@Gary Wei`. glhf*
