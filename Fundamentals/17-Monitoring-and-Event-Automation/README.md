# Monitoring and Event Automation

## Overview

Monitoring collects information about the health, performance, and activity of systems. Event automation uses defined conditions or events to trigger an action, such as sending an alert, opening a ticket, or running an approved response.

Monitoring helps people understand what is happening. Automation can make responses faster and more consistent, but automated actions must be scoped, tested, and observable.

## Learning objectives

- Distinguish metrics, logs, traces, alerts, and events.
- Explain thresholds and alert conditions.
- Describe event-driven automation.
- Identify safe examples of automated remediation.
- Explain why monitoring and audit trails are important.

## 1. Monitoring signals

| Signal | What it tells you | Example |
| --- | --- | --- |
| Metrics | Numeric measurements over time | CPU utilization, memory use, request count |
| Logs | Records of events and application activity | Sign-in events, application errors |
| Traces | How a request moves through components | Request latency across services |
| Events | A change or occurrence that may trigger a workflow | A VM changes state |

## 2. Alerts and thresholds

An alert is generated when a defined condition is met. For example, an alert might notify an administrator when CPU utilization remains above a chosen threshold for a period of time.

Good alerts should be actionable, have clear severity, identify the affected resource, and avoid unnecessary noise. Thresholds should be selected based on the workload rather than copied blindly.

## 3. Event-driven automation

An event-driven workflow generally follows this pattern:

1. A monitored service detects an event.
2. A rule evaluates whether the event matches a condition.
3. A workflow or function is triggered.
4. The workflow performs an approved action.
5. The result is logged and, when appropriate, an operator is notified.

Examples include sending a notification when a VM stops, creating a ticket when a service becomes unhealthy, or collecting diagnostic information after a failed deployment.

## 4. Safe automated remediation

Start with low-risk actions such as notifications and diagnostic collection. For actions that change infrastructure:

- Define exactly which resources are in scope.
- Use least-privilege identities.
- Test in a disposable lab environment.
- Add safeguards, limits, and approval for high-impact actions.
- Prevent repeated triggers from creating loops.
- Log the triggering event, action, outcome, and errors.
- Provide a manual recovery path.

Do not automatically delete resources or change access permissions based only on an unverified alert.

## 5. Provider service examples

| Platform | Monitoring and event services |
| --- | --- |
| AWS | Amazon CloudWatch, EventBridge, CloudTrail |
| Azure | Azure Monitor, alert rules, Event Grid |
| Google Cloud | Cloud Monitoring, Cloud Logging, Eventarc, Audit Logs |

Service capabilities and pricing vary. Review provider documentation and pricing before enabling services.

## Knowledge check

1. How are metrics different from logs?
2. What is an event-driven workflow?
3. Why should an automated response be logged?
4. Why is a notification generally a safer first automation than automatic deletion?
5. What safeguards should be used before automating infrastructure changes?

## Further reading

- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/)
- [Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/overview)
- [Azure Event Grid](https://learn.microsoft.com/azure/event-grid/overview)
- [Google Cloud Monitoring](https://cloud.google.com/monitoring/docs)
- [Google Cloud Eventarc](https://cloud.google.com/eventarc/docs)
