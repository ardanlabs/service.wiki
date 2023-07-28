## Required Software and Installation Instructions

### Makefile
The instructions for installing all the tooling and dependencies can be found in the `makefile`. However, before reading the `makefile` please make sure the following is installed and working.

### Golang
The minimum supported version of Go is `1.18`. To upgrade your installation of Go, see the [documentation](https://golang.org/doc/install).

### Docker
This project uses Docker and it's required to run this software on your local machine. Information on installing Docker can be found [here](https://docs.docker.com/install/).

***** Your settings should provide Docker with three (3) CPUs at the very least. *****

To modify the number of CPUs, use the docker desktop management interface, select _Preferences_, then _Resources_, and _Advanced_ as shown here. Select the number of CPUs, and click _Apply & Restart_ to restart the docker service.

![docker mac desktop showing advanced preferences.](https://docs.docker.com/desktop/mac/images/menu/prefs-advanced.png)

On Windows with the [WSL2 backend](https://docs.docker.com/desktop/windows/wsl/) modifications of the number of CPUs and other runtime configuration is managed via the [`.wslconfig` file](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#configure-global-options-with-wslconfig). To change the number of CPUs, add the following entry, and restart the service.

```
[wsl2]
processors=3
```

On Linux, the default scheduler does not have any constraints. To set limits and other constraints, see [the documentation](https://docs.docker.com/config/containers/resource_constraints/).