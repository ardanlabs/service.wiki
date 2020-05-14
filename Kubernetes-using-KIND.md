## Introduction

This projects has been configured to run in a Kubernetes (k8s) environment. A decision was made to use [KIND](https://kind.sigs.k8s.io/) for the local k8s environment. Any k8s environment would work after careful setup of your k8s cluster. This section is not going to talk about installing your own k8s environment. Instead, it will focus on using KIND for your k8s environment, setting up your cluster there and deploying and running the project locally.

## Steps

The `makefile` contains a series of commands that will streamline the installation, configuration and deployment of these services in KIND. The following is the workflow that must be taken.

You will need to navigate to the `k8s/kind` folder to run these commands.

### 01: KIND Installation

Install KIND which is a Docker container running K8s.

https://kind.sigs.k8s.io/docs/user/quick-start/

Install the K8s kubectl client.
 
https://kubernetes.io/docs/tasks/tools/install-kubectl/

### 02: make up

This command will start the cluster via Docker. It assigned the name `ardan-starter-cluster` to the cluster and configures the cluster is run a single Node for simplicity. It also opens all ports for easy development access.

```
kind create cluster --name ardan-starter-cluster --config kind-config.yaml
```

### 03: make load

This command loads the `sales-api` and `meterics` containers into the k8s environment. The `zipkin` and `postgres` containers don't need to be loaded since K8s can find them in the Docker registery.

```
kind load docker-image gcr.io/ardan-starter-kit/sales-api-amd64:1.0 --name ardan-starter-cluster
kind load docker-image gcr.io/ardan-starter-kit/metrics-amd64:1.0 --name ardan-starter-cluster
```

### 04: make services

This command deploys two PODS into the single node. One POD is for the Postgres database. The second contains the `sales-api`, `metrics` and `zipkin` services.

```
kubectl create -f deploy-postgres.yaml
kubectl create -f deploy-sales-api.yaml
```

### 05: Logs

If you want to see the logs from the sales-api.

Get information about the pod. You need the pod name.
```
kubectl get pods
```

With the pod name, replace that and run this command to see the logs.
```
kubectl logs -f <POD NAME> sales-api
```

### 06: Configure Database

You are now ready to test if the system is operational. You must seed the database just like when working in your development environment. The admin tool has been added to the sales-api container to run the seed command.

Get information about the pod. You need the pod name.
```
kubectl get pods
```

With the pod name, replace that and run this command to get a shell inside the sales-api container.

```
kubectl exec -it <POD NAME> --container sales-api  -- /bin/sh
```

Now run the `migrate` command to structure the database and `seed` to populate it with data.
```
./admin --db-disable-tls=1 migrate
./admin --db-disable-tls=1 seed
```

### 07: Authenticated Requests

Before any requests can be sent you must acquire an auth token. Make a request using HTTP Basic auth with the test user email and password to get the token.

```
curl --user "admin@example.com:gophers" http://0.0.0.0:3000/v1/users/token
```

I suggest putting the resulting token in an environment variable like `$TOKEN`.

```
export TOKEN="COPY TOKEN STRING FROM LAST CALL"
```

To make authenticated requests put the token in the `Authorization` header with the `Bearer ` prefix.

```
curl -H "Authorization: Bearer ${TOKEN}" http://0.0.0.0:3000/v1/users
```

### 08: Place Load

If you want to place a little load on the service you can use hey.

```
hey -H "Authorization: Bearer ${TOKEN}" -c 100 -n 10000 http://0.0.0.0:3000/v1/users
```

### 09: View Traces

If you want to see a few of the traces generated.

```
http://localhost:9411/zipkin/
```