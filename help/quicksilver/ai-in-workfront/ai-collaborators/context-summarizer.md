---
user-type: administrator
product-area: system-administration;setup
title: Context Summarizer
description: Learn how the Context Summarizer, a prebuilt AI Collaborator, summarizes a Workfront Planning record and posts the summary as an update on its connected Workfront objects.
author: Becky
feature: System Setup and Administration
role: Admin
---
# Context Summarizer

<div class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers.</div>

The Context Summarizer is a prebuilt AI Collaborator that summarizes a Workfront Planning record and posts the summary as an update on its connected Workfront objects. Each time you summarize the Planning record, the connected object receives an update about the changes. This keeps brief information flowing downstream so that context doesn't become lost between Workfront Planning and Workfront.

For more information about prebuilt AI Collaborators, see [Configure prebuilt AI Collaborators](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] package</td> 
   <td><p>Any Workflow package and any Planning package</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] license</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Access level configurations</td> 
   <td><p>You must be a [!UICONTROL System Administrator] or Group Administrator to enable the Context Summarizer.</p></td> 
  </tr> 
  </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisites

* The Context Summarizer must be enabled before it can be used.

   For instructions, see [Connect records](/help/quicksilver/planning/records/connect-records.md)
* A Workfront object must be connected to a Workfront Planning record before the Context Summarizer can update that object with changes to the record.
* Your organization must have Adobe CX Coworker enabled. For more information, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* You must have sufficient CX Enterprise Coworker credits to perform the operations used by the Context Summarizer.

## Enable the Context Summarizer

To turn on the Context Summarizer:

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. On the **Add Collaborator** page, in the **Ready to use** area, turn on the **Context Summarizer** toggle.

For more information about the Add Collaborator page, see [Configure a collaborator in the Preview environment](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Use the Context Summarizer

{{step1-to-planning}}

1. Click the workspace whose records you want to connect. 

    The workspace opens and the record types display as cards.
1. Click the card of a record type to open the record type page. 
1. Click the checkbox next to the record you want to summarize. 
1. Click **Summarize updates** in the blue bar at the bottom of the screen.

The summary, including any changes since the last summary, appear in the Workfront object's Updates area.
