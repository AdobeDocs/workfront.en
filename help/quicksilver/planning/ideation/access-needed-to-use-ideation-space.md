---
title: Access Needed to Use Ideation Space
description: Adobe Workfront Planning now offers an additional capability to ideate before you launch your campaigns. Leverage the power of AI to transform data and direct inputs into tangible plans and give teams an informed starting point instead of a blank page with Adobe Ideation space.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---

# Access needed to use Ideation space

<span class="preview">The information on this page refers to functionality not yet generally available. It is available only as part of the **Ideation space Beta** program. </span>   

<span class="preview">For more information, see [Get started with Ideation space for Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).</span>


>[!IMPORTANT]
>
>The information in this article refers to functionality available only for Workfront customers who also have Adobe Workfront Planning. Your company must purchase an additional Planning package.
>
>The functionality described here is not available if your organization purchased Workfront Planning as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

Adobe Workfront Planning now offers an additional capability to ideate before you launch your campaigns. 

When using the Ideation space in Workfront, you can leverage the conversational capabilities of the Adobe Enterprise CX Coworker in Workfront to transform data and direct inputs into tangible plans and give teams an informed starting point instead of a blank page.

This article describes the access and permissions you must have to access the Ideation space from Workfront Planning. 

For general information about the Ideation space, see [Get started with Ideation space for Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md). 

## Product requirements

<!--section duplicated here: help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md-->

>[!NOTE]
>
>You do not need a separate login to access Ideation space. It is immediately available if you can log in to Workfront when you also have Workfront Planning. 
>
>For more information about the access required to use Ideation space, see [Access needed to use the Ideation space](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md). 

You can access the Ideation space if your organization and you have access to the following:

* Cloud providers: 

    * Amazon Web Services (AWS)
    
        Azure and GCP providers are not supported for Ideation space.

* Products: 

    * Adobe Workfront with Workfront Planning
    * CX Enterprise Coworker in Workfront

        >[!IMPORTANT]
        >
        >CX Enterprise Coworker is not currently available to organizations in health care, finance, or some other industries with sensitive data. 
        >
        >AI Assistant is available to these organizations, but the Ideation space is not available for Workfront customers that don't have Coworker.
    
* Adobe packages: <!--Et wanted the Coworker added to these-->

    * During the Open Beta release (starting with November 12, 2026), you must have the following: 

        * An Adobe Workfront Workflow package with a Workfront Planning package with Adobe CX Enterprise Coworker activated

    * After the General Availability release (targeted for February 1, 2027), you may have one of the following:

        * An Adobe Workfront Workflow package with a Workfront Planning package
        * An Adobe Workfront Planning as a standalone product

        Both packages must have Adobe CX Enterprise Coworker activated




<!--
No longer the case: 

Your organization must purchase a package for the following products to access the Ideation space: 

* An Adobe Workfront Workflow package in addition to a Planning package

    Or
    
    An Adobe Workfront Planning purchased as a standalone product. 
* An Adobe GenStudio for Performance Marketing license

    >[!TIP]
    >
    >GenStudio for Performance Marketing is needed to have access to the correct font entitlements. 

-->

<!--only required for closed beta:* An Adobe Customer Journey Analytics license that includes campaign tracking-->

## System and access level requirements

Ideation space access is configured in Workfront by turning on a combination of system-level and access level settings. 

The following settings are required to access Ideation space in Workfront: 

* Turn on the Coworker & MCP preferences settings in your System Preferences area of Setup <!--check the UI because Becky was going to change it-->

  For more information, see [Configure system preferences](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md). 

  >[!IMPORTANT]
  >
  >CX Enterprise Coworker is not currently available to organizations in health care, finance, or some other industries with sensitive data. 
  >
  >AI Assistant is available to these organizations. 
  >
  >Ideation space is not available for Workfront customers that don't have Coworker, but might have AI Assistant. 
  
* Deselect the following settings in the Set additional restriction section of a user's access level:

  * Disable the CX Coworker panel in Workfront
  * Disable Ideation space

    >[!TIP]
    >
    >As a Workfront administrator, you can limit the access to Ideation space to certain users by deselecting the Disable Ideation space setting in their access level.
    >
    > System administrators always have access to Ideation space. 
    >
    >For information, see [Create and modify custom access levels](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md). 

* Accept the Beta agreement 

  This is a requirement during the beta program. You cannot use Ideation space without agreeing to the terms of the beta program. When accepting the agreement you do so for your user, and not for the organization. Each user must accept the agreement individually.


## License requirements

Your Workfront access level must include the following license types to access Ideation space: 

* A Standard Workflow license, when your company purchased a Workflow package in addition to a Planning package. 
* A Standard Planning license, when your company purchased one of the following:

  * A Workflow and a Planning package, during Open beta
  * A Workflow and a Planning package or a Workfront Planning as a standalone product, after general availability. 

## Workfront Planning permissions requirements

When you use the Ideation space from Workfront Planning, each Planning record is connected to one brief in Ideation space. 

Ideation space brief permissions are inherited from Workfront Planning record permissions. 

You must have Contribute or higher permissions for a record type in Planning to create records in order to create or edit a record in Ideation space.

Planning users with View permissions on records can view the ideation space of a record. 

The following table shows the connection between Workfront Planning record permissions and Ideation space brief permissions:

| Planning record-level permission  | Ideation space brief-level permissions |
|---|---|
| Contribute or higher permissions to a record | Can create a brief in the Ideation space of the record|
| View permissions to a record | Can read the brief of the record in Ideation space, but cannot modify it|

You can also share an ideation canvas with others. For more information, see the following section in this article. 

## Ideation space permissions

<!--this is also duplicated in the intro of the Share an ideation space article-->

Planning permissions are transferred to the ideation space of a record. 

In addition, you can give other users permissions to use the ideation space and add ideas to it. 

Consider the following: 

* Creators of ideation briefs always have Editor permissions on their own briefs. 

* You must have Editor permissions on an ideation space to create briefs and export them to Planning or a file. 

The following are ideation space permissions and the capabilities they offer:  

| Ideation space permission  | Capabilities |
|---|---|
| Editor | Can edit, download and share an ideation space|
| Commenter | Can view and comment on an ideation space|
| Viewer | Can view an ideation space|

For more information about sharing an ideation space, see [Share an Ideation space](/help/quicksilver/planning/ideation/share-the-ideation-space.md). 

<!--
there is no additional setup for Workfront layout template assignment because Contributors an below cannot access Ideation space; only Standard users
-->


<!-- 
Not sure if this is needed. Maybe all orgs have IMS for all Adobe?? - asking Becky: 

## Org/IMS-level entitlements

Beyond Planning access itself, a customer's IMS Org needs specific entitlements for the full Ideation space experience to work:

| Requirement | Type | Why it matters |
|---|---|---|
| IMS Org with Workfront Planning | Org requirement | Baseline product access |
| IMS Org with GenStudio PEM | Org requirement | Provides the font entitlements and storage needed to use the Ideation space |
| Fonts entitlement | Entitlement | Missing entitlement can block the full Ideation space experience |
| Adobe Cloud Platform / document storage entitlement | Entitlement | Existing documentation indicates users may be able to reach ideation entry points but fail during actual usage if storage-related entitlements are missing |

Historically, some customer teams relied on GenStudio (GenS) provisioning without realizing they could use the Ideation space directly — provisioning conversations should confirm both Planning and GenStudio PEM entitlements are explicitly set up for the Ideation space, not just assumed via GenS.
-->



<!--
From Claude: Internal information, not customer-facing: 

The permissions and entitlement model below reflects what was documented and confirmed as of the Closed Beta (through Aug 2026). Internal teams were still finalizing a formal access-model document and access-level definitions at this time, so treat this as the current best understanding rather than a final spec — confirm against the latest internal documentation before publishing externally.

## Practical checklist for provisioning a customer

1. Confirm the customer has Workfront Planning (via Workflow+Planning or Planning standalone).
2. Confirm the customer's IMS Org has GenStudio PEM entitlements provisioned (not just assumed).
3. Confirm font and document-storage entitlements are active — test actual usage, not just entry-point visibility.
4. Confirm the "strategic ideation" product is enabled at the org level.
5. During Closed Beta, confirm the user-level feature flag is set for named ideation users.
6. Confirm the target users have **create** (not just view) access to the records they need to ideate on.
7. If the Coworker integration inside the Ideation space is in scope, verify its availability separately.

## Packaging

| Detail | Description |
|---|---|
| Included with Workfront Planning | Yes |
| Standalone option | Can also be launched as its own surface |
| Agent platform | Runs within the Adobe Agent Orchestrator |
| Billing | Monetized through Adobe's AI-credits framework |
-->

<!--

Original Claude write-up, in addition to the info above:

## Baseline product requirement

The Ideation space isn't a standalone purchase — you need **Workfront Planning** to access it, through either:

- Adobe Workfront Workflow with a Workfront Planning package, or
- Adobe Workfront Planning as a standalone product

If your org has Workfront Planning, it has the Ideation space too. The Ideation space can't exist without Planning.

For the Closed Beta and Open Beta, the Ideation space is available only to Planning and GenStudio (GenS) customers.

## Customer-level entry requirements (Closed Beta)

To participate in the Closed Beta, customers needed to meet these criteria:

- An active Adobe Customer Journey Analytics (CJA) deployment with campaign tracking in place
- Multi-channel campaigns with a repeatable planning process
- Active use of Workfront Planning for marketing operations
- At least one identified strategist or ideation user who will be the primary Ideation space user

## Org- and user-level enablement

- Workfront surfaces the Ideation space integration to users only after a Workfront administrator enables the **strategic ideation** product at the org level.
- During the Closed Beta, a user-level feature flag also controls access, so org-level enablement alone isn't enough.
- For Open Beta, access is expected to move to an opt-in model, where customers actively configure themselves in, rather than opt-out.

## Record-level permissions

Your Ideation space permissions come from your Workfront Planning record permissions — there's no separate permission system layered on top:

- If you can create a record in Planning, you can also create a canvas in the Ideation space. Any Planning license is sufficient for this.
- If you have read-only access to a record, you have read-only access to the canvas connected to that record.
- If you only have view access to an existing record, you can't open the Ideation space from it. Workfront shows an "Insufficient permissions" message instead.
- Each canvas is related to exactly one record.

>[!NOTE]
>As of August 2026, the team was still defining discrete access levels for the Ideation space. These are expected to include, at minimum, Can read, Can view, and Can create.

## Org and IMS-level entitlements

Beyond Planning access, your organization's IMS Org needs specific entitlements for the Ideation space to work fully.

| Requirement | Type | Why it matters |
|---|---|---|
| IMS Org with Workfront Planning | Org requirement | Baseline product access |
| IMS Org with GenStudio PEM | Org requirement | Provides the font entitlements and storage needed to use the Ideation space |
| Fonts entitlement | Entitlement | A missing entitlement can block the full Ideation space experience |
| Adobe Cloud Platform or document storage entitlement | Entitlement | Users may be able to reach Ideation space entry points but fail during actual use if storage-related entitlements are missing |

>[!IMPORTANT]
>When you provision a customer, confirm that both the Planning and GenStudio PEM entitlements are set up specifically for the Ideation space. Don't assume that GenStudio (GenS) provisioning alone includes Ideation space access.

## Content-sharing and abuse controls

Because the Ideation space lets you create content and share it with other users through Adobe systems, a **Report Abuse** capability is planned as a requirement before General Availability (GA). Workfront needs this roughly one month ahead of GA to support Adobe's platform license agreement process. This capability may reuse the existing Report Abuse functionality from Adobe Horizon rather than being built from scratch.

## Coworker (conversational AI) access

Access to the **Coworker** integration inside the Ideation space, the conversational right-rail assistant, is being rolled out separately from core Ideation space and Planning access:

- As of mid-August 2026, Coworker access wasn't yet generally available for customer testing.
- By August 17, 2026, Coworker was available inside the Ideation space for internal use, but still being refined.
- If you're documenting or testing the Coworker integration inside the Ideation space specifically, verify current availability separately. Don't assume it's included automatically with standard Planning or Ideation space provisioning.

For more information, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).

-->
