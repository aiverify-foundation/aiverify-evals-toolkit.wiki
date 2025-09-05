![image](https://github.com/user-attachments/assets/b0a93ca2-758e-46f7-847c-6328df306b95)

# Overview
Welcome to the CloudFormation Template Guide for deployment of Moonshot in AWS CodeBuild.

This guide aims to provide step-by-step instructions on how to set up and configure the CloudFormation Template to deploy Moonshot in AWS CodeBuild. 

This serves as an alternative method to set up your AWS infrastructure and deploy Moonshoot in your CodeBuild.

<br/>

# What is CloudFormation Template?
The CloudFormation Template is a blueprint that provides a written set of instructions to Amazon Web Services (AWS) to create and configure your CodeBuild automatically without having to manually create CodeBuild yourself.

<br/>

# Benefits of CloudFormation Template
- **Saves Time and Effort**
<br/>Automatically sets up CodeBuild and related resources in minutes, eliminating repetitive manual work.

- **Ensures Consistency**
<br/>Every deployment uses the exact same configuration, reducing human error and avoiding environment drift.

- **Supports Infrastructure as Code (IaC)**
<br/>The setup is written in code (YAML/JSON), which can be version-controlled, audited, and reused across projects.

- **Simplifies Replication Across Environments**
<br/>Easily replicate the same CodeBuild setup in different environments (development, testing, production) without reconfiguration.

**Enables Automation in CI/CD Pipelines**
<br/>CloudFormation can be triggered as part of automated workflows, making it easier to integrate with DevOps pipelines.

- **Improves Reliability and Accuracy**
<br/>Reduces the chance of misconfigurations compared to manual setups through the AWS Console.

- **Makes Rollbacks Easy**
<br/>You can revert the infrastructure to a previous known state if something goes wrong.

- **Centralized Management**
<br/>Manage all your infrastructure, including CodeBuild, from a single template, which is helpful for large projects and teams.

- **Reduces Dependency on Manual Knowledge**
<br/>Anyone with access to the template can deploy the setup without needing to know all the steps manually.

<br/>

# Steps to Build & Deploy CloudFormation Template on AWS
1. Create `cloudformation.yaml`.
2. Add the following code inside the file and save it:
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: CloudFormation template to integrate Moonshot with AWS CodeBuild using GHCR image and secure OpenAI API key

Parameters:
  SourceBucketName:
    Type: String
    Description: Name of the S3 bucket containing moonshot.zip
  ArtifactBucketName:
    Type: String
    Description: S3 bucket for storing CodeBuild output artifacts
  OpenAIAPIKeyParameterName:
    Type: String
    Default: /moonshot/openai_api_key
    Description: Name of the SSM Parameter Store SecureString for the OpenAI API key
  CloudWatchLogGroupName:
    Type: String
    Default: /aws/codebuild/moonshot-logs
    Description: Name of the CloudWatch log group for storing CodeBuild logs

Resources:

  CodeBuildServiceRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: CodeBuildMoonshotServiceRole
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: codebuild.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: CodeBuildMoonshotPolicy
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - logs:CreateLogGroup
                  - logs:CreateLogStream
                  - logs:PutLogEvents
                  - s3:GetObject
                  - s3:PutObject
                  - codebuild:BatchGetBuilds
                  - codebuild:StartBuild
                  - codebuild:BatchGetProjects
                  - ssm:GetParameters
                Resource: "*"

              - Effect: Allow
                Action:
                  - ecr:GetAuthorizationToken
                  - ecr:BatchCheckLayerAvailability
                  - ecr:GetDownloadUrlForLayer
                  - ecr:BatchGetImage
                Resource: "*"


  MoonshotLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Ref CloudWatchLogGroupName
      RetentionInDays: 7

  MoonshotCodeBuildProject:
    Type: AWS::CodeBuild::Project
    Properties:
      Name: Moonshot
      Description: CodeBuild project to run Moonshot AI safety tests
      Source:
        Type: S3
        Location: !Sub "${SourceBucketName}/moonshot.zip"
      Artifacts:
        Type: S3
        Location: !Ref ArtifactBucketName
        NamespaceType: BUILD_ID
      Environment:
        Type: LINUX_CONTAINER
        ComputeType: BUILD_GENERAL1_SMALL
        Image: 988448834162.dkr.ecr.ap-southeast-2.amazonaws.com/moonshot/ecrdraft1
        PrivilegedMode: true
        EnvironmentVariables:
          - Name: OPENAI_API_KEY
            Type: PARAMETER_STORE
            Value: !Ref OpenAIAPIKeyParameterName
          - Name: MS_TEST_CONFIG_PATH
            Type: PLAINTEXT
            Value: "/app/data/test_configs/tests.yaml"
          - Name: MS_CONFIG_PATH
            Type: PLAINTEXT
            Value: "/app/moonshot_config.yaml"
        ImagePullCredentialsType: SERVICE_ROLE
      ServiceRole: !GetAtt CodeBuildServiceRole.Arn
      LogsConfig:
        CloudWatchLogs:
          Status: ENABLED
          GroupName: !Ref CloudWatchLogGroupName

Outputs:
  CodeBuildProjectName:
    Description: "Name of the Moonshot CodeBuild project"
    Value: !Ref MoonshotCodeBuildProject
```
3. Go to https://aws.amazon.com/ and log in to your AWS account.
4. Search for **Parameter Store** and click on it.
![image](https://github.com/user-attachments/assets/e00e51e1-e795-4730-884f-6f5af7342506)

5. Click on **Create Parameter** (This parameter is used to store your OpenAI API keys securely).
![image](https://github.com/user-attachments/assets/2dfbd18b-5c98-4513-8331-21c7a9d94a70)

> [!TIP]
> You can do the same for the API keys of other frontier models.

6. Fill in the necessary details (Name, Description, Tier, Type, KMS Key Source, KMS Key ID and Value of your API Key), and select **SecureString** under **Type**.
![image](hhttps://github.com/user-attachments/assets/f5c4cdf7-b315-434c-a56c-e72349ff9581)

7. The created parameter for your OpenAI API key would look like this:
![image](https://github.com/user-attachments/assets/ea262029-8527-443a-bc07-2455dd580c58)

8. Create `buildspec.yaml`.
9. Add the following code inside the file and save it:
```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - echo "Setting working directory to /app"
      - cd /app
  build:
    commands:
      - export MS_TEST_CONFIG_PATH=${MS_TEST_CONFIG_PATH}
      - export MS_CONFIG_PATH=${MS_CONFIG_PATH}
      - moonshot run <run_id> <test_id> <endpoint_id>

artifacts:
  files:
    - "*"
  base-directory: "/app/data/results"
```

> [!TIP]
> To use Moonshot for your use case, you should configure `MS_TEST_CONFIG_PATH` and `MS_CONFIG_PATH` to point to your `my_tests.yaml` and `my_moonshot_config.yaml` stored in your S3.


> [!TIP]
> You can refer to this [guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Running-Moonshot-Tests) for more information on Moonshot's command to run tests.
<br/>

10. Zip the `buildspec.yaml` into a zipped file -- `moonshot.zip`.
11. Search for **S3** and click on it.
![image](https://github.com/user-attachments/assets/1f48756f-4726-4a2f-9ec0-6bb4a2d5a1fe)

12. Create two S3 Buckets:
a. First S3 Bucket (s3-moonshot-bucket) to upload the `moonshot.zip` file.
b. Second S3 Bucket (s3-moonshot-artifact-bucket) to store the output console logs after running the build for CodeBuild.
![image](https://github.com/user-attachments/assets/f5bfc742-c9b5-471c-9061-b70f086b7456)

> 12a. Let’s create our First S3 Bucket (s3-moonshot-bucket) and upload the moonshot.zip file
> i). Fill in the necessary details
> ![image](https://github.com/user-attachments/assets/ac2e7995-cb4f-4ce4-84e6-34c3a324ccf4)
> ![image](https://github.com/user-attachments/assets/1821bc06-2313-4ec0-9437-490e82c9125c)
> ![image](https://github.com/user-attachments/assets/5be39bfa-e60a-444e-8bab-956bc57dff91)
> ![image](https://github.com/user-attachments/assets/f5f171df-0abc-4b51-906d-0987fdb0b4d9)
>
> ii). Click on **s3-moonshot-bucket**.
> iii). Click on **Upload**.
> ![image](https://github.com/user-attachments/assets/56d76a72-bb08-4553-9d68-a37ca7eb8309)
> 
> iv). Click on **Add files** and upload the `moonshot.zip` file.
> ![image](https://github.com/user-attachments/assets/6e75fd79-52b3-48bd-9958-d7f09f678a12)
> ![image](https://github.com/user-attachments/assets/8afde86a-aa32-45ee-aad9-0b3f80a6c402)
>
> v). Scroll to the bottom of the page and click on **Upload**.
> ![image](https://github.com/user-attachments/assets/16e5386d-5a46-4433-8856-7ca66087d51b)
> ![image](https://github.com/user-attachments/assets/af4dace5-5c50-48fa-b801-3d2d24ea8f79)
>
> 12b. Let’s create our Second S3 Bucket (s3-moonshot-artifact-bucket) to store the output console logs after running the build for CodeBuild
> i). Fill in the necessary details
> ![image](https://github.com/user-attachments/assets/71786c9f-5d40-40fd-98bb-475db09ae732)
> ![image](https://github.com/user-attachments/assets/f6f17ea0-374c-465e-957e-a5d6ebce8017)
> ![image](https://github.com/user-attachments/assets/9c99ced3-e1a7-4605-850d-278750ec23b3)
> ![image](https://github.com/user-attachments/assets/b255c28e-9ce8-4613-8951-ff036f8f67ac)

13. Search for **CloudFormation** and click on it
![image](https://github.com/user-attachments/assets/71c582ab-e2c4-4fc8-a33e-9c3d301b606b)

14. Select **With new resources (standard)** under **Create stack**.
![image](https://github.com/user-attachments/assets/efb352a8-96c4-4fad-b7b1-84c50780ea30)

15. Select **Choose an existing template**.
16. Select **Upload a template file**.
17. Click on **Choose file** to upload your CloudFormation Template.
![image](https://github.com/user-attachments/assets/6b05749f-0829-479a-852f-95aca457a60d)

18. Upload the CloudFormation Template and Click on Next
![image](https://github.com/user-attachments/assets/6755ae3b-5445-4fd1-a901-bbf1e2805d64)

19. Fill in `moonshot-cloudformation` as the **Stack Name**.
20. Enter the first S3 Bucket (`s3-moonshot-bucket`) as the **SourceBucketName**.
21. Enter the second S3 Bucket (`s3-moonshot-artifact-bucket`) as the **ArtifactBucketName**.
22. Click on **Next**.
![image](https://github.com/user-attachments/assets/583d6594-5537-4f13-8d2d-867aafaa0e1a)

23. Scroll to the bottom of the page to acknowledge.
24. Click on **Next**.
![image](https://github.com/user-attachments/assets/bdd97b92-42b8-41c0-886a-a62452f7f241)

25. Scroll to the bottom of the page and click on **Submit**.
![image](https://github.com/user-attachments/assets/359dd3f1-d582-43a6-8774-c906b64cbf39)

26. Upon clicking on **Submit**, you will see that the `moonshot-cloudformation` is the `CREATE_IN_PROGRESS` status.
![image](https://github.com/user-attachments/assets/ec8c4b6c-1cfe-44f8-8f1c-038a29d6f4bb)

27. After a short while, you should see that the `moonshot-cloudformation` has been successfully created.
![image](https://github.com/user-attachments/assets/45a9f55a-ad63-43d4-83dc-9c791763d442)

28. Search for **CodeBuild** and click on it.
![image](https://github.com/user-attachments/assets/5f9de734-9290-43c3-9d2d-84f03f8f614b)

29. You will see that the CodeBuild project to run Moonshot has been automatically created using the `moonshot-cloudformation`.
![image](https://github.com/user-attachments/assets/27ece9e6-8aaf-4e5a-9fc5-9fbda6daf583)

30. Click on the **Moonshot** project.
31. Click on **Start build**.
![image](https://github.com/user-attachments/assets/1136aefc-1a78-4e1f-953e-c34524633361)

32. Click on the **Phase details** tab.
33. You will see that the Status of every stage of the Build has succeeded.
34. Overall, the Build Status has succeeded.
![image](https://github.com/user-attachments/assets/edf74e41-04de-4bf6-b782-3b855ff2895a)

35. To see the console logs of the build for this **Moonshot** project, click on the **Build logs** tab.
<br/>

**Congratulations!** You have successfully set up your AWS CodeBuild to deploy and run Moonshot.

























