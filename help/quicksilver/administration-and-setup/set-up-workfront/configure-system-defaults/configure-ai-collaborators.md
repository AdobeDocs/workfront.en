---
user-type: administrator
product-area: system-administration;setup
navigation-upperic: configure-locations
title: Configure AI Collaborators
description: As an Adobe Workfront administrator, you can configure AI Collaborators and assign them to projects and tasks.
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: c38801ee-9750-4ffb-a912-cdcccfc7c60a
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Configure AI Collaborators

<!--
becky check me: Added the Preview notice below because this article now has highlighted content for the new Add Collaborator page. Confirm the Preview and release dates and remove the notice and the preview highlighting when the feature is GA.
-->

<div class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers.</div>

AI Collaborators are a way to onboard AI agents into your projects, tasks, and issues. You can configure an AI Collaborator, then assign it as you would a user.

For example, you can configure a reviewer-type AI Collaborator with brand guidelines, then assign that collaborator to review a document.

Available AI Collaborator types include:

* AI Reviewer: Create a collaborator using brands or Adobe Brand Intelligence, then assign the collaborator as a reviewer on assets.

   For more information, see [Get started with the Workfront AI Reviewer](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/wf-ai-reviewer.md).

* Work Agent: Create a collaborator powered by Adobe CX Coworker, use a prebuilt collaboratr, or connect an agent from a supported external platform, then assign the collaborator to a task or issue to complete work items.

   For more information, see [Use Work Agents](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

   For more information on Adobe CX Enterprise Coworker, see [Overview of CX Enterprise Coworker in Workfront](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md).

Licenses used by AI Collaborators are not billed. If your organization has 200 Workfront licenses and creates an AI Collaborator, 201 licenses are then in use, but only 200 are billed.

* Project Coordinator: An out-of-the-box collaborator that monitors project status and sends project updates, without needing to configure an external agent.

   For more information, see [Use the Project Coordinator collaborator](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

<!--
becky check me: Added the next section to describe the new Add Collaborator page, based on screenshots. Please check:
1. The page title (Add Collaborator) and the three group names: Custom Collaborators, Adobe Native Collaborators, Ready to use.
2. The card names: Review agent, Project coordinator, Intake coordinator, CX Coworker. The Production environment sections still use the names AI Reviewer, Work Agent, and Project Coordinator. Confirm the terms to use for each environment. Work Agent is not a term in Preview, so the Preview sections do not use it.
5. Added Production environment and Preview environment sections to each procedure, because the new UI is in Preview only. Confirm the heading names and that the Production steps still match the product.
3. The Ready to use collaborators: Metadata Manager, Production Specialist, Version Comparer, Context Summarizer. Confirm whether these are live and whether more display below the screenshot (for example, Resource PTO Detector).
4. What the Ready to use toggle does (creates the collaborator? requires a name, access level, and groups?). The screenshot shows only On/Off toggles.
-->

<div class="preview">

In the Preview environment, the **Add Collaborator** page replaces the selection of a collaborator type (Reviewer, Work agents, or Project coordinator) followed by **Continue** that is used in the Production environment. The page organizes the options into the following areas:

* **Custom Collaborators**: Connect an agent from another platform (**Connect a third party agent**) or connect an agent that you built in Adobe Agent Builder (**Connect a custom agent**).
* **Adobe Native Collaborators**: Select one of the collaborators that Adobe provides: **Review agent**, **Project coordinator**, **Intake coordinator**, or **CX Coworker**. Each card shows the type of work the collaborator does, such as Reviews, Projects, or Tasks/issues.
* **Ready to use**: Turn on a prebuilt collaborator, such as Metadata Manager, Production Specialist, Version Comparer, or Context Summarizer, with a toggle.

For descriptions of the prebuilt collaborators, see [Configure prebuilt AI Collaborators](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

</div>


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
   <td><p>[!UICONTROL Standard]</p>
  </tr> 
  <tr> 
   <td>Access level configurations</td> 
   <td>[!UICONTROL System Administrator] or Group Administrator</span></td> 
  </tr> 
  </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisites

* [For AI Reviewers](#for-ai-reviewers)
* [For Work Agents](#for-work-agents)

### For AI Reviewers:

* Your organization must have a signed Adobe Gen AI Agreement on file. 

   For more information, see [Sign the Adobe Gen AI agreement](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#sign-the-adobe-gen-ai-agreement) in the article AI Assistant in Workfront.
* You must have configured a brand in Workfront before you can use it for an AI Reviewer.

   For instructions, see [Create and manage brands for the AI Reviewer](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-a-brand.md).
* To use Adobe Brand Intelligence for an AI Reviewer, your organization must use the unified review and approval experience in Workfront.

   For more information, see [Get started with unified review and approval](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md).

### For Work Agents

The prerequisites depend on the agent's origin:

* Adobe Native: To use the CX Enterprise Coworker collaborator, your organization must have Adobe CX Enterprise Coworker enabled. You do not need to configure an agent in an external platform or provide external-platform credentials.
* External platform or custom agent: Configure the agent in the platform you plan to connect before creating the Work Agent in Workfront.

>[!NOTE]
>
>We aim to connect with any agent provider, so if the provider you are using is not currently compatible with Work Agents, please reach out to your account team for assistance.

## Create a new AI Reviewer

AI Reviewers can be configured to use Workfront brands, or Adobe Brand Intelligence.

* **Brands**: Brands are created in Workfront. You can create brands in Workfront by uploading PDF files that contain your brand guidelines or by manually entering brand elements.
* **Adobe Brand Intelligence**: When an AI Collaborator reviews an asset using Adobe Brand Intelligence, you can view comments made by the AI Reviewer in Frame.io.


{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. In the Production environment, click **Reviewer**, then click **Continue**.

   Or

   <span class="preview">In the Preview environment, on the **Add Collaborator** page, under **Adobe Native Collaborators**, click **Review agent**.</span>

1. In the Collaborator Name field, enter a name for the collaborator. This is the name that appears in the list of available assignees on a task.
1. Select whether the collaborator will use a brand or Adobe Brand Intelligence for its reviews.
1. (Conditional) If the AI Collaborator will use a Brand, select the brand and brand guideline that it will use.
1. Click **Save**.

## Configure a Work Agent

Work Agents are agents that you can assign to tasks or issues in Workfront. You configure the Work Agent with a name, access level, and other details, and assign it to a task as you would assign a user. 

Because Work Agents are agents, their actions and abilities are configured where you configure your agents. Work Agents can be prebuilt Work Agents, agents that use Coworker, or can be from a supported external platform such as Copilot Studio, Claude, OpenAI, and IBM.

>Work Agents can be assigned to tasks or issues.

Licenses used by work agents are not billed. If your organization has 200 Workfront licenses and creates a Work Agent, 201 licenses are then in use, but only 200 are billed.

For a list of best practices when creating an agent to work as a Work Agent, see [Best practices for creating an agent for a Work Agent](#best-practices-for-creating-an-agent-for-a-work-agent).

* [Configure a Work Agent in the Production environment](#configure-a-work-agent-in-workfront)
* [Configure a collaborator in the Preview environment](#configure-a-collaborator-in-the-preview-environment)
* [Best practices for creating an agent for a Work Agent](#best-practices-for-creating-an-agent-for-a-work-agent)

### Configure a Work Agent in the Production environment {#configure-a-work-agent-in-workfront}

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. Select **Work agents**, then click **Continue**.
1. In the AI Collaborator Name field, enter a name for the collaborator. This is the name that appears in the list of available assignees on a task.
1. In the AI Collaborator description field, enter a description of the collaborator's purpose or the actions it performs.
1. In the Access Level field, select an access level for this collaborator. This access level controls what the collaborator can do, in the same way an access level controls what a user can do.
1. (Optional) In the Groups field, select the groups that the Work Agent will be associated with.

   >[!NOTE]
   >
   >If you are a group administrator, this field displays only groups that you are an administrator for. Group administrators must select at least one group.

1. In the **Choose agent's origin** area, select whether you want to use Adobe Native, connect an agent created in a common platform such as Copilot, or use a custom agent.
1. (Conditional) If you select Adobe Native, select the Collaborator you want to use: the CX Enterprise Coworker collaborator or a prebuilt AI Collaborator, such as Intake Coordinator. For more information about prebuilt collaborators, including descriptions, see [Configure prebuilt AI Collaborators](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >After you turn on a prebuilt AI Collaborator, it takes about 30 seconds to be provisioned. A spinner displays until the Collaborator is ready.

1. (Conditional) If you are using an agent from a common platform, enter authentication details for the agent's platform:

   |Platform|Required authentication|
   |---|---|
   |Claude Managed Agents|Anthropic API key<br>Agent ID<br>Environment ID|
   |Copilot Studio|Web channel secret|
   |IBM watsonx Orchestrate|Service URL<br>API Key<br> Agent ID|
   |OpenAI Agents|API key <br>Agent ID|
   |Writer Playbooks|API Key </br>Playbook ID|

1. Click **Test connection**. This lets you know whether the connection was set up correctly.
1. In the **After the Collaborator is finished with its work, it can** area, toggle on the actions that you want the collaborator to take. 

   * Send notification: The Agent makes a comment in the update stream, tagging the user that requested the work, assigned the Agent, or that owns the project. 
   * Upload text-based documents
   * Mark task complete
   * Write task fields: Select the forms and fields that the Agent can write to. 
   * Write project fields: Select the forms and fields that the Agent can write to. 

1. Click **Save**.

### Configure a collaborator in the Preview environment {#configure-a-collaborator-in-the-preview-environment}

<div class="preview">

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. On the **Add Collaborator** page, click the type of collaborator you want to configure:

   * To connect an agent from a platform such as Copilot Studio, Claude, OpenAI, IBM, or Writer, under **Custom Collaborators**, click **Connect a third party agent**.
   * To connect an agent that you built in Adobe Agent Builder, under **Custom Collaborators**, click **Connect a custom agent**.
   * To use a collaborator that Adobe provides, under **Adobe Native Collaborators**, click **CX Coworker** or **Intake coordinator**.

1. In the AI Collaborator Name field, enter a name for the collaborator. This is the name that appears in the list of available assignees on a task.
1. In the AI Collaborator description field, enter a description of the collaborator's purpose or the actions it performs.
1. In the Access Level field, select an access level for this collaborator. This access level controls what the collaborator can do, in the same way an access level controls what a user can do.
1. (Optional) In the Groups field, select the groups that the collaborator will be associated with.

   >[!NOTE]
   >
   >If you are a group administrator, this field displays only groups that you are an administrator for. Group administrators must select at least one group.

1. (Conditional) If you selected an Adobe Native collaborator, you do not need to provide external-platform credentials. For more information about the Adobe Native collaborators, including descriptions, see [Configure prebuilt AI Collaborators](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >After you turn on a prebuilt AI Collaborator, it takes about 30 seconds to be provisioned. A spinner displays until the Collaborator is ready.

1. (Conditional) If you selected **Connect a third party agent**, enter authentication details for the agent's platform:

   |Platform|Required authentication|
   |---|---|
   |Claude Managed Agents|Anthropic API key<br>Agent ID<br>Environment ID|
   |Copilot Studio|Web channel secret|
   |IBM watsonx Orchestrate|Service URL<br>API Key<br> Agent ID|
   |OpenAI Agents|API key <br>Agent ID|
   |Writer Playbooks|API Key </br>Playbook ID|

1. (Conditional) If you selected **Connect a third party agent** or **Connect a custom agent**, click **Test connection**. This lets you know whether the connection was set up correctly.
1. In the **Triggers** area, review when the collaborator starts on the tasks or issues it is assigned to. By default, the collaborator starts when it is assigned and the work is ready to start. To change this, click the **Edit** icon and select a trigger. For more information, click **How these triggers work**.
1. (Conditional) If you selected a third party or custom agent, in the **After the Collaborator is finished with its work, it can** area, toggle on the actions that you want the collaborator to take. 

   * Send notification: The Agent makes a comment in the update stream, tagging the user that requested the work, assigned the Agent, or that owns the project. 
   * Upload text-based documents
   * Mark task complete
   * Write task fields: Select the forms and fields that the Agent can write to. 
   * Write project fields: Select the forms and fields that the Agent can write to. 

1. Click **Save**.

</div>

For more information on Work Agents, including how to assign them to tasks, see [Use Work Agents](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

### Best practices for creating an agent for a Work Agent

You may find the following best practices helpful when creating an agent to use as a Work Agent in Workfront. To see best practices, click the section for the application where you are creating the agent.

+++ Claude

1. Navigate to the Claude Console at [platform.claude.com](https://platform.claude.com/).
1. Create an API key.
   1. Under API Keys, click **Create Key** in the upper-right corner.
   1. Provide a name and expiration date.
   1. Copy the key and save it somewhere safe and secure. You will need this key to configure the Work Agent in Workfront.

1. Create an environment.
   1. Under **Managed Agents** > **Environments**, click **Create Environment** in the upper-right corner.
   1. Provide a name and hosting type as applicable.
   1. Configure shared packages and metadata as needed. Environments can be reused across multiple agents and allow for shared packages and metadata.
      The environment ID appears below the environment name in the upper-left corner.

1. Create an agent.
   1. Under Managed Agents > Agents, click **Create Agent** in the upper-right corner.
   1. Provide a name, model, system prompt, skills, and tools as applicable. Be descriptive, because Work Agents pass task context through to this agent, which then executes the work.
     The agent ID appears below the agent name in the upper-left corner.

1. Configure the Work Agent in Workfront.
   1. Enter your API key, environment ID, and agent ID
   1. Click **Test Connection** to verify.

1. Assign the Work Agent to a Workfront task.
   1. The Work Agent fires after all predecessor tasks are complete.

+++
<!--
+++ Copilot Studio


+++
-->

## Configure a Project Coordinator

The Project Coordinator is an out-of-the-box collaborator that monitors project status and helps keep work on track. Unlike Work Agents, the Project Coordinator does not require you to configure an external agent.


{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. Click **New Collaborator** in the upper-right corner of the screen.
1. In the Production environment, select **Project coordinator**, then click **Continue**.

   Or

   <span class="preview">In the Preview environment, on the **Add Collaborator** page, under **Adobe Native Collaborators**, click **Project coordinator**.</span>

1. In the **AI Collaborator Name** field, enter a name for the Project Coordinator. This is the name that appears as the collaborator in your project.
1. (Optional) In the **AI Collaborator Description** field, enter a description of what the Project Coordinator does or its purpose.
1. In the **Access Level** field, select an access level for the Project Coordinator. This access level controls what the collaborator can do on projects, in the same way an access level controls what a user can do.
1. (Optional) In the **Groups** field, select the groups that the Project Coordinator will be associated with.

   >[!NOTE]
   >
   >If you are a group administrator, this field displays only groups that you are an administrator for. Group administrators must select at least one group.

1. In the **Coordinator actions** area, specify how the Project Coordinator sends project updates. The Project Coordinator must have permission to perform these actions. A Project Coordinator can also comment on the project and its tasks.

   Project updates can include a summary of progress, project health, overdue or at-risk tasks or approvals, and missing fields or assignments.

   * In the **Cadence** field, select whether the Project Coordinator sends updates daily or weekly.
   * (Conditional) If you selected weekly, in the **Day** field, select the day of the week that updates are sent.
   * In the **Time** field, select the time that updates are sent.
   * In the **Time zone** field, select the time zone for the update time.
   * In the **Who gets the update** field, select whether the update goes to the project owner or to project stakeholders. The default is the project owner.

1. Click **Save**.

After you save the Project Coordinator, add the **Project Coordinator** field to the project header in the layout templates that your users use. Users cannot assign a Project Coordinator to a project until the field is available in the header.

For instructions, see [Customize object headers using a layout template](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-object-headers.md).

For more information on the Project Coordinator, including how to assign it to projects, see [Use the Project Coordinator collaborator](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

## Manage AI Collaborators

You can edit, copy, and delete existing AI Collaborators. 

>[!NOTE]
>
>Group administrators can view and interact with only AI Collaborators associated with groups that they are administrators for. If other groups are also associated with a given AI Collaborator, a group administrator can view but not edit it.

{{step-1-to-setup}}

1. In the left navigation, click **AI Collaborators**.
1. (Conditional) To edit a Collaborator, click the name of the Collaborator you want to edit, make any edits in the Edit Collaborator window, and click **Save**.
1. (Conditional) To delete a Collaborator, click the Delete icon ![Delete icon](assets/delete-collaborator-icon.png) in the row of the AI Collaborator you want to delete, then click **Delete**.
