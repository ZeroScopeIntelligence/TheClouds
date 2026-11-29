# Automation

Learn to automate Google Cloud administration with command-line tools, scripts, monitoring events, and cost-aware resource operations.

## Learning tracks

| Track | Focus | Planned exercises |
| --- | --- | --- |
| Scripting and CLI Automation | Google Cloud CLI, Python with Google Cloud client libraries, and shell scripting | Verify active account and project; inventory lab resources; produce a sanitized resource report |
| Monitoring and Event Automation | Cloud Monitoring, Cloud Logging, Eventarc, and notifications | Create a low-cost alert; inspect a test event; route a notification |
| Cost and Resource Automation | Cloud Billing budgets, labels, Cloud Scheduler, and safe cleanup | Review a budget; inventory labeled lab resources; build a confirmation-first cleanup plan |

## Safety and cost requirements

- Use a dedicated lab project and least-privilege identity.
- Confirm the active account and project before running commands.
- Never hardcode credentials or commit service-account keys, tokens, or secret files.
- Begin with read-only inventory and preview operations.
- Require explicit confirmation before changing or deleting resources.
- Restrict cleanup to resources created for the exercise and identified by a unique lab label or explicit allowlist.
- Check for dependent resources and review Cloud Billing after each exercise. Stopping a VM does not remove every associated charge.

## Lab documentation

Each exercise should include its objective, prerequisites, commands or scripts, expected output, validation, cleanup steps, cost notes, and lessons learned. Use the repository's lab template when available.

## Official documentation

- [Google Cloud CLI](https://cloud.google.com/cli/docs)
- [Google Cloud Python client libraries](https://cloud.google.com/python/docs/reference)
- [Cloud Monitoring](https://cloud.google.com/monitoring/docs)
- [Eventarc](https://cloud.google.com/eventarc/docs)
- [Cloud Billing budgets](https://cloud.google.com/billing/docs/how-to/budgets)
