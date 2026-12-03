---
title: Create and Manage a Request Form in Adobe Workfront Planning
description: After selecting a record type in Adobe Workfront Planning area, you can create a request form and associate it with that record type. You can then share a link to it with other internal or external users. Users with a link to the form can fill out the field values on it, and by submitting it, they can add a new record for the record type associated with it.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 49f25b03-90bb-4317-9e48-289fd61df791
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/j4ZFzyPot9XkML8u1-kmO6x4lRR3X2SGBwfthepmir0'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Create and manage a request form in Adobe Workfront Planning

<!--update the metadata with real information when making this available in TOC and in the left nav-->

<!--this article needs to be re-built - the structure is odd; some of the information needs to move to other articles - like the approval information - there is a standalone approval article - move there-->

<!--take Preview and Production references at Production time-->


<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

You can create a request form and associate it with a record type in Adobe Workfront Planning. You can then share the form with others and they can submit requests to create records of that type. 

This article describes how a workspace manager can create a request form associated with a record type. 

For information about submitting a request to a record type to create a record, see [Submit Adobe Workfront Planning requests to create records](/help/quicksilver/planning/requests/submit-requests.md). 

## Access requirements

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
   <td>   <p>Manage permissions to a workspace or record type</p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>  
</tbody> 
</table> 

For more information about Workfront access requirements, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Field and value display limitations in request forms

There are limitations in how certain fields display on the request form and how their values later display on the records or the request details page, after you submit a request. 

For information about submitting Workfront Planning requests, see [Submit Adobe Workfront Planning requests to create records](/help/quicksilver/planning/requests/submit-requests.md). 

* The following are limitations for how certain fields display in request forms, records created by a request form, or on the request details page: 

   * You cannot add fields of the following types to a request form:
   
      * Created by, Last modified by, Approved by
      * Created date, Last modified date, Approved date
      * Record ID
      * Workfront objects' lookup fields
      * Workfront Planning connected records' lookup fields

* The following are differences between how field formats display in the request form builder and how the fields' values are formatted on the record or in the request details page:

   * Currency, Number, and Percentage fields display as a Single-line text field type in the form builder. 

      However, the field format is preserved and the field values will display as currency, numbers, and percentages after the request is submitted, on the record type and in the request details page.

* The following describe how some field values display on request forms and the request details pages: 

   * Special formatting for Currency, Number, and Percentage fields is not preserved. For example, the decimal precision is not preserved for these fields' values in these areas.
   * People field values display as IDs.
   * Formula fields that don't refer to other fields or calculations don't display any values. For example, a field with a `STRING` formula displays a "N/A" value.
   * Formula fields that refer to Currency fields display the values without accounting for exchange rates.
   * The values of Paragraph fields display a "N/A" value on the request form and they display html tags instead of the formatted text in the request details page.

* You cannot add request forms to global record types in their secondary workspace. 

   For more information, see [Cross-workspace record type overview](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md). 

## Create a request form

To create a request form, you must complete the following:

* Add a new form and configure its fields and content elements
* Configure the form's settings to add approvals and completion options for future requests
* Publish form

### Add a new form

{{step1-to-planning}}
  
1. Click the workspace where you want to add records.

    The workspace opens and the record types display as cards.

1. Click a record type card. For information about creating a record type, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md). 

    The record type page opens in the view that you last accessed. By default, a record type page opens in the list view. 

1. Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record type name in the page header, then click **Create request form** if you are creating the form for the first time. Click **Request forms**.

   The **Request forms** page opens and the requests display in the list view. 

   ![Request forms page](assets/request-forms-in-list-view.png)

1. Click **New request form** to add a new form. 

   The **Create request form** box opens.

1. In the **Create request form** box, update the name of the request form. By default, the name of the form is **Untitled form**. <!--check this; you logged a bug to rename it to 'Untitled request form' but was it fixed?--> 
1. (Recommended) Click the **More** menu next to the name of the request form, then click **Rename** to update its name

   Or

   <span class="preview">In the Preview environment, click inside the form name field on the request form to update the name.</span>
1. (Optional) Add a **Description** for the request form. 

   <!--Not possible yet: The Description is visible when you access the request form from the Requests area of Workfront.-->

1. Click **Create**. 

   The request form builder for the selected record type opens in the **Form** tab.

   ![Campaigns request form edit mode](assets/campaigns-request-form-edit-mode.png)

   The request form contains the following information, by default:

   * Record fields available in the table view of the selected record type. 

      The fields contained in the request form will be visible to everyone submitting a request to this record type. 
   
   * **Default Section**: This is the default section break that Workfront applies to the request form. All record fields display in the **Default Section** area. 
   * **Subject** field: The field which will identify the request in Workfront. The configuration and the value of the **Subject** field are not editable.

      >[!NOTE]
      >
      >* The **Subject** field requires a value when it is visible on the request form. However, you can remove the **Subject** field, if needed, and requestors will not see it on the form when they submit the request.   
      >* When the **Subject** field is missing on a request form, but there is a Name field for the future record's name, the name of the request is automatically assigned the same name as the created record. 
      >* When both the **Subject** and the **Name** fields are missing on the request form, the request is named using the following pattern: `< Request form name > < Entry date of the request >`; the record is named **Untitled**.
      >* To view the **Subject** field's information in Workfront Planning, you can add the **Original request** connection field to the record type associated with the request form. For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md).


1. (Optional) Hover over any fields on the form that you want to remove, then click the **x** icon to remove them. They are added to the **Fields** tab to the left of the form. 

1. (Optional) To remove the **Default Section** from the form, do the following:

   1. Remove all fields from the **Default Section**. 
   1. Click the **Content elements** tab and add a new section, then add a name for the section. 
   1. Add fields to the new section. 
   1. Click the **x** icon to remove the **Default Section**. 
1. Click any field, then use the controls in the right panel in the form to define their size, or any of the following information:

   * **Size**: Controls the space that the field occupies on the form. Not available for all field types. 
   * **Label**: This is the name of the field as it will appear on the request form. This does not change the name of the record field.
   * **Instructions**: Add more information about the field.

   * **Choices**: This is available only for select fields. Do one of the following: 

      * Click **Sort Choices A-Z** to order them automatically. 
      * Drag and drop the choices or order them manually. 
      * Click the **Settings** icon ![Settings icon](assets/settings-icon.png), then **Select by Default** to indicate which choice is the default option, or **Hide choice** to hide it.

   >[!TIP]
   >
   >You cannot rename or remove choices on a Planning request form. You must edit the field choices in the table view of the record type.
      
1. In the **Advanced settings** area, select from the options listed below. Not all options are available to all field types. 

   * **Make a required field**: When selected, the field must have a value. Otherwise, the form cannot be submitted. 
   * **Add logic**: Define what conditions must be met in order for the field to display or be hidden. Add logic is available only when fields are, or are preceded by, single- and multi-select fields. Validation and default value rules are not available for all field types.

   Select from the following options: 

      * **Display**
      * **Skip**
      * **Default value**
      * **Validation**
      * **Formatting**
      * **Editability**

      For more information, see [Add logic rules to custom forms and fields](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

      >[!TIP]
      >
      >The field type of each field displays at the top of the right panel, after you select the field on the form.

1. (Optional) Long-click a field and drag it and drop it in another position on the form.
1. (Optional) Click the **Content elements** tab on the left side of the form, and add any of the following elements:

   * **Descriptive text**: Add instructions for a new section, for example.
   * **Section break**: This is an area on the form that contains several fields. 

      >[!TIP]
      >
      >Building a Planning request form is similar to building a Workfront custom form. For more information, see [Create a custom form](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md). 

1. (Optional) Click **Preview** to view how the form will display for other users when they will use it to submit a request. 
1. Continue to one of the following:

   * [Configure form settings](#configure-form-settings) if you want to configure more details for the form 
   * [Publish form](#publish-form) to publish the form so users can submit requests to it
   * [Share a request form](#share-a-request-form) to share the form with others or publicly

### Configure form settings

On the Settings tab, you can set approval rules, configure when a request created from this form will be marked as Completed, and assign default permissions to users interacting with future requests submitted using the form.

Approval rules define the approval process based on field values in the submitted requests. 

For example, if a request form has the field "Campaign type," a rule can be created that sends the request to one person when the field has the value "Digital", and a different person when it has the value "Print."

Multiple stages are supported in the approval process. When all required decisions in a stage are made, the next stage begins and the new stage's approvers receive an email notification.

For more information about adding approvals, see [Add approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

Completion options allow you to set whether a request is marked complete when the requested object is created, or when the created object is completed. You define when the object is complete based on a specified condition.

Use the Permissions section in the Settings area of a request form to define the default permissions of requestors <span class="preview">and non-requestors</span> to the requests created using the form.

To configure form settings: 

1. Begin creating or editing a request form, as described in the section [Begin creating a request form](#begin-creating-a-request-form).
   
    The request form for the selected record type opens in the Form tab. 
1. (Optional) Set up any form details, as described in [Set up Form details](#set-up-form-details).   

1. To begin configuring approval rules, click **Approvals** ![Approvals icon](assets/approvals-icon-on-form.png) in the left navigation.

   You can create single or multi stage approval rules and assign users or teams to an approval. 

   For more information about adding approvals, see [Add approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

1. Click **Request completion options** on the left panel.
1. Select from the following options:

   * **The request is completed when the requested object is created**: This will complete the request when the record is created. 
   * **The request is completed when the requested object is completed**: This will complete the request when the record is marked as completed. 
  
1. (Conditional) If you have selected for the request to be marked complete when the requested object is completed, select the field and the value that indicates when the object is complete. For example, you could select the field Status and the value Complete to complete the request when the created object's status is set to Complete.

1. Click **Permissions** on the left panel to configure the permissions users will have on requests submitted using this form by default. The permissions you grant here will take effect right away for future requests and they do not affect existing requests. 
1. <span class="preview">In the **Requestor access** section,</span> Select the permission level to the requests submitted to this form for the users submitting requests using this form:

   * **View**: All requesters can comment on and share the form.
   * **Contribute**: All requesters can comment on, share, and edit the form.
   * **Manage**: All requesters can comment on, share, edit, and delete the form. This is the default permission. 

1. (Optional) <span class="preview">In the **Requestor access** section,</span> Deselect any of the granular permissions for each permission level to prevent **Anyone who submits this request** to perform the following actions:

   * Comment
   * Share
   * Edit. Not available for View. 
   * Delete. Not available for Contribute and View. 

      >[!TIP]
      >
      >The granular permission you deselect here will be dimmed when sharing the request with those users from the request page. 

1. <span class="preview">In the **Other users' access** section, select the permission level to the requests submitted to this form for **Everyone in this workspace**: </span>
   
   <div class="preview">
   
   * **No access**: No users in the workspace can access requests submitted using this form. 
   * **View**: Workspace users can comment on and share the form. This is the default permission. 
   * **Contribute**: Workspace users can comment on, share, and edit the form.
   * **Manage**: Workspace users can comment on, share, edit, and delete the form. 
   
   </div>

1. <span class="preview">(Optional) In the list of possible permissions, deselect any of the granular permissions for each permission level to prevent workspace users to perform the following actions:</span>

   <div class="preview">
   
   * Comment
   * Share
   * Edit. Not available for View. 
   * Delete. Not available for Contribute and View. 
   
   </div>

1. <span class="preview"> Add people, groups, teams, roles of companies in the box provided in the lower-part of this section, to indicate which users who did not submit the request will have the permissions specified. </span>

1. <span class="preview"> In the **Search for people, groups, teams, roles and companies** field, start adding entities and grant them View, Contribute, or Manage permissions.</span> 
   >[!TIP]
   >
   ><span class="preview">The granular permission you deselect here will be dimmed when sharing the request with those users from the request page.</span>

1. <span class="preview">Click **AI form filling** to configure a custom prompt when using the **Fill form** functionality when submitting requests. </span>

      >[!TIP]
      >
      ><span class="preview">You must attach a file when using AI to fill the request form for the prompt to take effect. </span>   

1. <span class="preview">Turn on the **Enable default prompt setting**, then add a default prompt. </span> 

   <span class="preview">Make the prompt as detailed as possible. For example, if you always use files with dates in them when using Fill form, you may add "Always store dates in European format" to the prompt. </span> 

   <span class="preview">When you use the **Fill form** capability and attach a file when submitting a request using this form, AI will perform the edits you are prescribing in this default prompt on the new request. You will have a change to review the changes before you submit it. </span> 

   ![AI form filling default prompt example](assets/ai-form-fill-with-default-prompt-example.png)

1. Continue to [Publish form](#publish-form). 

1. Click **Save**.

### Publish form

1. After you create the form and saved it, click **Publish** to publish the form and obtain a unique link for it. 

   The following things occur:

   * The **Publish** button is removed.

      The form becomes available in the Requests area of the Main menu in Workfront.
   * The **Unpublish** button replaces the **Publish** button. Clicking it will prevent the form from being accessible. 
   * A **Share** button is added to the form.

1. Click **Share** to share the form with others. 

   For information about sharing a request form, see the [Share a request form](#share-a-request-form) section in this article
1. Click the left-pointing arrow to the left of the form's name in the header to close the form. 

   The **Request forms** list opens and the form displays in the list. 

## Share a request form

1. Go to a list of request forms and do one of the following:

   * Click the **More** menu ![More menu](assets/more-menu.png) to the right of the request form's name on the record type's page.
   * Click the name of a request form in the list to open it. 

1. Click **Share** to share the form with others. 

1. To share the form internally, select the **Internal sharing** tab, search for the name of a user, team, job role, group, or company in the **Grant access to submit this form** field, then select it when it appears in the list. The **Submit** permission is selected by default for each entity. 

1. (Optional) Click the drop-down menu after an entity's name, then click **Remove** to remove them from the list and stop sharing the form with them. 

   >[!NOTE]
   >
   >In addition to teams, groups, companies, and job roles, you can share only with users that have been added to the Adobe Admin Console. You cannot add Workfront-only users. For information, see [Manage users in the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md). 

1. In the **Who can submit requests through this form** section, select from the following options to indicate which types of users can access this form: 

      * Only invited people can access 
      * Anyone with view or higher access to the workspace
      * Anyone with contribute or higher access to the workspace

      ![Share box for request form](assets/share-box-for-request-form.png)

1. (Optional) Click **Copy link** to share the link to the form with people who have access to the form and submit requests. The link is copied to your clipboard and you can share it with others.
1. To share the form publicly, select the **Public sharing** tab, then turn on the **Create public link** setting. It is turned off by default. 

   ![Public sharing for request form](assets/share-request-form-publicly-tab.png)

   >[!WARNING]
   >
   >* When you enable the **Create public link** setting, anyone can access the form and submit a new record, even people outside your organization that don't have a Workfront account. 
   >
   >* A form that contains the following field types cannot be shared publicly:
   >
   >     * Workfront or Adobe Experience Manager connections
   >     * People
   >

1. Choose a **Link expiration date**.

   You can select future dates within 180 days from the current date.  

   >[!TIP]
   >
   >After the sharing date expires, the request form is no longer available in the Requests area of Workfront, and the links shared with other users are no longer accessible. 

   People will receive an error after the link expires and you must update the link date and generate a new link to share before people can access the form again.

1. (Optional and conditional) Click **Save** to save the sharing details for the form. 
1. (Conditional) If the form was previously saved, click **Copy link**.

   The form sharing options are saved and the link is copied to your clipboard. You can now share it with others.

   For information about creating records using a link to a request form, see [Submit Adobe Workfront Planning requests](/help/quicksilver/planning/requests/submit-requests.md). 
   
1. (Conditional) If you opened the form, click **Save** in the lower-right corner of the **Form** tab to save the form.  

## Manage existing request forms

1. Click the workspace where you want to manage request forms.

    The workspace opens and the record types display as cards.

1. Click a record type card. For information about creating a record type, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md). 

1. Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record type name in the page header, then click **Request forms**.

   The **Request forms** page opens and all request forms associated with the record type display in a list view. 
1. (Optional) Update the following view elements in the **Request forms** page to change how information displays in the table: 

   * Columns
   * Grouping 
   * Row Height

   For more information, see [Manage the list view](/help/quicksilver/planning/views/manage-the-list-view.md). 
   
1. (Optional) Hover over the name of a request form in the list view, then click the **More** menu ![More menu](assets/more-menu.png) to the right of the form name, and click one of the following:

   * **Edit form**: Click this to further edit information on the form.
   * **Unpublish**: Click this to unpublish the form which removes it from the Requests area in Workfront.
   * **Share**: Click this to modify who has access to the form.
   * **Copy link**: Click this to quickly copy the request form's link without opening the form.
   * **Delete**: Click this to delete the form. All requests and records added using the form are not deleted. The form cannot be recovered. 

   ![More menu on request form from request forms list](assets/more-menu-on-request-form-from-request-forms-list.png)

1. Click the left-pointing arrow to the left of **Request forms** in the header to close the request forms list.  

   <!--
   Not possible anymore: 
      The record type page opens. 
   1. (Optional and conditional) Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record type name in the header, then do one of the following: 
      
      1. Click **Update request form** to make any changes to the request form, then click a request form to open and edit it.
      1. Click **Copy link to request form**  to share the link to the form with others. 
   -->

1. (Optional) Go to the **Requests** area in Workfront and find the shared form to submit a request. For information, see [Submit Adobe Workfront Planning requests to create records](/help/quicksilver/planning/requests/submit-requests.md). 

<!--

This information is for unified intake process: 

<div class="preview">

#### Create a request form from the Requests area of Workfront

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon.png) in the upper-right corner of Adobe Workfront, or (if available), click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **Requests**.
1. In the upper-right corner of the screen, click **Request forms**.
1. (Conditional) If you are editing an existing request form, select it from the list, then continue to [Configure the form](#confgure-the-form).
1. If you are creating a new request form, in the upper-right corner of the screen, click **New request form**.

   The Create request form box opens

1. In the Create request form box, update the name of the request form. By default, the name of the form is **Untitled form**. 
1. In the Object types field, select the record type that the request form will be associated with. Record types are grouped into the workspace that they exist within.
1. (Optional) Add a **Description** for the request form. 

1. Click **Create**. 

   The request form for the selected record type opens in the Form tab.
1. Continue to [Set up details for the request form](#set-up-details-for-the-request-form).

</div>

-->

<!--
#### Set up Configuration details

>[!NOTE]
>
>This tab is available only in the Production environment.

On the Configuration tab, you can set the approval process and configure when a request created from this form will be marked as Completed.

1. Begin creating or editing a request form, as described in the section [Begin creating a request form](#begin-creating-a-request-form).
   
    The request form for the selected record type opens in the Form tab. 
1. (Optional) Set up any form details, as described in [Set up Form details](#set-up-form-details).    

1. (Optional) If you want to add approvers, click the **Configuration** tab, then add at least one user or team to the **Approvers** field to approve new requests for this record form. 

   ![Configuration tab](assets/configuration-tab.png)

   (******)-below bullet list is duplicated in the Add approval to a request form article(****)

   * You can add one or several approvers to a request form.
   * If at least one approver rejects the request, the request is rejected and the record is not created. The request remains in the Requests area of Workfront.
   * If you add more than one approver, and the Only one decision is required option is not enabled, all approvers must make a decision before a request is either approved or rejected.
   * If a team is set as an approver, only one decision is required from the team.

   For more information about adding approvals to request forms, see [Add approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md). 

1. (Conditional) If you want the record to be created after any one of the approvers has approved it, check the **Only one decision is required** checkbox.

1. Select whether you want a request created from this form to be marked complete when the requested object is created, or when the requested object is completed.
1. (Conditional) If you have selected for the request to be marked complete when the requested object is completed, select the field and value that indicate when the object is complete. For example, you could select the field Status and the value Complete to complete the request when the created object's status is set to Complete.
1. Continue to [Set up Automations details](#set-up-configuration-details) if you want to configure more details for the form, or go to [Complete request form creation](#complete-request-form-creation).

-->

<!--
 
<div class="preview">

#### Set up Automations

You can configure automations in Adobe Workfront Planning that, when activated, create objects in Workfront or records in Workfront Planning when triggered from a Planning record. 

For information on creating automations in other areas of Workfront Planning, see [Configure Adobe Workfront Planning automations](/help/quicksilver/planning/records/configure-automations-to-create-records.md).

1. On the automation's details page, update the following fields in the **Triggers** section: 

   * **Trigger**: Select the action that will trigger the automation. Currently, the only available trigger for request form automation is `When request object status equals pending creation`.

1. Update the following fields in the **Actions** section: 

   * **Actions**: Select the action that you want Workfront to perform when triggering the automation. This is a required field. 
   Currently, the only available Action for request form automation is `Create record`.

     >[!TIP]
     >
     >After you saved the automation, you can no longer change the action selected in this field.
1. Continue to  [Complete request form creation](#complete-request-form-creation).


</div>

-->




