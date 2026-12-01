# Microsoft Entra ID and Azure RBAC

## Purpose

Learn how identities are created, organized into groups, assigned permissions, and tested using least privilege.

## How This Provider Works

Microsoft Entra ID manages users and security groups. Azure RBAC assigns resource roles to groups at a defined scope. Group members inherit the resource access. Entra directory roles are separate from Azure resource RBAC roles.

## Quick Start: Create Your First Azure IAM User

Start in the Azure portal and create a Microsoft Entra ID user before moving on to groups and permissions.

1. Open [https://portal.azure.com/](https://portal.azure.com/) and sign in to your authorized lab tenant.
2. Select the **Search** bar at the top of the portal and search for **Users**.
3. Open **Users** under **Microsoft Entra ID**.
4. Select **New user**, then choose **Create new user**.
5. Enter a unique **User principal name** (username) and select your tenant's verified domain.
6. Enter the user's **Display name** (full name). Complete any required first-name and last-name fields.
7. Complete the required account and password settings. Use a unique initial password that meets the tenant's requirements and the repository's minimum 12-character / one-special-character standard. Do not save passwords in GitHub or lab notes.
8. Select **Review + create**, verify the details, then select **Create**.
9. Open the new user record to confirm it exists. Continue to Lab 01 to create security groups and add the user to the appropriate group.

**You have created your first Microsoft Entra ID user.** This creates an identity only; it does not automatically grant access to Azure subscriptions or resources. Add only the group membership and permissions needed for the lab.

## Quick Start: Create Your First Azure IAM Security Group

After creating your first user, create a security group to organize users before assigning any resource permissions.

1. Open [https://portal.azure.com/](https://portal.azure.com/) and sign in to your authorized lab tenant.
2. Select the **Search** bar at the top of the portal and search for **Groups**.
3. Open **Groups** under **Microsoft Entra ID**.
4. Select **New group**.
5. Set **Group type** to **Security**.
6. Enter a clear **Group name**, such as `Resource Readers`. Add a description if the form provides that field.
7. Set **Membership type** to **Assigned** for this beginner lab.
8. Leave owners and members empty for now, or add your lab user if you are ready to practice membership.
9. Select **Create**. Open the group and confirm its name and settings.
10. To add users later, open the group, select **Members**, choose **Add members**, select the user, and confirm the selection.

**You have created your first Microsoft Entra ID security group.** A group organizes identities; it does not automatically grant access to Azure subscriptions or resources. Resource access is assigned separately through Azure RBAC at an appropriate scope.

Use the same Azure portal top-search workflow throughout this section: search for **Users** to create accounts, then search for **Groups** to create security groups and manage membership. For the full walkthrough, sample user directory, group creation, membership, validation, and cleanup, follow [Lab 01: Create users, groups, and membership](./LAB-01-users-and-groups.md).

---

## Lab Sequence

| Lab | Topic | Status |
| --- | --- | --- |
| 01 | [Create users, groups, and membership](./LAB-01-users-and-groups.md) | Ready |
| 02 | [Assign different policies or roles to groups](./LAB-02-group-permissions.md) | Ready |
| 03 | [Test, audit, and clean up access](./LAB-03-test-and-cleanup.md) | Ready |
| 04 | [Department-based identity directory](./LAB-04-department-directory.md) | Ready |

## Permission Design

| Group | Permission | Scope |
| --- | --- | --- |
| `Resource Readers` | `Reader` | Dedicated lab resource group |
| `Storage Contributors` | `Storage Blob Data Contributor` | Dedicated test storage resource |

## Troubleshooting

See the [troubleshooting guide](../Troubleshooting/README.md) for permission errors, group membership, API credentials, and audit diagnostics.

## Identity and Credential Security Standard

Apply this baseline whenever creating a human user account:

- **Unique identity:** Give every person an individual account and a unique username within the organization or identity directory. Check for existing names and follow a consistent naming convention; never share accounts or reuse another person's identity.
- **Least privilege by default:** Start with no permissions beyond what is required to sign in. Grant only the minimum role and resource scope needed for the person's current duties. Prefer group-based assignments, narrow resource scopes, and read-only access when sufficient. Do not grant Administrator, Owner, or equivalent broad roles by default.
- **Password baseline:** Require a password of at least **12 characters** with at least **one special character**. Each account must have its own unique password; never reuse passwords between users, accounts, or services. Use a randomly generated password or a long, memorable passphrase that meets the provider's rules.
- **MFA:** Enable multi-factor authentication wherever supported, and require it for privileged accounts.
- **Credential handling:** Deliver initial credentials securely, require a change at first sign-in when the platform supports it, and store credentials only in an approved password manager. Never write passwords, recovery codes, API keys, or tokens in GitHub, lab notes, screenshots, or source code.
- **Provider enforcement:** Treat the 12-character / one-special-character rule as this repository's minimum lab standard. Configure the provider or identity platform to enforce it where supported, and always meet any stronger organization or provider requirement. Do not weaken a provider policy to fit the lab.
- **Non-human identities:** Do not use a human password for workloads. Prefer managed/workload identities and short-lived credentials; scope service accounts and API credentials to the specific task.

After account creation, verify the user's effective permissions and test that actions outside the assigned duties are denied. Remove temporary access when it is no longer needed.

## Safety Checklist

- Use disposable lab identities in a non-production environment.
- Do not use root or primary administrator accounts for routine tests.
- Enable MFA for privileged identities.
- Avoid broad administrator permissions.
- Review every role's effective permissions and scope.
- Remove temporary access after testing.

## References

- [Lab template](../LAB-TEMPLATE.md)
- [Notes](../NOTES.md)
- [Official documentation](https://learn.microsoft.com/entra/identity/)
