# AWS Fundamentals

This section explains the purpose of the core AWS services before you begin the provider-specific labs. Start here if you are new to AWS.

## Learning goals

Understand how AWS organizes cloud resources, how its main services fit together, and when each service is useful. These fundamentals prepare you for the hands-on labs in this branch.

## Core concepts and their purpose

| Topic | AWS service or concept | Purpose |
| --- | --- | --- |
| Global infrastructure | Regions, Availability Zones, and edge locations | Choose where workloads run and design for latency, availability, and resilience. |
| Compute | Amazon EC2 | Run virtual servers for applications, services, and lab workloads. |
| Object storage | Amazon S3 | Store files, backups, static website assets, and application data. |
| Virtual networking | Amazon VPC, subnets, route tables | Create isolated networks and control how cloud resources communicate. |
| Identity and access | AWS IAM | Manage users, roles, policies, and permissions using least privilege. |
| Network protection | Security groups and network ACLs | Control inbound and outbound traffic to resources and subnets. |
| Monitoring and audit | Amazon CloudWatch and AWS CloudTrail | Observe metrics and logs, create alarms, and record account activity. |
| Databases | Amazon RDS and DynamoDB | Store relational or NoSQL application data using managed services. |
| Application delivery | Elastic Load Balancing and Auto Scaling | Distribute traffic and adjust compute capacity as demand changes. |
| Automation | AWS CLI, CloudFormation | Manage resources from the command line and define repeatable infrastructure. |
| Cost management | AWS Budgets and Cost Explorer | Review usage, set budget alerts, and understand cloud spending. |

## Suggested learning order

1. Learn Regions, Availability Zones, and the AWS account structure.
2. Understand IAM before creating or changing resources.
3. Learn VPCs, subnets, routing, and security controls.
4. Explore EC2 and S3.
5. Study monitoring, databases, availability, automation, and cost management.

## How to use this branch

Read the relevant fundamentals before starting a lab. Each lab should explain its objective, prerequisites, implementation, validation, expected cost, and cleanup steps.

## Safety and cost

Use an authorized, isolated lab account. Enable MFA, use least-privilege permissions, protect credentials, review pricing before deployment, and remove lab-created resources when finished. Free-tier eligibility and limits can change; verify current AWS pricing and account requirements.

## Official documentation

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Pricing](https://aws.amazon.com/pricing/)
