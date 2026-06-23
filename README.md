# 🚀 Docker + LocalStack AWS Simulation

![Project Banner](Snapshots/Docker%20+%20LocalStack%20AWS%20Simulation.png)  
*Project banner showcasing the simulation environment.*

---

## 📖 Overview
This project demonstrates how to safely **simulate AWS services locally** using Docker and LocalStack.  
It highlights **DevOps readiness, cloud security awareness, and cost‑free AWS experimentation**.

---

## 📑 Table of Contents
<<<<<<< HEAD
- [Setup Instructions](#-setup-instructions)
- [Demo Workflow](#-demo-workflow)
  - [Docker Setup](#-docker-setup)
  - [S3 Simulation](#-s3-simulation)
  - [DynamoDB Simulation](#-dynamodb-simulation)
  - [Lambda Simulation](#-lambda-simulation)
- [Snapshots Gallery](#-snapshots-gallery)
- [Notes](#-notes)
- [Next Steps](#-next-steps)
=======
- [Setup Instructions](#-setup-instructions)  
- [Demo Workflow](#-demo-workflow)  
  - [Docker Setup](#-docker-setup)  
  - [S3 Simulation](#-s3-simulation)  
  - [DynamoDB Simulation](#-dynamodb-simulation)  
  - [Lambda Simulation](#-lambda-simulation)  
- [Snapshots Gallery](#-snapshots-gallery)  
- [Notes](#-notes)  
- [Next Steps](#-next-steps)  
>>>>>>> 120ac531824b9afdd10cd4a1d27ffbf9f3fe7685

---

## ⚙️ Setup Instructions

<<<<<<< HEAD
1. **Clone Repo**
=======
1. **Clone Repository**
>>>>>>> 120ac531824b9afdd10cd4a1d27ffbf9f3fe7685
```bash
git clone https://github.com/Revaun/Docker-LocalStack-AWS-Simulation.git docker-localstack-demo
cd docker-localstack-demo

<<<<<<< HEAD

2. Pull LocalStack Image
=======
---

2. **Pull LocalStack Image**
>>>>>>> 120ac531824b9afdd10cd4a1d27ffbf9f3fe7685

docker pull localstack/localstack


<<<<<<< HEAD
3. Run LocalStack Container
=======
3. **Run LocalStack Container**
>>>>>>> 120ac531824b9afdd10cd4a1d27ffbf9f3fe7685

docker run -d -p 4566:4566 -p 4571:4571 localstack/localstack


<<<<<<< HEAD
4. Configure AWS CLI Profile

aws configure --profile localstack


Use dummy credentials (test / test).
=======
4. **Configure AWS CLI Profile**

aws configure --profile localstack

Use dummy credentials (e.g., `test / test`).
>>>>>>> 120ac531824b9afdd10cd4a1d27ffbf9f3fe7685

---


## 🔄 Demo Workflow

### 🐳 Docker Setup
![Docker Container Running](Snapshots/docker-container-running.png)  
*Docker container successfully running LocalStack.*

---

### 📦 S3 Simulation
![S3 File Upload](Snapshots/s3-file-upload.png)  
<<<<<<< HEAD
*File uploaded to simulated S3 bucket.*  
![Hello LocalStack File](Snapshots/Hello%20LocalStack%20file.PNG)  
*Verification of uploaded file content.*
=======
*File uploaded to S3 bucket.*

![Hello LocalStack File](Snapshots/Hello%20LocalStack%20file.PNG)  
*Contents of uploaded file displayed.*
>>>>>>> 120ac531824b9afdd10cd4a1d27ffbf9f3fe7685

---

### 🗄️ DynamoDB Simulation
![DynamoDB Table Created](Snapshots/dynamodb-table-created.png)  
<<<<<<< HEAD
*New DynamoDB table created in LocalStack.*  
![DynamoDB Demo Table](Snapshots/DynamoDB%20DemoTable.PNG)  
*Demo table structure displayed.*  
![Item Inserted](Snapshots/dynamodb-item-inserted.png)  
*Item successfully inserted into DynamoDB table.*
=======
*New DynamoDB table created.*

![DynamoDB Demo Table](Snapshots/DynamoDB%20DemoTable.PNG)  
*Demo table structure overview.*

![Item Inserted](Snapshots/dynamodb-item-inserted.png)  
*Item successfully inserted into table.*
>>>>>>> 120ac531824b9afdd10cd4a1d27ffbf9f3fe7685

---

### ⚡ Lambda Simulation
![Lambda Function Code](Snapshots/lambda-function-code.png)  
<<<<<<< HEAD
*Lambda function code prepared for deployment.*  
![Lambda Invoked Success](Snapshots/lambda-invoked-success.png)  
*Lambda function invoked successfully with expected output.*

---

## 📸 Snapshots Gallery
All proof images are stored in the `Snapshots` folder and displayed above for transparency.

---

## 📝 Notes
- **Safe Simulation**: No real AWS keys or billing charges.  
- **DevOps Ready**: Docker + LocalStack integration.  
- **Security Hygiene**: Dummy credentials clearly documented.  
- **Proof Driven**: Snapshot evidence of each step for transparency.  
- **Windows Quirk**: Ensure `lambda_function.py` is at the root of the zip to avoid “null bytes” errors.

---

## 🚀 Next Steps
- Extend demo to simulate other AWS services (CloudWatch, IAM).  
- Add CI/CD pipeline integration with LocalStack for automated testing.  
- Showcase snapshots and README polish across all demos.
=======
*Lambda function code sample.*

![Lambda Invoked Success](Snapshots/lambda-invoked-success.png)  
*Lambda function invoked successfully.*

---

## 📸 Snapshots Gallery

All proof images are stored in the `Snapshots` folder:

- **Banner:** Docker + LocalStack AWS Simulation.png  
- **Docker:** docker-container-running.png  
- **S3:** s3-file-upload.png, Hello LocalStack file.PNG  
- **DynamoDB:** dynamodb-table-created.png, DynamoDB DemoTable.PNG, dynamodb-item-inserted.png  
- **Lambda:** lambda-function-code.png, lambda-invoked-success.png  

---

## 📝 Notes

- **Safe Simulation:** No real AWS keys or billing charges.  
- **DevOps Ready:** Docker + LocalStack integration.  
- **Security Hygiene:** Dummy credentials clearly documented.  
- **Proof Driven:** Snapshot evidence of each step for transparency.  
- **Windows Quirk:** Ensure `lambda_function.py` is at the root of the zip to avoid “null bytes” errors.  

---

## 🚀 Next Steps

- Extend demo to simulate other AWS services (CloudWatch, IAM).  
- Add CI/CD pipeline integration with LocalStack for automated testing.  
- Showcase snapshots and README polish across all demos.  
>>>>>>> 120ac531824b9afdd10cd4a1d27ffbf9f3fe7685
