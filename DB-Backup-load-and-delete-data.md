# Manage atomiCoconut MongoDB data

**Note**: This guide assumes that you already been able to clone the repository, start the containers and [setup the atomiCoconut MongoDB](./DB-Create-atomiCoconut-Mongo-database) 

To perform any of the following actions you need first to access the server container shell: 
```shell
docker exec -ti atomicoconut-acserver-1 sh
```

## Backup DB data
To backup data from DB run:
```shell
npm run dumpData [FROM]
```
where **FROM** could be: dev, test, prod (the different db environments defined in .env files)

## load DB Data
Load data needs some already backup data available.

To load data in DB run: 
```shell
npm run loadData [TO] [FROM]
```
where **TO** and **FROM** could be: dev, test, prod. FROM is optional, if not present then FROM == TO.

## Delete DB Data
Delete data from DB. This command will empty the DB. Do a dump before running it to avoid loosing all the data for ever.

Run: 
```shell
npm run deleteData [FROM]
```
where **FROM** could be: dev, test, prod

