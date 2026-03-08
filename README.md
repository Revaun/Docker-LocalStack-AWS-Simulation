Docker + LocalStack AWS Simulation

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
A visual overview of the project: Docker-powered AWS simulation with LocalStack. Highlights S3, DynamoDB, and Lambda integration.
Overview

This project demonstrates how to safely simulate AWS services locally using Docker and LocalStack.
It highlights DevOps readiness, cloud security awareness, and cost‑free AWS experimentation.

Setup Instructions

1. Clone Repo

git clone <your-repo-url>
cd docker-localstack-demo


2. Pull LocalStack Image

docker pull localstack/localstack


3. Run LocalStack Container

docker run -d -p 4566:4566 -p 4571:4571 localstack/localstack


4. Configure AWS CLI Profile

aws configure --profile localstack


Use dummy credentials (test / test).


Demo Workflow

S3 Simulation

Create Bucket

aws --endpoint-url=http://localhost:4566 s3 mb s3://local-demo-bucket --profile localstack


Upload File

echo "Hello LocalStack" > test.txt
aws --endpoint-url=http://localhost:4566 s3 cp test.txt s3://local-demo-bucket --profile localstack


List Bucket Contents
aws --endpoint-url=http://localhost:4566 s3 ls s3://local-demo-bucket --profile localstack


DynamoDB Simulation

Create Table  
[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
DynamoDB table created in LocalStack.

Verify Table Structure  
[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
DynamoDB table structure verified.

Insert Item  
[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
Item inserted into LocalStack DynamoDB table.

Lambda Simulation

Create Python Handler  
lambda_function.py:

def handler(event, context):
    return {
        "statusCode": 200,
        "body": "Hello from LocalStack Lambda!"
    }


Package Code (Windows)

Compress-Archive -Path .\lambda_function.py -DestinationPath .\lambda_function.zip -Force

Create Function

aws --endpoint-url=http://localhost:4566 lambda create-function `
  --function-name DemoLambdaV4 `
  --runtime python3.9 `
  --role arn:aws:iam::000000000000:role/lambda-ex `
  --handler lambda_function.handler `
  --zip-file fileb://lambda_function.zip `
  --profile localstack

Update Function Code

aws --endpoint-url=http://localhost:4566 lambda update-function-code `
  --function-name DemoLambdaV4 `
  --zip-file fileb://lambda_function.zip `
  --profile localstack

Invoke Function

aws --endpoint-url=http://localhost:4566 lambda invoke `
  --function-name DemoLambdaV4 output.json `
  --profile localstack

type output.json

Expected output:

{"statusCode":200,"body":"Hello from LocalStack Lambda!"}

Snapshots Gallery
Docker Setup

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
LocalStack container running in Docker Desktop.
S3 Simulation

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
Test file created for S3 upload.

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
File successfully uploaded to LocalStack S3 bucket.
DynamoDB Simulation

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
DynamoDB table created in LocalStack.

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
DynamoDB table structure verified.

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
Item inserted into LocalStack DynamoDB table.
Lambda Simulation

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
Lambda function code packaged and updated.

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]  
Lambda function invoked successfully, returning JSON response.
Notes

    Safe Simulation: No real AWS keys or billing charges.

    DevOps Ready: Docker + LocalStack integration.

    Security Hygiene: Dummy credentials clearly documented.

    Proof Driven: Snapshot evidence of each step for transparency.

    Windows Quirk: Ensure lambda_function.py is at the root of the zip to avoid “null bytes” errors.


Next Steps


    Extend demo to simulate other AWS services (CloudWatch, IAM).

    Add CI/CD pipeline integration with LocalStack for automated testing.

    Showcase snapshots and README polish across all demos.
