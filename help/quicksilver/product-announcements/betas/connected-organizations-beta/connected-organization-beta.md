---
product-area: betas
title: Connected organizations Capability Beta Program
description: 
author: Alina
feature: Product Announcements
role: User, Admin
recommendations: noDisplay, noCatalog
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Connected organizations capability beta program

>[!IMPORTANT]
>
>The Connected organizations capability is currently in closed beta phase and open to a small number of customers.
>
>The beta runs through the end of 2026. 
>
>For questions, contact your Adobe beta program manager.

The Connected organizations capability allows a company and its partners to collaborate on work when both organizations have purchased Adobe Workfront. 

For example, a client company may submit a request to their provider company for work to be done. 

Each company can keep working in their own Workfront instance, with their own users, permissions, and workflows. 

Work objects are mirrored between the two instances, and only the data both sides agree to share is synchronized.

The result is a shared view of requests, statuses, and decisions without additional guest logins, duplicate licenses, or long email threads.

## Overview of today's multi-organization workflow

When two companies both invested in Workfront, they should be able to work together without either one paying twice or moving into the other's system. 

Today, when the two companies work in two separate systems, their collaboration might include some of the following workflows: 

  * Requests and briefs travel through email threads that are hard to follow.

  * Handoffs are manual, with little auditability.

  * Working inside another company's system means guest logins, extra licenses, or both.

  * Multiple copies of files circulate, and no one is sure which is the source of truth.

  * Status is hard to follow, so account managers spend time building decks and scheduling update meetings.

## Overview of the Connected organization solution

When you use the Connected organization capability, the two companies continue to work in two separate systems, and their collaboration will include some of the following workflows: 

* Neither organization accesses an object in the other's instance.
* An object such as a request from the client organization is duplicated and published into the provider's instance.
* Only the metadata configured for synchronization is kept up to date between the two copies. 
* Each company manages its own users, permissions, and workflows beyond that object.

The guiding principle is to share the minimum needed to get the work done, and to keep everything else confidential.

<table>
<tbody>
<tr class="odd">
<td><strong>What is shared</strong></td>
<td><strong>What stays private</strong></td>
</tr>
<tr class="even">
<td><ul>
<li><p>Briefs and request details</p></li>
<li><p>Agreed deadlines and milestones</p></li>
<li><p>Review comments</p></li>
<li><p>Approval decisions</p></li>
<li><p>Final approved assets</p></li>
</ul></td>
<td><ul>
<li><p>Relationships with other clients or other agencies</p></li>
<li><p>Financials, rates, and what is charged to the client</p></li>
<li><p>Resource planning and capacity</p></li>
<li><p>Internal project structure, tasks, and any fields not selected for sharing</p></li>
</ul></td>
</tr>
</tbody>
</table>

## Features available in beta

The first phase of the beta program allows you to connect the two instances and kick off work.

|                                   |                                                                                                                                                                                                                                                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Feature**                       | **What it does**                                                                                                                                                                                                                                                                                                                      |
| **Connected organizations**       | Links the two Workfront instances between the two organizations. During the beta, Adobe configures the connection. A self-serve setup is currently under development.                                                                                                                                                                                               |
| **Request forms**                 | The client company creates a request form, publishes it, and shares it with a provider company from the form's Share settings.                                                                                                                                                                                                           |
| **AI-assisted request intake**    | The client's requestor can use the AI form-filling capability to type a prompt and attach files instead of filling out a long form. The system maps that content to the form fields and shows the mapping for review. The requestor accepts the result and submits the form.                                          |
| **Mirrored requests**             | The submitted request appears in the provider company's Requests area as a read-only copy, including custom field values.                                                                                                                                                                                                                        |
| **Request-to-project conversion** | The provider converts the request into a project and selects the portfolio, program, and template to kick off the work. The new object in the provider's instance is linked back to the client's original request. The details of the actual work on the provider's side is not visible to the requesting company.                                                                                                                         |
| **Two-way comments**              | Comments on the request are visible on both sides and arrive almost immediately, so both parties can work toward agreement in one place.                                                                                                                                                                                              |
| **Request acceptance**            | Once both sides agree, the provider accepts the request and the client can see that it has been accepted.                                                                                                                                                                                                                                   |
| **AI-drafted status updates**     | When a requestor asks for status in a comment, the provider can use AI commands to quickly and consistently generate a draft reply. <br> The draft includes information from the  objects connected to the request, such as Planned Completion date, Condition, and hours logged against Planned Hours. <br> It is a summary of the most important information, not a field-by-field export. A person reviews and edits it before sending a response to the client. |

## Participate in the beta

Talk with your Adobe beta program manager to participate in the beta. 

### What we ask of participants

  * Join a weekly feedback call.

  * Set aside about one hour per week for hands-on testing on your own. Live working sessions on the call are an option.

  * Bring both the partners' perspectives to the meetings, where possible.

  * Identify the Workfront environments to connect, and provision admin accounts for a small number of Adobe engineers so they can validate the connection.

### What we want to learn

  * Is mirroring an object and syncing only selected data the right sharing model? Is it flexible enough for each side?

  * Is the phase sequencing right, or should a later capability come sooner?

  * What touchpoints are missing from the collaboration?

  * How should field naming and mapping work between the two instances? 
  
    Today, the form and request are owned by the client, and the provider sees them read-only with the client's field names.

  * What does IT need to approve and administer a connection?

## End-to-end workflow

This section describes the workflow for two parties engaged in this integration.

We are using a client and provider workflow as examples. 

The workflow includes the following steps:

1. [Create an instance connection](#1-create-an-instance-connection)
1. [Acknowledge the connection](#2-acknowledge-the-connection)
1. [Share a request form with the connected organization](#3-share-a-request-form-with-the-connected-organization)
1. [Submit a request](#4-submit-a-request)
1. [Review the request and create a project](#5-review-the-request-and-create-a-project)
1. [Collaborate in the cross-company conversation](#6-collaborate-in-the-cross-company-conversation)

### Before you begin

* You must be a System administrator with full access to the **Setup** area in both instances.
* The requesting instance needs the unique customer **GUID** of the receiving instance.
* The form you want to share must be published.

### 1. Create an instance connection

Set up the following in the requesting instance (the client):

1. Log in to the client's environment, and go to **Setup** > **Instance connections**. The page lists all connections and is empty if none exist yet.
1. Click **Create connection**.
1. In the **Create connection** box, add the **Receiving instance GUID**. It is a required field.
1. (Optional) Set an **Expiration date**. The connection stops working after this date.
1. Click **Create connection**.
  
    The new connection displays in the list of connections with the status **Pending**.
1. Select the new connection, to see its details.

    >[!TIP]
    >
    >A pending connection shares nothing. The receiving instance must acknowledge it first.


### 2. Acknowledge the connection

Set up the following in the receiving instance (the provider):

1. Log in to the provider's instance and go to **Main Menu** > **Setup** > **Instance connections**.
1. Click the name to open the connection from the receiving instance. A banner displays the following message: **An instance wants to connect to yours. Choose at least one eligible recipient, then acknowledge the connection. Nothing is shared until you do.**
1. Under **Eligible recipients**, open the **Search groups and users** list and choose who can receive work from the requesting instance. You can pick groups and individual users. <!--asking Anna K if this should be teams and users, instead of groups; it's groups in the UI-->
1. Click **Acknowledge** to accept the connection, or click one of the following:

    * **Decline** to refuse the connection.
    * **Close** to leave it pending.

    A "Changes saved" message appears, and the connection status changes to **Active**. The list now shows the eligible recipients, the created date, and the expiration date.

    >[!TIP]
    >
    >**Acknowledge** stays dimmed until you choose at least one eligible recipient.

### 3. Share a request form from the requesting organization

From the the client's Workfront instance: 

1. Go to **Main Menu** > **Requests** and click **Request forms**.
1. Open the published form you want to share. 
1. Click **Share**. 

    Notice the following tabs inside the **Share** box:
    
    * **Internal sharing**
    * **Public sharing**
    * **Connected organizations**
1. Open the **Connected organizations** tab.
1. In the **Organization** field, select the connected provider's instance.
1. In the **Users and groups** field, choose who in that organization can use the form. Add users and groups. 
1. Click **Save**.

  A **Your changes are successfully saved** message confirms the share. <!--need to submit a UI text change - remove "successfully"-->

### 4. Submit a request 

As a user in the client's instance, submit a request by doing the following: 

1. Log in the client's Workfront instance, and go to **Main Menu** > **Requests**. 

    The **Submit a new request** page lists recent forms, including the one you just shared.
    
    A note at the top displays **Cross-company request: Requests submitted with this form are visible to the connected organization.**
1. Fill in the form manually, or use **Fill form** to have AI do it for you. 
1. (Optional) To use Fill form, do the following: 

   1. Click **Fill form**.
   1. Describe your request, paste a related email, or click **Attach files** to upload a file. AI finds the relevant details and applies them to the form.
   1. Click **Apply to form**. A progress bar shows **Filling your form** while field values are generated. 
   1. To skip the AI step, click **Skip**.
1. Review the generated values and edit anything that needs changing.
1. Click **Submit** to submit the request.

    A **Request submitted successfully** message displays with a **View your request** link. 
    
    The new request is added to the request list with the form name and a status of **New** on both the client's and the provider's instance.

    >[!TIP]
    >
    >AI responses can be inaccurate. Always double-check the filled values before you submit.

    The created request is read-only on the provider's instance. 

### 5. Review the request and create a project

1. Log in the provider's Workfront instance and go to **Main Menu** > **Requests**. 

  The incoming request displays in the list. 
  
  The **Type** of the request is marked as **External: < name of the client's instance >**, which marks it as coming from the connected organization.

1. Open the request. A **Shared with: < name of the client's instance >** badge displays next to the title, and the comments panel shows the following **Cross-company conversation** notice: **This discussion is visible to < name of the client's organization >.**
1. Review the request information and the form answers. 
1. Click the **More** menu to the right of the request name, then **Create object**. 
1. In the **Create object** dialog, update the following fields:
   * **Action**: Select an action from the menu. For example, **Create a single project**
   * **Project template**: Select an available template. 
   * **Project owner**: Add a project owner. 
   * **Module**: Choose an product where the object will display. If you choose **Workflow**, a project is created in provider's instance of Workfront. 
   * **Custom forms**: Attach custom forms, if needed.
   * **Portfolio** and **Program**: Add portfolios or programs for the new project. 
1. Click **Create**.

    The request in the provider's instance now links to the new project, and the request's status changes to **In Progress**, if the project is in a status of Current. The requesting instance of the client sees the status change on its own copy of the request.

### 6. Collaborate in the cross-company conversation

Users in both organizations can comment on their respective requests. The **Cross-company conversation** banner is a reminder that everything written here is visible to the other organization.

Do one of the following: 

1. To ask for an update from the client's instance: 

    1. Open the request and go to the **Comments** panel.
    1. Click **New comment**, type your message, and click **Submit**.

1. To update the request from the provider's instance: 

    1. Open the request. The new comment is highlighted with a **New** label.
    1. Click **Reply**, write the response, and click **Submit**. 

1. To follow up from the client's instance: 

    1. Open the request. The provider's reply appears under the original comment.
    1. Click **Like** to acknowledge it, or **Add reply** to continue the discussion.




<!--
### Client's workflow

As a requestor in the client's organization, you can do the following:  

1. Create or ask an administrator to create a request form, publish it, and share it with the connected provider's organization.

2. Open the published form from the Requests area, enter a prompt, and attach any files.

3. Review how the content maps to the form fields, accept, and submit.

### Provider's workflow

As a work manager in the provider's organization, do the following: 

1. Receive the request in your Requests area as a read-only copy.

2. Discuss the request through comments until both sides are aligned, then accept it.

3. Convert the request into a project, choosing the portfolio, program, and template, if needed.

4. Choose which project fields are mirrored back to the client's request. 

5. Answer status questions in comments, or generate a draft status update, review it, and publish to your request. It will also display on the client's original request. 

    From that point on, the request on the provider's side acts as a replica of the client's original request, so comments and agreed-upon data stay in sync.
-->

## Security and governance

Keeping each organization's data protected is a core design requirement. 

One of the baselines we want the beta to establish is how easily IT and security teams can approve and administer a connection between instances.

The following are benefits of the connected organization workflow: 

  * **No cross-instance access**: No users from the partner organization are needed in your instance, so there are no guest logins and no additional licenses.

  * **Minimum necessary sharing**: Only the data configured for sync is shared. Everything else stays in its originating instance.

  * **Independent controls**: Each organization keeps its own users, permissions, and workflows.

  * **Team-level scoping**: Requests are intended to reach only the agency teams set up to work with that client, using existing Workfront access controls.

## Roadmap outlook

The phases below describe our current development and release plan. Sequencing may change based on what we learn during the beta phase. Later phases are not commitments.

<table>
<tbody>
<tr class="odd">
<td><strong>Phase</strong></td>
<td><strong>Focus and planned capabilities</strong></td>
<td><strong>Status</strong></td>
</tr>
<tr class="even">
<td><strong>Phase 1</strong></td>
<td>Connect instances and kick off work: request forms, AI-assisted intake, mirrored requests, project conversion, comments, and status drafting.</td>
<td>In beta</td>
</tr>
<tr class="odd">
<td><strong>Phase 2</strong></td>
<td><ul>
<li><p>Review and approval using Frame and the unified review and approval experience</p></li>
<li><p>Pending reviews appear in Workfront or Frame, wherever the stakeholder works</p></li>
<li><p>Annotations stay tied to the working file so creative teams see feedback in one place</p></li>
</ul></td>
<td>Planned</td>
</tr>
<tr class="even">
<td><strong>Phase 3</strong></td>
<td><ul>
<li><p>Task-based work assignment in addition to requests</p></li>
<li><p>More automated status, informed by shared or unshared fields</p></li>
<li><p>A new deliverable object type, with metadata defined during briefing and inherited by the final approved asset</p></li>
<li><p>Direct delivery of approved final assets into the brand's AEM, reducing manual metadata entry</p></li>
</ul></td>
<td>Planned</td>
</tr>
<tr class="odd">
<td><strong>Phase 4</strong></td>
<td><ul>
<li><p>Shared context between partners</p></li>
<li><p>Use of Adobe Brand Intelligence <!--by the agency--> before review, with access controlled by team</p></li>
<li><p>Context-informed capabilities such as estimating</p></li>
</ul></td>
<td>Long term</td>
</tr>
</tbody>
</table>






<!--

Original pdf from team:

**ADOBE WORKFRONT | BETA PROGRAM**

**Agency Brand Connectors**

Product overview for beta participants

# **Overview**

Agency Brand Connectors lets a brand and its agency collaborate on work when both organizations run Adobe Workfront. Each side keeps working in its own Workfront instance, with its own users, permissions, and workflows. Work objects are mirrored between the two instances, and only the data both sides agree to share is synchronized.

The result is a shared view of requests, status, and decisions without guest logins, duplicate licenses, or long email threads.

# **The challenge this addresses**

When a brand and an agency are both invested in Workfront, they should be able to work together without either one paying twice or moving into the other's system. Today the collaboration usually looks like this:

  - Requests and briefs travel through email threads that are hard to follow.

  - Handoffs are manual, with little auditability.

  - Working inside a partner's system means guest logins, extra licenses, or both.

  - Multiple copies of files circulate, and no one is sure which is the source of truth.

  - Status is hard to see, so producers and account managers spend time building decks and scheduling update meetings.

# **How it works: the sharing model**

Neither organization accesses an object in the other's instance. Instead, an object such as a request is duplicated and published into the partner's instance, and only the metadata configured for sync is kept up to date between the two copies. Each side manages its own users, permissions, and workflows downstream of that object.

The guiding principle is to share the minimum needed to get the work done, and to keep everything else confidential.

<table>
<tbody>
<tr class="odd">
<td><strong>What is shared</strong></td>
<td><strong>What stays private</strong></td>
</tr>
<tr class="even">
<td><ul>
<li><p>Briefs and request details</p></li>
<li><p>Agreed deadlines and milestones</p></li>
<li><p>Review comments</p></li>
<li><p>Approval decisions</p></li>
<li><p>Final approved assets</p></li>
</ul></td>
<td><ul>
<li><p>Relationships with other clients or other agencies</p></li>
<li><p>Financials, rates, and what is charged to the client</p></li>
<li><p>Resource planning and capacity</p></li>
<li><p>Internal project structure, tasks, and any fields not selected for sharing</p></li>
</ul></td>
</tr>
</tbody>
</table>

# **Features available in the beta**

The first phase of the beta covers connecting two instances and kicking off work.

|                                   |                                                                                                                                                                                                                                                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Feature**                       | **What it does**                                                                                                                                                                                                                                                                                                                      |
| **Connected organizations**       | Links a brand instance and an agency instance. During the beta, Adobe configures the connection. A self-serve setup is being worked on.                                                                                                                                                                                               |
| **Request forms**                 | The brand creates a request form, publishes it, and shares it with a connected organization from the form's Share settings.                                                                                                                                                                                                           |
| **AI-assisted request intake**    | The requester types a prompt and attaches files instead of filling out a long form. The system maps that content to the form fields and shows the mapping for review. The requester accepts the result and submits. This uses Workfront's existing form-filling technology.                                                           |
| **Mirrored requests**             | The submitted request appears in the agency's request area as a read-only copy, including custom field values.                                                                                                                                                                                                                        |
| **Request-to-project conversion** | The agency converts the request into a project and selects the portfolio, program, and template. The new object is linked back to the request. Downstream work on the agency side is not visible to the brand.                                                                                                                        |
| **Two-way comments**              | Comments on the request are visible on both sides and arrive almost immediately, so both parties can work toward agreement in one place.                                                                                                                                                                                              |
| **Request acceptance**            | Once both sides agree, the agency accepts the request and the brand sees that it has been accepted.                                                                                                                                                                                                                                   |
| **AI-drafted status updates**     | When a brand asks for status in a comment, the agency can use a slash command to generate a draft reply. The draft draws on connected objects, such as planned completion date, condition, and hours logged against hours planned. It is a summary, not a field-by-field export, and a person reviews and edits it before publishing. |

# **End-to-end workflow**

## **Brand side**

1.  Create a request form, publish it, and share it with the connected agency.

2.  Open the published form, enter a prompt, and attach any files.

3.  Review how the content maps to the form fields, accept, and submit.

## **Agency side**

1.  Receive the request in the request area as a read-only copy.

2.  Discuss the request through comments until both sides are aligned, then accept it.

3.  Convert the request into a project, choosing the portfolio, program, and template.

4.  Choose which project data is mirrored back to the brand.

5.  Answer status questions in comments, or generate a draft status update, review it, and publish.

From that point on, the request on the agency side acts as a replica of the request on the brand side, so comments and agreed data stay in step.

# **Security and governance**

Keeping each organization's data protected is a core design requirement, and one of the baselines we want the beta to establish is how easily IT and security teams can approve and administer a connection between instances.

  - **No cross-instance access.** No users from the partner organization are needed in your instance, so there are no guest logins and no additional licenses.

  - **Minimum necessary sharing.** Only the data configured for sync is shared. Everything else stays in the originating instance.

  - **Independent controls.** Each organization keeps its own users, permissions, and workflows.

  - **Team-level scoping.** Requests are intended to reach only the agency teams set up to work on that brand, using existing Workfront access controls.

# **Roadmap**

The phases below describe our current plan. Sequencing may change based on what we learn in the beta, and later phases are not commitments.

<table>
<tbody>
<tr class="odd">
<td><strong>Phase</strong></td>
<td><strong>Focus and planned capabilities</strong></td>
<td><strong>Status</strong></td>
</tr>
<tr class="even">
<td><strong>Phase 1</strong></td>
<td>Connect instances and kick off work: request forms, AI-assisted intake, mirrored requests, project conversion, comments, and status drafting.</td>
<td>In beta</td>
</tr>
<tr class="odd">
<td><strong>Phase 2</strong></td>
<td><ul>
<li><p>Review and approval using Frame and the unified review and approval experience</p></li>
<li><p>Pending reviews appear in Workfront or Frame, wherever the stakeholder works</p></li>
<li><p>Annotations stay tied to the working file so creative teams see feedback in one place</p></li>
</ul></td>
<td>Planned, next</td>
</tr>
<tr class="even">
<td><strong>Phase 3</strong></td>
<td><ul>
<li><p>Task-based work assignment in addition to requests</p></li>
<li><p>More automated status, informed by shared or unshared fields</p></li>
<li><p>A new deliverable object type, with metadata defined during briefing and inherited by the final approved asset</p></li>
<li><p>Direct delivery of approved final assets into the brand's AEM, reducing manual metadata entry</p></li>
</ul></td>
<td>Planned, next</td>
</tr>
<tr class="odd">
<td><strong>Phase 4</strong></td>
<td><ul>
<li><p>Shared context between brand and agency</p></li>
<li><p>Use of Adobe Brand Intelligence by the agency before review, with access controlled by team</p></li>
<li><p>Context-informed capabilities such as estimating</p></li>
</ul></td>
<td>Longer term</td>
</tr>
</tbody>
</table>

# **Participating in the beta**

## **What we ask of participants**

  - Join a weekly feedback call.

  - Set aside about one hour per week for hands-on testing. Live working sessions on the call are an option if time is tight.

  - Bring both the brand and the agency perspective where possible.

  - Identify the Workfront environments to connect, and provision admin accounts for a small number of Adobe engineers so they can validate the connection.

## **What we want to learn**

  - Is mirroring an object and syncing only selected data the right sharing model, and is it flexible enough for each side?

  - Is the phase sequencing right, or should a later capability come sooner?

  - What touchpoints are missing from the collaboration?

  - How should field naming and mapping work between brand and agency instances? Today, the form and request are owned by the brand, and the agency sees them read-only with the brand's field names.

  - What does IT need to approve and administer a connection?

The beta runs through the end of the year. For questions or blockers, contact your Adobe beta program manager.


-->