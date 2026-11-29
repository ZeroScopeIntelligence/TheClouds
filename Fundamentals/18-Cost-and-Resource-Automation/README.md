# Cost and Resource Automation

## Overview

Cost and resource automation helps teams understand what they have deployed, identify resources that may be unnecessary, and apply approved schedules or policies. Automation can reduce waste, but it does not guarantee that an account will have no charges.

This lesson focuses on inventory, budgets, notifications, scheduled operations, and safe cleanup.

## Learning objectives

- Explain resource inventory and tagging.
- Describe budgets, forecasts, and cost alerts.
- Identify common ways to reduce avoidable resource usage.
- Plan scheduled start and stop operations.
- Design cleanup workflows that target only lab-created resources.

## 1. Resource inventory and tags

A resource inventory is a list of cloud resources and useful details such as name, type, region, owner, environment, and creation date.

Tags or labels help organize resources. A consistent lab tagging convention might include:

| Key | Example value |
| --- | --- |
| `environment` | `learning` |
| `project` | `cloud-lab-01` |
| `owner` | `student` |
| `cleanup` | `after-lab` |

Do not place passwords, tokens, personal information, or other secrets in tags.

## 2. Budgets and cost alerts

A budget tracks spending against a target and can notify account owners when actual or forecasted costs reach defined thresholds. A budget alert is not necessarily a spending cap and may arrive after usage has occurred.

Before deploying resources:

- Review the service pricing and free-tier conditions.
- Set a budget and notifications where available.
- Check the billing account, project, subscription, and region.
- Monitor actual usage during and after the lab.

## 3. Scheduled resource operations

Some development resources do not need to run continuously. A schedule can start or stop supported resources during defined hours.

Examples:
- Stop a lab VM after a planned exercise window.
- Notify the learner when a resource has been running longer than expected.
- Produce a daily inventory of resources tagged for a lab.

Stopping a resource does not necessarily stop all charges. Disks, snapshots, reserved IP addresses, storage, backups, and other attached services may continue to incur costs.

## 4. Safe cleanup automation

A cleanup workflow should be deliberately narrow:

1. Select resources using a unique lab identifier or explicit allowlist.
2. Display the resources that would be affected.
3. Exclude shared, production, and unrecognized resources.
4. Require human confirmation before deletion.
5. Delete only resources created for that lab and authorized for removal.
6. Verify deletion and check for dependent resources.
7. Review billing for remaining usage or charges.

Never run a broad delete command against an entire account, tenant, subscription, organization, or project as a shortcut.

## 5. Provider service examples

| Platform | Cost and resource tools |
| --- | --- |
| AWS | AWS Budgets, Cost Explorer, resource tags, Systems Manager |
| Azure | Cost Management + Billing, budgets, Azure Automation |
| Google Cloud | Cloud Billing budgets and alerts, billing reports, labels, Cloud Scheduler |

Features, permissions, and pricing differ by service and provider. Check official documentation before enabling an automation.

## Knowledge check

1. How do tags help with resource inventory?
2. Why is a budget alert not the same as a hard spending limit?
3. Which costs might continue after a VM is stopped?
4. Why should cleanup scripts use a lab identifier or allowlist?
5. Why should destructive cleanup require a preview and confirmation?

## Further reading

- [AWS Cost Management](https://docs.aws.amazon.com/cost-management/)
- [Azure Cost Management](https://learn.microsoft.com/azure/cost-management-billing/)
- [Google Cloud cost management](https://cloud.google.com/cost-management)
