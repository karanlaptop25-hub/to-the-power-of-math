# To the Power of Math: A Serverless Web App on AWS

A serverless web application built on AWS that takes a **base** and an **exponent** from a browser UI, calculates `base ^ exponent` using AWS Lambda, returns the result to the frontend, and stores calculation records in Amazon DynamoDB.

This project demonstrates how frontend hosting, API routing, serverless compute, IAM permissions, CORS handling, and NoSQL storage work together end-to-end.

## Architecture

1. **Frontend (AWS Amplify):** Hosts `frontend/index.html` and sends a `POST` request with `base` and `exponent` values to API Gateway.
2. **API Layer (Amazon API Gateway):** Exposes the `/calculate` (or `POST`) endpoint with CORS enabled and invokes the Lambda function.
3. **Compute (AWS Lambda - Python):** Parses the request payload, computes `math.pow(base, exponent)`, writes the record to DynamoDB, and returns a JSON response.
4. **Database (Amazon DynamoDB):** Stores calculation items (`base`, `exponent`, `result`, and request/item ID).
5. **Security & Monitoring (AWS IAM & CloudWatch):** Grants least-privilege permissions to the Lambda execution role and records function logs in CloudWatch Logs.

## Project Structure

* `frontend/index.html` — Web interface for entering base and exponent and displaying the result.
* `backend/lambda_function.py.txt` — Main Lambda handler with input parsing, power calculation, DynamoDB write, and CORS headers.
* `backend/lambda_function_original.py.txt` — Initial version of the Lambda function.
* `backend/iam_policy.json.txt` — IAM policy defining DynamoDB and CloudWatch Logs permissions.
* `screenshots/` — Step-by-step screenshots of the AWS setup, tests, and live web application.
* `README.md` — Project documentation.

## Screenshots

### 1. DynamoDB Table
![DynamoDB Table](screenshots/01-dynamodb-table%20.png)

### 2. DynamoDB Table Details
![DynamoDB Table Details](screenshots/02-dynamodb-table-details.png)

### 3. IAM Role Policy
![IAM Role Policy](screenshots/03-iam-role-policy.png)

### 4. Lambda Function Overview
![Lambda Function Overview](screenshots/04-lambda-function-overview.png)

### 5. Lambda Test Result
![Lambda Test Result](screenshots/05-lambda-test-result.png)

### 6. API Gateway Resources
![API Gateway Resources](screenshots/06-api-gateway-resources.png)

### 7. Amplify Hosting
![Amplify Hosting](screenshots/07-amplify-hosting.png)

### 8. DynamoDB Output
![DynamoDB Output](screenshots/08-dynamodb-output.png)

### 9. Amplify Web App Result
![Amplify Web App Result](screenshots/09-amplify-web-app-result.png)

## Key Learnings & Troubleshooting

* **CORS & Preflight (`OPTIONS`):** Ensured `Access-Control-Allow-Origin` and `Content-Type` headers are returned so browser requests from Amplify succeed without CORS errors.
* **IAM Least Privilege:** Scoped DynamoDB write/read actions and CloudWatch log permissions specifically to the required resources.
* **Data Types & Payload Parsing:** Handled JSON string bodies from API Gateway and converted numeric inputs cleanly before computing powers.
*
