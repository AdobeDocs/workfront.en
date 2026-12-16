---
title: Manage Users in Adobe Workfront Planning as a standalone product
description: This article describes how you can manage users and teams in Adobe Workfront Planning when Planning is purchased as a standalone product.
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

# Manage users in Adobe Workfront Planning as a standalone product

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning, when purchased as a standalone product. Refer to this article when your company purchased an Adobe Workfront Planning only package, and they did not purchase a Workfront Workflow package. 
>
>For information about Adobe Workfront Planning when purchased together with a Workfront package, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md). 
>

You can manage users in Adobe Workfront Planning as a standalone product in a similar way that you manage them in Adobe Workfront. 

There are some limitations in the access levels you can assign users in Workfront Planning. 

## Access requirements

+++ Expand to view the access requirements for the functionality in this article. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package</p></td> 
   <td> 
<p>Any Workfront Planning as a standalone package</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td><p>Planning Administrator</p>
   </td> 
  </tr> 
  
</tbody> 
</table>

For more information about access needed for Workfront as a standalone package, see [Access needed for Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).
+++    

## Access levels in Adobe Workfront Planning 

You can assign the following access levels to users in Workfront Planning when purchased as a standalone product: 

* Planning Administrator
* Planning Standard

For more information about capabilities included in each access, see [Access needed for Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md). 

Consider the following when working with access levels in Workfront Planning as a standalone product:

<!--* In the Production environment: modify indent here*******-->

* You cannot create or modify access levels in Workfront Planning. They are preconfigured. 

* After you add a user to the Adobe Admin Console, they are automatically assigned to this access level in Workfront Planning and their access level cannot be edited in Planning. When you add a user to the Adobe Admin Console as an Administrator, they are automatically assigned as a System Administrator in Planning. 
* You can only assign a Planning Standard access level to users in Planning, after you add them to the Admin Console. This is the only access level you can manually assign to a user. 

<!--
<div class="preview">

* In the Preview environment:

    * You can configure and assign custom access levels in Workfront Planning. 

    * After you add a user to the Adobe Admin Console, you can assign them a custom access level in Planning. 
    * You can only assign a Planning Standard license to an access level in Planning. This is the only license available to assign to an access level in Planning when purchased as a standalone product. 

        For information, see [Manage your instance of Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/manage-planning-sta-instance.md). 

</div>
-->

## Manage users in Workfront Planning as a standalone product

1. As a Planning Administrator, do one of the following:

    * If you are a new Workfront Planning customer, you receive an email from Adobe Workfront alerting you that you now have an account in Adobe Workfront. Use the link in the email to log in to the Admin Console. 

    * If you are an existing Workfront Planning Administrator and you want to add others to your account, log in to the Admin Console. 

    For information, see [Manage users in the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md). 

1. In the Admin Console, start adding users in one of the following tabs: 

    * **Administrators**: Users are automatically created as a Planning Administrator user in Planning. 
    * **Users**: You must assign an Access Level in Workfront Planning. 

1. (Conditional) Log in to Workfront from the Adobe CX Enterprise Home.

    Workfront Planning opens. 
1. Click **Main Menu** > **Users** > **New User**. 

    ![New User box in Planning standalone](assets/new-user-box-planning-sta.png)

1. In the **New user** box, update the following information: 

    * **First name(s)**: Same name you added to the Admin Console.
    * **Last name**: Same name you added to the Admin Console.
    * **E-mail address (username)**: Same email you added to the Admin Console.
    * **User is active**: To indicate that the user is active and can log into Workfront Planning and can be assigned to records, turn the setting on. 
    * **Access level**: Select Planning Standard for a non-administrator user. It is the only option.

        >[!TIP]
        >
        >Adding a user that was already set up as an Administrator in the Admin Console automatically adds the Planning Administrator access level to the user. This cannot be edited. 

    * **Teams**: From the drop-down menu, select teams to associate with the user. Teams must be created before you can assign them to users. 

        For information, see [Manage teams](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md). 

1. Click **Upload now** to add a profile picture, then click **Save**.

1. Click **Save** or **Add person & start another** to save the user and add another one. 

    Users are added and will receive an email to log into Workfront Planning. 
1. (Optional) To edit an existing user, do one of the following: 

    * Hover over the user's name in the list, then click the **More** menu ![More menu](assets/more-menu.png) > **Edit User**
    * Select the user in the list, then click **Edit User** on the blue toolbar at the bottom of the page. 
1. (Optional) To delete a user, do one of the following: 

    * Hover over the user's name in the list, then click the **More** menu ![More menu](assets/more-menu.png) > **Delete User**
    * Select the team in the list, then click **Delete User** on the blue toolbar at the bottom of the page
1. Click **Delete** it to confirm.
1. (Optional) To deactivate a user, do one of the following: 

    * Hover over the user's name in the list, then click the **More** menu ![More menu](assets/more-menu.png) > **Deactivate**
    * Select the team in the list, then click **Deactivate** on the blue toolbar at the bottom of the page
1. Click **Deactivate** to confirm. 

    To keep historical records of your work, we recommend deactivating users, instead of deleting them.

