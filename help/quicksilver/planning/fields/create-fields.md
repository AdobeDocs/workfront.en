---
title: Create Fields
description: In Adobe Workfront Planning, you can create custom fields for each kind of record type. You can then associate the field with Workfront Planning records.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 7e2bb0ee-5f25-4307-9fec-876590c0ae1a
last-update: '2026-04-01T18:23:03.000Z'
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/S5Cb-wdfeCKuogJgIlfVZ-J3rUn0ca0NG1-SSD2SPJA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
<!--
Should the structure of this article be like this other one: https://experienceleague.adobe.com/docs/workfront/using/administration-and-setup/customize/custom-forms/custom-form-builder/use-the-custom-form-builder/add-a-custom-field-to-a-custom-form.html?lang=en ??
-->

<!--
will they add a way to create fields elsewhere than in a table?! - how will that change the structure of this article? 
-->

<!--
Do we need this for FORMULAS: when we release permissions to RECORDS and we release referring lookup fields in a formula field, update considerations to say that lookup fields from linked records depends on the permissions to the record; if they have no permissions to view a linked record, they won't be able to use that records's lookup fields in a formula - not sure is needed??
-->

# Create fields


<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

In Adobe Workfront Planning, you can create custom fields for record types. You can then associate the fields with Workfront Planning records to enhance record information. 

You must create record types before you can create fields to associate with them. For information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md). 

You can create fields in the following ways in Workfront Planning:

* [From scratch](#create-fields-from-scratch)
* [By connecting record types](#create-fields-by-connecting-record-types)
* [By creating a record type](#create-fields-by-creating-a-record-type)
* [By creating a workspace from a template](#create-fields-by-creating-a-workspace-from-a-template)
* [By importing record types using an Excel or CSV file](#create-fields-when-importing-record-types-from-a-csv-or-excel-file)
* [By importing copies of existing Workfront fields](#create-fields-by-importing-them-from-workfront)

For more information about Workfront Planning fields, see [Workfront Planning fields overview](/help/quicksilver/planning/fields/fields-overview.md).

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
   <td role="rowheader"><p>Adobe Workfront package</p></td> 
   <td> 
<ul> 
<li><p>Any Workfront or Workflow with a Planning package</p></li>
Or
<li><p>Any Planning package when purchased as a standalone product</p></li></ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe Planning license</p></td> 
   <td><p>Planning Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr>
  <tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace</p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>  
</tbody> 
</table> 

For more information about Workfront access requirements, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++   

<!--

Old:
 <table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard </p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create.</p> </td> 
  </tr> 
</tbody> 
</table>
-->


## Considerations about record fields

* You can create fields only from the table view. 
* In the Production environment, newly added fields are added and are visible from all table views.
    
    <span class="preview">In the Preview environment, newly added fields are added as hidden fields in all table views that contain them. The new fields are visible in the view you use to add them. </span>
* For a complete list of considerations about record fields, see [Workfront Planning fields overview](/help/quicksilver/planning/fields/fields-overview.md). 

## Create fields by connecting record types 

You can create linked record fields when you add a new connection between two record types, or a record type and an object types from other applications. 
        
For information about connecting Workfront Planning record types, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md). 

<!--

## Create fields by importing record types using an Excel or CSV file
For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).
-->

## Create fields by creating a record type

When you create a record type, several fields associated with the new record type are also created by default. For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md). 

## Create fields by creating a workspace from a template

Adobe Workfront Planning creates fields for record types when you create a workspace from a template. 

For information, see [Create workspaces](/help/quicksilver/planning/architecture/create-workspaces.md).



## Create fields when importing record types from a CSV or Excel file

You can import fields when you import record types using a CSV or Excel file. 

For information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).

## Create fields by importing them from Workfront

>[!IMPORTANT]
>
>Creating fields by importing them from Workfront is not available for customers who purchased Planning as a standalone product.

You can import copies of existing Workfront fields. 

Importing fields from Workfront creates a copy of each field for a Workfront Planning record type. 

After you copy the fields, the fields are independent from one another and they do not exchange information. 

For information, see [Import fields from Workfront](/help/quicksilver/planning/fields/import-fields-from-workfront.md). 


## Create fields from scratch {#create-fields-from-scratch} 

<!--in a table (not sure if this can be done elsewhere?!-->

<!--the first 3 steps are the same as in Import fields from Workfront-->

{{step1-to-planning}}

1. Click the workspace whose records you want to create fields for.

    The workspace opens and the record types display. 

    >[!TIP]
    >
    >You cannot create fields for global record types in their secondary workspaces in the Production environment. 
    >
    ><span class="preview">You can create fields for a global record type in the secondary workspace in the Preview environment. Fields that are local to a secondary workspace are only visible from that workspace. </span>


1. Click the card of a record type. 

    All existing records associated with the record type display in the rows of the table view. 

    >[!TIP]
    >
    >    If no records display, you might not have any records yet, or you might have a filter applied that limits what you see on the screen.

    All existing fields associated with the record type display in the columns of the table view. 

    >[!TIP]
    >
    >    Some fields might be hidden. Click Fields and enable the toggle of the fields you want to view as columns in the table view. 
   
1. Click the **+** icon in the upper-right corner of the table view

    Or
    
    Hover over the header of any column, click the downward-pointing arrow after the field name, then click **Insert left** or **Insert right** to add the new field.
1. In the **New field** tab, search for a field type in the **Field type** box, or select from the following field types:

    In the **New field** tab, search for a field type in the **Field type** box using any related keyword, or select from the field types listed below. 

    >[!TIP]
    >
    >    You can type "Budget" and the field types of Number and Currency display in a short list.



    * [Single-line text](#single-line-text)
    * [Paragraph](#paragraph)
    * [Multi-select](#multi-select)
    * [Single-select](#single-select)
    * [Date](#date)
    * [Number](#number) 
    * [Percentage](#percentage)
    * [Currency](#currency)
    * [Checkbox](#checkbox) 
    * [Formula](#formula)
    * [People](#people)
    * [Created by](#created-by)
    * [Created date](#created-date)
    * [Last modified by](#last-modified-by)
    * [Last modified date](#last-modified-date)
    * [Record ID](#record-id)
    <!--
    * [Approved date](#approved-date)
    * [Approved by](#approved-by)
    -->
    <!--
    * [Object](#object-field-type)
    
    <div class="preview">

    * [Document](#document)

    </div>
    -->
    
    >[!IMPORTANT]
    >
    >* Field names must be unique per record type.
    >
    ><!--* <span class="preview">Field names cannot contain brackets, parentheses, colons, braces, or formula expressions.</span>-->
    >
    >* You cannot change the Field type of the field after you save it. 
    >
    >* You can use any keyword that might be related to any of the field type names. For example, a search for "Budget" will display the Number or Currency field type.

1. Continue with adding each field, as described in the sections below.
1. (Optional and conditional) After you add a field, hover over the field name in the table view column header and click the **More** drop-down menu, then **Edit field** to edit the field. 

    For information, see [Edit fields](/help/quicksilver/planning/fields/edit-fields.md). 
1. (Optional and conditional) After you add a field, hover over the field name in the table view column header and click the **More** drop-down menu, then **Delete** to delete the field. 

    For information, see [Delete fields](/help/quicksilver/planning/fields/delete-fields.md). 

1. (Optional and conditional) After you add a field, hover over the field name in the table view column header and click the **More** drop-down menu, then **Share field** to share the field.

    For information, see [Share fields](/help/quicksilver/planning/access/share-fields.md).

### Single-line text {#single-line-text}

Single-line text fields capture limited alphanumeric information. For example,  you can capture the Owner, Stakeholder, Team, or Organizational unit information in a single-line text field. The content of a single-line text field can have up to 1,000 characters. <!-- used to be 250 but just tested with 1000 and it allowed this as a maximum. -->

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Single-line text** field type.

    ![Single line text field type](assets/single-line-text-field-type.png) 

1. Add the following information in the **New field** tab:
     * **Name**: The name of the field, as it will appear in a table or the Details page of the record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column header in a table, or  when you click the information icon next to the field name in the record's details page.
     
     * <span class="preview">**Make this field's values unique for all records**: Activate this setting if you want the field values for all record of this type to be unique. For example, if this field stores a unique text identifier like Serial code, the code must be unique for each record. If the field is imported in a secondary record space of a global record type, the field restriction applies in the secondary workspace as well. However, the values are restricted only for records that belong to the same workspace. As you create or edit records, any duplicate values are highlighted with a warning. The warning applies for all records, regardless how you create or edit them (manually, through importing them, using  request form, or using the Workfront MCP server). </span>

     * **Field access**: Indicate the permissions you want other users to have to this field.
1. Click **Create**. 

    The new single-line field is added as a column to the record type, and its values can be associated with records. 


### Paragraph {#paragraph}

Paragraph fields capture additional alphanumeric information about a record, similar to the Description field. 

>[!TIP]
>
>* You can have a maximum of 20 paragraph fields for one record type.  
>
>* The content of a paragraph field can have up to 10,000 characters.
>* You can use Rich Text formatting to enhance the content of paragraph fields when they display in the table view or the Details page of a record. For information, see [Edit records](/help/quicksilver/planning/records/edit-records.md).
>
 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Paragraph** field type.

    ![Paragraph field type](assets/paragraph-field-type.png)
 

1. Add the following information in the **New field** tab:
     * **Name**: The name of the field, as it will appear in a table or the Details page of the record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
1. Click **Create**. 

    The new paragraph field is added as a column to the record type, and its values can be associated with records.   


### Multi-select {#multi-select}

You can use a multi-select field to capture additional information in any format by selecting more than one option from a drop-down menu. 

>[!NOTE]
>
>In addition to the functionality described in this section, you can add new choices when editing a record's multi-select field value inline, in the table view. For more information, see the "Edit information on single- or multi-select fields" section in the article [Edit records](/help/quicksilver/planning/records/edit-records.md).
>

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Multi-select** field type.

    ![Multi-select field type](assets/multi-select-field-type.png)
 

1. Add the following information in the **New field** tab:
     * **Name**: The name of the field, as it will appear in a table or the Details page of the record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Choices**: The options that users can select when updating this field. You can use both numbers and letters for the name of each choice. 
1. Click **Add choice** to add more choices. There is no limit to how many choices you can add to a multi-select field.
1. (Optional) Manually drag and drop each choice in the desired order, or select the 
**Sort choices A-Z** option if you want the choices to be automatically listed in alphabetical order. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Optional) To remove a choice, click the **x** icon to the right of it.
1. Click the color swatch to the left of a choice to expand the color selector and customize the color of each option. 

1. Click **Swatches** to select a predefined color

    Or

   Click **Custom** to select a custom color using a color picker or a Hex code. 
1. Click outside the color box to close it.   
    
1. In the **Default choices** field, select the choices that you want to display in this field by default. You can choose more than one choice. Users can remove the default choices as they update this field.

1. Click **Create**. 

    The new multi-select field is added as a column to the record type, and its values can be associated with records. 

1. (Optional) Hover over the field name in the table view, click the drop-down menu to the right of the field name, then click **Edit field**.
1. Turn on the **Show values** setting to display the values for each choice. The values are the names of each choice, as they appear in the Workfront database. 

    >[!NOTE]
    >
    >* Workfront assigns unique values for each choice. 
    >
    >* Values match the choice name in lowercase format. Multiple words are separated by an underscore. 
    >
    >* Values can be repeated between multiple fields, but they must be unique for one field.
    >
    > ![Show value toggle](assets/show-values-toggle-and-choices-with-values.png)

1. (Optional) Use the choice values in your API calls and other integrations.  
1. Update the **Field access** field, to indicate the permissions you want other users to have to this field.

### Single-select {#single-select}

Single-select fields capture additional information in any format by selecting one option from a drop-down menu. 

>[!NOTE]
>
>In addition to the functionality described in this section, you can add new choices when editing a record's single-select field value inline, in the table view. For more information, see the "Edit information on single- or multi-select fields" section in the article [Edit records](/help/quicksilver/planning/records/edit-records.md).
>

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Single-select** field type.

    ![Single-select field type](assets/single-select-field-type.png)
 
1. Add the following information in the **New field** tab:
     * **Name**: The name of the field, as it will appear in a table or the Details page of the record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Choices**: The options  available to select from the drop-down menu after the field is saved. You can have both numbers and letters for the name of each choice. 
     
1. Click **Add choice** to add more choices. There is no limit to how many choices you can add to a single-select field.     
1. (Optional) Manually drag and drop each choice in the desired order, or select the **Sort choices A-Z** option if you want the choices to be automatically listed in alphabetical order. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Optional) To remove a choice, click the **x** icon to the right of it.
1. Click the color swatch to the left of a choice to expand the color selector and customize the color of each option. 
1. Click **Swatches** to select a predefined color

    Or

    Click **Custom** to select a custom color using a color picker or a Hex code. 

1. In the **Default choice** field, select the choice that you want to display in this field by default. You can choose only one choice. Users can remove the default choice as they update this field. 

1. Click outside the color box to close it.
1. Click **Create**. 

    The new single-select field is added as a column to the record type, and its values can be associated with records. 

1. (Optional) Hover over the field name in the table view, click the drop-down menu to the right of the field name, then click **Edit field**.
1. Turn on the **Show values** setting to display the values for each choice. The values are the names of each choice, as they appear in the Workfront database. 

    >[!NOTE]
    >
    >* Workfront assigns unique values for each choice. 
    >
    >* Values match the choice name in lowercase format. Multiple words are separated by an underscore. 
    >
    >* Values can be repeated between multiple fields, but they must be unique for one field.
    >
    > ![Show value toggle](assets/show-values-toggle-and-choices-with-values.png)

1. (Optional) Use the choice values in your API calls and other integrations. 
1. Update the **Field access** to indicate the permissions you want other users to have to this field.

### Date {#date}

You can use a date field to capture additional information in date and time format. 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Date** field type.

    ![Date field type](assets/date-field-type.png)
 

1. Add the following information in the **New field** tab:
     
     * **Name**: The name of the field, as it will appear in a table or the record page. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date format**: The type of date format you want to display in this field. <!--update this casing - submitted bug for it-->
     * Select from the following formats:
        * **Short**: 6/9/26
        * **Medium**: Jun 9, 2026
        * **Long** June 9, 2026
        * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field. 
    
     * Select from the following options:
    
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM
        * **Show the same time zone to all users**, then select a **Time zone**: Select this if you want to show the same time stamp for all people viewing the field, regardless of their user's time zone. The time zone selected is added to the column header for this field.
     * **Field access**: Indicate the permissions you want other users to have to this field.

1. Click **Create**. 

    The new date field is added as a column to the record type, and its values can be associated with records.  

### Number {#number}

Number field types capture information in a number format.

>[!TIP]
>
>Number fields display as a Single-line text field type in a request form builder. 
>
>However, the field format is preserved and the values of these fields will display as numbers after the request is submitted, on the record type and in the request details page. 
>For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md). 


1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Number** field type.

    ![Number field type](assets/number-field-type.png)
1. Add the following information in the **New field** tab:

    * **Name**: The name of the field, as it will appear in a table or the record page. 
    * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page. 
    
    * <span class="preview">**Make this field's values unique for all records**: Activate this setting if you want the field values for all record of this type to be unique. For example, if this field stores a unique number identifier like Serial number, the number must be unique for each record. If the field is imported in a secondary record space of a global record type, the field restriction applies in the secondary workspace as well. However, the values are restricted only for records that belong to the same workspace. As you create or edit records, any duplicate values are highlighted with a warning. The warning applies for all records, regardless how you create or edit them (manually, through importing them, using  request form, or using the Workfront MCP server). </span>
    
    * **Precision**: The number of decimal places that you want to record for the field. You can display up to 6 decimal places.
    * **Allow negative numbers**: Select this option if you want to allow negative numbers in this field. This option is unselected by default. 
    * **Field access**: Indicate the permissions you want other users to have to this field.
    
    >[!NOTE]
    >
    >    If you select Allow negative numbers, and negative values are stored on the records the field is attached to, then you can no longer deselect the setting in the future.

1. Click **Create**.

    The new number field is added as a column to the record type, and its values can be associated with records.    

### Percentage {#percentage}

Percentage field types capture information in a number format followed by a percentage sign. 

>[!TIP]
>
>Percentage fields display as a Single-line text field type in a request form builder. 
>
>However, the field format is preserved and the values of these fields will display as percentages after the request is submitted, on the record type and in the request details page. 
>For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Percentage** field type. 

    ![Percentage field type](assets/percentage-field-type.png)

1. Add the following information in the **New field** tab:
    * **Name**: The name of the field, as it will appear in a table or the record page. 
    * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    * **Precision**: The number of decimal places that you want to record for the field. You can display up to 6 decimal places.
    * **Allow negative numbers**: Select this option if you want to allow negative percentage values in this field. This option is unselected by default. 

        >[!NOTE]
        >
        >If you select Allow negative numbers, and negative values are stored on the records the field is attached to, then you can no longer deselect the setting in the future.
    
    * **Show as**: From the drop-down menu, choose how you want the percentage values to display in the table view. Select from the following options:
        * **Number**: The percent value displays as a number followed by the percentage sign. 
        * **Bar**: The percent value displays as a bar next to the percentage number. The fill color of the bar indicates the percent value. This is the default selection. 
        * **Circle**: The percent value displays as the outline of a circle next to the percentage number. The fill color of the circle's outline indicates the percent value.
    * **Field access**: Indicate the permissions you want other users to have to this field.

    >[!NOTE]
    >
    >* The selection you make in the Show as field only applies to the percentage value visible in the table view. The percent value of the field displays as a number followed by the percentage sign everywhere else in Workfront Planning. This also applies to the percentage-type field when it displays as a lookup field in other records' table views.
    >* You can change the Show as selection when editing the field later. 

1. Click **Create**. 

    The new percentage field is added as a column to the record type, and its values can be associated with records.   

### Currency {#currency}

Currency field types capture information in a number format preceded by a currency symbol. 

>[!TIP]
>
>Currency fields display as a Single-line text field type in a request form builder. 
>
>However, the field format is preserved and the values of these fields will display as currency after the request is submitted, on the record type and in the request details page. 
>For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md). 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Currency** field type.

    ![Currency field type](assets/currency-field-type.png)

1. Add the following information in the **New field** tab:
     * **Name**: The name of the field, as it will appear in a table or the record page. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Currency**: The type of currency you want to display in this field. This is a list of currencies according to the International Organization of Standardization (ISO). 
     * **Precision**: The number of decimal places that you want to record for the field. You can display up to 6 decimals.
     
     <div class="preview">

     * **Financial Data access type**: Select the option for the type of access to Financial Data that users must have in their access level before they can view or edit this field. Select from the following options; 

        * **No permissions required**: They will need no Financial Data access to access this field. 
        * **General**: If they have **View General Finance**, they can view the field; if the have **Edit General Finance**, they can edit the field values. 
        * **Billing**: If they have **View Billing Rates**, they can view the field; if the have **Edit Billing Rates**, they can edit the field values. 
        * **Cost**: If they have **View Cost Rates**, they can view the field; if the have **Edit Cost Rates**, they can edit the field values. 
    
    </div>

    >[!NOTE]
    >
    ><span class="preview">Only Currency-type fields require permissions to Financial Data. For information, see [Grant access to financial data](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md).</span>
   

     * **Allow negative numbers**: Select this option if you want to allow negative currency values in this field. This option is unselected by default. 
     * **Field access**: Indicate the permissions you want other users to have to this field.

    >[!NOTE]
    >
    >    If you select Allow negative numbers, and negative values are stored on the records the field is attached to, then you can no longer deselect the setting in the future. 

1. Click **Create**. 

    The new currency field is added as a column to the record type, and its values can be associated with records.   

### Checkbox

You can use the Checkbox field type to add a single checkbox option to a record. You can use this field to indicate a specific attribute or status for that particular record. For example, you can use it as a flag for tracking completion, approval, or any other binary attribute for each record. 
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Checkbox** field type.
 
    ![Checkbox field type](assets/checkbox-field-type.png)

1. Add the following information in the **New field** tab:
     * **Name**: The name of the field, as it will appear in a table or the record page. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
1. Click **Create**.

    The new checkbox field is added as a column to the record type, and its values can be associated with records.   

### Formula

Formula fields generate a new value using existing values from other fields in a record type and a function that indicates how the existing values should be calculated.

For more information, see [Formula fields overview](/help/quicksilver/planning/fields/formula-fields.md).
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Formula** field type.
 
    ![New formula field with list of expressions](assets/new-formula-field-with-list-of-expressions.png)

1. Add the following information in the **New field** tab:

   * **Name**: Enter a name for the new field.
   * **Description**: Add information about the new field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
   * **Formula**: Start typing at least one character to access an expression, then select it when it displays in the list. 
   * **Field access**: Indicate the permissions you want other users to have to this field.
  
1. Click the selected expression to reveal the definition and view its formatting. 

   ![Description of formula expression](assets/description-of-formula-expression.png)

   For more information about what expressions are supported, see [Formula fields overview](/help/quicksilver/planning/fields/formula-fields.md).


    >[!TIP]
    >
    >You will receive a warning message when editing or creating a formula field that might cause a circular reference to itself or shared fields. You cannot save a formula field that either refers to itself or to items that are referenced in its calculation.


1. Add field names as they display in Workfront Planning to reference them in a formula. 

    >[!NOTE]
    >
    >* You cannot add Multi-select type fields in a formula.
    >
    >
    >* You must spell the name of the fields that you include in the formulas as you see them in Workfront Planning. Workfront text-mode syntax and wildcards are not supported in Workfront Planning formulas. 
    >
    >* You can reference a field that is up to 4 fields (and objects) away from the current record type. For example, if you are creating a formula field for an Activity record type (1), and the Activity is connected to the Campaign record type (2) which is connected to a Workfront Project (3), you can reference the project's Budget field (4) in the formula you are creating for the Activity record type. 
    >
    >![Formula example project budget four fields removed ](assets/formula-example-project-budget-four-fields-removed.png)
    >

1. (Optional) Click **Maximize** to open the Formula box in a larger area. 

    The Formula box opens in a larger window. 
1. (Optional and conditional) If you opened the Formula box in a larger area, click **Minimize** to return to the original Formula field box. 
    
1. In the **Format** field, select from the following choices to identify the format of the result displayed in the formula-type field:

    * **Text**: The result of the formula field displays as plain text. 
    * **Number**: The result of the formula field displays as a number. 
    * **Percent**: The result of the formula field displays as a number followed by a percentage symbol.  
    * **Currency**: The result of the formula field displays as a number preceded or followed by a currency symbol.  
    * **Tags**: The result of the formula field displays as a tag with the object's name. 
    
        >[!TIP]
        >
        >We recommend tags for fields that show arrays. In this case, each array member displays as a separate tag.
        
        ![formula field formats list with tag selected highlighted](assets/formula-field-formats-list-with-tag-selected-highlighted.png)

    * **Date**: The result of the formula field displays as a date. 

        A preview of what the result will look like displays under the **Format** field. 

        >[!WARNING]
        >
        >If the result of the formula does not match the selected format, the field will show an error message where it displays. 

1. * Update the **Field access** field to indicate the permissions you want other users to have to this field.

1. Click **Create**.

     The new formula field is added as a column to the record type, and its values can be associated with records.

### People

You can use the People field type to add a user to a record. This is a type-ahead field, and you can add only users<!--, roles, or teams--> that already exist in your Workfront instance.

>[!TIP]
>
>* When you add the name of a user in a People field, their primary job role and their email also display in the field. You must have the View Contact Info setting enabled for the Users object in your access level to be able to see the user's email.   
>
>* Only users who have been added to the Adobe Admin Console display in People fields. Workfront users do not display when trying to add them in a People field. 
>
>* People fields display as a reference (or connection) field type in a request form builder. 
>
>For information, see [Create and manage a request form in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md). 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **People** field type.
 
   ![People field type](assets/people-field-type.png)

1. Add the following information in the **New field** tab:
     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Allow multiple values**: Select this option if you want to allow users to add more than one user in this field. This option is unselected by default. 
    
    >[!NOTE]
    >
    >    If you select Allow multiple values, and multiple users are stored on the records the field is attached to, then you can no longer deselect the setting in the future, when editing this field. 

1. In the **Default user** or **Default users** field, select the users that you want to display in this field by default. 
    
    You can choose more than one user if you also selected the **Allow multiple values** setting. 
    
    Users can remove the default users as they update this field.

    >[!TIP]
    >
    >Deactivating users chosen as default users in this setting preserves the users's names as the default. It does not remove the deactivated user from the field value and there is no indication to others that the user was deactivated.   

1. Update the **Field access** field to indicate the permissions you want other users to have to this field.

1. Click **Create**.

    The new People-type field is added as a column to the record type, and its values can be associated with records.   

### Created by

You can use the Created by field type to add the user who created the record to a record. This is a read-only field, and it automatically populates with the name of the user who was logged in when the record was created.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created by** field type.
 
   ![Created by field type](assets/created-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. <!--this might change and they might prepopulate it with "Created by"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Created by-type field is added as a column to the record type and its values are prefilled with the name of the user who created each record.   


### Created date

You can use the Created date field type to add the date when the record was created to a record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the record was created.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Created date field type](assets/created-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. <!--this might change and they might prepopulate it with "Created date"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field. 
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Created date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record was created.   

### Last modified by

You can use the Last modified by field type to add the user who last modified the record to a record. This is a read-only field, and it automatically populates with the name of the user who was logged in when the record was last updated.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Last modified by** field type.
 
   ![Last modified by field type](assets/last-modified-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. <!--this might change and they might prepopulate it with "Created by"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Last modified by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.   

### Last modified date

You can use the Last modified date field type to add the date when a record was last modified to a record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the record was last modified.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Last modified date field type](assets/last-modified-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. <!--this might change and they might prepopulate it with "Created date"-->
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field. 
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Last modified date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record was last modified.   
<!--

### Approved date

You can use the Approved date field type to add the date when a request was approved and it resulted in the creation of the record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the request was approved by the last approver. In this case, the approval date should coincide with the date the record was created. 

>[!TIP]
>
>The Approved date field populates with information only for records that were created by submitting a request form associated with approvers. 
>
>If the form is associated with more than one approver, only the date of the last approval decision is recorded in the Approved date field.

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Approved date field type](assets/approved-date-field-type.png)

   1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field.  
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Approved date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record request was approved, if the record was created by submitting a request associated with approvers. 

### Approved by

You can use the Approved by field type to add the user who last approved the request to create a record. This is a read-only field, and it automatically populates with the name of the user who approved the request to create the record.

>[!TIP]
>
>The Approved by field populates with information only for records that were created by submitting a request form associated with approvers.
>
>If the form is associated with more than one approver, the name of all approvers are recorded in the Approved date field, separated by commas.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Approved by** field type.
 
   ![Approved by field type](assets/approved-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Approved by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.  

-->

## Record ID

You can use the Record ID field type to reveal a system-generated, read-only identifier for each record. 

When created, the Record ID field auto-populates with an alpha-numeric value. You can use it in formula fields and in API integrations to uniquely identify each record. 

You cannot manually modify the value of a Record ID field. 
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Record ID** field type.
 
   ![Record ID field type](assets/record-id-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value.  

<!--
<div class="preview">

## Document

You can use the Document field type to store and attach documents to records. 

(************add something about the limits - how many documents, what kind/ format are allowed*************)
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Document** field type.
 
(************add screen shot************ )

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value. 

</div>
-->
<!--

## Object field type

You can use the Object field type when you need to store several fields that might include several pieces of information. For example, you can store the source, code, error message, or details of an object in one field. In this case, instead of having several separate single-line text fields for that, you can use an Object field to store all information in one place. 

For example, when using an Object-type field, you can store the following type of information: 

```
"{
""source"": ""string"",
""code"": ""string"",
""subCode"": ""string"",
""message"": ""string"",
""details"": ""string""
}"

```

You can also store an array of values in one field and you would rather rely on user input for each element of the array, instead of using a multi-select field type for the same purpose. For example, you can store information in the following format: 

`["EMEA", "APAC"] `

Consider the following when using Object-type fields:

* In addition to strings and arrays, you can store other value formats like HTML.
* There is no format validation for this field. 
* Object-type fields have a limit of 10,000 characters.

Create an Object field: 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.

    ![Object field type](assets/object-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. (***********this might change and they might prepopulate it with "Created date"********)
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.

1. Click **Create**.

    The new Object-type field is added as a column to the record type.

-->




