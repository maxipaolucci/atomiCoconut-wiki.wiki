# Troubleshootings

## Nginx & Spot instances replacement
When a spot instance it taken from us and AWS provides a new one, this will probably make that the NGINX docker image die and not come up again even when we manually start it. This could happen because we are running a bunch of scripts that get resources from S3 and setups HTTPS certificates and cronjobs using .ebextenxions when we create the ElaticBeanstalk environment and deploy the sample app for the first time. So when AWS provides the new instance and redeploy the app, it is missing all these ebextensions config and many files required by NGINX won't be there. 
To fix the issue will be required to delete the cloudformation stack and deploy it again. 

## HTTP Certificates expiring
This could happen when the `certbot` container is down.
1. Check the container is up with: 
    ```
    docker ps
    ```
1. If not then:
    - If the `start_certbot_renew.sh` script **IS** present in the EC2 instance under the `/home/ec2-user` directory :
      1. Restart the process by restarting the cerbot container: 
          ```
          sh start_certbot_renew.sh
          ```
      1. Follow this [steps](./HTTPS-Setup#force-a-https-certificate-renew) to check for new certificates and restart NGINX.

    - If the script **IS NOT** present then we probably need to redeploy the whole environment due to something similar to what was described in [Nginx & Spot instances replacement](#nginx--spot-instances-replacement)
