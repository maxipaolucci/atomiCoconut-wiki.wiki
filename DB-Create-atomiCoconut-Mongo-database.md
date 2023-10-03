# Setup atomiCoconut MongoDB

1. Access mongo container shell: 
    ```shell
    docker exec -ti atomicoconut-mongo-1 /bin/bash
    ```
1. Initialize mongo command line: 
    ```js
    mongosh --port 27017 -u [MONGO_ROOT_USER] -p [MONGO_ROOT_PASSWORD] --authenticationDatabase admin`
    ```
   Where: 
   - MONGO_ROOT_USER is the username set in the mongo container section in the docker-compose.yml file and in .env file.
   - MONGO_ROOT_PASSWORD is the password set in the mongo container section in the docker-compose.yml file and in .env file.
1. Create a db user is required to connect and manage the db
    1. Create a db: 
        ```js
        use atomicoconut_dev
        ```
    2. Create a user:
        ```js
        db.createUser({ user: `[DB_DEV_USER]`, pwd: `[DB_DEV_PASSWORD]`, roles: [{ role: `readWrite`, db: `atomicoconut_dev` }]})
        ```
       Where: 
       - DB_DEV_USER the username of the db. Defined in connection string to db in .env file.
       - DB_DEV_PASSWORD the password of the db. Defined in connection string to db in .env file.

1. Restart docker containers to take configuration at startup
    1. stop running containers with **ctrl+c**
    1. run: 
        ```shell
        docker-compose up
        ```

### Optional to load some backup data into the container if you have:
1. Access the server container shell: 
    ```shell
    docker exec -ti atomicoconut-acserver-1 sh
    ```
1. Run: 
    ```shell
    npm run loadData dev dev
    ```
   See documentation for managing data [here](./DB-Backup-load-and-delete-data)
