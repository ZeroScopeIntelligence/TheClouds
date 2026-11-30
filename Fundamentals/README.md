# Microsoft Azure Fundamentals

This section explains the purpose of core Azure services and concepts before you begin the provider-specific labs. Start here if you are new to Microsoft Azure.

## Learning goals

Understand how Azure organizes resources, how its main services work together, and when each service is useful. These fundamentals prepare you for the hands-on labs in this branch.

## Core concepts and their purpose

| Topic | Azure service or concept | Purpose |
| --- | --- | --- |
| Global infrastructure | Regions, Availability Zones, and region pairs | Choose where workloads run and plan for latency, availability, and recovery. |
| Resource organization | Subscriptions, resource groups, and management groups | Organize resources, apply governance, and separate environments. |
| Compute | Azure Virtual Machines | Run virtual servers for applications, services, and lab workloads. |
| Object storage | Azure Blob Storage | Store unstructured data, backups, media, and application files. |
| Virtual networking | Azure Virtual Network, subnets, route tables | Create private network boundaries and control connectivity between resources. |
| Identity and access | Microsoft Entra ID and Azure RBAC | Manage identities and control who can access Azure resources and what they can do. |
| Network protection | Network Security Groups and Azure Firewall | Filter network traffic and protect connected workloads. |
| Monitoring and audit | Azure Monitor and Activity Log | Collect metrics and logs, create alerts, and review subscription activity. |
| Databases | Azure SQL Database and Azure Cosmos DB | Store relational or globally distributed NoSQL application data. |
| Application delivery | Azure Load Balancer and Virtual Machine Scale Sets | Distribute traffic and scale groups of virtual machines. |
| Automation | Azure CLI, Azure PowerShell, and ARM/Bicep | Manage resources and define repeatable infrastructure deployments. |
| Cost management | Microsoft Cost Management | Review usage, create budgets, and understand cloud spending. |

## Suggested learning order

1. Learn Azure regions, subscriptions, and resource groups.
2. Understand Microsoft Entra ID and Azure RBAC before assigning permissions.
3. Learn virtual networks, subnets, routing, and network security.
4. Explore Virtual Machines and Blob Storage.
5. Study monitoring, databases, availability, automation, and cost management.

## How to use this branch

Read the relevant fundamentals before starting a lab. Each lab should explain its objective, prerequisites, implementation, validation, expected cost, and cleanup steps.

## Safety and cost

Use an authorized, isolated lab subscription. Enable MFA, use least-privilege roles, protect credentials, review pricing before deployment, and remove lab-created resources when finished. Free offers and limits can change; verify current Azure pricing and account requirements.

## Official documentation

- [Azure Documentation](https://learn.microsoft.com/azure/)
- [Azure Global Infrastructure](https://azure.microsoft.com/explore/global-infrastructure/)
- [Azure Pricing](https://azure.microsoft.com/pricing/)
