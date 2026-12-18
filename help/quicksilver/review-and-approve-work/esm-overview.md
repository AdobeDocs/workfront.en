---
product-area: documents
navigation-topic: approvals
title: Adobe cloud storage overview
description: Adobe cloud storage overview
author: Courtney
feature: Work Management, Digital Content and Documents
recommendations: noDisplay, noCatalog
exl-id: 16c564a9-abd7-4b07-be3e-9c823f40177d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/YOO4BspMzbMr8iPoXRBKK65IbU5yfpiJndNuYvYF5SM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
---
# Adobe cloud storage overview

Adobe cloud storage is a cloud-based storage solution that serves as the central repository for assets across Adobe enterprise products. The Workfront and Frame.io integration is built on Adobe cloud storage, enabling seamless collaboration and asset management between these platforms.

This storage option also enables asset management integrations with other Adobe products, including Adobe Creative Cloud apps. For more information, see [Adobe Creative Cloud Projects overview](/help/quicksilver/documents/adobe-creative-cloud-projects/adobe-creative-cloud-projects-overview.md).

## Key Features

* **Unified storage layer**: Adobe cloud storage acts as a shared storage backend for Workfront, Frame.io, Document Cloud, and Creative Cloud. This enables seamless collaboration and asset management across these platforms.

* **Content supply chain enablement**: Adobe cloud storage is a foundational component for Adobe's Content Supply Chain vision, allowing teams to manage work-in-progress assets without the need for manual downloads or reupload in various Adobe applications.

* **Centralized permissions and access**: Adobe cloud storage supports enterprise-level access controls, integrating with Adobe IMS (Identity Management System) for secure and scalable user permissions.

* **End-to-end asset visibility**: Assets stored in Adobe cloud storage can be surfaced and managed directly in Workfront, Frame.io, and Creative Cloud apps, providing consistent metadata, versioning, and audit trails.

* **Integration with review and approval workflows**: Adobe cloud storage enables creative review and approval workflows by serving as the source of truth for all assets, ensuring that feedback and approvals are tracked centrally.

* **Scalable storage and quota management**: Adobe cloud storage offers scalable storage options and unified quota tracking across Adobe products.

## Integration with review and approval workflows

The Workfront and Frame.io integration leverages Adobe cloud storage to provide a unified review and approval experience. This integration allows project coordinators to manage projects and plan work in Workfront while creatives, marketers, and stakeholders can review and approve assets in Frame.io. This ensures that all stakeholders have access to the latest versions of assets, and feedback is centralized in one place.

For more information about the Workfront and Frame.io integration, see [Unified review and approval overview](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md).

## Differences between Adobe cloud storage and legacy Workfront storage

Existing Workfront environments have a combination of Adobe cloud storage and legacy Workfront storage. Any objects created prior to the release of Adobe cloud storage uses legacy Workfront storage.

Once you enable Adobe cloud storage in your environment, you can create both Adobe cloud storage and legacy Workfront storage projects.

>[!NOTE]
>
>Net new environments have Adobe cloud storage enabled by default and do not have the option to use legacy Workfront storage.


### Documents

#### New Documents area

The new Documents area is a unified documents area redesigned for Adobe cloud storage.

This updated interface simplifies navigation, improves clarity, and makes it easier for teams to manage reviews and approvals in one unified environment. For more information, see the [Documents area overview](/help/quicksilver/documents/managing-documents/documents-area.md).

#### New document permission model

>[!IMPORTANT]
>
>In Adobe cloud storage, document permissions work differently than in legacy Workfront storage. Documents inherit permissions from the project, task, or issue they are linked to.

Documents cannot be shared individually. Instead, the system automatically generates a folder for each task or issue and inherits permissions from the task or issue. Any documents uploaded to the task or issue are stored in that generated folder. 

For more information about the new document permission model, see [Object permissions and access level overview for the Adobe cloud storage model](/help/quicksilver/review-and-approve-work/esm-access-permissions.md).

##### Linked objects on folders

At the project level, system-generated folders display a linked object. The folder is automatically named the same as the task or issue it belongs to. Linked folders are how the system knows which task or issue the folder should be seen on.

For more information, see [How document permissions work](/help/quicksilver/review-and-approve-work/esm-access-permissions.md#how-document-permissions-work).

#### Adobe Cloud Drive

Adobe Cloud Drive is a desktop application that mounts your Adobe cloud storage projects as a drive on your Mac or Windows computer. You can open, edit, and save files in any application while Adobe Cloud Drive keeps your work in sync with Adobe cloud storage. For more information, see [Adobe Cloud Drive overview](/help/quicksilver/documents/adobe-cloud-drive/adobe-cloud-drive-overview.md).

## Workfront objects

The table below compares the features of Adobe cloud storage and legacy Workfront storage for Workfront objects. 

Workfront objects include portfolios, programs, projects, templates, tasks, and issues.

| Adobe cloud storage | Legacy Workfront storage |
|---|---|
| <ul><li>Uses Adobe cloud storage</li><li>Integrated with Frame.io</li><li>Uses the new Documents experience</li><li>Enforces strict naming conventions</li><li>Direct document sharing isn't available</li><li>Documents are available in other Adobe products like Frame.io and Creative Cloud</li></ul> | <ul><li>Uses Workfront storage</li><li>Uses the proofing viewer</li><li>Supports individual document sharing</li></ul> |

### Move, copy, and convert objects

You can move, copy, and convert objects between Adobe cloud storage and legacy Workfront storage, with some limitations.

### Move and copy objects

The following table shows where you can move or copy Workfront objects, based on their storage model:

| From | To | Tasks, subtasks, issues, and template tasks | Projects and programs |
|---|---|---|---|
| Legacy Workfront storage | Legacy Workfront storage | Yes | Yes |
| Adobe cloud storage | Adobe cloud storage | Yes | Yes |
| Legacy Workfront storage | Adobe cloud storage | Yes | No |
| Adobe cloud storage | Legacy Workfront storage | No | No |

>[!NOTE]
>
>When you move or copy a legacy Workfront storage object to Adobe cloud storage, its documents, file folders, proofs, and approval workflows stay on the original project or template. For more information, see [Object portability](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [What's different on Adobe cloud storage](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

### Convert objects

In three specific cases, you can convert a legacy Workfront storage object to Adobe cloud storage:

* Convert a legacy Workfront storage task to an Adobe cloud storage project.
* Convert a legacy Workfront storage portfolio to an Adobe cloud storage portfolio.
* Create an Adobe cloud storage project from a legacy Workfront storage template.

Documents and document folders don't move from legacy Workfront storage to Adobe cloud storage during any of these conversions.

For more information, see [Convert legacy objects to Adobe cloud storage](/help/quicksilver/review-and-approve-work/convert-objects-to-adobe-cloud-storage.md).


## Enable Adobe cloud storage

You must be on a version of Workfront that supports Adobe cloud storage. If your organization is not already on a supported version, contact your Adobe account representative.

For information about enabling Adobe cloud storage in your environment, see [Enable Adobe cloud storage for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-esm.md).

>[!NOTE]
>
>New customers have Adobe cloud storage enabled by default and do not have the option to use legacy Workfront storage.



## Adobe cloud storage in sandbox environments

Adobe cloud storage is available in [!DNL Workfront] sandbox environments so you can test it before enabling it in production. However, the Frame.io viewer is not available in sandbox, so the full unified review and approval experience must be validated in production.

>[!IMPORTANT]
>
>When a sandbox is refreshed from production, no Adobe cloud storage data is copied to the sandbox. Adobe cloud storage projects, their documents, and associated data are not included in the refresh. This is expected behavior and a result of how Adobe cloud storage is architected. Legacy Workfront storage projects and documents continue to copy to the sandbox as usual.
>
>To test Adobe cloud storage in a sandbox, create new Adobe cloud storage projects and upload documents directly in that environment.

If you have a Custom Refresh Sandbox, you must refresh it after upgrading to a version of Workfront that supports Adobe cloud storage to access Adobe cloud storage functionality in the sandbox. For more information, see [The [!DNL Adobe Workfront] Custom Refresh Sandbox environment](/help/quicksilver/administration-and-setup/set-up-workfront/workfront-testing-environments/wf-custom-refresh-sandbox-environment.md).

## Considerations

* It is possible for Workfront to become out of sync with Frame.io or Creative Cloud, such as an asset being deleted in Workfront but still appearing in Frame.io, contact Workfront support to have your environment resynced.


