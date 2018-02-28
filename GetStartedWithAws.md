# Get Started with AWS

## Create an account
Sign up for an account at [https://aws.amazon.com/](https://aws.amazon.com/). You can open an account for free, and most resources (including SQS) have a free tier for the first year.

![AWS Free Signup](aws-signup.png)

## Create a queue
Once you have logged in, you'll come to a page listing a dizzying array of services. Click on the *SQS* section.

![AWS home page, click SQS](home-choose-sqs.png)

Click the *Get Started* link (or *Create Queue* if you've visited before) and create a queue. You only have to enter the name of the queue, leave everything else alone.

![Create a queue](create-queue.png)

Get the URL of the queue - and note the region as well (here it is `us-west-2`).

![Details of the new queue including URL](queue-details.png)

## Credentials
Find your way to the IAM (Identity and Access Management) area.

![AWS home page showing link to IAM](home-choose-iam.png)

For testing purposes, the simplest thing is to generate credentials from the default user on the account. This is _not_ good security practice! Once you are doing more than testing you should follow strict security practices.

![User access credentials](user-credentials.png)

