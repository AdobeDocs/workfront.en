---
title: First Quarter 2027 Financial Management enhancements
description: First Quarter 2027 Financial Management enhancements
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
---

# First Quarter 2027 Financial Management enhancements

This page describes Financial Management enhancements made with the First Quarter 2027 release to the Preview environment. These enhancements will be made available in the Production environment as noted.

For a list of all changes available at this point in the First Quarter 2027 release cycle, see [First Quarter 2027 release overview](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Date effective job roles for users

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now give a user different job roles for different time periods. When you edit a user's profile, click **Define roles by date**, select the Primary Role and Other Roles, enter the allocation percentage for each role, and select the date when the roles become active. You can set the start date in the future, view the user's previous roles, and remove the date definition.

Workfront uses the job roles that are active on the date of the work when it calculates financial information. For example, hours that a user logged while they were a Junior Designer are costed and billed at the Junior Designer rate, even after the user is promoted to Senior Designer. Date effective job roles are used in actual cost and revenue, planned cost and revenue, staffing plans, and the cost per hour in the Resource Planner.

A cost rate or billing rate that is set directly on the user's profile still takes priority over a job role rate.

For more information, see [Edit a user's profile](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md) and [Overview of revenue and cost hierarchy](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md).

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## Deactivate exchange rates

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

System administrators can now deactivate currencies from the list of exchange rates.

Deactivating a currency instead of deleting it allows you to activate it again later.

Deactivated currencies are not shown as list options. For example, a deactivated currency cannot be set as the default currency on a project. If a project is set with that currency and exchange rate before the deactivation, the currency remains on the project.

For information, see [Set up exchange rates](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).
