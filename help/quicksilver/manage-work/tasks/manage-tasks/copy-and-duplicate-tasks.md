---
product-area: projects
navigation-topic: manage-tasks
title: Copy and Duplicate Tasks
description: You can copy a task from a project to another project, or you can duplicate a task within the same project.
author: Alina
feature: Work Management
exl-id: daf89062-cf58-4c39-83ff-727d969a9630
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/4woD6-qOZKqPQvGDYALAku7uX3-wD90jxj58zAjc2N0
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Copy and duplicate tasks

You can copy a task from a project to another project, or you can duplicate a task within the same project.

You can copy or duplicate one or several tasks or parent tasks at a time.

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
   <td> <p>Standard</p> 
   <p>Work or higher</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Tasks and Projects</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a task</p> <p>Contribute or higher permissions to the project</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

For more information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Current license: Standard</p> 
   Or
   <p>Legacy license: Work or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to Tasks and Projects</p> <p><b>NOTE</b>
   
   If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information on how a Workfront administrator can modify your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a task</p> <p>Contribute or higher permissions to the project</p> 
   <p>For information on requesting additional access, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Considerations for copying tasks

Consider the following when copying a task:

* When you copy a task from one project to another, the task dates might be recalculated. The recalculation will take into consideration the schedule that the new project uses and the project's Schedule From information.
* Custom forms are copied with the task. The information in the custom fields transfer to the copied tasks only when you select to copy Custom Data when copying the task. 
* You have a chance to select to copy some items associated with the task to the copied task during the copying process. However, by default, the following objects do not transfer to the copied task: 
   * Issues 
   * Logged hours 
   * User comments <!--not sure about this, enable only if requested by users and verified by Product: System activity comments transfer to the new task if they relate to information that you specifically select to be copied. For example, if you select to copy Expenses to the new task, system comments that identify adding expenses to the task will transfer to the copied task. -->
* The following items move to the copied task by default: 
   
   * Milestones are transferred to the copied task and removed from the original task.
   * Subtasks transfer to the new task. 

* You can copy one task at a time, or you can copy multiple tasks at a time when you edit tasks in a list. 

* When your organization uses both legacy Workfront storage and Adobe cloud storage, you can copy tasks between projects that use the same storage model. You can also copy tasks from a legacy Workfront storage project to an Adobe cloud storage project. You can't copy tasks from an Adobe cloud storage project to a legacy Workfront storage project.

   For more information, see [Object portability](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [What's different on Adobe cloud storage](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* When you copy a task from a legacy Workfront storage project to an Adobe cloud storage project:

   * Subtasks are included in the copy.
   * Documents, file folders, proofs, and work approvals aren't copied.
   * Comments and document attachments on comments aren't copied.

   Workfront automatically renames the copied task and its subtasks if their names don't follow Adobe cloud storage naming rules. 
   
   For more information, see [Object naming rules](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) in [What's different on Adobe cloud storage](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Copy tasks in a list {#copy-tasks-in-a-list}

1. Go to the project that contains the task or tasks that you want to copy.

   Or

   Go to a task report. 

1. (Conditional) Click **Tasks** in the left panel, if you opened the project that contains the tasks. 
1. Click the **Plan Mode** icon ![List mode or save mode icon](assets/qs-list-mode-or-save-mode-icon-small.png), and ensure that the **Autosave** option is enabled.

   ![Autosave icon on and highlighted](assets/autosave-icon-on-highlighted-350x202.png)

   >[!IMPORTANT]
   >
   >You can copy tasks in a list only when automatically saving your changes. For information about saving options when editing tasks, see [Edit tasks in a list](../../../manage-work/tasks/manage-tasks/edit-tasks-in-a-list.md).

1. Select the task or tasks that you want to copy and do one of the following:

   * Click the **More menu** at the top of the task list, then click **Copy to**. 
   * Right click the selected tasks, then click **Copy to**.
   * When selecting one task, click the **More** menu ![More icon on task list](assets/more-icon-task-list.png) next to the task name in the list, then click **Copy to**.

   ![Copy task in list](assets/copy-task-in-list-nwe-350x131.png)

1. Continue with copying the task, as described in the section [Copy a task at the task level](#copy-a-task-at-the-task-level) starting with Step 4. 

   <!--
      (NOTE: is this still accurate?!)
   -->

## Copy a task at the task level {#copy-a-task-at-the-task-level}

In addition to copying tasks in a list of tasks, you can also copy a task after you have opened it. 

1. Find a task in your Workfront system by searching for it.
1. Click the name of the task to open it. 
1. Click the **More** drop-down menu ![More menu](assets/qs-more-menu.png) next to the name of the task, then click **Copy to**.

   ![Task Copy to option at the task level](assets/taskcopy-to-at-the-task-level-nwe-350x200.png)

   The Copy Task box displays. 

1. (Optional) Update the **Task Name**.

   >[!TIP]
   >
   >This field is dimmed and not editable when selecting to copy multiple tasks in a list. You can hover over the Task Name field and a list of all selected tasks displays.
   >
   >![Copy task in a multiple tasks box](assets/copy-task-multiple-tasks-box-with-list-of-task-names-nwe-350x130.png)

1. Type the name of the **Destination Project** where you want to copy the task in the **Select Destination Project** field. 

   >[!TIP]
   >
   >* The name of the project is case sensitive. 
   >* You can also start typing the Reference Number or enter the ID of the project. This might help you distinguish between projects with identical names. 
   >* Only 100 projects display in the list.

   The current project name displays by default. If you want to copy the task within the same project, leave this field unchanged. 

1. (Conditional) Click **request access** to request access to the project, if you don't have access to the selected project.
1. (Conditional) Continue to copy the task to the selected destination project without requesting access if you have access to add tasks to one of the tasks on the destination project.

   ![Copy task request access from project](assets/copy-task-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Similar messages display if the project selected is in pending approval, completed, or dead, when the Workfront administrator prevents adding tasks to these projects. For more information, see [Configure system-wide project preferences](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. Click **Options** in the left panel, then deselect the task attributes that you do not want to copy with the task. All options are selected by default.

   >[!TIP]
   >
   >Selecting then deselecting **Select all** deselects all the options.

   Deselect from the following options to not transfer them to the copied task. The following table describes what happens when the options are deselected: 

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Constraint</td> 
      <td> <p>The task constraint is set to As Soon As Possible or As Late As Possible based on the project Schedule Mode setting.</p> <p> When selected, the current constraint of the task transfers to the copied task. </p> <p>Note: When moving or copying a task with date-specific constraints to another project and the constraint dates of the task are outside the dates of the new project, either the Task Constraint changes to As Soon as Possible or As Late as Possible or the Planned Start or Planned Completion dates of the projects are adjusted. Some examples of date-specific constraints are Must Start On, Must Finish On, Start No Earlier Than, Start No Later Than, etc. For information about task constraints and how task constraints or project dates can be affected, see <a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">Task Constraint overview</a> and look for a specific constraint.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Assignments</td> 
      <td> <p>All the assignments are removed from the task. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Approval Process</td> 
      <td><p>All approval processes are removed from the task.</p>
      <p>When you copy a task from a legacy Workfront storage project to an Adobe cloud storage project, this option is deselected and unavailable.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Progress</td> 
      <td>The task status is New. Otherwise, the copied task keeps the status of the existing task.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Financial Information</td> 
      <td>The financial information of the task is removed.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">All Predecessors</td> 
      <td> <p>This means that the dependencies will not carry over to the copied tasks. </p> <p>When selected, the predecessors within the group of copied tasks are preserved, others are deleted.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documents</td> 
      <td> <p>The documents attached to the task are not transferred to the copied task. This includes versions, proofs, and linked documents.</p> <p>This does not include document approvals. Document approvals can never be copied when a task is copied.</p>
      <p>When you copy a task from a legacy Workfront storage project to an Adobe cloud storage project, this option is deselected and unavailable.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Reminder Notifications</td> 
      <td>The task reminders do not transfer to the copied task. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Expenses</td> 
      <td>The expenses logged on the task do not transfer to the copied task. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Permissions</td> 
      <td>Workfront removes the names of all the entities displaying in the Sharing list of the task. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Custom Data</td> 
      <td> <p>The values for the custom fields are cleared and the custom forms are transferred to the copied task. </p> <p>When selected, both the forms and the values for the custom fields transfer to the copied task. </p> </td> 
     </tr> 
    </tbody> 
   </table>

1.  (Optional) Click **Select Parent** in the left panel, then select the task in the destination project that you want to become the parent of the copied task.

      >[!TIP]
      >
      >When selecting to copy multiple tasks in a list, all selected tasks become the children of the selected parent.

      Select a parent by doing one of the following:

      * In the task list, select one of the parents in the project plan.
      * Click the search icon ![Search icon](assets/search-icon.png) and search for a parent task by name.

      The task displays in the list.

      ![Select parent task when moving a task with search functionality ](assets/select-parent-when-moving-tasks-with-search-functionality-nwe-350x110.png)

1. Select the radio button for the parent, after you have found it. 

   If you do not select a parent task, the tasks are copied as main tasks rather than subtasks and they are placed at the end of the task list on the destination project. 

1. Click **Copy task**

   Or

   Click **Copy tasks** when you select multiple tasks in a list. 
   The copied tasks are now on the specified project and are either subtasks to the selected parent task, or the last tasks on the project.

## Duplicate tasks

You can quickly duplicate a task in a task list, if you need an identical task on the same project.

* [Considerations for duplicating tasks](#considerations-for-duplicating-tasks) 
* [Duplicate tasks](#duplicate-tasks)

### Considerations for duplicating tasks {#considerations-for-duplicating-tasks}

* You can duplicate a task in a task list only when the list is sorted by task number.
* The new task will have the same name as the original task.
* You cannot select what information is duplicated to the new task. Almost all the information from the original task will be transferred to the duplicated task, including parent relationship, by default. 
* The following items are not transferred to the new task:

   * Logged hours
   * Notes
   * Issues
   * Only the predecessors which are in the same group of copied tasks are also copied with their successor tasks.

     **EXAMPLE** 
     
     For example, if you copy Task 2 and its predecessor, Task 1, at the same time, then you have a copy of Task 2 and a copy of Task 1. The copy of Task 1 will be the predecessor of the copy of Task 2. But if you copy just Task 2 without copying its predecessor, then its copy will have no predecessor.

* When you duplicate a parent task, all children tasks are also duplicated, even when the children tasks are not selected. 
* You can duplicate one or multiple tasks at the same time.

  However, you cannot duplicate multiple tasks that are not sequential at the same time. 

* Milestones are moved to the new task and removed from the original task.

### Duplicate tasks

1. Go to the project that contains the task or tasks that you want to duplicate.
1. Click **Tasks** in the left panel.
1. Do one of the following:

   * (Conditional) Click the **Plan Mode** icon ![List mode or save mode small icon](assets/qs-list-mode-or-save-mode-icon-small.png) and ensure the **Autosave** option is enabled, select the tasks you want to duplicate, then click the **More menu** ![More menu](assets/qs-more-menu-29x11.png) > **Duplicate**.

     ![Duplicate tasks in list menu item](assets/duplicate-tasks-in-list-nwe-350x196.png)

   * (Conditional) Click the **Plan Mode** icon ![List mode or save mode small icon](assets/qs-list-mode-or-save-mode-icon-small.png) > **Manual save** > **Standard** or **Timeline Planning**, then do the following:

      1. Select the task or tasks you want to duplicate, and click **Duplicate**. 
      1. (Optional) Click **Undo** to reverse your changes and not duplicate the tasks.
      1. (Optional and conditional) Click **Redo** if you had previously clicked **Undo**, to keep the changes and duplicate the tasks.
      
      1. Click **Save** to save your changes.

         The tasks are duplicated and are added to the same project as the original tasks.
