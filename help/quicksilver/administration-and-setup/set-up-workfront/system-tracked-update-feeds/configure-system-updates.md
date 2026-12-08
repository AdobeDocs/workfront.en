---
user-type: administrator
product-area: system-administration;setup
navigation-topic: system-tracked-update-feeds
title: Configure System Updates
description: Workfront generates automatic system updates in an object's [!UICONTROL Updates] area to record the changes that users perform on the object. As a [!DNL Workfront] administrator, you can configure which object fields and actions [!DNL Workfront] tracks to record system updates.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 54fc3f77-57d1-47f1-8e16-73626a6733ec
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/xucBhD4dm4gA-BJt-mqb3Lstxgc5NFGd49rJhX1MGRk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Configure system updates

<!-- Audited: 08/2025 -->


<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

[!DNL Adobe Workfront] generates automatic system updates in an object's [!UICONTROL Updates] area to record the following events:

* Changes users make in an object field
* Actions users perform on an object

These system updates include the following type of information:

* The change that was made
* The name of the user who made the change
* The time and date of the change

For more information about system updates, see [System-tracked updates](../system-tracked-update-feeds/system-tracked-update-feeds.md).

As a [!DNL Workfront] administrator, you can configure which object fields and actions [!DNL Workfront] tracks to record system updates.

For example, you could have [!DNL Workfront] track all changes users make to the names of issues throughout the system. Any issue name change then appears as a system update on the issue's [!UICONTROL Updates] area.

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] package</td> 
   <td><p>Any</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] license</td> 
   <td><p>[!UICONTROL Standard]</p>
   <p>[!UICONTROL Plan]</p>
   </td> 
  </tr>  
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td><p>[!UICONTROL System Administrator]</p></td>
  </tr> 
 </tbody> 
</table>

*For more detail about the information in this table, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:
<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] plan</td> 
   <td>Any</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] license*</td> 
   <td><p>New: [!UICONTROL Standard]</p>
   Or
   <p>Current: [!UICONTROL Plan]</p>
   </td> 
  </tr>  
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td>[!UICONTROL System Administrator]</td>
  </tr> 
 </tbody> 
</table>
-->

## Determine which fields [!DNL Workfront] tracks for an object type

You can determine what information [!DNL Workfront] tracks when users change information associated with a certain object type throughout the entire [!DNL Workfront] interface. You do this by adding or removing the fields you want [!DNL Workfront] to track for that object type.

>[!NOTE]
>
>* [!DNL Workfront] can't track and record updates about calculated custom fields.
>* You can customize the system update for projects, tasks, issues, portfolios, programs, and users. You can't customize the system update for templates, documents or timesheets, but [!DNL Workfront] does record system updates for these objects.
>


### Add fields you want [!DNL Workfront] to track {#add-fields-you-want-workfront-to-track}

You can add fields you want [!DNL Workfront] to track for a particular type of object throughout the [!DNL Workfront] interface. When users change information in that field, [!DNL Workfront] records information about the change as a system update in the [!UICONTROL Updates] area for the object.

>[!NOTE]
>
>You can track up to 300 built-in and custom fields in the update feeds. If you are tracking the maximum number of fields and want to track additional fields that are not displayed in the [!UICONTROL All Fields] subtab, you must first remove some of the tracked fields in order to track new fields. For more information about removing fields from the update fields, see [Remove fields you don't want tracked](#remove-fields-you-don-t-want-tracked).

{{step-1-to-setup}}

1. In the panel on the left, click **[!UICONTROL Interface]**, then **[!UICONTROL Update Feeds]**.
1. (Optional) In the **Tracked fields** tab, depending on which types of fields you want to track in the update feed, select from the following options in the drop-down menu:

   * **All fields**: Displays a list of both built-in and custom fields. 
   * **Built-in fields**: Displays a list of built-in fields.
   * **Custom fields**: Displays a list of custom fields. You must create the custom fields before they are available in the list. 

1. Click **[!UICONTROL Add fields]**, then select the object that you want to be tracked from the drop-down. 

   Manually selecting fields is not available for all the objects that have an Updates area.

   Select from fields for the following objects:

      * Project
      * Task
      * Issue
      * Portfolio
      * Program
      * User

   The **Add fields**  box opens, for each object selected.
1. In the **Add fields**  box, start typing either a built-in (standard) field or a custom field for the object, then select it when it appears in the list.

   >[!NOTE]
   >
   >If [!DNL Workfront] is already tracking the field, you can't add it a second time from the list.

1. After adding all the fields you want [!DNL Workfront] to track, click **[!UICONTROL Add]**.
   The built-in fields that you added show under the **[!UICONTROL Built-in fields]** subtab, and the custom fields show under the **[!UICONTROL Custom fields]** subtab.
   The **[!UICONTROL All fields]** subtab shows both the built-in and the custom fields that [!DNL Workfront] tracks.

### Remove fields you don't want tracked {#remove-fields-you-don-t-want-tracked}

You can remove fields you don't want the system to track for a particular type of object throughout the [!DNL Workfront] interface.

{{step-1-to-setup}}

1. Click **[!UICONTROL Interface]**, then **[!UICONTROL Update Feeds]**.

1. On the **[!UICONTROL Tracked Fields]** tab, select the **[!UICONTROL All fields]** subtab. Both the built-in and custom fields that are currently being tracked display.

1. Select the field you want to stop tracking, then click the **[!UICONTROL Remove]** icon ![Remove icon](assets/remove-icon.png).

1. In the **[!UICONTROL Remove Field]** box that appears, click **[!UICONTROL Yes, Remove It]** to confirm.

   Any updates about the previously-tracked fields are preserved in the [!UICONTROL Updates] area where they were recorded.

## Determine which actions [!DNL Workfront] tracks for an object type

You can have [!DNL Workfront] track actions that users perform on objects in the [!DNL Workfront] interface.

For example, you can have [!DNL Workfront] record an update every time a user changes an assignment to a task or issue. 

The change then appears as a system update in the [!UICONTROL Updates] area for the task or issue.

When you disable an action, any previously-recorded update about that action is preserved in the [!UICONTROL Updates] area where it was recorded. [!DNL Workfront] stops recording any new updates for the disabled action.

The following table describes the actions you can track on objects in [!DNL Workfront]: 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <col> 
 <thead> 
  <tr> 
   <th><strong>Action</strong> </th> 
   <th><strong>Objects the action applies to</strong> </th> 
   <th><strong>Default status</strong> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td>Assignment is changed</td> 
   <td>Tasks, Issues</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
  <tr> 
   <td>Baseline is deleted</td> 
   <td>Projects</td> 
   <td> <p>Disabled</p> </td> 
  </tr> 
  <tr> 
   <td>Billing record is created or deleted</td> 
   <td>Projects</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
  <tr> 
   <td>Document is created or deleted</td> 
   <td>Projects, Tasks, Issues, Portfolios, Programs</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
  <tr> 
   <td>Expense is created or deleted</td> 
   <td>Projects, Tasks</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
  <tr> 
   <td>Hour is logged or deleted</td> 
   <td>Projects, Tasks, Issues</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
  <tr> 
   <td>Issue is deleted</td> 
   <td>Projects</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
  <tr> 
   <td>Task is deleted</td> 
   <td>Projects</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
  <tr> 
   <td>Someone's Access is changed</td> 
   <td>Projects, Tasks, Issues, Documents, Portfolios, Programs</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
  <tr> 
   <td>Subscribe comment object</td> 
   <td>Projects, Tasks, Issues</td> 
   <td> <p>Enabled</p> </td> 
  </tr> 
 </tbody> 
</table>

To configure which actions you want [!DNL Workfront] to track:

{{step-1-to-setup}}

1. Click **[!UICONTROL Interface]**, then **[!UICONTROL Update Feeds]**.

1. Click the **[!UICONTROL Actions]** tab.

1. Select an action's checkbox to enable it, or deselect it to disable it.
1. Click **[!UICONTROL Save]**.

   <span class="preview">The **Save** button has been removed from the Preview environment and changes are saved automatically. </span>

  