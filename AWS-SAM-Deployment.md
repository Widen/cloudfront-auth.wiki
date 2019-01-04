cloudfront-auth now supports deployment with AWS' [Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html).

1. Install the [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)
1. Navigate to your root project directory. In `template.yaml`, modify the CodeUri under the CloudFrontAuthFunction resource. Replace `{distribution name}` with the proper value.
```yaml
    CloudFrontAuthFunction:
        Type: AWS::Serverless::Function
        Properties:
          CodeUri: distributions/{distribution name}/
          Role: !GetAtt LambdaEdgeFunctionRole.Arn
          Runtime: nodejs6.10
          Handler: index.handler
          Timeout: 5
          AutoPublishAlias: LIVE
```
1. Run the following sequence of commands. If necessary, specify the AWS profile and/or region with the --region and --profile options.
    1. `sam build --use-container`
    1. `sam package --output-template-file packaged.yaml --s3-bucket bucket-name`
    1. `sam deploy --template-file packaged.yaml --stack-name stack-name --capabilities CAPABILITY_IAM`

For more information on AWS SAM deployment, see the [hello-world example](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-quick-start.html#gs-ex1)