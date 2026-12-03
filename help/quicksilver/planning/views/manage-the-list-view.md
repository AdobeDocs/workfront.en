---
title: Manage the List View in Adobe Workfront Planning
description: You can display objects and their fields in a list view, when accessing them in the Connected records page of a record, in Adobe Workfront Planning. This article describes how you can create or edit a list view in the Connected records page of a record.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 1c7e6973-6e9e-4c93-9d3b-89ed90df9d14
last-update: 2026-04-01T18:23:03.000Z
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---

# Manage the list view in Adobe Workfront Planning

<!--
although list views in Planning are very similar to Workfront enhanced lists, keep this one separate with all the information, because of Planning standalone; some information here is also duplicated in this main Glist article: help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md
-->

<!--If the List view in Project connected pages and request forms stays the same after GTable rolls out - keep this as the List view and change the Table view to "Table redesigned view" for now; keep it "the table view" there for later-->

<span class="preview">The information highlighted on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

You can view objects in the list view in Adobe Workfront Planning in the following areas:

* A connected records page for projects in a record's details area 

    ![Projects on connected records page in list view](assets/projects-on-connected-records-page-list-view.png)

* A list of request forms at the record type level

    ![Request forms in list view](assets/request-forms-in-list-view.png)

This article describes how you can navigate, create, or edit a list view in Workfront Planning. 

For information on all other views available in Workfront Planning, see [Manage record views](/help/quicksilver/planning/views/manage-record-views.md).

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

## Considerations about list views

* Consider the following for connected records page list view: 

    * You can only view projects in the list view in the connected records page of a record. The list view is not available for any other object or record type in a connected records page. 
    
    For information about creating a connected records page, see [Add a Connected records page to a record](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).
    * Before you can view a list view in a connected records page of a record you must connect Workfront projects with Planning record types. For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md).  
    * You can create multiple list views for projects in a record's connected records page.

* Consider the following for the request forms list view: 

    * You cannot create or edit additional list views for Planning request forms. Workfront creates one list view for request forms. <!--this will change-->

        For information about request forms, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
* Depending on where it displays, not every list view has all the elements described in this article.

## Manage a list view {#manage-a-list-view}

>[!NOTE]
>
>Not all areas that display using a list view have all the elements described in this section.

Workfront Planning list views are similar to Workfront's enhanced lists. Most elements from enhanced views also exist on list views in Workfront Planning. 

For more information, see [Use enhanced lists](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

<!--
Removed - more direct steps below: 
{{step1-to-planning}}

1. (Conditional) To access a projects connected page, do the following: 

    1. Click a workspace card, then click a record type card. 
    1. From any view, click the name of a record to open the record's preview or details page. 
    1. Add a **Connected records page** for connected projects as described in the article [Add a Connected records page to a record](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).

    The Connected records page displays projects connected to the record in the list view. 

    ![Projects on connected records page in list view](assets/projects-on-connected-records-page-list-view.png)

1. (Conditional) To access a list of request forms, do the following: 

    1. {{step1-to-planning}}

    1. (Conditional) To access a projects connected page, do the following: 

    1. Click a workspace card, then click a record type card.
    1. Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record name in the header, then click **Manage request forms**.

        A list of request forms displays.

-->

1. Go to a list view in one of the following areas:

    * A connected records page for projects in a record's details area
    * The Request forms page of a record type

    >[!TIP]
    >
    ><span class="preview">The number of items in the list displays to the left of the quick search box in the upper-right corner of the list. The number reflects the number of items displayed  with filters applied to the list. Items you don't have permissions to view are not counted. </span>


1. (Conditional) When available, do one of the following to modify the list view: 

    1. Expand the dropdown views menu in the upper-left corner of the list to select another view, or click **New view** and create another one.

        Views display in one of the following sections:

        * **System Views**, created by Workfront. 
        * **Shared views**, shared with you by others. 
        * **My Views**, created by you. 

        >[!TIP]
        >
        >Views are shared throughout the system. If you create a Projects view for one record type, you can view it on other record types that display connected projects. 
        ><span class="preview">You can create custom sections for your views. For more information, see [Manage record views](/help/quicksilver/planning/views/manage-record-views.md). </span>

    1. Hover over the name of an existing view and click the **More** menu ![More menu](assets/more-menu.png), then, depending on the kind of views you are accessing, click one of the following:
        * **Rename**, to give the view a new name. This is available only for **My Views**.
        * **Share**, to share the view with others. When someone shares a view with you, it displays in the **Shared Views** area of the views drop-down menu. Available for **My Views** and **Shared Views**.
        * **Delete**, to delete the view. Not available for **System Views**.
        * <span class="preview">**Copy**, to copy the view.</span>
        * **Copy with preferences** <span class="preview">or **Copy with my changes**</span>, to copy the view with the changes you made instead of copying the original view that was shared with you. This is available only on **System Views** and **Shared Views**. 
        * <span class="preview">Move to section to move the view to an existing or a new section you create. For more information, see [Manage record views](/help/quicksilver/planning/views/manage-record-views.md). </span>

        

        >[!NOTE]
        >
        >* You must have Manage permissions to a view to be able to edit, share, or delete it.
        >
        >* You cannot modify System Views. 
        >
        >* You can reset a view that was shared with you to which you have only permissions to View, after you modified it to restore its original preferences, or you can copy it with your changes and share the copy. For more information, see [Use enhanced lists](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).
        
    1. Click the **Filter** icon ![Filter icon](assets/filter-icon.png) to add a filter to the view. Results are filtered immediately in the list. You cannot save and name filters. Filters are remembered when you access the page in the future and they are part of shared views.

        >[!TIP]
        >
        >* To apply a personalized filter, select one of the following options for a field value:
        >
        >   * **Me (logged in user)** to refer to the logged-in user in fields referring to users.
        >
        >   * **My teams** or **My home team** to refer to your teams in fields referring to teams.
        >
        >   * **My groups** or **My home group** to refer to your groups in fields referring to groups.
        >
        >   * **My company** to refer to your company in fields referring to companies.
        > 
        >   * **My roles** or **My primary role** to refer to your job roles in fields referring to roles.
        <!--
        >* <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
        >
        >    <div class="preview">
        >
        >   * **Is today**
        >   * **Is yesterday**
        >   * **Is tomorrow**
        >   * **Is this month**
        >   * **Is last month**
        >   * **Is next month**
        >
        >  </div>
        --> 
   
    1. Click the **Columns** icon ![Columns icon](assets/columns-icon.png) to select which columns to display or to hide in the view. 
    1. Hover over the name of a column, then click the down-pointing arrow to the left of the column name, then click one of the following:
        * **Rename**, to add a **Custom label** for the column. The name of the original field in Workfront does not change. 
        * **Sort**, to sort the list by the selected field. A sorting icon indicating the direction of the sorting is added to the column header. 
    1. Click the header of a column, then drag and drop it in another position in the list. 

        You cannot move the first column. 
    1. Click the **+** icon in the upper-right corner of the list to add or remove columns to the list, then click **Save**. 

        The **Column manager** opens. 
    
        You can add only existing fields to the list view. 
        You cannot remove the primary field in the list view which displays in the first column.

    1. Click the **Format cells** icon ![Format cells icon](assets/format-cells-icon.png). The **Format** box opens. <!--change the name of the box when they update it-->
        Do the following:

        1. Click **Add condition**.
        1. In the **If** line, select  a field and choose a field value and add a modifier. Modifiers change, depending on the field type you choose.

            >[!TIP]
            >
            >Only fields visible in the list view are available for conditional formatting.

        1. (Optional) Instead of adding a field value, click the **Compare to another field** icon ![Compare to another field](assets/compare-to-another-field-icon.png) and choose a field whose value you want to compare to the value of your selected field. For example, you can compare the Project Owner and the Project Sponsor fields.

            >[!TIP]
            >
            >Only fields visible in the list view are available for conditional formatting. The fields you compare must be of the same type.

        1. (Optional) Click **Add condition** in the **If** line to add more conditions to the same rule.

            >[!TIP]
            >
            >You can add up to 10 conditions in a conditioning rule and you can have up to 20 rules for a field.

        1. Click the **Or** connector between conditions to change to **And** and to indicate that multiple conditions must be met at the same time. **Or** is the default connector.
        1. In the **Format** line, select a field to indicate which column will be formatted. <!--edit this area, if it changes names??-->
        1. (Optional) Click the **color circle** icon ![Color circle icon](assets/color-circle.png) next to the field selected, to expand it and choose another color in the **Cell fill** area to change the color of the background in a cell or pick a color from the **Text color** area to change the color of text in a cell.
        1. Click the **Text format** icon ![Text format icon](assets/text-format-icon.png) and select from the following options to format the text in a cell:
            * Bold
            * Italic
        
        1. Turn on the **Apply to row** setting to apply the formatting to the entire row of the field that meets the conditions.
        1. (Optional) Click **Add condition** in the **Format** box to add another rule for another field and the repeat the steps above.
        1. (Optional) Click **Clear all** to remove all formatting.
        1. Click outside the **Format** box to close it.

            This returns you to the list view.
            The formatting is applied immediately to the list view.
            There is a blue dot next to the **Format cells** icon to indicate that the view has special formatting applied.
    
    1. (Optional) Click the **Grouping** icon ![Grouping icon](assets/grouping-icon.png) to group items in the list by a common field. Select one of the options, or use the search bar to find a field.

        The field must be a column in the list before you can group by it. Not all field types can be used for groupings.

    1. Click the **Row height** icon ![Row height icon](assets/row-height-icon.png) to update the vertical length of a row. Choose from the following options:
    
        * Short
        * Standard. This is the default choice. 
        * Medium
        * Tall

        <!--leave these here, although they duplicate for Enhanced lists in Workfront-->

1. (Optional) Add a keyword in the search box in the upper-right corner of the list to search for an item. 

    Items that match your search term are highlighted in the list. 

    <span class="preview">The list is filtered to display only the items that match the search. </span>

1. (Optional and conditional) In the projects <!--change projects to items here when more items will display in the Glist--> connected page, to add more items to the list and automatically connect them to the selected record, do one of the following:

    * Click **Connect records** in the upper-right corner of the list to add existing items.
    * Click **New row** at the bottom of the list to add new items. 
1. Click the name of an item in the list to open it in another browser tab. 
1. Double-click inside of a cell in the list to edit the information of a field, then press Enter to save your changes. 

    Some fields are read-only. For example, the percent complete of a project is a field calculated by the system and you cannot manually edit it. 

1. (Conditional) For select type fields, use your keyboard arrows to navigate the list of options, then press the space bar to select the correct choice. 

    Use the **Search** line in select field types to find the right option.

    You can add new options directly from the field cell when no results are found. This feature may not be available on all lists.

1. Hover over an item's name in the list and click the **More** menu [More menu](assets/more-menu.png) and click **View** to open the item in another tab
     
      Or

      Select one or more items, and notice the actions bar at the bottom of the list, then click one of the following, when available. 
      
      Depending on which area you access the list view from, click on one of the following options: 
      
    * **Delete** to delete the item. Deleting a project disconnects it from the record and moves it to the Workfront's Recycle Bin. Workfront administrators can recover deleted projects up to 30 days after they were deleted. Deleting a form does not delete the requests or records created when the form was submitted. 
    * **Disconnect** in the projects connected page, to disconnect a project from the record. Disconnecting a project removes it and all the values of its lookup fields from the current record. 

        ![Actions bar in Connected records page List view](assets/actions-bar-connected-records-page-list-view.png)

    * **Edit form**: Opens a Planning request form and allows you to edit it.
    * **Unpublish**: Unpublishes a request form. This removes the form from the Requests area and users can no longer add requests to this record type. 
    * **Share**: Opens the Sharing box for a request form where you can share with others.
    * **Copy link**: Copies a link to a Planning request form so you can share it with other users. If the form is shared publicly, you can share the link with people outside of Workfront Planning. 

        ![Actions bar in Planning requests list](assets/actions-bar-in-inake-forms-list.png)

    

