---
title: Create Workspace Hierarchies
description: As a workspace manager, you can create multiple workspace hierarchies between the record types in Adobe Workfront Planning. After you connect record types in a workspace and create a hierarchy, record types are connected to one another, with one record type designated as the parent and up to 3 other record types configured as children.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 2f83c427-4439-499d-a0b2-fc8630552cae
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/SrMrI5ZjxxF1E40TcOgwNjTwWUMpQ3EeXREFjDmr45E'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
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
# Create workspace hierarchies

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>    

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

As a workspace manager, you can create multiple workspace hierarchies between record types in Adobe Workfront Planning. 

After record types are connected within a workspace, you can create a hierarchy that organizes those connections. 

Hierarchies organize record and object types into parent–child relationships and can contain up to 4 object types each. You can create up to 5 hierarchies in one workspace.

If a connection between two record types does not already exist, it can be created as you set up the hierarchy. Once defined, the hierarchy establishes a structured path across related record types within the workspace.

Hierarchies generate breadcrumbs <!--<span class="preview"> and hierarchy maps </span>--> for their respective records that display in their headers. This way, users know where they are in the hierarchy at any stage of their workflow. 

For general information about hierarchies and breadcrumbs, see [Hierarchy and breadcrumb overview](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md). 

<!--
<div class="preview">

For information about record hierarchies, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>
-->

## Access requirements

+++ Expand to view access requirements to perform the steps in this article:  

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
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe Planning license</p></td> 
   <td><p>Planning Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace</p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>  
</tbody> 
</table> 

 For more information about Workfront access requirements, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Create a workspace hierarchy

{#step1-to-planning}

1. Click a workspace card.
1. Click the **More** menu ![More menu](assets/more-menu.png) to the right of the workspace name, then click **Settings**. 
   The **Hierarchies** section opens by default. 
1. Click **New hierarchy** in the upper-right corner of the **Hierarchies** page.
1. Click **Add object** and select an object type from the dropdown menu. This is going to be the first object type in your hierarchy. <!--logged bug to correct to "Add object type"-->
   
   The first object type can only be a Planning record type. 
   
   Workfront projects cannot be selected as parents of other object types in a hierarchy.

1. Click **Add object** to add a second object type which is the first child in your hierarchy, then select another object type in the dropdown menu.
   Each additional object types become children of the previous object types.

   ![New hierarchy box without field selected](assets/new-hierarchy-modal-without-connecte-fielf-selected.png)

1. Click **Select connected field** to indicate which field connects the two objects.
1. (Conditional) If there are multiple connection fields, select one from the list, 

   Or

   Click **Add new connection** to add a new connection field. 
   
   This creates a connection field from the record type that you are using as a parent and a corresponding connection field to it from the record type that you are using as a child. 
   
   If you are creating a connection to Workfront projects, no field is created on the project.

1. (Conditional) If there are no connected fields available, click **Create connection** and add a new connection, then click **Save**. 

1. (Conditional) If you are adding a new connection, do the following: 

   1. Add a name for your connected field in the **Name** box.
   1. Select from the following connection types: 

      * **Many to many**
      * **One to many**
      * **Many to one**
      * **One to one**

   1. Select one of the following types of record appearances:

      * **Name and image**
      * **Name**
      * **Image**

      For more information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md).
   
   1. Click **Save**.

1. (Conditional) If the **Create corresponding field on linked record type** was not selected when the connected field was created, you get an error and must do the following first: <!--check back on these steps; this is supposed to be seamless, but now you have to abandon creating a hierarchy to do this-->

   1. Click **Cancel** in the **New hierarchy** box.
   1. Click the back arrow to the left of the workspace name, then click the card of the record type you want to choose as a parent. 
   1. Open the table view of the record type you selected in the step above, then go to the connection field with the object type you want to use as the child, hover over the column header, then click **Edit** field. 
   1. Turn on the **Create corresponding field on linked record type** setting, then click **Save**.
   1. Return to the workspace's **Settings** area and click **New hierarchy** again, then follow the steps to create a hierarchy. 

1. (Optional) Continue adding up to 4 object types to your hierarchies following the steps above. You can add all your object types first and then add the connection fields between them. 
1. (Optional) Click the **Remove** icon ![Remove icon](assets/minus-icon.png) to remove a connection. 
1. Click **Save** to save your hierarchy. 

   >[!TIP]
   >
   >The **Save** button is dimmed if you don't have all the connected fields in place.

   The following things occur: 
   
   * The hierarchy is added to the **Hierarchies** section of the workspace.
   * The records that populate the connection fields display all the connections in their breadcrumbs, when you go to a record's page.

   <!--
   <div class="preview">

   * The hierarchy map is created for the record's Connections page. For information, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md).
   
   </div>
   -->

   >[!NOTE]
   >
   >You can connect one record from a child record type to up to 10 records from a parent record type. 
   >
   >For more information, see [Hierarchy and breadcrumb overview](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).     

1. (Optional) Hover over a hierarchy, then click the **More** menu. 

   ![Hierarchy More menu expanded](assets/hierarchy-more-menu-expanded.png)

1. Click one of the following:

   * **Edit**: This opens the **Edit hierarchy** box where you can make changes. 
   * **Delete**: This deletes the hierarchy permanently. Deleted hierarchies cannot be recovered. Connection fields are not deleted. 

1. (Optional) Click the name of the last record type in your hierarchy, then the name of a record from that record type's view. This opens the record's details page. Find the hierarchy you created in the breadcrumb of a record at the top of the record's page. 

   For more information, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md). 




   
