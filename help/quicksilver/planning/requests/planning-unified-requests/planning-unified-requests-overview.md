---
title: Adobe Workfront Planning Unified Requests Overview
description: Unified requests are a single request-form experience in Workfront. Use it to collect work requests, route them to the right place, and control who can see, share, and act on each request.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---

# Adobe Workfront Planning unified requests overview

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Unified intake is a single request-form experience in Workfront. Use it to collect work requests, route them to the right place, and control who can see, share, and act on each request.

## What unified intake does

- **One form can create different work objects.** A single request form can create a project, a task, or an issue, based on the routing you configure. You no longer need a separate form for each object type.
- **Forms work across modules.** When you create a form, you choose the module, Workflow or Planning. Workflow forms create Workfront work objects. Planning forms create records under a record type.
- **Access is controlled per form and per request.** You decide who can manage a form, who can submit it, and who can view, contribute to, or manage each submitted request.

## Key capabilities

### Fields and field settings

Admins can create new fields directly in the intake form builder. New fields also appear in the field library in the custom form builder.

All field types are supported except these:

- Planning connection
- Rollup
- Single line rollup
- Documents

Admins can use the field settings available in the custom form builder for each supported field type. A few settings might not be available for some field types.

### Logic builder

Admins can build advanced form logic in a UI-based builder, with no calculated-expression syntax needed. The builder supports these logic types:

| Logic type | What it does |
| --- | --- |
| Validation | Checks values and shows a custom error message when conditions aren't met |
| Editability | Makes a field either editable or read-only |
| Default value | Suggests default values valid for the field and its type |
| Formatting | Applies a color state (negative, positive, informative, notice) and text styles (bold, italic, underline) |
| Display / skip | Shows or skips fields based on conditions |

The logic builder supports choice, date, and typeahead fields. Existing form logic is migrated to the new logic model.

### Object creation and routing

In **Settings → Object creation and routing**, the admin chooses what a submitted request creates: a single project, a single task, or a single issue. The settings shown depend on that choice. See Create a unified request form(unified-intake-create-request-form.md) for the full steps.

### Sharing and permissions

**Request access levels**

| Level | What the person can do |
| --- | --- |
| View | View the request and comment on it |
| Contribute | View, edit, and comment |
| Manage | Everything Contribute allows, plus delete the request |

- Admins can set the default permission that submitters receive when they create a request. Requesters are granted Manage access to their own requests by default, or the level the admin configured.
- Admins can see all requests and have Manage access to all of them.
- Submitters and users with enough access can share a request with specific users, teams, roles, groups, and companies. People can share a request only at or below their own access level:
  - View users can share with View access.
  - Contribute users can share with View or Contribute.
  - Manage users can share with View, Contribute, or Manage.
- Users with Manage access to a Planning record type inherit Manage access to the intake form, and to requests submitted through it.

**Who can create and submit forms**

- Standard users who can manage a record type can create forms for it. Creators automatically get Manage access to the forms they create.
- Light/Team users and Free (contributor) users can't create or manage forms. They can search for and submit forms shared with them.
- External users (people without a Workfront account) can submit only through a public link. They can't search for forms.

**Public sharing for workflow forms**

A workflow form can be shared with an "Anyone with the link" public link, so people outside Workfront can submit it. Because public submitters are anonymous, every field on the form must be one an external person can fill in. Workfront blocks the public share, or the save, if the form contains any of the following:

- Calculated fields
- Internal lookups
- External lookups
- Native field references
- Connection or planning-reference fields (record-type references are allowed)
- Private (admin-only) fields, including any field inside an admin-only section

When a form is blocked, Workfront lists the fields to remove. Internal sharing is always available. Planning intake forms keep their existing public-sharing rules.

Public sharing for workflow forms is available only if it's enabled for your environment.

### Approvals and comments

A form can include approvers. Each request submitted through it goes to those approvers for review. Only the designated approvers can approve a request. Higher permissions, including admin access, don't confer approval rights. Comments follow request access, so anyone with View access or higher can comment.

### Request list and statuses

The new request list tracks ongoing requests. It supports legacy issue request statuses, including custom statuses, mapped one to one. Filter, group, sort, and format all work on the status field. Users can add task fields in the submitted request list, and project, issue, and task fields are combined into one set of Workflow fields in the column manager.

## Known limits and work in progress

- Document fields aren't supported yet. A proof of concept is evaluating whether documents can be managed without a parent object.
- Forms that aren't tied to a parent object (independent forms) aren't implemented yet. Today, forms are created from a parent object, such as a Planning record type.


