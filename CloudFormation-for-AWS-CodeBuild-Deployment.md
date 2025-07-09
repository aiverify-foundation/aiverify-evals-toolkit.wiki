![image](https://github.com/user-attachments/assets/13869a61-5065-468e-b754-a87d03b50acb)

# Overview
Welcome to the CloudFormation Template Guide for deployment of Moonshot in AWS CodeBuild.

This guide aims to provide step-by-step instructions on how to setup and configure the CloudFormation Template to deploy Moonshot in AWS CodeBuild. 

This serves as an alternative method set up your AWS infra and deploy Moonshoot in your CodeBuild.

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
<br/>You can revert infrastructure to a previous known state if something goes wrong.

- **Centralized Management**
<br/>Manage all your infrastructure, including CodeBuild, from a single template—which is helpful for large projects and teams.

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
![image](https://github.com/user-attachments/assets/e72ac231-e3d2-473a-855f-6b96e9d33c7d)

5. Click on **Create Parameter** (This created parameter is to store your OpenAI API keys securely).
![image](https://github.com/user-attachments/assets/e7f44a42-24a4-46ca-8ce4-ddc4a514d890)

> [!TIP]
> You can do the same for the API keys of other frontier models.

6. Fill in the necessary details (Name, Description, Tier, Type, KMS Key Source, KMS Key ID and Value of your API Key), and select **SecureString** under **Type**.
![image](https://github.com/user-attachments/assets/a41b655b-283b-41f4-82f1-cdd39e2a854d)

7. The created parameter for your OpenAI API key would look like this:
![image](https://github.com/user-attachments/assets/4db4ee52-d254-4de3-8ab2-6c5e50dbac63)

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
> To use Moonshot for your use case, you should configure `MS_TEST_CONFIG_PATH` and `MS_CONFIG_PATH` to point to your `my_tests.yaml` and `my_moonshot_config.yaml`.


> [!TIP]
> You can refer to this [guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Running-Tests-on-Moonshot) for more information on Moonshot's command to run tests.
<br/>


