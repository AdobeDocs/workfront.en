---
product-area: dashboards
navigation-topic: create-and-manage-dashboards
title: Print a dashboard
description: You can print or export a dashboard to a .PDF file. To print a dashboard, you must have permission to View it.
author: Courtney
feature: Reports and Dashboards
exl-id: 30f3481b-23b6-4dc9-be0d-9cffd5d4dfed
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/N5pjtNW6Oy3Nk5L3-MlrdorX-icIvEWm4w0wOJj8N3A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c6dd2ac5-f5bd-4e59-9101-25b156918623
    internal-label: Reports and dashboards
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Print a dashboard

<!-- Audited: 1/2025 -->

You can print or export a dashboard to a .PDF file. To print a dashboard, you must have permission to View it.

>[!NOTE]
>
>This feature is for use only with the standard Dashboard view. It is not available for dashboards that are embedded in the Projects area or set as custom tabs.

## Access requirements

+++ Expand to view access requirements for the functionality in this article. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront package</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license</td> 
   <td> 
      <p>Standard</p>
      <p>Work or higher</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Reports, Dashboards, and Calendars</p></td> 
  </tr>  
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>View permissions to the dashboard</p> </td> 
  </tr> 
 </tbody> 
</table>

For more detail about the information in this table, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisites

The dashboard must be created before you can print it.

For information on creating dashboards, see [Create a dashboard](../../../reports-and-dashboards/dashboards/creating-and-managing-dashboards/create-dashboard.md).

## Understand what information is printed when printing a dashboard

When printing a dashboard or saving it as a .PDF file, some information from the dashboard, as it appears in the Adobe Workfront web application, may not appear on the printed or exported file.

* [What is displayed?](#what-is-displayed) 
* [What is not displayed?](#what-is-not-displayed)

### What is displayed? {#what-is-displayed}

The following information is included in the printed or exported dashboard file:

* Dashboard title
* Report titles
* Timestamp of when the report was last generated
* All objects on the dashboard, including list views, external web pages, reports, and calendars
<!--* Your company's logo, if your Workfront administrator has customized it in your Global Navigation Bar. For more information about branding the Workfront site, see [Brand your Adobe Workfront instance](../../../administration-and-setup/customize-workfront/brand-workfront/brand-your-workfront-instance.md). NOTE FROM LISA: Branding is no longer available and the article this links to was deprecated.-->

### What is not displayed? {#what-is-not-displayed}

The following information is not included in the printed or exported dashboard file:

* The Dashboard Actions menu (the Adobe Experience Cloud top shell bar, Pins bar, and Workfront table and link styling remain visible in print preview)
* Depending on the size of your reports and the number and width of individual columns, exporting and printing a dashboard might result in some columns being cut off.

## Print a dashboard

1. Go to the dashboard that you want to print.
1. Do either of the following:

   * Click **Dashboard Actions** > **Print Preview**
   
   * Press **Ctrl+P** (on Windows) or **Command+P** (on Mac)

     >[!IMPORTANT]
     >
     >* Neither of these options are available when the dashboard is embedded in a custom tab. For information about creating custom tabs, see [Create custom tabs or sections](../../../workfront-basics/manage-your-account-and-profile/configuring-your-user-profile/create-custom-tabs.md). 
     >* The keyboard shortcut option is not available when using the Internet Explorer browser.

1. In the **Destination** field, select from the various printing options available.  
   The printing options vary depending on the browser and browser version you use.

1. (Optional) Save the dashboard as a .PDF file, then click **Save** to save the .PDF.  
   To learn how to save the dashboard as a .PDF file, see [Export a dashboard](../../../reports-and-dashboards/dashboards/creating-and-managing-dashboards/export-dashboard.md).

1. Click **Print**.
