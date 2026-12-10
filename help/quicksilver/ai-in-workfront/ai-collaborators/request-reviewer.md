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

<!--
becky check me: New article created from the Request Reviewer section of Configure prebuilt AI Collaborators. Please check:
1. The introduction, which comes from the description in that article.
2. The configure steps for the Production and Preview environments, which come from Configure AI Collaborators and Configure prebuilt AI Collaborators.
3. Whether the routing rule note (you can assign the Request Reviewer to a routing rule when the rule is created, but cannot assign it later) belongs in the Use section.
4. The Use section is a placeholder to be completed.
-->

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

<!--
becky check me: Added the credits prerequisite. Confirm the wording and that this collaborator uses CX Enterprise Coworker credits.
-->

* Your organization must have Adobe CX Coworker enabled. For more information, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* You must have sufficient CX Enterprise Coworker credits to perform the operations used by the Request Reviewer.

## Configure the Request Reviewer

### Configure the Request Reviewer in the Production environment

You configure the Request Reviewer when you configure a Work Agent.

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Select **Work agents** as the type of collaborator, then click **Continue**.
1. In the **Choose agent's origin** area, select **Adobe Native**, then select **Request Reviewer** from the list.

For the full steps, see [Configure a Work Agent in the Production environment](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront).

### Configure the Request Reviewer in the Preview environment

<div class="preview">

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. On the **Add Collaborator** page, under **Adobe Native Collaborators**, click **Request Reviewer**.

For the steps for the Details and Triggers areas, see [Configure a collaborator in the Preview environment](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

</div>

## Use the Request Reviewer

<!--
Steps to be added.
-->
