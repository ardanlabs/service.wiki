## Introduction

This projects has been configured to run in a Kubernetes (k8s) environment. A decision was made to use [GCP](https://console.cloud.google.com/getting-started)/[GKE](https://cloud.google.com/kubernetes-engine/) for the k8s environment. Any k8s environment would work after careful setup of your k8s cluster. This section is not going to talk about installing your own k8s environment. Instead, it will focus on using GKE for your k8s environment, setting up your cluster there and deploying and running the project in GCP.

## Steps

The `makefile` contains a series of commands that will streamline the installation, configuration and deployment of these services in GCP/GKE. The following is the workflow that must be taken.

### 01: GKE Installation

Install the Google Cloud SDK. This contains the gcloud client needed to perform some operations.

https://cloud.google.com/sdk/

Install the K8s kubectl client.
 
https://kubernetes.io/docs/tasks/tools/install-kubectl/

### 02: Google Container Registery

You will need to make sure your GCP account is attached to the Google container registry. This is required when the docker containers are published to GCP so they can be installed in the GKE environment.

https://console.cloud.google.com/gcr

### 03: Makefile Variables

There are a set of variables you can keep or change depending on how you want to configure your GCP and k8s environment.

```
# The name of the GCP project. You will not be deleting this project but
# reusing it. It takes over a month for GCP to purge a project name. Pick a
# name that you want for a long time.
PROJECT = ardan-starter-kit

# The name of the cluster in GKE that all services are deployed under.
CLUSTER = ardan-starter-cluster

# The name of the database in GCP that will be created and managed.
DATABASE = ardan-starter-db

# The zone you want to run your Database and GKE cluster in.
ZONE = us-central1-b
```

### 04: `make config`

This command will configure your terminal environment for using GCP/GKE. This currently focuses on three GCP commands.

```
gcloud config set project $(PROJECT)
gcloud config set compute/zone $(ZONE)
gcloud auth configure-docker
```

### 05: `make project`

This only has to be executed one time. This will create the initial project in the GCP environment. The environmental variable `$(ACCOUNT_ID)` is not set in the `makefile` for security reasons. It is recommended that you run that command directly on the command line. Follow any directions for setting up billing with the project.

```
gcloud projects create $(PROJECT)
gcloud beta billing projects link $(PROJECT) --billing-account=$(ACCOUNT_ID)
gcloud services enable container.googleapis.com
```

### 06: `make cluster`

This command creates a cluster in the project which will contain two `Nodes`. Within each `Node`, we will run a `Pod` that contains the services we are building and managing in this project.

A [Node](https://kubernetes.io/docs/concepts/architecture/nodes/) is a worker machine in Kubernetes. A `Node` may be a VM or physical machine, depending on the cluster. Each `Node` contains the services necessary to run `Pods` and is managed by the master components.

A [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) is a group of one or more containers, with shared storage/network, and a specification for how to run the containers. A `Pod’s` contents are always co-located and co-scheduled, and run in a shared context. 

```
gcloud container clusters create $(CLUSTER) --enable-ip-alias --num-nodes=2 --machine-type=n1-standard-2
gcloud compute instances list
```