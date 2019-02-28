1. Go to AWS Cognito and select your User Pool
1. Under `General`, go to `App Clients` and select `Add an app client`
    1. Configure as you please and select `Create App Client`
    1. Take note of your Client ID
1. Navigate to `App client settings` under `App integration`
    1. Select Identity Providers to enable
    1. Under `Callback URL(s)`, enter your Cloudfront hostname with your preferred path value for the authorization callback. Example: `https://my-cloudfront-site.example.com/_callback`
    1. Under `Allowed OAuth Flows`, select `Authorization code grant`
    1. Finally, under `Allowed OAuth Scopes`, select `openid` and `email`
    1. Save
1. Find your Base URL
    1. https://cognito-idp.{REGION}.amazonaws.com/{USER-POOL-ID}
        1. The User Pool ID can be found at the top of the `General Settings` tab