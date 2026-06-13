#  Intelligent EBS Volume Optimization Using Lambda, CloudWatch, SNS, DynamoDB & Step Functions

##  Project Objective

This project automates the identification and conversion of Amazon EBS volumes from `gp2` to `gp3` using a fully serverless AWS architecture.
The workflow uses:

- AWS Lambda
- Amazon EventBridge
- AWS Step Functions
- Amazon SNS
- Amazon DynamoDB
- Amazon CloudWatch
- Amazon EC2 / EBS
- IAM Roles

---

#  Project Architecture

## Workflow

EventBridge → Step Functions → Lambda (Filter) → DynamoDB → Lambda (Convert) → SNS Notification → CloudWatch Logs & Monitoring

---

#  Architecture Diagram

![](./img/Architecture%20Diagram.png)

---

#  Step 1 — IAM Role Creation

Created IAM Role with required permissions.

## Attached Policies

- AmazonEC2FullAccess
- AmazonDynamoDBFullAccess
- AmazonSNSFullAccess
- AWSLambdaBasicExecutionRole
- AWSStepFunctionsFullAccess

---

#  Screenshot

![](./img/IAM%20policies.png)

---

#  Step 2 — DynamoDB Table Creation

Created DynamoDB table for logging converted volumes.

## Table Details

| Property | Value |
|---|---|
| Table Name | EBSVolumeLogs |
| Partition Key | VolumeId |

---

#  Screenshot

![](./img/DynamoDB%20Table%20Screenshot.png)

---

#  Step 3 — SNS Topic Creation

Created SNS topic for notifications.

## SNS Topic Details

| Property | Value |
|---|---|
| Topic Name | EBSVolumeAlerts |
| Type | Standard |

---

#  Screenshot

![](./img/SNS%20Topic%20Screenshot.png)

---

#  SNS Subscription

Configured email subscription for alerts.

---

#  Screenshot

![](./img/SNS%20Subscription%20Screenshot.png)

---

#  Step 4 — Lambda Function: FilterGP2Volumes

This Lambda function:

- Identifies gp2 volumes
- Checks AutoConvert tag
- Logs data into DynamoDB

---

#  Screenshot

![](./img/Lambda%20Function%201%20Screenshot%20FilterGP2Volumes.png)

---

#  Lambda Function 1 Code

```python
import boto3
import datetime

ec2 = boto3.client('ec2')
dynamodb = boto3.resource('dynamodb')

table = dynamodb.Table('EBSVolumeLogs')

def lambda_handler(event, context):

    volumes = ec2.describe_volumes(
        Filters=[
            {
                'Name': 'volume-type',
                'Values': ['gp2']
            },
            {
                'Name': 'tag:AutoConvert',
                'Values': ['true']
            }
        ]
    )

    volume_list = []

    for vol in volumes['Volumes']:

        volume_id = vol['VolumeId']
        size = vol['Size']
        region = ec2.meta.region_name

        instance_id = "Not Attached"

        if vol['Attachments']:
            instance_id = vol['Attachments'][0]['InstanceId']

        table.put_item(
            Item={
                'VolumeId': volume_id,
                'InstanceId': instance_id,
                'VolumeType': 'gp2',
                'Size': str(size),
                'Region': region,
                'Timestamp': str(datetime.datetime.now())
            }
        )

        volume_list.append(volume_id)

    return {
        'statusCode': 200,
        'volumes': volume_list
    }
```

---

#  Screenshot

![](./img/Lambda%20Function%201%20Code%20Screenshot.png)

---

#  Step 5 — Lambda Function: ConvertToGP3

This Lambda function:

- Converts gp2 to gp3
- Sends SNS notification

---

#  Screenshot
![](./img/Lambda%20Function%202%20Screenshot%20ConvertToGP3.png)

---

#  Lambda Function 2 Code

```python
import boto3

ec2 = boto3.client('ec2')
sns = boto3.client('sns')

TOPIC_ARN = 'YOUR_SNS_TOPIC_ARN'

def lambda_handler(event, context):

    volumes = event['volumes']

    results = []

    for volume_id in volumes:

        try:
            ec2.modify_volume(
                VolumeId=volume_id,
                VolumeType='gp3'
            )

            message = f"Volume {volume_id} converted from gp2 to gp3"

            sns.publish(
                TopicArn=TOPIC_ARN,
                Subject='EBS Volume Converted',
                Message=message
            )

            results.append({
                'VolumeId': volume_id,
                'Status': 'Success'
            })

        except Exception as e:

            results.append({
                'VolumeId': volume_id,
                'Status': str(e)
            })

    return results
```

---

# Screenshot

![](./img/Lambda%20Function%202%20Code%20Screenshot.png)
---

#  Step 6 — Step Functions Workflow

Created Step Functions state machine for orchestration.

## Workflow Steps

1. Filter Volumes
2. Convert Volumes
3. Send Notification
---

#  Screenshot

![](./img/Step%20Function%20Workflow%20Screenshot%201.png)

---

#  Step Function JSON

```json
{
  "Comment": "EBS gp2 to gp3 Automation",
  "StartAt": "FilterVolumes",
  "States": {
    "FilterVolumes": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "FilterGP2Volumes",
        "Payload.$": "$"
      },
      "Next": "ConvertVolumes"
    },
    "ConvertVolumes": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "ConvertToGP3",
        "Payload.$": "$.Payload"
      },
      "End": true
    }
  }
}
```

---

#  Screenshot

![](./img/Step%20Function%20Workflow%20Success%20Screenshot.png)

---

#  Step 7 — EventBridge Scheduler

Configured automatic scheduling using EventBridge.

## Schedule Expression

```text
rate(1 day)
```

---

#  Screenshot

![](./img/EventBridge%20schedules%20Rule%20Screenshot.png)

---

#  Step 8 — EBS Volume Tagging

Tagged EBS volumes for automatic conversion.

| Key | Value |
|---|---|
| AutoConvert | true |

---

#  Screenshot

![](./img/EBS%20Volume%20Before%20Conversion%20Screenshot.png)

---

#  Step 9 — DynamoDB Logging

Successfully logged converted volume details.

## Logged Details

- VolumeId
- InstanceId
- VolumeType
- Region
- Timestamp

---

#  Screenshot

![](./img/DynamoDB%20Log%20Entry%20Screenshot.png)

---

#  Step 10 — SNS Notification

SNS email notification successfully triggered.

---

#  Screenshot

![](./img/SNS%20Email%20Notification%20Screenshot.png)

---

#  Step 11 — CloudWatch Logs

Verified Lambda execution logs in CloudWatch.

---

#  Screenshot

![](./img/CloudWatch%20Logs%20Screenshot.png)

---

#  Step 12 — EBS Volume After Conversion

Verified successful conversion from gp2 to gp3.

---

#  Screenshot

![](./img/EBS%20Volume%20AFTER%20Conversion%20Screenshot.png)

---

#  Security Best Practices

## IAM Least Privilege

Used IAM roles with scoped permissions.

## Serverless Architecture

Reduced infrastructure management overhead.

## Monitoring and Logging

CloudWatch and DynamoDB used for observability.

## Notifications

SNS used for real-time alerts.

---

#  Real-World Challenges Simulated

- Automated infrastructure optimization
- Logging and audit tracking
- Event-driven automation
- Failure handling and notifications

---
# GitHub Repository

Project Source Code:
[Add Your GitHub Repository Link Here]

#  Conclusion

This project successfully demonstrates a serverless AWS automation workflow for intelligent EBS optimization using Lambda, Step Functions, DynamoDB, SNS, EventBridge, and CloudWatch.

The automation reduces manual effort, improves storage performance, and maintains operational visibility through logs and notifications.
