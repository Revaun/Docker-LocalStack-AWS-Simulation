# 🚀 Docker + LocalStack AWS Simulation

![Project Banner](Snapshots/Docker%20+%20LocalStack%20AWS%20Simulation.png)

---

## 📖 Overview
This project demonstrates how to safely **simulate AWS services locally** using Docker and LocalStack.  
It highlights **DevOps readiness, cloud security awareness, and cost‑free AWS experimentation**.

---

📑 Table of Contents

    Setup Instructions

    Demo Workflow

        Docker Setup

        S3 Simulation

        DynamoDB Simulation

        Lambda Simulation

    Snapshots Gallery

    Notes

    Next Steps

---

⚙️ Setup Instructions
1. Clone Repo
bash

git clone https://github.com/Revaun/Docker-LocalStack-AWS-Simulation.git
cd docker-localstack-demo

2. Pull LocalStack Image
powershell

docker pull localstack/localstack

3. Run LocalStack Container
powershell

docker run -d -p 4566:4566 -p 4571:4571 localstack/localstack

4. Configure AWS CLI Profile
powershell

aws configure --profile localstack

Use dummy credentials (test / test).

---


## 🔄 Demo Workflow

### 🐳 Docker Setup
![Docker Container Running](Snapshots/docker-container-running.png)

---

### 📦 S3 Simulation
![S3 File Upload](Snapshots/s3-file-upload.png)  
![Hello LocalStack File](Snapshots/Hello%20LocalStack%20file.PNG)

---

### 🗄️ DynamoDB Simulation
![DynamoDB Table Created](Snapshots/dynamodb-table-created.png)  
![DynamoDB Demo Table](Snapshots/DynamoDB%20DemoTable.PNG)  
![Item Inserted](Snapshots/dynamodb-item-inserted.png)

---

### ⚡ Lambda Simulation
![Lambda Function Code](Snapshots/lambda-function-code.png)  
![Lambda Invoked Success](Snapshots/lambda-invoked-success.png)

📸 Snapshots Gallery

All proof images are stored in the Snapshots folder:

    Banner: Docker + LocalStack AWS Simulation.png

    Docker: docker-container-running.png

    S3: s3-file-upload.png, Hello LocalStack file.PNG

    DynamoDB: DynamoDB DemoTable.PNG, dynamodb-table-created.png, dynamodb-item-inserted.png

    Lambda: lambda-function-code.png, lambda-invoked-success.png

📝 Notes

    Safe Simulation: No real AWS keys or billing charges.

    DevOps Ready: Docker + LocalStack integration.

    Security Hygiene: Dummy credentials clearly documented.

    Proof Driven: Snapshot evidence of each step for transparency.

    Windows Quirk: Ensure lambda_function.py is at the root of the zip to avoid “null bytes” errors.

🚀 Next Steps

    Extend demo to simulate other AWS services (CloudWatch, IAM).

    Add CI/CD pipeline integration with LocalStack for automated testing.

    Showcase's snapshots and README polish across all demos.
