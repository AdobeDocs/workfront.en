---
title: Get Started with the Adobe Workfront Planning Designer
description: You can use the Adobe Planning Designer powered by AI to configure your workspaces and data structures with ease. The Planning Designer supports creating and configuring workspaces, defining fields and formulas, managing records, reviewing change history and building custom views. Whether used directly or through the AI Assistant or CX Enterprise Coworker, the Planning Designer provides a flexible, powerful environment for building and maintaining structured, connected information.
recommendations: noDisplay, noCatalog
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
exl-id: ba7a4b04-5faa-41b6-86d0-4d0ce946ad1e
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/YZRzcl8ymUo85jplCgKOx-qI83Gqa4CUI6saxfijtec'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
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
# Get started with the Adobe Workfront Planning Designer

<!--remove the Beta tags in the screen shots on this page when this is released to GA - maybe March 2, 2026-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

>[!IMPORTANT]
>
>The Planning Designer is currently available to all customers in Beta. 
>
>The information in this article refers to Adobe Workfront Planning, an additional capability from Adobe Workfront. 
>
>For a list of requirements to access Workfront Planning, see [Adobe Workfront Planning access overview](/help/quicksilver/planning/access/access-overview.md). 
> 
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

You can use the Adobe Planning Designer powered by AI to configure your workspaces and data structures with ease. 

With the Planning Designer, you can create and configure workspaces, define fields and formulas, manage records, review change history and build custom views. 

Whether used directly, or if you want to access its capabilities through the AI Assistant, or CX Enterprise Coworker, the Planning Designer in Workfront Planning provide a flexible, powerful environment for building and maintaining structured, connected information.

For information about Workfront Planning, see the following articles:

* [General information and article index for Adobe Workfront Planning](/help/quicksilver/planning/planning-information.md)
* [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md)
* [Adobe Workfront Planning access overview](/help/quicksilver/planning/access/access-overview.md)

For information about AI Assistant and Coworker in Planning, see the following articles:

* [Adobe Workfront Planning AI Assistant overview](/help/quicksilver/planning/general/planning-ai-assistant-overview.md)
* [Adobe Workfront Planning CX Enterprise Coworker overview](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)

>[!IMPORTANT]
>
>Beginning in September 2026, AI Assistant is transitioning to CX Enterprise Coworker, a conversational interface for getting work done. 
>
>AI Assistant will not be available after April 15, 2027. 
>For information on Coworker, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).


## Access requirements 

+++ Expand to view access requirements for the functionality in this article. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront packages</p></td> 
   <td> 
<p>Any Workfront or Workflow package with a Planning package</p>
<p>Any Planning when purchased as a standalone product</p>
   </td> </tr>
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td><p>Workflow Standard</p> 
   <p>Workfront Administrators must enable the Planning Designer for your organization</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Planning license</p></td> 
   <td><p>Planning Standard</p> 
   <p>Workfront Administrators must enable the Planning Designer for your organization</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  
   </td> 
  </tr>  

  <tr> 
   <td role="rowheader"><p>Additional requirements</p></td> 
   <td>   <p>A signed Beta agreement for the Planning Designer </p>  

<!--
take this line out when this is removed from beta
-->
   </td> 
  </tr> 
</tbody> 
</table> 

 For more information about Workfront access requirements, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Enable the Planning Designer for your organization

As a System Administrator, you can turn on the Planning Designer Beta for your organization. After this setting is turned on, everyone in your Workfront instance can view the Planning Designer's capabilities in their Planning area. 

1. Log in as a Workfront administrator. 
1. Click the **Main Menu** ![Main Menu icon](assets/main-menu-shell.png), then click **Setup**.
1. (Optional) Go to **System** > **Preferences** > **AI Preferences**.
1. (Optional) Turn on **Enable AI**. 
1. (Required) Turn on the **Opt in to AI Betas** setting, if it is not enabled. 
1. (Required) Turn on the **Planning Designer** setting, if it's not enabled. 

    >[!NOTE]
    >
    >Accepting the AI Agreement is not required for using the Planning Designer in beta.
    >
    >The **Opt in to AI Betas** and the **Planning Designer** options are turned on by default, but you must accept the Beta agreement to be able to use the Planning Designer. 

    ![Planning Designer setting in System Preferences](assets/ai-preferences-with-planning-designer-accepted-agreement.png).

1. (Conditional and mandatory) If you have not accepted the Beta Agreement, click **Review Beta Agreement** and read the agreement, then click **Accept**. 

1. Click **Save**.

    The Planning Designer capabilities to create or edit workspaces are now available for all users in your organization who can access Planning.

<!--

## Turn off the Planing Designer for your organization

After your Workfront administrator accepts the AI Assistant agreement, the Planning Designer is turned on for everyone in your organization, by default. 

To turn it off: 

1. Log in to Workfront as a System Administrator. 
1. Click **Main Menu** ![Main menu icon](assets/main-menu-shell.png) in the upper-left corner of the screen, then click **Setup**.
1. Click **System** >  in the left panel, then go to the **AI preferences** area.
1. Turn off the **Planning Onboarding** setting.
1. Click **Save**.

    This removes the Planning Designer for all users in the system.

-->

<!--

## Enroll in the Closed Beta program for the Planning Designer

Currently, you can request to participate in the Closed Beta program for the Planning Designer by sending us an email to sargism@adobe.com.

After we receive the email, our Engineering team will turn on the Planning Designer in your Workfront instance. 

>[!IMPORTANT]
>
>Your company must first accept the AI Assistant agreement before the Planning Designer is available in your system. 

-->

## Submit feedback about the Planning Designer

You can submit feedback about the Planning Designer during the beta program. 

1. Log in to Workfront, then click the **Main Menu** icon ![Lines main menu](assets/lines-main-menu.png) in the upper-left corner, then click **Planning**. 

    The **Planning** area opens. 

1. Click **Create with AI**. <!--update this tag name when they change it--> 

    The **Planning Designer** window opens.

1. Click **Submit feedback here** at the bottom of the page.
1. Add your feedback in the space provided, then click **Submit**.
    Your feedback is submitted to the Engineering and Product teams. 

## Considerations about the Planning Designer

* You do not need to enable AI agreement before you can access the Planning Designer. 

* You must sign the Beta agreement to access the Planning Designer.

<!--
Sargis and Ashot  said these are not required: 

* To use the Planning Designer, you first need to enable AI for your organization. The following must be in place for the AI features to be available to everyone in your organization:

    * Workfront must make the AI features available for your organization.

        For details, see [Prerequisites to AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
    * After Workfront makes the AI features available for your organization, the main Workfront administrator can access it. 

        For information, see [Configure basic information for your system](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md). 
    * The Workfront administrator must accept the Gen AI agreement, and then turn on AI and the Planning Designer for your organization. 

        For more information, see [Enable or disable AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md). 

-->

* Your Workfront Administrator must turn on the Planning Designer for your organization. After this, the Planning Designer is available for all users, by default.
* If your organization has signed an AI agreement, the actions performed by the Planning Designer can also be performed by the AI Assistant, when you use it in the Planning area.
* You can also use the CX Enterprise Coworker to access similar capabilities.
* The actions performed by the AI Assistant or Coworker in the Planning area or those performed by the Planning Designer are in the context of your Workfront Planning permissions and your Workfront access level.

    For information, see the following articles: 

    * [Overview of sharing permissions in Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md)
    * [License type overview when using Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md)

* Changes made by the AI Assistant, Coworker, or the Planning Designer on the user's behalf are tracked in the record's history panel. 

* Actions done by the Planning Designer are permanent and could be irreversible. For example, deleting a field cannot be reversed. Review all actions that are proposed by the Designer before accepting them.

    >[!IMPORTANT]
    >
    >When creating, updating, or deleting an object through the Planning Designer, the prompt will ask for confirmation only for the actions that are irreversible. For example, deleting a record type or a workspace is irreversible. Deleting a record is not. The Planning Designer will ask for confirmation only when trying to delete a record type or workspace. 

* When you create workspaces and record types using the Planning Designer, views and fields are also created automatically. 

## Functionality currently available for the Planning Designer

You can use either the Planning Designer, or the AI Assistant or Coworker, to perform any of the following actions: 

* Create and configure workspaces 

* Edit workspaces

* Create record types, including defining and adding global record types to workspaces

* Design fields or formula fields 

* Create, delete, duplicate, and restore records 

* Edit, update, append a field in a record 

* Link records to other records 

* Access record change history 

* Build custom views 

* Create records by importing a document

    For example, you can upload a picture of an org chart in your company, and the Planning Designer can create a workspace based on it.
    
    Creating objects from an imported document is available only in the Planning Designer, and not in the AI Assistant.

    >[!IMPORTANT]
    >
    >Although we support .XLSX file types, they cannot be used for large-scale record import through the Planning Designer.
    >If you need to import a substantial number of records at this time, we recommend that you do so by using the manual capabilities available in Planning.
    >
    >For more information, see [Create records by importing information from a CSV or Excel file](/help/quicksilver/planning/records/import-file-to-create-records.md).
    >For file type limitations, see the "Get suggestions based on a document you upload" section in the [Use Form Fill powered by AI to fill in a request using prompts or documents](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md). 


    <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

## Create or update objects using the Planning Designer

You can create or update objects in Workfront Planning either by using the Planning Designer, the AI Assistant or Coworker, unless otherwise specified. 

>[!TIP]
>
>We recommend that you search for an existent workspace before you start creating the same one. The Planning Designer might display an error message if a workspace already exists. 


1. Log in to Workfront, then click the **Main Menu** icon ![Lines main menu](assets/lines-main-menu.png) in the upper-left corner, then click **Planning**. 

    The **Planning** area opens. <!--update screen shot when they change the name of the button-->

    ![Create with AI button on the Workspaces page](assets/design-with-ai-button-on-workspaces-page.png)

1. Click **Create with AI** or click **Create workspace**, then use the prompt window at the top to indicate what kind of workspace you'd like to create. <!--update this when they change it to Generate with AI--> 

    The **Planning Designer** window opens. <!--remove the Beta tag here when this removes from Beta-->

    ![Planning Designer window](assets/planning-designer-window.png)

1. In the space provided, start typing prompts for the Planning Designer AI Assistant, then click Enter when you are done. 

    <!--add screen shot-->

    For example, you may type prompts similar to the ones below:

    * Create and configure a workspace with five record types to manage campaigns

    * Create marketing campaigns for every month of the current year

    * Add a campaign field for Status for the Marketing Design workspace

    * Delete all records in a Status of Stale

    * Update all Planning campaigns to a status of Active

    * Connect Campaigns to Personas in the Marketing Design workspace 

    * Display the change history for the "Valentine's Day" campaign 

    * Build a timeline view for campaigns in the Marketing Design workspace

    * Create records by importing a document. Creating records from an imported document is available only in the Planning Designer, and not in the AI Assistant. 

    <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->
    
1. After receiving a successful response, follow the links provided in the prompt area to create, update or review the object of your request. 

    When you agree to create your objects, your changes display to the right of the prompt area. 

    You can view workspaces, record types, fields, views and records in the preview area to the right of the prompt. 

    >[!TIP]
    >
    >Some objects are created immediately, without need for confirmation. 

1. (Optional) Type additional prompts to edit your objects further.
1. (Optional) Click the **Show or hide preview screen** icon ![Hide or show preview screen icon](assets/hide-show-preview-screen-in-planning-designer.png) to open or close the preview screen on the right.
1. Click the **Open workspace in new tab icon** ![Open workspace in new tab icon](assets/open-workspace-on-new-tab-icon.png) to open the workspace you're updating in a new tab. 
1. Click the **Close** icon **X** to close the Planning Designer and open the Workspaces area. 
1. (Optional) To edit a workspace, do one of the following:

    * Open the workspace and manually make changes to it. For information, see [Edit workspaces](/help/quicksilver/planning/architecture/edit-workspaces.md). 
    * Open the workspace and click **Edit with AI**. This opens the Planning Designer. Repeat the steps above to use AI and make further changes to the workspace.


