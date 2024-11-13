# [Working with Docker](https://github.com/up1/workshop-full-stack-testing/tree/main/nodejs/auth-service-pg)
* Auth service with PostgreSQL
* Initial database and test data with Docker
* [TestContainer with NodeJS](https://node.testcontainers.org/)

## Step 1 :: Initial Database with Docker
* Create database server
* Initial data for test

```
$docker compose -f docker-compose-pg.yml build db
$docker compose -f docker-compose-pg.yml up -d db

$docker compose -f docker-compose-pg.yml ps
NAME          IMAGE         COMMAND                  SERVICE   CREATED         STATUS                            PORTS
nodejs-db-1   postgres:13   "docker-entrypoint.s…"   db        3 seconds ago   Up 3 seconds (health: starting)   0.0.0.0:5432->5432/tcp
```

## Step 2 :: Start server
```
$cd auth-service-pg
$npm install

$node server.js
Server is running on port 3001
```

API testing with Postman !!

## Step 3 :: Working with Docker
* Create database server
* Initial data for test
* Start auth service

```
$docker compose -f docker-compose-pg.yml build
$docker compose -f docker-compose-pg.yml up -d

$docker compose -f docker-compose-pg.yml ps
NAME            IMAGE         COMMAND                  SERVICE   CREATED          STATUS                    PORTS
nodejs-auth-1   nodejs-auth   "docker-entrypoint.s…"   auth      21 seconds ago   Up 10 seconds (healthy)   0.0.0.0:3001->3001/tcp
nodejs-db-1     postgres:13   "docker-entrypoint.s…"   db        21 seconds ago   Up 21 seconds (healthy)   0.0.0.0:5432->5432/tcp
```

API testing with Postman again !!

### Delete all containers
```
$docker compose -f docker-compose-pg.yml down
$docker volume prune
```


## Step 4 :: Component testing with Test container
* [PostgreSQL](https://testcontainers.com/modules/postgresql/?language=nodejs)
  * Create tables and data for test
* [Test case](https://github.com/up1/workshop-full-stack-testing/tree/main/nodejs/auth-service-pg/__tests__/component-tests-container)

```
$npm run component-test-container
```