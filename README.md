---
# AWS Security Monitoring Project

Welcome! In this project, I’ll walk you through setting up a security monitoring system on AWS using CloudTrail, CloudWatch, and SNS. The goal is to show how AWS security and monitoring services work together and to end up with a working system that actually sends you email alerts.

---

## What You’ll Learn

- **Secrets Manager**: Store sensitive info (API keys, DB credentials, account IDs, etc.) securely in AWS.
- **CloudTrail**: Collect logs on user activity across your AWS account.
- **CloudWatch**: Analyze those logs to spot suspicious behavior.
- **SNS (Simple Notification Service)**: Send real-time email alerts so you’re always in the loop.

Along the way, I’ll also share some troubleshooting tips and lessons learned.

---

## Step 1: Set Up a Secret in Secrets Manager

This is the resource we want to protect and monitor access to.

![Creating a secret in AWS Secrets Manager](image.png)

---

## Step 2: Enable CloudTrail

Set up CloudTrail to monitor and track events in your AWS account. This is essential for security, troubleshooting, and compliance.

![CloudTrail setup](image-1.png)

**Did you know?** Accessing a secret is considered a *management event* (not a data event). Management events are free to track, while data events cost extra. AWS made this choice so you can always monitor important actions like secret access without worrying about extra charges.

![CloudTrail event types](image-2.png)

- **Read**: Viewing or reading a resource
- **Write**: Creating, deleting, updating, or retrieving a resource (accessing a secret counts as "write" because of its importance)
- We **excluded** KMS and API events to cut down on noise.

> **Note:** CloudTrail monitors all supported activity for your entire AWS account—not just Secrets Manager. We also created an S3 bucket to store logs long-term (over 90 days).

---

## Step 3: Enable CloudWatch Logs for CloudTrail

CloudWatch brings in logs from CloudTrail and other services so you can analyze and monitor activity.

![CloudWatch logs setup](image-3.png)

---

## Step 4: Create Metric Filters

We need to create a filter and metric to catch the specific activity we care about.

![Creating a metric filter - part 1](image-4.png)

![Creating a metric filter - part 2](image-5.png)

Metric filters let us monitor or count the events in a log group.

![Metric filter example](image-6.png)

---

## Step 5: Set Up SNS for Alerts

Create an SNS topic to email linked accounts when there’s something important to share. (You could trigger other responses, but for this project, we’re sticking with email notifications.)

![SNS topic setup](image-7.png)

You’ll need to check your email and confirm the subscription.

![SNS email confirmation](image-8.png)

---

## Step 6: Test the Monitoring Setup

Now, let’s test the whole thing by accessing our secret again and checking if we get an email alert.

![Testing the monitoring setup](image-10.png)

---

## Troubleshooting

After revealing the secret, I didn’t get an email. That means more troubleshooting is needed to find and fix the issue. (Hey, that’s real-world security for you!)

After filtering for Secrets Manager events in CloudTrail Event History, you can see the event is recorded in the logs—so that’s not the problem.

![CloudTrail event in logs](image-11.png)

CloudTrail trails are delivering logs, as seen under "Last Log file delivered."

![CloudTrail log delivery confirmation](image-12.png)

Next, go to CloudWatch > Log Management > aws-cloudtrail-logs… > Edit Metric. Create custom log event messages to test if the filter is catching the intended logs. This confirms the metric filter works and is correctly filtering for the events.

![Testing metric filter in CloudWatch](image-13.png)

If the alarm might not be working as intended, test it by triggering the alarm manually:

![Manual alarm trigger - part 1](image-14.png)
![Manual alarm trigger - part 2](image-15.png)

As you can see, the alarm was triggered correctly. This means there’s no issue with the alarm—it triggers SNS and sends an email.

Lastly, in the metric conditions, you’ll see we made a silly mistake: we selected the statistic as "average" the first time, when it should have been "sum."

![Metric condition mistake](image-16.png)
![Metric condition fixed](image-17.png)

Now, reveal the secret again to check if everything is working:

![Final test - reveal secret](image-18.png)
![Final test - email received](image-19.png)

And as you can see, everything now works as intended!

![Success confirmation](image-20.png)

---

## Cleanup

Lastly, just make sure to delete everything you created when you’re done.
---
# AWS Security Monitoring Project

Welcome! In this project, I’ll walk you through setting up a security monitoring system on AWS using CloudTrail, CloudWatch, and SNS. The goal is to show how AWS security and monitoring services work together and to end up with a working system that actually sends you email alerts.

---

## What You’ll Learn

- **Secrets Manager**: Store sensitive info (API keys, DB credentials, account IDs, etc.) securely in AWS.
- **CloudTrail**: Collect logs on user activity across your AWS account.
- **CloudWatch**: Analyze those logs to spot suspicious behavior.
- **SNS (Simple Notification Service)**: Send real-time email alerts so you’re always in the loop.

Along the way, I’ll also share some troubleshooting tips and lessons learned.

---

## Step 1: Set Up a Secret in Secrets Manager

This is the resource we want to protect and monitor access to.

![Creating a secret in AWS Secrets Manager](image.png)

---

## Step 2: Enable CloudTrail

Set up CloudTrail to monitor and track events in your AWS account. This is essential for security, troubleshooting, and compliance.

![CloudTrail setup](image-1.png)

**Did you know?** Accessing a secret is considered a *management event* (not a data event). Management events are free to track, while data events cost extra. AWS made this choice so you can always monitor important actions like secret access without worrying about extra charges.

![CloudTrail event types](image-2.png)

- **Read**: Viewing or reading a resource
- **Write**: Creating, deleting, updating, or retrieving a resource (accessing a secret counts as "write" because of its importance)
- We excluded KMS and API events to cut down on noise.

> **Note:** CloudTrail monitors all supported activity for your entire AWS account—not just Secrets Manager. We also created an S3 bucket to store logs long-term (over 90 days).

---

## Step 3: Enable CloudWatch Logs for CloudTrail

CloudWatch brings in logs from CloudTrail and other services so you can analyze and monitor activity.

![CloudWatch logs setup](image-3.png)

---

## Step 4: Create Metric Filters

We need to create a filter and metric to catch the specific activity we care about.

![Creating a metric filter - part 1](image-4.png)

![Creating a metric filter - part 2](image-5.png)

Metric filters let us monitor or count the events in a log group.

![Metric filter example](image-6.png)

---

## Step 5: Set Up SNS for Alerts

Create an SNS topic to email linked accounts when there’s something important to share. (You could trigger other responses, but for this project, we’re sticking with email notifications.)

![SNS topic setup](image-7.png)

You’ll need to check your email and confirm the subscription.

![SNS email confirmation](image-8.png)

---

## Step 6: Test the Monitoring Setup

Now, let’s test the whole thing by accessing our secret again and checking if we get an email alert.

![Testing the monitoring setup](image-10.png)

---

## Troubleshooting

After revealing the secret, I didn’t get an email. That means more troubleshooting is needed to find and fix the issue. (Hey, that’s real-world security for you!)

As you can see after filtering for secret manager events in cloud trail event history we can see that the event is recorded in our logs so we know what that is not the problem.

![alt text](image-11.png)

And you can see CloudTrail trails is delivering logs as seen under "Last Log file delivered"

![alt text](image-12.png)

Next I am going to go to CloudWatch > log management > aws-cloudtrail-logs… > edit metric
Create customs log event messages to test if it is filtering for the intended logs correctly. This means that the metric filter does work and is correctly
Filtering for the events.


![alt text](image-13.png)

It may be possible that the alarm is not working an intended, we can test this by triggering the alarm manually

![alt text](image-14.png)
![alt text](image-15.png)

As you can see, I was triggered correctly
We know from this that there is no issue with the alarm as it triggers SNS and sends an email

Lastly in the metric conditions you will see that we made a silly mistake and selected the statistic as average the first time round when it should have been sum.

![alt text](image-16.png)

![alt text](image-17.png)

Now to reveal the secret to check if everything is working again

![alt text](image-18.png)

![alt text](image-19.png)

And as you can see everything now works an intended!

![alt text](image-20.png)


Lastly just make sure to delete everything you created when you are done

