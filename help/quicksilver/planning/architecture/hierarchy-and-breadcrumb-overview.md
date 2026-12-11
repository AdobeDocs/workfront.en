---
title: Hierarchy and Breadcrumb Overview
description: As a workspace manager, you can define flexible but structured hierarchies between connected record types and other object types in Adobe Workfront Planning. Hierarchies are connections between record types, or between record types and a Workfront project.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: de066d44-d214-47cc-8483-37c2623585ea
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/5fAVg3RVgnHdJraHxLwM-u4rrUwzou9wDzR6KUKW1xY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Hierarchy and breadcrumb overview

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

As a workspace manager, you can define flexible but structured hierarchies between connected record types and other object types in Adobe Workfront Planning. 

Hierarchies are connections between record types, or between record types and a Workfront project. 

For information about creating hierarchies, see [Create workspace hierarchies](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md). 

The following are benefits of using hierarchies in your workspaces: 

* To organize work in a way that reflects how your teams actually plan, operate, and deliver. 
* For users to understand where they are, how record types connect, and how strategy flows into execution by referring to a set of breadcrumbs that indicate their place in the system. 
* To offer a better navigation, and create clarity and continuity across all workflows. 
* To define flows that fit how your organization works, supporting both flexibility and consistency across all stages of work.

## Considerations when working with hierarchies

* You can create up to 5 hierarchies for one workspace.
* You can have up to 4 record and object types connected in one hierarchy. 
* Connections between record types transfer further to the connections between records of those types. You can view record connections in their breadcrumbs <!--<span class="preview">or the hierarchy map tab</span>-->. 
* You can connect only the following object types in a workspace hierarchy:
    * Record types that belong to the workspace you're building the hierarchies in. 
    * Workfront projects. Workfront projects cannot be added as parents of other record types. They are always the last object type in a hierarchy. 
* You cannot add the following object types in a hierarchy:
    * Record types from other workspaces, even when they are set as connectable or global record types. You can add global record types to hierarchies only when they have been added to the workspace you're building the hierarchy from. 
    * All other Workfront objects.
    * Adobe Experience Manager Assets or Content Fragments. 
* Hierarchies can include both Planning record types and Workfront projects at the same time.

    For example, you can have a Campaign record type with Planning Tactics and Workfront Projects as the children in the same workspace hierarchy. 
    
* If a connection between the selected record types already exists, the system reuses the existing connection.
* If no connection exists, Workfront will create one as part of the hierarchy setup.
* The **Create corresponding field on linked record type** setting must be turned on for the connected field for records and object types that you want to include in a hierarchy. 
* You cannot delete a record type if it is part of a hierarchy. 
* You cannot delete a connection field if the record type referenced in the field is part of a hierarchy. You must first remove the record type from the hierarchy or delete the hierarchy before you can delete the record type. 
* You can delete a lookup field from a connected record type. The information in the field cannot be recovered.
* The following are rules for hierarchy setup:
    * A record type can only have one parent record type in a given workspace. 
    
        For example, a Tactic record type cannot have both a Campaign and a Goal record type as a parent in the same workspace. 
    * A record type can be the parent in multiple hierarchies. 

        For example, you can have three different hierarchies in one workspace, and each of them can have Campaigns as their parent record type. 
    * A record can be connected to multiple parent records of the same type, when you connect one to many or many to many record types.
        
        For example, Tactic A can belong to both Campaign X and Campaign Y. 
    * A record type can connect to only one child record type at a time. A child record type can also be a parent for another record type.  
        
        For example, a Campaign record type can be the parent to only one other record type in the same hierarchy (Tactics), and Tactics can in turn be the parent of Programs which can be a parent to Projects.
    * A record type cannot be the parent in one hierarchy and the child in another hierarchy in the same workspace. 
    * Global record types may appear in multiple workspaces inside multiple hierarchies, after they are added to those workspaces. 
        
        For example, if a Campaign is a global record type and part of a hierarchy in Workspace 1, it can be added as an existing record type to Workspace 2 and can be part of a hierarchy there. But it cannot be part of a hierarchy in Workspace 2 only when designated as a global record type in Workspace 1, but not added to Workspace 2. 
    * When connected record types are part of hierarchies, you can connect one record from a child record type to up to 10 records from a parent record type.

        For example, if you create a hierarchy between Campaigns as the parent and Persona as the child record, you can connect the same persona to up to 10 campaigns. 
    * If your organization purchased an Adobe GenStudio for Performance Marketing package, the following scenarios exist:
    
        * You cannot connect to GenStudio record types from Planning record types. 
        * You can connect GenStudio record types in the GenStudio workspace. 
        * You can connect GenStudio Brands to GenStudio record types and Planning record types. 
        * You cannot include GenStudio Brands in a hierarchy. 

## Considerations when viewing breadcrumbs

When you create hierarchies between record types, they generate breadcrumbs for records that belong to those record types. 

For example, if you create a hierarchy and connect Campaigns with Tactics, then with Activities, when you navigate to a record of any of the types connected in the hierarchy, you can view where in the hierarchy the record is placed. If the record displays in multiple workspaces, you can view the paths in each workspace starting with the workspace name in the breadcrumb.

![Breadcrumb](assets/breadcrumbs-on-activities-planning-only.png)

<!--
<div class="preview">

In addition, you can view connections between records in the hierarchy map on the Connections tab of a record. For information, see [Manage the record page](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>

-->

Consider the following: 

* Breadcrumbs display in the preview area of a record, as well as in the records' details page. 
* If a record type is part of multiple hierarchies, you can switch between hierarchies from the record's breadcrumb on the record's page.
* If the record type in a hierarchy has multiple records, you can select records from the breadcrumb. 
* Breadcrumbs work across Workfront and Planning, if your company purchased both Workfront and Planning packages. 

    For example, when looking at a project which is connected to Planning campaigns and tactics, and also to Workfront portfolios and programs, you can switch between both the Planning and the Workfront object types from the breadcrumb. 

    For more information, see [Create workspace hierarchies](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md).
* When you edit a record, the changes are visible from all the workspaces and all hierarchies the record is part of.
