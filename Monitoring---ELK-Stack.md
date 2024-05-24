## Design
[ELK Stack Architecture diagram](https://github.com/maxipaolucci/atomiCoconut-wiki/wiki/Architecture#monitoring---elk-stack)

This is the design [file](https://app.diagrams.net/#G17CgIyGxMB1l1gzfqgc-maq4dZfi_k55Y).

## Containers generating logs
### acserver
Using winston logs for rotation at certain file size defined by env variable `LOG_SIZE`.

Logs are generated in a directory called `logs`. Once the log excedes the size threshold (`LOG_SIZE`) it is renamed and move to a directory called `logs-old` inside the container.

#### Volumes 
- Testing & Prod: `/app/logs-old` (container) => `/home/ec2-user/logs-bkp/server` (ec2 instance) 
- Development: `/app/logs-old` (container) => `elk/logs/server/development` 

#### Env. variables
- `LOG_SIZE`: Default to `100k`. The size of the log file before a rotation will be made by logger.
- `LOG_ROTATION_FRECUENCY`: Default to `59`. The frecuency (in minutes) that will trigger a rotation if size wasn't exceded. 
- `LOGGER_ENABLED`: Default `false`. Whether log into files is enabled or disabled. 

#### Cron jobs 
- `*/${process.env.LOG_ROTATION_FRECUENCY} * * * *`: This cron rotates logs after the specified amount of minutes.

>>**NOTE**: there is no cron to rotate the logs on size, this is done automatically by NodeJS Winston Logger.

### nginx
Using nginx logs solution (`access.log` & `error.log`). Rotated using **logrotate** at certain file size. Check `/etc/logrotate.d/nginx` file for rotating configuration.

Logs are generated in a directory called `/var/log/nginx`. A cron setup to run every `M` minutes (look cron section below) checks if the logs excedes the size threshold (`LOG_SIZE` env var.), and if they do then the log is renamed and moved by **logrotate** to a directory called `/var/log/nginx/old` in the container and then (by the postscript in **logrotate** config) it is copied to `var/log/nginx/logs-bkp` still in the container.

Empty files are not rotated, the configuration checks that by using pre/postrotate scripts.
  
#### Volumes 
- Testing & Prod: `/var/log/nginx/logs-bkp` (container) => `/home/ec2-user/logs-bkp/nginx` (ec2 instance)
- Development: `/var/log/nginx/logs-bkp` (container) => `elk/logs/nginx/development` 

#### Env. variables 
- `LOG_SIZE`: Default to `100k`. The size of the log file before a rotation will be made by logger. 

#### Cron jobs 
- `*/2 * * * * /usr/sbin/logrotate /etc/logrotate.d/nginx`: Runs every `M` minutes (hardcoded in dockerfile) to check if a rotation is needed based in (log file > `LOG_SIZE`). 
- `*/59 * * * * /usr/sbin/logrotate -f /etc/logrotate.d/nginx`: Run every `N` minutes to force a rotation if nothing exceeds the `LOG_SIZE` limit.

#### Useful commands
- To list the crons run: 
  ```bash
  crontab -l
  ```
- To read cron logs run: 
  ```bash
  cat /var/spool/mail/mail
  ``` 

## AWS
There is a cron in the EC2 instance (run `crontab -l` to list it) configured as: `*/2 * * * * sh backup_logs.sh $BUCKET_NAME $ENVIRONMENT_TYPE`.

This cron runs every 2 minutes and basically **moves** all the logs collected at this moment in `/home/ec2-user/logs-bkp` (except nginx error logs) to the Elastic Beanstalk S3 bucket under the `atomiCoconut-<ENVIRONMENT>` folder.
>>**NOTE**: All the nginx error logs are deleted as they are not being used currently.

Once the files are in S3 they can be downloaded to be sent to a server running an ELK stack for digestion.

#### Useful commands
- To read cron logs run:
  ```bash
  cat /var/spool/mail/ec2-user
  ```

## ELK Server (Local environment)
In a local server we have ElasticSearch and Kibana installed.

### ElasticSearch
Should be started before starting kibana. If it is the first time it is started ever, setup the [geo-point mapping](./Monitoring---ELK-Stack#add-geo-point-mapping-template-to-elasticsearch-to-properly-treat-geoiplocation-as-a-geopoint) as detailed below.

#### Add geo-point mapping template to ElasticSearch to properly treat geoip.location as a geopoint

>>**NOTE**: This is needed to be done once when install or download ElasticSearch for the first time.

1. Go to Kibana dev tools
1. Run:
    ```json
    PUT _template/geotemplate   
    {
      "index_patterns": [
        "nginx-access-*"   
      ],
      "settings": { },
      "mappings": {
        "properties": {
          "geoip.location":{
            "type": "geo_point"
          }
        }
      }
    }
    ```

### Filebeat and Logstash
There is also Filebeat and Logstash. The first reads logs files in the `elk/logs/<SERVICE>/<ENVIRONMENT>` directory, log by log and sends them to Logstash (for more detail check filebeat.yml in `elk` directory). 

Logstash process each log, makes required format transformations and finally sends them to ElasticSearch.

### Handling logs files
#### Development
This local docker environment, using volumes, puts all logs in the `elk/logs/<SERVICE>/development` directory to made them available to Filebeat.

#### Testing and Production
There is a single container stack (`aws` directory in local ELK server) in charge of syncing the S3 bucket contents in AWS with the local directory of logs (`elk/logs/<SERVICE>/<testing|production>`) in this ELK server. It consist on a cronjob that runs every `S3_SYNC_FRECUENCY_MIN` minutes and syncs the directories downloading any new content from S3. 

## Start ELK server stack
1. Start Elasticsearch
    ```bash
    ./elasticsearch/elasticsearch-7.13.1/bin/elasticsearch
    ```
1. Start Kibana
    ```bash
    ~/elasticsearch/kibana-7.13.1-darwin-x86_64/bin/kibana
    ```
1. Start Filebeat and Logstash. In `elk` directory
    ```bash
    docker compose up
    ```
1. To start the processes to move logs to `elk` directory:
    - **Development**: Start dev stack. Go to `atomiCoconut` directory
      ```bash
      docker compose up
      ```
    - **Testing and Production**: Start aws-cli stack. Go to `aws` directory
      ```bash
      docker compose up
      ```

### Access UI
- [ElasticSearch](http://localhost:9200)
- [Kibana](http://localhost:5601)

## Troubleshoting
### Force a log rotation manually
Sometimes we can't wait for the logs to get a size of `LOG_SIZE` or wait `LOG_ROTATION_FRECUENCY` to get the latest logs in ElasticSearch. If this is the case then we can manually trigger a rotation both on `acserver` and `nginx` containers doing: 

#### acserver 
  ```bash
  curl --request GET 'https://<DOMAIN>/api/system/triggerLogRotation' --header 'Accept: application/json' --header 'Authorization: Bearer <TOKEN>'
  ```
  where:
  - DOMAIN: one of `localhost:2222`, `testingss.atomicoconut.com` or `www.atomicoconut.com`
  - TOKEN: is the token get back from server calling `login` api endpoint. 

#### nginx 
Access the container and run 
```bash 
sh force_backup_logs.sh <ENVIRONMENT>
```
where: 
- ENVIRONMENT: Use "" for production or "testing" for testing.

### Clean up Elasticsearch and Filebeat reading offsets
1. Manually remove the indices in ES. Go to Dev console in Kibana and run
    1. `GET /_cat/indices`  to list all the indices.
    1. `DELETE /index_name` to remove an index.
  
    Or from the Kibana UI go to the Stack management section and select all indices and the remove.

2. Stop the stack containers (filebeat and logstash) if running doing `CTRL+C` in the `elk` directory.
3. Empty the `elk/filebeat/data` directory (but keep the `data` folder)
4. Start the containers again: in `elk` by run 
    ```bash
    docker compose up
    ```
