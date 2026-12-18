---
title: Share Record Types
description: You can share a record type with others to ensure collaboration when using Adobe Workfront Planning.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: bf49db73-09f1-417e-836b-16c6062740d4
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---

<!-- take the Remove permissions section out, at the end - this is what Lilit said: Because of "Everyone in the workspace can view" wildcard, currently it's not possible to entirely remove access to a record type. Let's take out this section. -->

# Share record types

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

You can share a record type with others to ensure collaboration when working with records in Adobe Workfront Planning. 

>[!IMPORTANT]
>
>Users with access to a workspace automatically gain at least View permissions to all the record types in the workspace. 
>Sharing views does not give users permissions to record types. Only sharing workspaces can grant users permissions to record types. 
>
>* For general information about sharing objects in Workfront Planning, also see [Overview of sharing permissions in Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md). 
>* For more information, see the [Considerations when sharing record types](#considerations-when-sharing-record-types) section in this article. 

## Access requirements

+++ Expand to view access requirements for the functionality in this article. 

<!--at GA, check that the Workfront plans article linked below has Planning info-->



 <table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront package</p></td> 
   <td> 
<p>Any Workfront or Workflow with a Planning package</p> 
Or
<p>Any Workfront Planning as a standalone product package</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td><p>Any</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Planning license</p></td> 
   <td><p>Any</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr>  
  <tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>  <p>Manage permissions to a workspace and a record type</p>  
   <p><b>IMPORTANT</b></p>
   <p>Only users with Manage permissions to a workspace can share Manage permissions to a record type</p></td> 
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
<p>Users must be added to the Adobe Admin Console in order to gain permissions to Workfront Planning views.</p>
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard</p>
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
   <td>  <p>Manage permissions to a record type</p>  
   <p>Only users with Manage permissions to a workspace can share Manage permissions to a record type</p></td> 
  </tr> 
 
</tbody> 
</table>
-->

## Considerations when sharing record types

* Granting permissions to a workspace gives users the same permissions to the record types in the workspace, by default. 

   Additionally, you can adjust permissions on individual record types.
   
   However, you cannot grant people higher permissions to a record type than the permissions they have to the workspace.
* You can grant users lower permissions to the record type than they have on the workspace. For example, they can have Contribute permissions to the workspace, and View permissions on a record type. 
* People with Manage permission to the workspace always keep their Manage access to all record types in the workspace. Their permissions cannot be lowered on record types, even when Inherited permissions are turned off.

* Currently you can achieve the following when you share record types:

   * Give people View permissions to a workspace, when you share a record type with them for the first time and they don't have any permissions to the workspace. 
   
      This also gives them View permissions to all record types in the workspace.

      As you give them permissions to the record type, there is an indication in the sharing box that they are also added to the workspace.
   * Make the record type view-only for everyone in the workspace (except for workspace managers), when you disable Inherited permissions. 
  
      People with Manage permissions to the workspace always have Manage permissions on the record types, even when you turn off Inherited permissions on the record type.
   * Lower people's permission to a record type. You cannot increase someone's permission to a record type from what they have on the workspace. 
   
      For example, if someone has Contribute permission to the workspace, you can change their permission to a specific record type to View. However, if they have View permission to the workspace, you cannot grant them Contribute permission to any record type. 

<!--
* Depending on which environment you access record types, the following might be true: (***********and change indent below*******:)
-->

* <!--In the Production environment,--> It's not possible to remove access to a record type for people in the workspace. Everyone always has at least View permission to all the record types if they have at least View permissions to the workspace.

<!--

<div class="preview">

* In the Preview environment, you can restrict access to a record type from people that have permissions to access the workspace. 

</div>
-->

* You can share a record type internally with the following entities: 

   Workfront users, groups, teams, companies, and job roles
* You cannot share record types externally, with users outside of Workfront.
* To give a user that does not have workspace permissions higher than View permissions to a record type, you must first share the workspace with them with a higher permission than View. The higher permissions for the workspace will then apply to the record types. 

* You can share a global record type both from its original and other secondary workspaces where it was added.  

   For information, see [Cross-workspace record type overview](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md). 


## Share permissions to a record type

You can adjust permissions to individual record types of a workspace if you have Manage permission to the workspace. 

{{step1-to-planning}}

1. Open the workspace whose record types you want to share. 

1. Do one of the following: 

   * From the record type card, click the **More** menu > **Share**.
   * Click a record type card to open the record type's page, then click **Share** > **Share the record type** from any record type view.

   The **Share** box opens.

   ![Permissions for record types with inherited permissions on](assets/permissions-for-record-types-with-inherited-permissions-on.png)

   <!--new screen shot above-->

   The **Everyone in the workspace can view** option is selected by default.  All users that have View or higher permissions to the workspace can view the record type. 

   <!--1. <span class="preview"> Expand the drop-down menu for granting access, and select Only invited people can access.</span>-->

1. (Optional) Click the number of users under the **Inherited permissions** option to view users, teams, groups, companies, or job roles that inherit permissions from the workspace.

   >[!TIP]
   >
   >You cannot remove individual entities from the Inherited permissions list.

1. (Optional and conditional) <!--reword this when "Only invited people..." is added--> If you want to share the record type with specific entities and give them a different access to the record type than they already have for the workspace, do the following:

   1. Select **Disable** from the **Inherited permissions** drop-down menu.

      >[!TIP]
      >
      >Workspace managers continue to have Manage permissions to the record type.

   1. In the **Grant access to this record type** field, add the users, teams, groups, companies, or job roles that you want to grant a different permission level to than they have for the workspace.
   1. (Optional) When you share with a group, team, role, or company, hover over the name of the entity and click the right-pointing arrow to expand a list of users that are receiving the permissions. 

      ![Share record type with group](assets/share-record-type-with-group-expanding-arrow-highlighted.png)

      <!--new screen shot above-->

   1. Choose a permission level. 

   >[!IMPORTANT]
   >
   >* In addition to teams, groups, companies, and job roles, you can share only with users that have been added to the Adobe Admin Console. You cannot add Workfront-only users. For information, see [Manage users in the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).  
   >* You can never give users greater permissions on a record type than they have on a workspace.
   >* You cannot give users a lesser permission than Manage to a record type, if they have Manage permissions to the workspace. 
   >* You can give users a lesser permission to the record type if they have Contribute permissions to the workspace. 
   > For more information, see [Overview of sharing permissions in Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md). 
   >* When you share a record type with a user, their primary job role and their email also display in the field. You must have the View Contact Info setting enabled for the Users object in your access level to be able to see the user's email. 

1. To give users who do not have permissions to the workspace access to view a record type, in the **Grant access to this view** field, start typing the name of a user, a group, team, company, or job role, then click it when it displays in the list. 

   The entity you selected is added to the record type and to the workspace with **View** permissions. 

   System administrators always receive Manage permissions to record types shared with them, and there is an indication that a user is a System administrator.

1. (Optional) Click **Copy link** to copy a link to the record type to your clipboard and share it with others. 
1. Click **Save**.

   The record type is now shared with other users. 
   The users you shared the record type with receive both an in-app and email notification about having given permissions to the following entities:

   * The record type
   * The workspace, if they had not had permissions to the workspace before the record type was shared with them. 

1. Share the copied link with others. Users who receive the link must be active users and log in to Workfront to be able to access the record type page and display it in the selected view. They must have permissions to the record type to be able to view it. 

## Remove permissions to a record type

You can remove users' permissions from a record type. However, they will retain at least View permissions to the workspace which also gives them at least View permissions to the record type. You must remove their access from the workspace if you want them to have no permissions to the record types in the workspace. 

{{step1-to-planning}}

1. Open the workspace whose record types you want to stop sharing, then click a record type card. This opens the record type page.

1. From the tab of any view, click **Share** in the upper-right corner of the record type. 
1. Click **Share the record type**.

   The **Share** box opens.
1. Find the user, group, team, company, or job role that whose permissions you want to remove, expand the permissions drop-down menu to the right of their name, then click **Remove**. <!--check the screen shot below - the UI text for View might not be accurate-->

    ![Remove option on record type sharing drop-down](assets/remove-option-on-record-type-sharing-drop-down.png)

1. Click **Save**.

   People no longer have the indicated permissions to the record type. However, they they still have permissions to the workspace, unless you also remove them from workspace permissions. 
   
   There is no notification for the users that have been removed from accessing the record type that they no longer have these permissions.

<!--
 This is not working yet: *************************** edit this before publishing, because this was not tested with record types - this section came from sharing views *******************: 

## Grant permissions to a record type from a permission request

Users who access a link to a record type to which they do not have permissions can request permissions to the record type. All users with Manage permissions to the view receive the permission request and can grant or deny the permissions. 

1. (Conditional) If you are are the manager of a view, you might receive a request from another user to access the view in the following areas:
   
   * An in-app notification
      ![In-app notification for access request for view](assets/in-app-notification-for-access-request-for-view.png)
   * An email notification
      ![In-app notification for access request for view](assets/in-app-notification-for-access-request-for-view.png)
1. (Conditional) From the notification area in Workfront, click the in-app notification
   Or
   From the email notification, click **View all notifications**, then click the notification in the list.

   The **Pending access requests** box displays. 

      ![Notifications list approval box](assets/notifications-list-approval-box.png)
1. (Optional) For the user whose permissions you want to approve, select one of the following options from the drop-down menu to the right of the user's name: 
   * **View**
   * **Manage**
1. Select the user for whom you want to approve or deny the permission, then click **Approve all** or **Deny all**. 
1. Click the left-pointing arrow to the left of **Pending access requests**, then click **Save**.

   If you approved the request, the users are added to the sharing box of the view. The user requesting the permission receives an email confirmation that their request was approved. 
   
   will they also get an in-app notification??
-->

