## Required Software and Keys

The follows items are required to build and run the services associated with the project.

### Docker
This project uses Docker and it's required to run this software on your local machine. Information on installing Docker can be found [here](https://docs.docker.com/install/).

### Staticcheck
This project uses Staticcheck as the linter for code correctness and Go idioms. Running tests will require the use of Staticcheck. Information on installing Staticcheck can be found [here](https://staticcheck.io/docs).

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

## Running Tests

With Docker installed, navigate to the root of the project and run the test suite.

```
$ cd $HOME/code/service
$ make test
```