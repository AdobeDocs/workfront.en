---
content-type: release-notes
title: First Quarter 2027 release activity for Adobe Workfront Planning
description: This is the release activity for the Adobe Workfront Planning product for the First Quarter 2027.
author: Becky
feature: Product Announcements
role: Admin
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: a29813d3-f0cc-4b60-9396-13b558370803
    internal-label: Product announcements
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# First Quarter 2027 release activity for Adobe Workfront Planning

This article describes the features that are releasing for Workfront Planning during the First Quarter 2027 release.

For a list of all features released for Adobe Workfront Planning, see [Adobe Workfront Planning release activity: article index](/help/quicksilver/product-announcements/product-releases/planning-release-activity/planning-release-activity-article-index.md).

## Pin and resolve record comment threads

>[!NOTE]
>
>Preview: December 16, 2026
>Production fast release: January 20, 2027
>Production for everyone: January 21, 2027

You can now pin and resolve comment threads in Planning. Pin a thread to keep it at the top of the Updates area, or resolve it from the More menu of the top message to hide it from the comment stream for all viewers. Resolved threads are read-only until you unresolve them, and you can use a filter in the Updates tab to show them.

For information, see [Manage record comments](/help/quicksilver/planning/records/manage-record-comments.md).

## Edit request form title and description right in the form builder

>[!NOTE]
>
>Preview: December 2, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now edit a request form's title and description directly in the form builder, so there's no separate Edit box to open from the More menu of the form's title.

For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

## Clearer feedback when an approved request can't create a Planning record

>[!NOTE]
>
>Preview: December 2, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

When an approved request can't create its Planning record because a one-to-one connected item is already used by another record, Workfront now notifies the requester and explains why. The Planning reference fields that caused the conflict are highlighted on the request, so the requester can edit the request and choose different options.

## Redesigned Requests landing page for the new requests experience

>[!NOTE]
>
>Preview: December 2, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

We have made the following improvements to the Requests landing page, when you use the new requests experience:

* Redesigned look and feel of the page header
* The search box for finding your request form now has a **+ Request** button

For more information, see [Submit Adobe Workfront Planning requests to create records](/help/quicksilver/planning/requests/submit-requests.md).

## Native Brand connection field in GenStudio activations

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 3, 2026
>Production for everyone: December 3, 2026
>[!BADGE Off schedule]{type=Neutral}

>[!NOTE]
>
>This feature is available for customers with access to Adobe GenStudio for Performance Marketing.

The Activation record type now includes a native Brand connection field, replacing the legacy Brand field. Your existing Brand values are migrated to the new field automatically, and the legacy field is then removed from your environment. No action is needed on your end.

## Planning calendars and timeline events now available through the Workfront MCP server

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now create and manage Workfront Planning calendars, holidays, and custom events using the Planning calendar tools in the Workfront MCP server. These tools work from any MCP-compatible AI client, including Claude, Copilot, and other AI harnesses.

For information, see [Adobe Workfront MCP server tools](/help/quicksilver/ai-in-workfront/workfront-mcp-server/workfront-mcp-server-tools.md).

## Configure custom events and holidays

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

As a System administrator, you can now set up shared events calendars in the Setup area, when your company has purchased a Workfront Planning package. It includes regional public holidays, fiscal quarters, and custom event calendars. Custom events can be imported in bulk from CSV or Excel files. Holidays and custom events are not visible from Workfront. They are visible only in the Planning timeline and calendar views across the organization.

For information, see [Configure custom quarters, dates, and events](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

## Adding granularity to record permissions and redesign of the Record settings area of a record type

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now limit who has permissions to records by using the **Only invited people can access** option when sharing a record. Only users with workspace permissions can be added to a record.

Prior to this enhancement, everyone in the workspace had View permissions to all records by default.

As part of this update, we have also made the following updates:

* Redesigned the Record settings area of a record type for granting default permissions to records.
* Removed the Record types area of a workspace for granting default permissions to records.

For information, see [Share records](/help/quicksilver/planning/access/share-records.md) and [Set default permissions for records](/help/quicksilver/planning/access/set-default-record-permissions.md).

## Financial data needed to edit financial fields in Planning

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now require users to have access to Financial Data in their Access Level to be able to manage financial fields in Workfront Planning.

There is a new setting when creating or editing a currency field in Workfront Planning where you can specify the level of Financial Data access needed to manage the field. There is an option where no additional access is required.

>[!NOTE]
>
>This setting is only available for currency fields.

For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md).

## Additional permissions for users other than requestors to submitted requests

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Workspace managers can now define what access to submitted requests users other than requestors have.

By editing the Permissions area of a request form, you can define additional access for other users to requests submitted using the form.

You can grant permissions to workspace users or any other users, groups, teams, job roles or companies in the system. Once defined in the request queue, the permissions are granted automatically when the request is submitted, and any permission changes apply only to new requests.

Prior to this enhancement, you could only grant permissions to requestors.

For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

## Planning visibility in the Main Menu now follows the Planning license when no custom layout template is assigned

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

For organizations using both Workfront Planning and Workflow, users with no assigned layout template now see Planning in their Main Menu based on their Planning license, rather than their Workflow license.

Users with a Planning Standard license see Planning regardless of their Workflow license type, including Workflow Light. Users with a Planning Contributor license or no Planning license do not see Planning in the Main Menu. They will need a layout template that includes the Planning area before they can access it.

Users with an assigned layout template are unaffected; their existing menu configuration continues to apply.

For information, see [Adobe Workfront Planning access overview](/help/quicksilver/planning/access/access-overview.md).

## Unique values for Number and Single-line text fields

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now make number and single-line text field values unique, either when creating a field or when you edit an existing one. Fields with duplicate values are flagged and rejected, including in imports, request forms, and when using the Workfront MCP server. Empty values are ignored. Duplicates are not identified in the record's Details pages.

For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md).

## Create fields in global record types in secondary workspaces

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now add new fields for a record type created by using an existing global record type. You can create the fields from the secondary workspace where you added the record type.

These fields are unique to the secondary workspace and won't appear in the original workspace where the centralized record type exists or in any other secondary workspaces that are also using it.

>[!NOTE]
>
>A view shared from the secondary workspace will not be accessible in any other workspace if it contains fields created in those workspaces. Only fields created in the primary workspace are visible in other workspaces.

For information, see [Cross-workspace record types overview](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

## Field limits for global record types are now counted per workspace

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

The field limit for a global record type is now set per the workspace to which the record type belongs.

The following limits are implemented with this update:

* A global record type can have up to 500 fields in its original workspace.
* A global record type can have up to 100 local fields in a secondary workspace. A global record type will also display fields from its original workspace.
* A global record type can be imported to 100 workspaces.

In addition to the overall limitation, there are limits for how many lookup, long-text, and connection fields each record type is allowed. Those limits do not change.

For more information, see [Cross-workspace record type overview](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md) and [Adobe Workfront Planning object limitations overview](/help/quicksilver/planning/general/limitations-overview.md).

## Increased record count for one record type

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Planning now supports record types with up to 100,000 records with increased performance. Planning views now load information incrementally, so views stay fast and responsive even on record types with large numbers of records.

The following are the new record limits for one record type, depending on your Planning package:

* For Planning Select: 25,000 records
* For Planning Prime: 50,000 records
* For Planning Ultimate: 100,000 records

Prior to this enhancement, the limit for all packages was 25,000 records.

For information, see [Adobe Workfront Planning object limitations overview](/help/quicksilver/planning/general/limitations-overview.md).

## Field aggregators available for groupings in the table view

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Grouped records in the table views now show a summary row for each grouping, plus a grand summary for each column where aggregators are available. Groupings and the grand summary use the same aggregators, and nested groupings get their own summaries that include all child records. Aggregators update automatically as you filter, search, regroup, or edit records.

For information, see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md).

## New expanded rich text editor for the table view

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now expand a rich-text cell into a larger editor to read and edit long paragraph fields. Select the **Expand editor** icon in the cell editor to open a view with the formatting toolbar and character limit. You must save your changes to apply them to the field. The editor box for fields that you don't have permissions to edit opens in a read-only view.

For information, see [Edit records](/help/quicksilver/planning/records/edit-records.md).

## Add custom sections to organize views in Workfront Planning

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

To help you organize your views more efficiently, we have added the following sections to a list of views in Planning:

* **My views** to display views you create yourself. My views was previously available for list views. It is now available for all record views.
* **Shared views** for views shared with you. Shared views was previously available for list views. It is now available for all record views.

In addition, you can now create custom sections where you can move your views or views shared with you. System views (available only for list views) cannot be moved.

For information, see [Manage record views](/help/quicksilver/planning/views/manage-record-views.md).

## Changes to copying a list view

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

We have made the following updates to the functionality for copying a view in a list view:

* A new option, **Copy**, allows you to copy views that you do not have permission to edit. These can include system views or views shared with you. The Copy option always copies the original view settings and does not include any changes you have made to the view. The copied view is saved in My Views.
* The option to **Copy with preferences** has been renamed **Copy with my changes**. This option is only available on system views that you have changed, or views shared with you that you have changed. The copied view is saved in My Views.
* You can now copy views that you manage. This was previously not possible.

This functionality is available on a record's projects connected page in Planning.

For more information, see [Manage the list view in Adobe Workfront Planning](/help/quicksilver/planning/views/manage-the-list-view.md).

<!--

## Filter date fields by relative dates in Planning list views

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now filter date fields by relative dates, such as "Is today," "Is yesterday," "Is tomorrow," "Is this month," "Is last month," and "Is next month" in Planning list views.

These options display in a new "Relative dates" section of the filter condition dropdown, and the filter updates each time the view loads.

Relative dates are available for filters in the list view in Planning.

For information, see [Manage the list view in Adobe Workfront Planning](/help/quicksilver/planning/views/manage-the-list-view.md).

-->

## Filters for Workfront objects connected record fields

>[!NOTE]
>
>Preview: December 2, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now filter Workfront object types that meet certain criteria when you add them as a connected field in Planning.

Only those Workfront objects that meet your filtering criteria will display as options in connected fields when editing a record.

For this feature, we added a new **Record filtering rules** option in the New connection tab when connecting the following Workfront object types: projects, portfolios, programs, groups, companies. Prior to this enhancement, filters were available only when connecting two record types.

For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md).

## Pin workspaces to the top of "Workspaces I'm on"

>[!NOTE]
>
>Preview: December 2, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now pin the workspaces you use most so they appear first on the "Workspaces I'm on" page. Pinned workspaces show at the top in the order you pinned them, and all other workspaces follow them, in alphabetical order. To change the order or reset it, unpin and re-pin workspaces.

For information, see [Edit workspaces](/help/quicksilver/planning/architecture/edit-workspaces.md).

## New Workfront templates: Create project with AEM workflow and Create multiple records

>[!NOTE]
>
>Preview: November 12, 2026
>Production fast release: November 12, 2026
>Production for everyone: November 12, 2026
>[!BADGE Off schedule]{type=Neutral}

Two new automation templates are now available in Workfront Fusion.

* **Create project with AEM workflow:** Creates a project from a project template, and optionally creates the AEM linked folders that are configured for the project template and links them to the new project.
* **Create multiple records:** Creates one or more records on a record type, with one new record for each choice in a multi-select or connected field on the current record. Each new record is linked back to the current record, and you map the fields that are copied to the new records.

For information, see [Configure Workfront Planning automations](/help/quicksilver/planning/records/configure-automations-to-create-records.md).

## Share a Planning automation

>[!NOTE]
>
>This feature has been temporarily removed from all environments, and will be enabled at a future date.
>[!BADGE Off schedule]{type=Neutral}

New Workfront Planning automations are now available only to their owner by default, instead of being shared automatically with everyone in the workspace. Owners can choose who gets access by sharing the automation with others. You can give other users a **Manage**, **Edit**, or **Run** access level. Existing automations stay shared with their workspace users, so current access isn't affected.

For information, see [Configure Workfront Planning automations](/help/quicksilver/planning/records/configure-automations-to-create-records.md).

## Environment Promotion available for Workfront Planning

>[!NOTE]
>
>Production and Sandboxes fast release: November 12, 2026
>Production, Preview, Sandboxes for everyone: December 17, 2026
>[!BADGE Off schedule]{type=Neutral}

>[!NOTE]
>
>Environment Promotion for Workfront Planning is available only to customers who have purchased a Workfront Planning package in addition to a Workflow package. It is not available to customers who have purchased Workfront Planning as a standalone product.

Workfront administrators can now promote Workfront Planning workspaces and their objects from one environment to another, so you no longer need to rebuild configurations manually. This saves time and reduces the errors that come with manual setup.

Records, automations, and fields that don't belong to the exported workspaces cannot be promoted.

This capability requires Prime or Ultimate Workflow and Planning packages, a Standard license, and Workfront administrator access.

For information, see [Use Environment Promotion for Workfront Planning](/help/quicksilver/planning/general/planning-environment-promotion.md).

## Ideation space for Workfront Planning now available in Open Beta

>[!NOTE]
>
>Preview: November 12, 2026
>Production fast release: November 12, 2026
>Production for everyone: November 12, 2026
>[!BADGE Concurrent release]{type=Neutral}

>[!NOTE]
>
>This capability is available as an open beta program. Ideation space is available only to customers who have purchased a Workfront Planning package in addition to a Workflow package. It is not available to customers who have purchased Workfront Planning as a standalone product.

Workfront Planning now includes Ideation space, a collaborative area where teams can capture, organize, refine, and evaluate ideas before turning them into actionable work. Ideation space helps stakeholders centralize brainstorming, align on priorities, and seamlessly move approved concepts into planning workflows.

Using the CX Enterprise Coworker, you can now create ideation briefs which you can export to files or to Workfront Planning records.

With Ideation space, you can:

* Capture and collaborate on ideas with your teams and stakeholders.
* Organize, evaluate, and prioritize ideas with visibility into the intake process.
* Turn approved ideas into planning records and workflows.

For more information, see [Get started with the Ideation space for Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).

## Improved conflict detection in dependent fields when submitting requests

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

When you submit a request where a dependent connected field has a dependency conflict, the system displays an error and prevents you from submitting the request until the conflict is resolved. Requests that have not been approved yet also display any conflicts caused by later changes to dependent fields in rule setup, both when you view and when you edit a request.

For information, see [Submit Adobe Workfront Planning requests to create records](/help/quicksilver/planning/requests/submit-requests.md).

## Better visibility of quick search findings in the table view

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

When you use quick search in the table view to find an item, the view eliminates all records that don't match the search and displays only the items that match.

Prior to this enhancement, all records were displayed with the ones that match the search results highlighted.

For information, see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md).

## Allow connecting records of connected global record types in secondary workspaces when cross-workspace connectivity is off

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

When two connected global record types are added to a secondary workspace, you can turn off cross-workspace connectivity and still link records locally.  

Each secondary record type displays only its own records for both record types and can connect them to each other. Records from the global workspace and other secondary workspaces are no longer shown. 

Prior to this enhancement, if cross-workspace connectivity was turned off for connected global record types, secondary workspaces couldn't link their own records to each other. If it was turned on, users could see and link records from the global workspace and all other secondary workspaces.

For more information, see [Cross-workspace record type overview](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

## View the total record count in the table, timeline and list views 

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

The table, timeline and list views now show the total number of records and the count updates automatically as you apply filters, search, or change the view. The record count always reflects your full filtered results and respects your permissions. 

The record count displays to the left of the quick search box, in the upper-right corner of the table, timeline, or the list view.  

For more information, see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md).

## Lookup field number limitations

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

We are introducing limits on how many lookup fields you can add to a record type:

* Up to 40 lookup fields per record type
* Up to 5 long-text lookup fields per record type. Connected lookup fields count against the limit of their original field.
* Up to 50,000 characters in the value of a single long-text lookup cell. If the combined content of the lookup values exceeds this, values are shown in connection order until the limit is reached. The first value that would exceed it, and all values after it, are omitted. The original connected object field is never changed.

You receive an error when you try to create or edit a lookup field beyond the first two limits. Record types that already exceed these limits are not affected with this change. You can edit them, but you cannot add more lookup fields or values until you are under the limit.

For information, see [Adobe Workfront Planning object limitations overview](/help/quicksilver/planning/general/limitations-overview.md).

## New fields now appear only in the view where you create them

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

When you add a new field to a record type, it is now shown only in the view you're working in and hidden in all other existing views. Other views stay as configured, and you can unhide the new field in them, if needed.

Prior to this enhancement, new fields were added unhidden to every view, sometimes causing confusion for users unfamiliar with the new fields.

For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md).

## Export record details from any view

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

You can now export a record's details from any detail view, without having to switch to the All fields view.

Previously, the export option was available only when the All fields view was selected.

For information, see [Export a record's details](/help/quicksilver/planning/records/export-the-record-page.md).

<!--

## Cancel and revert changes when editing records when business rules are violated

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

To ensure data integrity, when a business rule is violated while you edit a record, the change is blocked, the value reverts, and a toast notification explains why the edit is not allowed. The warning is visible in all areas where you are editing records, including the table view or details page.

If multiple rules are violated, each violation issues its own toast notification.

For more information, see [Configure business rules](/help/quicksilver/planning/architecture/configure-business-rules.md).

-->

## Improved performance with incremental data loading in the table and timeline views

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

To improve performance on a large number of records, we have made the following improvements to the table and timeline views:

* The table view now loads the first 500 records initially, with additional records loaded automatically as you scroll in batches of 500.  
* The timeline view has a similar behavior but loads 1000 records at one time with the next 1000 loaded as you scroll.  
* Quick search applies for all records, not just the ones that display in the current view. More records load, as you scroll in both the timeline and the table views. 
* When applying a quick search in the timeline view and there are more than 1000 items found, you can click Load more at the bottom of the timeline to display more records that match the search. 

For information, see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md) and [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md).

## Manual grouping reordering in timeline view

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

You can now drag and drop groupings, sub-groupings, and records to create a custom order in timeline view. Your manual arrangement is preserved across sessions, and you can switch seamlessly between manual ordering and field-based sorting as planning needs change.

The drag and drop functionality is available for both swimlanes and stacked versions of the timeline view.

For information, see [Manage the timeline view](/help/quicksilver/planning/views/manage-the-timeline-view.md).

## Business rules for global record types

>[!NOTE]
>
>Preview: October 28, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

Workspace managers can now configure business rules on global record types both in the primary and the secondary workspaces. Rules apply to all records of the same type in all workspaces where they are added.

Business rules added in global workspaces display as read-only in secondary workspaces where the record types were imported. Business rules added in secondary workspaces display as read-only in primary workspaces where the record types were originally created. Rules are editable only in the workspaces where they are created.

For information, see [Configure record type business rules](/help/quicksilver/planning/architecture/configure-business-rules.md).

## Set up default prompt settings for Fill form functionality in Planning requests

>[!NOTE]
>
>Preview: October 21, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

You can now customize the prompt that users see when using the AI-powered Fill form capability when submitting a Planning request.

You can create a default prompt when creating a request form for Planning requests.

For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
