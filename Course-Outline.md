## Description

This class that teaches how to build production-level services in Go leveraging the power of Kubernetes. From the beginning, you will pair program with the instructor walking through the design philosophies and guidelines for building services in Go. With each new feature that is added to the service, you will learn how to deploy to and manage the Kubernetes environment used to run the service. Throughout the class, the code being worked on is pushed to a repo for personal access and review.

[Class Schedule](https://www.eventbrite.com/o/ardan-labs-7092394651)

## Ultimate Service 2.0 - Video Class Repo Branch

If you are watching the Ultimate Service 2.0 video on the ArdanLabs education site, please use this branch in the repo.

https://github.com/ardanlabs/service/tree/class

This branch represents the code that is explained. I will be going back into the studio in April, 2021 to record the video for Ultimate Service 3.0.

## Ultimate Service 3.0 - Live Training Course Curriculum

### 1.0 - Introduction
Introduction to the class and all the engineering that you will learn.

- Design Philosophy
- Basic Guidelines
- What To Expect
- Tooling To Install

### 2.0 - Modules
A walkthrough of how the module ecosystem works. We talk about the engineering decisions you need to make as it related to modules.

- Module Ecosystem and Workflow
- Adding and Upgrading Dependencies
- Module Mirrors and Checksum Database
- Vendoring
- MVS Algorithm
- Privacy and Durability

### 3.0 - Project Setup
We begin coding the service and focus on the things you need engineering answers for as you begin. We end with a service that can start and shutdown properly.

- Introduction
- Project Layers, Policies And Guidelines
  - Application Layer
  - Business Layer
  - Foundation Layer
  - Vendor Layer
  - Zarf Layer
- App/Main Package
  - Logging Support
    - Logging Design Philosophies And Guidelines
  - Configuration Support
    - Configuration Design Philosophies And Guidelines
  - Debugging / Metrics Support
  - Shutdown Signaling And Load Shedding

### 4.0 - HTTP Routing Basics
We introduce a HTTP router for handling the application request traffic. We learn the concepts of routing and program the use of a router into the project.

- App/Handlers Package
  - Basic Structure Of A HTTP Router
  - Build Out The Readiness Handler

### 5.0 - Kubernetes
We introduce Kubernetes and get a K8s environment up and running. At this point, everything we do runs in the K8s environment.

- Tooling Installation
- Understanding Clusters & Pods
- Zarf Layer
  - Building Service Image
  - Basic K8s Configuration
  - Start, Stop, And Update Running Service

### 6.0 - Web Framework
We build out our own router by extending an existing one. This gives us a framework for injecting business logic in the processing of requests. It also allows for more consistency in the handling of requests.

- Foundation/Web Package
  - Custom Router
  - Custom Handler Function
  - Middleware Support
  - Sending Responses

### 7.0 - Middleware
We add middleware functions for business-level logic that needs to be injected into the processing of requests.

- Business/Mid Package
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
- Admin Tooling
  - Private/Public Key Generation
  - Token Generation
  - Token Signature Validation

### 9.0 - Authentication / Authorization
We integration authentication and authorization support into the project by developing a small auth package that provides support for generating and validating tokens. We also implement our own in-memory key store. Then we integrate the packages into the application and test things are working.
 
- Business/Auth Package
  - Token Generation
  - Token Validation
- Foundation/Keystore Package
  - Implementation Of An In-Memory Key Store
- Business/Mid Package
  - Authentication Middleware
  - Authorization Middleware
- App/Main Package
  - Add Auth To Application Startup
- App/Handlers Package
  - Integrate Auth Middleware To A Route
- Test Auth Is Working

### 10.0 - Database Support
We add a Postgres database to our K8s deployment. Then we write a small database package that provides support for using the sqlx package more effectively. Finally integrate the database package on application startup.

- Zarf Layer
  - Kubernetes Support For Postgres
- Foundation/Database Package
  - Sqlx Database Connectivity
  - Checking Database Status
- App/Main Package
  - Add Database To Application Startup

### 11.0 - Readiness And Liveness
We configure Kubernetes to run readiness and liveness probes. We capture K8s information in environment variables and finalize the code for the web handlers.

- Zarf Layer
  - Configure Kubernetes For Probing
- App/Handlers Package
  - Readiness Handler Hitting Database
  - Liveness Handler Providing Application Information
- Test Probes Are Working

### 12.0 - Debug Handler Support
We make changes to the web framework to have the option to add handlers to both the application router and the debug router. Then we move the readiness and liveness handlers to the debug router.

- Foundation/Web Package
  - Support For Adding Routes Under Debug
- App/Handlers Package
  - Reroute Readiness And Liveness Under Debug
- Zarf Layer
  - Configure Kubernetes For New Routes
- Test Probes Are Working

### 13.0 - Database Migrations and Seeding
We define our schema and provide support for migration schema changes over time. We also provide support for seeding the databsase.

- Business/Data/Schema Package
  - Maintaining Database Schemas
  - Application Schema Migrations
  - Seeding Data

### 14.0 - Business CRUD Packages
We add the user business package for managing users in the system. We provide support for adding, updating, and deleting users plus talk about all the engineering decisions that go into these types of API's. We also add some enhancements to the database package.

- Business/Data/User Package
  - Design Philosophies, Policies And Guidelines
  - Write Create, Update, Delete, and Query API
- Foundation/Database Package
  - Query Support Functions

### 15.0 - Business CRUD Testing
We add docker and unit testing support for writing tests against a live database. Then we write the actual user package tests.

- Foundation/Docker Package
  - Support For Starting And Stopping Containers
- Business/Data/Tests Package
  - Support For Starting And Stopping A Unit Test
- Business/Data/User Package
  - Write Unit Tests

### 16.0 - REST API
We add the web handlers for the new user CRUD support. We also write integration tests to validate everything is working.

- App/Handlers Package
  - Writing User Web Handlers
  - Binding User Web Handlers
- Business/Data/Tests Package
  - Support For Starting And Stopping An Integration Test
- App/Tests Package
  - Write Integration Tests For Users

### 17.0 - Open Telemetry
We add tracing to the project by integration Open Telemetry and Zipkin.

- Foundation/Web Package
  - Ingtegrate OTEL Web Handler Into The Framework
- App/Main Package
  - Create A Zipkin Exporter
  - Configure OTEL For Zipkin
  - Configure OTEL With Important Settings
- Apply Trace Code
  - Add Tracing Calls Inside Functions To Trace

### 18.0 - Running The Entire Project
We perform a final systems test that everything is working.

- Running And Executing Endpoints
- Running Load On The System
- Checking Zipkin For Traces