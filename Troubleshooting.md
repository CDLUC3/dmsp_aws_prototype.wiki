[<- Home](home)

## CloudFormation / Sceptre

## SAM

### SAM Build fails due to a bundler error for one of the functions
Open the `src/sam/.bundle/config` file and comment out the `BUNDLE_DEPLOYMENT: "true"` line and then run `cd src/sam && bundle install`. Once Bundler has finished, reopen the file and uncomment that line. You should then be able to build the application again.

## API

### API returns 401 Unauthorized for newly acquired access token

In the AWS console, navigate to the API Gateway page and then the 'Authorizers' section. Then verify that the Cognito Authorizer is pointed at the correct Cognito UserPool. 

You can see which UserPool generated the access_token by pasting the token here to inspect it's contents: https://jwt.io

If it is not, select the correct UserPool and then redeploy the API. This can happen after a SAM deploy because the `src/sam/sam_build_deploy.sh` uses the `aws resource-groups search-resources` CLI command which can return stale or deleted resources. If it grabs the wrong UserPool ARN, the SAM/CloudFormation build will not error!

If that does not seem to be the issue, please refer to:
https://aws.amazon.com/premiumsupport/knowledge-center/api-gateway-cognito-401-unauthorized/

## CloudFront

### CloudFront is not serving the current objects in S3

CloudFront automatically caches resources in S3 for 24 hours. If you updated them and need to force CloudFront to clear its cache you can run `aws cloudfront create-invalidation --distribution-id $CLOUDFRONT_DISTRO_ID --paths "/api-docs/*" --region $AWS_REGION`.

Note that the Cloudfront distribution can be found in the console and is not the same as the Name or the ARN.

