---
product-area: documents
navigation-topic: approvals
title: Update Workfront Fusion scenarios for unified review and approval
description: Inventory, classify, and remediate Workfront Fusion scenarios built on legacy Workfront Proofing as your organization adopts Adobe cloud storage and unified review and approval.
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Update Workfront Fusion scenarios for unified review and approval

When your organization moves to Adobe cloud storage, some Workfront Fusion scenarios need updates to work with projects that use Adobe cloud storage. Scenarios that use Workfront Proof, create projects, or work with documents are the most likely to be affected. Scenarios that work only with projects on legacy Workfront storage keep working as they do today.

The Fusion migration assessment skill reads your scenarios through the Adobe Workfront Fusion MCP server and tells you which ones need changes and what to do next. You use it in a supported AI agentic platform, such as Claude, ChatGPT, or Copilot.

Run the assessment before your Workfront administrator turns on Adobe cloud storage for the groups whose projects your scenarios use. This gives you time to update affected scenarios first.

For a summary of what changes when your organization moves to Adobe cloud storage, see [Move to Workfront on Adobe cloud storage](/help/quicksilver/review-and-approve-work/workfront-storage.md).

## Prerequisites

Before you can use the skill, you must:

* Connect Fusion to your AI agentic platform using the Adobe Workfront Fusion MCP server. For information, see [Configure the Adobe Workfront Fusion MCP server](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server) in the Workfront Fusion documentation.
* Have an active Adobe Workfront Fusion license and access to the Fusion organization you want to review.
* Have a Fusion user role and team roles that grant access to the scenarios you want to review.
* Have access to an MCP-compatible AI agentic platform that supports skills, such as Claude, ChatGPT, or Copilot.

>[!IMPORTANT]
>
>The skill only reads your scenarios. It doesn't create, run, update, or delete them.


## Install the skill

Install the skill once in your AI agentic platform, then start a new conversation to use it.

* **Claude**: Upload the skill file in Customize > Skills. For more information, see [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills) in the Claude documentation.
* **ChatGPT**: Upload the skill in Plugins > Skills. For more information, see [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) in the ChatGPT documentation.
* **Copilot**: Add the skill to your Copilot agent or workspace. For more information, see the following articles:
   * [Add existing skills to your agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) in the Microsoft Copilot Studio documentation
   * [Adding agent skills for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) in the GitHub Copilot documentation

To confirm the skill is installed, ask the agent to list its available skills.

## What you can do with the skill

After you install the skill, ask the agent to review your scenarios in natural language. You can use the skill to:

* **Review a single scenario.** Find out whether a scenario is affected, why, and how to fix it. We recommend starting with one scenario.
* **Review all of your scenarios.** Get a summary that groups your scenarios by how much attention they need, so you can plan the work.
* **Find scenarios that use Workfront Proof.** These scenarios are the most likely to need a rebuild.
* **Get clear next steps.** For each affected scenario, the skill explains whether to update it, rebuild it, or replace it with a native feature such as approval templates.
* **Check new scenarios as you build them.** Review scenarios you create in the future to make sure they'll work with Adobe cloud storage and unified review and approval.

### Example prompts

* *Use the Fusion migration assessment skill to review my active scenarios and tell me which ones need changes before we move to Adobe cloud storage.*
* *Which of my scenarios use Workfront Proof?*
* *What does this scenario need before it can work with Adobe cloud storage projects?*

If you have access to more than one Fusion organization, you can switch organizations during the conversation. Ask the agent to list your organizations, then ask it to switch to the one you want to review. For example: _Switch to the Marketing Operations organization_.

When you rebuild a scenario, we recommend using the Adobe Workfront Unified Review and Approvals connector. For more information, see [Adobe Workfront Unified Review and Approvals modules](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules) in the Workfront Fusion documentation.

>[!NOTE]
>
>Sometimes the skill can't determine the next steps for a scenario. When that happens, contact Workfront Customer Support. Tell them that you used the Fusion migration assessment skill, and include the skill's findings for that scenario.

## Download the skill

<!--
TODO: Replace with the final link to the skill file once it's published on the help site.
-->

[Download the Fusion migration assessment skill](PLACEHOLDER-LINK)

## Related articles

* [Configure the Adobe Workfront Fusion MCP server](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [Move to Workfront on Adobe cloud storage](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [Unified review and approval overview](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [Get started with unified review and approval](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
