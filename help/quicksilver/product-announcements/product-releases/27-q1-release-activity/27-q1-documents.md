---
title: First Quarter 2027 Documents enhancements
description: First Quarter 2027 Documents enhancements
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
---

# First Quarter 2027 Documents enhancements

This page describes Documents enhancements made with the First Quarter 2027 release to the Preview environment. These enhancements will be made available in the Production environment as noted.

For a list of all changes available at this point in the First Quarter 2027 release cycle, see [First Quarter 2027 release overview](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Assess Workfront Fusion scenarios for Adobe cloud storage and unified review and approval

>[!NOTE]
>
>This is a self-service migration assessment tool. It isn't released Workfront functionality and doesn't change Workfront or your scenarios.


You can now use the Fusion migration assessment skill to find out which of your Workfront Fusion scenarios need updates before you move to a version of Workfront that supports Adobe cloud storage and unified review and approval. 

The skill runs in a supported AI agentic platform, such as Claude, ChatGPT, or Copilot, and reads your scenarios through the Adobe Workfront Fusion MCP server. For each affected scenario, it explains what needs to change and what to do next. 

Important: The skill is a migration tool and doesn't change Workfront or your scenarios.

For more information, see [Update Workfront Fusion scenarios for unified review and approval](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/fusion-remediation-for-unified-approvals.md).

## New features in Adobe Cloud Drive v1.2.0

>[!NOTE]
>
>Preview: November 25, 2026
>Production fast release: November 25, 2026
>Production for everyone: November 25, 2026
>[!BADGE Concurrent release]{type=Neutral}
>[!BADGE Workflow Ultimate]{type=Informative}

Adobe Cloud Drive v1.2.0 introduces new ways to upload files, manage sync, and work with your cloud content:

* **Upload to Cloud (Direct Upload):** Right-click a file in Finder or File Explorer to upload it directly to a project in Adobe cloud storage, without first copying it into the Adobe Cloud Drive folder. Monitor progress in the Direct Upload section of Sync Activity.
* **Pause and resume sync:** Pause Adobe Cloud Drive on a slow or metered connection, then resume when you're ready.
* **Version History:** Browse saved cloud versions of a file, edit version names and descriptions, and revert to an earlier version.
* **Manage Local Storage:** Monitor local disk usage, set a storage limit, and view files marked as Always on this device.
* **Sync Activity:** Review recent uploads, downloads, and changes, and identify items that couldn't sync.
* **Open in Workfront:** Open the Workfront location of an item directly from Finder, File Explorer, or Sync Activity.

For more information, see [Use Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md) and [Troubleshoot Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/troubleshoot-adobe-cloud-drive.md).

<!--

## Delegate unified document approvals

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

You can now delegate your unified document approvals to another user, who can approve, reject, or mark reviews complete on your behalf during the delegation period. Delegated decisions show both names in the approval workflow, so it's clear who made each decision.

Legacy document and proof approvals remain unsupported.

For more information, see [Delegate approval request](/help/quicksilver/review-and-approve-work/manage-approvals/delegate-approval-requests.md).

-->

<!--

## Consistent review and approval buttons across documents

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Review and approval buttons now look and work the same everywhere you review documents: My approvals widget in Home, Document summary panel, the Document Details page, and the document preview page.

In addition to a new look and feel, some buttons have new names:

| Previous name | New name |
| --- | --- |
| Open proof | Open viewer |
| Review and approve | Make decision |
| Complete my review | Complete review |
| Open in Frame.io | Open viewer |

For more information, see [Review and approve documents](/help/quicksilver/documents/review-and-approve-documents.md).

-->

<!--

## Turn the Approved with changes decision on or off

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

If your organization uses Adobe cloud storage, System Administrators can now turn the "Approved with changes" decision on or off for document approvals. When it's on, reviewers see three decisions (Approved, Approved with changes, and Needs Work) in both the Workfront approval interface and the Frame.io viewer. When it's off, reviewers see only Approved and Needs Work.

The setting lives on the Approval Settings page in Setup, and a live preview on that page shows exactly which decisions reviewers currently see.

For more information, see [Configure the Approved with changes decision](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/configure-approved-with-changes.md).

-->

## Configure unified review and approval email notifications


>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

You can now configure unified review and approval email notifications. Workfront has always sent these emails, but until now you couldn't configure them. There are now 18 notifications that are grouped as Unified Approvals and are active by default. Workfront administrators can activate or deactivate them for everyone in Setup, and users can manage them in their profiles.

As part of this update, the email subject lines for these notifications are changing slightly. Subject lines now lead with the outcome, such as "Your approval is needed on {Document}." Notifications about the overall result of an approval start with "Final decision:" so you can tell them apart from an individual approver's decision.

For more information, see [Configure event notifications for everyone in the system](/help/quicksilver/administration-and-setup/manage-workfront/emails/configure-event-notifications-for-everyone-in-the-system.md).
