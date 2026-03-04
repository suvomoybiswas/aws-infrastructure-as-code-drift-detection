# Architecture Design

## Infrastructure Layer

CloudFormation template stored in Amazon S3 provisions:

- VPC
- Public Subnet
- EC2 Instance
- Security Group

## Automation Layer

- AWS Lambda detects drift.
- EventBridge runs Lambda on schedule.

## Remediation Layer

Lambda restores original configuration if drift is detected.