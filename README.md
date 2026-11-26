# AWS EC2 Monitoring and Alerting System

A hands-on AWS project that monitors an EC2 instance using **Amazon CloudWatch** and sends email notifications through **Amazon SNS** when CPU utilization crosses a configured threshold.

## Project Overview

This project demonstrates how to set up basic infrastructure monitoring and alerting for an Amazon EC2 instance using AWS managed services. A CloudWatch dashboard displays instance metrics, while a CloudWatch alarm watches CPU utilization and uses an SNS topic to deliver email notifications.

**AWS Region:** `eu-north-1` (Europe – Stockholm)  
**Alarm name:** `Placement-Portal-High-CPU`  
**SNS topic:** `EC2-Monitoring-Alerts`

## Architecture

```text
Amazon EC2
    |
    | EC2 standard metrics
    v
Amazon CloudWatch
    |                     |
    |                     +--> CloudWatch Dashboard
    |
    v
CPU Utilization Alarm (> 75%)
    |
    v
Amazon SNS
    |
    v
Email Notification
```

## AWS Services and Tools

- **Amazon EC2** – provides the virtual server being monitored.
- **Amazon CloudWatch** – collects EC2 metrics, displays them in a dashboard, and evaluates alarm conditions.
- **Amazon SNS** – delivers alarm notifications to a confirmed email subscription.
- **AWS Management Console** – used to configure and verify the resources.

## CloudWatch Dashboard

The dashboard is named `Placement-Portal-Monitoring` and contains these EC2 metrics:

| Metric | Purpose |
|---|---|
| `CPUUtilization` | Shows the percentage of allocated compute capacity in use. |
| `NetworkIn` | Shows incoming network traffic. |
| `NetworkOut` | Shows outgoing network traffic. |
| `NetworkPacketsIn` | Shows the number of packets received. |
| `NetworkPacketsOut` | Shows the number of packets sent. |
| `StatusCheckFailed` | Indicates whether an EC2 instance status check has failed. |

The project uses EC2 **Basic Monitoring** and the standard five-minute metric period.

## CloudWatch Alarm Configuration

| Setting | Configuration |
|---|---|
| Alarm name | `Placement-Portal-High-CPU` |
| Metric | `CPUUtilization` |
| Statistic | Average |
| Period | 5 minutes |
| Threshold | Greater than 75% |
| Evaluation | 1 out of 1 datapoint |
| Missing data | Treat as missing |
| Notification action | SNS topic `EC2-Monitoring-Alerts` |

The alarm was verified in the `OK` state, meaning the available metric data was below the configured threshold at the time of verification. The alarm's SNS action was connected.

## SNS Email Notifications

An SNS Standard topic named `EC2-Monitoring-Alerts` was created.

Completed verification:
- An email subscription was added.
- The subscription was confirmed.
- An SNS test email was received.
- The CloudWatch alarm was configured to use this SNS topic for notifications.

> The test email verifies SNS email delivery. It does not, by itself, prove that a real CPU alarm-state transition occurred and generated an alarm notification.

## Implementation Steps

1. Selected the EC2 instance's `CPUUtilization` metric in CloudWatch.
2. Created the `Placement-Portal-Monitoring` dashboard.
3. Added CPU, network, packet and status-check metric widgets.
4. Created the SNS topic `EC2-Monitoring-Alerts`.
5. Added and confirmed an email subscription.
6. Created the `Placement-Portal-High-CPU` alarm with a 75% CPU threshold.
7. Connected the alarm notification action to the SNS topic.
8. Verified the alarm state and sent an SNS test email.

## Screenshots

Add your evidence images to the `screenshots/` directory and use these filenames (or update the links below to match your filenames):

```text
screenshots/
├── cloudwatch-dashboard.png
├── cpu-utilization.png
├── sns-subscription.png
├── sns-email-test.png
└── cpu-alarm.png
```

### Dashboard

![CloudWatch dashboard](screenshots/cloudwatch-dashboard.png)

### CPU Utilization Metric

![CPU utilization metric](screenshots/cpu-utilization.png)

### Confirmed SNS Subscription

![SNS subscription](screenshots/sns-subscription.png)

### SNS Test Email

![SNS test email](screenshots/sns-email-test.png)

### CloudWatch Alarm

![CloudWatch alarm](screenshots/cpu-alarm.png)

## Cost and Security Considerations

This project was configured with a cost-conscious approach:

- EC2 Basic Monitoring was used; Detailed Monitoring was not enabled.
- A standard-resolution CloudWatch alarm was used.
- An SNS email subscription was used instead of SMS.
- CloudWatch Agent, high-resolution alarms and anomaly detection were not added.

**Important:** AWS charges depend on account eligibility, current free-tier or free-usage allowances, region, and all resources running in the account. This setup should not be treated as a guarantee of a zero AWS bill. Review **Billing**, **Free Tier / Free Plan usage**, and **Cost Explorer** in your AWS account regularly. EC2, storage, public IPv4 addresses and other resources may incur charges independently of this monitoring setup.

Do not upload AWS access keys, secret keys, private keys, account-sensitive information or personal email addresses to this repository. Review screenshots and hide account IDs and email addresses before publishing.

## What I Learned

- How to locate and interpret EC2 metrics in CloudWatch.
- How to build a CloudWatch dashboard for infrastructure visibility.
- How to configure a threshold-based CloudWatch alarm.
- How to create an SNS topic and confirm an email subscription.
- How to connect CloudWatch alarm actions to SNS.
- How to verify monitoring and notification configuration.

## Possible Future Improvements

- Add memory and disk monitoring using the CloudWatch Agent after reviewing its cost implications.
- Collect and monitor application logs.
- Add alarms for other useful metrics, while checking the applicable free usage limits and costs.
- Document a controlled alarm-state transition test in a non-production environment.

---

**Project status:** Core dashboard, CPU alarm and SNS email setup completed; SNS test email received; alarm observed in `OK` state.

**Note:** Confirm that the monitored EC2 instance is the server hosting the Placement Portal before describing this repository as monitoring that production application. Update the project and resource names if a different EC2 instance was used.
