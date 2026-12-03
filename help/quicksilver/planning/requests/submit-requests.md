---
title: Submit Adobe Workfront Planning requests
description: After someone shares a link to a request form with you from a record type page in Adobe Workfront Planning, you can add a request to create records for the record type associated with the request form.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 635045c5-17e6-483e-912b-4e9617571137
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/-ksnbkmFi7s42lp3Fnb6uVaO3JCseU48W9VSacVY-GI'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Submit Adobe Workfront Planning requests to create records

<!--update title when there will be more functionality added to the Planning requests, besides creating records-->


<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

After a workspace manager builds a request form for a record type in Adobe Workfront Planning, you can use the form to submit requests that will create records for the record type associated with the form. 

You can submit a Workfront Planning request from the following areas: 

* From the Requests area of Workfront or from the My Requests widget in Home. 
* From a direct link to the request form that was shared. 
* From the record type page, when you add a new record by submitting a request. For information, see [Create records](/help/quicksilver/planning/records/create-records.md). 

This article describes how you can submit a request to add new records to a record type from the Requests area of Workfront, or from a shared link.

Workspace managers can create request forms which you can use, as user or an external person, to submit requests to Planning record types. The requests create records for the record type associated with the request form. 

For information about how a workspace manager can create a request form and associate it with a record type, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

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
<p>Any Workfront or Workflow with a Planning package</p> 
Or
<p>Any Workfront Planning when purchased as a standalone product</p> 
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
   <td>   <p>View or higher permissions to a workspace and record type, if you are a Workfront user</p>  </td> 
  </tr>  
</tbody> 
</table> 

For more information about Workfront access requirements, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisites

The following must be in place before you can submit a request to a Workfront Planning request form: 

* The following must exist in Workfront Planning:

   * A workspace
   * A record type
   * A request form associated with a record type. 
   
      For information, see [Create a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
   
* The request form must be shared in a way you can access it. The following scenarios exist: 

   * Internally, the form must be shared with users who have View or higher permissions to the workspace. 

      Workfront users can either access the form from a link or find the request form in the Requests area of Workfront. 

   * Externally, by sharing a link to the record form with external people that do not have a Workfront account. 
   
      Workfront users can also access the link shared with external people. 

* If shared with a link, the link to the form must not be expired.

## Considerations about submitting requests to Workfront Planning

* You can edit a submitted request only before a record is created from it. After the record is created, you can no longer edit the submitted request.
* Each submitted request creates a record for the record type associated with the form you use, if the form is not associated with an approval, or if the approval has been granted by all approvers.
* Records created by submitting request forms are identical to records added through any other method in Workfront Planning. 

   For information, see [Create records](/help/quicksilver/planning/records/create-records.md).
* Records created by submitting request forms are connected to the original request. This connection cannot be removed. 
* You can view both the records created and the requests used to create them in the following areas: 
   * Requests area in Workfront.
   * In a connected field of a record type page in Workfront Planning when you add the request as a connected record. 
   * In a connected field of a record's Details area in Workfront Planning when you add the request as a connected record. 

   >[!TIP]
   >
   >You can view the request's name in the Subject field in the Requests area of Workfront or the Original request connection field in Workfront Planning. 

* Submitted Planning requests are visible only in the new requesting experience. You cannot see Planning requests in the legacy request experience. 
   
   For information, see [Create and submit requests](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md). 
* There are limitations in how certain field types display in a request form, or the request details page after a form is submitted. 

   For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

* When you submit a request form to create records from a global record type, the new records are saved either in the primary or the secondary record type, depending on where you submit them from.

   <!--
   Depending on which environment you use to submit requests and create records,
   -->
   The following scenarios exist when you submit forms for request forms associated with global record types: 

   * When you submit a request form from a secondary global record type's page, the record displays in the secondary record type page. Users will also see the new record on the primary record type's page, if they have access to view the secondary workspace. 
   * When you submit a request form from the primary record type page or using any other method described in this article, the records display in the primary record type page.
   * If the **Workspace** field is available in the request form and the user manually chooses a specific workspace to add the record to, the record is saved in that space, regardless of whether the form was selected from the primary or the secondary record type pages.
  
  <!--
   * In the Production environment:
        * If you submit a request form associated with a global record type using any method described in this article, the records display in the primary record type's page. 
   -->

   For more information, see [Cross-workspace record type overview](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md). 

* You can share a request with others after it's been submitted. 

   For information, see [Share Planning requests](/help/quicksilver/planning/requests/share-requests.md).


<!--
Not sure how to change the request status, but dev also said: Changing the names of the statuses might lead to some inconsistency between unified-approvals-service and intake-approvals-flow.
-->

## Submit a request to Workfront Planning in the Requests area of Workfront

{{step1-to-requests}}

1. Turn on the **Use new experience** setting, in the upper-right corner of he screen. 
   Turning this setting on makes the Workfront Planning request forms available in the **Requests** area of Workfront.

   >[!TIP]
   >
   >
   >To be able to submit Workfront Planning requests in this area, you must meet the following conditions: 
   >
   >* Your company has purchased a Workfront Planning license.   
   >
   >* You have access to view at least one workspace. 

1. Click inside the **What request do you want to submit?** conversation box to open a list of request forms

   Or

   <span class="preview">In the Preview environment, click **Request** inside the conversation box. </span>
1. Select a request form from the list, or begin typing the request form name, then select it when it appears in the list.

   A window opens with the request form name at the top.

   >[!TIP]
   >
   >Workfront request queues contain the name of the queue and the name of the form in the list of requests. Planning requests forms display only the form name in he list of requests. 

1. Update the **Subject** field. This is the request name. This is a required field.
1. Update the **Name** field. This is the name of the future record. 

   >[!TIP]
   >
   >The **Name** field is unique to your organization and it might display a different label in your Workfront instance. The field is the primary field of the record. 

1. Update the remaining fields in the request form. Fields with a red asterisk are required. 

   >[!TIP]
   >
   >The values for dependent connected record fields are limited by the dependency rules between the records. For more information, see [Manage dependent connections](/help/quicksilver/planning/architecture/manage-dependent-connections.md). 
   >
   ><span class="preview">When there is a conflict in the selected values of a dependent field on the request form, you must resolve the conflict before you can save the form.</span>
   
1. (Optional and conditional) Click **Fill form** to attach a file and have AI fill out the form for you with information inside the file. <!--Workfront fills in the fields on the form based on information from previous requests.-->

      >[!TIP]
      >
      >* Your organization must allow **AI Form Fill** in the System Preferences area, to be able to use the Fill form capability. 
      >
      >     For instructions, see [Use Form Fill powered by AI to fill in a request using prompts or documents](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
      >
      >* <span class="preview">If the workspace manager added a default prompt to the request form, AI fills the form with information based on the rules established in the default prompt. 
      >
      >     For more information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md). 



1. (Conditional) If your organization allows **AI Form Fill**, you can upload documents as prompts. AI uses these documents to fill in the form, and you can accept or reject the AI suggestions before you submit the request.


   For instructions, see [Use Form Fill powered by AI to fill in a request using prompts or documents](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
1. Click **Submit**.
    
   The request form closes and you return to the **Requests** area. 

   Your form is submitted and the following things occur:

   * If the request form was not associated with an approval, the request is added to the Requests list in the Workfront Requests area and My Requests widget in Home, and a new record is added to the record type associated with the form.

      The following fields display request and record information in the Requests area and the My Requests widget in Home:

      * **Subject**: The name of the original request as added in the Requests area. You cannot hide or remove the **Subject** field from the request list. The name has a link that opens the request page in Planning. 
      * **Created object**: The name of the record that was created from the request as it displays in Planning. The Created object name has a link that opens the record created from the request.
      * **Object type**: The name of the workspace and record type where there records was created from the request in Planning. 
      * **Status**: The status of the request object. For more information about request statuses, see [View submitted requests](/help/quicksilver/manage-work/requests/create-requests/locate-submitted-requests.md).
      * **Request form**: The name of the request form associated with the record type in Planning. 
      * **Created object status**: The status of the created record.
   
   * If the request form was associated with an approval, the request is added to the Requests list in the Workfront Requests area and My Requests widget with a status of **Pending review**. A new record is added to the record type page only after the approvers have approved it.
   
      For information, see [Add an approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

   * You can add the **Original request** connection field to a record type in Planning to display the name of the original request that created a record. For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md). 
   * The request is visible only to the owner, approver, and the people who have at least View permissions to the workspace. Workfront administrators can view all requests submitted to any workspace in the system. 
   * You receive an in-app and an email notification that the request has either been submitted successfully or has been sent for review.
   * If the request form was associated with an approval, the approvers receive an in-app and an email notification to review and approve the request.

      There is a link to the request in the email confirmation or approval notification.

1. (Optional) Click **View your request** in the confirmation message or the name of the request in the list to open the request, or click the **X** icon to close the confirmation.
1. (Optional) To manage the way the information displays in the requests list, update the following view elements for the list: 

   * View
   * Filter
   * Columns
   * Grouping
   * Format cells
   * Row height

   For information, see [Use enhanced lists](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md). 

1. Click the name of a request in the list. 

      The request details page opens. 
   
      ![Request page with comment](assets/new-request-page-with-comment.png)
    
1. (Optional) Enter a comment in the **Comments** area.
1. (Optional and conditional) If the request is waiting approval and you opened the request, either click the **More** icon ![More menu](assets/more-menu.png) to the right of the request name then click **Edit** or double-click fields in the request to edit them.

   >[!NOTE]
   >
   >
   >* Editing a request is possible only when a record has not been created yet and the request is awaiting approval. 
   >* Some fields are read-only and you cannot edit them. 
   >* You can no longer edit a request after a record has been created from it. 
   >* <span class="preview">When there is a conflict in the selected values of a dependent field on the request, you must resolve the conflict before you can save the request.</span>
   
1. (Optional) After editing the request, click **Submit changes**.
1. (Conditional) If the request form is not associated with an approval, or if the request has been approved, click the name of the request, then click the name of the record in the **Created object** field. 

   The record's page opens in Workfront Planning. 

   >[!TIP]
   >
   >* If the record's primary field was not updated in the request form, the name of the record in the Record field of the request displays as **Untitled**. 
   >
   >* If the request form is associated with an approval, the approval must be granted before you can access the record from the request page. The record is not created until the approval is granted. 
   >  For information about approving requests, see [Approve a request in Adobe Workfront Planning](/help/quicksilver/planning/requests/approve-request.md). 

1. (Optional) Click the name of the **Record type**. 

   The record type page opens in Workfront Planning. 

<!-- 
Moved from line 223, just after the "For information, see [Use enhanced lists]..." This is due to rendering bug.
Removing this as this is covered at a higher level in the Use enhanced lists article: 
1. (Optional) From the requests list, do any of the following:
   * Click **Filters** and start adding conditions for what requests you want to view in the Requests list. 
      ![Editing filters in the Requests area](assets/filters-editing-box-in-requests-planning-tab.png)
      You can filter by the following fields:  
      * **Workspace**: The workspace the request form is associated with.
      * **Object type**: The record type the request form is associated with.
      * **Entry date**: The date when the request was submitted.
      * **Request form**: The name of the request form used to submit the request.
      * **Status**: The status of the request.
      * **Entered by**: The name of the user who added the request. If the request was added by someone outside of Workfront, the **Entered by** field shows `N/A`.
      You can have multiple filters joined by either **And** or **Or**.
      The request list is filtered automatically, as you add the filter conditions.  
   * Click **Columns** to open the **Fields visibility and order** box, then hide, show, or rearrange the columns in the request list. 
      >[!TIP]
      >
      >You cannot add any more columns. 
      ![Columns editing box in Requests area](assets/columns-editing-box-in-requests-planning-tab.png)
   * Click the **+** icon in the upper-right corner of the request list to open the **Column manager** and add or remove columns in the requests list. 
-->

## Submit a Planning request from a record type page

You can submit a request when you add new records from a record type page. 

{{step1-to-planning}}

1. Click the card for a workspace, then the card for a record type where you have access to create records.
1. From any view on the record type page, click New record, then click **Submit a request**.

   >[!TIP]
   >
   >Request forms must be created and published before the **Submit a request** option is added to the **New record** capability.

1. Click **Continue**. 

1. (Conditional) If the record type has more than one request form, click the request form you want to use in the **New request** box.

   The request form opens. 
1. Start entering all the information in all the available fields

   Or click **Fill form** to have AI fill out the form for you. Workfront fills in the fields on the form based on information from previous requests. 

      >[!TIP]
      >
      >If your organization allows **AI Form Fill** in the System Preferences area, you can upload documents as prompts. AI uses these documents to fill in the form, and you can accept or reject the AI suggestions before you submit the request.
      >
      >For instructions, see [Use Form Fill powered by AI to fill in a request using prompts or documents](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).


1. Click **Submit request**.

   The request is submitted. 
   
1. (Optional) Click one of the following:

   * **Submit another request** to open a new form. 
   * **View your request** to open your new request. 
   * The **X** icon in the upper-right corner of the box to return to the record type page. 

   If there is no approval associated with your request, a record has been added to the record type you selected in Step 2. <!--accurate??--> 


## Submit a request to Workfront Planning from a shared link to a request form

Information in this section applies only for people who submit a request from a shared link and who might not have a Workfront account. 

External people cannot access Workfront internal areas, like **Requests** or **Home**. 

1. Go to the link shared with you from a Workfront Planning record type. 

1. Update the fields available in the form. Fields with an asterisk are required. 

   >[!TIP]
   >
   >   If the **Subject** field is available, it will not be visible in Workfront Planning, after the request is submitted. 
   >
   >We recommend that you update as many fields in your request as possible to make the new record identifiable when it is added to the record type in Workfront Planning.

1. Click **Submit**.

   Your form is submitted and you get a confirmation. 

   If the form is associated with an approval, it must be approved before it will create a record. 

1. (Optional) Click **Submit another request** to add another request using the same shared link. 

   * If the request form was not associated with an approval, the request is added to the Requests list in the Workfront Requests area and My Requests widget in Home, and a new record is added to the record type associated with the form. This is available only when you log in to Workfront.
   
   * If the request form was associated with an approval, the request is added to the Requests list in the Workfront Requests area and My Requests widget with a status of Pending Review. A new record is added to the record type page only after all the approvers have approved it. This is available only when you log in to Workfront.
   
      For information, see [Add an approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

      >[!IMPORTANT]
      >
      >You can view only the requests submitted by you or anyone else to the workspaces that you have at least permissions to View. Workfront administrators can view all requests submitted to any workspace in the system.    
   
   * You receive an in-app and an email notification that the request has either been submitted successfully or has been sent for review.
   * If the request form was associated with an approval, the approvers receive an in-app and an email notification to review and approve the request. 
   
      After the request was approved and the record was created, the Approved by and Approved date fields display information about the approval on the record.

1. (Optional) Click **View your request** to open the request in Workfront.

   Or

   Click [Submit another request](https://pulsar.devtest.workfront-dev.com/intake/6740a1ff44bf3a5600cf4481/request) to open the request form and add a new request.

   The request details page opens. 

   ![Request page with comment](assets/new-request-page-with-comment.png)

1. (Optional) Enter a comment in the **Comments** area.
1. (Conditional) If the request form is not associated with an approval, or if the request has been approved, click the name of the request, then click the name of the record in the **Created object** field. 

   The record's page opens in Workfront Planning. 

   >[!TIP]
   >
   >* If the record name was not added to the request form, the name of the record in the Record field of the request displays as **Untitled**. 
   >
   >* If the request form is associated with an approval, the approval must be granted before you can access the record from the request page. 

1. (Optional) Click the name of the **Object type**. 

   The record type page opens in Workfront Planning. 

## Create a request by copying an existing request

You can copy a request in the requests list in Workfront, then edit the details and submit it as a new request.

This is available only in the new requesting experience.

Copying an existing Planning request and submitting it as a new one is similar to copying an existing Workfront request. 

For more information, see [Copy and submit requests](/help/quicksilver/manage-work/requests/create-requests/copy-and-submit-requests.md).

## Create drafts and requests from existing drafts

You can create a draft of a request, then return to the draft and submit it as a request later.

This is available only in the new requesting experience. Creating drafts and requests from existing drafts in Workfront Planning is identical to creating them from Adobe Workfront. 

For more information, see [Create requests from drafts](/help/quicksilver/manage-work/requests/create-requests/create-requests-from-drafts.md).

## Delete drafts or submitted requests

You can delete submitted requests or their drafts when you use the new requests experience.

When you delete a Planning request, the following things occur:

* The request cannot be recovered. 
* The record created from the request is not deleted. 
* Deleted drafts cannot be recovered. There are no records associated with drafts.

Deleting Planning requests from a list is similar to deleting Workfront requests. 

For information, see [Delete a submitted request or request draft](/help/quicksilver/manage-work/requests/create-requests/delete-request-draft.md). 

To delete a Planning request after opening the request:

1. Open a Planning request by clicking its name in the Requests list. 
1. Click the **More** icon ![More menu](assets/more-menu.png) to the right of the request name then click **Delete**. 
1. Click **Delete** in the **Permanently delete** box to confirm.

   The request is deleted and cannot be recovered. 





  

