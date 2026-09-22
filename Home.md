![image](https://github.com/user-attachments/assets/ed578918-e26a-4ad6-9d33-307712127ce5)

<br/>

# WELCOME TO PROJECT MOONSHOT'S WIKI
Your comprehensive resource for deploying, customizing, and scaling AI safety testing for LLM-based applications.

Whether you’re a application owner, compliance professional, CI/CD developer or test developer, these guides will help you harness Moonshot’s full potential—from seamless pipeline integration to creating custom tests tailored to your use case.

# 🚀 Get Started with Moonshot
Before jumping straight into the technical guides, below are some user personas Moonshot will be helpful towards. Do take a moment to consider which user persona you belong to.

## What is your User Persona?

### 📲 Application Owner
As an Application Owner, ensuring the safety of your LLM-based AI applications for your users is important as it carries real reputational and even financial risks. However, developing the right safety tests for your application can be expensive -- and executing them incorrectly can mislead your decision-making.

**AI Verify Evals Toolkit** solves these problems by offering:
- A list of benchmark tests that are curated by IMDA in Singapore, including two benchmarks that are Singapore-specific.
- An easy-to-follow workflow that offers UX with an emphasis in high-trustworthy results, including selecting sample size based on statistical requirements, and overriding mistakes by auto-evaluator.

- Follow our [installation guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/AI-Verify-Evals-Toolkit-Installation-Guide)  and [user guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/AI-Verify-Evals-Toolkit-User-Guide) to get started.

<br/>

### 🧑🏻‍🔬 AI Governance and Compliance
For governance, audit or internal compliance officers, we provide a web-based application that is aligned with the AI Verify Testing Framework -- AI Verify Process Checks for Generative AI. This application enables you to assess the responsible implementation of AI systems against 11 internationally recognized AI governance principles, and generate a summary report for audit and validation.

This application is available as a separate Docker image that compliance folks can easily download and deploy in your laptop.

- To understand how you can use the Process Checks application, you can check out this [onboarding guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Process-Checks-Onboarding-Guide).
- Alternatively, you can download the [Quick Start Guide here](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Process-Checks-Quick-Start-Guide) to get yourself up and running.
- For more information on AI Verify Testing Framework, be sure to check out the [framework here](https://aiverifyfoundation.sg/what-is-ai-verify/).
<br/>

### 🤖 CI/CD Developer
If you are a CI/CD developer tasked to run safety tests on your LLM-based AI applications as part of your CI/CD workflow before production, you can use the legacy Moonshot CI/CD.
- Check out this [deployment guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Onboarding-Guide-for-CI-CD-Deployment) to understand how you can easily deploy Moonshot in any CI/CD pipelines.
- For organizations using **_AWS CodeBuild_**, you can check out this [guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Onboarding-Guide-for-AWS-CodeBuild-Deployment) instead.
    - If you are interested to contribute guides for other CI/CD platforms, kindly contact our Support Team at [info@aiverify.sg](mailto:info@aiverify.sg).
- There will be certain configurations required to operationalize Moonshot in your pipeline, so be sure to check out the [configuration guide here](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Moonshot-Configurations) and [user guide to run Moonshot test](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Running-Moonshot-Tests).
<br/>


### 🧑🏻‍🔬 Test Developer
Are you an AI practitioner tasked to develop tests specific to the application use case in your organization? We've created the following to assist you:
- [Expert Guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Tests) to develop your own Moonshot-compatible custom benchmark tests and red teaming agents.
- Every test requires proper evaluation to be effective, so be sure to check out this [guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Evaluation-Metrics).
- Other guides that you may find helpful:
    - To connect to your application end point, you can check out this [create custom endpoint guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Connectors).
    - To configure your tests, you can check out this [configuration guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Moonshot-Configurations).
    - To run the tests, you can check out this [user guide](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Running-Moonshot-Tests).
<br/>


### 🔍 Explore Our Resources
Alternatively, you can go straight to our onboarding and users guides under the `Moonshot User Guides` section.
<br/>

### 🔧 For **Advanced Customization**, the following guides would be extremely helpful:
- [Create and Connect to Custom Endpoints](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Connectors).
- [Create Custom Evaluation Metrics](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Evaluation-Metrics).
- [Create Custom Tests from scratch](https://github.com/aiverify-foundation/moonshot-cicd/wiki/Create-Custom-Moonshot-Tests).


