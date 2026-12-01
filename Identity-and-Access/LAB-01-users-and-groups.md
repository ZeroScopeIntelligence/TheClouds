# Lab 01: Create Microsoft Entra Users, Security Groups, and Membership

## Objective
Create four ordinary cloud-only Microsoft Entra ID test users and two security groups. Add two users to each group.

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

## Sample Employee Directory

| Employee name | Suggested username | Security group | Department |
| --- | --- | --- | --- |
| James Wilson | `jwilson` | `Resource Readers` | Finance |
| Emily Carter | `ecarter` | `Resource Readers` | Compliance |
| Michael Rodriguez | `mrodriguez` | `Storage Contributors` | IT |
| Sophia Martinez | `smartinez` | `Storage Contributors` | Development |

These are standard human user identities, not service principals or managed identities. Use your tenant's verified domain when creating each user's sign-in name; the usernames above are suggestions.

## Prerequisites
An authorized Entra tenant, permission to create users and groups, and permission to assign Azure RBAC roles in Lab 02. Use a dedicated non-production tenant where possible.

## Quick Start: Create Your First Security Group in the Azure Portal

This walkthrough uses the main Azure portal at [https://portal.azure.com/](https://portal.azure.com/). You will create a Microsoft Entra ID security group.

1. Sign in to the [Azure portal](https://portal.azure.com/) using an authorized account in your dedicated lab tenant.
2. Select the **Search** bar at the top of the portal.
3. Search for **Groups**, then open **Groups** under **Microsoft Entra ID**.
4. Select **New group**.
5. Set **Group type** to **Security**.
6. Enter a readable **Group name**, such as **Resource Readers**. Group names can contain spaces.
7. Add a short description if the form provides one, such as `Read-only access for the lab resource group`.
8. Set **Membership type** to **Assigned**. This lets you choose members manually for this beginner exercise.
9. You can leave **Owners** and **Members** empty and add them after creation, or select the appropriate lab users if you have already created them.
10. Select **Create**. Open the group from the Groups list and confirm it was created.

**You have now created your first Microsoft Entra ID security group.** Repeat these steps for `Storage Contributors` and any other groups required by the sample directory. Creating a group only organizes identities; it does not grant Azure resource access. Azure RBAC role assignments are configured separately in Lab 02.

To add users after creating the group, open **Groups → All groups → [your group] → Members → Add members**, select the intended user accounts, and confirm. Verify the members appear in the group's member list.

## Steps: Create Groups

Use the same Azure portal search workflow for every group:

1. Open [Azure portal](https://portal.azure.com/) and sign in to your authorized lab tenant.
2. Select the top **Search** bar and search for **Groups**.
3. Open **Groups** under **Microsoft Entra ID**, then select **New group**.
4. Set **Group type** to **Security**.
5. Enter the group **Name** using the exact names in the directory below. Use **Assigned** for **Membership type**.
6. If the form includes **Owners** or **Members**, add only the intended lab accounts. You can also create the group first and add members afterward.
7. Select **Create**, then open the group and verify it appears in the list.

Create `Resource Readers` and `Storage Contributors` for the first exercise. For the expanded directory, create each distinct group name shown in the roster. Group display names may contain spaces; keep spelling and spacing consistent across labs.

## Quick Start: Create Your First User in the Azure Portal

This walkthrough uses the main Azure portal at [https://portal.azure.com/](https://portal.azure.com/). You will create a cloud-only Microsoft Entra ID user.

1. Sign in to the [Azure portal](https://portal.azure.com/) using an authorized account in your dedicated lab tenant.
2. Select the **Search** bar at the top of the portal.
3. Search for **Users**, then open **Users** under **Microsoft Entra ID**.
4. Select **New user**, then choose **Create new user**.
5. In **User principal name**, enter the username you want the user to sign in with (for example, `obennett`) and select your tenant's verified domain.
6. In **Display name**, enter the user's full name (for example, **Olivia Bennett**). If the form shows separate **First name** and **Last name** fields, fill those in too.
7. Complete the required password and account options. Use a unique initial password that meets your tenant's requirements and this repository's minimum 12-character / one-special-character standard. Do not reuse passwords or save them in GitHub. Deliver the initial password securely and require a password change at first sign-in when that option is available.
8. Select **Review + create**.
9. Review the username, verified domain, display name, and other details. When everything is correct, select **Create** to create the user.
10. Open the new user under **Users** to confirm the account was created. Add the user to the appropriate security group as described in the group-membership steps below.

**You have now created your first Microsoft Entra ID user.** Repeat these steps for each fictional test user, using a unique username and password for every account. Portal labels can change slightly as Microsoft updates Azure.

**Important:** Creating a user does not automatically grant access to Azure subscriptions or resources. Add only the required group membership, directory roles, or Azure RBAC assignments in the later labs. Do not grant administrator permissions by default.

## Steps: Create Users

1. Open [Azure portal](https://portal.azure.com/) and use the top **Search** bar to find **Users** under **Microsoft Entra ID**.
2. Select **New user → Create new user**.
3. Create James Wilson (`jwilson`), Emily Carter (`ecarter`), Michael Rodriguez (`mrodriguez`), and Sophia Martinez (`smartinez`). Enter each display name and a unique user principal name under your tenant's verified domain.
4. Complete the required account settings, select **Review + create**, verify the details, and select **Create**. Follow tenant password requirements; never place passwords in this repository.
5. Use the top **Search** bar to find **Groups** under **Microsoft Entra ID**. Open **Resource Readers → Members → Add members** and add James Wilson and Emily Carter.
6. Open **Storage Contributors → Members → Add members** and add Michael Rodriguez and Sophia Martinez.
7. Confirm both users appear in the correct group. If a user does not appear in the picker immediately, refresh the page and verify the user was created in the same tenant.

## Validation
Open each group and verify it contains the two intended members. No Azure resource role is assigned in this lab; that occurs in Lab 02.

## Important Distinction
Entra ID manages users and groups. Azure RBAC controls access to Azure resources. Creating a group does not automatically give it access to a subscription or resource.


## Expanded fictional company directory

Use this fictional roster to practice department-based identity administration. These are sample names and usernames only; check for naming conflicts and use your provider's required sign-in format.

| Employee | Username | Department | Group |
|---|---|---|---|
| Olivia Bennett | `obennett` | Human Resources | `HR Readers` |
| Ethan Brooks | `ebrooks` | Human Resources | `HR Staff` |
| Maya Patel | `mpatel` | Sales | `Sales Users` |
| Noah Thompson | `nthompson` | Sales | `Sales Users` |
| Ava Garcia | `agarcia` | Finance | `Finance Readers` |
| Liam Chen | `lchen` | Finance | `Finance Analysts` |
| Sophia Martinez | `smartinez` | IT | `IT Operators` |
| James Wilson | `jwilson` | IT | `IT Auditors` |
| Isabella Rivera | `irivera` | Development | `Development Engineers` |
| Lucas Kim | `lkim` | Development | `Development Engineers` |
| Mia Johnson | `mjohnson` | Support | `Support Readers` |
| Daniel Lewis | `dlewis` | Support | `Support Operators` |

Create each distinct group in the table, create the 12 test users, and add each user to the group shown. Never store passwords, API keys, access keys, or tokens in this repository.

### Suggested access boundaries

- **HR:** access only to dedicated HR lab resources; do not grant access to real employee records.
- **Sales:** application-specific access to a dedicated sales test resource.
- **Finance:** read-only or analytics access to isolated finance test resources.
- **IT:** separate operational and audit groups; audit membership must not imply administrative rights.
- **Development:** permissions scoped to a dedicated development environment.
- **Support:** diagnostic access limited to approved support resources.

Do not attach broad administrator permissions to department groups. Apply the narrowest resource-specific permissions and test both allowed and denied actions.

Entra groups organize identities; Azure RBAC role assignments grant access to Azure resources at a defined scope. Keep directory roles separate from resource roles.


## Cleanup
Keep these test identities and groups for Labs 02 and 03. Remove them after the exercise if they are not used elsewhere.

## References
- [Create users in Microsoft Entra ID](https://learn.microsoft.com/entra/fundamentals/how-to-create-delete-users)
- [Manage groups](https://learn.microsoft.com/entra/fundamentals/how-to-manage-groups)
