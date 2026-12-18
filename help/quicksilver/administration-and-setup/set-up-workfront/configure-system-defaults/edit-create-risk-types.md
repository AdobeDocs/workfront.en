---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: Edit and Create Risk Types
description: You can add risks to a project in the planning phase to identify potential obstacles prior to the approval of any work. Risks are possible events that could prevent completion of the project on time or within budget.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: f929806f-9087-4b64-be4b-70bbceaaeab0
TQID: 'https://experienceleague.adobe.com/KwUrEyHt6dqTcmP3JrTObsfvkcjP9q7O6-msiBuZVP4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Edit and create risk types

<!--Audited: 03/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->

<!--remove preview and production references-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

Adobe Workfront has a number of default risk types that you can associate with projects in the planning phase to identify potential obstacles prior to the approval of any work. 

Risks are possible events that could prevent completion of the project on time or within budget.

In addition to the default risk types, you can add new risk type to reflect the needs in your organization. 

You can associate risk types with project risks to identify what kind of risk a project might encounter. 

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] package</td> 
   <td><p>Any</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] license</td> 
   <td><p>[!UICONTROL Standard]</p>
       <p>[!UICONTROL Plan]</p></td>
  </tr> 
  <tr> 
   <td>Access level configurations</td> 
   <td>[!UICONTROL System Administrator]</td> 
  </tr> 
 </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Risk types

Risk types are labels you can use for your risks to categorize them for reporting purposes. 

As a [!DNL Workfront] administrator, you can create [!UICONTROL Risk Types] in the [!UICONTROL **Setup**] area. 

After setting up risk types, they are universal to your system. 

All project owners can use the same risk types for their projects.

## Edit and create risk types

Some risk types are already in [!DNL Workfront], by default. 


You can do the following to enhance the number of risk types in your Workfront instance: 

* [Edit existing risk types](#edit-existing-risk-types)
* [Create risk types](#create-risk-types)

### Edit existing risk types {#edit-existing-risk-types}

{{step-1-to-setup}}

1. Click **[!UICONTROL Risk Types]**.
1. Select the risk type you want to edit.
1. Click the **[!UICONTROL Edit]** icon on the blue bar at the bottom of the list.

   The [!UICONTROL **Edit Risk Type**] box opens.

   ![Edit risk type box](assets/edit-risk-type-box.png)

   >[!TIP]
   >
   >You can edit risk type information inline, when you double-click the Name or Description of a risk type in a list of risk types.

1. (Optional) Change the name and the description of the risk type.

   There is a character limit of 50 characters for the **[!UICONTROL Name]** and the **[!UICONTROL Description]** fields.

1. Click **[!UICONTROL Save Changes].**

1. (Optional) To delete a risk type, select it in the list, then click the [!UICONTROL **Delete**] icon, then click [!UICONTROL **Yes, Delete It**]. The risk type is deleted and cannot be recovered. 

1. (Optional) To export a list of risk types, click  [!UICONTROL **Export**]. You can export to the following file types:

  * Excel (xlsx)
  * CSV
  
    <!--
      * PDF
      * Excel
      * Tab Delimited
    -->
      

    <!--
    PM confirmed that these lists should be the same: https://workfront.slack.com/archives/C05DPT67BD3/p1788465805975249?thread_ts=1788436678.273019&cid=C05DPT67BD3 
      <div class="preview">
      * In the Preview environment: 
        * CSV
        * XLSX 
      </div>
    -->

  <!--
  >[!TIP]
  >
  >In the Production environment, you can first select a limited number of risk types, and then export them for a smaller list.
  ><span class="preview">This capability has been removed from the Preview environment.</span> 
-->

<!--
not sure if this should be logged as a bug because it's not working with the new Gtable list in Preview??
-->

### Create risk types {#create-risk-types}

You can create risk types, in addition to the default ones.

{{step-1-to-setup}}

1. Click **[!UICONTROL Risk Types]**.

1. Click **[!UICONTROL New risk type]** to open the [!UICONTROL **New Risk Type**] box

   Or

   Click [!UICONTROL **New row**] at the bottom of the risk type list to add risk types inline.

   ![New risk type box](assets/new-risk-type-box.png)

1. (Conditional) If you opened the **New Risk Type** box, add a **[!UICONTROL Name]** (required) and a **[!UICONTROL Description]** (optional) for the risk type. 

   There is a character limit of 50 characters for the **[!UICONTROL Name]** and the **[!UICONTROL Description]** fields.

1. Click **[!UICONTROL Create Risk Type]**, 

   Or, if you used in-line edit to add your risk type, click **[!UICONTROL Enter]** when you are done.

   >[!TIP]
   >
   >To edit a custom risk type, see the section [[!UICONTROL Edit existing] risk types](#edit-existing-risk-types) in this article.

## Attach risks with risk types on projects

You can use risks types to label risks added to your projects. 

For more information on how to add risks to projects, see [Create and edit risks on projects](../../../manage-work/projects/define-a-business-case/create-edit-risks-on-projects.md).
