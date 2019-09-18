## Requirements

This project contains two services and uses 3rd party services such as MongoDB and Zipkin. Docker is required to run this software on your local machine.

## Downloading The Project

You can use the traditional `go get` command to download this project into your configured [GOPATH](https://www.ardanlabs.com/blog/2016/05/installing-go-and-your-workspace.html). For this to work, Go Modules needs to be turned off. Your other options is to use the clone command of your VCS tooling and clone the project anywhere on disk.

```
$ GO111MODULE=off go get -d gitHub.com/ardanlabs/service
```

## Installing Docker

Once the project is cloned, it is important to validate the installation. This project requires the use of Docker since images are created and run in a Docker-Compose environment.

[Installing Docker](https://docs.docker.com/install/)

If you are having problems installing docker reach out or jump on [Gopher Slack](http://invite.slack.golangbridge.org/) for help.

## Running Tests

With Docker installed, navigate to the root of the project and run the test suite.

```
$ cd $GOPATH/src/github.com/ardanlabs/service
$ make test
```

You will need to wait for Docker to pull 3rd party images and then the tests should begin. If the tests fail, contact Bill Kennedy at bill@ardanlabs.com

## Building And Running

A `makefile` has also been provide to allow building, running and testing the software easier.

### Building The Project

Navigate to the root of the project and use the `makefile` to build all of the services.

```
$ cd $GOPATH/src/github.com/ardanlabs/service
$ make all
```

### Running the project

Navigate to the root of the project and use the `makefile` to run all of the services.

```
$ cd $GOPATH/src/github.com/ardanlabs/service
$ make up
```

The `make up` command will leverage Docker Compose to run all the services, including the 3rd party services. The first time you run this command, Docker will download the required images for the 3rd party services.

Default configuration is set for the developer environment which should be valid for most systems. Use the `docker-compose.yaml` file to configure the services differently if necessary. 

Contact Bill Kennedy at bill@ardanlabs.com if you are having issues getting the project running.

### Stopping the project

You can hit <ctrl>C in the terminal window running `make up`. Once that shutdown sequence is complete, it is important to run the `make down` command.

```
$ <ctrl>C
$ make down
```

Running `make down` will properly stop and terminate the Docker Compose session.

## Making Requests

Once the project is running, you will want to hit the `sales-api` endpoints. The following is required in order to have success web API access.

### Seeding The Database

To do anything the database needs to be defined and seeded with data. This will also create the initial user.

```
$ cd $GOPATH/src/github.com/ardanlabs/service
$ make seed
```

This will create a user with email `admin@example.com` and password `gophers`.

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
