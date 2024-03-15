## Setup HTTPS on aCo EC2 instance using **Certbot** and **Letsencrypt**.
- The certbot image versions tested at the time of writing this document were:
    - 1.3.0 (15-04-2020)
    - 2.9.0 (25-02-2024)

    To check the certbot version run in a local console (and this will use the certbot image downloaded by docker-commpose when it was started): 
    ```
    docker run -ti certbot/certbot certbot --version
    ```

The https technique applied was the one detailed in this [Medium post](https://medium.com/@pentacent/nginx-and-lets-encrypt-with-docker-in-less-than-5-minutes-b4b8a60d3a71)

Apart from all the configuration for the different environments in the `nginx` directory, `docker-compose.yml` and `docker-compose-beanstalk.yml` of the aCo app project the following steps describe the approach to make it easier to deploy to the cloud (AWS testing and prod envrironments).

## How is implemented and how to manual setup it (old)
This mechanism was before having automation and could be useful to regenerate certificates from a local computer if necessary at any point.
In case the dummy certificates of something in the automated pipeline stop working.

### Prerequisites:
1. Configure AWS Route 53 with one A and one AAAA alias pointing to the production environment and the same for testing environments
    >**Note**: If deploying with **Terraform or CloudFormation** template then this is not required

### Steps
**NOTE**:If deploying with **Terraform or CloudFormation** template then first 4 steps are not required, they will be done automatically.
1. Setup nginx to listen on ports 80 and 443
1. Download a dummy certificates from letscrypt to allow nginx server start. It will need certificates to do so.
    > **Note**: To avoid repeat step 1 and 2 in the future we package the dummy certificates (always the same becouse they are dummy), among a bunch of other useful scripts, in a bundle called **conf-certbot.zip** and uploaded it to **S3**. So there is no need to repeat these two steps again the in future.
1. Once **conf-certbot.zip** is in **S3** we can deploy dummy certificates in **AWS EC2 instance**. (This is required to allow ngnix container start normally in the next step). So, in **EC2 instance** do:
    1. Run
        ```
        aws s3 cp s3://[BUCKET_NAME + PATH]/conf-certbot.zip conf-certbot.zip
        ```
    1. Run
        ```
        sudo rm -rf conf www
        ```
    1. Run
        ```
        unzip conf-certbot.zip
        ```
1. We need to backup certificates in **S3** once a week and setup Nginx to reload every 6hs (in case new certificates are available). For this we will setup two cronjobs in **EC2 instance** using **crontab** command
    - Run: 
        ```
        crontab -e
        ```
        Write the following two lines in the opened editor, save and quit (:wq):
        ```
        0 0 * * 4 sh backup_certbot_certs.sh [bucket_name] [environment]
        0 */6 * * * sh reload_nginx.sh [environment]
        ```
        Where:
        - BUCKET_NAME: the bucket name in **S3**
        - ENVIRONMENT: leave empty for prod or "testing" for testing environment
        > **Note**: To test cronjobs replace the above expressions with */1 * * * *  to run it every minute
    - Check cronjobs were created and started. Run: 
        ```
        crontab -l
        ```
    - Check cronjobs logs. Run: 
        ```
        cat /var/spool/mail/ec2-user
        ```
1. Deploy application to AWS using **AWS CodePipeline**
1. Back in **EC2 instance**:
    1. We will download the real certificates. Using one of these to alternatives: 
        - Directly from Letsencrypt:
            ```
            sh request_letsencrypt_certs.sh [staging] [environment]
            ```
            Where:
            - staging: 0 or 1 (use 1 when testing the script to avoid the limit rate on letsencrypt)
            - environment: leave empty for prod or "testing" for testing environment  
        - From a backup in S3:
            ```
            sh retrieve-letsencrypt-from-s3-bkp.sh [environment] [bkp_date]
            ```
            Where:
            - environment: empty for prod ("") or "testing" for testing environment
            - bkp_date: date of the backup to use in the format YYMMDD 
    1. The previous step will setup certbot to look for new certificates every 12hs (certificates are valid for 3 months). To check the renewal attempts in certbot container run: 
        ```
        docker logs -t [certbot_container_id]
        ```  


### To restore existing HTTPS certificates on EC2 instance (In case we reset the instance and got a new/empty one).

1. Go through the [Prerequisites section](#prerequisites) detailed before applying what is not in the instance anymore
1. In EC2 instance, If conf-certbot.zip is not already there and unzipped in home dir (/home/ec2-user):
    1. Run
        ```
        aws s3 cp s3://[BUCKET_NAME]/certbot/conf-certbot.zip conf-certbot.zip
        ```
    1. Run
        ```
        sudo rm -rf conf www
        ```
    1. Run
        ```
        unzip conf-certbot.zip
        ```
1. Get the latest backup version from *S3* for the proper environment (testing or prod). In **EC2 instance**:
    1. Run
        ```
        aws s3 cp s3://[BUCKET_NAME]/atomiCoconut[ENVIRONMENT]/certbot_certs_backups/certbot-certs-[DATE].tar.gz .
        ```
        Where:
        - BUCKET_NAME: the bucket name in **S3**
        - ENVIRONMENT: leave empty for prod or "testing" for testing environment
        - DATE: is the date in format "yymmdd" of the backup we want to restore, the last one is recommended
    1. Delete everything inside the `/home/ec2-user/conf` and `/home/ec2-user/www` directories without removing the directories. These are volumes of nginx and certbot containers, should not be removed
    1. Run 
        ```
        tar xvfz certbot-certs-[DATE].tar.gz
        ```
    1. Run
        ```
        sh reload_nginx.sh
        ```

## How the automated pipeliene setup HTTPS 
1. When the aCo App is deployed in Elastic Beanstalk, there is a couple of scripts being executed via `.ebextensions` ([check here](https://github.com/maxipaolucci/atomiCoconut/tree/master/.ebextensions))
    - `02-retrieve-letsencrypt-and-certbot-config.config`: retrieves all files, scripts and docker compose files in this [directory](https://github.com/maxipaolucci/atomiCoconut-infra/tree/master/certbot) that were uploaded to S3 and puts them in EC2 /home/ec2-user directory.
    - `03-retrieve-https-certs-from-bkp.config`: executes `retrieve-letsencrypt-from-s3-bkp.sh` which will:
        1. Get the latest version of the certificates that where backup into S3 the last time the testing environment was up. 
        1. Execute `start_certbot_renew.sh` which will look for new certificates and setup a loop to look again every 12 hours.
        1. Execute `reload_nginx.sh` to restart the `nginx` container.
    - `04-setup-cronjobs.config`: this among other stuff will setup a cronjob to restart the `nginx` container (by calling `reload_nginx.sh`) every 6 hours (in case that new certificates were generated at any iteration of the certbot renew loop started earlier with `start_certbot_renew.sh`). Another cronjob is setup to backup certificates once a week by executing `backup_certbot_certs.sh`.

To check the renewal attempts in certbot container run: 
```
docker logs -t [certbot_container_id]
```

> The script `request_letsencrypt_certs.sh` is a mechanism to generate certificates manually. It make use of the certbot container defined in `docker-compose.yml`. But, I assume, this is not used by the automated pipeline.

## Force a https certificate renew

1. check the certbot container logs with: 
    ```
    docker logs -t [certbot_container_id]
    ```
    e.g.: 
    ```
    docker logs -t ec2-user-certbot-1
    ```
1. if needs a renew do: 
    1. Run:
        ```
        docker exec -ti [certbot_container_id] certbot renew
        ```
        e.g.: 
        ```
        docker exec -ti ec2-user-certbot-1 certbot renew
        ```
    1. Backup the new certificate for the next deployment of the environment:
        ```
        sh backup_certbot_certs.sh elasticbeanstalk-ap-southeast-2-782522910439 [environment]
        ```
        Where: 
        - environment: `testing` for testing and empty for `prod`
1. reload nginx container: 
    ```
    sh reload_nginx.sh [environment]
    ```
    Where: 
    - environment: `testing` for testing and empty for `prod`

> **Note**: If the certbot container is down check [here](./Troubleshootings#http-certificates-expiring)

