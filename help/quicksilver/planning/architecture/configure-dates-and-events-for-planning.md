---
title: Configure Custom Quarters for Adobe Workfront Planning
description: You can configure custom quarters, weeks, events and holidays in a system-level calendar to make it available in Planning timeline view.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
<!--add to TOC-->
<!--add to miniTOC-->

# Configure custom quarters for Adobe Workfront Planning

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


As a Workfront administrator, you can create a custom events calendar for Adobe Workfront Planning as you configure the custom quarters for your organization. 

Depending on what products your company has purchased, you can configure the following number of quarters in your Workfront Setup area:

* Customers who purchased Workfront only, can configure up to eight custom quarters for their Adobe Workfront system.

* Customers who purchased Workfront and Workfront Planning, can configure up to 100 quarters for their Workfront system which are also available in Planning.

* Customers who purchased Workfront and Workfront Planning, can configure custom weeks for each custom quarter. The custom weeks are visible in the Planning timeline views.

You can include the following in your custom events calendar: 

* Custom quarters and weeks
* <span class="preview">Regional public holidays pertaining to your location</span>
* <span class="preview">Custom events</span>

After these events are set up, everyone in the organization sees these events in timeline view, if enabled in the view's Settings area. 

For information, see [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md). 

This functionality is also available in Coworker for Workfront and other MCP tools. 

>[!IMPORTANT]
>
>This article describes how you can configure custom quarters, weeks, dates and events when your company purchased a Workfront Planning package in addition to a Workflow package. The functionality described here is not available in Workfront when purchased as a separate package without a Planning package. 
>
>For information about configuring custom quarters for Workfront Planning when your organization has not purchased a Planning package, see [Enable custom quarters](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md). 


## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] package</td> 
   <td><p>Any</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] package</td> 
   <td><p>Any Planning package in addition to a Workfront package, or any Planning package when purchased as a standalone product</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] license</td> 
   <td><p>[!UICONTROL Workflow Standard], if a Workflow package was purchased</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] license</td> 
   <td><p>[!UICONTROL Planning Standard]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>Access level configurations</td> 
   <td>[!UICONTROL System Administrator]</td> 
  </tr> 
 </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Configure Custom quarters, dates and events for Workfront Planning

<!--title might change at production??-->

Depending on what environment you access, configuring custom quarters, dates and events differs. 

### Set up custom quarters for Workfront Planning in the Production environment

{{step-1-to-setup}}

1. Click **[!UICONTROL Custom Quarters]**.

1. Select **[!UICONTROL Enable Custom Quarters]**.

1. Type a name for the custom quarter. For example, "Fiscal Q1 2021."
1. Select start and end dates for the custom quarter.

1. (Optional) Select the **Starts a new custom week sequence** option. 

    When selected, this option sets the start of the custom quarter as the start of the first custom week of the quarter in the Planning timeline view. 
1. (Optional) In the **Custom week label format** area, choose the **Format** for the custom week labels. Choose from the following options:

    * **W1, W2, W3 ...** . This is the default format.
    * **FW1, FW2, FW3 ...**
    * **Week1, Week 2, Week 3, ...**
    * **Custom**

1. (Conditional) If you selected **Custom** for the **Format** field, type a **Custom label** to identify the custom weeks.  

    Custom weeks display in Planning timeline views. 

    >[!TIP]
    >
    >When adding a custom label, you can type up to 100 characters. 
    >
    >You may indicate the name of the first week, and the following weeks will use the same label followed by a sequential number. 
    >
    >For example, a **Custom label** of "Fiscal week" will add the labels of "Fiscal week 1, Fiscal week 2, Fiscal week 3 ..." to the rest of the weeks in the sequence. 

1. (Optional) Click **[!UICONTROL Add Custom Quarter]** to add additional custom quarters to the system.

1. (Optional and conditional) To view custom quarters and weeks in Workfront Planning, go to a record type page and open a timeline view. The view displays the new custom quarters and weeks. 

    >[!TIP]
    >
    >If you just configured them, you might need to refresh the page.


    For information, see [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md). 

      >[!IMPORTANT]
      >
      > You cannot save your custom quarters if there are gaps or overlaps between the quarters. 
      >![Custom quarters with overlap warning](assets/custom-quarters-with-overlap-warning-red-outline.png)
        
    <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. (Optional) Go to a record type page and open a timeline view. The view displays the new custom quarters. 

    For information, see [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md). 

    For information about viewing custom quarters in Workfront, see [Enable custom quarters](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md). 

<div class="preview">

### Set up custom quarters for Workfront Planning in the Preview environment

In addition to custom quarters and weeks, you can add custom events and holidays to your Planning timeline view. 

{{step-1-to-setup}}

1. Click **[!UICONTROL Dates and events]**.
1. Click one of the following and follow the steps in the following sections:

    * [Custom quarters](#configure-custom-quarters)
    * [Regional holidays](#configure-regional-holidays)
    * [Custom events](#configure-custom-events)

#### Configure Custom quarters

1. Start configuring **Dates and events** as described above, then click **Custom quarters**.

    ![Custom quarters for Planning](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. Type a name for the custom quarter. For example, "Fiscal Q1 2021."
1. Select start and end dates for the custom quarter.

1. (Optional) Select the **Starts a new custom week sequence** option. 

    When selected, this option sets the start of the custom quarter as the start of the first custom week of the quarter in the Planning timeline view. 
1. (Optional) In the **Custom week label format** area, choose the **Format** for the custom week labels. Choose from the following options:

    * **W1, W2, W3 ...** . This is the default format.
    * **FW1, FW2, FW3 ...**
    * **Week1, Week 2, Week 3, ...**
    * **Custom**

1. (Conditional) If you selected **Custom** for the **Format** field, type a **Custom label** to identify the custom weeks.  

    Custom weeks display in Planning timeline views. 

    >[!TIP]
    >
    >When adding a custom label, you can type up to 100 characters. 
    >
    >You may indicate the name of the first week, and the following weeks will use the same label followed by a sequential number. 
    >
    >For example, a **Custom label** of "Fiscal week" will add the labels of "Fiscal week 1, Fiscal week 2, Fiscal week 3 ..." to the rest of the weeks in the sequence. 

1. (Optional) Click **[!UICONTROL Add Custom Quarter]** to add additional custom quarters to the system.

    >[!IMPORTANT]
    >
    > If your company purchased [!DNL Workfront Planning], you cannot save your custom quarters if there are gaps or overlaps between the quarters. 
    >![Custom quarters with overlap warning](assets/custom-quarters-with-overlap-warning-red-outline.png)
    >Gaps and overlaps between the quarters are allowed for [!DNL Workfront] only customers. 

1. (Optional and conditional) To view custom quarters and weeks in Workfront Planning, go to a record type page and open a timeline view. The view displays the new custom quarters and weeks. 

    For information, see [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md). 

    For information about viewing custom quarters in Workfront, see [Enable custom quarters](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md). 


#### Configure Regional holidays

1. Start configuring **Dates and events** as described above, then click **Regional holidays**.

    ![Regional holidays in Setup](assets/regional-holidays-in-setup.png)

1. Start typing the name of a country in the **Unselected calendars** search box, then click the + icon to add it to the **Selected calendars** list, or select individual holidays to add to the calendar. 

    In the calendar preview to the right, you start seeing holidays associated with that calendar or holidays you picked. 
    
    Workfront configures the available calendars and they cannot be edited. 
1. (Optional) Expand one of the selected calendars and deselect holidays you do not want to include.

    The calendar saves automatically. 

1. Go to **Main Menu** > **Planning** > a workspace > a record type > a timeline view to view the **Holidays and events** section at the top of the timeline view. You must select to display this section in your view's **Settings**. 

    For information, see [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md). 

#### Configure Custom events

1. Start configuring **Dates and events** as described above, then click **Custom events**.

    ![Custom events in Setup](assets/custom-events-in-setup.png)

1. Do one of the following: 
    
    * Start typing the name of an event in the default **Custom events** calendar and add a **Start date** and **End date**.

        >[!TIP]
        >
        >The Custom events calendar is available by default, but an administrator might rename it. 
    * From the **drop-down menu**, select another calendar, or click **New events calendar** to create one. Add a **Name**, then click **Create**.
    * Click **Upload file** to add a CSV, Excel, or iCalendar (.ics)file that contains your events. 
    * Double-click a day in the calendar to open the **New event** box and add a custom event, choose a **Name**, an **Event calendar**, a **Color**, a **Start date** and an **End date** to save it. 

    In the calendar preview to the right, you start seeing events from your selected calendar.   

    The calendar is saved automatically. 
1. (Optional) To remove an event from the calendar, hover over the name of the event in the list to the left of the calendar, then click **More** > **Delete**. The event is immediately removed from the calendar and cannot be recovered. 

1. Go to **Main Menu** > **Planning** > a workspace > a record type > a timeline view to view the **Holidays and events** section at the top of the timeline view. You must select to display this section in your view's **Settings**. 

    For information, see [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md). 

</div>
