<img src="https://www.ardanlabs.com/images/ardanlabs-logo.svg" width="250">

## Ultimate Go: Service with Kubernetes 4.1

_This course teaches you how to build production-level services in Go, leveraging the power of Kubernetes._

From the beginning of the course, you will pair-program with your instructor Bill Kennedy as he walks you through the **design philosophies**, **architectural decisions**, and **best practices** as they apply to engineering a production-ready Go service.

With each new feature that is added to the service, you will learn how to deploy and manage the Kubernetes environment used to run the service. Throughout the class, the code being worked on is pushed to a repository for personal access and review.

_For further class information, please see the **[Class Schedule](https://www.eventbrite.com/o/ardan-labs-7092394651)**_

## Course Videos

### Service 4.1

This branch of code in this repo denotes the code that was used in the filming of the 4.1 video course.

https://github.com/ardanlabs/service/tree/service4.1

The repo contains the code that was written in the filming of the 4.0 video course and there is a well specified commit message for each push you will see in the video.

https://github.com/ardanlabs/service4.1-video

### Service 4

This branch of code in this repo denotes the code that was used in the filming of the 4.0 video course.

https://github.com/ardanlabs/service/tree/service4

The repo contains the code that was written in the filming of the 4.0 video course and there is a well specified commit message for each push you will see in the video.

https://github.com/ardanlabs/service4-video

## Course Curriculum

### 1.0 - Introduction
Introduction to the class and all the engineering that you will learn.

- 1.1: Design Philosophy, Guidelines, What to Expect
- 1.2: Tooling to Install
- 1.3: Images to Install

### 2.0 - Modules
A walkthrough of how the module ecosystem works. We talk about the engineering decisions you need to make as they relate to modules.

- 2.1: Adding Dependencies
- 2.2: Module Mirrors
- 2.3: Checksum Database
- 2.4: Vendoring
- 2.5: MVS Algorithm
- 2.6: Upgrading Dependencies

### 3.0 - Deploy First Mentality
We begin to build the service with a focus on the ability to deploy the service in Kuberenetes.

- 3.1: Project Layers, Policies, and Guidelines
- 3.2: Prepare Project
- 3.3: Logging

### 4.0 - Kubernetes
We introduce Kubernetes and get a K8s environment up and running. At this point, everything we do runs in the K8s environment.

- 4.1: Clusters, Nodes and Pods
- 4.2: Start the Kuberenetes Cluster
- 4.3: Create/Build Dockerfile for the Service
- 4.4: Create/Apply K8s Deployment for the Service

### 5.0 - Kubernetes Quotas
We introduce applying Quotas to the deployment and discuss the problems that can result.

- 5.1: Setting CPU Quotas
- 5.2: Adjust GOMAXPROCS to match the CPU Quota

### 6.0 - Finish Initial Service Startup/Shutdown
We finish the initial startup and shutdown of the service.

- 6.1: Configuration
- 6.2: Debugging / Metrics
- 6.3: Telepresence for Cluster Access
- 6.4: Shutdown Signaling and Load Shedding

### 7.0 - Web Framework
We build out our own router by extending an existing one. This gives us a framework for injecting business logic into the processing of requests. It also allows for more consistency in the handling of requests.

- 7.1: Basic Structure of an HTTP Router
- 7.2: Liveness and Readiness Handlers
- 7.3: Customize the Router
- 7.4: Middleware Support
- 7.5: Sending Responses

### 8.0 - Middleware
We add middleware functions for business-level logic that needs to be injected into the processing of requests.

- 8.1: Logging
- 8.2: Error Handling
    - 8.2.1: Understanding what Error Handling Means
    - 8.2.2: Declaring Custom Error Types
    - 8.2.3: Consistent Handling and Response
- 8.3: Panic Handling
- 8.4: Metrics

### 9.0 - JSON Web Tokens (JWT)
We gain an understanding of how JWT's work and their shortcomings.

- 9.1: Understanding JWT
- 9.2: Private/Public Key Generation
- 9.3: Token Generation
- 9.4: Token Signature Validation

### 10.0 - Secrets Support
We add Hashicorp's Vault to our K8s environment. Then we add support to our admin tooling to add our private key to Vault and configure the tool to run inside a K8s init container. Then we write a package for retrieving the private key for application use.

- 10.1: Kubernetes Support for Vault
- 10.2: Admin Support to Load Keys
- 10.3: Add Init Containers to Load Keys
- 10.4: Create Vault Package
- 10.5: Vault Unit Test

### 11.0 - Authentication / Authorization
We integrate authentication and authorization support into the project by developing a packages to generate and validate tokens. Then we integrate the packages into the application and test things are working.

- 11.1: Auth Package
- 11.2: Open Policy Agent
- 11.3: Auth Unit Test
- 11.4: Add Middleware

### 12.0 - Liveness and Readiness
We talk about the need for liveness and readiness probes and how to integrate them into the solution.

- 12.1: Check Group Routes
- 12.2: K8s Base Sales Changes

### 13.0 - Business Packages
We talk about the business packages that will exist in the core layer. Then we add the core user package for managing users in the system. We provide support for adding, updating, deleting, and retrieving users plus talk about all the engineering decisions that go into these types of CRUD based APIs.

- 13.1: Design Philosophies, Policies, and Guidelines
- 13.2: Core Business Package Design
- 13.3: Core to Core Events
- 13.4: Views

### 14.0 - Database Support
We add a Postgres database to our K8s environment. Then we write a small database package that provides support for using the SQLx package more effectively. Finally, integrate the database package on application startup.

- 14.1: Kubernetes Support for Postgres
- 14.2: Create Database Package
- 14.3: Update Readiness Handler to Perform DB Checks

### 15.0 - Database Migrations and Seeding
We define our schema and provide support for migration schema changes over time. We also provide support for seeding the database. FInally, we add support in Kubernetes to run the migration and seeding on POD startup.

- 15.1: Maintaining Database Schemas
- 15.2: Seeding Data
- 15.3: Add Init Containers to Automate Migrations

### 16.0 - Storage Packages
We talk about the storage packages that will exist under the core layer. Then we add the storage user package for managing users in the database. We provide support for adding, updating, deleting, retrieving, and caching users plus talk about all the engineering decisions that go into these types of CRUD based APIs.

- 16.1: Design Philosophies, Policies, and Guidelines
- 16.2: Store Database Package Design
- 16.3: Store Cache Package Design

### 17.0 - Transactions
We talk about how to add transactions to the system that will allow for cross domain transactions.
- 17.1: Design Philosophies, Policies, and Guidelines
- 17.2: Transaction Interfaces and Support
- 17.3: Transaction Middleware
- 17.4: Storage, Business, and Application Integration

### 18.0 - Testing Business Packages
We add docker and unit testing support for writing unit tests against a real database and write the actual user package tests.

- 18.1: Support for Starting and Stopping Containers
- 18.2: Support for Starting and Stopping a Unit Test
- 18.3: Write User CRUD Unit Tests
- 18.4: Write Transaction CRUD Unit test

### 19.0 - REST API
We add the web handlers for the new user CRUD support. We also write integration tests to validate everything is working.

- 19.1: Writing User Web Handlers
- 19.2: Support for Starting and Stopping an Integration Test
- 19.3: Write Integration Tests for Users

### 20.0 - Observability
We add tracing to the project by integrating Open Telemetry and Zipkin.

- 20.1: Integrate OTEL Web Handler into the Framework
- 20.2: Integrate OTEL into Service Startup
- 20.3: Add Tracing Calls Inside Functions to Trace
- 20.4: Kubernetes Support for Grafana, Prometheus, Tempo, Loki, and Promtail

### 21.0 - Review Service Project
Review service project and get it running

- 21.1: Check For Dependcy Upgrades
- 21.2: Rebuild and Run the Project
