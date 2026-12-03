---
user-type: administrator
product-area: system-administration;setup
navigation-topic: exchange-rates
title: Set Up Exchange Rates
description: Exchange rates impact all financial elements in Workfront. The base currency is the default currency for all projects throughout the system.
feature: System Setup and Administration
role: Admin
author: Lisa
exl-id: 149c08de-fd3a-465a-afd1-0b53012d30d8
TQID: 'https://experienceleague.adobe.com/7D54XR0cFqGEbzYzRh9dWHVEKj0xZLR-GYLIe5-0NMo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Set up exchange rates

{{preview-fast-release-general}}

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">*** DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **</p>
-->


As an Adobe Workfront administrator, you can set up currency exchange rates in Workfront. This includes the following:

* Setting the default currency for the Workfront system
* Updating exchange rates in Workfront to match current exchange rates
* Configuring the exchange rates for multiple currencies (doing so enables users to choose a default currency for individual projects)

Exchange rates impact all financial elements in Workfront. The base currency is the default currency for all projects and reports throughout the system, unless it is overridden for a given project or job role. The current base or default currency is indicated with an icon ![Default currency icon](assets/default-icon.png) in the list. You can also select to display financial information in currencies available in your system that are different than the base currency or that of the project when viewing them in a report or list. For more information, see [Create financial data reports with unique exchange rates](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-financial-data-reports-unique-exchange-rates.md).

For more information about overriding the base currency in Workfront for projects and job roles, see the following articles:

* [Change the project currency](../../../manage-work/projects/project-finances/change-project-currency.md) 
* [Create and manage job roles](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)

The way that you set up exchange rates affects whether users can modify exchange rates for a given project.

>[!IMPORTANT]
>
>Exchange rates in Workfront are not dynamic; the value that you set must be updated when changes in exchange rates occur.

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront package</td> 
   <td><p>To set up exchange rates: Any Workfront or Workflow package</p>
       <p>To apply effective dates to exchange rates: Workflow Ultimate package</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront license</td> 
   <td><p>Standard</p>
       <p>Plan</p></td>
  </tr> 
  <tr> 
   <td>Access level configurations</td> 
   <td>System Administrator</td> 
  </tr> 
 </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Set up exchange rates

{{step-1-to-setup}}

1. Click **Project Preferences** > **Exchange Rates**.
1. Click **Add currency**.
1. In the **Add currency** box, begin typing the name of the currency, then click it when it appears in the drop-down list.
1. In the **Exchange rate** field, enter the rate for the currency that you selected, compared to the currency that is set as the base currency in the system.
1. Click **Add** to add the new currency and its exchange rate.
1. (Optional) To change the base (default) currency, do one of the following:

   * Select the check box next to the currency name and select **Make Default** in the action bar at the bottom of the screen.
   * Hover over the currency name and click the **More** menu that appears. Then, select **Make Default**.

     The new default currency is updated with the icon ![Default currency icon](assets/default-icon.png).

     >[!NOTE]
     >
     >The default currency always appears first in the list, regardless of how the list is sorted.

1. <span class="preview">(Optional) To deactivate a currency from use in exchange rates, select the check box next to the currency name, select **Deactivate** in the action bar at the bottom of the screen, and click **Deactivate** in the confirmation box. You cannot deactivate the default currency.</span>

   <span class="preview">Deactivating a currency instead of deleting it allows you to activate it again later. Deactivated currencies are not shown in lists, and a deactivated currency cannot be set as the default currency on a project. If a project is set with the currency and exchange rate before the deactivation, the currency remains on the project.</span>

   <span class="preview">A deactivated currency shows the **Active** box as unchecked. To re-activate the currency, select the check box next to the currency name, select **Activate** in the action bar at the bottom of the screen, and click **Activate** in the confirmation box.</span>

1. (Optional) To delete a currency, select the check box next to the currency name, select **Delete** in the action bar at the bottom of the screen, and click **Delete** in the confirmation box. You cannot delete the default currency.

## Set effective dates on a currency's exchange rates

Effective dates for a currency's exchange rates are configured so that a rate value ends on a specific date and another rate begins. The exchange rate for the correct date is then used in financial calculations.

>[!NOTE]
>
>Configuring date-effective exchange rates defines which system exchange rate applies for a particular date. It does not mean that all project financial calculations use a different exchange rate for each day.
>
>When the **Use date-effective exchange rates from the system** setting is turned on for a project, planned cost and revenue use the system exchange rate that is effective on the project's **Exchange Rate Date**. They do not automatically use the effective rate on each day of planned work.
>
>For information about setting a project to use the system-level date-effective exchange rates, see [Edit projects](/help/quicksilver/manage-work/projects/manage-projects/edit-projects.md#finance).

{{step-1-to-setup}}

1. Click **Project Preferences** > **Exchange Rates**.
1. Select a currency in the list, and click **Manage dates** on the action bar.
1. On the **(currency name) date effective rates** dialog, choose an **End Date** for the current exchange rate.

   Or

   Choose a **Start Date** for the new exchange rate.

   The first exchange rate will not have a start date and the last rate will not have an end date. Some dates are added automatically. For example, if the first rate does not have an end date, and you add an exchange rate with a start date of December 1, 2025, an end date of November 30, 2025 is added to the first rate so that no gaps exist.

   ![Date effective exchange rates dialog](assets/euro-date-effective-rates.png)

1. Type the new **Exchange rate** value.
1. (Optional) Click **Add date effective rate** to add more exchange rates with effective dates for this currency.
1. Click **Save**.

## Enable users to modify the default currency for a project

Users can modify the default currency for a project when the following conditions are met:

* The user has a Standard or Plan license with administrative access to Exchange Rates.

  For more information, see [Grant users administrative access to certain areas](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md).

* More than one currency is enabled on the Workfront system.

For information about how users can change the default currency on a given project, see [Change the project currency](../../../manage-work/projects/project-finances/change-project-currency.md).

## Enable users to modify the default currency for a job role

Users can modify the currency for a job role when the following conditions are met:

* The user has a Standard or Plan license with administrative access to Job Roles.

  For more information, see [Grant users administrative access to certain areas](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md).

* More than one currency is enabled in the Workfront system.

For information about how users can change the default currency on a given job role, see [Create and manage job roles](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md).



