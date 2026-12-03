---
title: Cross-workspace Record Type Overview
description: You can enable record types to be global or connectable. Global record types can be added to multiple workspaces from a central or primary workspace in Adobe Workfront Planning, whereas connectable record types can be connected to from other workspaces than their own.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: aeedd871-dcd3-4fb3-bfc5-99db3e7c9296
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/G0zsfMcj1dSM-QN3lPprt8rPSoG1Wli4lWqDzMiG3c4'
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
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
---
# Cross-workspace record type overview

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>


{{planning-important-intro}}

You can enable cross-workspace capabilities for a record type in Adobe Workfront Planning. A cross-workspace record type can be referenced or accessible from more than one workspace. 

>[!IMPORTANT]
>
>Your organization must purchase the following packages to be able to enable cross-workspace capabilities for record types:
>
>To configure connectable record types:
>
>
>* Any Workfront package and any Planning package
>
>   Or
>
>* Any Workflow and a Planning Prime or Ultimate package
>
>To configure global record types:
>
>* Any Workfront package and a Planning Plus package
>     
>   Or
>
>* Any Workflow and a Planning Prime or Ultimate package
>
>For more information about what is included in each Workfront Planning package, contact your Workfront account representative. 
>For information, see [Adobe Workfront Planning access overview](/help/quicksilver/planning/access/access-overview.md). 

The following are cross-workspace capabilities of record types:

* **Global record types**: Users can add global record types to other workspaces they manage.

* **Connectable record types**: Users can connect to this record type from other workspaces. 

This article gives you an overview of cross-workspace record types. For information about defining a record type's cross-workspace capabilities, see [Configure cross-workspace capabilities for record types](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md). 

## Overview of global record types

Global record types can be added to multiple workspaces from a central or primary workspace in Workfront Planning. 

When implementing Workfront Planning for a multi-team organization with common workflows, you might need to define a cohesive structure and metadata for key record types (like Campaigns or Deliverables) that can be added to each team's workspaces to capture and manage their work. 

You might also need each team's work to roll up to a central level. 

In such a workflow, you can ensure that teams capture their work consistently while unlocking cross-team visibility, without the need to add everything to one workspace, or everyone in the organization to every workspace. You can use global record types to achieve this. 

To use global record types, do the following: 

1. From a workspace you manage, configure a record type to be global. 

    A workspace manager can give permissions to users with a Standard license, or teams, groups, roles, and companies to add a chosen record type to a workspaces they manage.

    The original record type will exist in its original workspace but will be made visible in other workspaces. 

    For information, see [Configure cross-workspace capabilities for record types](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md). 
1. Add a record type to a secondary workspace from an existing one that has been configured as a global record type.

    The record type will exist in the following workspaces: 

    * Its original workspace where it was designated as a global record type.
    * A secondary workspace. 

    For information, see [Add existing record types from another workspace](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).

    The following sections describe considerations about global record types and how they function in either their original or secondary workspaces. 

### Considerations about the global record types in their original Primary workspace

The record type configured to be global has the following properties:

* All its information (appearance, original fields) can only be edited in the original workspace. 

* You can perform the following actions on the global record type from its original workspace:

    * Edit it 
        
        Editing a global record type includes editing its appearance, cross-workspace capabilities, and all the fields created in the original workspace.
    * Share it

        Sharing a record type adds users to the workspace and also shares the records with those users. 
    * Delete it

        You can delete a global record type from its original workspace only after you delete all the instances of if from all the secondary workspaces where it was added. 

        For more information, see [Delete record types](/help/quicksilver/planning/architecture/delete-record-types.md).
    * Make it connectable from other workspaces
    * Create and manage request forms
    * Create and manage automations
    * Create and manage business rules

* The following records display in the Primary workspace of a global record type:

    * Records added from the global record type in the Primary workspace
    * Records added from global record types in the secondary workspaces where they were added 
        
        The records that you add from a secondary workspace roll up and display in the primary workspace. All members of the original primary workspace gain View permissions to them and the records are visible to them only from the Primary workspace, even when they do not have permissions to the secondary workspace.
* The following scenarios exist for the kind of permissions you have to the records displayed in the primary workspace, depending on where they were added from: 

    * You have the same permissions to the records created in the Primary workspace as you have to the workspace and to the original global record type. 
    * You have the same permissions to the records created in a secondary workspace as you have to the secondary workspace and to the global record type in that space. 

    <!--
    Removed this as this was too confusing: 
    * When the original global record type is added to multiple secondary workspaces, users gain the following visibility to the records added to the global record types: 
        * Members of the original workspace automatically gain View permissions to all records added from any workspace, even if they are  not members of those workspaces. They can view these records in the following workspaces, only if they are a member of these following workspaces: 
            * The primary workspace
            * The secondary workspace where the records were added. Secondary workspace members can view only records from workspaces where they are a member.
    -->

* The record types connected to a global record type will become available for connection from the workspaces where this record type is added. 
        
    For example, if you have a Campaign global record type that has a connection with a Regions record type, and you add the Campaign record type to a secondary workspace, Regions will become cross-workspace connectable from the secondary workspace. The secondary workspace members can now create campaigns and link them to regions.

* Fields created for a global record type from the original workspace are visible from all workspaces where the record type is added. 

    You can add up to 500 fields to a record type in the primary workspace. 

    You can edit field settings only from the original workspace. 
    
    The settings of the fields created in the original workspace are read-only in the secondary workspaces for all members, regardless of their permissions on the secondary workspace. 
    
    Secondary workspace managers cannot modify the field settings for fields configured in the original workspace. Only the workspace managers of the original workspace can modify field settings in the original workspace.  

    <span class="preview">Fields created for the global record types in their secondary workspaces are not visible in the primary workspace.</span>

### Considerations about global record types in a secondary workspace

* Secondary workspace contributors gain Contribute permission to the global record type in their team's workspace. They can add and manage records in it from the secondary workspace.

* Secondary workspace viewers gain View permission to the global record type in their team's workspace. They cannot add and manage records in it.  

* Secondary workspace managers can perform the following additional actions on the record type added from a global record type in a secondary workspace:

    * Delete it. 

        Deleting the record type from a secondary workspace only removes it from the secondary workspace. The records added to it from the secondary workspace are also deleted from the secondary space. The records added in the secondary space remain in the primary workspace. This does not delete the record type from its original workspace or from any other secondary workspaces where it has been added. 

        For more information, see [Delete record types](/help/quicksilver/planning/architecture/delete-record-types.md).

    * Share it
    
        By sharing a global record type in a secondary workspace, the following also occur:

        * Users are added to the workspace with View permissions.
        * Users receive the same permissions to all the records of the global record type in the secondary workspace.
    * Share the record types's views. 

        You cannot share a view publicly from a global record type in a secondary workspace. You can only share views internally from a secondary workspace. You can share a view internally and publicly for a global record type in its original workspace. 
        
        For information, see [Share views](/help/quicksilver/planning/access/share-views.md).

    <div class="preview">

    * Create and manage business rules

        Business rules added to a record type in the secondary workspace apply only to records in this workspace. 

    </div>

    <div class="preview">
    
    * Add new fields

        The fields exist only in the secondary workspace and they are not visible in any other workspace. 

        You can add up to 100 local fields to a record type in the secondary workspace. 

        A view shared from the secondary workspace will not be accessible in any other workspace if it contains fields created in those workspaces. 
        
        Only fields created in the primary workspace are visible in other workspaces. 
    
    </div>


        
<!--
These two capabilities will come later - and edit some of the bullets below after these capabilities are released:
 
* Add request forms to it
* Add automations to it
-->

* No user can perform the following actions on a global record type in a secondary workspace:

    * Edit it

        You cannot edit its appearance, cross-workspace capabilities, or the fields added from the original workspace. 
    * Create and manage automations
    * Create and manage request forms
       
        You can create records for a secondary record type using a request form from the secondary record type page or by specifically indicating which workspace the record should be saved to when filling out a request form created for the primary global record type and updating the Workspace field. 
        For information, see [Submit Adobe Workfront Planning requests to create records](/help/quicksilver/planning/requests/submit-requests.md).
       

* Records added in a secondary workspace are visible from the following workspaces, when you have View or higher permissions to these workspaces: 

    * The secondary place where they were added
    * The global record type's original primary workspace
    
* The following scenarios exist for accessing records that were created in secondary workspaces: 

    * If you have Manage permissions on the original workspace, and no permissions on a secondary workspaces, you can view records added from the secondary workspaces in the original workspace, but you cannot manage them from the original workspace. 
    * If you have Manage permissions on the original and the secondary workspaces, you can manage the records from both the global record type's original workspace and from the secondary workspace where they were added. 
    <!--
    not anymore: * You can view the records in additional secondary workspaces where the global record type is added only if you have View permissions to those workspaces
    -->
* You cannot publicly share views from a global record type in a secondary workspace. 

### Access to the connections of a global record type

* Record types connected to the global record type in the original workspace become visible from other workspaces where the global record type is added and they are available for connections from the secondary workspaces where the global record type is added. 

<div class="preview">

* When two connected global record types are added to a secondary workspace, you can turn off cross-workspace connectivity and still link records locally. 

    Each secondary record type displays only its own records for both record types and can connect them to each other. Records from the global workspace and other secondary workspaces are no longer shown.

</div> 

### API access of a global record type

When adding records to a global record type from a secondary workspace using the Workfront Planning API, the system checks if the user has access to create records in the original workspace of the global record type. 

The following cases exist: 

* If the user has access, the record is created in the global record types's original workspace. 

* If the user doesn't have access, the user gets an error that they don't have access to the global record type's original workspace and they need to provide the workspace ID where they have access to create records.

## Overview of connectable record types

You can connect to a record type that has been defined as connectable from any workspace that you manage.  

Your teams might need their records linked to record types from other workspaces or view information captured on records that belong to records in other workspaces. You can achieve this configuration by designating a record type as connectable.  

To use connectable record types, do the following: 

1. Configure a record type to be connectable in a specific workspace. 

    A workspace manager can select what workspaces a designated record type is available to connect to. 

    The original record type will exist in its original workspace and it can be accessible to connect to from another workspace. 

    >[!TIP]
    >
    >Only System Administrators can designate a record type to be connectable from all workspaces in the system. All other workspace managers can designate specific workspaces from which to connect to the record type.
    >
    >For information, see [Configure cross-workspace capabilities for record types](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md). 
1. Connect to a record type designated as connectable from another workspace you manage. 

    For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md).
