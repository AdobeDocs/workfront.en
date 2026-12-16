---
user-type: administrator
product-area: system-administration;setup
title: Production Specialist
description: Learn how the Production Specialist, a prebuilt AI Collaborator, resizes uploaded images to the specifications in the task's description.
author: Becky
feature: System Setup and Administration
role: Admin
---
# Production Specialist

<div class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers.</div>

The Production Specialist is a prebuilt AI Collaborator that produces images in every size you need, so designers don't have to resize them manually. It resizes uploaded images to the specifications in the task's description.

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
   <td><p>You must be a [!UICONTROL System Administrator] or Group Administrator to configure the Production Specialist.</p><p>No particular access level is required to use the Production Specialist.</p></td> 
  </tr> 
  </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisites

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* The Production Specialist must be enabled by a Workfront administrator before it can be used.
* Your organization must use the new Documents experience. For more information, see [Adobe cloud storage overview](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Your organization must have an Adobe Firefly entitlement and Adobe Firefly credits.
* Your organization must have Adobe CX Coworker enabled. For more information, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* You must have sufficient CX Enterprise Coworker credits to perform the operations used by the Production Specialist.

## Configure the Production Specialist

To turn on the Production Specialist:

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. On the **Add Collaborator** page, in the **Ready to use** area, turn on the **Production Specialist** toggle.

For more information about the Add Collaborator page, see [Configure a collaborator in the Preview environment](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Use the Production Specialist

To have the Production Specialist create resized versions of one or more images:

1. Create a task.
1. In the **Description** field of the task, enter the dimensions for each image and any other details the Production Specialist needs.
1. In the **Documents** area of the task, attach the image or images you want resized.
1. Do one of the following:

   * Assign the Production Specialist to the task. For information about assigning a collaborator to a task, see [Use Work Agents](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).
   * In the **Updates** area of the task, type **@**, select the Production Specialist, then submit the update.

   The Production Specialist takes 3-5 minutes to run, and posts its status in the Updates area.

1. (Conditional) If the Production Specialist requires more information, it posts in the Updates area. Reply to the post with the requested information.

   The Production Specialists lists out the planned changes to the images in the Updates area.

   The Production Specialist then creates resized versions of the attached image in the sizes listed in the task.
