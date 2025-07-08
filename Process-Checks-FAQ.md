![image](https://github.com/user-attachments/assets/7fc2f281-3d16-4fe6-8fb3-7c3b79972612)

# Overview
Welcome to our Frequently Asked Questions (FAQ) section! This resource is designed to provide quick and clear answers to common questions about the Process Checks Web App.

Whether you are a new user looking for basic information or an existing user troubleshooting an issue, we’ve compiled the most relevant questions and solutions here to save you time.

If you don’t find what you need, feel free to contact our Support Team at [info@aiverify.sg](mailto:info@aiverify.sg) for further assistance.

# General Questions
### What is the Process Checks tool?
The Process Checks tool is a locally hosted web application that helps AI Application Owners and Internal Compliance Teams assess and document responsible AI practices under the AI Verify Testing Framework for Generative AI. It provides a simple interface to complete process checklists and generate summary reports.

### Who should use this tool?
- **AI Application Owners/Developers** looking to demonstrate and document responsible AI governance practices.
- **Internal Compliance Teams** ensuring responsible AI practices have been implemented.
- **External Auditors** validating clients' implementation of responsible AI practices.

### How can the Testing Framework and Generated Report help my company?
- **Transparency and Trust:** Share reports with stakeholders to demonstrate responsible AI practices.
- **Risk Management:** Identify potential gaps and take corrective actions for international standards alignment.
- **Global Alignment:** Demonstrate compliance with Singapore's AI Verify Testing Framework and international frameworks like US NIST AI RMF and G7 Code of Conduct.
- **Continuous Improvement:** Regularly update validation to align with evolving AI governance regulations.

<br/>

***
# Getting Started
### How do I set up the Process Checks tool?
1. Install Docker Desktop on your machine.
2. Pull the Process Checks image:
```sh
docker pull ghcr.io/aiverify-foundation/process_checks:latest
```

3. Run the container:
```sh
docker run -d -p 8501:8501 -p 8000:8000 -e TZ=Asia/Singapore --name process_checks ghcr.io/aiverify-foundation/process_checks:latest
```

4. Access the web app at `http://localhost:8501`

### Do I need Docker experience to use this tool?
No, you just need to follow the basic Docker commands provided in the onboarding guide. The tool runs entirely in your web browser once the Docker container is running.
<br/>

### What information do I need to provide when starting?
You must provide:
- **Company Name** (appears in the summary report)
- **Application Name** (appears in the summary report)
- **Application Description** (brief description including purpose, key features, and context)
- **Workspace Name** (unique identifier for your session)

<br/>

***
# Using the Process Checks
### What does the process checklist include?
The checklist covers 11 principles under the AI Verify Testing Framework with a total of 104 questions. Each process requires you to indicate:
- **Yes:** If the process has been implemented.
- **No:** If the process is not implemented (elaborate on reasons).
- **Not Applicable:** If the process doesn't apply to your application (elaborate on reasons).

### How do I navigate through the checklist?
- Option 1: Use the left panel to navigate between the 11 principles. You can jump to any specific principle.
- Option 2: Use the “Next Principle” and “Previous Principle” buttons.
- The progress bar at the top tracks overall completion.
- Each completed principle shows a green check ✅.
- You must complete all 104 questions before proceeding to report generation.

### Is my progress automatically saved?
Yes, the tool has an auto-save feature that saves your progress automatically, even if you accidentally close your browser.
<br/>

### Can I import/export my progress?
Yes, you can:
- **Import from Excel:** Upload an existing Excel version of the process checklist
- **Export as Excel:** Download your current progress and responses into Excel

### Can I update my application details after starting?
Yes, you can update your Application Name and Application Description while completing the process checks.
<br/>

### Do I need to upload technical test results?
No, uploading technical test results is entirely optional. You can still generate your summary report without them.
<br/>

### What technical test results are supported?
Currently, only technical test results from Project Moonshot are supported:
- [Moonshot CICD](https://github.com/aiverify-foundation/moonshot-cicd)
- [Moonshot v0.6.4 and above](https://github.com/aiverify-foundation/moonshot)

### How do I generate the summary report?
1. Complete all 104 questions in the process checklist.
2. Navigate to the **"Generate Report"** step.
3. Click **"Generate Report"** to create a preview.
4. Click **"Download Report"** to download the PDF.

### Where can I view my technical test results in the summary report?
You can view your technical test results under the **Safety** principle in the summary report.
<br/>

### How do I start a new process check?
From the homepage, click **"Start New Process Checks"** to begin a fresh assessment.

<br/>

***
# Technical Issues
### How do I update to the latest version?
> [!IMPORTANT]
> Data persistence is not currently supported, so you must manually backup and restore.

1. Backup sessions:
```sh
docker cp process_checks:/app/sessions ./process_checks_backup
```

2. Remove old container:
```sh
docker stop process_checks && docker rm process_checks
```

3. Pull latest image:
```sh
docker pull ghcr.io/aiverify-foundation/process_checks:latest
```

4. Run new container with the same docker run command:
```sh
docker run -d -p 8501:8501 -p 8000:8000 -e TZ=Asia/Singapore --name process_checks ghcr.io/aiverify-foundation/process_checks:latest
```

5. Restore sessions:
```sh
docker cp ./process_checks_backup process_checks:/app/sessions
```

### What if I can’t access the web app?
- Ensure Docker is running
- Check that the container is running:
```sh
docker ps
```

- Verify you're accessing the correct URL: `http://localhost:8501`
- If you used a different port in the docker run command, update the URL accordingly

### Can I use a different port?
Yes, you can map to a different local port by changing the first port number in the docker run command. For example, use `-p 9000:8501` and access via `http://localhost:9000`.
<br/>

### What if Docker fails to pull the image due to network restrictions?
- Verify internet connectivity and proxy settings.
- Check if your organization blocks access to `ghcr.io` (GitHub Container Registry).
- Contact your IT team to whitelist the registry if blocked.
- Consider using a private registry mirror if available in your organization.

<br/>

***
# Framework Alignment
### Which international frameworks does this align with?
The AI Verify Testing Framework aligns with:
- US NIST AI Risk Management Framework - Generative AI Profile
- G7 Hiroshima Process Code of Conduct
- ISO 42001

### How do I know if a process maps to international frameworks?
Processes that map to other international frameworks will have visual indicators displayed in the checklist.

### How often should I update my process checks?
Regular updates are recommended to ensure ongoing alignment with evolving AI governance regulations and as your application develops.

### Why are some processes in the process checks not in sequence or seem like they are missing (e.g., Fairness started with 7.2 instead of 7.1)
The AI Verify Testing Framework for Generative AI is a subset of a larger AI Verify Testing Framework that includes both Generative AI and traditional AI. The processes available in this tool are meant for Generative AI, therefore, the processes for traditional AI are excluded.