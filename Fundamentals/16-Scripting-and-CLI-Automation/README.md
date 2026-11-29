# Scripting and CLI Automation

## Overview

Cloud automation uses scripts, command-line interfaces (CLIs), and APIs to perform repeatable management tasks. Instead of clicking through a console for every operation, administrators can use scripts to inspect resources, apply configuration, and produce consistent results.

This lesson introduces provider-neutral automation concepts. Provider-specific command examples and labs belong in the AWS, Azure, and Google Cloud branches.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain when to use a CLI, script, SDK, or API.
- Describe how Python, Bash, and PowerShell can automate cloud tasks.
- Identify the role of AWS CLI, Azure CLI, and Google Cloud CLI.
- Use variables, loops, conditions, functions, and error handling in automation.
- Apply safe credential handling and least-privilege access.

## 1. Command-line interfaces

A cloud CLI lets you manage cloud resources from a terminal. Common examples include:

| Provider | CLI | Typical command prefix |
| --- | --- | --- |
| AWS | AWS CLI | `aws` |
| Microsoft Azure | Azure CLI | `az` |
| Google Cloud | Google Cloud CLI | `gcloud` |

CLIs are useful for listing resources, checking configuration, deploying services, and scripting repeatable workflows. Before running a command, verify the active account, subscription, project, and region.

## 2. Scripting languages

| Language | Common use |
| --- | --- |
| Python | Cross-platform scripts, SDKs, APIs, reports, and automation logic |
| Bash | Linux shell tasks, command pipelines, and scheduled scripts |
| PowerShell | Windows administration, cross-platform scripting, and cloud modules |

Choose a language based on the environment, available SDKs, team familiarity, and task requirements.

## 3. Core automation building blocks

- **Variables:** Store resource names, regions, project IDs, and configuration values.
- **Conditions:** Make decisions based on resource state or command results.
- **Loops:** Process a list of resources consistently.
- **Functions:** Reuse well-defined operations.
- **Error handling:** Detect failures, report them, and avoid continuing in an unsafe state.
- **Logging:** Record what the script checked or changed without recording secrets.

## 4. A safe automation workflow

1. Define the task and the exact resources in scope.
2. Confirm the active account, tenant, project, and environment.
3. Use a read-only or preview mode first, when available.
4. Request only the permissions required for the task.
5. Validate inputs and restrict operations to explicitly named lab resources.
6. Log actions and errors without exposing credentials or personal data.
7. Require confirmation before destructive changes.
8. Verify the result and clean up lab-created resources.

## 5. Credentials and permissions

- Prefer managed identities, workload identities, or short-lived credentials.
- Never hardcode passwords, access keys, tokens, or private keys.
- Do not commit secret files or environment files to GitHub.
- Use least privilege and separate lab identities from personal or production identities.
- Revoke temporary credentials when the exercise is complete.

## Knowledge check

1. What is one advantage of using a CLI instead of manually using a web console?
2. When might Python be a better choice than a shell script?
3. Why should a script verify its active cloud project or subscription before making changes?
4. Why should destructive automation include a preview and confirmation step?
5. What is the safest way to provide credentials to an automation tool?

## Further reading

- [AWS CLI documentation](https://docs.aws.amazon.com/cli/)
- [Azure CLI documentation](https://learn.microsoft.com/cli/azure/)
- [Google Cloud CLI documentation](https://cloud.google.com/cli/docs)
- [Python documentation](https://docs.python.org/3/)
- [PowerShell documentation](https://learn.microsoft.com/powershell/)
