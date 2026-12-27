---
title: "AWS IAM: defining KupoWatch's access model"
description: "Testing managed policies, service roles and permissions boundaries before provisioning cloud infrastructure."
category: Infrastructure
---

Before provisioning any AWS infrastructure for KupoWatch, I wanted to establish how the monitoring workloads will authenticate and access the resources they need. I spent the first session working through an AWS Skill Builder IAM exercise in a simulated AWS console.

## What I covered

- Reviewed `AWSLambdaBasicExecutionRole` and its three CloudWatch Logs permissions: `CreateLogGroup`, `CreateLogStream` and `PutLogEvents`.
- Created a customer-managed policy granting S3 read and list actions.
- Configured a Lambda execution role with a trust policy, both permissions policies and a permissions boundary.
- Added an inline policy for describing CloudWatch log groups and streams, and reviewed the role's trust relationship.

All four lab tasks passed their verifiable checks (17 in total).

## Design implications for KupoWatch

An IAM role separates who can assume it from what the resulting session is allowed to do. A Lambda function, for example, uses an execution role that trusts `lambda.amazonaws.com`. A permissions boundary can limit the maximum identity-based permissions available to the role without granting any permissions itself.

The S3 exercise used a wildcard resource. For KupoWatch, I'd restrict resource-specific permissions to the bucket or prefix the workload actually needs. The same applies to Secrets Manager: an EC2-based monitoring worker could use an instance profile attached to an IAM role that trusts `ec2.amazonaws.com`, with `secretsmanager:GetSecretValue` scoped to the relevant secret ARN. That keeps long-lived AWS credentials out of the application.

The next session will focus on AWS networking. This was a design and IAM lab exercise; KupoWatch's cloud infrastructure has not been deployed yet.
