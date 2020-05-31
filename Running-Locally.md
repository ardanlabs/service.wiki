## Makefile

A `makefile` has been provide to allow for the building, running, and testing the project. It is accessible from the root of the project.

```
$ cd $HOME/code/service
```

## Commands

### `make run-local`

This command will leverage Docker Compose to run all the databaseThe first time you run this command, Docker will download the required image for the database. The command will also create a schema in the database and seed the database with test data.

```
$ make run-local
```

That is equivalent to running.

```
$ make up-local
$ make seed-local

docker run -it -d -p 5432:5432 postgres:11.1-alpine
go run ./cmd/sales-admin/main.go --db-disable-tls=1 seed
```

### `make down-local`

This command will shutdown the running database container.

```
$ make down-local

docker stop $(shell docker ps -aq)
docker rm $(shell docker ps -aq)
```

### `make sales-local`

This command will start the `sales-api` running against the local database.

```
$ make sales-local
```

## Authenticated Requests

Before any requests can be made you must acquire an auth token. Make a request using HTTP Basic auth with the test user email and password to get the token.

```
$ curl --user "admin@example.com:gophers" http://localhost:3000/v1/users/token
```

I suggest putting the resulting token in an environment variable like `$TOKEN`.

```
$ export TOKEN="COPY TOKEN STRING FROM LAST CALL"
```

To make authenticated requests put the token in the `Authorization` header with the `Bearer ` prefix.

```
$ curl -H "Authorization: Bearer ${TOKEN}" http://localhost:3000/v1/users
```
