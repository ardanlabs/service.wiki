## Required Software and Keys

The following items are required to build and run the services associated with the project.

### Golang
The minimum supported version of Go is `1.18`. To upgrade your installation of Go, see the [documentation](https://golang.org/doc/install).

### Docker
This project uses Docker and it's required to run this software on your local machine. Information on installing Docker can be found [here](https://docs.docker.com/install/).

Your settings should provide Docker 4 CPUs at the very least.  To modify the number of CPUs, use the docker desktop management interface, select _Preferences_, then _Resources_, and _Advanced_ as shown here. Select the number of CPUs, and click _Apply & Restart_ to restart the docker service.

![docker mac desktop showing advanced preferences.](https://docs.docker.com/desktop/mac/images/menu/prefs-advanced.png)

On Windows with the [WSL2 backend](https://docs.docker.com/desktop/windows/wsl/) modifications of the number of CPUs and other runtime configuration is managed via the [`.wslconfig` file](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#configure-global-options-with-wslconfig). To change the number of CPUs, add the following entry, and restart the service.

```
[wsl2]
processors=4
```

On Linux, the default scheduler does not have any constraints. To set limits and other constraints, see [the documentation](https://docs.docker.com/config/containers/resource_constraints/).

### Staticcheck
This project uses `staticcheck` as the linter for code correctness and Go idioms. Running tests will require the use of `staticcheck`. Information on installing `staticcheck` can be found [here](https://staticcheck.io/docs).

### Go Vulnerability
This project uses `govulncheck` for vulnerability management. Running tests will require the use of `govulncheck`.
Information on installing `govulncheck` can be found [here](https://go.dev/security/vuln).

## Downloading The Project

You can use the traditional `go get` command to download this project into your configured [GOPATH](https://www.ardanlabs.com/blog/2016/05/installing-go-and-your-workspace.html).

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