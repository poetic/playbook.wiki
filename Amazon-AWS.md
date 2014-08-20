## Setting up a bucket with access keys for an app

1. Go to [IAM](https://console.aws.amazon.com/iam/home?region=us-east-1#users) and create a new user with the name of your app. Make sure "Generate an access key for each user" is checked.
2. Once it's created, make sure to temporarily copy down the secret key as you won't be able to get it back after leaving the screen with it. This is also a good time to copy down the access key since you will need them both.
3. Select that user and add them to the BucketAccess group
4. Go to [S3](https://console.aws.amazon.com/s3/home?region=us-east-1) and create buckets for each environment. (app-development, app-staging, app-production)
5. Add the access_key and secret_key to the ENV variables for the app you are working on.

Now you should have the proper permissions set up to access the buckets with the new user.