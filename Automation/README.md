# Automation

Learn to automate AWS administration with command-line tools, scripts, monitoring events, and cost-aware resource operations.

## Learning tracks

| Track | Focus | Planned exercises |
| --- | --- | --- |
| [Scripting and CLI Automation](../) | AWS CLI, Python with AWS SDKs, and shell scripting | Verify active identity and region; inventory lab resources; produce a sanitized resource report |
| Monitoring and Event Automation | CloudWatch, EventBridge, notifications, and audit events | Create a low-cost alert; route a test event to a notification; inspect the event history |
| Cost and Resource Automation | AWS Budgets, Cost Explorer, tags, and safe cleanup | Review a budget; inventory tagged lab resources; build a confirmation-first cleanup plan |

## Safety and cost requirements

- Use a dedicated lab account and least-privilege IAM identity.
- Confirm the active AWS account and region before running commands.
- Never hardcode credentials or commit access keys, tokens, or secret files.
- Begin with read-only inventory and preview operations.
- Require explicit confirmation before changing or deleting resources.
- Restrict cleanup to resources created for the exercise and identified by a unique lab tag or explicit allowlist.
- Check for dependent resources and review billing after each exercise. Stopping an instance does not remove every associated charge.

## Lab documentation

Each exercise should include its objective, prerequisites, commands or scripts, expected output, validation, cleanup steps, cost notes, and lessons learned. Use the repository's lab template when available.

## Official documentation

- [AWS CLI](https://docs.aws.amazon.com/cli/)
- [Boto3 documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
