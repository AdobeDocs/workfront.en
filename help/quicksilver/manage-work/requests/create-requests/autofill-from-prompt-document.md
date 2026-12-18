---
title: Use Form Fill powered by AI to fill in a request using prompts or documents
content-type: reference
description: You can use AI to auto-fill request fields by entering a prompt or supplying a document.
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Use Form Fill powered by AI to fill in a request using prompts or documents

>[!IMPORTANT]
>
>To use this functionality, your organization must meet the requirements to use the Workfront AI Assistant. For details, see [Prerequisites to AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
>
>Beginning in September 2026, AI Assistant is transitioning to CX Enterprise Coworker, a conversational interface for getting work done. 
>
>Coworker is not currently available to organizations in health care, finance, or some other industries with sensitive data. 
>
>AI Assistant is available to these organizations, if they accepted the AI agreement before the launch of the CX Enterprise Coworker.
>
>AI Assistant will not be available after April 15, 2027. 
>
>For information on Coworker, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

AI Form Fill can help you auto-fill request fields based on a prompt you enter. It can also fill fields based on the following information you add to the prompt:

* An email
* Uploaded documents
* A link to a project, task or issue. 

You can approve or reject these suggestions before submitting the request.

This functionality is available when creating a request in the Workfront Requests area, for both Workfront and Workfront Planning requests. 

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront or Workflow package</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license</td> 
   <td> <p>Contributor or higher</p>
   <p>Request or higher</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Issues</p>  </td> 
  </tr> 
   <td role="rowheader">Object permissions</td> 
   <td><p>Access to add requests to a request queue</p> <p>View or higher permissions on the existing request</p> <p>For information on setting up a request queue, see <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Create a Request Queue</a>. </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md). 

+++

## Prerequisites

To use Form Fill powered by AI to fill in a request using a prompt or document, **all** of the following must apply:

* Your organization must have a Select, Prime, or Ultimate Workfront or Workflow package
* The following settings must have been enabled before the launch of CX Coworker in September 2026. The settings below are no longer available. If you want to enable them for your organization, contact your Workfront account representative: 
   * Your Workfront administrator must have signed the Adobe Gen AI agreement for your organization

      For more information on signing the agreement, see [Sign the Adobe Gen AI agreement](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md).
   * Your Workfront administrator must have enabled the AI Assistant in your organization's system settings

      For more information on enabling AI Assistant in system settings, see [Enable or disable AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md).

## Considerations when using Form Fill powered by AI

Consider the following when using Form Fill powered by AI

* AI Form Fill does not overwrite any fields that you have already filled in.
* Users do not receive suggestions of data that they do not otherwise have access to.
* Fields that depend on calculated data are not supported. For example, if Field A is a calculated field, and Field B's options are derived from Field A, Form Fill cannot automatically fill Field B.

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## Enable Form Fill powered by AI for your organization

>[!NOTE]
>
>Form Fill powered by AI is enabled at the organization level, and cannot be enabled or disabled for specific users or access levels.

For information, see [Configure system preferences](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md). 

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## Get suggestions from a text prompt

AI Form Fill  can suggest field values based on text such as emails. You paste in a text block, and Workfront processes the text to suggest field values based on the text.

For example, If the email includes "This is due on June 1," and the request form has a field for due date, AI Form Fill  would suggest June 1 for that field value.

When filling in a form, Workfront also checks previous requests for similar contexts. For example if the prompt mentions that the request is for a certain client, Workfront can locate and enter the billing address for that client automatically, based on previous requests.

You can paste in text to be applied to the entire form, or to a single section of the form.

To use suggestions based on a pasted text prompt:

1. Begin creating a request.

   For instructions, see [Create and submit requests](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. To apply the text prompt to the entire form, click the AI icon ![AI icon](assets/request-prompt-icon.png) under the form name.

   Or

   To apply the text prompt for a single section, click the AI icon ![AI icon](assets/request-prompt-icon.png) next to the section name.

1. Paste the text into the prompt box.
1. Click **Fill the form**.

   Workfront generates suggestions for the form.
1. For each field suggestion, select **Accept** or **Reject** for that field.

   ![Accept or reject suggestion](assets/accept-reject-suggestion.png)

   Or

   Select **Accept all** or **Reject all** at the top of the page to accept or reject all suggestions. 

   >[!NOTE]
   >
   >Any unreviewed suggestions will be automatically accepted when you submit the request.
1. Click **Submit** to submit the request.

### Text prompt examples

These examples show prompts for various ways that the AI can reference other projects.

#### Referencing a past customer campaign

>[!BEGINSHADEBOX]

Create a similar campaign request as we did for (client company)'s Q2 launch, but this time for their Automotive division. Keep the same deliverable set and audience profile.

>[!ENDSHADEBOX]

#### Building on an existing project

>[!BEGINSHADEBOX]

Use the same setup we had in the (project name) project kickoff last spring. I want to run a digital ad campaign targeting the same executive audience, but with updated dates for this quarter.

>[!ENDSHADEBOX]

#### Reusing a style from a past deliverable

>[!BEGINSHADEBOX]

Prepare a request similar to the (client company) summer promotion campaign we ran last year. Focus on social media assets, keep Spanish as the primary language, and adjust the budget to $75,000.

>[!ENDSHADEBOX]
   
#### Expanding on an older campaign type

>[!BEGINSHADEBOX]

Take the (campaign name) webinar series campaign from Q1 as a reference. I want the same registration workflow and assets, but this time the topic is 'AI in Financial Planning' and the audience is young professionals.

>[!ENDSHADEBOX]

#### Repeating a request for a different product

>[!BEGINSHADEBOX]

Set up a campaign request just like the (client company) rebranding project we handled, but replace with (new client company) as the client. Keep all deliverables aligned to corporate branding.

>[!ENDSHADEBOX]

#### Narrative style with implicit references

>[!BEGINSHADEBOX]
 
We're planning a campaign similar to the holiday social ads we ran last year. Budget should be about 50k, goal is lead generation, and deliverables should include Instagram and TikTok assets.

>[!ENDSHADEBOX]

   
## Get suggestions based on a document you upload

Form Fill powered by AI can fill in a request using prompts or can suggest field values based on a document you upload. 

This type of suggestion also checks previous requests for similar contexts. For example if the prompt mentions that the request is for a certain client, Workfront can locate and enter the billing address for that client automatically, based on previous requests.

### Document upload guardrails

#### Supported file types

The following file types are supported:

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### Supported file size

Each file can be up to 100 MB in size

#### Number of files

You can upload up to 50 files (pages, slides, or sheets).

>[!IMPORTANT]
>
>Documents are converted to a series of images, each of which is considered a separate file. 
>
>For example, you can upload one PowerPoint with 50 slides, or 5 Word documents that each have 10 pages.

#### Supported field types

Workfront field types affect whether a given field can be auto-filled.

<table>
<tr>
<td><b>Supported </b><br> Form Fill powered by AI can fill</td>
<td><b>Unsupported</b> <br>Form Fill powered by AI does not fill</td>
</tr>
<tr>
<td>
<ul>
<li>Single line text</li>
<li>Text area or paragraph</li>
<li>Date field</li>
<li>Checkbox</li>
<li>Radio buttons</li>
<li>Single and Multi Select dropdowns</li>
<li>External lookup</li>
<li>Internal lookup</li>
<li>Reference</li>
<li>Workfront Planning embedded fields</li>
</ul>
</td>
<td><li>Typeahead</li>
</ul>
</td>
</tr>
</table>

#### Other best practices

Consider the following when uploading a document to AI Form Fill:

* AI Form Fill is currently optimized for the Latin alphabet.
* We recommend using an 8 point or larger text size.
* AI Form Fill may have difficulty with images in the document, such as rotated or distorted images, graphs, and counting or using spatial reasons on objects in images.
* As always, we recommend checking results for accuracy before submitting the request.

### Upload a document to auto-fill a request

You can upload a document to be applied to the entire form, or to a single section of the form. 

1. Begin creating a request.

   For instructions, see [Create and submit requests](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. To apply the document to the entire form, click the AI icon ![AI icon](assets/request-prompt-icon.png) under the form name.

   Or

   To apply the document for a single section, click the AI icon ![AI icon](assets/request-prompt-icon.png) next to the section name.

1. Click **Upload files**, then select the file from your file manager.

   Or
   
   Drag the document from your file manager to the **Upload files to auto-fill request form** box.
1. Click **Fill the form** or **Fill the section**.

   Workfront generates suggestions for the form.
1. For each field suggestion, select **Accept** or **Reject** for that field.

   ![Accept or reject suggestion](assets/accept-reject-suggestion.png)

   Or

   Select **Accept all** or **Reject all** at the top of the page to accept or reject all suggestions. 

   >[!NOTE]
   >
   >Any unreviewed suggestions will be automatically accepted when you submit the request.
1. Click **Submit** to submit the request.

### Add a link to another object to auto-fill a request

You can add a link to an existing project, task or issue to your prompt to be applied to the entire form, or to a single section of the form. 

1. Go to a project, task, or issue whose information you would like included in a new request and copy the link of the object from the browser address line to your clipboard. 

   The project, task, or issue must be in the same instance of Workfront as your request. 

1. Begin creating a request.

   For instructions, see [Create and submit requests](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. To apply information from a linked object to the entire form, click the **AI icon** ![AI icon](assets/request-prompt-icon.png) under the form name.

   Or

   To apply the information from the linked object for a single section, click the **AI icon** ![AI icon](assets/request-prompt-icon.png) next to the section name.

1. Start adding your prompt, then paste the link you copied from the project, task, or issue in the prompt window. 
1. (Conditional) Click **Apply to form** or **Apply to section**.
1. Click **Fill the form** or **Fill the section**.

   Workfront generates suggestions for the form.
1. For each field suggestion, click the **Accept suggestion** or **Reject suggestion** icons for that field.

   ![Accept or reject suggestion](assets/accept-reject-suggestion.png)

   Or

   Select **Accept all** or **Reject all** at the top of the page to accept or reject all suggestions. 

   >[!NOTE]
   >
   >Any unreviewed suggestions will be automatically accepted when you submit the request.
1. Click **Submit** to submit the request.

## Troubleshooting

If you are not getting the expected suggestions, it may be due to one of the following:

* You must have at least one month of request data in the system before it can suggest field values from previous requests.
* You may not have followed the document upload guardrails when uploading a document to pull suggestions from. For more information, see [Document upload guardrails](#document-upload-guardrails) in this article.
* AI Form Fill can fill an external lookup field value. However, if the external lookup field has a dependency on a formula field, then the AI can't retrieve the field options accurately and will not fill that field value.


