# 12 – Monitoring and Logging

Monitoring helps teams understand system health and performance. Logging records events that can support troubleshooting, auditing, and security investigations.

## Key concepts

- **Metric:** A numeric measurement over time, such as CPU utilization or request count.
- **Log:** A timestamped record of an event.
- **Alert:** A notification triggered when a defined condition is met.
- **Dashboard:** A visual summary of metrics, logs, or service health.
- **Audit trail:** Records of actions performed in an environment.

## What should be monitored?

- Availability and service health.
- CPU, memory, storage, and network utilization.
- Application errors and response times.
- Authentication and authorization events.
- Configuration changes and administrative activity.
- Cost and resource usage.

## Provider examples

- AWS: [CloudWatch](https://docs.aws.amazon.com/cloudwatch/) and [CloudTrail](https://docs.aws.amazon.com/cloudtrail/)
- Azure: [Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/) and [Activity Log](https://learn.microsoft.com/azure/azure-monitor/essentials/activity-log)
- Google Cloud: [Cloud Monitoring](https://cloud.google.com/monitoring/docs) and [Cloud Audit Logs](https://cloud.google.com/logging/docs/audit)
