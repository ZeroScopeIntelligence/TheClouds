# 09 – Identity and Access Management (IAM) Fundamentals

Identity and Access Management (IAM) controls **who or what can access cloud resources and which actions they can perform**. It helps organizations manage identities, authenticate users, authorize actions, and apply least-privilege access.

## Learning objectives

By completing this lesson, you should be able to:

- Explain the difference between identity, authentication, and authorization.
- Describe users, groups, roles, and policies.
- Explain multi-factor authentication (MFA) and least privilege.
- Understand how cloud providers implement identity and access controls.
- Recognize why workload identities and short-lived credentials are preferred over embedded secrets.

## Core concepts

| Concept | Meaning |
| --- | --- |
| Identity | A person, application, service, or workload represented in an identity system. |
| Authentication | Verifying that an identity is who or what it claims to be. |
| Authorization | Determining which actions an authenticated identity is allowed to perform. |
| User | An identity representing a person or, in some systems, an application. |
| Group | A collection of identities that can receive common access assignments. |
| Role | A set of permissions that can be assigned or assumed for a particular purpose. |
| Policy | A set of rules defining which actions are allowed or denied and, depending on the platform, under what conditions. |
| MFA | Multi-factor authentication adds another verification factor beyond a password. |
| Least privilege | Grant only the permissions needed to complete a task. |

## How IAM works

A simplified access decision follows this sequence:

1. A user or workload presents an identity.
2. The identity system authenticates it.
3. The cloud platform evaluates the permissions and applicable policies.
4. The platform allows or denies the requested action.
5. Access activity may be recorded in audit logs.

Authentication does not automatically mean authorization. A successful sign-in does not grant permission to every resource.

## Security baseline

1. Use individual identities; do not share accounts.
2. Require MFA where supported, especially for privileged access.
3. Grant the minimum permissions necessary and scope them to the smallest practical resource boundary.
4. Prefer group-based assignments where they make access easier to manage and audit.
5. Prefer roles, managed identities, workload identities, and short-lived credentials for applications and services.
6. Review access regularly and remove unused permissions.
7. Protect privileged accounts and avoid using them for routine work.
8. Never store passwords, access keys, tokens, or private keys in source control.

## Provider identity systems

- **AWS:** [AWS Identity and Access Management (IAM)](https://docs.aws.amazon.com/iam/)
- **Microsoft Azure:** [Microsoft Entra ID](https://learn.microsoft.com/entra/identity/) and [Azure role-based access control (RBAC)](https://learn.microsoft.com/azure/role-based-access-control/)
- **Google Cloud:** [Identity and Access Management (IAM)](https://cloud.google.com/iam/docs)

Each provider uses different terminology and permission models. Learn the shared concepts first, then practice the provider-specific workflows in the corresponding branch.

## Knowledge check

1. What is the difference between authentication and authorization?
2. Why should each person have an individual account?
3. How does MFA improve account security?
4. What does least privilege mean?
5. Why are short-lived workload credentials generally preferable to long-lived embedded keys?

## Further reading

- [AWS IAM documentation](https://docs.aws.amazon.com/iam/)
- [Microsoft Entra documentation](https://learn.microsoft.com/entra/)
- [Google Cloud IAM documentation](https://cloud.google.com/iam/docs)

Provider-specific IAM exercises belong in the corresponding cloud branch. Use an isolated lab environment, follow account eligibility and permission requirements, and remove temporary identities and access assignments after each exercise.
