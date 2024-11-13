# Working with Docker
* Auth service with PostgreSQL
* Initial database and test data with Docker
* TestContainer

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