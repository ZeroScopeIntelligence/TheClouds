# Google Cloud Fundamentals

This section explains the purpose of core Google Cloud services and concepts before you begin the provider-specific labs. Start here if you are new to Google Cloud.

## Learning goals

Understand how Google Cloud organizes projects and resources, how its main services work together, and when each service is useful. These fundamentals prepare you for the hands-on labs in this branch.

## Core concepts and their purpose

| Topic | Google Cloud service or concept | Purpose |
| --- | --- | --- |
| Global infrastructure | Regions and zones | Choose where workloads run and plan for latency, availability, and resilience. |
| Resource organization | Organizations, folders, and projects | Organize resources, separate environments, and apply policies and billing. |
| Compute | Compute Engine | Run virtual machine instances for applications, services, and lab workloads. |
| Object storage | Cloud Storage | Store files, backups, static assets, and application data in buckets. |
| Virtual networking | VPC networks, subnets, and routes | Connect cloud resources through configurable, software-defined networks. |
| Identity and access | Cloud IAM | Manage principals, roles, and permissions using least privilege. |
| Network protection | VPC firewall rules and Cloud Armor | Control network traffic and help protect applications from unwanted traffic. |
| Monitoring and audit | Cloud Monitoring and Cloud Logging | Collect metrics and logs, create alerts, and investigate activity. |
| Databases | Cloud SQL and Firestore | Store relational or document-oriented application data. |
| Application delivery | Cloud Load Balancing and managed instance groups | Distribute traffic and scale application instances. |
| Automation | Google Cloud CLI, Terraform, and deployment tools | Manage resources and define repeatable infrastructure. |
| Cost management | Cloud Billing budgets and reports | Review usage, create budget alerts, and understand cloud spending. |

## Suggested learning order

1. Learn the resource hierarchy, projects, regions, and zones.
2. Understand Cloud IAM before assigning roles.
3. Learn VPC networks, subnets, routes, and firewall rules.
4. Explore Compute Engine and Cloud Storage.
5. Study monitoring, databases, availability, automation, and cost management.

## How to use this branch

Read the relevant fundamentals before starting a lab. Each lab should explain its objective, prerequisites, implementation, validation, expected cost, and cleanup steps.

## Safety and cost

Use an authorized, isolated Google Cloud project. Enable MFA, use least-privilege roles, protect credentials, review pricing before deployment, and remove lab-created resources when finished. Free program eligibility and limits can change; verify current Google Cloud pricing and account requirements.

## Official documentation

- [Google Cloud Documentation](https://cloud.google.com/docs)
- [Google Cloud Locations](https://cloud.google.com/about/locations)
- [Google Cloud Pricing](https://cloud.google.com/pricing)
