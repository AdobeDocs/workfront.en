---
title: Create and use formula constants
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: Formula constants are globally defined, reusable expressions that you can reference in calculated fields.
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Create and use formula constants

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

Formula constants are globally defined, reusable expressions that you can reference in calculated fields in Adobe Workfront.

Like a calculated field, a formula constant has three components:

* **Name:** A unique identifier that cannot be changed after you create the constant.
* **Expression:** A valid formula expression.
* **Description:** (Optional) The purpose of the formula constant.

Unlike calculated fields, whose expressions are defined within a specific custom form, formula constants are defined globally. You can reuse the same expression across multiple custom forms without duplicating calculation logic.

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront package</td> 
   <td><p>Any</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront license</td> 
   <td><p>Standard</p>
       <p>Plan</p></td>
  </tr> 
  <tr> 
   <td>Access level configurations</td> 
   <td> <p>Administrative access to custom forms</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Create a formula constant

{{step-1-to-setup}}

1. In the left panel, click **Custom Forms**, then **Formula constants**.

   The Formula constants page displays a list of existing formula constants.

1. Click **New formula constant**.
1. Enter a unique name for the formula constant.

   You cannot change the name after you save the formula constant.
1. Enter a valid expression.
1. (Optional) Enter a description.
1. Click **Save**.

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**Example:** The following formula constant calculates the number of days between a project's planned start date and a custom release date.
>
><table style="table-layout:auto">
> <col>
> <col>
> <tbody>
>  <tr><td role="rowheader">Name</td><td>DaysUntilRelease</td></tr>
>  <tr><td role="rowheader">Expression</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>  <tr><td role="rowheader">Description</td><td>Calculates the number of days between the planned start date and the release date.</td></tr>
> </tbody>
></table>
>
>This expression combines a native field (`plannedStartDate`) and a custom field (`releaseDate`).

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## Use a formula constant in a calculated field

1. Open a custom form.
1. Select a calculated field.
1. Click **Maximize** to open the calculation editor.
1. Locate the **Formula constants** section on the right side of the editor.
1. Click the formula constant to insert it into the expression, or enter its reference directly in the expression editor.

Formula constant references use the `{CONST:constantName}` syntax, similar to custom field references, which use the `{DE:fieldName}` syntax.

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**Example:** To reference the DaysUntilRelease formula constant, enter `{CONST:DaysUntilRelease}`.
>
>You can also combine formula constants with other functions, fields, and operators. For example, the following expression checks whether the number of days until release exceeds 30:
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

For more information about calculated fields, see [Add calculated fields to a form](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md).

## Use native and custom fields in formula constants

Calculated fields are associated with the object types of their custom forms, so their expressions can reference only fields supported by those object types. For example, you can use the native field `{firstName}` in a calculated field on a User custom form, but not on a Project custom form.

Formula constants are not associated with a specific object type. When you define one, you can reference any native or custom field in the system.

Object type restrictions still apply when you use a formula constant in an expression. For example, a formula constant named FullName has this expression:

`CONCAT({firstName}, " ", {lastName})`

You can use this constant in a calculated field on a User custom form. You cannot use it on a Project custom form, because the Project object type does not support the referenced fields.

Defining a formula constant globally does not override object type restrictions.

## Nest formula constants

A formula constant can reference other formula constants. This lets you break complex calculations into smaller, reusable expressions.

>[!INFO]
>
>**Example:** The ReleaseDurationInWeeks formula constant references the DaysUntilRelease formula constant to calculate the duration in weeks.
>
>Name: `ReleaseDurationInWeeks`
>
>Expression: `{CONST:DaysUntilRelease} / 7`

## Edit a formula constant

After you create a formula constant, you cannot change its name. You can update its expression.

When you edit a formula constant, the edit dialog lists the custom forms that reference it in their calculated field expressions.

When you save your changes, the **Apply to existing calculations** checkbox controls whether existing calculated field values are recalculated with the updated expression:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Selected</td> 
   <td>After you save, calculations are recalculated for all existing objects that have the affected custom forms attached.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Not selected</td> 
   <td>Existing calculated field values do not change when you save. Subsequent calculations use the updated expression.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## Formula constant limitations

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Name uniqueness</td> 
   <td>Each formula constant must have a unique name.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Name modification</td> 
   <td>You cannot change names after you create the constant.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Constants per calculated expression</td> 
   <td>Maximum of 100.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nested constant depth</td> 
   <td>Maximum of 10 levels.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object type compatibility</td> 
   <td>All referenced fields must be supported by the object type in which you use the constant.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
