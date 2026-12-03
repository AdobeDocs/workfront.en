---
title: Overview of Sharing Permissions in Adobe Workfront Planning
description: Not all users in the organization have the same access and permissions to use Adobe Workfront Planning. This article describes general information about sharing or removing permissions to an Adobe Workfront Planning workspace or view.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 698036a6-b3b4-44a9-91ee-63fdb6a646a1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/eF7kBTsursbrsXr8Lo6ql6U5JBLQDvi6nw4JDpRxClw'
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
<!--over time, this article should look like this one does: https://eperienceleague.adobe.com/docs/workfront/using/basics/grant-request-object-permissions/sharing-permissions-on-objects-overview.html?lang=en-->

<!--remove the Prod and Preview references when we release to Prod-->

# Overview of sharing permissions in Adobe Workfront Planning 


<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

You can share or remove permissions to an Adobe Workfront Planning workspace, record type, or view. 

You can also share Planning request forms. For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md). 

This article describes the permission levels for Workfront Planning workspaces, record types, records, fields, and views. 

## Objects you can share in Adobe Workfront Planning

You can manually share some Workfront Planning objects, while other objects inherit these permissions from other objects. 

You can manually share the following objects in Workfront Planning: 

* Workspaces

    * You can share workspaces inside your organization, with users, groups, teams, companies, and job roles.
    * When you share a workspace, all record types, records, and fields associated with the workspaces are also shared. 
    * When you share a workspace, views are not shared. Views are shared separately. 

    For more information, see [Share workspaces](/help/quicksilver/planning/access/share-workspaces.md)

* Record types

    * You can share record types inside your organization, with users, groups, teams, companies, and job roles.
    * The level of permissions granted for the workspace displays as Inherited permissions for the record type. 
    * You cannot share a record type with a higher permission level than the user has on the workspace. 

    For more information, see [Share record types](/help/quicksilver/planning/access/share-record-types.md). 

* Records
    
    * You can share records with people inside your organization, with users, groups, teams, companies, and job roles.
    * Users inherit permissions from the workspace and the record type by default. 
    * You cannot share a record with a higher or lower permission level than the user has on the record type. 

    For more information, see [Share records](/help/quicksilver/planning/access/share-records.md).

<!--
* Fields

    * In the Production environment, field permissions are inherited from record types. 

    * Field permissions grant access to field values, and not to field settings. 
    * You must have both permissions to a record and to a field to see the values of that field for a record. 

    <div class="preview">

    * In the Preview environment, consider the following: 

        * You can share fields inside your organization, with users, groups, teams, companies, and job roles. 
        * Access to a field comes from combining the following settings:

            * **Inherited permissions**: By default, a field inherits the same access someone has on the record type. You can turn off Inherited permissions and give users a lower access to the field than they have for the record type. 
            * The **Everyone with access to the record type can view** or **Only invited people can access** selection. You can either allow everyone with permissions to the workspace to view the field or give permissions only to individual entities. 
    
    For more information, see [Share fields](/help/quicksilver/planning/access/share-fields.md). 

    </div>
-->

* Views

    * You must give users, including System Administrators, permissions to access views separately from their permissions to accessing workspaces. 
    * When you share a view, all view elements are shared, including filters, grouping, sort, or Settings. 
    * When you share a view, the records visible in the view are not shared. Records must be shared by sharing workspaces.
    * You can share a view publicly, with people outside your organization when you generate a public link for a view. People accessing the record page from a public link can view all records and their fields, including connected records and fields.

    For more information, see [Share views](/help/quicksilver/planning/access/share-views.md).

   
## Considerations about sharing objects in Adobe Workfront Planning

* Your Adobe Workfront license type works in conjunction with your Workfront Planning permissions to give you access to view, contribute, or manage workspaces and their objects.

    For information about how license types affect permission levels for Workfront Planning, see [License type overview when using Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).
* System Administrators can manage all workspaces in the system, including the ones they did not create. 
* Other users, including System Administrators, can only access views they created or that have been shared with them. System Administrators can be given permissions only to Manage a view.

* When you share workspaces and record types with others, the permission level from the record type is automatically inherited to the records and fields associated with them by default. 

* You can share Planning objects in the following ways: 
    
    * Internally, you can share Workfront Planning objects with the following Workfront entities:

        * Users
        * Groups
        * Teams
        * Companies
        * Job roles

        You can share a Planning object with up to 100 entities per object. 

    * Internally, by sharing a link to a workspace or to a view with other Planning users. The following scenarios exist:

        * Users who receive the link to a workspace must be active users and log in to Workfront to access the workspace.
        * Users who receive an Internal sharing link for a view must be active users and log in to Workfront to access the view.
    * Externally, by sharing a Public sharing link to a view with external users that do not have a Workfront account. 

## Sharing permissions for Adobe Workfront Planning objects

The tables in the following sections illustrate the level of permissions that you can select when sharing a workspace or a view and what functionality each level allows.

>[!IMPORTANT]
>
>Not all users can have the permissions levels described below. Users' individual license determines which level of permissions they can receive for Workfront Planning objects. 
>
>Only Standard (or Plan) license users can have Contribute or Manage permissions to workspaces and Manage permissions to views.
> 
>Users with all other license types can have View permissions to workspaces and views. 
>
>For information, see [License type overview when using Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).


### Permissions to workspaces

You must give users permission to workspaces to allow them to have access to the following entities:

* Workspaces
* Record types
* Records
* Fields

The following are the levels of permissions for workspaces: 

|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Edit   | ✓      |            |       |
| Share  | ✓      |            |       |
| Delete | ✓      |            |       |
| View   | ✓      | ✓          | ✓     |


In addition to the permissions described in the table above, you can also change the owner of a workspace when sharing it. For information, see [Share workspaces](/help/quicksilver/planning/access/share-workspaces.md).


### Permissions to record types

<!--
 old access:
In the Production environment, Record Type permissions are always inherited when you grant permissions to the workspace.

The following are the levels of permissions for record types: 


|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |            |       |
| Delete | ✓      |            |       |
| Edit   | ✓      |            |       |
| View   | ✓      | ✓          | ✓     |

-->

Record Type permissions are always inherited when you grant permissions to the workspace.

You can remove the record type's inherited permissions received from the workspace. 

You can give users lower permissions on the record type than they have on the workspace. 

However, you can not do the following:

* Grant higher permissions for the record type than users have on the workspace.
* Give workspace managers lower permissions on a record type.
* Remove View permissions to the record type or the workspace by removing users from the record type permissions.  

The following scenarios exist: 

|   Workspace permissions     | Automatic inherited permissions for a Record Type |Possible Record Type permissions when Inherited permissions are turned off (granted manually)|
|--------|--------|-------------|
| Manage |   Manage    |   Manage, Remove permissions*           |
| Contribute |     Contribute |  Contribute, View, Remove permissions*        |
| View   |  View     |      View, Remove permissions*        |

>[!NOTE]
>
>When you remove permissions from a record type, users still retain View permissions to the workspace and all the record types, unless you remove their permissions from the workspace. 

### Permissions to records

Record permissions are inherited from the record type, when you grant permissions to the workspace and the record type, by default. 

<!--
In the Production environment, the following are the levels of permissions for records: 


|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |     ✓       |       |
| Delete | ✓      |     ✓       |       |
| Edit   | ✓      |    ✓        |       |
| View   | ✓      | ✓          | ✓     |
-->

The following are levels of permissions for records: 

|        | Manage |  View  |
|--------|--------|-------|
| Create | ✓      |       |
| Delete | ✓      |       |
| Edit   | ✓      |       |
| View   | ✓      | ✓     |

Record permissions are always inherited when you grant permissions to the workspace and the record type.

You can remove the record's inherited permissions received from the record type. Workspace managers and record creators retain Manage permissions to the record. 

You cannot give users lower or higher permissions on the record than they have on the record type. 

The following scenarios exist: 

|   Workspace and record type permissions     | Automatic inherited permissions for a Record |Possible Record permissions when Inherited permissions are turned off (granted manually)|
|--------|--------|-------------|
| Manage |   Manage    |   Manage, Remove permissions*           |
| Contribute |     Manage |  Manage, Remove permissions*        |
| View   |  View     |      View, Remove permissions*        |

>[!NOTE]
>
>*When you remove permissions from a record, users still retain View permissions to the workspace and the record type, unless you remove their permissions from the workspace. 

### Permissions to record fields

<!--

#### Permissions to record fields in the Production environment


Permissions to edit field settings are inherited from the record type, when you grant permissions to the workspace and the record type.

The following permissions refer to the fields settings and not to the values associated with each field. To edit field values you must have permissions to edit records. 

|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |            |       |
| Delete | ✓      |            |       |
| Edit   | ✓      |            |       |
| View   | ✓      | ✓          | ✓     |
-->

Permissions to field settings are inherited from the record type, when you grant permissions to the workspace and the record type.

The following permissions refer to the fields settings and not to the values associated with each field. 

|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |            |       |
| Delete | ✓      |            |       |
| Edit   | ✓      |            |       |
| View   | ✓      | ✓          | ✓     |


Permissions to field values are inherited from the record type and work in conjunction with permissions to the records. 

You can manage permissions to the values of individual fields and restrict fields that might contain confidential information. 

You can grant the following permissions to the field values by sharing a field: 

|        | Manage | View |
|--------|--------|------|
| Delete | ✓      |      |
| Edit   | ✓      |      |
| View   | ✓      | ✓    |

Users must have at least View permissions to the record type to access the fields. 

<div class="preview">

Additional access to Financial Data in a user's access level might be required to access currency-type fields. For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md). 

</div>

### Permissions to views

You must grant separate permissions to record views. Granting permissions to the workspace does not grant permissions to the record views in the workspace. 

You must give users permission to  views to allow them to have access to the following view elements:

* Filters
* Field visibility
* Sort
* Grouping
* Row height
* Settings

You can share views internally or publicly.

The following are the levels of permissions for views and view elements: 

|   Internal sharing     | Manage (Only invited people can access) | View (Only invited people can access)  |Everyone in the workspace can view*|
|--------|--------|-------|------------------------------|
| Edit   | ✓      |       |                            |
| Delete | ✓      |       |                            |
| Share  | ✓       |       |                           |
| View   | ✓      | ✓     | ✓                         |
| Apply  | ✓      | ✓     | ✓                          |

|   Public sharing      | View  |
|--------|-------|
| View   | ✓     |
| Apply  | ✓     |

>[!NOTE]
>
>*Users must have View or higher permissions to a workspace to gain this view access.
            

<!--
old view permissions, before sharing View permissions to a view through a workspace:
|        | Manage | View  |
|--------|--------|-------|
| Edit   | ✓      |       |                            
| Delete | ✓      |       |                            
| Share  | ✓       |       |                           
| View   | ✓      | ✓     |                         
| Apply  | ✓      | ✓     |


|        | Manage (Only invited people can access) | View (Only invited people can access)  |Everyone in the workspace can view*|
|--------|--------|-------|------------------------------|
| Edit   | ✓      |       |                            |
| Delete | ✓      |       |                            |
| Share  | ✓       |       |                           |
| View   | ✓      | ✓     | ✓                         |
| Access the view  | ✓      | ✓     | ✓                          |
| Apply temporary filters, groupings, sort  | ✓      | ✓     | ✓                          |
-->
