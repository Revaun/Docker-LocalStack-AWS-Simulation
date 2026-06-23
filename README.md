# 🚀 Docker + LocalStack AWS Simulation

📖 **Overview**  
This project demonstrates how to safely simulate AWS services locally using Docker and LocalStack.  
It highlights DevOps readiness, cloud security awareness, and cost‑free AWS experimentation.

---

## ⚙️ Setup Instructions

1. Clone Repository  
   git clone https://github.com/Revaun/Docker-LocalStack-AWS-Simulation.git docker-localstack-demo  
   cd docker-localstack-demo  

2. Pull LocalStack Image  
   docker pull localstack/localstack  

3. Run LocalStack Container  
   docker run -d -p 4566:4566 -p 4571:4571 localstack/localstack  

4. Configure AWS CLI Profile  
   aws configure --profile localstack  
   (Use dummy credentials like `test/test`)

---

## 🔄 Demo Workflow

🐳 **Docker Setup**  
Snapshots/docker-container-running.png → Docker container successfully running LocalStack.

📦 **S3 Simulation**  
Snapshots/s3-file-upload.png → File uploaded to simulated S3 bucket.  
Snapshots/Hello LocalStack file.PNG → Verification of uploaded file content.

🗄️ **DynamoDB Simulation**  
Snapshots/dynamodb-table-created.png → New DynamoDB table created in LocalStack.  
Snapshots/DynamoDB DemoTable.PNG → Demo table structure displayed.  
Snapshots/dynamodb-item-inserted.png → Item successfully inserted into DynamoDB table.

⚡ **Lambda Simulation**  
Snapshots/lambda-function-code.png → Lambda function code prepared for deployment.  
Snapshots/lambda-invoked-success.png → Lambda function invoked successfully with expected output.

---

## 📸 Snapshots Gallery
All proof images are stored in the `Snapshots` folder and referenced above.

---

## 📝 Notes
- Safe Simulation: No real AWS keys or billing charges.  
- DevOps Ready: Docker + LocalStack integration.  
- Security Hygiene: Dummy credentials clearly documented.  
- Proof Driven: Snapshot evidence of each step for transparency.  
- Windows Quirk: Ensure `lambda_function.py` is at the root of the zip to avoid “null bytes” errors.

---

## 🚀 Next Steps
- Extend demo to simulate other AWS services (CloudWatch, IAM).  
- Add CI/CD pipeline integration with LocalStack for automated testing.  
- Showcase snapshots and README polish across all demos.
