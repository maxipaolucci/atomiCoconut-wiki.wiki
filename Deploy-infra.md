# atomiCoconut-infra
Infrastructure resources for atomiCoconut

## Deploy atomiCoconut infra and app
### Terraform
1. Create all app ssm parameters manually in Parameter Store (run this step only once)

1. Deploy/Update/Destroy: 
    - Using the atomiCoconut CLI (recommended)
        
        - **Pre-requisites**: If required install dependencies
            1. Go to `atomiCoconut-infra/cli` directory
            2. Run
                ```
                pip3 install -r requirements.txt
                ```
        1. Run
            ```
            aco
            ```
            >**Note**: an alias was setup in ~/.zshrc to allow this

    - Manually run terraform commands
        1. Go to `atomiCoconut-infra/terraform/aco` directory
        1. Init terraform 
            - For testing (`testing`)
                ```
                terraform init -backend-config=testing.backend.tfvars
                ```
            - For prod (`production`)
                ```
                terraform init -backend-config=production.backend.tfvars
                ```
        1. Deploy/Update
            1. Terraform plan
                - For testing (`testing`)
                    ```
                    terraform plan -var-file=testing.tfvars
                    ```
                - For prod (`production`)
                    ```
                    terraform plan -var-file=production.tfvars
                    ```
            1. Terraform apply
                - For testing (`testing`)
                    ```
                    terraform apply -var-file=testing.tfvars
                    ```
                - For prod (`production`)
                    ```
                    terraform apply -var-file=production.tfvars
                    ```
        1. Destroy
            1. Check the current `tfstate` environment
                ```
                cat .terraform/terraform.tfstate
                ```
            1. If you need to change the state environment (otherwise skip this) run the terraform init command detailed above
            1. Finally
                ```
                terraform destroy
                ```

### CloudFormation (is preferred to use the Terraform way)
1. Create all app ssm parameters manually in Parameter Store (run this step only once)
1. In the root directory of this repo run:
    - Testing:
      ```
      # if the stack already exist and you want to delete it
      aws cloudformation delete-stack --stack-name atomiCoconut-testing
      
      # check deletion progress
      aws cloudformation list-stacks --stack-status-filter DELETE_IN_PROGRESS | jq

      # deploy
      aws cloudformation create-stack --stack-name atomiCoconut-testing --capabilities CAPABILITY_NAMED_IAM CAPABILITY_AUTO_EXPAND --template-body file://elastic-beanstalk-aco-env.yml --parameters ParameterKey=DeployHttpsCertsFromBkp,ParameterValue=true ParameterKey=MaxDbBkpKept,ParameterValue=10 ParameterKey=EBEnableEC2SpotInstances,ParameterValue=true ParameterKey=EnableNodeJsLogger,ParameterValue=true ParameterKey=NodeJSLogSize,ParameterValue=100k ParameterKey=NodeJSLogRotationFrecuency,ParameterValue=59 | jq
      
      # check deployment progress
      aws cloudformation list-stacks --stack-status-filter CREATE_IN_PROGRESS | jq
      ```
    - Production:
      ```
      # if the stack already exist and you want to delete it
      aws cloudformation update-termination-protection --stack-name atomiCoconut-production --no-enable-termination-protection
      aws cloudformation delete-stack --stack-name atomiCoconut-production
      
      # check deletion progress
      aws cloudformation list-stacks --stack-status-filter DELETE_IN_PROGRESS | jq

      # deploy
      aws cloudformation create-stack --stack-name atomiCoconut-production --capabilities CAPABILITY_NAMED_IAM CAPABILITY_AUTO_EXPAND --template-body file://elastic-beanstalk-aco-env.yml --enable-termination-protection --parameters ParameterKey=EBEnvironmentType,ParameterValue=production ParameterKey=PusherSecret,ParameterValue=/maxipaolucci/aco/production/pusher/secret ParameterKey=PusherKey,ParameterValue=/maxipaolucci/aco/production/pusher/key ParameterKey=PusherAppId,ParameterValue=/maxipaolucci/aco/production/pusher/appid ParameterKey=Database,ParameterValue=/maxipaolucci/aco/production/atlasdb/connectionstring ParameterKey=DeployHttpsCertsFromBkp,ParameterValue=true ParameterKey=EBEnableEC2SpotInstances,ParameterValue=true ParameterKey=RepoBranch,ParameterValue=master ParameterKey=EnableNodeJsLogger,ParameterValue=true ParameterKey=NodeJSLogSize,ParameterValue=100k ParameterKey=NodeJSLogRotationFrecuency,ParameterValue=59 | jq
      
      # check deployment progress
      aws cloudformation list-stacks --stack-status-filter CREATE_IN_PROGRESS | jq
      ```
## Deploy configuration files
### Terraform
There is a CodeBuild process running everytime we commit and push changes to `atomiCoconut-infra` repository in the `master` branch. It updates all configuration files in AWS S3.

CodeBuild is using the `buildspec.yml` file in this repo which pretty much runs the `upload-all-to-s3.sh` script.

To manage the infra resources of this pipeline just use basic terraform commands
1. Go to `atomiCoconut-infra/terraform/aco-infra` directory
1. Run terraform commands
    ```
    terraform init #only once
    terraform plan
    terraform apply
    terraform destroy
    ```

>**Note**: In case this pipeline stops working we can still do it manually following the next steps.

### Manually (not required as there is an automated deployment happening detailed above)
Just in case the CodeBuild project fails and we need to upload changes to the config files manually use this guide.

1. In your local terminal run: 
    - `./upload-sample-app-to-s3.sh` (only when changes are added to atomiCoconut/.ebextensions/* | atomiCoconut/.platform/* | docker-compose-beanstalk.yml )
    - `./upload-conf-certbot-to-s3.sh` (only when changes are added to the certbot dir)
    - `./upload-config-files-to-s3.sh` (only when changes are added to the config-files dir)
    - `./upload-nested-stacks-to-s3.sh` (only when changes are added to the nested-stacks or nested-stacks-aco dirs)
    - OR JUST DO `./upload-all-to-s3.sh` to upload the all of the above
