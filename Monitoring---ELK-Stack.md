## Design
[Chart ELK Stack](https://app.diagrams.net/#G17CgIyGxMB1l1gzfqgc-maq4dZfi_k55Y)

## Containers generating logs
* **acserver** \
Using winston logs for rotation at certain file size defined by env variable LOG_SIZE.\
Logs are generated in a directory called `logs`. Once the log excedes the size threshold (LOG_SIZE) it is renamed and move to a directory called logs-old in the container. \
\
  **Volumes:** 
    * Testing & Prod: /app/logs-old (container) --> /home/ec2-user/logs-bkp/server (ec2 instance) 
    * Development: /app/logs-old (container) --> elk/logs/server/development 

  **Env. variables:** 
    * LOG_SIZE: Default to 100k. The size of the log file before a rotation will be made by logger.
    * LOG_ROTATION_FRECUENCY: Default to 59. The frecuency (in minutes) that will trigger a rotation if size wasn't exceded. 
    * LOGGER_ENABLED: Default false. Whether log into files is enabled or disabled. 

  **Cron jobs:** 
    * `*/${process.env.LOG_ROTATION_FRECUENCY} * * * *` > This cron rotates logs after the specified amount of minutes. \
    **NOTE: there is no cron to rotate the logs on size, this is done automatically by NodeJS Winston Logger**

* **nginx** \
Using nginx log solution (access.log & error.log). Rotated using **logrotate** at certain file size. Check `/etc/logrotate.d/nginx` file for rotating configuration. \
Logs are generated in a directory called `/var/log/nginx`. A cron setup to run every M minutes (look cron section below) checks if the logs excedes the size threshold (LOG_SIZE env var.), and if they do then the log is renamed and moved by logrotate to a directory called `/var/log/nginx/old` in the container and then (by the postscript in logrotate config) it is copied to `var/log/nginx/logs-bkp` still in the container. \
Empty files are not rotated, the configuration check that using pre/postrotate scripts. \
\
  **Volumes:** 
    * Testing & Prod: /var/log/nginx/logs-bkp (container) --> /home/ec2-user/logs-bkp/nginx (ec2 instance)
    * Development: /var/log/nginx/logs-bkp (container) --> elk/logs/nginx/development 

  **Env. variables:** 
    * LOG_SIZE: Default to 100k. The size of the log file before a rotation will be made by logger. 

  **Cron jobs:** 
    * `*/2 * * * * /usr/sbin/logrotate /etc/logrotate.d/nginx` > Runs every M minutes (hardcoded in dockerfile) to check if a rotation is needed based in (log file > $LOG_SIZE) 
    * `*/59 * * * * /usr/sbin/logrotate -f /etc/logrotate.d/nginx` > Run every N minutes to force a rotation if nothing exceeds the $LOG_SIZE limit \
  Check the crons with `crontab -l` \
  Check cron logs in `cat /var/spool/mail/mail` 

## AWS
There is a cron in the EC2 instance (run `crontab -l` to list it) config as: `echo "*/2 * * * * sh backup_logs.sh $BUCKET_NAME $ENVIRONMENT_TYPE"` \
This cron runs every 2 minutes and basically **moves** all the logs collected at the moment in `/home/ec2-user/logs-bkp` (except nginx error logs) to the Elastic Beanstalk S3 bucket under the atomiCoconut-$ENVIRONMENT folder. \
**NOTE: All the nginx error logs are deleted as they are not being used currently.** \
Once the files are in S3 they can be downloaded to send them to a host running Filebeat/Logstash/ES to be digested. \
To check the cron logs run ` cat /var/spool/mail/ec2-user` 

## Local computer
In local computer there is ElasticSearch and Kibana installed locally. To start them do: 
* ElasticSearch: `./ES_HOME_DIR/bin/elasticsearch`  \
This one shoud be started before starting kibana. If it is the first time it is started ever, do the [geo-point mapping detailed below](./Monitoring---ELK-Stack#add-geo-point-mapping-template-to-elasticsearch-to-properly-treat-geoiplocation-as-a-geopoint).
* Kibana: `./KIBANA_HOME_DIR/bin/kibana`
* awscli: This is a container in charge of sync the S3 repository in AWS with the local repository of logs in this computer (elk/logs). Consist on a cronjob that runs every $S3_SYNC_FRECUENCY_MIN minutes (env var) and sync the directories downloading any new content from S3.

### Add geo-point mapping template to ElasticSearch to properly treat geoip.location as a geopoint
This is needed to be done once when install or download ES for the first time
1) Go to Kibana dev tools
2) Run:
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

There is also Filebeat and Logstash. To start them go to `./elk` dir in aco project and run `docker compose up`. \
When these services are up Filebeat start reading any file in the .elk/logs/[SERVICE], for more detail check filebeat.yml in `./elk` dir, and sends the logs to Logstash, Logstash then send them to local Elasticsearch instance. 

The **development** environment automatically, using volumes, puts all logs in the ./elk/logs/[SERVICE] directory to made them available for Filebeat. \
For **testing** and **production** environments instead, the logs needs to be downloaded from S3 log backup directories into the local computer in order to be able to send them to the ./elk/logs/[SERVICE] directory to be digested by Filebeat. \
To do this there is a docker container that needs to be started. Go to ./aws dir in project and run `docker compose up`. \
This will start a cron

## Force a log rotation manually
Sometimes we can't wait for the logs to get a size of $LOG_SIZE or wait $LOG_ROTATION_FRECUENCY to get the latest logs in ElasticSearch. If this is the case then we can manually trigger a rotation both on acserver and nginx containers doing: 

* **acserver**: `curl --request GET 'https://testingss.atomicoconut.com/api/system/triggerLogRotation' --header 'Accept: application/json' --header 'Authorization: Bearer [TOKEN]'` \
where: 
  * TOKEN: is the token get back from server calling login endpoint 
* **nginx**: Access the container and run `sh force_backup_logs.sh [ENVIRONMENT]` \
where: 
  * ENVIRONMENT: Use "" for production or "testing" for testing. 

## Summary to digest logs all the way to Elasticsearch do:
1. Start Elasticsearch: run `./ES_HOME_DIR/bin/elasticsearch`
2. Start Kibana: run `./KIBANA_HOME_DIR/bin/kibana`
3. Start Filebeat and Logstash: go to `./elk` and run `docker compose up` (check section below in how to clean Filebeat reading offsets and ES indices to start from a clean ELK stack when needed) 

### Development
4. Start dev stack: go to `./atomiCoconut` and run `docker compose up`

### Testing and production
4. Start aws-cli stack (to sync S3 logs): go to `./aws` and run `docker compose up`

## How to clean up Elasticsearch and Filebeat reading offsets
1. Manually remove the indices in ES. Go to Dev console in Kibana and run:
  a. `GET /_cat/indices`  to list all the indices
  b. `DELETE /index_name` to remove an index
  Or from the Kibana UI go to the Stack management section and select all indices and the remove

2. Stop the stack containers (filebeat and logstash) if running doing CTRL+C
3. Empty the `./elk/filebeat/data` directory (keep the data folder)
4. Start the containers again: in `./elk` run `docker compose up`
