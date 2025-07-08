![image](https://github.com/user-attachments/assets/d8270760-efb8-40e8-89e3-7b741cd892c3)

# Introduction to AI Verify Testing Framework for Generative AI - Process Checks
Welcome to the User Onboarding Guide for downloading and setting up the Process Checks tool under the AI Verify Testing Framework for Generative AI.

This tool helps you assess and document the responsible AI practices that you have implemented in deploying your Generative AI application and generate a summary report.

# How can the Testing Framework and the Generated Report help companies?
- **Transparency and Trust**: Share the report with your stakeholders to demonstrate responsible AI practices and build trust in your applications.
- **Risk Management**: Identify potential gaps and take corrective actions to ensure alignment with international standards.
- **Global Alignment**: Demonstrate alignment with Singapore’s AI Verify Testing Framework and other international frameworks like the US NIST AI Risk Management Framework - Generative AI Profile, and the G7 Code of Conduct.
- **Continuous Improvement**: Regularly update your validation to ensure ongoing alignment with evolving AI governance regulations.

# Who should use this tool?
- **AI Application Owners/Developers** looking to demonstrate and document responsible AI governance practices. 
- **Internal Compliance Teams** looking to ensure responsible AI practices have been implemented.
- **External Auditors** looking to validate your clients' implementation of responsible AI practices

<br/>

***
# Steps to run Process Checks locally with Docker
1. **Set up Docker**. You may skip this step if you already have Docker on your machine.
    - Refer to this [guide](https://docs.docker.com/get-started/get-docker/) on how to set up Docker Desktop on your local machine.
![image](https://github.com/user-attachments/assets/db42dc61-6ea5-407f-affd-a2cc2484e210)

    - Download Docker Desktop based on your device OS and install
![image](https://github.com/user-attachments/assets/f190671f-2b2a-41f7-bc30-f6a934017131)

2. **Pull the Process Checks image**. Open Terminal / Command Prompt and enter the following command:****
```sh
docker pull ghcr.io/aiverify-foundation/process_checks:latest
```

3. **Run the Docker Container**. Once the image is successfully pulled, you can create and run a container using the docker run command:
```sh
docker run -d -p 8501:8501 -p 8000:8000 -e TZ=Asia/Singapore --name process_checks ghcr.io/aiverify-foundation/process_checks:latest
```

4. **Access the Process Checks Web App**. Once the container is running, open your web browser and navigate to the following address:
    - `http://localhost:8501`
    - If you mapped a different local port in the docker run command, replace `8501` with that port number.
    - You should see the homepage of the **Process Checks Web App**:
![image](https://github.com/user-attachments/assets/ba4f1eb7-c80e-4d50-bdcb-0ce03da0cd34)
<p align="center">Homepage</p>
<br/>

**Congratulations!** You have successfully pulled the Process Checks Docker image and spun up a local instance of the **Process Checks Web App**. You can now interact with the application in your web browser.

<br/>

***
# How to Update to the Latest Image:
We currently do not support data persistence. As such, if you want to continue your sessions in the latest version of the Process Checks Web App upon release, you have to back up and restore your data manually.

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

4. **Run a new Docker Container**. Once the latest image is successfully pulled, you can create and run a new container using the docker run command:
```sh
docker run -d -p 8501:8501 -p 8000:8000 -e TZ=Asia/Singapore --name process_checks ghcr.io/aiverify-foundation/process_checks:dev_main
```

5. **Restore your sessions**. You can not restore the sessions you’ve backed up by entering the following command:
```sh
docker cp ./process_checks_backup process_checks:/app/sessions
```

6. **Access the Process Checks Web App**. Once you have restored your sessions, open your web browser and navigate to the following address:
    - `http://localhost:8501`
    - You should be able to return to your previous sessions while using the latest version of the web app.
<br/>

**Congratulations!** You have successfully updated to the latest version of the **Process Checks Web App**. You can now interact with the application in your web browser.

<br/>

***
# Troubleshooting

### What if Docker fails to pull the image due to network restrictions?
- Verify internet connectivity and proxy settings.
- Check if your organization blocks access to ghcr.io (GitHub Container Registry).
- Contact your IT team to whitelist the registry if blocked.
- Consider using a private registry mirror if available in your organization. 
