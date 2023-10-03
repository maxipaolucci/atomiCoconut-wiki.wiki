1. EC2 - enable inbound port TCP 22 in VPC group for ElastikBeanStalk env \
1. EC2 - create a key pair in the EC2 instance \
1. ElasticBeanStalk - configuration > security. In section VM permissions select the keypair created in EC2 and assign to the aws-elastikbeanstalk-ec2-role and save \
1. EC2 - the step 2 will automatically download a keypair.pem file. Save it in some folder, in mac could be ~/.ssh \
    - In **mac** copy that file to ~/.ssh and use it with: `ssh -i [path/to/key-pair.pem] ec2-user@[ec2 instance public dns | ip]`
