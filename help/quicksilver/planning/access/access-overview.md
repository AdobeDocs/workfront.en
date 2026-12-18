---
title: Adobe Workfront Planning Access Overview
description: Not all users in the organization have the same access and permissions to use Adobe Workfront Planning. This article describes the access and permissions that users could have to use the capabilities of Adobe Workfront Planning.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
exl-id: 99fac041-a235-4991-b826-d19944164bc9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/QuLxjUMlRgN0FvlDwR0JVQ-m-wV-z3C6sh30lJYRKfU'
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
# Adobe Workfront Planning access overview

<!--do not use the snippet for IMPORTANT , as it links to this article-->



<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning. Workfront Planning is either a standalone product, or an additionally purchased capability of Adobe Workfront.  
>
>
>This article contains general information about Workfront Planning when customers also purchase a Workfront or Workflow package. 
>
>For the complete list of articles that contain documentation for Workfront Planning, see [General information and article index for Adobe Workfront Planning](/help/quicksilver/planning/planning-information.md). 
>
>For information Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 

This article describes the access and settings that you need to use the capabilities of Workfront Planning. 

## Access requirements 

<!--do not collapse the access requirements below - this is the main article about Access overview-->

<!--*********ensure that the link ^^^^^^^^below^^^^^^^^ to Workfront Pricing and Packaging now also includes information about Workfront Planning. If not, talk with Lauren S.***************-->

You must have the following access to use Workfront Planning: 

<table style="table-layout:auto">
 <col>
 </col>
 <col>
 </col>
 <tbody>
   <tr>
   <tr>
   <td role="rowheader"><p>Adobe Workfront package</p></td>
   <td>
   <p>Any Workfront or Workflow package
   with any Workfront Planning package</p>
   <p><b>NOTE</b></p>
   <p>For access to connectable record types:</p>
   <ul><li><p>Any Workfront package and a Planning package</p></li>
   <li><p>Any Workflow and a Planning Prime and Ultimate package</p></li></ul>

   <p>For access to global record types:</p>
   <ul><li><p>Any Workfront package and a Planning Plus package</p></li>
   <li><p>Any Workflow package and a Planning Prime and Ultimate package</p></li></ul> </td></tr>
   <!--
   <tr>
   <td role="rowheader"><p>Adobe Workfront platform</p></td>
   <td>
   <p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p>
   <p><b>IMPORTANT</b></p>
   <p>Only users added to the Adobe Identity Management System (IMS) can be granted permissions and added to Planning fields.</p>
   <p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p>
   </td>
   </tr>
   -->
   <tr>
   <td role="rowheader"><p>Adobe Workfront license</p></td>
   <td>
   <ul><li><p>Any Workflow and any Planning license, to view Workfront Planning information</p></li>
   <li><p>A Workflow Standard and a Planning Standard, to create workspaces and views</p></li></ul>
    </td>
   </tr>
   <tr>
   <td role="rowheader"><p>Access level configurations</p></td>
   <td> <p>Any Workflow and any Planning License Type in the access level</p>  
   </td>
   </tr>
   <tr>
   <td role="rowheader"><p>Object permissions</p></td>
   <td>
   <ul>
   <li><p>View or higher permissions to workspaces, record types and views that you did not create to access them and their objects.</p></li>
   <li><p>Contribute or higher permissions to workspaces and record types that you did not create to edit them and create, edit, or delete record types.</p></li>
   <li><p>Manage permissions to records to edit, share, or delete them.</p>
   <li><p>Contribute or higher permissions to views that you did not create, to edit, delete, and share them</p>
   </li>
    <li><p>Planning Administrators can manage workspaces they did not create. </p></li>
    <li><p>Planning Administrators cannot access views they did not create. </p></li></ul>
   <p>For information about sharing permissions for Workfront Planning objects, see  
   <a href="/help/quicksilver/planning/access/sharing-permissions-overview.md">Overview of sharing permissions in Adobe Workfront Planning</a> 
   </td>
   </tr>
   <tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> 
   <p>In the Production environment:</p>
   <ul><li>Workflow Standard users and Administrators have the Planning areas enabled by default</li>
   <li><p> Users with a Workflow Light or Contributor license must be assigned a layout template that includes the Planning option in the Main Menu and the left panel of projects, portfolios, and programs</li></ul>

  <div class="preview">
  
  <p>In the Preview environment:</p>
   <ul><li>Planning Standard users and Administrators have the Planning areas enabled by default</li>
   <li><p> Users with a Planning Light or Contributor license must be assigned a layout template that includes the Planning option in the Main Menu and the left panel of projects, portfolios, and programs</li></ul>

   </div>
   </td>
  </tr>
 </tbody>
</table>

For more information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).  


## Workfront Planning access levels and licenses

You can assign a user a Planning Administrator license when you add them to the Adobe Admin Console as an Administrator. 

For information, see [Manage users in the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

You cannot modify the Planning Administrator access level in Workfront Planning. 

You can assign the following license types when you configure access levels in Workfront:

* Workflow license types
* Planning license types

Users must have both license types assigned to their access level to access Workfront Planning. 

You can assign the following Planning licenses to an Access Level:

* **Planning Standard**: Give users this access if they need to create and manage all Planning objects, without being an administrator.
* **Planning Contributor**: Give users this access if they need to contribute to records but don't need to create Planning objects.

  >[!TIP]
  >
  >The Planning Contributor license type is not available if your organization purchased unequal numbers of Workflow and Planning licenses. 
  

* **None**: When you assign this Planning license type, you are specifically removing all Planning access to the users assigned to this access level. 

  >[!IMPORTANT]
  >
  >* Planning licenses and Workflow licenses work together to give users access to Workfront. 
  >
  >* You can give a user different levels of access between Workflow and Planning but the Workflow license cannot be lower than the Planning license, if your company purchased matching quantities of Workflow and Planning licenses. 
  >
  >* For example, if the organization purchased matching quantities of Planning and Workflow licenses, you can give a user a Workflow Standard license and a Planning Contributor license, but you cannot give them a Workflow Contributor license and a Planning Standard license.
  >
  >* The Workflow license type cannot be blank if the user must access Workflow or Planning. 

For more information, see [License type overview when using Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).

## Configure access level

For information about configuring access in Workfront, see [Create and modify custom access levels](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

## Assign licenses to users

You can assign licenses to users when you assign them an  Access level while editing or creating them. 

For information, see [Edit a user's profile](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).

## Grant permissions

You can grant permissions to the following entities in Workfront Planning:

* Workspaces
* Record types
* Views
* Records

For more information, see [Overview of sharing permissions in Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md).

Your Adobe Workfront license type works with your Workfront Planning license type and Planning permissions to give you access to view, contribute, or manage Workfront Planning objects.

For information about how license types affect permission levels for Workfront Planning objects, see [License type overview when using Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).

## Share the Planning area using a layout template

<!--First, contact your account manager to obtain access to the current Workfront Planning program.--> 

The following scenarios exist: 

* In the Production environment:
    
    * Users with a Workflow Standard or System Administrator license have the Planning areas enabled by default in the following areas:

      * Main Menu
      * Left panel of projects, portfolios, or programs

    * For all other Workflow licensed-users, your Workfront administrator can add the Planning option to the following areas by modifying and assigning you to a layout template:

      * Main menu
      * Landing page
      * Left panel for projects, portfolios, and programs
      * Pins

<div class="preview">

* In the Preview environment, your Workflow license does not determine your access to Planning. Instead, the following users might have the following access to Planning, depending on their Planning license and their assigned layout templates:

  * All users' access to Planning is determined by their assigned layout template. If they have Planning areas included in their assigned layout template, they will access Planning, regardless of their Planning license. 
  * If users don't have a layout template assigned, then Workfront determines who has access to the Planning areas based on their Planning license: 

    * Users with a Planning Standard or System Administrator license have the Planning areas enabled by default in the following areas:

      * Main Menu
      * Left panel of projects, portfolios, or programs

    * All other Planning-licensed users don't have Planning access by default. They will need to be assigned to a layout template that includes access to the following areas: 

      * Main menu
      * Landing page
      * Left panel for projects, portfolios, and programs
      * Pins
  

</div>

To add or remove Workfront Planning areas from users of your Workfront instance: 

1. Log in to **Workfront** as a Workfront administrator.  

1. Go to **Main menu** > **Setup** > **Interface** > **Layout Templates** and open or create a layout template.
    
    For information about customizing a layout template, see [Create and manage layout templates](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).

1. Assign the layout template to the users that you want to have access to Workfront Planning. 

    For information, see [Assign users to a layout template](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md).

    All users assigned to the template can now access Workfront Planning in their Main Menu. 
    
    Users can start creating workspaces, records types, records, and fields.


