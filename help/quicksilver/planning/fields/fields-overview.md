---
title: Workfront Planning Fields Overview
description: You can add new fields in Adobe Workfront Planning that reflect your organization's lifecycle. Fields are attributes of record types.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: a1ad5ada-5010-4dec-934e-a49a3e28aa5f
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/jiru3zJiLp4ucCSjSRkDC-9OFRYvFVtqKz6-uPFNHOc'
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
# Workfront Planning fields overview

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->


{{planning-important-intro}}

You can add new fields in Adobe Workfront Planning that reflect your organization's lifecycle. Fields are attributes of record types. 


## Considerations about Adobe Workfront Planning fields

* You can create fields only from the table view of a record type page. Fields display as columns in the table view. All fields associated with a record type also display in the record page. 

    For information about managing table columns (or record fields), see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md).

    For information about managing fields, also see the following articles: 

    * [Edit field settings](/help/quicksilver/planning/fields/edit-fields.md)
    * [Delete fields](/help/quicksilver/planning/fields/delete-fields.md)

* Field names are unique for a record type. 

<!--
<div class="preview">

* Field names have the following restrictions: 

    * They cannot contain brackets, parentheses, colons, braces.
    * They cannot contain formula expressions. For information, see [Formula fields](/help/quicksilver/planning/fields/formula-fields.md).

</div>
-->

* The fields associated with a record type are available to be associated with all the records of that type. <!--will this change and will the fields be available for other record types, too?! Also, the next bullet might need to change too if this one changes -->

* Fields associated with a record type cannot be added to another record type. <!-- this will change when they open the Field library tab when creating a field-->

* Fields added to a global record type are automatically added to a secondary workspace where that record type was previously imported. 

<div class="preview">

* Fields added to the secondary workspace of a record type exist only in the secondary workspace. They are not added to the global record type's primary workspace.

</div>

* You can create fields manually or automatically in the following ways:

    * Manually:

        * When you add columns in the table view of a record type page. The columns of the table are the fields associated with the record type. They are the same fields that display on a record's page. 
        
            You cannot create fields from the record's page.  

        * When you connect record types. You can create linked record fields when you add a new connection between two record types, or a record type and an object types from other applications. 

           For more information about connecting record types, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md).  

        * When you import existing fields from Workfront. 
            
            For information, see [Import fields from Adobe Workfront](/help/quicksilver/planning/fields/import-fields-from-workfront.md).


    * Automatically: 

        * When you create a record type:

            * Name
            * Description
            * Start Date
            * End Date
            * Status. The default values for record statuses are:
                * Development
                * Planned
                * Active
                * Completed
                * On Hold

            You can add more values or rename the existing ones. 

        * When you create a workspace from a template. 
        
            For information, see [Create workspaces](/help/quicksilver/planning/architecture/create-workspaces.md). 

        * When you import record types using an Excel or CSV file. 
        
           For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).

* Workfront Planning fields are not accessible from Workfront. 

* Workfront objects' fields are accessible from Workfront Planning only when you connect record types with Workfront object types and add linked or lookup fields from Workfront objects. For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md).  

* You can view and update the settings for the fields that you or any other user created, if you have Manage permissions to the workspace and record type that the field belongs to. 

* You can have up to 500 fields for one record type.

* Field names can have up to 250 characters.

* When deleting a record type or workspace, all fields associated with them and the fields' values are also deleted and cannot be recovered. <!-- this might change with a possible recycle bin solution?!-->
* When you delete fields that are part of a formula expression, the formula field changes. 
* When you change a formula expression and that formula field is referenced in other formula fields, the additional formulas are also affected. 
