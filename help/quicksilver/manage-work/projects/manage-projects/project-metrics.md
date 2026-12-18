---
content-type: overview;how-to-procedural
product-area: projects
keywords: analytics,metrics,project,tasks,assignee,complete,status,overdue,upcoming
navigation-topic: manage-projects
title: Understand Project Metrics
description: Project metrics give you a visualization of what is happening in a project, allowing you quickly assess the needs and status of a project. Find out how to interpret the Metrics area in the left panel of a project.
author: Alina
feature: Work Management
exl-id: 54c2a59d-9f6b-4126-9526-5169aeda8517
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/ebZ7z4dnpQUN0i0zbEuyqx0tZBbDfTJWgqw743E2a2U
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: be65ef36-43e4-48e1-a062-caa3778e15be
    internal-label: Agile
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Understand project metrics

Project metrics give you a general view in chart format about how a project is performing.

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
   <td> <p>Light or higher</p>
   <p>Review or higher</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>View access to Projects</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>View permissions to a project</p> </td> 
  </tr> 
 </tbody> 
</table>

*For more information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md). 

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Workfront license*</td> 
   <td> <p>New: Light or higher </p>
   <p>Current: Review or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configuration</td> 
   <td> <p>View access to Projects</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>View permissions to a project</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Prerequisites

To access the Metrics area from the left panel of a project, you must:

* Have the Left panel option Metrics enabled in the Projects area of your Layout Template.  

  To learn how a Workfront administrator or group administrator can customize the left panel with a Layout Template, see [Customize the left panel using a layout template](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-left-panel.md).  

## Overview of the project Metrics area

Project metrics give you a visualization of what is happening in a project, allowing you quickly assess the needs and status of a project.

![Project metrics](assets/project-metrics-full-screen-350x238.png)

In the Metrics area, you can see the overall health of a project, as well as:

* Where work is active or stalled
* Who has open work items assigned to them
* Details on tasks or issues that are overdue or close to the Planned Completion Date

Completed, Incomplete and Overdue tasks, the task bar chart, the donut chart, the assignee bar chart, and the lists open when you click them.

<!--old: You can also drill in to each chart to look more closely at tasks or issues in a specific category.-->

To learn more about looking at these tasks or issues, see [View Metrics details](#view-metrics-details).

<!--
this was deprecated: 
>[!TIP]
>
>To see metrics at a higher level for a group of projects within a program, portfolio, etc., navigate to the Enhanced analytics area.  
>To learn more about Enhanced analytics, see [Enhanced analytics overview](../../../enhanced-analytics/enhanced-analytics-overview.md).
-->

## Project KPIs

Key performance indicators (KPIs) display at the top of the Metrics area.

![Project metrics](assets/project-metrics-kpis-350x52.png)

These KPIs are broken down into the following categories:

|KPI categories|Definition|
|---|---|
| Completed tasks |**Completed tasks** shows the number of tasks in a Complete status. This number also includes tasks that have a custom status that equates with Complete. |
| Incomplete tasks |**Incomplete tasks** shows the number of tasks that are not in a Complete or Closed status or a status that equates with Complete. |
| Overdue tasks |**Overdue tasks** shows the number of tasks that are past the Planned Completion Date and are not in a Complete or Closed status or a status that equates with Complete or Closed. |
| Total tasks |**Total tasks** shows the number of tasks in the project that have no subtasks. Parent tasks are not counted. <!--old: shows the total number of tasks in the project--> |

>[!TIP]
>
>To display a list of work items for a specific KPI, click that KPI. In that list, you can click a specific work item to view more details in a new tab.  
>![Completed tasks](assets/completed-tasks-dialog-350x75.png)  
>For more information, see [View Metrics details](#view-metrics-details).

## Task or issue bar chart

In the bar chart that appears below the project KPIs, you can look at the status or priority of work items in the project. The task view is selected by default.

When status is selected in this chart, you can view all statuses of tasks or issues in a project. Each status is grouped into a bar in the chart. All default system statuses and custom statuses display in this chart.

![Task issue by status](assets/project-metrics-task-issue-by-status-350x120.png)

When priority is selected in this chart, you can view all priorities of tasks or issues in a project.

![Tasks and issues by priority](assets/project-metrics-task-issue-by-priority-350x121.png)

>[!TIP]
>
>To display a list of work items with a specific status or priority, click a bar in the chart. In that list, you can click a specific work item to view more details in a new tab.  
>![Completed tasks box](assets/completed-tasks-dialog-350x75.png)  
>For more information, see [View Metrics details](#view-metrics-details).

## Donut chart

The donut chart located below the project KPIs allows you to look at the ratio of completed work items vs. incomplete work items in a project.

![Tasks or issues by complete status](assets/tasks-issues-by-complete-status-350x250.png)

In the drop-down menu above the chart, you can select the following objects:

|Object|Description|
|---|---|
| All tasks |Selecting **tasks** shows the number of tasks in the project that have no subtasks <!--old: shows you the total number of tasks in the project-->, as well as the ratio between completed and incomplete tasks. Parent tasks are not counted. |
| All issues |Selecting **issues** shows you the total number of issues in the project, as well as the ratio between completed and incomplete issues. |

>[!TIP]
>
>To display a list of work items that are completed or incomplete, click that section in the donut chart. In that list, you can click a specific work item to view more details in a new tab.  
>![Completed tasks box](assets/completed-tasks-dialog-350x75.png)  
>For more information, see [View Metrics details](#view-metrics-details).

## Assignee bar chart

The assignee bar chart shows you the number of tasks assigned to each person in the project. This number varies based on the category you select from the drop-down menu.

![Task and issues by assignee](assets/tasks-issues-by-assignee-350x104.png)

You can choose to look at task assignments for a project in the following categories:

| Complete |Selecting **Complete** shows the number of tasks assigned to each user that have been completed. |
|---|---|
| Incomplete |Selecting **Incomplete** shows the number of tasks assigned to each user that have not been completed yet. |
| Upcoming |Selecting **Upcoming** shows the number of tasks assigned to each user that have not yet reached the Planned Start Date. |
| Overdue |Selecting **Overdue** shows the number of tasks assigned to each user that are past the Planned Completion Date and have not yet been completed. |

>[!TIP]
>
>To display a list of work items in the selected category that are assigned to a specific user, click the bar next to the user's name in the chart. In that list, you can click a specific work item to view more details in a new tab.  
>![Completed tasks box](assets/completed-tasks-dialog-350x75.png)  
>For more information, see [View Metrics details](#view-metrics-details).

## View Metrics details {#view-metrics-details}

You can interact with the charts in the Metrics area to look at different aspects of a chart or look more closely at the tasks and issues within a chart.

1. Go to the project you want to see metrics for.
1. In the left panel, click **Metrics**.  
   The charts in the Metrics area display information for tasks by default.  
   ![Metrics section](assets/metrics-section-350x298.png)

1. (Conditional) If a drop-down arrow displays on a chart, click the **Drop-down arrow** icon ![Dropdown arrow](assets/dropdown-arrow.png) on the chart and select the option you want from the menu.  
   For information on the options that appear in the menus on each chart, see the relevant section above.

1. (Optional) To look more closely at tasks or issues for any metric on the page, do the following:

   1. Click the element—such as tasks assigned to a specific user, issues with a high priority, or all overdue tasks—that you want to see details for.

      A list of tasks or issues displays.

      ![Completed tasks box](assets/completed-tasks-dialog-350x75.png)

   1. Use the arrows at the bottom of the list to locate the task or issue you want to look at.

      Or

      Select a specific number to display tasks or issues on a specific page.

      ![Pagination](assets/pagination-300x152.png)

   1. Select a task or issue to view more details.

      The task or issue opens in a new tab.

1. (Optional) To export the project metrics dashboard to a .png file, click the **Export** icon ![Export icon](assets/export.png), then select **Export as PNG** from the drop-down menu.

   >[!TIP]
   >
   >When you export the dashboard, the exported file includes only what currently displays in your viewport. To include certain things in the exported file, you may need to scroll up or down on the page or adjust your browser's zoom settings.
