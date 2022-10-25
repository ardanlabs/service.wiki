<img src="https://www.ardanlabs.com/images/ardanlabs-logo.svg" width="250">

## Ultimate Go: Service with Kubernetes 3.0

_This course teaches you how to build production-level services in Go, leveraging the power of Kubernetes._

From the beginning of the course, you will pair-program with your instructor Bill Kennedy as he walks you through the **design philosophies**, **architectural decisions**, and **best practices** as they apply to engineering a production-ready Go service.

With each new feature that is added to the service, you will learn how to deploy and manage the Kubernetes environment used to run the service. Throughout the class, the code being worked on is pushed to a repository for personal access and review.

_For further class information, please see the **[Class Schedule](https://www.eventbrite.com/o/ardan-labs-7092394651)**_

## Course Curriculum

This branch of code in this repo denotes the code that was used in the filming of the video course.

https://github.com/ardanlabs/service/tree/service3

The repo contains the code that was written in the filming of the video course and is tagged for each section of the course outline where code is pushed.

https://github.com/ardanlabs/service3-video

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

### 3.0 - Initial Service Design
We begin to build the service with a focus on a clean startup and shutdown. This includes introducing logging, configuration, and load shedding.

- 3.1: Project Layers, Policies, and Guidelines
- 3.2: Prepare Project
- 3.3: Logging Support
- 3.4: Configuration Support
- 3.5: Debugging / Metrics Support
- 3.6: Shutdown Signaling and Load Shedding

### 4.0 - Kubernetes
We introduce Kubernetes and get a K8s environment up and running. At this point, everything we do runs in the K8s environment.

- 4.1: Tooling Installation
- 4.2: Understanding Clusters, Nodes and Pods
- 4.3: Zarf Layer
  - 4.3.1: Docker Images
  - 4.3.2: Kind Configuration
  - 4.3.3: Core K8s Configuration
  - 4.3.4: K8s Quotas / Patching

### 5.0 - HTTP Routing Basics
We introduce an HTTP router for handling the application request traffic. We learn the concepts of routing and program the use of a router into the project. We configure Kubernetes to run readiness and liveness probes. We capture K8s information in environment variables and finalize the code for the web handlers.

- 5.1: Basic Structure of an HTTP Router
- 5.2: Add a Readiness, Liveness and Test Handler

### 6.0 - Web Framework
We build out our own router by extending an existing one. This gives us a framework for injecting business logic into the processing of requests. It also allows for more consistency in the handling of requests.

- 6.1: Custom Router
- 6.2: Custom Handler Function
- 6.3: Middleware Support
- 6.4: Sending Responses

### 7.0 - Middleware
We add middleware functions for business-level logic that needs to be injected into the processing of requests.

- 7.1: Logging
- 7.2: Request Context
- 7.3: Error Handling
    - 7.3.1: Understanding what Error Handling Means
    - 7.3.2: Declaring Custom Error Types
    - 7.3.3: Consistent Handling and Response
- 7.4: Panic Handling
- 7.5: Metrics

### 8.0 - JSON Web Tokens (JWT)
We gain an understanding of how JWT's work and their shortcomings.

- 8.1: Understanding JWT
- 8.2: Private/Public Key Generation
- 8.3: Token Generation
- 8.4: Token Signature Validation

### 9.0 - Secrets Support
We add Hashicorp's Vault to our K8s environment. Then we add support to our admin tooling to add our private key to Vault and configure the tool to run inside a K8s init container. Then we write a package for retrieving the private key for application use.

- 9.1: Kubernetes Support for Vault
- 9.2: Admin Support to Load Keys
- 9.3: Add Init Containers to Load Keys
- 9.4: Create Vault Package
- 9.5: Vault Unit Test

### 10.0 - Authentication / Authorization
We integrate authentication and authorization support into the project by developing a packages to generate and validate tokens. Then we integrate the packages into the application and test things are working.

- 10.1: Auth Package
- 10.2: Auth Unit Test
- 10.3: Add Middleware

### 11.0 - Database Support
We add a Postgres database to our K8s environment. Then we write a small database package that provides support for using the SQLx package more effectively. Finally, integrate the database package on application startup.

- 11.1: Kubernetes Support for Postgres
- 11.2: Create Database Package
- 11.3: Update Readiness Handler to Perform DB Checks

### 12.0 - Database Migrations and Seeding
We define our schema and provide support for migration schema changes over time. We also provide support for seeding the database. FInally, we add support in Kubernetes to run the migration and seeding on POD startup.

- 12.1: Maintaining Database Schemas
- 12.2: Seeding Data
- 12.3: Add Init Containers to Automate Migrations

### 13.0 - Business Packages
We talk about the business packages that will exist in the core layer. Then we add the core user and storage packages for managing users in the database. We provide support for adding, updating, deleting, retrieving, and caching users plus talk about all the engineering decisions that go into these types of CRUD based APIs.

- 13.1: Design Philosophies, Policies, and Guidelines
- 13.2: Core Business Package Design
- 13.3: Store Database Package Design
- 13.4: Store Cache Package Design

### 14.0 - Testing Data Business Packages
We add docker and unit testing support for writing unit tests against a real database and write the actual user package tests.

- 14.1: Support for Starting and Stopping Containers
- 14.2: Support for Starting and Stopping a Unit Test
- 14.3: Write User CRUD Data Unit Tests

### 15.0 - REST API
We add the web handlers for the new user CRUD support. We also write integration tests to validate everything is working.

- 15.1: Writing User Web Handlers
- 15.2: Support for Starting and Stopping an Integration Test
- 15.3: Write Integration Tests for Users

### 16.0 - Open Telemetry
We add tracing to the project by integrating Open Telemetry and Zipkin.

- 16.1: Integrate OTEL Web Handler into the Framework
- 16.2: Integrate OTEL into Service Startup
- 16.3: Kubernetes Support for Zipkin
- 16.4: Add Tracing Calls Inside Functions to Trace

### 17.0 - Review Service Project
Review service project and get it running

- 17.1: Check For Dependcy Upgrades
- 17.2: Rebuild and Run the Project
