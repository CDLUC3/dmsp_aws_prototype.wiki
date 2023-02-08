## API

### API returns 401 Unauthorized for newly acquired access token

In the AWS console, navigate to the API Gateway page and then the 'Authorizers' section. Then verify that the Cognito Authorizer is pointed at the correct Cognito UserPool. 

If it is not, select the correct UserPool and then redeploy the API. This can happen after a SAM deploy because the `src/sam/sam_build_deploy.sh` uses the `aws resource-groups search-resources` CLI command which can return stale or deleted resources. If it grabs the wrong UserPool ARN, the SAM/CloudFormation build will not error!

