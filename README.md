# Fragments Microservice

Fragments is a cloud-based data management REST API built with Node.js, Express, and AWS to securely store, retrieve, and convert text and image data into various formats. It allows authenticated users to manage their own pieces of data (called *fragments*) through a web interface or directly through the API.

## Key Features

- **Data management:** Create, retrieve, update, and delete text and image fragments.
- **Format conversion:** Convert Markdown to HTML or plain text, HTML and JSON to plain text, and images between PNG, JPEG, WebP, GIF, and AVIF, where supported.
- **Authentication and access control:** Authenticate users with Amazon Cognito and validate JWTs on the backend. Each user can access only their own fragments.
- **Cloud storage:** Store fragment content in Amazon S3 and its metadata (type, size, and timestamps) in Amazon DynamoDB.
- **Containerized deployment:** Run the REST API in Docker on AWS ECS Fargate, with Amazon ECR for container images and CloudWatch for application logs.

## System Architecture

![Fragments microservice system architecture](docs/system-architecture.png)

1. The user signs in through the web interface using Amazon Cognito.
2. The frontend sends REST API requests with a Cognito ID token.
3. The Express API validates the token and checks fragment ownership.
4. Amazon S3 stores the original content, while DynamoDB stores metadata.
5. When requested, the API converts content to a supported format without replacing the original.

The diagram represents the academic AWS deployment; the load balancer configuration has not been independently reverified since the deployment ended.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | JavaScript, Parcel |
| Backend | Node.js, Express, REST API |
| Authentication | Amazon Cognito, OpenID Connect, JWT |
| Storage | Amazon S3, Amazon DynamoDB |
| Format conversion | Sharp, Markdown-it, html-to-text |
| Deployment & monitoring | Docker, Amazon ECS Fargate, Amazon ECR, CloudWatch |
| Testing & automation | Jest, Hurl, GitHub Actions, Docker Compose |

## REST API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/` | Health check |
| POST | `/v1/fragments` | Create a fragment |
| GET | `/v1/fragments` | List the user's fragments |
| GET | `/v1/fragments/:id` | Retrieve or convert a fragment |
| GET | `/v1/fragments/:id/info` | Retrieve fragment metadata |
| PUT | `/v1/fragments/:id` | Update a fragment |
| DELETE | `/v1/fragments/:id` | Delete a fragment |

## CI/CD & Testing

![Fragments continuous integration and delivery pipelines](docs/cicd-pipeline.png)

- **Continuous integration:** GitHub Actions runs code and Dockerfile checks, Jest unit tests, and Hurl integration tests before building and publishing a Docker image on successful runs.
- **Continuous delivery:** Version tags trigger integration tests, followed by pushing a versioned Docker image to Amazon ECR and deploying an updated ECS task definition.
- **Integration testing:** Docker Compose provides a local environment for testing API behavior and cloud storage integration.

## Project Availability

Developed as part of **BTI525 – Web Programming for the Cloud** at Seneca Polytechnic.

Fragments was developed and deployed using an AWS account provided by Seneca Polytechnic for the duration of the course. Access to that account ended upon completion of the semester, so the original live deployment is no longer accessible. Hosting a new deployment independently would incur ongoing AWS costs.

The original source code cannot be made public due to academic integrity requirements. This repository therefore serves as a public, documentation-only showcase of the project, including its architecture, functionality, and deployment workflow.
