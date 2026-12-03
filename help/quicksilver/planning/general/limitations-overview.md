---
title: Adobe Workfront Planning Object Limitations Overview
description: Adobe Workfront Planning has limits for how many objects you can create in your instance. Object limits are in place to improve product performance and enhance your experience with Workfront Planning.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 2a640cd5-f4a8-4ff3-81b6-32f85f6e4535
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/WmG-52JaTKD-0-bH2qKniwUBrpGyOKz5jJ3s9nwd12A'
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
topic_v2:
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
---
<!--keep the 30 connection limit in yellow till Jan 2026-->

# Adobe Workfront Planning object limitations overview

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases.</span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}


Adobe Workfront Planning has limits for how many objects you can create in your instance. Object limits are in place to improve product performance and enhance your experience with Workfront Planning. 

The following table shows the limits for how many objects you can create in Workfront Planning. The limitations are subject to change.

|       Adobe Workfront Planning  object                                                          |                                                        Limit                                                    |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
|     Number of workspaces for one Workfront instance                                      |   Unlimited*                                                                                                        |
|     Number of sections for one workspace                                      |   50                                                                                                         |
|     Number of record types for one workspace                                            |   100 (this includes record types from all sections and those that are created when using a workspace template)  |
|     Number of records for one record type in Production                                               |   25,000                                                                                                        |
|     <span class="preview">Number of records for one record type in Preview</span>                                               |   <span class="preview">Planning Select: 25,000 <br> Planning Prime: 50,000 <br> Planning Ultimate: 100,000</span>                                                      |
|     Number of records for one workspace                                               |   Planning Select: 25,000 <br> Planning Prime: 500,000 <br> Planning Ultimate: 1,000,000                                                      |
|     Number of total records for one instance of Workfront Planning                                               |   Planning Select: 500,000 <br> Planning Prime: 2,000,000 <br> Planning Ultimate: Unlimited                                                                                                       |
|     Number of fields for one record type or taxonomy                            |   500                                                                                                           |
|     Number of characters for a Single-line text field                                                               |   1,000 characters                                                                                              |
|     Number of characters for a paragraph  field                                                               |   10,000 characters                                                                                              |
|     Number of paragraph fields for one record type                                                               |   20 paragraph fields                                                                                              |
|     Size of file that you can use to import information in a record type table                    |   1MB                                                                                                           |
|     Size of file that you can use to import information in a record type table through the API  |   1.5MB                                                                                                         |
|     The rate at which API requests can be made                                    |   200 requests per minute                                                                                       |
| Number of views one user can create for one record type | 100 |
| Size of CSV of Excel file you can import to create record types | 5MB |
| Number of rows you can import in a CSV or Excel file to create record types | 25,000 |
| Number of columns you can import in a CSV or Excel file to create record types | 500 |
| Number of rows you can import in a CSV or Excel file using CX Enterprise Coworker to create records | more than 10,000 |
| Number of formula fields for one record type | 20 |
| Number of connection fields for one record type | 30 |
| Number of characters in a formula field expression | 50,000 |
| Number of entities (users, roles, teams, companies, groups) you can share a Planning object with | 100 |
| Number of records you can share in bulk at one time | 100 |
| Number of record types in a hierarchy | 4 |
| Number of hierarchies in a workspace | 5 |
| Number of records from a parent record type connected to one record from a child record type, inside a hierarchy | 10 |
| Number of records connected to one record in a multi-select connection type, without a hierarchy configured between the records | 500 |
|<span class="preview">Number of lookup fields per record type</span>| 40 |
|<span class="preview">Number of long-text lookup fields per record type</span>| 5 |
|<span class="preview">Number of characters in the value of a single long-text lookup field cell (in the table view)</span>| 50,000 characters |
|<span class="preview">Number of workspaces a global record type can be imported into </span>| 100 |
|<span class="preview">Number of fields a global record type can have </span>| <span class="preview">500 in the primary original workspace <br> 100 local fields in all other secondary workspaces</span> |



*We recommend to not have too many workspaces, as they could become hard to manage and your workflows might be too fragmented.

For information about Workfront Planning pricing and packaging, contact your account manager. 

<!--
****************KEEP THIS COMMENTED OUT:

**This functionality has been temporarily removed and it will be available at a later date.**********************
-->


<!--
OLD limitations (before GA:)

|       Adobe Workfront Planning  object                                                          |                                                        Limit                                                    |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
|     Number of Workspaces for one Workfront instance                                      |   1,000                                                                                                         |
|     Number of sections for one workspace                                      |   50                                                                                                         |
|     Number of Record Types for one workspace                                            |   1,000 (this includes record types from all sections and those that are created when using a workspace template)  |
|     Number of records for one record type                                               |   50,000                                                                                                        |
|     Number of fields for one record type or taxonomy                            |   500                                                                                                           |
|     Number of characters for a text field                                                               |   1,000 characters                                                                                              |
|     Size of file that you can paste in a record type table                    |   1MB                                                                                                           |
|     Size of file that you can import through the API for a record type table  |   1.5MB                                                                                                         |
|     The rate at which API requests can be made                                    |   200 requests per minute                                                                                       |
| Number of views one user can create for one record type | 100 |

-->
<!--| Size of CSV of Excel file you can import* | 5MB |-->

<!--
[!IMPORTANT]
>
>*This functionality has been temporarily removed and it will be available at a later date.
-->
