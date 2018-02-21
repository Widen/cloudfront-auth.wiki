Tests are setup to simulate CloudFront payloads that are passed to the Lambda Function. Setup is a bit intensive as it has multiple dependencies.

The basic steps are as follows:
1. Install/configure the AWS CLI
2. Upload your Lambda Function
3. Run the test script
   1. Input basic configuration information (port, authentication, function name)
   1. Add temporary [ngrok](https://ngrok.com/) tunnel to redirect URIs

# AWS CLI
1. [Install](https://docs.aws.amazon.com/cli/latest/userguide/installing.html) the AWS CLI
2. [Configure](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html) with the quick configuration provided by Amazon