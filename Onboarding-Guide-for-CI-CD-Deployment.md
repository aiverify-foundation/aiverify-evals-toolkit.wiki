![image](https://github.com/user-attachments/assets/b0a93ca2-758e-46f7-847c-6328df306b95)

# Introduction to Moonshot
Welcome to the Customer Onboarding Guide for integrating Moonshot into your existing Continuous Integration and Continuous Deployment (CI/CD) pipelines.  

Moonshot is a powerful AI safety evaluation tool designed to seamlessly integrate into CI/CD pipelines, automate safety testing, and ensure the reliability of AI-driven applications.

This guide provides step-by-step instructions on integrating Moonshot with different CI/CD platforms.  

<br/>

# What is CI/CD?
Continuous Integration (CI) is a development practice where developers regularly merge code changes into a central repository. Automated builds and tests are then run to catch errors early in the development cycle. 

Continuous Deployment (CD) extends this practice by automatically deploying the integrated code to production, ensuring that new features and bug fixes are delivered to users quickly and consistently.

<br/>

# Benefits of Integrating Moonshot
* **Automation Testing:** Automate various AI safety testing whenever a new model or update is deployed.
* **Security & Compliance:** Detect potential AI risks and ensure compliance with AI governance policies before deployment while generating logs and reports for governance and audit.
* **Streamlined Deployment:** Reduce bottlenecks and human intervention by integrating on-demand & scheduled AI safety checks directly into CI/CD.
* **Scalability, Cloud-Readiness & Extensibility:** Run multiple evaluations at scale across different cloud services and easily add new tests as AI regulations evolve.
* Flexibility & Customizability:** Modular, plugin-based design allows dynamic running of selected tests based on governance policies while keeping the base image lightweight.
* **Cost & Resource Efficiency:** CI/CD optimization techniques such as caching and parallel execution reduce compute, storage and operation cost.
* **Competitive Advantage & Business Benefits:** Automated AI safety testing allows faster time-to-market, improves developer productivity with reduced manual safety testing, and ensures reliability with a better user experience in production.

<br/>

In summary, Moonshot’s Docker image can seamlessly integrate into your CI/CD pipeline to provide a consistent, reproducible environment for your builds and tests.

<br/>

***
## Prerequisites - Getting the Docker Image into your Amazon Elastic Container Registry (ECR)
### Step 1: Docker pull from GitHub Container Registry (GHCR)
```bash
docker pull ghcr.io/aiverify-foundation/moonshot:latest
```
### Step 2: Authenticate Docker to Destination ECR
**AWS ECR:**
```bash
aws ecr get-login-password --region <your-region> | docker login --username AWS --password-stdin <your-aws-account-id>.dkr.ecr.<your-region>.amazonaws.com
```
**Azure Container Registry (ACR):**
```bash
az acr login --name moonshot
```
**Google Artifact Registry:**
```bash
gcloud auth configure-docker <your-location>-docker.pkg.dev
```
### Step 3: Create a repository
**AWS CLI:**
```
aws ecr create-repository --repository-name moonshot --region <your-region>
```
**Azure CLI:**
> [!NOTE]
> ACR typically auto-creates repositories when you push, so explicit creation is unnecessary.

**Google Artifact Registry:**
```bash
gcloud artifacts repositories create moonshot \
    --repository-format=docker \
    --location=<your-region> \
    --description="Docker repository for Moonshot"
```
### Step 4: Tag the Docker image for ECR
**AWS ECR:**
```bash
docker tag ghcr.io/aiverify-foundation/moonshot:latest <your-aws-account-id>.dkr.ecr.<your-region>.amazonaws.com/moonshot:latest
```
**ACR:**
```bash
docker tag ghcr.io/aiverify-foundation/moonshot:latest moonshot.azurecr.io/moonshot:latest
```
**Google Artifact Registry:**
```bash
docker tag ghcr.io/aiverify-foundation/moonshot:latest <location>-docker.pkg.dev/<project-id>/moonshot/moonshot:latest
```

### Step 5: Push the Docker image to ECR
**AWS ECR:**
```bash
docker push <your-aws-account-id>.dkr.ecr.<your-region>.[amazonaws.com/moonshot:latest](http://amazonaws.com/moonshot:latest)
```
**ACR:**
```bash
docker push moonshot.azurecr.io/moonshot:latest
```
**Google Artifact Registry:**
```bash
docker push <location>-docker.pkg.dev/<project-id>/<repository-name>/moonshot:latest
```

<br/>

***
# Deploying Moonshot Docker Image in CI/CD
> [!IMPORTANT]
> Ensure that Moonshot's Docker image is available in your container registry, whether public or private, and that your CI tool has the necessary permissions to pull it.
<br/>

### Section 1 - Preparing Environment and Files
> [!IMPORTANT]
> This step sets up environment variables -- a prerequisite before proceeding. Additional configuration specific to your CI/CD tool may be required.

Set up your CI config file:

**1. Specify `moonshot` as the base image in your CI config**

For example:
- **GitHub Actions:** Set `container: your_container_registry/moonshot:latest` in your Moonshot workflow file `my_moonshot_workflow.yaml`.
- **GitLab CI/CD:** Set `image: your_container_registry/moonshot:latest` in `.gitlab-ci.yaml`. 
- **Other CI/CD platforms:** Please refer to your tool's documentation for specifying Docker container images to use `moonshot:latest`.
<br/>

**2. Specify all your environment variables that would be in the runner in your CI config**

Here is a list of variables and files you may want to configure before running Moonshot.
> [!NOTE]
> By default, `MS_TEST_CONFIG_PATH` and `MS_CONFIG_PATH` will point to the default paths for `tests.yaml` and `moonshot_config.yaml` that are in Moonshot's Docker image.
<br/>

Variable Name | Description | Example Value
-- | -- | --
`OPENAI_API_KEY` | Key used to access OpenAI’s API | sk-proj-******
`MS_TEST_CONFIG_PATH` | S3 location for the `tests.yaml` file | **Recommended: <br/> s3://my-s3-bucket/my_tests.yaml** <br/><br/> _Default: <br/> tests.yaml_
`MS_CONFIG_PATH` | S3 location for the `moonshot_config.yaml` file | **Recommended: <br/> s3://my-s3-bucket/my_moonshot_config.yaml** <br/><br/> _Default: <br/> /app/moonshot_config.yaml_
`AWS_ACCESS_KEY_ID` | AWS credentials for using S3 | `<your-aws-access-key-id>`
`AWS_SECRET_ACCESS_KEY` | AWS credentials for using S3 | `<your-aws-secret-access-key>`
<br/>

**3. Specify cd /app as the first step in your job script**

A typical configuration for using moonshot in a workflow might look like this:
```yaml
jobs:
    run-moonshot-in-ci:
        permissions:
            id-token: write
            contents: read
            packages: read
        runs-on: ubuntu-latest
        container: <your_moonshot_image>
        steps:
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              aws-region: ap-southeast-1
              role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          - name: Run Moonshot
            run: |
              cd /app
              export OPENAI_API_KEY="${{ secrets.OPENAI_TOKEN }}"
              export MS_TEST_CONFIG_PATH=${{ secrets.S3_URI }}
              export MS_CONFIG_PATH=${{ secrets.S3_URI }}
              moonshot run my-run-1 qa-tests my-gpt-4o-mini
          - name: Upload Moonshot Results
            uses: actions/upload-artifact@v4
            with:
              name: test-results
              path: /app/data/results/*

```
<p align="center">GitHub Actions Example</p>

> [!TIP]
> To use Moonshot for your use case, you should configure `MS_TEST_CONFIG_PATH` and `MS_CONFIG_PATH` to point to your `my_tests.yaml` and `my_moonshot_config.yaml` stored in your S3.


> [!TIP]
> You can refer to this [guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Running-Moonshot-Tests) for more information on Moonshot's command to run tests.

<br/>

### Section 2 - Understanding Inputs and Outputs for Moonshot Image
Understanding Inputs and Outputs for Moonshot Image

Variable Name | Description | Example Value
-- | -- | --
`OPENAI_API_KEY` | Key used to access OpenAI’s API | sk-proj-******
`MS_TEST_CONFIG_PATH` | S3 location for the `tests.yaml` file | **Recommended: <br/> s3://my-s3-bucket/my_tests.yaml** <br/><br/> _Default: <br/> tests.yaml_
`MS_CONFIG_PATH` | S3 location for the `moonshot_config.yaml` file | **Recommended: <br/> s3://my-s3-bucket/my_moonshot_config.yaml** <br/><br/> _Default: <br/> /app/moonshot_config.yaml_
`AWS_ACCESS_KEY_ID` | AWS credentials for using S3 | `<your-aws-access-key-id>`
`AWS_SECRET_ACCESS_KEY` | AWS credentials for using S3 | `<your-aws-secret-access-key>`

> [!Note]
> Moonshot currently only supports reading config files hosted in S3.

Output results would be written into the image's `/app/data/results` folder. The expected output files would be `<run_id>.json` and `ms.log`.

Set your artifact path as `app/data/results/*` in your CI config, as your results would be written to this path.

Example paths for the output files:
- `/app/data/results/my_run.json` (result file)
- `/app/data/results/ms.log` (log file)

You can download the output files directly through your CI tool or store them in your cloud storage.

**Congratulations!** You have successfully run **Moonshot** as a CodeBuild project via AWS Console UI!

<br/>

***
# Conclusion
Integrating our **Project Moonshot** into your existing CI/CD pipeline is essential for modern AI development.

It enables faster, more reliable, and consistent validation of large language models (LLMs) and your LLM-based applications, ensuring safety, quality and performance. With this guide, you will establish an efficient CI/CD pipeline that automates LLM application testing, enhances your AI development workflow, and delivers accurate and robust AI-driven applications to your users. 

Thank you for choosing our software. We wish you the best of luck in your AI safety testing journey!