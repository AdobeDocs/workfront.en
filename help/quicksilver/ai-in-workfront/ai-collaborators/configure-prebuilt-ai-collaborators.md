---
user-type: administrator
product-area: system-administration;setup
title: Configure prebuilt AI Collaborators
description: As an Adobe Workfront administrator, you can configure prebuilt AI Collaborators from Adobe, such as the Request Reviewer, as Work Agents that users can assign to tasks and issues.
author: Becky
feature: System Setup and Administration
role: Admin
---
# Configure prebuilt AI Collaborators

<div class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers.</div>

## Overview

Prebuilt AI Collaborators are ready-made Work Agents from Adobe that are set up to do a specific job, such as checking requests for missing information. They are available as Adobe Native Work Agents, so you don't need to configure an agent in an external platform or provide external-platform credentials.

When you configure a Work Agent, you select a prebuilt Collaborator as the agent's source. You can then name the Work Agent, set its access level, and choose the actions it can take. Users assign the configured Work Agent to tasks or issues in the same way they assign any other Work Agent. Users don't need to know that the agent is a prebuilt Collaborator.

For more information about Work Agents and the other AI Collaborator types, see [Configure AI Collaborators](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md).

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] package</td> 
   <td><p>Select, Prime, or Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] license</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Access level configurations</td> 
   <td>[!UICONTROL System Administrator] or Group Administrator</td> 
  </tr> 
  </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## Prerequisites

Your organization must have Adobe CX Coworker enabled. For more information, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

## Configure a prebuilt AI Collaborator

### In the Production environment

You configure a prebuilt AI Collaborator when you configure a Work Agent. In the **Choose agent's origin** area, select **Adobe Native**, then select the prebuilt Collaborator you want to use from the list below.

For the full steps, see [Configure a Work Agent in the Production environment](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront).

### In the Preview environment

<div class="preview">

You turn on a prebuilt AI Collaborator from the **Add Collaborator** page. Under **Adobe Native Collaborators**, click the collaborator you want to configure, such as **Request reviewer** or **CX Enterprise Coworker**. Some prebuilt collaborators are listed under **Ready to use**, where you turn them on with a toggle.

For the steps for the Details and Triggers areas, see [Configure a collaborator in the Preview environment](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

</div>

After the Collaborator is configured, users can assign it to tasks or issues. For more information, see [Use Work Agents](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

## Available prebuilt AI Collaborators

### CX Enterprise Coworker {#cx-enterprise-coworker}

Uses Adobe CX Enterprise Coworker to fulfill work requests.

For more information, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

### Request Reviewer {#request-reviewer}

The Request Reviewer checks the details, custom forms, and attachments of requests for missing or inconsistent information. It posts feedback, or makes changes with the user's approval.

For more information, see [Request Reviewer](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md).

>[!NOTE]
>
>You can assign the Request Reviewer to a routing rule when the rule is created, but cannot assign it later. 

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## Ready to use AI Collaborators

<div class="preview">

The following AI Collaborators are ready to use. On the **Add Collaborator** page, in the **Ready to use** area, turn on the toggle for the collaborator you want to use.

### Context Summarizer {#context-summarizer}

The Context Summarizer summarizes changes to a Workfront Planning record and posts the summary to that record's connected projects. It keeps brief information flowing downstream so that context doesn't get scattered. It helps record managers and project managers keep the project team current without writing reports.

Requirements: A Workfront project and a Workfront Planning project must be connected to a Planning record. The Context Summarizer must be triggered to run.

For more information, see [Context Summarizer](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md).

### Production Specialist {#production-specialist}

The Production Specialist produces images in every size you need, so designers don't have to resize them manually. It resizes uploaded images to the specifications in the task's description.

Requirement: Users must assign the Production Specialist to a task or issue.

For more information, see [Production Specialist](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md).

### Version Comparer {#version-comparer}

The Version Comparer compares two versions of a document so project teams can move content faster instead of spotting differences by hand. It compares the latest document version with the previous version and comments with a summary of changes.

Requirement: The document must have more than one version.

For more information, see [Version Comparer](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md).

### Metadata Manager {#metadata-manager}

The Metadata Manager helps marketing teams find, tag, and label documents while work is in progress instead of later in the process. It suggests searchable image metadata, then applies it after user approval.

Requirement: The Metadata Manager is available when you upload a document. Users must trigger it from the toolbar.

For more information, see [Metadata Manager](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md).

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
