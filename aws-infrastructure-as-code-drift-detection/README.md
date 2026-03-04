# AWS Infrastructure as Code – Drift Detection & Automated Remediation

## 📖 Project Summary

This project demonstrates the implementation of Infrastructure as Code (IaC) using AWS CloudFormation, combined with automated drift detection and remediation using AWS Lambda and Amazon EventBridge.

The system detects configuration drift in a CloudFormation-managed environment and automatically restores it to the desired state.

---

## 🏗 Architecture Diagram

![Architecture](architecture-diagram.png)

---

## 🧱 Core AWS Services Used

- Amazon S3 (CloudFormation template storage)
- AWS CloudFormation
- Amazon EC2
- AWS Lambda
- Amazon EventBridge
- IAM Roles & Policies

---

## 🚀 Architecture Overview

1. Infrastructure defined using CloudFormation template.
2. Stack provisions EC2 instance and security group.
3. Drift simulated by manually modifying security group rule.
4. EventBridge triggers Lambda function on schedule.
5. Lambda detects drift using CloudFormation APIs.
6. Lambda remediates configuration to match template.

---

## 🔐 Key Features

- Infrastructure as Code
- Drift detection automation
- Scheduled compliance monitoring
- Automated remediation
- Governance-ready architecture

---

## 📌 Lab Environment Notice

This project was implemented in a temporary AWS lab environment.
Resources were automatically terminated after completion.