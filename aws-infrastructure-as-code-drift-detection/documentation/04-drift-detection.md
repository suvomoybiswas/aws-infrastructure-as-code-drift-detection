# Drift Detection

## What is Drift?

Drift occurs when actual infrastructure configuration differs from the CloudFormation template.

## Simulation

Drift was simulated by modifying a security group rule manually.

## Detection

Lambda function calls CloudFormation drift detection APIs to check resource status.