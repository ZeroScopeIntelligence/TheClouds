# Microsoft Azure Cloud Labs

Hands-on cloud learning for Microsoft Azure, part of ZeroScope Solutions Cloud Labs.

## Start Here: Prepare Your Azure Lab Account

Before starting the labs, set up a separate account for learning and testing. Keeping lab activity separate from your everyday personal account helps you organize access, notifications, and cloud resources.

1. Create a **new Outlook.com email address** to use for your Azure lab activities. Visit [Outlook.com](https://outlook.live.com/) and select **Create free account**.
2. Use this dedicated email address when signing up for and managing your Azure lab environment. Keep access to the inbox because Azure may send verification messages, budget alerts, and service notifications.
3. Go to the [Azure portal](https://portal.azure.com/) and sign in or begin setting up your Azure account and subscription.
4. Review the subscription, billing details, and any free-trial or credit terms before creating resources. Availability and eligibility for free offers vary.
5. Enable multifactor authentication (MFA), use a strong unique password, and keep recovery information secure.

**Important:** A separate Outlook email address does not make Azure free, create a spending limit, or prevent charges. Use only an account you are authorized to manage, and monitor costs throughout your labs.

## First Task: Set a Monthly Azure Budget

Before deploying lab resources, create a small monthly budget so you can receive cost notifications.

- [Create a $5 monthly budget and configure email notifications](./Budget/README.md)

The budget guide walks through searching for **Budgets**, selecting **Add budget**, entering a unique name, choosing **Monthly**, setting the amount to **$5**, adding an email recipient, and selecting **Create**.

**Budget reminder:** An Azure budget is a monitoring and notification tool. It does not automatically stop resources or cap your bill. Check the Cost Management page regularly.

## Fundamentals

Start with the [Microsoft Azure Fundamentals](./Fundamentals/README.md) guide to understand the purpose of the platform's core services, infrastructure, networking, identity, security, monitoring, automation, and cost-management tools before completing hands-on labs.

## Start Here: Identity and Access Management

The first learning track covers identity creation, groups, group membership, permission assignment, access testing, and cleanup.

- [IAM learning path](./Identity-and-Access/README.md)
- [Lab 01: Create users and groups](./Identity-and-Access/LAB-01-users-and-groups.md)
- [Lab 02: Assign different permissions to groups](./Identity-and-Access/LAB-02-group-permissions.md)
- [Lab 03: Test, audit, and clean up access](./Identity-and-Access/LAB-03-test-and-cleanup.md)
- [Lab 04: Department-based identity directory](./Identity-and-Access/LAB-04-department-directory.md)
- [Policy and role reference](./Identity-and-Access/POLICY-REFERENCE.md)

## Hybrid Identity: Active Directory and Microsoft Entra ID

- [Lab: Connect VMware Windows Server Active Directory to Microsoft Entra ID](./Identity-and-Access/Hybrid-Identity/README.md) — build a local AD DS domain, join a separate Windows Server VM, and configure Microsoft Entra Connect Sync for a dedicated test tenant.

## SSH Labs

- [SSH learning path](./SSH/README.md)
- [Lab 01: Configure secure SSH access to a Linux VM](./SSH/LAB-01-secure-ssh-access.md)

## Troubleshooting

- [Troubleshooting: permissions, credentials, and access](./Troubleshooting/README.md)

## Learning Areas

- [Fundamentals](./Fundamentals/README.md)
- [Firewall Rules](./Firewall/README.md)
- [Compute](./Compute/README.md)
- [Storage](./Storage/README.md)
- [Identity and Access](./Identity-and-Access/README.md)
- [Security](./Security/README.md)
- [Monitoring and Logging](./Monitoring-and-Logging/README.md)
- [Automation](./Automation/README.md)
- [Docker](./Docker/README.md)
- [Applications](./Applications/README.md)
- [Projects](./Projects/README.md)

## Important: Delete Lab Resources and Check Billing

**When you finish a lab, remove everything you created specifically for that exercise.** Do not leave test resources running or accessible after you are done.

Before ending each lab:

1. Delete lab-created resources, including virtual machines, disks, snapshots, storage buckets or containers, databases, public IP addresses, load balancers, and temporary networking components.
2. Remove temporary users, groups, role assignments, policies, service accounts, service principals, and test credentials that are no longer needed.
3. Revoke temporary access keys, API keys, tokens, and other credentials created for the exercise.
4. Check the provider console to confirm that lab resources have been deleted and that no dependent resources remain.
5. Review the billing or cost-management dashboard for usage and charges. Some charges may appear later, and deleting a resource does not necessarily remove charges already incurred or charges for related services.
6. Keep only sanitized notes and screenshots needed for learning. Never save passwords, keys, tokens, or personal information in the repository.

**Your main ongoing cost consideration is any usage or charges generated by your cloud account.** Review pricing before deploying resources, monitor usage, and check billing after cleanup. Free-tier offers and budgets are not guaranteed spending limits.

Only delete resources you created for the lab and are authorized to remove. Do not delete shared, production, or other people's resources.

If you cannot confirm that a resource has been removed, stop and check the provider's official documentation or ask the account owner for help.

---

## Lab Workflow

1. Review the objective and prerequisites.
2. Use a dedicated lab account, tenant, organization, or project.
3. Create test identities and groups.
4. Grant only the permissions required at the narrowest practical scope.
5. Test both allowed and denied actions using non-administrator identities.
6. Record results and remove temporary access and resources.

## Security Rules

- Do not use the root account or primary administrator identity for routine exercises.
- Enable MFA for privileged accounts.
- Never commit passwords, access keys, tokens, private keys, or recovery codes.
- Do not grant broad administrator permissions to solve permission errors.
- Review costs before creating billable resources.
- Use only accounts and environments you are authorized to manage.

## Official Documentation

- [Microsoft Azure documentation](https://learn.microsoft.com/azure/)

---

**ZeroScope Solutions**  
Stay Curious. Stay Sharp. Stay Secure.
