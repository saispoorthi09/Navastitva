# NavAstitva - AI Powered Rural Skill Platform

## Overview
NavAstitva is an AI-powered platform designed to connect rural skilled workers with employers through a scalable and low-bandwidth digital system. The platform enables workers to showcase their skills using video, supports multilingual communication, and helps employers find suitable candidates efficiently.

---

## My Contribution
This was a team project. My primary contributions include:
- Backend development using AWS serverless architecture
- Designing and implementing REST APIs using API Gateway and AWS Lambda
- Integrating AWS services like DynamoDB, S3, and RDS
- Implementing event-driven workflows using EventBridge, SQS, and SNS
- Handling data flow between services and improving system scalability
- Integrating AI services like Amazon Bedrock, Rekognition, Transcribe, and Translate for features such as skill verification, video analysis, and multilingual support.

## Tech Stack
- **Backend:** AWS Lambda, API Gateway
- **Database:** DynamoDB, RDS
- **Storage:** Amazon S3
- **Event Processing:** EventBridge, SQS, SNS
- **AI Services:** Amazon Bedrock, Rekognition, Transcribe, Translate
- **Frontend:** Flutter

---

## Architecture
The system follows a serverless, event-driven architecture:

- Client applications interact with the backend through API Gateway
- AWS Lambda functions handle business logic
- Data is stored in DynamoDB (NoSQL) and S3 (media storage)
- RDS is used for transactional data
- SQS is used for asynchronous processing like video analysis
- EventBridge manages system events and workflows
- SNS is used for notifications
- AI services are used for skill verification, video analysis, and multilingual support

![Architecture](architecture.png)

---

## Key Features
- Skill verification using video analysis
- Multilingual support for worker-employer communication
- Job and contract matching system
- Event-driven backend for scalability
- Low-bandwidth optimization for rural users
- Secure authentication and monitoring using AWS services

---

## Project Status
This project was developed as a prototype as part of a team project.

---

## Notes
- Focused on backend architecture and AWS service integration
- Designed for scalability and real-world deployment scenarios## My Contribution
This was a team project. My primary contributions include:
- Backend development using AWS serverless architecture
- Designing and implementing REST APIs using API Gateway and AWS Lambda
- Integrating AWS services like DynamoDB, S3, and RDS
- Implementing event-driven workflows using EventBridge, SQS, and SNS
- Handling data flow between services and improving system scalability
- Integrating AI services like Amazon Bedrock, Rekognition, Transcribe, and Translate for features such as skill verification, video analysis, and multilingual support