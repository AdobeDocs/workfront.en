---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Build a table report in a Canvas Dashboard
description: You can add a table report to a Canvas Dashboard in order to visualize your data in a table format.
author: Courtney
feature: Reports and Dashboards
exl-id: a7aa8614-6e80-4fc1-88ff-d952d87ddcbc
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/Xcq8aeqqH-JPYtfmbcf1gld93O6N93O9j0wqohss7oQ
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Build a table report in a Canvas Dashboard

{{highlighted-preview}}

>[!IMPORTANT]
>
>The Canvas Dashboards feature is currently only available for users participating in the beta stage. Parts of the feature may not be complete or work as intended during this stage. Please submit any feedback regarding your experience by following the instructions in the [Provide feedback](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) section in the Canvas Dashboards beta overview article.<br>
>If you have feedback regarding a possible bug or technical issue, please submit a ticket to Workfront Support. For more information, see [Contact Customer Support](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


You can add a table report to a Canvas Dashboard in order to visualize your data in a table format.  

![Table report example](assets/table-example-main.png)

## Access Requirements

+++ Expand to view access requirements for the functionality in this article.

 <table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront package</p></td> 
   <td> 
<p>Any </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td> 
<p>Standard </p> 
<p>Plan</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configurations</p></td> 
   <td><p>Edit access to Reports, Dashboards, and Calendars</p>
  </td> 
  </tr>  
</tbody> 
</table> 

For more detail about the information in this table, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
+++

## Prerequisites

You must create a dashboard before you can build a table report. For more information, see [Create a Canvas Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).


## Build a table report in a Canvas Dashboard

There are many configuration options available for building a table report. In this section, we'll walk you through the general process of creating one.

{{step1-to-dashboards}}

1. In the left panel, click **Canvas Dashboards**, then click the name of the dashboard you want to add the report to. 

1. Click **Add report** in the upper-right corner of the page. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **Table**. 

1. In the upper-right corner, click **Create report**. 

1. (Optional) Follow the steps below to configure the **Details** section: 
    
    1. Enter a report **Name**.

    1. Enter a report **Description**.

    1. (Optional) In the **Run this report with the access rights of** field, begin typing the name of the user whose permissions you want the report to use, then select the user when they appear in the list. When you configure a report to run as another user, all viewers of the dashboard see the same data, regardless of their own access level. If you don't select a user, each viewer sees data based on their own permissions.

        >[!IMPORTANT]
        >
        >If the selected user is deactivated or loses access to the relevant workspaces or record types, the report may display incomplete data or fail to render. 

1. Follow the steps below to configure the **Build table** section:

1. In the left panel, click the **Table columns** ![Build table icon](assets/drilldown-column.png) icon. 

    1. Add or remove columns:
      
        1. Click **Add column** and then select the field you want to display as a column in the table. The column appears in the preview section on the right.
        1. Repeat the above step for each column you want to add. 
      
    1. <span class="preview">Configure default sorting options:</span>
      
        1. <span class="preview">To enable sorting for a column, n the **Columns** tab, click the **Sort** ![Sort icon](assets/add-sort-icon.png) icon.</span>
        1. <span class="preview">To set ascending or descending as the default, click the **Sort** tab near the top of the page, then click the **Ascending** ![Ascending icon](assets/ascending-icon.png) or **Descending** ![Descending icon](assets/descending-icon.png) sort icon next to the column you want. The table preview updates to reflect the new sorting order.</span>
        1. <span class="preview">To remove the ability to sort by a column, click the **Sort** tab near the top of the page, then click the **Delete** ![Ascending icon](assets/delete.png) next to the column you want. The table preview updates to reflect the new sorting order.</span>

1. In the left panel, click the **Filter** ![Filter icon](assets/filter-icon.png) icon, then configure the conditions that determine which data displays.

    For more information, see [Filter a report in a Canvas Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

1. In the left panel, click the **Group Settings** ![Group settings icon](assets/drilldown-group-icon.png) icon, then add groupings to organize the report rows.

    For more information, see [Group report data in a Canvas Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Click **Save** to create the report and add it to the dashboard. 

## Build a table report example

In this section, we will go over the steps to create a table report that displays pending document approvals. 

For more information on table report examples, see [Create a report dashboard for review and approvals](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md).

{{step1-to-dashboards}}

1. In the left panel, click **Canvas Dashboards**, then click the name of the dashboard you want to add the report to. 

1. Click **Add report** in the upper-right corner of the page. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **Table**. 

1. In the upper-right corner, click **Create report**. 

1. Follow the steps below to configure the **Details** section: 

    1. Type _Pending approvals_ in the **Name** field. 
    1. Type a description in the **Description** field. This text displays as a tooltip next to the chart name. 

1. Follow the steps below to configure the **Build table** section: 

    1. In the left panel, click the **Table columns** ![Table columns icon](assets/drilldown-column.png) icon.
    1. Click **Add column**.
    1. Scroll down and select **Document Approvals** > **Status**.
    1. Add the following columns:

    <table>
    <tr>
    <td><strong>Project name</strong></td>
    <td>Document Version > Document > Project > Name</td>
    </tr>
    <tr>
    <td><strong>Document name</strong></td>
    <td>Document Version > Document > type <em>Name</em> in the search box.</td>
    </tr>
    <tr>
    <td><strong>Document version</strong></td>
    <td>Document Version > Document > Version</td>
    </tr>
    <tr>
    <td><strong>Deadline</strong></td>
    <td>Document Approval > Approval Stage > Deadline</td>
    </tr>
    <tr>
    <td><strong>Requested by</strong></td>
    <td>Document Approval > Approval Stage > Approval Stage Participants* > Requester > type <em>Name</em> in the search box.</td>
    </tr>
    <tr>
    <td><strong>Requested date</strong></td>
    <td>Document Approval > Approval Stage > Approval Stage Participants* > Created at</td>
    </tr>
    <tr>
    <td><strong>Approver</strong></td>
    <td>Document Approval > Approval Stage > Approval Stage Participants* > Participant User > type <em>Name</em> in the search box.</td>
    </tr>
    </table>


    *Approval Stage Participants is truncated to _Approval Stage Pa.._
    

1. Follow the steps below to configure the **Filter** section: 
    1. In the left panel, click the **Filter** ![filter tab icon](assets/filter-tab.png) icon.
    1. Click **Edit Filter**, then **Add condition**.
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Status**.
    1. Change the operator to **Equal**, then type _pending approval_ in the textbox.
        ![pending approval table filter example](assets/pending-approval-table-filter.png) 
    1. (Optional) Add additional filters as described in the **Optional filters** section below.
1. Click **Save** in the top-right corner of the screen.

## Considerations when building a table report

### Reports with financial data

Users with View or Edit access to Financial Data in their access level will still see financial data in Canvas Dashboard visualizations—even if the View finance permission is removed at the task or project level.

* Users without financial data rights at the access level will not see financial data in reports.
* Users who do see financial data are limited to records they already have permission to view (projects, tasks, issues, etc.). They will not see financial values for records they cannot access.
* Report creators should exercise caution when including financial data in dashboards and be mindful of who they share dashboards with to prevent unintended access.

This is a known limit, and we plan to address it in the future.

### Utilizing the field selector

The **Sections** drop-down in the **Build table** section is designed to narrow down the choices in a field selector to make an object easier to find when building a table report. To start, you would select a base entity object.

* **All Sections**: All object types in Workfront and Workfront Planning.
* **Workfront Objects**: Native Workfront objects.
* **Planning Record Types**: Custom record types defined in Workfront Planning.

![Sections drop-down](assets/sections-dropdown.png)

Once the base entity object has been selected, the **Sections** drop-down then updates with applicable field type options to choose from.

* **All Sections**: Native fields, custom fields, and related objects.
* **All Fields**: Both native and custom fields (excludes relationships).
* **Custom Fields**: Customer-defined fields either on a custom form or Planning record.
* **Workfront Fields**: Native fields only.
* **Relationships**: Connected records.

![Reportable objects selection](assets/reportable-objects-selection.png)

### Referencing children objects

Some parent-to-child relationships are available for columns, filters, and groupings. For more information, see [Referencing children objects](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects) in [Report filter reference for Canvas Dashboards](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).

