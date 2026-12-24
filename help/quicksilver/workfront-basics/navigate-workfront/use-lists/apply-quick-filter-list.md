---
navigation-topic: use-lists
title: Apply the Quick Filter to a List
description: You can use the quick filter in a list of objects to help you locate only items that are important to you, so you can quickly review, update, or share them with others.
feature: Get Started with Workfront
author: Courtney
exl-id: 363f7ad1-f4f8-4cb1-a631-ee4e5ea28e5a
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/pqetNJu9YmRAbJtE0UtBAYC7NSoEOYHzKlbKrXuEbgc'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Apply the quick filter to a list

<!--Audited:11/2024-->

You can use the quick filter in a list of objects to help you locate only items that are important to you, so you can quickly review, update, or share them with others.

>[!IMPORTANT]
>
>You can find items that contain a search word using quick filters, whether that item has been physically displayed on your screen or will display after you have scrolled to the bottom of the page. When you use your browser's search capabilities, you can only find items that are physically displayed on the screen. If your list has multiple pages, quick filters do not find items that are on pages that do not display.

If you want to save a quick filter, we recommend that you build a permanent filter for your list instead.\
For information about how to build filters in [!DNL Adobe Workfront], see the article [Filters overview](../../../reports-and-dashboards/reports/reporting-elements/filters-overview.md).

The quick filter is currently available in the following areas


You can use temporary quick filters in all lists, except the following:

* The [!UICONTROL Reports] area
* Document lists and reports
* Several [!UICONTROL Setup] areas

   >[!NOTE]
   >
   >Quick filters are available in the following setup areas: [!UICONTROL Groups], [!UICONTROL Teams], [!UICONTROL Companies], [!UICONTROL Schedules], [!UICONTROL Layout Templates], and [!UICONTROL Custom Forms].


Consider the following when applying quick filters to a list:

* You can use keywords to filter for any field that displays in the view of the list. This includes custom fields, or complex fields like [!UICONTROL Predecessors], [!UICONTROL Assignments], [!UICONTROL Assignment] and [!UICONTROL Status], [!UICONTROL Approver] and [!UICONTROL Status], etc.
* If your list has collapsed groupings, they remain collapsed when you apply a quick filter and must be expanded manually to view matching items inside them.
* Groupings retain the aggregated information of the original list regardless of the quick filters applied or any changes made to the objects on the list.
* Quick filters are temporary. Changing the view, filter, or sort of the list removes the quick filter criteria (changing the grouping preserves the active quick filter).
* You cannot save a quick filter. If you want to save a filter to use it again, consider building a permanent filter for the list.
* If you have more than one grouping in the list and the quick filter finds items in just one grouping, only that grouping displays with the found items. All other groupings are hidden.
* In a task or subtask list, the task hierarchy is removed when the results of the quick filter display.

## Access requirements

+++ Expand to view access requirements for the functionality in this article. 

You must have the following access to perform the steps in this article:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> 
    <p>New:</p>
   <ul><li><p>Contributor or higher </p></li>
   </ul>

   <p>Current:</p>
   <ul><li><p>Request or higher</p></li>
    </ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>View access to the area the list is in</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>[!UICONTROL View] permissions to the object the list is in</p>  </td> 
  </tr> 
 </tbody> 
</table>

*For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md). 

+++


## Apply a quick filter to a list

1. Go to a list or report that supports quick filters, then click the **[!UICONTROL Quick Filter] icon** ![Quick filter icon](assets/qs-quick-filter-icon.png) in the toolbar.

   Or

   Depending on your operating system or browser and when using a standard QWERTY keyboard, press the following set of commands to launch the quick filter:

   * ALT+F for [!DNL Windows] computers
   * ALT/ Option+F for [!DNL Mac] computers

      >[!TIP]
      >
      >If you press CTRL+F or CMD+F, a tooltip displays next to the quick filter to remind you about these commands. The commands also display inside the quick filter search box.

1. In the **[!UICONTROL Filter page]** box, enter the keyword that you want to filter by.

   You can use any word that currently displays in the view of the list.

   >[!NOTE]
   >
   >If you use a word that might display on another page of the list, the quick filter does not find any results.

   A list of items that match the search criteria display in the list dynamically as you type and all other items are hidden. The keyword you used in your search is highlighted in yellow in all standalone and complex fields. Some examples of complex fields are shared columns, or any of the following: [!UICONTROL Assignments], [!UICONTROL Assignments] and [!UICONTROL Status], [!UICONTROL Percent Complete], [!UICONTROL Predecessors], [!UICONTROL Approvers and Status], [!UICONTROL Resource Managers], [!UICONTROL Categories], [!UICONTROL Condition], [!UICONTROL Condition Update], etc.

1. (Optional) To bulk edit the items found by the quick filter:

   1. Select all or several of the items in the list, then click **[!UICONTROL Edit]** to bulk edit the items.
   1. After you complete your edits, click **[!UICONTROL Save Changes]**.

1. (Optional) To export the items found by the quick filter, select all or several of the items in the list, then click the **[!UICONTROL Export]** icon ![Export icon](assets/export.png).

   ![select_all_projects_with_highlight__1_.png](assets/select-all-projects-with-highlight--1--350x173.png)

   >[!NOTE]
   >
   >Only the items you found in the quick filter search export to the file you selected. If you don't select any items before exporting the list, the complete, unfiltered list is exported.\
   >For more information, see [Export a list](../../../workfront-basics/navigate-workfront/use-lists/export-lists.md).

1. (Optional) To clear the filtered results, click the **[!UICONTROL Quick Filter]** icon in the top right corner of the window.
   Or
   Refresh the page.
