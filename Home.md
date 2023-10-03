Welcome to the atomiCoconut wiki!

Live site: http://atomicoconut.com

Set up dev environment using docker-compose
1. Clone this repo: https://github.com/maxipaolucci/atomiCoconut.git
1. In the root directory create a .env with the proper environment variables required by the project. Ask the administrator for this.
1. In the main directory of the repository run: 
  ```shell
  docker compose up
  ```

Once all the containers are up and running we can access the development environment in the brower at:
- atomiCoconut dev environment: http://localhost:2222
- Mongo Express UI (to easily explore the DB): http://localhost:8081

[Now we create the atomiCoconut DB with Mongo](./DB-Create-atomiCoconut-Mongo-database)