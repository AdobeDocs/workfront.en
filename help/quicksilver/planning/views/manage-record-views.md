---
title: Manage Record Views
description: You can display records in a table, timeline, or calendar view when using Adobe Workfront Planning. This article describes how you can create a view and edit an existing one.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Manage record views

<!--

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

-->

{{planning-important-intro}}

After selecting a record type in Adobe Workfront Planning area, you can display all the records of that type in various ways. 

You can view records in views of several formats that give you the flexibility to explore and understand information in the way that works best for you. Whether you want a structured overview, a chronological story, a date‑based layout, or a simple scrollable list, each view offers a unique perspective. 

You can view records in the following views: 

* Table
    
    For more information, see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md). 

* Timeline

    For more information, see [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md). 

* Calendar 

    For more information, see [Manage the calendar view](/help/quicksilver/planning/views/manage-the-calendar-view.md).

* List 

    You can view records in a Connected record page in a list view. 

    >[!IMPORTANT]
    >
    >You cannot apply a list view to a list of records on a record type page. You can only apply a list view in a Connected record page of a record to a list of connected projects. <!--this will change-->

    For more information, see the following articles: 

    * [Add a Connected records page to a record](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
    * [Manage the list view](/help/quicksilver/planning/views/manage-the-list-view.md)

This article describes the following information about record views:

* [Create and edit a view](#create-or-edit-record-views) 
* [Enable the real-time presence indicators in a view](#enable-the-real-time-presence-indicator-in-a-view)
<!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

For more information about managing Workfront Planning record views, also see the following articles:

* [Delete record views](/help/quicksilver/planning/views/delete-record-views.md)
* [Duplicate record views](/help/quicksilver/planning/views/duplicate-record-views.md)
* [Share views](/help/quicksilver/planning/access/share-views.md)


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
  <tr> 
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

## Considerations when working with record views

* Views in Workfront Planning are record type-specific. You cannot apply the same view to two different record types. 
* Views that you create are visible only to you and users who you share the views with. 
* When you modify or delete a view, it is modified and deleted for all users who have permissions to the view. 
* Each user can create a maximum of 100 views. You can display more than 100 views for a record type, but one user can create only 100 views. 
* Although some view elements can be applied to multiple views for the same record, they are unique to each record view:

    * Filter
    * Sort (for the table view)
    * Row colors (for the table view)
    * Fields (for the table view)
    * Breakdown (for the timeline view)
    * Grouping (for the table and the timeline views)
    * Bar appearance (for the timeline and calendar views)
    * Row height (for the table and the monthly calendar view)    

    For example, when creating a filter in a table view, the filter results are visible only in the view selected (the table view) and not in all the views associated with the record type. 

    >[!TIP]
    >
    >Some view elements are not be available to all views.

<!--    
<div class="preview">

* Record views are organized in the following sections, by default: 

    * **My views**: Views you created. 
    * **Shared views**: Views shared with you by others. 
    * **System views**: Views created by the system. System views are available only for list views. 

    You cannot rename of modify default view sections. 

* You can create custom sections for your views and move your views or the views shared with you to the custom sections. You cannot move system views to a custom view. 

</div>
--> 

<!--above - check for casing, right now it shows capital "V" for these sections-->

## Similarities and differences between record views

The following table shows the similarities and differences between the table, timeline, and calendar views: 

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| Feature                                                               | Table view | Timeline view | Calendar view|List view|
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| Display records in a table format                                    |    ✓          |              | |✓|
| Display all fields as columns in a table or list |     ✓       |              |    |✓|
| Hide or show fields (or columns)       | ✓          |               |    |✓|
| Edit field values for each record                           | ✓          |               |             |✓|
| Add records as new rows in the view                                               | ✓          |               |        |✓|
| Add fields as new columns in the view                                               | ✓          |               |         |✓|
| Copy rows from an external list and paste them in a table             | ✓          |               |          |✓|
| Display records in a timeline        |            |      ✓        |             ||
| Filter records            |     ✓     |✓             |    ✓       |✓|
| Display records on a calendar                               |           |              |        ✓||
| Group records                                      |      ✓     | ✓             |||
| Sort records                                       | ✓          |              ||✓|
| Color-code records                    | ✓         | ✓              |          ✓     ||
| Color-code groupings                     |           | ✓              |||
| Search for specific records                     |  ✓         | ✓              ||✓|
| Share the view with others                     |  ✓         | ✓              |       ✓     |✓|
| Open the record's page from the view                    |  ✓         | ✓              |    |✓|
| Display records by year and quarter                    |           | ✓              |    ||
| Display records by month                    |           | ✓              |  ✓  ||
| Display records by week                    |           |               |  ✓  ||
|Export information from a view                   | ✓         |               |    ||
|Display in full screen                  | ✓         |   ✓            | ✓   ||
|Create records in the view                  | ✓         |   ✓            | ✓   |✓|
|Break records down by their connections                  |          |   ✓            |    ||

## Create or edit views {#create-or-edit-views}

The information in this section applies to the following view types:

* Table
* Timeline
* Calendar

For information about list views, see [Manage the list view](/help/quicksilver/planning/views/manage-the-list-view.md). 

{{step1-to-planning}} 
    
    
1. Click the card of a workspace. 

    The workspace opens and the record types display as cards. 
 
1. Click a record type card. 

    The record type page opens. 

    By default, all the records of the selected type display in the table view. 

1. Click the drop-down icon ![Dropdown icon](assets/drop-down-icon.png) next to the current view name, then click **+New view**.
    
1. Select from the following types of views: 

    * Table
    * Timeline
    * Calendar

1. Choose a view type, then click **Create**. A new view is added to the drop-down menu <!--<span class="preview">in the **My views** section</span>-->.  

    <!--<span class="preview">Shared views are listed under the **Shared views** section. </span>--> 

    >[!TIP]
    >
    >When you create a record type, the table view is also created by default. 
    >
    >To create a timeline or a calendar view, the record type you build the view for must have at least two date fields. 
    >
    >Otherwise, the Timeline and the Calendar options are dimmed.
    >  

    ![Create view box](assets/create-view-box.png)   

    <!--
    1. <span class="preview">(Optional) From a view you created or that is shared with you, hover over the name of the view, then click the **More** menu ![More menu](assets/more-menu.png) > **Move to section** > choose a section to move the view to another section</span>
        <span class="preview">Or</span>
        <span class="preview">Click **New section** to create a section.</span>
        <span class="preview">The **New section** box opens.</span>
    1. <span class="preview">(Conditional) In the **New section** box, add a name for the section, then click **Create**.</span>
        <span class="preview">![New section box for views](assets/new-section-box-with-create-button.png)</span>
        <span class="preview">The view you selected is placed under the new section. You can move views between sections any time.</span>
        <span class="preview">Sections you create are visible only to you. Other users can create their own sections.</span>
    1. <span class="preview">(Optional) Hover over the name of a section, click the **More** menu ![More menu](assets/more-menu.png), then click **Rename** to rename a section.</span>
    -->
1. (Optional) To edit an existing view, click the drop-down menu to the right of the current view's name, then type the name of a view in the **Search** field and press Enter on your keyboard.

    >[!TIP]
    >
    >You can use the following keyboard combination to open the global search box from any Workfront Planning page and search for views :
    >
    >* CTRL+K for Windows 
    >* ⌘+K for Mac
    >
    >![Global search box](assets/global-search-box.png)

1. (Optional) From the view dropdown menu, drag and drop views in order of your preference.

    ![View types drop-down from record type list](assets/view-types-drop-down-from-record-type-list.png)

1. (Conditional) Click **Next**, when creating a timeline or calendar view.
    
    By default, Workfront gives the view one of the following names: 
    
    * `Table < number >`    
    * `Timeline < number >`
    * `Calendar < number >`
    
    The number is an automatically generated increment. 

1. (Conditional) Select the **Start** and **End dates** for the records that will display in the timeline or calendar view.
    
    >[!NOTE]
    >
    >    You can select from record date fields, or lookup date fields from connected record or object types. 
    >
    >You must use aggregators for date fields (MAX or MIN) when you select lookup fields when connecting record types. Only adding the aggregators allows you to use the connections' dates as Start and End dates for the timeline and calendar views. 
    >
    >For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md). 

1. Click **Create**.

    The view displays as a new tab. Views display in the chronological order from when they were created or shared with you. 
1. (Optional) Click the **More** menu ![More caret down icon views](assets/more-caret-down-icon-views.png) next to the last view to display all views for the selected record type. 

    Additional views display under the **More** menu after the last view tab. The number next to the **More** menu shows the number of additional views.
1. (Optional) To rename a view after it is created, click the view drop-down menu, then click the **More** menu ![More menu](assets/more-menu.png) > **Rename** to update the view name

    Or

    Double-click the view name and start typing the new name.  <!--ensure there is not another saving step here?!-->

1. (Optional) Click the **Full screen** icon ![Open full screen icon](assets/open-full-screen-icon.png) to open any view in full screen, then the **Exit full screen** icon ![Exit full screen icon](assets/exit-full-screen-icon.png) or Escape on your keyboard to exit the full screen. 

1. (Optional) To manage a specific type of view, see the following articles: 

    * [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md)
    * [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md)
    * [Manage the calendar view](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## Enable the real-time presence indicator in a view

You can see if other users are editing records at the same time as you by following the real-time presence indicators in the view. 

>[!NOTE]
>
>You cannot view real-time presence indicators in a list view.

The avatars of other users who are editing record information at the same time as you display in the upper-right corner of all record views, by default.

When you display the table view, you can also view which field another user is editing at the time you are viewing the record. 

For more information, see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md).



<!--## Add a view as a favorite - this is not possible yet-->
