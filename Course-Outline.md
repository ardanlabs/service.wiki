## Description

This is a class that teaches how to build production-level services in Go leveraging the power of Kubernetes. From the beginning, you will pair program with the instructor walking through the design philosophies and guidelines for building services in Go. With each new feature that is added to the service, you will learn how to deploy to and manage the Kubernetes environment used to run the service.

## Video Class Repo Branch

If you are watching the Ultimate Service video on the ArdanLabs education site, please use this branch in the repo.

https://github.com/ardanlabs/service/tree/class

This branch represents the code that is explained. I will be going back into the studio in March, 2021 to re-record the video for all the changes in the past year.

## Course Curriculum

### Introduction
Introduction to the class and all the engineering things that you will learn.

1.1: Macro-Level Engineering

### Modules
A walkthrough of how the module ecosystem works. We talk about the engineering decisions you need to make as it related to modules.

2.1: Module Mirrors  
2.2: MVS Algorithm  
2.3: Checksum Database  
2.4: Major Version Imports  
2.5: Vendoring  

### Project Setup
We begin coding the service and focus on the things you need engineering answers for before you begin. We end with a service that can start and shutdown properly.

3.1: Introduction  
3.2: Logging  
3.3: Configuration  
3.4: Debugging / Metrics  
3.5: Shutdown Signaling  

### Routing Basics
We introduce a router for handling the application request traffic. Work from programming to engineering for the handlers.

4.1: Handlers Package  
4.2: Readiness Handlert  

### Web Framework
We build out our own router my extending an existing one. This gives us a framework for injecting business logic in the processing of requests.

5.1: Custom Handler  
5.2: Gathering Trace Information  
5.3: Middleware  
5.4: Error Handling  
5.5: Sending Responses  
5.6: Handling Requests  

### Middleware
We add middleware functions for business level logic that needs to be injected in the processing of requests.

6.1: Logging  
6.2: Error Handling  
6.3: Panic Handling  
6.4: Metrics  

### Authentication / Authorization
We gain an understandign of how JWT's work and their shortcomings. Then we integration authentication and authorization support into the project.

7.1: Understanding JWT  
7.2: Private/Public Keys  
7.3: Basic JWT generation  
7.4: Auth Package  
7.5: Testing Auth Package  
7.6: Auth Middleware  

### Kubernetes
We introduce Kubernetes and get a K8s environment up and running. At this point, everything we do runs in the K8s environment.

8.1: Installation  
8.2: Clusters & Pods  
8.3: Build Service Image  
8.4: Configure K8s  
8.5: Liveness Probe  

### Database Support
We add support for using a Postgres database to build out the business layer packages.

9.1: Database Package  
9.2: Application Integration  
9.3: Schema  

### Business CRUD Packages
We add the user business package for managing users in the system.

10.1: User Package  
10.2: Business CRUD API  
10.3: Testting Support: Docker  
10.4: Testting Support: Unit  
10.5: Writing / Running Tests  

### REST API
We add the final web handlers that leverage all the engineering that has been performed. We write integration tests to validate all is working.

11.1: Bind Handlers  
11.2: Writing Handlers  
11.3: Integration Test Support  
11.4: Writing Integration Tests  

### Running The Project
We perform a final systems test that everything is working.

12.1: Running The Project  

### Open Telemetry
We add tracing to the project by integration Open Telemetry and Zipkin.

13.1: Web Framework Support  
13.2: Apply Trace Code  