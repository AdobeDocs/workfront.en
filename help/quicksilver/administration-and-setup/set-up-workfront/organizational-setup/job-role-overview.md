---
user-type: administrator
product-area: system-administration;user-management
navigation-topic: organization-setup
title: Job Role Overview
description: A job role represents a functional capacity or a skill set a user might fill. This article describes the various uses of job roles in Adobe Workfront.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: dead6081-dfd2-4b1a-8be2-32a0ba813bc3
TQID: 'https://experienceleague.adobe.com/mnbklDR2PuLvTiu1QgzPih4Cp-jkZ2wy-pYj4-Qa5Zo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Job role overview

<!-- becky check me: Added the Preview notice below because this article now has highlighted date-effective job role content. The source says the date-effective-user-job-roles flag is currently on only for some customers (agency package, some sandboxes). Confirm whether the notice should instead say this is limited availability. Remove the notice and the preview highlighting when the feature is GA. -->

<div class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers.</div>


A job role represents a functional capacity or a skill set a user might fill. This article describes the various uses of job roles in [!DNL Adobe Workfront].

For more information about managing job roles, see the following articles:

* [Create and manage job roles](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)
* [Delete job roles](../../../administration-and-setup/set-up-workfront/organizational-setup/delete-job-roles.md)
* [Deactivate job roles](../../../administration-and-setup/set-up-workfront/organizational-setup/deactivate-job-roles.md)

You can use job roles for the following purposes:

* You can associate a user with job roles to indicate the skills they are able to perform. You can associate a user with multiple job roles. For information, see [Add users](../../../administration-and-setup/add-users/create-and-manage-users/add-users.md) and [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).
<!-- becky check me: Added the next bullet to point to date effective job roles. Confirm the wording and placement. -->

* <span class="preview">You can give a user different job roles for different time periods. Workfront then uses the job role that is valid on the date of the work when it calculates cost and revenue. For information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).</span>
* You must associate users with job roles when using the [!DNL Workfront] resource management tools. In some cases, this is a prerequisite to managing your resources in [!DNL Workfront]. For information, see [Get started with Resource Management](../../../resource-mgmt/resource-mgmt-overview/get-started-resource-management.md).
* You can add job roles to Resource Pools. All users associated with the roles added become part of the resource pool. For information, see [Create resource pools](../../../resource-mgmt/resource-planning/resource-pools/create-resource-pools.md)
* You can use job roles as place-holders for assigning them to work items when you don't know yet who might be able to complete the work.

   For example, we recommend that you associate tasks with job roles when creating templates, when it's not yet clear which user might be later assigned to the actual work. For information, see the following articles:

   * [Create a project template](../../../manage-work/projects/create-and-manage-templates/create-template.md)
   * [Assign tasks](../../../manage-work/tasks/assign-tasks/assign-tasks.md)
   * [Assign issues](../../../manage-work/issues/manage-issues/assign-issues.md)

* You can associate job roles with project, task, or issue approval processes and any of the users who can fulfill the job role can make a decision on the approval. For more information, see [Create an approval process for work items](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).
* You can share the following objects with job roles:

   * Projects
   * Tasks
   * Issues
   * Portfolios
   * Programs
   * Templates
   * Template tasks
   * Reports
   * Dashboards

      For information about sharing objects, see [Overview of sharing permissions on objects](../../../workfront-basics/grant-and-request-access-to-objects/sharing-permissions-on-objects-overview.md).

* You can associate job roles with routing rules when building request queues. For information, see [Create Routing Rules](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).
* You can assign layout templates to job roles. Anyone that has the assigned job role as their Primary Role can view [!DNL Workfront] according to the assigned layout template.

   >[!NOTE]
   >
   >If users are assigned a layout template to their user profile that template takes precedence over the one assigned to their primary job role. For more information, see [Assign users to a layout template](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md).

* You can assign job roles to plans and initiatives to manage the availability of your resources when using the [!DNL Adobe Workfront Scenario Planner]. This requires an additional license for the [!DNL Scenario Planner]. For more information, see [Get started with the [!DNL Scenario Planner]](../../../scenario-planner/get-started-with-scenario-planning.md).

