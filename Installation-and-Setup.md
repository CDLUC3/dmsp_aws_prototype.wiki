[<- Home](home)

You will need to install a few things before you're able to build the application. Please note that this system uses Amazon Web Services (AWS) and their [CloudFormation technology](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) to build and manage resources like databases and APIs. You will need to [create an account](https://aws.amazon.com/free) if you do not already have one.

_**Please note that building this application will create resources in your account that will incur charges!**_

## AWS credentials
You must have your [AWS credentials setup on your system](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/setup-credentials.html) in order to build the application and infrastructure.

You will also need to install the [AWS CLI v2](https://aws.amazon.com/cli/)

## AWS resource prerequisites

You will need to create or identify a [Virtual Private Cloud (VPC)](https://aws.amazon.com/vpc/) and both [private and public Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/working-with-subnets.html) to house the resources built by this repository. 

**If you are unfamiliar with setting up VPCs, then we highly recommend getting in touch with your networking team for guidance on how to properly configure it's security settings**

You will also need to have a domain name for your system and create a [Hosted Zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html) for that domain so that the SSL Certificate and [Route53 records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) can be constructed.

We recommend building the above resources with CloudFormation so that you can export the VPC Id, Subnet Ids and Hosted Zone Id as [stack outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) so that they are available to the templates in this repository. If they were not built by Cloud Formation, then you can place them in SSM parameters and update the `config/[env]/*.yaml` files to fetch them from SSM instead of an existing stack (see below for more info on the necessary SSM parameters).

Once you've identified these ids you will need to update the following Sceptre config files: `cert.yaml`, `cognito-api.yaml`, `cognito-ui.yaml`, `config.yaml` and `route53.yaml`

## Sceptre installation and setup

This repository uses [Sceptre](https://docs.sceptre-project.org/3.2.0/) to help manage and orchestrate CloudFormation templates. To install it you should:
- Ensure Python is installed: `python --version`
- Assuming Python is installed, you must then install pipenv (Python package mamnager): `pip install --user pipenv`
- Then install Sceptre: `pip install sceptre`
- Make sure the install was successful: `sceptre --version`

You can update Sceptre (at any time) with the following command: `pip install sceptre -U`

## Install UC3 Sceptre utilities

UC3 manages a Sceptre utilities library that provides resolvers and hooks to make tasks easier. To install the utilities:
- Clone the [uc3-sceptre-utils repository](https://github.com/CDLUC3/uc3-sceptre-utils)
- Build and install the python based resolvers and hooks for Sceptre: `pip install ./`

## Required SSM parameters

The following [SSM parameters](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html) must be setup manually in your AWS account prior to installation. We do not recommend scripting these particular parameters because they contain sensitive information that should not be pushed into this (or your fork's) repository. 

Note that the instructions below use the AWS CLI but you may set them up through the AWS console as well.

`[env]` in the examples below would be changed to the environment you are working in (e.g. 'dev', 'stg', 'prd', 'foo', etc.)

### Administrator Email
Add your administrator email to the SSM parameter store. This email will receive fatal error messages produced by the Lambdas
- Admin email: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/AdminEmail --value "[email]" --type "String"`

### CodeBuild Email
Add your CodeBuild email address to the SSM parameter store. This email will receive the outputs of the build process when CodeBuild runs
- Admin email: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/AdminEmail --value "[email]" --type "String"`

**Note:** After the sqs.yaml stack is created, AWS will send an email addresses you define here. You will need to click the link in that email to confirm both subscriptions!

### VPC, Subnets and HostedZone
If you were unable to define your VPC, Subnets or HostedZone within a CloudFormation template, or were unable to set their Ids as stack outputs, then you will need to add them as SSM parameters.
- VPC Id: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/VpcId --value "[the VPC ID]" --type "String"`
- Hosted Zone Id: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/HostedZoneId --value "[the HostedZone ID]" --type "String"`
- Private Subnet Id (repeat as many times as necessary): `aws ssm put-parameter --name /uc3/dmp/hub/[env]/PrivateSubnet[A]Id --value "[the Subnet ID]" --type "String"`
- Public Subnet Id (repeat as many times as necessary): `aws ssm put-parameter --name /uc3/dmp/hub/[env]/PublicSubnet[A]Id --value "[the Subnet ID]" --type "String"`

### DMPTool RDS Database credentials
The following SSM parameters should be defined prior to the creation of the Pipeline stack:
- DBA Username: `aws ssm put-parameter --name /uc3/dmp/tool/dev/RdsDbaUsername --value "[username]" --type "SecureString"`
- DBA Password: `aws ssm put-parameter --name /uc3/dmp/tool/dev/RdsDbaPassword --value "[password]" --type "SecureString"`

### DMPTool Rails credentials
The following SSM parameters should be defined prior to the creation of the Pipeline stack:
- Rails master.key: `was ssm put-parameter --name /uc3/dmp/tool/dev/RailsMasterKey --value "[master_key]" --type "SecureString"`
- Rails credentials.yaml.enc: `was ssm put-parameter --name /uc3/dmp/tool/dev/RailsCredentials --value "[credentials_enc]" --type "SecureString"`

### EZID Credentials
The following SSM parameters should be defined for integration with EZID for registering DOIs:
- EZID api url (e.g. `https://ezid-stg.cdlib.org/`): `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidApiUrl --value "[url]" --type "String"`
- EZID base url (the prefix for the DOI - e.g. `https://doi.org/`): `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidBaseUrl --value "[url]" --type "String"`
- EZID debug mode: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidDebugMode --value "true" --type "String"`
- EZID pause flag: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidPaused --value "false" --type "String"`
- EZID hosting institution: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidHostingInstitution --value "[name]" --type "String"`
- EZID password: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidPassword --value "[password]" --type "SecureString"`
- EZID shoulder: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidShoulder --value "[shoulder]" --type "String"`
- EZID username: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidUsername --value "[username]" --type "SecureString"`
- EZID paused mode: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidPaused --value "false" --type "Boolean"`

Note: The 'EzidDebugMode' boolean instructs the EzidPublisher Lambda to skip the process of contacting EZID. This can be used when testing DMP record creation. The 'EzidPaused' boolean instructs the EzidPublisher Lambda to stash the work into the EventBus' Archive so that it can be processed at a later date. This is typically used when EZID is going to be offline for a maintenance period.

### External Systems
If you have any external systems that will be communicating with the DMPHub API, you will need to add any OAuth client credentials required by that external system. This will be used when attempting to download DMP PDF documents and/or send updated metadata back to the external system. 

__Note that the `system_key` in the examples below MUST match the PK value for the external system in the Dynamo table. (e.g. the `PROVENANCE#example` DyanmoDB item would result in an ssm parameter of `/uc3/dmp/hub/[env]/example/client_id`). See below for an example Provenance item.
- Client id: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/[system_key]/client_id --value "[username]" --type "SecureString"`
- Client secret: `aws ssm put-parameter --name /uc3/dmp/hub/[env]/[system_key]/client_secret --value "[username]" --type "SecureString"`

You can use `aws ssm get-parameters-by-path --path '/uc3/dmp/hub/[env]/'` to see what parameters have already been set.

Any new parameters should maintain the `/uc3/dmp/hub/[env]/` prefix!

## Accessing the RDS instance to seed the database

We highly recommend spinning up a Cloud9 instance if you need to establish temporary access to the RDS instance. Once your Cloud9 instance has been created, find its EC2 Security Group Id in the AWS console and then edit the RDS DBSecurityGroup in the console and add an inbound rule that allows the Cloud9 Security Group access via port 3306. Once that rule is in place you should be able to connect to the RDS instance via `mysql dmp -h [your RDS instance] -u [your RDS user] -p [your RDS password]`

## Modifying the Sceptre config

Sceptre uses configuration YAML files that work in conjunction with the CloudFormation templates. They allow us to pull in variables from various locations (e.g. SSM, other CloudFormation stacks, etc.) and inject them into the CloudFormation templates as parameters.

The `config/config.yaml` defines the name of your system `project_code: uc3-dmp-hub` which will be used to name your CloudFormation stacks and all of the resources that are created. Change this to suit your needs. It also defines the AWS region you want to work in `region: us-west-2` change this to a more suitable region if necessary.

The `config/[env]/config.yaml` defines variables for the specific environment you are working with. Please review and update this file as needed. 

Note that if you needed to add your VPC, Subnet and/or HostedZone Ids to SSM, then you will need to change how they are relieved in this file. For example: `vpc_id: !stack_output_external cdl-uc3-dev-vpc-stack::vpc` would need to become `vpc_id: !ssm_parameter /uc3/dmp/hub/[env]/VpcId`


## Building/Updating/Deleting the system

Sceptre manages the infrastructure in a hierarchically order. This means that if you try to create a stack whose config file references outputs from another stack, then Sceptre will first try to create the referenced stack(s). When deleting, it does the reverse.

For example if you issue a `sceptre create dev/cloudfront.yaml`, Sceptre will first create cert.yaml, waf.yaml, etc.. If you issue a `sceptre delete dev/cert.yaml`, Sceptre will first delete cloudfront.yaml but will leave waf.yaml alone.

### Creating
Once all of the above steps have been completed, you can build the DMPHub system. 

If this is your first time building the system, then run the following to build out the entire stack:

- `sceptre create [env]/regional/pipeline.yaml` which will build out the CodePipeline that watches the [dmp-hub-ui repository](https://github.com/CDLUC3/dmp-hub-ui), the S3 buckets, and the SSL Cert, WAF, CloudFront Distro, Route53 records which are defined in `[env]/global/`
- `sceptre create [env]/regional/sqs.yaml` builds out the SQS Queue and SNS topics that will be used by the Lambdas to send fatal error emails to the AdminEmail you defined in SSM and the CodeBuild to email the results of the build to the CodeBuildEmail you defined in SSM.
- `sceptre create [env]/regional/eventbridge.yaml` builds out the custom EventBus and Archive which are used by the Lambdas to send messages to other Lambdas (e.g. postDmps Lambda with send an event that triggers the EzidPublisher Lambda).
- `sceptre create [env]/regional/cognito.yaml` builds out the Cognito UserPool and Cognito clients so that they can access the API Gateway created in the next step
- `sceptre create [env]/regional/dynamo.yaml` builds the Dynamo Table and then kicks off the AWS SAM build and deploy for the Lambdas and API Gateway resources.
- `sceptre create [env]/regional/rds.yaml` builds the RDS Database Instance. You should seed the database once it has been created by running: `mysql dmp -h [host] -u [username] -p [password] < [file].sql` (A common approach would be to use a recent `mysqldump`. You can also use a snapshot of an existing RDS instance if available (see the `config/[env]/regional/rds.yaml` file for instructions on using a snapshot to seed the database)

Note that if a stack already exists, Sceptre will skip that stack.

If you need to create a stack individually just specify that template. For example: `sceptre create [env]/[regional|global]/[template].yaml`

### Updating
If the system has already been built and you want to apply a change you have made to one of the config or template files, then run `sceptre update [env]/[config/template].yaml`.

If you need to update a stack individually just specify that template. For example: `sceptre update [env]/alb.yaml`

### Deleting
If you want to delete the entire ecosystem, then run `sceptre delete [env]/s3.yaml`

If you need to delete a stack individually just specify that template. For example: `sceptre delete [env]/alb.yaml`

Note that certain resources will NOT get deleted if they contain content. For example any S3 buckets, ECR repositories and DynamoDB tables. We recommend retaining these in AWS or offload their content (or create a snapshot in the case of Dynamo) before deleting.

EC2 Security Groups are also notoriously difficult to delete in an automated way. You will likely need to manually disconnect the Lambda, CodeBuild and RDS security groups from their associated resources before they can be deleted by CloudFormation