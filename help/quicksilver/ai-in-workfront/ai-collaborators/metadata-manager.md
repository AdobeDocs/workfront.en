---
user-type: administrator
product-area: system-administration;setup
title: Metadata Manager
description: Learn how the Metadata Manager, a prebuilt AI Collaborator, suggests searchable image metadata, then applies it after user approval.
author: Becky
feature: System Setup and Administration
role: Admin
---
# Metadata Manager

<div class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers.</div>

The Metadata Manager is a prebuilt AI Collaborator that helps marketing teams find, tag, and label documents while work is in progress instead of later in the process. It suggests searchable image metadata, then applies it after user approval.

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
   <td><p>You must be a [!UICONTROL System Administrator] or Group Administrator to configure the Metadata Manager.</p><p>No particular access level is required to use the Metadata Manager.</p></td> 
  </tr> 
  </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisites

* The Metadata Manager must be enabled by a Workfront administrator before it can be used.
* Your organization must use the new Documents experience. For more information, see [Adobe cloud storage overview](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Your organization must have Adobe CX Coworker enabled. For more information, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* You must have sufficient CX Enterprise Coworker credits to perform the operations used by the Metadata Manager.

## Configure the Metadata Manager

To turn on the Metadata Manager:

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. On the **Add Collaborator** page, in the **Ready to use** area, turn on the **Metadata Manager** toggle.

For more information about the Add Collaborator page, see [Configure a collaborator in the Preview environment](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Use the Metadata Manager

The Metadata Manager is available when you upload a document. Users must trigger it from the toolbar.

To generate metadata:

1. Go to the list of documents that contains the documents for which you want to generate metadata. 
1. Click to select each document for which you want to generate metadata.
1. In the blue bar near the bottom of the screen, click **Generate metadata**.

   Metadata is generated for the documents. The metadata manager attaches a custom form to the document, and adds an update to the document describing the metadata that was added.  

   In addition, a comment is posted to the Updates area of the parent object that the documents belong to. This update lists links to the affected documents, and tags the user that ran the metadata generation.

1. View the metadata posted in the update on the document.
   
1. To adjust or refine metadata, reply to the update posted on the document. The metadata manager will take action based on your reply.

