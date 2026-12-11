---
user-type: administrator
product-area: system-administration;setup
title: Request Reviewer
description: Learn how the Request Reviewer, a prebuilt AI Collaborator, checks requests for missing, unclear, or inconsistent information.
author: Becky
feature: System Setup and Administration
role: Admin
---
# Request Reviewer

<div class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers.</div>

The Request Reviewer is a prebuilt AI Collaborator that checks the details, custom forms, and attachments of requests for missing, unclear, or inconsistent information. It posts feedback, or makes changes with the user's approval.

For more information about prebuilt AI Collaborators, see [Configure prebuilt AI Collaborators](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] package</td> 
   <td><p>Select, Prime, or Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] license</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Access level configurations</td> 
   <td><p>You must be a [!UICONTROL System Administrator] or Group Administrator to configure the Request Reviewer.</p><p>No particular access level is required to use the Request Reviewer.</p></td> 
  </tr> 
  </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisites

* Your organization must have Adobe CX Coworker enabled. For more information, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* You must have sufficient CX Enterprise Coworker credits to perform the operations used by the Request Reviewer.

## Configure the Request Reviewer

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. On the **Add Collaborator** page, under **Adobe Native Collaborators**, click **Request Reviewer**.
1. In the **AI Collaborator Name** field, enter a name for the collaborator. This is the name that appears in the list of available assignees on a task.
1. In the **AI Collaborator description** field, enter a description of the collaborator's purpose or the actions it performs.
1. In the **Access Level** field, select an access level for this collaborator. This access level controls what the collaborator can do, in the same way an access level controls what a user can do.
1. (Optional) In the **Groups** field, select the groups that the collaborator will be associated with.

   >[!NOTE]
   >
   >If you are a group administrator, this field displays only groups that you are an administrator for. Group administrators must select at least one group.

1. In the **Triggers** area, review when the collaborator starts on the tasks or issues it is assigned to. By default, the collaborator starts when it is assigned and the work is ready to start. To change this, click the **Edit** icon and select a trigger. For more information, click **How these triggers work**.
1. Click **Save**.

   >[!NOTE]
   >
   >You do not need to provide external-platform credentials for the Request Reviewer. After you turn it on, it takes about 30 seconds to be provisioned. A spinner displays until the collaborator is ready.

For more information about the Add Collaborator page and the other types of collaborators, see [Configure a collaborator in the Preview environment](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Use the Request Reviewer

To have the Request Reviewer check a request:

1. Go to the request you want reviewed.
1. Assign the Request Reviewer to the request. For information about assigning a collaborator, see [Use Work Agents](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

   The Request Reviewer posts its results in the **Updates** area of the request. The results list information that is missing or doesn't match.
1. (Optional) Reply to the Request Reviewer's message in the **Updates** area.

   The Request Reviewer updates the request according to your reply.
