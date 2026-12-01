# Lab 04: Department-Based Identity Directory

## Objective

Build a fictional company identity directory with HR, Sales, Finance, IT, Development, and Support departments. Create department groups, add test users, and document least-privilege access boundaries.

## Sample directory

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

## Steps

Use the same portal workflow practiced in Lab 01. Work only in a dedicated non-production Entra tenant.

1. Open [Azure portal](https://portal.azure.com/) and sign in to your authorized lab tenant.
2. Use the top **Search** bar to find **Groups** under **Microsoft Entra ID**.
3. Select **New group**. Choose **Security** for **Group type**, enter the group name exactly as shown in the directory, and choose **Assigned** for **Membership type**.
4. Select **Create**. Repeat until every distinct department group in the table exists.
5. Use the top **Search** bar to find **Users** under **Microsoft Entra ID**. Select **New user → Create new user**.
6. Create the fictional users one at a time. Enter each user's display name and a unique user principal name using your tenant's verified domain. Complete the required settings, select **Review + create**, verify the details, and select **Create**.
7. Return to **Groups** using the top Search bar. Open each group, select **Members → Add members**, and add the user or users listed for that group.
8. Open each group and verify its membership before moving on.
9. Apply permissions only after identifying the exact lab resources each group needs. Assign Azure RBAC roles at the narrowest suitable scope, as demonstrated in Lab 02.
10. Test with non-administrator identities and record allowed and denied actions.
11. Never record passwords, tokens, API keys, or private keys.

## Provider-specific identity model

Create users and security groups in Microsoft Entra ID. Assign Azure RBAC roles to groups at the narrowest resource, resource-group, or subscription scope needed. Entra directory roles and Azure resource roles are different.

## Validation checklist

- [ ] All 12 fictional users exist in the lab identity directory.
- [ ] Each department group exists.
- [ ] Each user is a member of the intended group.
- [ ] Permissions match the documented access boundaries.
- [ ] Users are denied access to unrelated department resources.
- [ ] No real credentials or production identities were committed.

## Cleanup

Remove test users, groups, and role assignments when the exercise series is complete. Keep only identities required by other labs.

## Next

Continue with [Lab 02: Group permissions](./LAB-02-group-permissions.md) and [Lab 03: Test, audit, and cleanup](./LAB-03-test-and-cleanup.md).
