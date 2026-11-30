# Cloud Computing Fundamentals

A provider-neutral learning path for understanding the concepts behind Amazon Web Services (AWS), Microsoft Azure, and Google Cloud.

## Learning objectives

By completing this section, you should be able to:

- Explain what cloud computing is and why organizations use it.
- Distinguish cloud service and deployment models.
- Describe regions, availability zones, and global infrastructure.
- Identify core compute, storage, and networking concepts.
- Explain shared responsibility, basic security, monitoring, availability, and cost.
- Compare equivalent services across AWS, Azure, and Google Cloud.

## Learning path

| # | Topic | What you will learn |
| --- | --- | --- |
| 01 | [Introduction to Cloud Computing](01-Introduction-to-Cloud/README.md) | Cloud concepts, characteristics, benefits, and use cases |
| 02 | [Cloud Service Models](02-Cloud-Service-Models/README.md) | IaaS, PaaS, SaaS, and serverless |
| 03 | [Cloud Deployment Models](03-Cloud-Deployment-Models/README.md) | Public, private, hybrid, and multi-cloud |
| 04 | [Cloud Providers](04-Cloud-Providers/README.md) | AWS, Azure, and Google Cloud |
| 05 | [Cloud Architecture](05-Cloud-Architecture/README.md) | Regions, zones, edge locations, and resilience |
| 06 | [Compute Services](06-Compute-Services/README.md) | Virtual machines, containers, and serverless compute |
| 07 | [Storage Services](07-Storage-Services/README.md) | Object, block, and file storage |
| 08 | [Networking Fundamentals](08-Networking-Fundamentals/README.md) | VPCs/VNets, subnets, routing, DNS, and firewalls |
| 09 | [IAM Fundamentals](09-IAM-Fundamentals/README.md) | Identities, roles, policies, MFA, and least privilege |
| 10 | [Virtualization](10-Virtualization/README.md) | Hypervisors, virtual machines, and containers |
| 11 | [Cloud Security](11-Cloud-Security/README.md) | Shared responsibility, encryption, and Zero Trust |
| 12 | [Monitoring and Logging](12-Monitoring-and-Logging/README.md) | Metrics, logs, alerts, and audit trails |
| 13 | [High Availability and Scalability](13-High-Availability/README.md) | Redundancy, scaling, and load balancing |
| 14 | [Backup and Disaster Recovery](14-Backup-and-Disaster-Recovery/README.md) | Backups, recovery objectives, and continuity |
| 15 | [Cloud Cost Management](15-Cloud-Cost-Management/README.md) | Pricing, budgets, tagging, and cost optimization |
| 16 | [Scripting and CLI Automation](16-Scripting-and-CLI-Automation/README.md) | Python, Bash, PowerShell, and cloud CLIs |
| 17 | [Monitoring and Event Automation](17-Monitoring-and-Event-Automation/README.md) | Alerts, event-driven workflows, and safe remediation |
| 18 | [Cost and Resource Automation](18-Cost-and-Resource-Automation/README.md) | Budgets, scheduled operations, inventory, and cleanup |
| 19 | [Docker and Container Fundamentals](19-Docker-and-Containers/README.md) | Images, containers, registries, and container workflows |
| 20 | [Application Deployment](20-Application-Deployment/README.md) | Application hosting, configuration, release, and deployment basics |

## Recommended study order

Start with topics 01–05 before moving into compute, storage, and networking. Finish with security, operations, resilience, and cost management. Then study topics 16–18 for automation, followed by topics 19–20 for container and application deployment.

## Learning format

Each topic should include:

1. **Overview** – a plain-language explanation.
2. **Key concepts** – terminology and important details.
3. **How it works** – a practical example or simple diagram.
4. **Provider comparison** – AWS, Azure, and Google Cloud equivalents where applicable.
5. **Knowledge check** – review questions.
6. **Further reading** – official documentation.

Hands-on exercises belong in the provider-specific branches when they require provider accounts or billable resources. Always use an isolated lab environment, follow account requirements, and clean up resources after each exercise.

## Scope and safety

These fundamentals are educational and provider-neutral. Service names and capabilities can change, so verify current behavior in official provider documentation before deploying resources. Never commit credentials, keys, tokens, or personal data to this repository.
