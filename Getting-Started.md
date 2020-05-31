## Requirements

This project contains two services and uses 3rd party services such as MongoDB and Zipkin. [Docker](https://docs.docker.com/get-docker/) is required to run this software on your local machine.

This project uses [Staticcheck](https://staticcheck.io/docs) as the linter for code correctness and Go idioms. Running tests will require the use of Staticcheck.

## Downloading The Project

You can use the traditional `go get` command to download this project into your configured [GOPATH](https://www.ardanlabs.com/blog/2016/05/installing-go-and-your-workspace.html). For this to work, Go Modules needs to be turned off. Your other options is to use the clone command of your VCS tooling and clone the project anywhere on disk.

```
$ GO111MODULE=off go get -d github.com/ardanlabs/service
```

The recommended option is to use the git clone command and clone the project anywhere on disk.

```
$ cd $HOME
$ mkdir code
$ cd code
$ git clone https://github.com/ardanlabs/service
$ cd service
```

## Installing Docker

Once the project is cloned, it is important to validate the installation. This project requires the use of Docker since images are created and run in a Docker-Compose environment.

[Installing Docker](https://docs.docker.com/install/)

If you are having problems installing docker reach out or jump on [Gopher Slack](http://invite.slack.golangbridge.org/) for help.

## Running Tests

With Docker installed, navigate to the root of the project and run the test suite.

```
$ cd $HOME/code/service
$ make test
```

You will need to wait for Docker to pull 3rd party images and then the tests should begin. If the tests fail, contact Bill Kennedy at bill@ardanlabs.com

## Building And Running

A `makefile` has also been provide to allow building, running and testing the software easier.

### Building The Project

Navigate to the root of the project and use the `makefile` to build all of the services.

```
$ cd $HOME/code/service
$ make all
```

### Running The Project

The `make run` command will leverage Docker Compose to run all the services, including the 3rd party services. The first time you run this command, Docker will download the required images for the 3rd party services. The command will also create a schema in the database and seed the database with test data. 

```
$ make run
```

Contact Bill Kennedy at bill@ardanlabs.com if you are having issues getting the project running.

### Stopping The Project

The `make down` command will shutdown the running Docker Compose environment.

```
$ make down
```

### Seeing The Logs

The `make logs` command will tail the logs from the running Docker Compose environment.

```
$ make logs
```

This requires that `make up` has been run already.

## Making Requests

Once the project is running, you will want to hit the `sales-api` endpoints. The following is required in order to have success web API access.

### Authenticating

Before any requests can be sent you must acquire an auth token. Make a request using HTTP Basic auth with the test user email and password to get the token.

```
$ curl --user "admin@example.com:gophers" http://localhost:3000/v1/users/token
```

I suggest putting the resulting token in an environment variable like `$TOKEN`.

```
$ export TOKEN="COPY TOKEN STRING FROM LAST CALL"
```

### Authenticated Requests

To make authenticated requests put the token in the `Authorization` header with the `Bearer ` prefix.

```
$ curl -H "Authorization: Bearer ${TOKEN}" http://localhost:3000/v1/users
```
