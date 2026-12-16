---
title: First Quarter 2027 Administrator enhancements
description: First Quarter 2027 Administrator enhancements
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
---

# First Quarter 2027 Administrator enhancements

This page describes Administrator enhancements made with the First Quarter 2027 release to the Preview environment. These enhancements will be made available in the Production environment as noted.

For a list of all changes available at this point in the First Quarter 2027 release cycle, see [First Quarter 2027 release overview](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## New system preference to apply advanced display logic in bulk edits

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027
>[!BADGE Workflow Prime or higher]{type=Informative}

You can now configure whether advanced display logic will work when bulk editing objects, using a new setting in the system preferences.

When **Enable advanced display logic in bulk edit** is selected, advanced display logic is evaluated and applied during bulk editing of objects. The visibility and behavior of fields are dynamically controlled based on the configured rules and conditions.

When the option is not selected, the logic is not applied to fields on bulk selected objects.

At this time, the option is only for advanced display logic and not any other logic types.

For more information, see [Configure system preferences](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md) and [Add logic rules to custom forms and fields](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Convert basic display logic to advanced display logic

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027
>[!BADGE Workflow Prime or higher]{type=Informative}

When you have basic display logic applied to a field on a custom form, and you turn on the advanced logic option, the existing basic logic is automatically converted to an advanced display logic formula. You do not need to recreate the logic.

For more information, see [Add logic rules to custom forms and fields](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Add custom applications as pinned pages in layout templates

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

System users currently have the ability to go to a custom application in Workfront and set it as a personal pinned page. This enhancement allows administrators to add a custom application as a pinned page in a layout template.

Custom applications must be created separately before they become available as pinned page options in the layout template.

For more information, see [Customize pinned pages using a layout template](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md) and [Create custom applications for Workfront with Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## Custom quarters changes

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

The Custom Quarters area in Setup has been renamed to Dates and events.

Depending on which packages your company has purchased, you might experience the following as a System Administrator:

* For customers with a Workfront package, the Custom Quarters area in Setup has been renamed to Dates and events. The functionality in that area has not changed for these customers.
* For customers with a Workfront and a Planning package, in addition to having the Custom Quarters area renamed to Dates and events, the following three sections have also been added to the new area:
    * Custom quarters
    * Regional holidays
    * Custom events

You can now configure a custom calendar in the additional areas that includes holidays or custom events. Holidays and custom events display in the timeline and calendar views in Workfront Planning. They are not visible from Workfront.

For more information, see [Configure custom quarters, dates, and events](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

## Formula constants

>[!NOTE]
>
>Preview: December 2, 2026
>Production fast release: TBD
>Production for everyone: TBD

Administrators can now create formula constants: globally defined, reusable expressions that can be referenced in calculated fields. Define an expression once in **Setup** > **Custom Forms** > **Formula constants**, then reference it with the {CONST:constantName} syntax in calculated fields across multiple custom forms without duplicating calculation logic. Formula constants can also reference other formula constants.

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## Interface update for Timesheet Profiles and Hour Types lists

>[!NOTE]
>
>Preview: November 19, 2026
>Production fast release: November 19, 2026
>Production for everyone: November 19, 2026
>[!BADGE Off schedule]{type=Neutral}

We have updated the look and feel of the Timesheet Profiles and Hour Types lists in the Setup section and converted them to enhanced lists.

For information, see [Use enhanced lists](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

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

## Permissions for removing an attached custom form

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

When sharing a custom form, you can now set permissions for users with Manage access to the form to remove the form from objects it is attached to.

For more information, see [Share a custom form](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md).

## Mark a custom field as a featured field

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now mark a custom field as a featured field, either in the field list or in the custom form designer. When you work in certain lists and reports (such as project, task, and issue lists) and build filters, views, and groupings, these fields appear at the top of the list of available fields in the **Featured fields** section.

Fields marked as featured also appear at the top of the field library in the form designer.

For more information, see [Create a custom form](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Values verified on custom fields when changing the format

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

The system now checks for incompatible values when you change an existing Text custom field format to Number or Currency.

If the existing values for the field are all numeric, the system simply updates the field format. However, if any of the existing values are non-numeric, the system shows a warning message that incompatible values will be cleared when you save the field.

For more information, see [Create a custom form](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Change History now tracks Canvas Dashboard objects

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: October 29, 2026
>Production for everyone: October 29, 2026
>[!BADGE Off schedule]{type=Neutral}

Change History now records changes to Canvas Dashboards. You can see who created, updated, or deleted a dashboard or report, when they did it, and what changed.

To start tracking Canvas Dashboard changes, you must configure the **Dashboard**, **Report**, and **Report Config** objects in Setup > Change Tracking > Configuration.

For more information, see [View and manage change history](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md).
