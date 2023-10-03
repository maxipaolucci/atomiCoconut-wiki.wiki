Depending on how do you want to test the app or where do you want to deploy it angular provides some config for the **ng build** command:
Access the client container: `docker exec -ti [client_container_id] sh`

### Build the client app for development environment (or localhost):
Run one of this options:
- to use dev environment config file and watch for changes: `ng build --watch=true --poll=1000`
- dev mode no watchers: `ng build`
- to build using testing environment config file: `ng build -e=testing --watch=true --poll=1000`
- to build using prod environment config file: `ng build -e=prod --watch=true --poll=1000`

Here we provided different options to build the app using different configuration files with the -e parameter 

### BUILD client app for testing environment (e.g.:AWS testing)
Run: `ng build --configuration=testing`

### BUILD client app for production environment (e.g.: AWS prod)
Run: `ng build --prod`

**NOTE**: To test this PROD build in "localhost" we need to change the property **NODE_ENV=development** to "production" in .env file

