# AWS Serverless Deployment – Students API

This project demonstrates a **serverless web application** built using **AWS Lambda**, **Amazon DynamoDB**, and **Amazon API Gateway**.  
It provides APIs to **insert student data** into DynamoDB and **retrieve student records**, along with a simple frontend.

---


## 🛠️ Tech Stack
- AWS Lambda – Serverless compute
- Amazon DynamoDB – NoSQL database
- Amazon API Gateway – REST API interface
- Python 3.x – Lambda runtime
- HTML + JavaScript – Frontend
- IAM – Permissions & security
---

## 🚀 Features
- Insert student records into DynamoDB
- Fetch student records from DynamoDB
- Fully serverless (no servers to manage)
- Scalable and cost-effective
- CORS-enabled API for frontend access

---
## 🗄️ DynamoDB Table Setup

Create a DynamoDB table with the following configuration:

- **Table Name**: `Students`
- **Partition Key**: `studentId` (String)

---

## 🔐 IAM Permissions

Ensure your Lambda execution role has:

- `AmazonDynamoDBFullAccess` *(or a custom limited policy)*
- `AWSLambdaBasicExecutionRole`

---

## ⚙️ Lambda Functions

### 1️⃣ insertStudentData.py
- Inserts student data into DynamoDB
- Triggered via **POST** request from API Gateway

### 2️⃣ getStudents.py
- Fetches student data from DynamoDB
- Triggered via **GET** request from API Gateway

---

## 🌐 API Gateway Setup

Create a REST API with the following endpoints:

| Method | Endpoint    | Lambda Function       |
|------|------------|-----------------------|
| POST | `/students` | insertStudentData     |
| GET  | `/students` | getStudents           |

✔ Enable **CORS** for both methods.

---