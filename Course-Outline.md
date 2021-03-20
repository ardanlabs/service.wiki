## Description

This class that teaches how to build production-level services in Go leveraging the power of Kubernetes. From the beginning, you will pair program with the instructor walking through the design philosophies and guidelines for building services in Go. With each new feature that is added to the service, you will learn how to deploy to and manage the Kubernetes environment used to run the service. Throughout the class, the code being worked on is pushed to a repo for personal access and review.

[Class Schedule](https://www.eventbrite.com/o/ardan-labs-7092394651)

## Ultimate Service 2.0 - Video Class Repo Branch

If you are watching the Ultimate Service 2.0 video on the ArdanLabs education site, please use this branch in the repo.

https://github.com/ardanlabs/service/tree/class

This branch represents the code that is explained. I will be going back into the studio in March, 2021 to re-record the video for all the changes in the past year.

## Ultimate Service 3.0 - Live Training Course Curriculum

### 1.0 - Introduction
Introduction to the class and all the engineering things that you will learn.

- Design Philosophy
- Basic Guidelines
- What To Expect
- Tooling To Install

### 2.0 - Modules
A walkthrough of how the module ecosystem works. We talk about the engineering decisions you need to make as it related to modules.

- Module Ecosystem and Workflow
- Module Mirrors and Checksum Database
- Vendoring
- MVS Algorithm
- Privacy and Durability

### 3.0 - Project Setup
We begin coding the service and focus on the things you need engineering answers for before you begin. We end with a service that can start and shutdown properly.

- Introduction
- Logging Design Philosophy And Guidelines
- Configuration Design Philosophy And Guidelines
- Debugging / Metrics
- Shutdown Signaling

### 4.0 - HTTP Routing Basics
We introduce a HTTP router for handling the application request traffic. Introduce the concepts and program the use of a router into the project.

- Basic Structure Of A HTTP Router
- Build Out The Readiness Handler

### 5.0 - Kubernetes
We introduce Kubernetes and get a K8s environment up and running. At this point, everything we do runs in the K8s environment.

- Tooling Installation
- Understanding Clusters & Pods
- Building Service Image
- Basic K8s Configuration
- Start, Stop, And Update Running Service

### 6.0 - Web Framework
We build out our own router by extending an existing one. This gives us a framework for injecting business logic in the processing of requests.

- Custom Router
- Custom Handler Function
- Middleware Support
- Sending Responses

### 7.0 - Middleware
We add middleware functions for business-level logic that needs to be injected into the processing of requests.

- Logging
- Error Handling
  - Understanding What Error Handling Means
  - Declaring Custom Error Types
  - Consistent Handling and Response
- Panic Handling
- Metrics

### 8.0 - JSON Web Tokens (JWT)
We gain an understandign of how JWT's work and their shortcomings.

- Understanding JWT
- Private/Public Key Generation
- Token Generation
- Token Signature Validation

### 9.0 - Authentication / Authorization
We integration authentication and authorization support into the project using JWT's and our own key store.
 
- Auth Package
- Keystore Package
- Auth Middleware
- Application Integration

### 10.0 - Database Support
We add convenience support for using a Postgres database to build out the business layer packages. This initial coding of the package provides connectivity support and the use of sqlx.

- Kubernetes Support For Postgres
- Database Package
  - Sqlx Database Connectivity
  - Checking Database Status
- Application Integration

### 11.0 - Readiness And Liveness
We configure Kubernetes to run the readiness and liveness probes. We capture K8s information in environment variables and code the two web handlers for this support.

- Configure Kubernetes For Probing
- Readiness Handler
- Liveness Handler

### 12.0 - Debug Handler Support
We make changes to the web framework to have the option to add handlers to both the application mux and the debug mux. Then we move the readiness and liveness handlers to the debug mux.

- Web Framework Changes
- Reroute Readiness And Liveness Handlers

### 13.0 - Database Migrations and Seeding
We define our schema and provide support for migration changes over time. We also provide support for seeding the databsase and running unit and integration tests.

- Schema Migration
- Database Seeding

### 14.0 - Business CRUD Packages
We add the user business package for managing users in the system. Provide support for adding, updating, and deleting users. Provide support to query users with some enhancements to the database package.

- Package Oriented Design
- Developing User Package
- Database Package Upgrades

### 15.0 - Business CRUD Testing
We add docker and unit testing support for writing tests against the user business package. Then we write the actual tests to hit the database.

- Docker Package
- Tests Package
- Unit Tests For User Package

### 15.0 - REST API
We add the final web handlers that leverage all the engineering that has been performed. We write integration tests to validate all is working.

- Writing User Web Handlers
- Binding User Web Handlers
- Integration Testing

### 16.0 - Open Telemetry
We add tracing to the project by integration Open Telemetry and Zipkin.

- Web Framework Support
- Apply Trace Code

### 17.0 - Running The Entire Project
We perform a final systems test that everything is working.

- Running And Executing Endpoints