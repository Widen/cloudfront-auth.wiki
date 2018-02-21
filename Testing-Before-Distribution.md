Tests are setup to simulate CloudFront payloads that are passed to the Lambda Function. Setup is a bit intensive as it has multiple dependencies.

The basic steps are as follows:
1. Install/configure the AWS CLI
2. Upload your Lambda Function
3. Run the test script: `npm run-script test`

# How it works
Tests are done by manually invoking the Lambda function without going through CloudFront. Upon manual invocation, a simulated CloudFront payload is used exactly as it would be in production. The responses are then stored in a log for further analysis. To avoid using the production endpoint for CloudFront, we setup a local server and use ngrok to get a temporary endpoint. As a result, tests can be executed without risking the security of content distributed by CloudFront.

# AWS CLI
1. [Install](https://docs.aws.amazon.com/cli/latest/userguide/installing.html) the AWS CLI
2. [Configure](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html) with the quick configuration provided by Amazon