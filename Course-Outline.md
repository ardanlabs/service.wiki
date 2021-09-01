<img src="https://www.ardanlabs.com/images/ardanlabs-logo.svg" width="250">

## Ultimate Service 3.0

_This course teaches you how to build production-level services in Go, leveraging the power of Kubernetes._

From the beginning of the course, you will pair-program with your instructor Bill Kennedy as he walks you through the **design philosophies**, **architectural decisions**, and **best practices** as they apply to engineering a production-ready Go service.

With each new feature that is added to the service, you will learn how to deploy and manage the Kubernetes environment used to run the service. Throughout the class, the code being worked on is pushed to a repository for personal access and review.

_For further class information, please see the **[Class Schedule](https://www.eventbrite.com/o/ardan-labs-7092394651)**_

## Ultimate Service 2.0 - Video Class Repo Branch

If you are watching the Ultimate Service 2.0 video on the ArdanLabs education site, please use this branch in the repo.

https://github.com/ardanlabs/service/tree/class

This branch represents the code that is explained. _I will be going back into the studio in April 2021 to record the video for Ultimate Service 3.0._

## Ultimate Service 3.0 - Live Training Course Curriculum

### 1.0 - Introduction
Introduction to the class and all the engineering that you will learn.

- 1.1: Design Philosophy, Guidelines, What to Expect
- 1.2: Tooling to Install

### 2.0 - Modules
A walkthrough of how the module ecosystem works. We talk about the engineering decisions you need to make as they relate to modules.

- 2.1: Adding Dependencies
- 2.2: Module Mirrors
- 2.3: Checksum Database
- 2.4: Vendoring
- 2.5: MVS Algorithm
- 2.6: Upgrading Dependencies

### 3.0 - Kubernetes
We introduce Kubernetes and get a K8s environment up and running. At this point, everything we do runs in the K8s environment.

- 3.1: Tooling Installation
- 3.2: Understanding Clusters, Nodes and Pods
- 3.3: Write Basic Service for Testing
- 3.4: Zarf Layer
  - 3.4.1: Docker Images
  - 3.4.2: Kind Configuration
  - 3.4.3: Core K8s Configuration
  - 3.4.4: K8s Quotas / Patching

### 4.0 - Initial Service Design
We begin to build the service with a focus on a clean startup and shutdown. This includes introducing logging, configuration, and running in K8s.

- 4.1: Project Layers, Policies, and Guidelines
- 4.2: Prepare Project
- 4.3: Logging Support
- 4.4: Configuration Support
- 4.5: Debugging / Metrics Support
- 4.6: Shutdown Signaling and Load Shedding

### 5.0 - HTTP Routing Basics
We introduce an HTTP router for handling the application request traffic. We learn the concepts of routing and program the use of a router into the project. We configure Kubernetes to run readiness and liveness probes. We capture K8s information in environment variables and finalize the code for the web handlers.

- 5.1: Basic Structure of an HTTP Router
- 5.2: Add a Readiness Handler
- 5.3: Add a Liveness Handler Providing Application Information

### 6.0 - Web Framework
We build out our own router by extending an existing one. This gives us a framework for injecting business logic into the processing of requests. It also allows for more consistency in the handling of requests.

- 6.1: Custom Router
- 6.2: Custom Handler Function
- 6.3: Middleware Support
- 6.4: Sending Responses

### 7.0 - Middleware
We add middleware functions for business-level logic that needs to be injected into the processing of requests.

- 7.1: Logging
- 7.2: Error Handling
    - 7.2.1: Understanding what Error Handling Means
    - 7.2.2: Declaring Custom Error Types
    - 7.2.3: Consistent Handling and Response
- 7.3: Panic Handling
- 7.4: Metrics

### 8.0 - Debug Handler Support
We make changes to the web framework to have the option to add handlers to both the application router and the debug router. Then we move the readiness and liveness handlers to the debug router.

- 8.1: Support for Adding Routes Under Debug
- 8.2: Reroute Readiness and Liveness Under Debug

### 9.0 - JSON Web Tokens (JWT)
We gain an understanding of how JWT's work and their shortcomings.

- 9.0: Understanding JWT
- 9.1: Private/Public Key Generation
- 9.2: Token Generation
- 9.3: Token Signature Validation

### 10.0 - Authentication / Authorization
We integrate authentication and authorization support into the project by developing a small auth package that provides support for generating and validating tokens. We also implement our own in-memory key store. Then we integrate the packages into the application and test things are working.
 
- 10.1: Auth Package
- 10.2: Implementation of an In-Memory Key Store
- 10.3: Middleware

### 11.0 - Database Support
We add a Postgres database to our K8s deployment. Then we write a small database package that provides support for using the SQLx package more effectively. Finally, integrate the database package on application startup.

- 11.1: Kubernetes Support for Postgres
- 11.2: Using Sqlx
- 11.3: Update Readiness Handler to Perform DB Checks

### 12.0 - Database Migrations and Seeding
We define our schema and provide support for migration schema changes over time. We also provide support for seeding the database.

- 12.1: Maintaining Database Schemas
- 12.2: Seeding Data

### 13.0 - Business CRUD Packages
We add the user business package for managing users in the system. We provide support for adding, updating, and deleting users plus talk about all the engineering decisions that go into these types of API's. We also add some enhancements to the database package.

- 13.1: Design Philosophies, Policies, and Guidelines
- 13.2: Query Support Functions
- 13.3: Write Create, Update, Delete, and Query API

### 14.0 - Business CRUD Testing
We add docker and unit testing support for writing tests against a live database. Then we write the actual user package tests.

- 14.1: Support for Starting and Stopping Containers
- 14.2: Support for Starting and Stopping a Unit Test
- 14.3: Write Unit Tests

### 15.0 - REST API
We add the web handlers for the new user CRUD support. We also write integration tests to validate everything is working.

- 15.1: Writing User Web Handlers
- 15.2: Support for Starting and Stopping an Integration Test
- 15.3: Write Integration Tests for Users

### 16.0 - Open Telemetry
We add tracing to the project by integrating Open Telemetry and Zipkin.

- 16.1: Integrate OTEL Web Handler into the Framework
- 16.2: Integrate Zipkin
- 16.3: Add Tracing Calls Inside Functions to Trace

### 17.0 - Review Service Project
Review service project and get it running

- 17.1: Running and Executing Endpoints
- 17.2: Running Load on the System
- 17.3: Checking Zipkin for Traces