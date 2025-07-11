![image](https://github.com/user-attachments/assets/d8270760-efb8-40e8-89e3-7b741cd892c3)

# Overview
This tool helps you assess and document the responsible AI practices you have implemented in deploying your Generative AI application, and generates a summary report. The tool is based on the [AI Verify Testing Framework](https://aiverifyfoundation.sg/what-is-ai-verify/) with a focus on Generative AI.

### Who should use this tool?
a. **AI Application Owners/Developers** looking to demonstrate and document responsible AI governance practices. 
b. **Internal Compliance Teams** looking to ensure responsible AI practices have been implemented.
c. **External Auditors** looking to validate your clients' implementation of responsible AI practices

<br/>

***
# Installation - Steps to run Process Checks locally with Docker
1. **Set up Docker**. Download Docker Desktop based on your device OS and install. Refer to https://docs.docker.com/get-started/get-docker/ on how to set up Docker Desktop on your local machine. You may skip this step if you already have Docker on your machine.

![image](https://github.com/user-attachments/assets/287779a8-4761-4124-a4aa-0bc9972fd7ef)
<br/><br/>

- For Windows user

<img width="798" height="240" alt="image" src="https://github.com/user-attachments/assets/75073c71-c725-4164-a70c-78df91156804" />
<br/><br/>

- For Apple users

<img width="592" height="174" alt="image" src="https://github.com/user-attachments/assets/4aecea1a-d1ac-4a8b-9840-d5926477cda2" />
<br/><br/>

- Under Downloads, double-click on the application to install

<img width="276" height="52" alt="image" src="https://github.com/user-attachments/assets/0b2a1795-a753-4912-bb6c-31ab082763d7" />
<br/><br/>

- Click Yes when prompted.
- Wait for the Docker application to be installed and open the application
<br/>

2. **Pull the Process Checks image**. Open Terminal / Command Prompt and enter the following command:
```sh
docker pull ghcr.io/aiverify-foundation/process_checks:latest
```
- Press Enter
<br/>

3. **Run the Docker Container**. Once the image is successfully pulled, you can create and run a container using the docker run command:
```sh
docker run -d -p 8501:8501 -p 8000:8000 -e TZ=Asia/Singapore --name process_checks ghcr.io/aiverify-foundation/process_checks:latest
```
- Press Enter

> [!IMPORTANT]
> To set your preferred time zone, visit the [List of TZ Database Time Zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) and look up the region or city that matches your location. For example:
> - To use US Eastern Time, search for "New York" in this list and use the corresponding time zone identifier.
> - Change the command from
> ```sh
> docker run -d -p 8501:8501 -p 8000:8000 -e TZ=Asia/Singapore --name process_checks ghcr.io/aiverify-foundation/process_checks:latest
> ```
> to
> ```sh
> docker run -d -p 8501:8501 -p 8000:8000 -e TZ=America/New_York --name process_checks ghcr.io/aiverify-foundation/process_checks:latest
<br/>

4. **Access the Process Checks Web App**. Once the container is running, open your web browser and navigate to the following address: http://localhost:8501
    - If you mapped a different local port in the docker run command, replace `8501` with that port number.
    - If you see the homepage of the **Process Checks Web App**, it means you have successfully pulled the Process Checks Docker Image and spun up a local instance of the **Process Checks Web App**.

![image](https://github.com/user-attachments/assets/ba4f1eb7-c80e-4d50-bdcb-0ce03da0cd34)
<p align="center">Homepage</p>

<br/>

### How to Update to the Latest Version of the Tool?
We currently do not support data persistence. As such, if you want to continue your sessions in the latest version of the Process Checks Web App when there is a new version release, you have to back up and restore your data manually.

1. **Backup your sessions**. Open Terminal / Command Prompt and enter the following command to backup on your local machine:
```sh
docker cp process_checks:/app/sessions ./process_checks_backup
```

2. **_(Optional)_ Remove the old Docker Container**. This step is optional, but recommended to prevent port conflicts. To remove, enter the following command into the Terminal / Command Prompt:
```sh
docker stop process_checks && docker rm process_checks
```

3. **Pull the latest Process Checks image**. Enter the following command:
```sh
docker pull ghcr.io/aiverify-foundation/process_checks:latest
```

4. **Run a new Docker Container**. Once the latest image is successfully pulled, you can create and run a new container using the `docker run` command:
```sh
docker run -d -p 8501:8501 -p 8000:8000 -e TZ=Asia/Singapore --name process_checks ghcr.io/aiverify-foundation/process_checks:dev_main
```

5. **Restore your sessions**. You can now restore the sessions you’ve backed up by entering the following command:
```sh
docker cp ./process_checks_backup process_checks:/app/sessions
```

6. **Access the Process Checks Web App**. Once you have restored your sessions, open your web browser and navigate to the following address:
    - `http://localhost:8501`
    - You should be able to return to your previous sessions while using the latest version of the web app.

<br/>

***
# Troubleshooting for Installation

**1. What if Docker fails to pull the image due to network restrictions?**
You can try to troubleshoot through the following steps:
- Verify internet connectivity and proxy settings.
- Check if your organization blocks access to ghcr.io (GitHub Container Registry).
- Contact your IT team to whitelist the registry if blocked.
- Consider using a private registry mirror if available in your organization.

**2. What if I cannot access the web app?**
- Ensure Docker is running
- Check that the container is running:
```sh
docker ps
```

- Verify you're accessing the correct URL: http://localhost:8501
- If you used a different port in the docker run command, update the URL accordingly

**3. Can I use a different port?**
Yes, you can map to a different local port by changing the first port number in the docker run command. For example, use `-p 9000:8501` and access via `http://localhost:9000`.

<br/>

***
# New User - How to Use the Tool?

![image](https://github.com/user-attachments/assets/b598a661-701d-4fd7-a0fa-83a5ad8dcb14)
<p align="center">Process Checks Web App Homepage</p>
<br/>

- As a new user, you can get started by clicking on the “Start New Process Checks” button.
<br/>

## 1. Welcome Page
![image](https://github.com/user-attachments/assets/efb9ccb5-1b68-4cd0-adce-59896d4bd059)
<p align="center">Welcome Page</p>
<br/>

- This Welcome Page will give you an overview of the tool.
<br/>

## 2. Getting Started
- This page explains AI Verify Testing Framework and how the process checklist should be completed.

<div align="center">

![image](https://github.com/user-attachments/assets/b32f11ba-480a-4d42-a3a6-6c6d31ab6545)

</div>

- Each item in the checklist consists of:
    - **Outcome:** The desired outcomes to achieve for each principle.
    - **Process:** Steps to achieve the desired outcome.
    - **Evidence:** Documentary evidence; quantitative and qualitative parameters that validate the process.
    - **Implemented:** For each process, indicate if you have completed the process checks by selecting either Yes, No or N/A.
    - **Elaboration:** Provide an elaboration for your implementation where possible.

![image](https://github.com/user-attachments/assets/cd538276-528e-49f0-a8d0-81ef87df5c0c)

<br/>

- Click on the "Next" button at the bottom right of the page to see this pop-up:

<div align="center">

![image](https://github.com/user-attachments/assets/591eb272-2a15-46bf-9885-c2fe6449ddf5)

</div>

- Provide your Workspace Details. **_All fields are mandatory_**. If you do not fill up all the fields, you will not be able to proceed.
- By clicking on the “Continue” button, you will reach the third step – “Complete Process Checks”.
<br/>

## 3. Complete Process Checks
![image](https://github.com/user-attachments/assets/d64204d3-1a0c-4041-8f4a-257a732a4634)

- An auto-save feature is built-in to ensure your progress is saved automatically, even if the browser is accidentally closed mid-way.
- **Export as Excel:** If you prefer to complete the process checks on an Excel, you may use the "Export" button to export the current session into an Excel file and work on it offline.
- **Import from Excel:** Once you have completed the process checks offline using the Excel file mentioned above, you can import the file here to auto-populate the responses and generate a report.

>[!IMPORTANT]
> Importing an excel file will override your current session’s progress and responses. To avoid loss of work, we recommend exporting your latest work to a new excel file before proceeding with the import

![image](https://github.com/user-attachments/assets/12855455-32a0-41e0-8242-6cd18c0ab231)
<p align="center">Process Checklist with 11 principles</p>
<br/>

1. The progress bar at the top tracks your progress as you complete the process checklist. You must complete all 104 questions before you proceed to the next step.
2. The left panel also tracks your progress within each of the 11 principles in the process checklist. Once all the processes in each principle have been filled, the principle will display a green check ✅. You can also use this panel to jump to different principles.
3. The Yes/No/NA radio buttons are how you fill in this checklist. For each process under each of the 11 principles, you are required to indicate the following:
    - Yes: If the process has been implemented.
    - No: If the process is not implemented.
    - Not Applicable: If the process does not apply to your application.

4. For all questions, we recommend providing some reasons or evidence to demonstrate that the assessment is a deliberate and considered one.
5. To further help you navigate the different principles, click on the “Next Principle” and/or “Previous Principle” buttons to do so.
6. You can click on the “Home” button to return to the Homepage.
7. The "Next” button to navigate to the next step is clickable only after you have completed the entire process checklist. Clicking on the “Back” button will return you to the “Getting Started” page. If this was selected unintentionally, rest assured that your progress has been saved automatically.
> [!TIP]
> To navigate between the 11 principles, please click on the specific principle on the left panel or use the “Next/Previous Principle” button. The “Next” button is to navigate to the next step (clickable when you have completed the entire process checklist).

8. Processes that are mapped to other international frameworks will have visual indicators.
9. When all 104 questions in the process checklist are completed, click on the "Next" button at the bottom right of the page to reach the next step -- "Upload Technical Test Results".
<br/>

## 4. Upload Technical Test Results _(Optional)_
![image](https://github.com/user-attachments/assets/09b20216-5633-4c7a-a89b-a11b49a7c02b)
<p align="center">The technical test result is optional</p>
<br/>

- This step is entirely optional. You will still be able to generate your summary report without uploading any technical test results.
- Currently, only technical test results from Project Moonshot are supported:
    - Moonshot
    - Moonshot CICD
- To go to the final step, click on the “Next” button at the bottom right of the page.
<br/>

## 5. Generate Report
![image](https://github.com/user-attachments/assets/09c35416-c249-4c9d-ba2f-16bb83df4a8b)
<p align="center">Generate your Summary Report</p>
<br/>

- Before generating the report, you can still update information about the company/applications. To update the information (i.e., company/application name and application description), click on the edit button located at the top right corner.
- The final step is to generate a Summary Report:
    - First, click on “Generate Report” to generate a preview of your Summary Report.
    - Next, click on the “Download Report” button at the bottom of the viewer to download a PDF copy of your Summary Report.

![image](https://github.com/user-attachments/assets/92a372bd-ed4a-4f27-acc4-2442c886e14c)
<p align="center">A preview of your Summary Report</p>
<br/>

- Lastly, you can click on the **“Home”** button to return to the Homepage and start a new process check.

<br/>

***
# Returning User - Continue Where You Left Off 

![image](https://github.com/user-attachments/assets/bb1d2199-84ed-440d-80cb-bfc6dc437c21)
<p align="center">Process Checks Web App Homepage</p>
<br/>

- As a returning user, you can continue your progress by selecting the “Continue Where You Left Off” button.
- There will be a pop-up requesting that you select your previous workspace.

![image](https://github.com/user-attachments/assets/d183f8c3-7269-4a78-a91a-901d1f6aa325)
<p align="center">Select the workspace where you want to continue your progress in</p>
<br/>

- Clicking the “Resume” button will take you directly to the “Complete Process Checks” page.
- Your saved progress will be displayed, and you can continue to complete your process checklist.

<br/>

***
# Frequently Asked Questions
Welcome to our Frequently Asked Questions (FAQ) section! This resource offers quick answers to common questions regarding the tool. If your questions are not addressed here, please contact [info@aiverify.sg](mailto:info@aiverify.sg) for further assistance.

**1. Why are some processes in the process checks not in sequence or appear to be missing (e.g., Fairness started with 7.2 instead of 7.1)?**

The AI Verify Testing Framework contains questions for both Traditional AI and Generative AI. The questions in this tool only covers Generative AI questions.
<br/><br/>

**2. Can I update my application details after starting?**

Yes, you can update your Application Name and Application Description in Step 3 (Complete Process Checks) and Step 5 (Generate Report).
<br/><br/>

**3. Where can I view the technical test results in the Summary Report?**

You can view your technical test results under the Safety principle in the summary report.
<br/><br/>

**4. How do I generate summary reports for multiple applications / workspaces while keeping my responses fixed for selected Principle(s)?**

You can export your existing responses using the “Export as Excel” function, make the necessary changes to your answers offline, and use the “Import from Excel” feature to auto-populate the process checks. By doing so, you do not need to fill-up questions where your responses remain the same.
