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

* `screenshots/01-dynamodb-table .png` — DynamoDB table creation
* `screenshots/02-dynamodb-table-details.png` — DynamoDB table configuration
* `screenshots/03-iam-role-policy.png` — IAM role and policy permissions
* `screenshots/04-lambda-function-overview.png` — Lambda function overview
* `screenshots/05-lambda-test-result.png` — Lambda test execution
* `screenshots/06-api-gateway-resources.png` — API Gateway method and CORS setup
* `screenshots/07-amplify-hosting.png` — Amplify app hosting configuration
* `screenshots/08-dynamodb-output.png` — Stored item in DynamoDB
* `screenshots/09-amplify-web-app-result.png` — Live web application calculation output

## Key Learnings & Troubleshooting

* **CORS & Preflight (`OPTIONS`):** Ensured `Access-Control-Allow-Origin` and `Content-Type` headers are returned so browser requests from Amplify succeed without CORS errors.
* **IAM Least Privilege:** Scoped DynamoDB write/read actions and CloudWatch log permissions specifically to the required resources.
* **Data Types & Payload Parsing:** Handled JSON string bodies from API Gateway and converted numeric inputs cleanly before computing powers.
*