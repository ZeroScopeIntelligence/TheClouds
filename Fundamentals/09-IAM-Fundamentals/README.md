# 09 – Identity and Access Management (IAM) Fundamentals

IAM controls who or what can access cloud resources and which actions they can perform.

## Core concepts

- **Identity:** A person, application, service, or workload represented in an identity system.
- **Authentication:** Verifying an identity.
- **Authorization:** Determining what an authenticated identity is allowed to do.
- **Role:** A collection of permissions that can be assigned or assumed.
- **Policy:** A set of rules defining allowed or denied actions.
- **MFA:** Multi-factor authentication adds another verification factor.
- **Least privilege:** Grant only the permissions needed for a task.

## Security baseline

1. Use individual identities; do not share accounts.
2. Require MFA where supported, especially for privileged access.
3. Grant the minimum permissions necessary.
4. Prefer roles and short-lived credentials for workloads.
5. Review access regularly and remove unused permissions.
6. Never store credentials, tokens, or private keys in source control.

## Provider identity systems

- AWS: [AWS Identity and Access Management](https://docs.aws.amazon.com/iam/)
- Azure: [Microsoft Entra ID](https://learn.microsoft.com/entra/identity/) and [Azure RBAC](https://learn.microsoft.com/azure/role-based-access-control/)
- Google Cloud: [Cloud IAM](https://cloud.google.com/iam/docs)

Provider-specific IAM exercises belong in the corresponding cloud branch. Use an isolated lab environment and follow account eligibility and permission requirements.
