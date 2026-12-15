---
title: Create Adobe Workfront Planning Unified Request Forms
description: Unified requests are a single request-form experience in Workfront Planning. Use it to collect work requests, route them to the right place, and control who can see, share, and act on each request.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T16:16:12.330Z'
TQID: 'https://experienceleague.adobe.com/NIO9f8e9U7PgCBZ-jItYK-mo4LtyJLM-voXD8tKyTDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---

# Create Adobe Workfront Planning unified request forms

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Create a request form that collects requests and creates a project, task, or issue based on your routing settings. For background, see [Adobe Workfront Planning unified requests overview](/help/quicksilver/planning/requests/planning-unified-requests/planning-unified-requests-overview.md).

## Access requirements

You need one of the following:

- System administrator access
- A standard license with permission to create forms (for Planning, Manage access to the record type)

Light/Team and Free users can't create forms.

## Before you begin

- Decide which module the form is for: Workflow or Planning.
- Decide what a submitted request should create: a project, a task, or an issue.
- If the form creates a task or issue, identify the destination project.
- If you plan to share the form publicly, don't use calculated fields, lookups, native field references, connection fields, or private fields. See Share the form (#4-share-the-form).

## 1. Create the form

1. Start a new request form.
2. Select the module: **Workflow** or **Planning**.

   You choose the module here, not the object type. You choose the object type in the routing settings.
3. Name the form.

## 2. Add and configure fields

1. In the intake form builder, add fields to the form. To create a new field, use the field creation option in the builder. New fields are also added to the field library in the custom form builder.
2. Open each field's settings to configure it, such as labels and required status.
3. Avoid these field types, which aren't supported: Planning connection, Rollup, Single line rollup, and Documents.

### Add logic (optional)

Use the logic builder to add conditions without writing expressions.

| Logic type | How to set it up |
| --- | --- |
| Validation | Define the conditions and enter the error message shown when they aren't met |
| Editability | Choose **Editable** or **Read-only** when the conditions are met |
| Default value | Select from the default value options offered for the field type |
| Formatting | Choose a color state (Negative, Positive, Informative, Notice) and text styles (Bold, Italic, Underline) |
| Display / skip | Define the conditions that show or skip the field |

Logic is supported on choice, date, and typeahead fields.

## 3. Set object creation and routing

1. Go to **Settings → Object creation and routing**.
2. In the **Action** dropdown, select one of the following. The settings below it depend on your choice.

### Create a single project

| Setting | Notes |
| --- | --- |
| Project template | Template used to create the project |
| Custom forms | Custom forms to attach |
| Project owner | Owner of the new project |
| Module picker | Select Workflow or Planning |

- If you select **Workflow** in the module picker, you can optionally set a **Portfolio** and **Program**.
- If you select **Planning**, you must set the **Workspace**, **Record type**, **Record**, and **Project connection field**.

### Create a single task

| Setting | Notes |
| --- | --- |
| Destination project | Required |
| Assignee | |
| Custom forms | |
| Priority | |
| Parent task | |

### Create a single issue

| Setting | Notes |
| --- | --- |
| Destination project | Required |
| Issue type | |
| Assignee | |
| Custom forms | |
| Priority | |

> **Note:** Switching Action between "Create a single task" and "Create a single issue" intentionally preserves compatible shared fields (Parent project, Assignee, Priority) and only clears fields invalid for the target object type. <!--from Clint G in slack: https://workfront.slack.com/archives/C0CSDVBLXV3/p1797287893591089-->

<!--
Old, not accurate: 
Changing the **Action** clears any fields you already configured and shows only the fields for the new selection. Choose the action before you fill in the other settings.
-->

## 4. Share the form

Decide who can submit the form.

- **Internal sharing:** Share with specific users, teams, roles, groups, or companies. This is always available.
- **Public link (workflow forms):** Turn on the public ("Anyone with the link") option in the Share dialog, then save. If the public option doesn't appear, it isn't enabled for your environment.

### Fix a "cannot share" or "cannot save" message

Workfront blocks a public share or save if the form has fields that external users can't use. The message lists the field names.

- **Sharing:** "You cannot share the form publicly because it contains the following fields that are not available to external users: {fields}. Remove these fields and try again."
- **Saving a form that's already public:** "You cannot save or publish the form because it is shared publicly and it contains the following fields that are not available to external users: {fields}. Remove these fields and try again."

To fix it, remove the listed fields, then share or save again. Fields inside an admin-only section count as restricted, even if the fields themselves aren't marked private.

## 5. Set request permissions

1. Choose the default permission that submitters receive on their requests:
   - **View:** can view and comment
   - **Contribute:** can view, edit, and comment
   - **Manage:** everything Contribute allows, plus delete
2. Optionally, add approvers. Every request submitted through the form goes to them for approval.

## 6. Publish the form

1. Review the fields, logic, routing, and sharing settings.
2. Publish the form.

Publishing is required before you can share the form for submission.

## 7. Verify the form

1. Open the form as a submitter and submit a test request.
2. Confirm that the correct project, task, or issue is created.
3. In the submitted request list, confirm that the request appears with the expected status.

## Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| Public sharing option is missing | Public sharing isn't enabled for your environment |
| Can't save a form | The form is shared publicly and contains a field external users can't use. Remove the listed fields |
| Routing fields disappeared | You changed the **Action**. Reconfigure the fields for the new selection |
| A field type isn't available | Planning connection, Rollup, Single line rollup, and Documents aren't supported |
| Submitters can't find the form | Light/Team and Free users can find only forms shared with them. External users can submit only through a public link |


