# Automation

Learn to automate Azure administration with command-line tools, scripts, monitoring events, and cost-aware resource operations.

## Learning tracks

| Track | Focus | Planned exercises |
| --- | --- | --- |
| Scripting and CLI Automation | Azure CLI, PowerShell, and Python with Azure SDKs | Verify active tenant and subscription; inventory lab resources; produce a sanitized resource report |
| Monitoring and Event Automation | Azure Monitor, alert rules, and Event Grid | Create a low-cost alert; route a test event to a notification; inspect activity logs |
| Cost and Resource Automation | Cost Management, budgets, tags, and Azure Automation | Review a budget; inventory tagged lab resources; build a confirmation-first cleanup plan |

## Safety and cost requirements

- Use a dedicated lab subscription and least-privilege identity.
- Confirm the active tenant and subscription before running commands.
- Never hardcode credentials or commit tokens, secrets, or secret files.
- Begin with read-only inventory and preview operations.
- Require explicit confirmation before changing or deleting resources.
- Restrict cleanup to resources created for the exercise and identified by a unique lab tag or explicit allowlist.
- Check for dependent resources and review Cost Management after each exercise. Stopping a VM does not remove every associated charge.

## Lab documentation

Each exercise should include its objective, prerequisites, commands or scripts, expected output, validation, cleanup steps, cost notes, and lessons learned. Use the repository's lab template when available.

## Official documentation

- [Azure CLI](https://learn.microsoft.com/cli/azure/)
- [Azure PowerShell](https://learn.microsoft.com/powershell/azure/)
- [Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/overview)
- [Azure Event Grid](https://learn.microsoft.com/azure/event-grid/overview)
- [Azure Cost Management](https://learn.microsoft.com/azure/cost-management-billing/)
