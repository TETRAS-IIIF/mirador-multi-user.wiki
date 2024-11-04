# Migration

You must create **AND** execute a migration for **EVERY** change in entities.

## Create a migration

- run the app with `docker compose up`
- connect to backend docker with `docker exec -it <name-of-your-backend-container> /bin/sh`
- run `npm run typeorm:generate-migration --name=<name-of-the-migration>`

## Execute migrations 

- `docker compose up`
- connect to backend docker with `docker exec -it <name-of-your-backend-container> /bin/sh`
- `cd /app`
- `npm run typeorm migration:run -- -d ./src/config/dataSource.ts` 

# Troubleshooting 

## Recreate Db in production 
Execute this comands into the backend docker :
- `npm run typeorm:generate-migration --name=db-init`
- `npm run typeorm migration:run -- -d ./src/config/dataSource.ts` 
