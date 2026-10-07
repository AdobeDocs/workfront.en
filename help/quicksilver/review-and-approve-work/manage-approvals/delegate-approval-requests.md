---
product-area: projects
navigation-topic: approvals
title: Delegate approval request
description: Delegating approval requests allows you to assign another user to approve your requests for a period of time, for example, if you will be out of the office on vacation.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 01b76dd5-98cb-4f0d-97ff-7e665f843a9c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NaHz1Kof1NTCYBST3qhAy-K8BQZKvqOoI1VCEyA2yXM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Delegate approval request

{{highlighted-preview}}

You can temporarily delegate the work you are assigned to while you are out of the office. You can delegate task and issue assignments, or you can delegate approval requests. This article describes how to delegate approval requests. For information about delegating task and issue assignments, see [Delegate tasks and issues](../../manage-work/delegate-work/how-to-delegate-work.md).

You can delegate the following types of approvals, regardless of how&nbsp;the approval was assigned to you (whether assigned directly to you, to a team you are a member of, or to your job role):

* Project approvals
* Task approvals
* Issue approvals
* <span class="preview">Document approvals</span>

You cannot delegate timesheet, document, or proof approvals. <span class="preview">In the Preview environment, you can now delegate document approvals. </span>

>[!NOTE]
>
>To ensure that no inconsistencies occur with the dates that you schedule for your approvals to be delegated, we recommend that your user profile's time zone matches that of your schedule. For more information, see the following articles: 
>
>* [Create a schedule](../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md) 
>* [Edit a user's profile](../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md) 
>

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
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td>
   <p>Contribute or higher</p>
   <p>Review or higher</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Understand user access for delegated approvals

During the designated approval period, the user to whom you delegate an approval request has the following abilities:

* Can approve or reject existing approval requests where no decision has been made
* Can approve and reject&nbsp;new approval requests that are received during a specified time period
* Is granted View access to objects that are awaiting approval

  >[!NOTE]
  >
  >&nbsp;The Adobe Workfront administrator can restrict users from accessing certain object types.&nbsp;When a user does not have access to an object type and an approval of that type is delegated to the user, the user does not have View access to the object. However, the user can still approve or reject approval requests from the **Home** page, as described in [Approving work](../../review-and-approve-work/manage-approvals/approving-work.md).  
  >For example, User A belongs to Group A. The Workfront administrator has restricted the access rights of Group A so that users in this group cannot view tasks within Workfront. If a task approval request is delegated to User A, User A cannot view the task that the approval is associated with. However, User A can approve or reject the approval request from the Home page.

  For information about how the Workfront administrator can restrict access to object types within Setup, see&nbsp; [Create or modify custom access levels](../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).&nbsp;

After the approval delegation stops or is canceled, the user designated as the approver:

* No longer has access to&nbsp;approve work for items that require approval
* Continues to have View access to work items  
  Users who have been granted View access&nbsp;to objects via an approval delegation retain that View access even after the approval delegation stops or is recalled. To remove View access to any objects that the user had access to during the time that approvals were being delegated, you must go to the object and remove access rights directly from the object.

<div class="preview">

## Understand user access for delegated document approvals in Preview

During the delegation period, the user who you delegate to can do the following for your document approvals:

* Approve, reject, or mark complete existing requests that no one has acted on yet.
* Approve, reject, or mark complete new requests that you receive during the delegation period.
* Get View access to the documents that are awaiting your approval.
* Take action from the My Approvals widget, the document details page, or the summary panel.

The user who you delegate to can take only the actions available to your role. For example, if you're a reviewer on a document, they can mark the review complete, but they can't approve or reject the document.

When the user who you delegate to makes a decision, it counts as your decision. It doesn't add a separate decision to the approval stage. You can still view and make decisions on your delegated document approvals. After one of you makes a decision, the request no longer needs action from the other.

In the approval workflow and the document's system activity, delegated decisions show both names. This shows who made the decision on your behalf.

After the delegation stops, the user who you delegated to can no longer make decisions on your document approvals. This includes reviews they already have open. They keep View access to the documents that they received access to through the delegation. To remove this access, remove it from the document directly.

</div>

## Delegate your approvals to another user {#delegate-your-approvals-to-another-user}

You can delegate the following types of approvals, regardless of how&nbsp;the approval was assigned to you (whether assigned directly to you, to a team you are a member of, or to your job role):

* Project approvals
* Task approvals
* Issue approvals
* <span class="preview">Document approvals</span>

You cannot delegate timesheet, document, or proof approvals. <span class="preview">In the Preview environment, you can now delegate document approvals.</span>

Consider the following when delegating approvals:

* When you delegate approvals, all your approvals are delegated. You cannot delegate individual approval requests.
* You can delegate approvals to only one user; you cannot delegate approvals to multiple users at the same time.  
  All approvals for all projects, tasks, issues, and <span class="preview">documents</span> are delegated to the user who you designate. 
* A maximum of 5 users can delegate approvals to the same user at the same time. In other words, a single user cannot be designated as a temporary approver for more than 5 users at the same time.
* Activity regarding approvals displays on the Updates > System activity tab. Both the user delegating the approval and the user to whom approvals are being delegated receive an email notification regarding approval activity. 
* <span class="preview">If the user who you delegate to also delegates their approvals to someone else, that person can't act on your document approvals.</span>

### Delegate approvals from the Home area


To delegate approvals to another user:

1. Click the **[!UICONTROL Main Menu]** ![Main Menu icon](assets/main-menu-icon.png) in the upper-right corner, then click **[!UICONTROL Home]**.
1. (Conditional) Click **Customize** to add the **My Approvals** widget.
1. Go to the My Approvals widget, then click **Delegate My Approvals**.

   >[!NOTE]
   >
   >Workfront administrators can disable approval delegations from the setup area. If approval delegations are disabled, you will not see the Delegate approvals button. 

   ![Delegate approvals in home](assets/delegate-approvals-home.png)

1. Specify the following information in the Delegate My Approvals section:

   * **Name**: Begin typing the name of the user who you want to delegate approvals to, then click the name when it appears in the drop-down menu.
   * **Start date**: Select the date for approvals to begin being forwarded. Forwarding begins at 12:00 A.M. on the date that you select.  
     The Start Date must be the current date or a future date.
   * **End date**: Do one of the following:
      * Select the date for approvals to stop being forwarded. Forwarding ends at 11:59 P.M. on the date that you select.
      * Select **No end date** to configure Workfront to delegate approvals indefinitely.

1. Click **Save**.

### Delegate approvals from your user profile

1. Click the **Main Menu** icon > **your name** > **Time Off** in the left panel. 
1. Click **Delegate approvals**.

   >[!NOTE]
   >
   >Workfront administrators can disable approval delegations from the setup area. If approval delegations are disabled, you will not see the Delegate approvals button.
   
1. Specify the following information in the Delegate My Approvals section:

   * **Name**: Begin typing the name of the user who you want to delegate approvals to, then click the name when it appears in the drop-down menu.
   * **Start date**: Select the date for approvals to begin being forwarded. Forwarding begins at 12:00 A.M. on the date that you select.  
     The Start Date must be the current date or a future date.
   * **End date**: Do one of the following:
      * Select the date for approvals to stop being forwarded. Forwarding ends at 11:59 P.M. on the date that you select.
      * Select **No end date** to configure Workfront to delegate approvals indefinitely.

## Update or stop an approval delegation {#update-or-stop-an-approval-delegation}

1. Click the **[!UICONTROL Main Menu]** ![Main Menu icon](assets/main-menu-icon.png) in the upper-right corner, then click **[!UICONTROL Home]**.
1. (Conditional) Click **Customize** to add the **My Approvals** widget.

1. Go to the My Approvals widget, then click **Edit delegation**.
   ![Edit delegations](assets/edit-delegations.png)
<!--
   Or

   If your system or group administrator enabled task and issue delegation, click **Edit delegation**, then click **Delegate approvals**.
   -->

1. (Conditional) Do either of the following:

   * To update the existing approval delegation: Change the information displayed, then click **Save**.
   
   * To stop the existing delegation: Click **Stop delegation**, then click **Stop delegation** to confirm.

## View delegated approvals {#view-delegated-approvals}

You can view only the following types of approval delegations in the My Approvals widget:

* Project approvals
* Task approvals
* Issue approvals
* <span class="preview">Document approvals</span>

To view delegated approvals:

1. Click the **[!UICONTROL Main Menu]** ![Main Menu icon](assets/main-menu-icon.png) in the upper-right corner, then click **[!UICONTROL Home]**.
1. (Conditional) Click **Customize** to add the **My Approvals** widget.
1. In the **My Approvals** widget, click the **Filter** drop-down menu, then click **Delegated Approvals**.  
   All approvals delegated to you display in the list. <span class="preview">Delegated document approvals show the name of the user who delegated them to you.</span>
