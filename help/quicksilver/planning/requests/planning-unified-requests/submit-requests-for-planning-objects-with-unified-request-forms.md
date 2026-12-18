---
title: Submit requests for Workfront Planning Objects Using a Unified Request Form
description: Submit a request through a unified request form, then track it, share it, and collaborate on it.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:00:48.388Z'
TQID: 'https://experienceleague.adobe.com/RZCtTXokbyKv5otyrUjQq9HyTq3tRpaxOlp8ntbRwCU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---

# Submit requests for Workfront Planning objects using a unified request form

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Submit a request through a unified request form, then track it, share it, and collaborate on it. For background, see Unified intake overview(unified-intake-overview.md).

## Who can submit a request

| User type | How they submit |
| --- | --- |
| System administrators | Any form |
| Standard users | Forms shared with them, forms they manage, or (for Planning forms) forms for record types they have access to |
| Light/Team and Free (contributor) users | Forms shared with them |
| External users (no Workfront account) | Only through a public link. They can't search for forms |

If you can't find a form, ask the form's owner to share it with you.

## Before you begin

- Make sure the form is published and shared with you, or that you have its public link.
- If you're a Workfront user, log in before you open an internal form.
- If you have a public link, open it while logged out. Public links open only for people who aren't logged in.

## Submit a request

1. Open the form in one of these ways:
   - Search for the form by name (not available to external users).
   - Open the form from a link shared with you.
   - Open the public link (external users).
2. Fill in the fields.
   - Complete all required fields.
   - If a field shows an error message, correct the value. Some fields have validation rules with a custom message.
   - Some fields might be read-only, have a default value, or appear only after you answer other fields. This is controlled by the form's logic.
3. Submit the form.

After you submit, Workfront creates the project, task, or issue configured for the form.

## What happens after you submit

- **Your access:** You automatically get Manage access to your request, or the access level the form's admin set. You can't remove your own Manage access.
- **Approvals:** If the form has approvers, the request goes to them for review. Only the designated approvers can approve it.
- **External submitters:** You can submit only. You don't get a Workfront account or access to the request.

## Track your request

1. Open the request list.
2. Find your request. You see requests you submitted and requests you've been given access to.
3. Check the **Status** column. It shows the exact status of the request, including custom statuses for issue requests.

You can filter, group, sort, and format the list by status. You can also add task fields as columns.

## Share a request

You can share a request with specific users, teams, roles, groups, or companies. You can share only at or below your own access level.

| Your access | You can share with |
| --- | --- |
| View | View |
| Contribute | View or Contribute |
| Manage | View, Contribute, or Manage |

1. Open the request.
2. Select **Share**.
3. Add the people, teams, roles, groups, or companies.
4. Choose an access level for each.
5. Save.

## Access levels for a request

| Level | You can |
| --- | --- |
| View | View and comment |
| Contribute | View, edit, and comment |
| Manage | Everything Contribute allows, plus delete the request |

Admins can see and manage all requests. Delete might be restricted in some setups, so a user with Manage access might be able to edit a request but not delete it.

## Comment on a request

Anyone with View access or higher can comment, including users who got access through sharing or inheritance. Approvers and reviewers can also comment.

1. Open the request.
2. Enter your comment.
3. Post it.

## Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| I can't find the form | Light/Team and Free users find only forms shared with them. Ask the form's owner to share it |
| The public link doesn't open | Public links open only for logged-out users. Log out and try again |
| I can't edit my request | Editing requires Contribute access or higher. Ask someone with Manage access to share it with you at that level |
| I can't delete my request | Delete requires Manage access, and might be restricted by the form's setup |
| I can't approve a request | Only designated approvers can approve it, regardless of other permissions |
| My request doesn't appear in the list | The list shows requests you submitted or have access to. Check your filters |

