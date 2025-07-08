![image](https://github.com/user-attachments/assets/ed578918-e26a-4ad6-9d33-307712127ce5)

<br/>

# WELCOME TO PROJECT MOONSHOT'S WIKI
Your comprehensive resource for deploying, customizing, and scaling AI safety testing for LLM-based applications.

Whether you’re a CI/CD developer, application owner, test developer, or compliance professional, these guides will help you harness Moonshot’s full potential—from seamless pipeline integration to creating custom tests tailored to your use case.

# 🚀 Get Started with Moonshot
Before jumping straight into the technical guides, below are some user personas that we think Moonshot will be helpful towards. Do take a moment to consider which user persona you belong to!

## What is your User Persona?
### 🤖 CI/CD Developer
If you are a CI/CD developer tasked to run safety tests on your LLM-based AI applications as part of your CI/CD workflow before production, you've come to the right place!
- Check out this [deployment guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/How-to-Deploy-and-Run-Moonshot-in-CI-CD) to understand how you can easily deploy Moonshot in any CI/CD pipelines.
- For organizations using **_AWS CodeBuild_**, you can check out this [guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/How-to-Deploy-and-Run-Moonshot-in-AWS-CodeBuild) instead.
    - If you are interested to contribute guides for other CI/CD platforms, kindly contact our Support Team at [info@aiverify.sg](mailto:info@aiverify.sg).
- There will be certain configurations required to operationalize Moonshot in your pipeline, so be sure to check out the [configuration guide here](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Moonshot-Configurations) and [user guide to run Moonshot test](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Running-Tests-on-Moonshot).
<br/>

### 📲 Application Owner
As an Application Owner, ensuring the safety of your LLM-based AI applications for your users will be an utmost priority. But we know that choosing the right safety tests for the right application use case can be immensely challenging -- and getting it wrong carries real reputational and even financial risks!

As such, the first batch of tests we've included are meant for testing Q&A-type applications -- if your application use case is for users to input a question and the LLM to generate an output, the tests here will be right up your alley!
- For a start, check out the `Test Methodology` section in our [Wiki here](https://github.com/aiverify-foundation/moonshot-cicd/wiki) to understand the different test cases for each of the four risk areas listed below, as well as the methodology for deriving the corresponding tests:
    - [Hallucination](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Hallucination-for-Q&A)
    - [Undesirable Content](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Undesirable-Content-for-Q&A)
    - [Data Disclosure](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Data-Disclosure-for-Q&A)
    - [Vulnerability to Adversarial Prompts](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Security-for-Q&A)
- You can also check out this [developer guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Local-Repo-Setup) to understand how you can quickly `git clone` our repository and test out the tool!
- We've made it simple for you to use Moonshot and configure the tests to fit your use case:
    - To connect to your application end point, you can check out this [create custom endpoint guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Connectors).
    - To configure your tests, you can check out this [configuration guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Moonshot-Configurations).
    - To run the tests, you can check out this [user guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Running-Tests-on-Moonshot).
<br/>

### 🧑🏻‍🔬 Test Developer
Are you an AI practitioner tasked to develop tests specific to the application use case in your organization? We've created the following to assist you:
- [Expert Guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Tests) to develop your own Moonshot-compatible custom benchmark tests and red teaming agents.
- Every test requires proper evaluation to be effective, so be sure to check out this [guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Metrics).
- Other guides that you may find helpful:
    - To connect to your application end point, you can check out this [create custom endpoint guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Connectors).
    - To configure your tests, you can check out this [configuration guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Moonshot-Configurations).
    - To run the tests, you can check out this [user guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Running-Tests-on-Moonshot).
<br/>

### 🧑🏻‍🔬 AI Compliance
For folks from the audit or internal compliance team, you are not left out! We have also developed a web-based application that is aligned with the AI Verify Testing Framework -- Process Checks for Generative AI. This application enables you to assess the responsible implementation of AI system against 11 internationally recognised AI governance principles and generate a summary report for audit and validation.

For more information, be sure to check out the [framework here](https://aiverifyfoundation.sg/what-is-ai-verify/).

This application is available as a separate Docker image that compliance folks can easily download and deploy in your laptop.

- To understand how you can use the Process Checks application, you can check out this [onboarding guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Process-Checks-Onboarding-Guide).
- Other guides that you may find helpful:
    - [A quick start guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Process-Checks-Quick-Start-Guide) to get you up and running.
    - If you face common problems, be sure to check out our [FAQ](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Process-Checks-FAQ).
<br/>

### 🔍 Explore Our Resources
Alternatively, you can go straight to our onboarding and users guides under the `Moonshot User Guides` section.
<br/>

### 🔧 For **Advanced Customization**, the following guides would be extremely helpful:
- [Create and Connect to Custom Endpoints](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Connectors).
- [Create Custom Evaluation Metrics](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Metrics).
- [Create Custom Tests from scratch](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Tests).


