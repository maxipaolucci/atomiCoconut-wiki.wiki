# Setup a new environemtn with AWS CloudFormation

1. Open terminal (or CloudFormation in aws console).
1. Create ElasticBeanstalk environment stack using elastic-beanstalk-aco-env.yml in atomiCoconut-infra project.\
   **Using CLI**: >`aws2 cloudformation create-stack --stack-name [STACK_NAME] --template-body file://elastic-beanstalk-aco-env.yml --capabilities CAPABILITY_NAMED_IAM` --parameters [PARAMETERS]\
   Where:
   - STACK_NAME: the desired cloudformation stack name. e.g.: atomiCoconut-testing
   - PARAMETERS: a list of valid parameters (separated by space) to configure the environment with the format ParameterKey=...,ParameterValue=...
    >**NOTE**: If there is already a stack with the same name we can delete it with: >`aws2 cloudformation delete-stack --stack-name [STACK_NAME]`

    >**NOTE 2**: If used the parameter **DeployHttpsCertsFromBkp == true** then **step 4** in this document is not required. Be sure there is a backup of letsencrypt certs tagged latest in the enviroment location in S3

   i.e.
   - **Testing env**: `aws2 cloudformation create-stack --stack-name atomiCoconut-testing --capabilities CAPABILITY_NAMED_IAM --template-body file://elastic-beanstalk-aco-env.yml --parameters ParameterKey=DeployHttpsCertsFromBkp,ParameterValue=true`
   - **Production env**: `aws2 cloudformation create-stack --stack-name atomiCoconut-production --capabilities CAPABILITY_NAMED_IAM --template-body file://elastic-beanstalk-aco-env.yml --enable-termination-protection --parameters ParameterKey=EBEnvironmentType,ParameterValue=production ParameterKey=PusherSecret,ParameterValue=/maxipaolucci/aco/production/pusher/secret ParameterKey=PusherKey,ParameterValue=/maxipaolucci/aco/production/pusher/key ParameterKey=PusherAppId,ParameterValue=/maxipaolucci/aco/production/pusher/appid ParameterKey=Database,ParameterValue=/maxipaolucci/aco/production/atlasdb/connectionstring ParameterKey=DeployHttpsCertsFromBkp,ParameterValue=true`
1. Deploy app manually (uploading the proper zip artifact to the    ElasticBeanstalk environment) or create CICD pipeline with CodePipeline stack using codepipeline-cicd-aco.yml in atomiCoconut-infra project. This pipeline will automatically redeploy whenever something changes in the github repo of the app.\
   **Using CLI**: >`aws2 cloudformation create-stack --stack-name [STACK_NAME] --template-body file://codepipeline-cicd-aco.yml --capabilities CAPABILITY_NAMED_IAM` --parameters [PARAMETERS]\
   Where:
   - STACK_NAME: the desired cloudformation stack name. e.g.: atomiCoconut-testing-codepipeline 
   - PARAMETERS: a list of valid parameters (separated by space) to configure the environment with the format ParameterKey=...,ParameterValue=... \
    >**NOTE**: If there is already a stack with the same name we can delete it with: >`aws2 cloudformation delete-stack --stack-name [STACK_NAME]`\

   i.e.:
     - **Testing env**: `aws2 cloudformation create-stack --stack-name atomiCoconut-testing-codepipeline --capabilities CAPABILITY_NAMED_IAM --template-body file://codepipeline-cicd-aco.yml`
     - **Production env**: `aws2 cloudformation create-stack --stack-name atomiCoconut-master-codepipeline --capabilities CAPABILITY_NAMED_IAM --template-body file://codepipeline-cicd-aco.yml --parameters ParameterKey=EBEnvironmentType,ParameterValue=production ParameterKey=RepoBranch,ParameterValue=master`
1. Access EC2 instance (ssh) and run **ONE OF**:
   - Request certificates to LETSENCRYPT >`./request_letsencrypt_certs.sh [STAGING] [ENVIRONMENT]`\
      Where:
      - STAGING: 0 or 1 (use 1 when testing the script to avoid the limit rate on letsencrypt)
      - ENVIRONMENT: leave empty for prod or "testing" for testing environment
    
    - Load certificates from a backup in S3 >`./retrieve-letsencrypt-from-s3-bkp.sh [ENVIRONMENT] [BKP_DATE]`\
      Where:
      - ENVIRONMENT: empty for prod ("") or "testing" for testing environment
      - BKP_DATE: date of the backup to use in the format YYMMDD 
 