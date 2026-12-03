---
title: Manage the timeline view
description: Access and edit records in a timeline view on the Adobe Workfront Planning record type page. This article describes how you can create a timeline view and edit or delete an existing one. Customize the timeline with filters, groupings, and settings. Use the Breakdown feature to display connected records.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: f348af7f-5bb9-4d88-9bcb-3bef7e8892dd
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/LLfVzbK4pCfwB24Hbf9hx0m-xKMVwuDGBP1l-Kxy6Oo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Manage the timeline view

<!--remove Production and Preview references at release-->

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

You can display records in a timeline view, when accessing the record type page in Adobe Workfront Planning. 

For information about record views, see [Manage record views](/help/quicksilver/planning/views/manage-record-views.md).

## Access requirements

+++ Expand to view the access requirements for the functionality in this article. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront package</p></td> 
   <td> 
<ul> 
<li><p>Any Workfront or Workflow with a Planning package</p></li>
Or
<li><p>Any Planning package when purchased as a standalone product</p></li></ul>
   </td> </tr>

   <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td><p>Workflow Light or higher</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Planning license</p></td> 
   <td><p> Planning Standard to create and delete views</p>
   <p>Planning Contributor or higher to update view elements</p>
   <p><b>NOTE</b><p>
   <p>Not all customers have Planning Contributor licenses</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 

</tbody> 
</table> 

For more information about Workfront access requirements, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++ 

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
    <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## Manage a timeline view {#manage-a-timeline-view}

When creating a timeline view, all records of the selected record type display in a chronological timeline.

Consider the following: 

* You can create a Timeline view only when you have at least two date fields associated with a record type. When you have one or no date fields associated with a record type, the Timeline view option is dimmed. 

    You can select from the following date fields when building a timeline view:
    
    * Record dates
    * Record system-generated fields: Created date, Last modified date
    * Lookup dates from connected record or object types (only when you added an aggregator for them when you connected the record or object types)
* Depending on the dates associated with the records, some records might not display in the timeline view in the following scenarios:

    * When the Start and End dates have no values
    * When the Start or the End dates have no value
    * When the Start date is after the End date 

To manage a timeline view: 

1. Go to the record type page for which you want to view the timeline. 
1. Create a timeline view, as described in the article [Manage record views](/help/quicksilver/planning/views/manage-record-views.md). 

    ![Timeline view example](assets/timeline-view-example.png)

    The records associated with the record type you selected display as bars in a timeline and are automatically sorted in chronological order of their Start Date, by default. 

    <span class="preview">The first 1000 records display by default. Additional records continue to display as you scroll the page, in batches of 1000.</span> 

    <span class="preview">The total number of records displays to the left of the quick search box, in the upper-right corner of the table.</span>

    <!-- must check here to see if the timeline is not getting the same button at the bottom of the page that says "Load more" like the calendar view-->

    >[!TIP]
    >
    >    The automatic sorting of the records in the timeline is not visible in the Compact view.

1. (Conditional) If your administrator has enabled custom quarters, and Workfront detects problems with the way the custom quarters are configured, you might receive a warning when opening the timeline view. 

    The following scenarios exist: 

    * If gaps or overlaps have been detected between the dates of the quarters, you might receive a notification that custom quarters can now be set up and they might need editing.

        ![Custom quarters notification missing or gaps between quarters](assets/custom-quarter-notification-missing-or-gaps.png)

        >[!TIP]
        >
        >This message should display immediately after your organization purchases Planning and custom quarters were already enabled before the purchase. Overlaps and gaps between the quarters are not allowed after enabling Workfront Planning for your organization. 
    
    * If quarters have been partially set up, with some months within the same year missing, you might receive a notification when you scroll to display the missing quarters that the rest of the year needs to be set up with the missing quarters. 

    ![Missing custom quarters original message on timeline view](assets/missing-custom-quarters-original-message-on-timeline-view.png)

    The warning messages about the custom quarters display once per each user. 

    >[!NOTE]
    >
    >Without custom quarter properly saved, the timeline view displays the classic quarters.
    >After setting up custom quarters in the Setup area, the timeline view displays the custom quarters instead of the classic quarters.
    >For information, see [Enable custom quarters and weeks](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

1. (Conditional) If you are a Workfront administrator, click **Go to Setup** to set up your quarters. If not, click **OK** and ask your Workfront administrator to set up the custom quarters.

    >[!TIP]
    >
    >The Go to Setup button displays only for the Workfront administrator.
    
1. (Optional and conditional) When the record name is truncated, hover over a record bar to display the full name of the record and additional information. For information about setting up record bar truncation in the timeline, see the section [Edit the timeline view settings](#edit-the-timeline-view-settings) in this article.

1. Do one of the following to navigate through the timeline:

    * Click the left and right icons in the upper-left corner or use the horizontal scroll to move backwards and forwards in the timeline. Refreshing the page preserves the selected time frame. 
    * Click **Today** in the upper-right corner to center the timeline to today's date. 
    * Select one of the following options from the time frame drop-down menu to update the time increments and update the view: 

        * **Year**: Displays quarters and months with year indication. 
        * **Quarter**: Displays months and weeks with quarter indication. 
        * **Month**: Displays weeks and days. 

        The timeline view displays custom weeks according to classic quarters, by default. If your Workfront administrator turns on Custom Quarters and Custom weeks in the Setup area, the timeline view displays the custom quarters and weeks in the Quarter and Month modes.
        
        For information, see [Enable custom quarters and weeks](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).
        
        
        
1. (Optional) Click **Switch to Compact view** to display the records whose dates don't intersect on the same line. <!--check to see if they updated the name of the setting here--> 
1. (Conditional) If you changed your mode to **Compact**, click **Switch to Standard** view to display records in separate lines. The **Standard** option is the default.  <!--check to see if they updated the name of the setting here--> 

1. Do the following to quickly find records that match a keyword:

    1. Click the **Search** icon ![Search icon](assets/search-icon.png) and start typing a keyword associated with any field of a record that displays on the screen. 
    
        The number of correct matches displays next to the search item and the record with the correct match is highlighted.

        <span class="preview">The total number of records displayed to the left of the search box is replaced by the number of records found in the search. </span>

        ![Search box and results timeline view](assets/search-box-and-results-timeline-view.png)

        You can use any word or special character that is visible on the screen.

        You cannot use keywords that are associated with fields that do not display in the timeline view.

        >[!TIP]
        >
        ><span class="preview">Quick search works for all records, and not just the ones that currently display on the page. 1000 records display by default. Click **Load more** to display more records found in the quick search. </span>

    1. Press Enter on your keyboard to go to the next found field.
    1. (Optional) If there is more than one match, click the up and down arrows to the right of the search keyword to find all the matches in the table.
    1. Click the **x** icon in the search box to clear the search keyword.

1. (Optional) Click the **Full screen** icon ![Open full screen icon](assets/open-full-screen-icon.png) to open the view in full screen, then the **Exit full screen** icon ![Exit full screen icon](assets/exit-full-screen-icon.png) or Escape on your keyboard to exit the full screen.

1. (Optional) Click **Breakdown** to display connected records on the timeline. 

    For information, see the section [Use the Breakdown feature to display connected records in the timeline view](#break-down-connected-records-in-the-timeline-view) in this article. 
1. To create records in the timeline view or edit their dates do one of the following:

    * Double-click anywhere on the timeline to create a record. 
    
        For information, see [Create records](/help/quicksilver/planning/records/create-records.md).

    >[!TIP]
    >
    >Double-clicking to create records in the timeline is not possible inside of a grouping.
    
    * Click on the left or right margin of a record bar, then drag and drop it in a new position. Resizing the records' bars updates their start or end dates immediately. 
    
    * Drag and drop records to update their position and dates in the timeline. Moving the records' bars updates their start and end dates immediately.
        
        For information, see [Edit records](/help/quicksilver/planning/records/edit-records.md).

    >[!TIP]
    >
    >Resizing and dragging and dropping records is not possible in the timeline for Workfront and Adobe Experience Manager object types displayed in breakdowns.

1. Update the following view elements as described in the subsections below:
    * [Filters](#add-filters)
    * [Grouping](#add-grouping)
    * [Settings](#edit-the-timeline-view-settings)
    <!--* [Sort](#add-sort) not yet in timeline; also check the anchor and make sure it's correct-->

### Add filters

You can reduce the amount of information displayed on the screen by using filters.

Consider the following when working with filters in the timeline view: 

<!-- this list is almost identical to the one for the table view - update both-->

* The filters you create for a timeline view work independently from the filters in any other view applied to the same record type. 

* The filters are unique to the view that you select. Two timeline views of the same record type can have different filters applied to them. 

* Two users looking at the same timeline view see the same filter that is currently applied. 

* You cannot name the filters you build for a timeline view.

* Removing filters removes them from anyone accessing the same record type as you and who displays the same view as you do. 

* You can filter by connected record fields or lookup fields. 
* You can filter by lookup fields that display multiple values. 
* <span class>You can filter for the record types in the timeline view or any connected record types that are part of the breakdown structure in the view. </span>

To add a filter to a timeline view: 

1. Create a timeline view for a record type page, as described in the article [Manage record views](/help/quicksilver/planning/views/manage-record-views.md). 
1. Select a timeline view, then click **Filters** in the upper-left corner of the table.  
1. <span class>(Conditional)If you added a breakdown structure to the timeline view, expand the record type in first drop-down in the filter box. This is the record type whose timeline view you are displaying. </span>
1. Click **Add condition** and add the following information: 

    * **Select a field** to search for a field and select it from the list.

    * **Select an option** (or a filter modifier) to define what kind of condition the field must meet.

        The table below displays the available modifiers for each type of field.

        <table>
        <thead>
        <tr>
            <th><b>Field type</b></th>
            <th><b>Modifiers</b></th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>Single-line, Paragraph, Formula </td>
            <td><p>Contains</p>
            <p>Does not contain</p>
            <p>Is</p>
            <p>Is not</p>
            <p>Is empty</p>
            <p>Is not empty</p></td>
        </tr>
        <tr><td>Single-select</td>
            <td><p>Is</p>
            <p>Is not</p>
            <p>Is any of</p>
            <p>Is none of</p>
            <p>Is empty</p>
            <p>Is not empty</p></td>
        </tr>
        <tr>
            <td>Multi-select, People</td>
            <td><p>Is any of</p>
            <p>Has all of</p>
            <p>Is exactly</p>
            <p><p>Is none of</p>
            <p>Is empty</p>
            <p>Is not empty</p></td>
        </tr>
        <tr>
            <td>Number, Percentage, Currency</td>
            <td><p>=</p>
            <p>≠</p>
            <p> < </p>
            <p>></p>
            <p>≤</p>
            <p>≥</p>
            <p>Is empty</p>
            <p>Is not empty</p></td>
        </tr>
        <tr>
            <td>Date</td>
            <td><p>Is</p>
            <p>Is not</p>
            <p>Is after</p>
            <p>Is before</p>
            <p>Is between</p><p>Is not between</p>
            <p>Is empty</p><p>Is not empty</p></td>
        </tr>

        <tr>
            <td>Checkbox</td>
            <td><p>Is</p>
        </tr>
        </tbody>
        </table> 

    * Select a value for the field selected. 

     ![Filter UI table view](assets/filter-ui-table-view.png)

    There is no limit to how many filtering conditions you can add.

1. (Optional) Click **Add condition** to add another filtering option and repeat the above steps. The number of filters applied displays to the left of the **Filters** icon. 
1. Click the following operators to the left to indicate how the filter conditions are joined and should be applied:

    * **AND**: All specified conditions must be met. 
    * **OR**: Any of the specified conditions must be met. 
        This is the default option. 

1. (Optional) Add additional filter groupings and join them by **AND** or **OR** operators. 

    The list of records is filtered automatically based on your filter criteria.  <!--at this time, you can't name and save the filter - but will this change?!-->
    <!-- asked on the task for the simple filters whether there is a limitation for how many statements a filter can have?!-->

1. (Optional) Click the **x** icon to remove a filter condition.
1. (Optional and conditional) If you added a breakdown structure to your timeline view, expand the record type in the following dropdown and repeat the same steps as above to add a filter for a record type included in the breakdown. 

    Repeat for every record type in the breakdown.

    ![Multi-tiered filter with breakdown for timeline view](assets/multi-tiered-filters-with-breakdown-for-timeline-view.png)

    You can filter for breakdown record types only from the timeline view.
1. (Optional) Click **Filters** or anywhere else on the page to close the filters box. <!--right now you cannot "clear all" for filters, but this might come later-->


### Add grouping

<!-- groupings are almost identical between this view and table  but they display a little differently, so I kept the steps for both; update in both places if they make changes to groupings-->

You can group records by similar information when applying  a grouping to a view.

Consider the following when working with groupings in the timeline view:

* You can apply groupings both in the table and timeline views. The groupings of the table view are independent from those in the timeline view of the same record type.
* You can apply 3 levels of grouping in a view. The records are grouped in the order of groupings that you select. 
<!--* You can apply up to 4 levels of grouping when using the API. --checking on this one for now-->
* The groupings are unique to the view that you select. Two table views of the same record type can have different groupings applied to them. Two users looking at the same table view see the same grouping that is currently applied. 
* You cannot name the groupings you build for a table view.
* Removing groupings removes them from anyone accessing the same record type as you and who displays the same view as you do. 
* You can edit records listed under a grouping.
* You can group by connected record fields or lookup fields.  
* When you group by lookup fields with multiple values (that have not been summarized by an aggregator), records are grouped by each unique combination of field values.  
* You can reference a field that is up to 4 levels away from the current record type. For example, if you are creating a grouping for an Activity record type, and the Activity is connected to the Product record type which is connected to the Campaign record type which is connected to a Workfront Project, you can reference the project's Status in the grouping you are creating for the Activity record type. 
* Groupings are listed in the alphabetical order of their values. 
<!--checking into this: * You can apply up to 4 levels of grouping when using the API. -->
<!-- checking also into this: * You cannot group by a Paragraph-type field.-->

To add a grouping in the timeline view:

1. Create a timeline view for a record type, as described in the article [Manage record views](/help/quicksilver/planning/views/manage-record-views.md). 
1. Click **Grouping** in the upper-right corner of the timeline view.

    ![Grouping UI timeline view with linked fields](assets/grouping-ui-timeline-view-with-linked-fields.png)

1. Click one of the suggested fields, or click **Choose a different field**, and search for a different field, then click it when it displays in the list. 

    The grouping is applied automatically to the timeline and records display inside the grouping box. 
1. (Optional) Click **Add condition** to add up to three fields to group by.
1. (Optional and conditional) Depending on the field type you selected to group by, select one of the following sorting options to sort the groupings either in ascending or descending order:  

    * **A -> Z** or **Z -> A** for Select fields, Text fields, Paragraph fields, Connected records or objects, People fields
    * **0 -> 9** or **9 -> 0** for Number, Currency, or Percentage fields. 
    * **earliest -> latest** or **latest -> earliest** for Date fields
    
    The groupings in the timeline view are sorted accordingly. The records inside the groupings are sorted in the order of their **Start date** which is the default sorting.

1. (Optional) Repeat the above steps to add up to 3 groupings.

    The number of fields selected for the grouping displays next to the Grouping icon.

    ![Grouping applied in timeline view](assets/grouping-applied-in-timeline-view.png)

1. In the **Group records by** box, drag and drop the groupings in the correct order.

1. In the **Layout** area of the **Group records by** box select one of the following options:

    * **Stacked**: Groupings display without a frozen left column and fit the width of their items' timelines.

        ![Stacked grouping in timeline view](assets/stacked-grouping-in-timeline-view.png)
    * **Swimlane**: Groupings display with a frozen left panel that lists the grouped items and the groupings fit the width of the timeline view. 

        ![Swimlane grouping in timeline view](assets/swimlane-grouping-in-timeline-view.png)

    Groupings are applied immediately. 

    <!--
    <div class="preview">
    *** Not sure which one will be released: 
    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Continue to scroll to upload all records. 

    OR

    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Click **Load more** to load all records. 
    </div>
    --> 
1. (Optional) Click the **Grouping** icon ![Grouping icon](assets/grouping-icon.png)  in the toolbar to open the **Group records by** box, then click **Expand all** to expand all the groupings, or **Collapse all** to collapse all the groupings and manually collapse only the ones you need. 
1. (Optional and conditional) In the swimlane display, drag and drop the left panel separator to adjust its width. Each user's panel width is saved across sessions, with a default width for first-time users.
1. (Optional) For long grouping names, hover over a grouping's line to see the full name of the grouping in a tooltip.
    
1. (Optional) Inside the **Group records by** box, click the **x** icon to the right of a field selected for the grouping to remove the grouping

    Or

    Click **Clear all** to remove all fields.  

1. Click outside the **Group records by** box to close it. 
1. (Optional) Drag and drop items in the timeline view to adjust their dates. 

    >[!TIP]
    >
    >When you drag and drop records from one grouping to another, the fields that are selected in the grouping automatically update the values on the moved records.
1. (Optional) Click **Settings**, then **Color** to color-code groupings. For more information, see the [Edit the timeline view settings](#edit-the-timeline-view-settings) section in this article. 

1. <span class="preview">(Optional) From either the **Swimlane** or **Stacked** arrangement, grab a grouping in the timeline view and drop it in another position.</span>

    <span class="preview">This changes the grouping order and it changes the sorting of the grouping to **Custom**. For more information, see the section [Add sort](#add-sort) in this article.</span>

### Add sort

You can sort records and groupings in the timeline view. 

Consider the following when working with record sorting in the timeline view: 

* You can apply sorting both in the table and timeline views. The sorting of the table view is independent from that in the timeline view of the same record type.
* You can apply 10 sorting conditions for records and as many sorting conditions as you have groupings in the timeline view (you can have up to 3 groupings conditions in the timeline view). 

* The sortings are unique to the view that you select. Two timeline views of the same record type can have different sortings applied to them. Two users looking at the same timeline view see the same sorting that is currently applied. 
* You cannot name the sorting you build for a timeline view.
* Removing sorting removes it from anyone accessing the same record type as you and who displays the same view as you do. 

* You can sort by connected record fields or lookup fields.  

To add a sort in the timeline view:

1. Create a timeline view for a record type, as described in the article [Manage record views](/help/quicksilver/planning/views/manage-record-views.md). 
1. Click **Sort** in the view's toolbar. 

    The sorting box opens. 

    ![Sort in timeline with grouping sort](assets/sort-in-timeline.png)
1. From the drop-down menu, select **Sort records**, then either click a field listed in the **Start with a suggested field** list, or click **Choose a different field**, then search for field and click it when it displays in the list.
1. Select the direction you want the record sorting to be applied (alphabetical, reverse descendent etc). 

    For example, the sorting of a text field could be A -> Z or Z -> A. 

    >[!TIP]
    >
    ><span class="preview">If the timeline view has groupings and you manually rearranged the groupings' order, the direction of the sort displays as **Custom**. </span>

    The direction a sorting is applied depends on the format of the field you selected. 
1. (Optional) Click **Add condition** to add up to 10 conditions. 
1. (Optional) Click **Clear all** to remove all conditions.
1. From the drop-down menu in the upper-left corner of the sorting box, select **Sort groupings**. 

    >[!TIP]
    >
    >If there are no groupings applied to the timeline view, the **Sort groupings** option is not available.
1. (Optional) Select the direction you want the grouping sorting to be applied (alphabetical, reverse descendent etc). The direction a sorting is applied depends on the format of the field you selected. 
1. (Conditional) Click **Reset all** to reset the sorting direction, if you modified it from the default. 
1. To reorder the sorting order of the fields, click **Grouping** in the toolbar and reorder the groupings. Sorting field order also changes. 
1. (Optional) To remove grouping sorting, remove the groupings from the timeline view. 

    Sorting is applied immediately.
1. Click anywhere on the page to close the sorting box. 

### Edit the timeline view settings {#edit-the-timeline-view-settings}

Update the timeline view settings to indicate what and how information displays in the timeline section of the view. 

1. Create a timeline view for a record type, as described in the article [Manage record views](/help/quicksilver/planning/views/manage-record-views.md). 
1. Click **Settings**. 
1. Click **Date and time** in the left panel, then select a **Start date** and an **End date** to display on the timeline. You can choose the default Start and End dates, or you can choose any date field available. 

    The bars representing the records start on the date that you indicate for the Start date and end on the date corresponding with the End date. 

    >[!NOTE]
    >
    >* Records that have no values for the Start or the End dates or have a Start date later than the End date do not display in the timeline view.
    >
    >* If you display additional records using the Breakdown option, the Start and End dates are those of the main record. You cannot choose Start and End dates for the connected records in this area. 

1. (Conditional and optional) If you are a Workfront administrator, click **Go to Setup** in the **Use custom quarters** box to go to the Setup area and set up custom quarters. After setting up custom quarters, you can display them in the timeline view instead of the classic quarters. If you are not a Workfront administrator, you can request that the custom quarters are enabled for your organization from an administrator. 

    For information, see [Enable custom quarters and weeks](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md). 

    ![Use custom quarters warning inside timeline view settings](assets/use-custom-quarters-warning-inside-timelive-view-settings.png)

    >[!TIP]
    >
    >The Go to Setup button displays only for the Workfront administrator.

1. Click **Bar style** in the left panel, to indicate what information you want to display on the record bars.

    You can define the bar style of  the main record as well as for the connected records, when using the Breakdown option in the Standard view. 

    The primary field (or title) of the record, as defined in the record's table view, is selected by default.
    <!--adjust this when the primary field is released??-->

1. (Optional and conditional) If you added thumbnails to records, select the **Thumbnail** option to display the image associated with records in their record bar. 

    >[!NOTE]
    >
    >    You must first add thumbnails in the table view before you can display them in the timeline view. For more information, see [Add a thumbnail to a record](/help/quicksilver/planning/records/add-thumbnails-to-records.md). 

1. Click **Add field**, then click inside the **Search fields** box, and click the field you want to add. 

    >[!TIP]
    >
    >   * You must create the fields before you can add them to the record bars. 
    > 
    >   * You must have at least one field selected. **Name** is selected by default.
    >
    >   * You can add up to 5 fields. 

    A preview of what the bars will look like on the timeline displays on the right.

    ![Record details panel timeline settings with preview](assets/record-details-panel-timeline-settings-with-preview.png)

1. (Optional and conditional) If you display the timeline in the Standard mode, select the **Truncate bar details** setting. When selected, the information on the record bars is truncated, and it only displays fully when you hover over the bars. This setting is deselected by default, and the  record information is fully displayed on the bars. 

    ![Truncate setting enabled on timeline settings box highlighted](assets/truncate-setting-enabled-on-timeline-settings-highlighted.png)

    >[!TIP]
    >
    >The Truncate bar details setting is not available when displaying the timeline view in Compact mode.
    >

1. Click **Color** in the left panel, to customize the colors of the records and groupings in the timeline. 

    ![Color tab timeline view](assets/color-tab-timeline-view.png)

    You can define the color of  the main record as well as for the connected records, when using the Breakdown option in the Standard view. 

1. (Conditional and optional) If you added a grouping to the timeline view, select from the following options to set a color for the grouping in the **Set grouping color** section:

    * **Default (gray)**: The color of the groupings is set to gray. This is the default. 
    * **Field values**: The color of the groupings matches the color of the field you group by. 
    
    >[!NOTE]
    >
    >* You can match the color only to fields with color-coded options. For example, you can match the color to Status fields, or fields with options associated with colors. 
    >    
    >* You can match the color to connected records, but not to their lookup fields. 
          

    If you group by fields without color-coded options, the grouping color remains gray.

    >[!TIP]
    >
    >If you did not add groupings to the timeline view, this section does not display.

1. In the **Set record color** section, select from the following options to set a color for the records: 

    * **Record type**: The color of the records match the color of the record type you selected. This is the default option. 
    * **Field values**: The color of the records matches the color of a field that you specify. Continue with step 10. <!--ensure this stays accurate-->
    * **Record**: The color matches the records' colors. 
    * **Grouping**: The color of the records matches the color that you indicated for the groupings. This option is dimmed when you have no groupings applied to the timeline view. 

1. (Conditional) If you selected **Field values** for the record colors, select a field from the **Match the record color to** drop-down menu. 

    ![Field selector drop-down menu in timeline view](assets/field-selector-drop-down-menu-timeline-view.png)

    Only fields with color-coded options display in the drop-down menu.
    
    For example, multi-select or single-select fields can have color-coded options.  

    If you do not have a field with color-coded options for the selected record type, this option is dimmed.

1. (Optional) If you are using the **Breakdown** option, repeat the steps starting with step 4 for each connected record displayed in the timeline. 

1. <span class="preview">Click **Holidays and events**. If your Workfront administrator added holiday and event calendars to your system, select which ones you would like to see in your timeline.</span>

1. <span class="preview">Choose from the following:</span>

    * <span class="preview">Select **Custom events** to see events</span>
    * <span class="preview">Select a calendar under **Holidays** to see that country's holidays</span>

    <span class="preview">Both options are selected by default, if available.</span>

1. <span class="preview">(Conditional and optional) If you are a System administrator, click one of the following to go to the Setup area and set up events or holiday calendars:</span>

    * <span class="preview">**Edit event calendars**</span>
    * <span class="preview">**Edit holiday calendars**</span>

    For information, see [Configure custom quarters for Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

1. Click **Save**.

    The records display in the timeline view with the specifications that you selected.

### Break down connected records in the timeline view

You can display connected records in a record's timeline view by using the Breakdown feature. Breaking down records by their connections allows you to view the timelines of other connected records and understand how they might affect the performance and deadlines of your records. 

#### Considerations when using the Breakdown feature

Consider the following when breaking down the records' timeline by their connected record types: 

* You can display connected records or objects under the records of the selected record type in the timeline view.
* You can display connected records in the timeline view only when viewing the records in Standard mode. You cannot use the Breakdown option in the Compact mode of the timeline view.  
* You can display the following in the timeline view, using the Breakdown feature:
    * Workfront Planning records connected to the selected record type. 
    * Workfront or Experience Manager object types connected to the selected record type.
    * Workfront Planning records or objects from other applications that are connected to records connected to the selected record type. 
    
        For example, you might connect campaigns to portfolios. In addition, you might connect  another record type, products, with projects, as well as with campaigns. When you build the campaign timeline view, you can break down the campaigns by portfolios, products, and projects. 

* You cannot display object types that are connected only to Workfront objects in Workfront, but are not connected to a Workfront Planning record type. You can only display object or record types that are connected in Workfront Planning. 

    For example, tasks, are connected to projects in Workfront. Using the Breakdown feature, you can display projects that are connected to campaigns in Planning, but not tasks connected to projects in Workfront. 

    If you want to display both portfolios and projects in the timeline view of a Workfront Planning record type, both the portfolios and the projects must be connected to the Planning record or to a record connected to the Planning record whose timeline view you are managing.
* You cannot display Adobe GenStudio Brands connected to Planning record types. 
    For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md). 
* You can only display record types that are associated with at least two date fields. 
* The date fields for the record types you want to display in the timeline view must be visible in the table view of the selected record type, as lookup fields. 
* The Start and End dates of the record types you want to display in the timeline view must be in chronological order. For example, if a record has a Start date of January 31 and an End date of January 1, it does not display in the timeline view. For more information, see the section [Manage a timeline view](#manage-a-timeline-view) in this article. 
* There is a limit of 5 record types that you can include in a record's breakdown. 

#### Break down connected records

1. Create a timeline view for a record type, as described in the article [Manage record views](/help/quicksilver/planning/views/manage-record-views.md). 
1. From the **Standard** or **Compact** modes, click **Breakdown** in the upper-right corner of the timeline view.
1. Expand the **Select a linked record type** box and select a connected record type. <!--add a new screen shot - submitted a bug to remove the "the"-->

    ![Breakdown picker and button on timeline view](assets/breakdown-picker-and-button-on-timeline.png)

    >[!TIP]
    >
    >    If you do not have any connected records, or if the connected records do not have at least two date fields, the **Select a linked record type** box is not available.

1. Choose a **Start date** and an **End date field**.

    >[!TIP]
    >
    >    The Start and End dates must be sequential. If the End date is before the Start date, no records will display in the timeline. 

    A right-pointing arrow displays on the selected record's bar in the timeline, if they are connected with other records. 
1. Click the right-pointing arrow to expand a record type and display its connections. <!--update screen shot at production-->

    ![Campaigns broken down by programs in the timeline view](assets/campaigns-broken-down-by-programs-in-timeline-highlighted.png)    

    >[!IMPORTANT]
    >
    >    When you display multiple connected records in the breakdown, they are not in hierarchical order. 
    >
    >For example, if you are viewing the campaigns' timeline and you add Products and then Programs to the breakdown, Programs are not necessarily connected to the Products first. 
    >
    >Both Products and Programs must be connected to the campaigns to display as choices for the breakdown option, and you can add them to the breakdown in any order.

1. (Conditional) If you are viewing the timeline in the Compact mode, click **Switch view**. The breakdown is not visible in **Compact** mode. 

    >[!TIP]
    >
    >Select **Don't show this again** in the **Switch to the Standard view?** box, before switching the view. 
    >
    >This preference is remembered only for the current browser. If you change browsers or computers, you will have to select this preference again.
    >
    >You cannot revert to the Compact mode after you switched the view to Standard and you display connected records in the view. 
1. (Optional) Repeat the steps above to add more connected records. 

    

