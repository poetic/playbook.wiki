## Setting up a bucket with access keys for an app

1. Go to [S3](https://console.aws.amazon.com/s3/home?region=us-east-1) and create buckets for each environment. (app-development, app-staging, app-production)
2. Go to [IAM](https://console.aws.amazon.com/iam/home?region=us-east-1#users) and create a new user with the name of your app. Make sure "Generate an access key for each user" is checked.
3. Once it's created, make sure to temporarily copy down the secret key as you won't be able to get it back after leaving the screen with it. This is also a good time to copy down the access key since you will need them both.
4. Select that user and scroll down and click to add a user policy. Paste this in and change the resources to the bucket names you created

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1408558294000",
      "Effect": "Allow",
      "Action": [
        "s3:DeleteObject",
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::app-development",
        "arn:aws:s3:::app-staging",
        "arn:aws:s3:::app-production"
      ]
    }
  ]
}
```


Now add the access key and secret to your app's configuration. You should then have the proper permissions set up to access the buckets with the new user.