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

- Design Philosophy
- Basic Guidelines
- What to Expect
- Tooling to Install

### 2.0 - Modules
A walkthrough of how the module ecosystem works. We talk about the engineering decisions you need to make as they relate to modules.

- Module Ecosystem and Workflow
- Adding and Upgrading Dependencies
- Module Mirrors and Checksum Database
- Vendoring
- MVS Algorithm
- Privacy and Durability

### 3.0 - Project Setup
We begin coding the service and focus on the things you need engineering answers for as you begin. We end with a service that can start and shutdown properly.

- Introduction
- Project Layers, Policies, and Guidelines
  - Application Layer
  - Business Layer
  - Foundation Layer
  - Vendor Layer
  - Zarf Layer

### 4.0 - Kubernetes
We introduce Kubernetes and get a K8s environment up and running. At this point, everything we do runs in the K8s environment.

- Tooling Installation
- Understanding Clusters, Nodes and Pods
- Write Basic Service for Testing
- Zarf Layer
  - Docker Images
  - Kind Configuration
  - K8s Configuration
    - Core YAML
    - Quotas
    - Patching
  - Makefile
    - Kind Commands
    - K8s Commands  
- K8s
  - Build and Run the Service

### 5.0 - Initial Service Design
We begin to build the service with a focus on a clean startup and shutdown. This includes introducing logging, configuration, and running in K8s.

- App/Main Package
  - Logging Support
    - Logging Design Philosophies and Guidelines
  - Configuration Support
    - Configuration Design Philosophies and Guidelines
  - Debugging / Metrics Support
  - Shutdown Signaling and Load Shedding
- K8s
  - Build and Run the Service

### 6.0 - HTTP Routing Basics
We introduce an HTTP router for handling the application request traffic. We learn the concepts of routing and program the use of a router into the project.

- App/Handlers Package
  - Basic Structure of an HTTP Router
  - Build the Readiness Handler
- K8s
  - Build and Run the Service

### 7.0 - Readiness and Liveness
We configure Kubernetes to run readiness and liveness probes. We capture K8s information in environment variables and finalize the code for the web handlers.

- Zarf Layer
  - Configure Kubernetes for Probing
- App/Handlers Package
  - Readiness Handler
  - Liveness Handler Providing Application Information
- K8s
  - Build and Run the Service

### 8.0 - Web Framework
We build out our own router by extending an existing one. This gives us a framework for injecting business logic into the processing of requests. It also allows for more consistency in the handling of requests.

- Foundation/Web Package
  - Custom Router
  - Custom Handler Function
  - Middleware Support
  - Sending Responses
- K8s
  - Build and Run the Service

### 9.0 - Middleware
We add middleware functions for business-level logic that needs to be injected into the processing of requests.

- Business/Mid Package
  - Logging
  - Error Handling
    - Understanding what Error Handling Means
    - Declaring Custom Error Types
    - Consistent Handling and Response
  - Panic Handling
  - Metrics
- K8s
  - Build and Run the Service

### 10.0 - Debug Handler Support
We make changes to the web framework to have the option to add handlers to both the application router and the debug router. Then we move the readiness and liveness handlers to the debug router.

- Foundation/Web Package
  - Support for Adding Routes Under Debug
- App/Handlers Package
  - Reroute Readiness and Liveness Under Debug
- Zarf Layer
  - Configure Kubernetes for New Ports
- K8s
  - Build and Run the Service

### 11.0 - JSON Web Tokens (JWT)
We gain an understanding of how JWT's work and their shortcomings.

- Understanding JWT
- Admin Tooling
  - Private/Public Key Generation
  - Token Generation
  - Token Signature Validation

### 12.0 - Authentication / Authorization
We integrate authentication and authorization support into the project by developing a small auth package that provides support for generating and validating tokens. We also implement our own in-memory key store. Then we integrate the packages into the application and test things are working.
 
- Business/Auth Package
  - Token Generation
  - Token Validation
- Foundation/Keystore Package
  - Implementation of an In-Memory Key Store
- Business/Mid Package
  - Authentication Middleware
  - Authorization Middleware
- App/Main Package
  - Add Auth to Application Startup
- App/Handlers Package
  - Integrate Auth Middleware to a Route
- K8s
  - Build and Run the Service

### 13.0 - Database Support
We add a Postgres database to our K8s deployment. Then we write a small database package that provides support for using the SQLx package more effectively. Finally, integrate the database package on application startup.

- Zarf Layer
  - Kubernetes Support for Postgres
- Foundation/Database Package
  - SQLx Database Connectivity
  - Checking Database Status
- App/Main Package
  - Add Database to Application Startup
- K8s
  - Build and Run the Service

### 14.0 - Database Migrations and Seeding
We define our schema and provide support for migration schema changes over time. We also provide support for seeding the database.

- Business/Data/Schema Package
  - Maintaining Database Schemas
  - Application Schema Migrations
  - Seeding Data

### 15.0 - Business CRUD Packages
We add the user business package for managing users in the system. We provide support for adding, updating, and deleting users plus talk about all the engineering decisions that go into these types of API's. We also add some enhancements to the database package.

- Business/Data/User Package
  - Design Philosophies, Policies, and Guidelines
  - Write Create, Update, Delete, and Query API
- Foundation/Database Package
  - Query Support Functions

### 16.0 - Business CRUD Testing
We add docker and unit testing support for writing tests against a live database. Then we write the actual user package tests.

- Foundation/Docker Package
  - Support for Starting and Stopping Containers
- Business/Data/Tests Package
  - Support for Starting and Stopping a Unit Test
- Business/Data/User Package
  - Write Unit Tests

### 17.0 - REST API
We add the web handlers for the new user CRUD support. We also write integration tests to validate everything is working.

- App/Handlers Package
  - Writing User Web Handlers
  - Binding User Web Handlers
- Business/Data/Tests Package
  - Support for Starting and Stopping an Integration Test
- App/Tests Package
  - Write Integration Tests for Users

### 18.0 - Open Telemetry
We add tracing to the project by integrating Open Telemetry and Zipkin.

- Foundation/Web Package
  - Integrate OTEL Web Handler into the Framework
- App/Main Package
  - Create A Zipkin Exporter
  - Configure OTEL for Zipkin
  - Configure OTEL with Important Settings
- Apply Trace Code
  - Add Tracing Calls Inside Functions to Trace

### 19.0 - Running The Entire Project
We perform a final systems test that everything is working.

- Running and Executing Endpoints
- Running Load on the System
- Checking Zipkin for Traces