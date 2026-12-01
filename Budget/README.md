# Azure Cost Management: Create a Monthly Budget

## Objective

Create a small monthly cost budget in the Azure portal and add an email recipient for budget notifications. This helps you monitor spending while working through Azure labs.

## Steps: Create a $5 Monthly Budget

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. In the search bar at the top of the portal, search for **Budgets**.
3. Open **Budgets** from the search results.
4. Select **Add budget**.
5. Enter a unique budget name. For this walkthrough, the example name is `budget`. If that name is already in use at the selected scope, choose another unique name.
6. Under **Reset period**, select **Monthly**.
7. Under **Amount**, enter **5** (USD $5).
8. Select **Next**.
9. Under **Recipients**, enter the email address that should receive budget notifications.
10. Review the settings and select **Create**.

## Verify the Budget

- Return to the Budgets page and confirm that your new budget appears.
- Check that the reset period is **Monthly** and the budget amount is **$5**.
- Confirm that the intended email address is listed as a notification recipient.

## Important: A Budget Is Not a Spending Cap

An Azure budget tracks costs against the amount you set and can send notifications when configured thresholds are reached. **It does not automatically stop resources, prevent new deployments, or guarantee that your bill will stay at or below $5.**

Continue to review Cost Management, check resource usage, and delete lab resources when finished. Charges may still occur before notifications arrive, and some usage or billing data can be delayed.

## Lab Checklist

- [ ] Opened Budgets from the Azure portal search bar
- [ ] Created a uniquely named budget
- [ ] Selected a monthly reset period
- [ ] Set the amount to $5 USD
- [ ] Added an email recipient
- [ ] Created the budget and verified its settings

## Official Documentation

- [Azure Cost Management documentation](https://learn.microsoft.com/azure/cost-management-billing/)
- [Create and manage Azure budgets](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
