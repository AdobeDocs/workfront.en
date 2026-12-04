---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Build a chart report in a Canvas Dashboard
description: A chart report that visualizes your data as a bar, column, line, or pie chart can be added to a Canvas Dashboard.
author: Courtney
feature: Reports and Dashboards
exl-id: 4262cae8-602f-416d-94b9-409eb9d6241c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/9ZMHrzOvdpkdnbBapJ65HFLutu0lfYmSOCamto-AU0c
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Build a chart report in a Canvas Dashboard

{{highlighted-preview}}

>[!IMPORTANT]
>
>The Canvas Dashboards feature is currently only available for users participating in the beta stage. Parts of the feature may not be complete or work as intended during this stage. Please submit any feedback regarding your experience by following the instructions in the [Provide feedback](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) section in the Canvas Dashboards beta overview article.<br>
>If you have feedback regarding a possible bug or technical issue, please submit a ticket to Workfront Support. For more information, see [Contact Customer Support](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


You can build and add a chart report to a Canvas Dashboard to visualize your data as a bar, column, line, or pie chart. 

![Chart report](assets/chart-report-main.png)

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
<p>Standard</p> 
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

You must create a dashboard before you can build a chart report. For more information, see [Create a Canvas Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).

## Build a chart report in a Canvas Dashboard

There are many configuration options available for building a chart report. In this section, we'll walk you through the general process of creating one.

{{step1-to-dashboards}}

1. In the left panel, click **Canvas Dashboards**, then click the name of the dashboard you want to add the report to. 

1. Click **Add report** in the upper-right corner of the page. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **Chart**.

1. In the top-right corner, click **Create report**.  

1. (Optional) Follow the steps below to configure the **Details** section: 

    1. Enter a report **Name**. 

    1. Enter a report **Description**. 

    1. If desired, uncheck the **Show extra series as "Other"** box.  

        >[!NOTE]
        >
        >There is a maximum number of 60 series that can be displayed in a chart. When this box is checked, any series above the limit are consolidated into an **Other** grouping in the chart.  

    1. (Optional) In the **Run this report with the access rights of** field, begin typing the name of the user whose permissions you want the report to use, then select the user when they appear in the list. When you configure a report to run as another user, all viewers of the dashboard see the same data, regardless of their own access level. If you don't select a user, each viewer sees data based on their own permissions.

        >[!IMPORTANT]
        >
        >If the selected user is deactivated or loses access to the relevant workspaces or record types, the report may display incomplete data or fail to render.


1. Choose which type of chart you want to create:
    * [Bar, column, or line chart](#bar-column-or-line-chart)
    * [Pie chart](#pie-chart)

### Bar, column, or line chart

>[!NOTE]
>
>There may additional fields depending on the field type you select. The options outlined below are standard for all field types.


1. In the left panel, click the **Build chart** ![Build chart icon](assets/build-chart-icon.png) icon.  

1. In the **Chart type** drop-down, select **Bar**, **Column**, or **Line**. 
1. In the second drop-down menu, select the bar, column, or line type: 
    * **Simple**
    * **Multi-series**
    * **Stacked**

1. In the **Bottom (X) axis** section, select the **Update field**, then locate and select the field that contains the data that will be summarized in the chart.
1. In the **Aggregation type** drop-down, select how the data rolls up to produce the chart output.
1. (Optional) Add an axis label in the space provided.
1. (Optional) Toggle **Hide axis** on.
1. (Optional) Input a **Reference line value** to set a target or threshold on the chart.
1. Choose a **Line type** from the drop-down menu. 
1. Select the **Update field** button under the second section, then locate and select the second field you want to display in the chart. 


### Pie chart

>[!NOTE]
>
>There may additional fields depending on the field type you select. The options outlined below are standard for all field types.


1. In the left panel, click the **Build chart** ![Build chart icon](assets/build-chart-icon.png) icon.  

1. In the **Chart type** drop-down, select **Bar**. 
1. In the **Metric** section, select the **Update field**, then locate and select the field that contains the data that will be summarized in the chart.
1. In the **Aggregation type** drop-down, select how the data rolls up to produce the chart output.
1. In the **Segment** section, select the **Update field**, then locate and select the field that contains the segments you want to display in the pie chart.
1. (Optional) In the **Pie** section, toggle **Show segment labels** on to display segment labels.
1. (Optional) Toggle **Show total** on to display the total in the middle of the chart. When enabled, there are additional options to show a center label and choose the value format.
    
>[!NOTE]
>
>Aggregation types display as follows:
>
>* Count aggregation types: The center value displayed is a count of all segments of the chart. 
>* Sum aggregation types: The center value displayed is the aggregated total of the numeric or currency value. 
>* Average, max, and min aggregation types: The center value displays the average, maximum, or minimum value accordingly. 

1. (Optional) In the Legend section, toggle **Show legend** on to display the chart legend.

1. (Optional) Choose a **Legend position** from the drop-down menu.

## Configure additional chart report settings

### Filters

In the left panel, click the **Filter** ![Filter icon](assets/filter-icon.png) icon, then configure the conditions that determine which data displays.

For more information, see [Filter a report in a Canvas Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

### Drilldown settings

Follow the steps below to configure the **Drilldown Column Settings** section: 

1. In the left panel, click the **Drilldown Columns** ![Drilldown columns icon](assets/drilldown-column.png) icon. The fields from your chart automatically appear as columns in the preview section on the right.  

1. (Optional) To update any of the existing column configurations, select the column you want to update in the **Current columns** section and then update the desired information (e.g. label, linked status, and conditions). 

1. Click **Add column** and then select the field you want to display as a column in the table. Repeat this process for each column you want to add.  

1. <span class="preview">Configure default sorting options:</span>
      
    1. <span class="preview">To enable sorting for a column, n the **Columns** tab, click the **Sort** ![Sort icon](assets/add-sort-icon.png) icon.</span>
    1. <span class="preview">To set ascending or descending as the default, click the **Sort** tab near the top of the page, then click the **Ascending** ![Ascending icon](assets/ascending-icon.png) or **Descending** ![Descending icon](assets/descending-icon.png) sort icon next to the column you want. The table preview updates to reflect the new sorting order.</span>
    1. <span class="preview">To remove the ability to sort by a column, click the **Sort** tab near the top of the page, then click the **Delete** ![Ascending icon](assets/delete.png) next to the column you want. The table preview updates to reflect the new sorting order.</span>

### Drilldown group settings

1. In the left panel, click the **Drilldown Group Settings** ![Group Settings](assets/drilldown-group-icon.png) icon, then add groupings for the drilldown table.

1. <span class="preview">(Optional) To group a date field by a specific time period, click **Group by** and select the desired option.</span>

    For more information, see [Configure drilldown groupings in chart and KPI reports](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports) in [Group report data in a Canvas Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Click **Save** to create the report and add it to the dashboard.
 
## Build a chart report example

In this section, we will go over the steps to create a column chart that displays overdue tasks by project owner.

{{step1-to-dashboards}}

1. In the left panel, click **Canvas Dashboards**, then click the name of the dashboard you want to add the report to. 

1. Click **Add report** in the upper-right corner of the page. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **Chart**.

1. In the top-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Enter a report **Name** (e.g. *Overdue Tasks by Project Owner*). 

    1. Enter a report **Description**. 

1. Follow the steps below to configure the **Build chart** section: 

    1. In the left panel, click the **Build chart** icon.  

    1. In the **Chart type** drop-down, select **Column**. 

    1. In the **Column type** drop-down, select **Simple**. 

    1. Select the **Update field** button under the **Bottom (X) axis** section, then locate and select the **Task** > **Project** > **Owner** > **Name** field.

        ![Update field](assets/bottom-x-axis.png)

    1. Click the **Select field** button under the **Left (Y) axis** section, then locate and select the **Task** > **Name** field. 

    1. In the **Aggregation type** drop-down, select **Count**.

        ![Aggregation type field](assets/left-y-axis.png)

1. Follow the steps below to configure the **Filter** section: 

    1. In the left panel, click the **Filter** icon. 

    1. Select **Edit filter**. 

    1. Click **Add condition**. 

    1. Click in the empty condition area, then select **Pick Field**. 

    1. Select the **Percent Complete** field. 

    1. In the **Operators** drop-down, select **Less Than**, then enter *100* in the evaluator field.  

    1. Click **Add Condition**, then **Pick Field**. 

    1. Select the **Planned Completion Date** field. 

    1. In the **Operators** drop-down, select **Less Than**. 

    1. Toggle **Set relative date** to **ON**. 

    1. Enter *$$TODAY* in the evaluator field. 

        For more information, see [Date-based wildcard filter variables](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#date-based-wildcard-filter-variables) in [Report filter reference for Canvas Dashboards](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).

        ![Evaluator field](assets/add-condition.png)

1. Follow the steps below to configure the **Drilldown Column Settings** section: 

    1. In the left panel, click the **Drilldown Columns** ![Drilldown columns](assets/drilldown-column.png) icon. The fields from your chart automatically appear as columns in the preview section on the right.  

    1. Click **Add column**, then select the **Assigned To** > **Name** field. 

    1. Click **Add column**, then select the **Planned Start Date** field. 

    1. Click **Add column**, then select the **Planned Completion Date** field. 

    1. Click **Add column**, then select the **Last Update Date** field. 

    1. (Optional) To display the update time, select the **Last Update Date** option in the **Current Columns** field, then select a time value option in the **Date format** drop-down. 

1. Follow the steps below to configure the **Drilldown Group Settings** section: 

    1. In the left panel, click the **Group Settings** ![Group Settings](assets/drilldown-group-icon.png)  icon. 

    1. Click the **Add grouping** button and then select the **Project** > **Name** field. 

1. Click **Save** to create the report and add it to the dashboard.

## Considerations when building a chart report

### Reports with financial data

Users with View or Edit access to Financial Data in their access level will still see financial data in Canvas Dashboard visualizations—even if the View finance permission is removed at the task or project level.

* Users without financial data rights at the access level will not see financial data in reports.
* Users who do see financial data are limited to records they already have permission to view (projects, tasks, issues, etc.). They will not see financial values for records they cannot access.
* Report creators should exercise caution when including financial data in dashboards and be mindful of who they share dashboards with to prevent unintended access.

This is a known limit, and we plan to address it in the future.

### Utilizing the field selector

The **Sections** drop-down in the **Build chart** section is designed to narrow down the choices in a field selector to make an object easier to find when building a table report. To start, you would select a base entity object.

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
