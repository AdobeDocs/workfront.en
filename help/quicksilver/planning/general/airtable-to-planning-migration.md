---
title: Migrate from Airtable to Workfront Planning with CX Enterprise Coworker
description: You can move an Airtable base into Adobe Workfront Planning by using Adobe CX Enterprise Coworker. Coworker reads your base, proposes how its structure maps to Planning, builds a matching workspace, and loads your data into it. You review the plan and approve each change before it is made.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-14T20:15:30.359Z'
TQID: 'https://experienceleague.adobe.com/sbbvb1V9vuwmJI88eASryDKMy2m-e48IY34u8K5qFiI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---

# Migrate from Airtable to Workfront Planning with CX Enterprise Coworker

<!-- add to TOC and miniTOC-->
<!--below - from Claude, not edited yet, as of D ec 18, 2026-->

## Overview

You can move an Airtable base into Adobe Workfront Planning by using the Airtable Migration plugin for Adobe CX Enterprise Coworker. Coworker reads your base, proposes how its structure maps to Planning, builds a matching workspace, and loads your data into it. You review the plan and approve each change before it is made.

Coworker converts Airtable content to Planning as follows:

* **Base:** becomes a Planning workspace.
* **Tables:** become record types.
* **Fields:** become fields on the matching record type. Single-select fields keep their original options. Dates become date fields, Budget becomes a currency field, Estimated Hours becomes a number field, and long-text fields such as Goal stay long text.
* **Records:** are loaded into the matching record types.
* **Linked records:** become Planning connections. Airtable stores each link on both tables, so Coworker creates each relationship once and skips the duplicate reverse fields.

Coworker loads data in this order: workspace, record types and fields, records, and then connections. When it finishes, it compares record counts for each table and spot-checks records.

Coworker has read-only access to your Airtable base. It does not change or delete anything in Airtable.

The example in this article migrates a spring product launch base with four tables (Team, Channels, Campaigns, and Deliverables) and 33 records.

### Access requirements

* A Workfront administrator must complete the one-time setup in this article.
* You need an Airtable account that can access the base you want to migrate and can create a personal access token.
* You need permission to create workspaces in Workfront Planning.

### Limitations

* Airtable is the only supported source. Migration from monday.com is listed as coming soon.
* Coworker does not do a separate record-by-record comparison against Airtable. Review your data after the migration finishes.
* Currency fields use USD if Coworker can't determine the currency code from the Airtable setting.

## Complete the one-time setup

Complete these two steps before your first migration. You don't need to repeat them for later migrations.

### Allow write tools

An administrator completes this step once for each Workfront instance. Without write tools, Coworker can read Workfront but can't create anything.

1. In Workfront, go to **Setup** > **System** > **Preferences**.
2. In the **Coworker & MCP preferences** section, turn on **Write MCP tools**.
3. Select **Save**.

### Install the Airtable Migration plugin

Each user installs the plugin once. Alternatively, an administrator can install it once for the whole organization.

1. In Workfront, open the app switcher and select **Coworker**.
2. Go to **Customizations** > **Plugins**.
3. Search for **Airtable**.
4. Install the **Airtable Migration** plugin. Once it's installed, its card shows a **Remove** button.
5. (Optional) To install the plugin for your whole organization, an administrator selects the **Org** tab at the top of the page and installs it there instead of on the **User** tab.

## Migrate your Airtable base

### Step 1: Start the migration

1. In Workfront Planning, go to the **Workspaces** page and select **Create workspace**.
2. Select **Migrate data**.
3. In the **Migrate data from another tool** dialog, select **Airtable**, and then select **Start**.

Coworker opens in a panel next to the page.

### Step 2: Connect Airtable

Coworker needs a personal access token that gives it read-only access to your base.

1. In the **Connect Airtable** dialog, select **Create a token in Airtable**. Airtable Builder Hub opens in a new tab.
2. In Builder Hub, select **Create token**.
3. In the **Name** field, enter a name for the token, for example `Workfront Planning read access`.
4. Under **Access**, select **Add a base** and add only the base you want to migrate.
5. Under **Scopes**, select **Add a scope** and add both of these scopes:
   * `data.records:read` to read your records
   * `schema.bases:read` to read the structure of your base
6. Select **Create token** and copy the token.
7. Return to Workfront, paste the token in the **Personal access token** field, and select **Connect and start**.

Coworker saves the token in your Coworker secrets and begins reading your base.

### Step 3: Review the plan

Coworker lists your Airtable bases, inventories the tables and record counts, and then proposes a plan. In the example, it found all four tables and 33 records.

Before it changes anything, Coworker summarizes how it will map your base to Planning and asks where to load the data.

1. Review the proposed mapping of tables, fields, and links.
2. In the **Workspace** question, select one of these options:
   * **New workspace:** creates a workspace named after your base and uses the mapping as shown.
   * **Existing workspace:** loads the data into a workspace that you name.
   * **Change mapping:** lets you describe changes to the mapping first.
3. Select **Submit**.

You can also type a clarifying question or tell Coworker to do something different in the message box.

### Step 4: Approve changes

Coworker builds the workspace after you submit your answer. It asks permission once for each new kind of change, for example creating record types and creating records.

1. When a **Coworker needs your permission to perform the following operation** card appears, review the operation.
2. Select the check mark to approve it, or select the X to decline it.
3. Repeat for each card that appears until Coworker finishes.

If a step fails, Coworker retries it. In the example, date fields failed on format, and Coworker retried them along with the connection fields.

## Verify the results

When the migration finishes, Coworker reports what moved. The summary includes a table that compares the record count for each Airtable table with the number of records created in Planning, and notes on how fields and links were mapped.

1. In the summary, select **Open workspace**.
2. Open each record type and confirm that the records, field values, and connections look correct. For example, in the Campaigns record type, check that Status, Budget, Goal, Launch Date, Owner, Channels, and Deliverables came through.
3. Compare the counts to your Airtable base. In the example, Team had 6 records, Channels 7, Campaigns 5, and Deliverables 15, and all of them were created.

Your Airtable base is now ready to plan in Workfront.
