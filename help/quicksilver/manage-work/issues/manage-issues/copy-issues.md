---
product-area: projects
navigation-topic: manage-issues
title: Copy Issues
description: You can copy an issue or a request and save them on the same or another project. You can also copy an issue from a task to another project.
author: Alina
feature: Work Management
exl-id: a28adc22-825f-401e-9ed2-efddaa297b8d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/y-P-xACJrapngrLH55mHRu5Xv56xUs3oO0OkTwHSA9M
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Copy issues

<!--Audited: 08/2025-->

You can copy an issue or a request and save them on the same or another project. You can also copy an issue from a task to another project.

You can copy issues from the following objects:

* From a project to the same project (duplicate it on the same project)
* From a task to the same task (duplicate if on the same task)
* From a project to another project
* From a task to a project

>[!TIP]
>
>"Issues" and "requests" are used interchangeably in Workfront. You can record issues on both projects and tasks to indicate unforeseen work that needs to be addressed. You can also submit requests which are recorded as issues on a project designated as a Request Queue.

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront package</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license</td> 
   <td> 
   <ul><li><p>Contributor or higher</p> </li>
   <li><p>Light or higher license to copy an issue in the Issues section of a project</p></li></ul>
   Or
   <ul><li><p>Requestor or higher</p> </li>
   <li><p>Reviewer or higher license to copy an issue in the Issues section of a project</p></li></ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configuration</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are copying the issue to with the ability to Add Issues.</p></td> 
  </tr> 
 </tbody> 
</table>

For more detail about the information in this table, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Request or higher</p> <p>Review or higher license to copy an issue in the Issues section of a project.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level*</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> <p>Note: If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information about access to issues in your Access Level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-issues.md" class="MCXref xref">Grant access to issues</a>. For information on how a Workfront administrator can change your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are copying the issue to with the ability to Add Issues.</p> <p> For information about granting permissions to issues, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/share-an-issue.md" class="MCXref xref">Share an issue </a></p> <p>For information on requesting additional permissions, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Considerations when copying issues

### General considerations when copying issues

You have a chance to select to copy some items associated with the issue to the copied issue during the copying process. However, some items transfer to the new issue by default, while others do not, as described in the lists below. 

The following items are copied to the new issue, by default: 

* Primary Contact
* Custom forms. The information in the custom fields copies to the new issue only when you select Custom Data in the copying process. 
* Approvals
* Planned Start and Planned Completion Dates

The following objects are not copied to the new issue, by default: 

* Logged hours

### Considerations for issues associated with documents or request queues

Consider the following when copying issues that contain documents or are associated with a request queue:

* **When an issue is associated with a request queue:** When you copy an issue to another object and the issue is associated with a request queue, the copied issue is no longer associated with the original queue the first issue originated from.
* **When a document is attached to the issue:** When you copy an issue to another object and the issue has a document attached to it, the document and its versions also move to the new issue. Any proofs or approvals associated with the document do not move.
* **When an issue is linked to a document or a folder:** When you copy an issue which has documents or folders linked to a third party service like Google Drive, the links to the documents transfer to the copied issue. 
* **When you copy issues between projects with different storage types**: You can copy an issue from a legacy Workfront storage project to an Adobe cloud storage project. You can't copy an issue from an Adobe cloud storage project to a legacy Workfront storage project. Your Workfront instance might not have both types of document storage.

   For more information, see [Object portability](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [What's different on Adobe cloud storage](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* **When you copy an issue from a legacy Workfront storage project to an Adobe cloud storage project**:

   * Custom fields and assignments are copied.
   * Comments are copied when you select the Updates option. Document attachments on comments aren't copied.
   * Documents, file folders, proofs, and work approvals aren't copied.

   Workfront automatically renames the copied issue if its name doesn't follow Adobe cloud storage naming rules. For more information, see [Object naming rules](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) in [What's different on Adobe cloud storage](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Copy issues in a list

You can copy one or multiple issues from a list of issues or from an issue report.

1. Go to the project that contains the issue or issues that you want to copy.

   Or

   Go to an issue report. 

1. If you selected to go to a project, click **Issues** in the left panel. 
1. Select the issue or issues that you want to copy and click the **More menu** at the top of the issue list, then click **Copy to**.

   ![Copy issue in list](assets/copy-issue-in-list-nwe-350x169.png)

1. Continue with copying the issue, as described in the section [Copy a single issue](#copy-a-single-issue) starting with Step 2.

   <!--
    
   (NOTE: ensure step number stays accurate)
    
   -->

## Copy a single issue {#copy-a-single-issue}

You can copy one issue when viewing it.

1. Go to an issue that you want to copy, then click the **More** menu ![More menu](assets/more-icon.png) to the right of the issue name, then **Copy to**.

   ![Copy at issue level](assets/nwe-copy-at-issue-level-highlighted-350x580.png)

   The **Copy Issue** box displays.

   ![Copy issue box](assets/copy-issue-box-nwe-350x285.png)

1. In the **Select Destination Project** section, specify the name of the project where you want to copy the issues. The name of the current project displays by default.

   >[!TIP]
   >
   >Only 100 projects display in the list.

1. (Conditional) Click **request access** if you do not have access to copy issues to the project. 
1. (Conditional) Continue to copy the issue to the selected destination project without requesting access if you have access to add issues to one of the tasks on the destination project.

   ![Copy issue and request access](assets/copy-issue-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Similar messages display if the project selected is in pending approval, completed, or dead, when the Workfront administrator prevents adding issues to these projects. For more information, see [Configure system-wide project preferences](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. (Optional) In the **Options** section, deselect any of the items listed in the table below to remove them from the new issue. All options are selected by default.

   >[!NOTE]
   >
   >This impacts only the copied issues not the original issues.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Assignments</td> 
      <td>Removes users, job roles, or teams that are assigned to the issue.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Progress</td> 
      <td>Removes the percent complete, if any, of the issue.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documents</td> 
      <td><span style="line-height: 1.5;">Removes everything in the documents tab, including document versions, linked documents, and folders.</span> <br>By default, document proofs and approvals cannot be copied to another issue.
      <p>When you copy an issue from a legacy Workfront storage project to an Adobe cloud storage project, this option is deselected and unavailable.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Permissions</td> 
      <td>Removes the entities that the issue is shared with. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Updates</td> 
      <td>Removes comments from the Updates section of the issue.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Custom Data</td> 
      <td>Removes the information from the custom form on the issue, as well as the information on the custom forms associated with Documents attached to the issue, if those are also copied with the issue. The custom forms will remain attached to the issues and documents, but the information on the forms will not carry over to the new issue. </td> 
     </tr> 
    </tbody> 
   </table>

1. (Optional) In the **Select Task** section, select the task where you want to move the issue. 
1. Click **Copy issue** or **Copy issues** if you selected multiple issues in a list.

   The copied issues are added to the specified project.

 
