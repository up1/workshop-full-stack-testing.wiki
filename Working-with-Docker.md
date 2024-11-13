# Working with Docker
* Auth service with PostgreSQL
* Initial database and test data with Docker
* TestContainer

## Step 1 :: Initial Database with Docker

```
$docker compose -f docker-compose-pg.yml build db
$docker compose -f docker-compose-pg.yml up -d db

$docker compose -f docker-compose-pg.yml ps
NAME          IMAGE         COMMAND                  SERVICE   CREATED          STATUS                    PORTS
nodejs-db-1   postgres:13   "docker-entrypoint.s…"   db        23 seconds ago   Up 22 seconds (healthy)   5432/tcp
```