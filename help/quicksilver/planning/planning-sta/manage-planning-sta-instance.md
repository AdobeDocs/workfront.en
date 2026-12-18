---
title: Manage Your Instance of Adobe Workfront Planning as a Standalone Product
description: This article describes how you can manage preferences and your customer's information for Adobe Workfront Planning when your organization has purchased is as a standalone product.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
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

# Manage your instance of Adobe Workfront Planning as a standalone product

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning, when purchased as a standalone product. Refer to this article when your company purchased an Adobe Workfront Planning only package, and they did not purchase a Workfront Workflow package. 
>
>For information about Adobe Workfront Planning when purchased together with a Workfront package, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md). 

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

As a Workfront Planning Administrator, you can manage your Adobe Workfront Planning instance. 

In addition to logging in as other users, you can configure the following settings for Workfront Planning:

* [Custom Quarters or <span class="preview">Dates and events</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
--> 

* [Customer Info](#configure-customer-info)
* [Preferences](#configure-your-systems-preferences)
* Teams

   For information, see [Manage teams in Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).
* Users

   For information, see [Manage users in Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md). 

Configuring Workfront Planning as a standalone product is similar to configuring some of the settings in Adobe Workfront. However, there are limitations for what information is available in Workfront Planning. 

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

## Log in as another user

As a Planning Administrator, you can log in as another user, to troubleshoot issues for them. Logging in as another user in Workfront Planning is similar to logging in as another user in Workfront. 

To log in as another user: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Log In As**.

  For more information, see [Log in as another user](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md). 


## Configure dates and events

You can configure custom quarters, custom weeks, <span class="preview"> holidays, and custom events for your system. They then become available in the records' timeline views. </span>

To configure custom quarters, weeks, holidays, and events: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Dates and events**, then choose one of the following: 

    * **Custom quarters**: You might want to create custom quarters if your organization's quarters are based on specific criteria other than calendar dates (such as business days or shopping days).

      You can configure up to 100 quarters for your Workfront Planning instance. You can use these custom quarters in the timeline view. 
      
      Configuring custom quarters in Workfront Planning is similar to configuring custom quarters in Workfront. 

    <div class="preview">

    * **Regional holidays**: You can add holidays to your organization's calendar.
    * **Custom events**: You can add events unique to your organization that might impact team availability. 
  
      For more information, see [Configure custom quarters for Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md). 

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## Configure Customer Info

As part of configuring your Adobe Workfront Planning product, you can manage details about your organization in the Customer Info section of Setup.

Configuring the Customer Info section in Workfront Planning is similar to configuring it in Workfront. 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **System**, then click **Customer Info**.

    For more information, see [Configure basic information for your system](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md). 


## Configure your system's Preferences

As a Planning Administrator, you can configure preferences for your Workfront Planning system.

Changes that you make in the system Preferences area of Setup impact all users in your system, and their experience in Workfront Planning. 

We recommend that you configure your system preferences during the Workfront Planning as a standalone product implementation and only occasionally revisit them after that.

Configuring your Workfront Planning system preferences is similar to configuring them in Workfront.

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **System**, then click **Preferences**.

    For more information, see [Configure system preferences](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md). 

