## AWS Serverless Application Model (SAM)

The DMPTool uses AWS Lambda functions in three different ways:
1. **API Lambdas** - act as endpoints for the REST API. They serves as an interface for interacting with the JSON for DMP records stored in DynamoDB
2. **Lambdas triggered by events** - these functions listen for messages posted to the AWS EventBus by the API Lambdas. They provide a way to perform tasks in an async manner
3. **Scheduled events** - these functions are kicked off by scheduled rules in the AWS EventBus

There are 2 main categories of 

## API Lambda Functions

- **ValidateDmp**
- **GetDmps**
- **PostDmps**
- **GetDmp**
- **PutDmp**
- **DeleteDmp**

- **PostNarratives**
- **PostCitations**

- **GetAwardsCrossref**
- **GetAwardsNih**
- **GetAwardsNsf**

### Building and Deploying

## Triggered Lambda Functions

- **Citer**
- **EzidPublisher**
- **DmpIndexer**
- **DataCiteHarvester**

We are in the process of transitioning these Lambdas out of the directory that hosts the API Lambdas so that they can be built and deployed separately without impacting the API. Please note the difference in the Build/Deploy section below

### Building and Deploying

## Scheduled Lambda Functions

- **HavestableDmps**

### Building and Deploying

## Lambda Layers

- **Lambda Layer for API**
- **Lambda Layer for Standalones**

### Building and Deploying

## Ruby Gems

- **uc3-api-core**
- **uc3-api-citation**
- **uc3-api-cloudwatch**
- **uc3-api-cognito**
- **uc3-api-dynamo**
- **uc3-api-event-bridge**
- **uc3-api-external-api**
- **uc3-api-id**
- **uc3-api-provenance**
- **uc3-api-s3**

### Building and Deploying

