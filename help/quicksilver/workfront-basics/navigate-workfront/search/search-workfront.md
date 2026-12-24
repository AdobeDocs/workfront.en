---
navigation-topic: search
title: Search [!DNL Adobe Workfront]
description: You can easily locate items in [!DNL Adobe Workfront] by searching for them when you can't remember their exact location.
feature: Get Started with Workfront
author: Courtney
exl-id: 7c856349-c79f-40d8-9c96-b32bfb6d5417
TQID: 'https://experienceleague.adobe.com/3dFbIhQzzlEcbHdb3lO0R0-2eAZ2GkDmVo1g5i0z5gI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Search [!DNL Adobe Workfront]

<!-- Audited: 5/2025 -->

You can easily locate items in [!DNL Adobe Workfront] by searching for them when you can't remember their exact location.

You can see the [!UICONTROL Search] box in the upper-right corner of any page within [!DNL Workfront].

![Search icon in navigation bar](assets/search-unified-shell-2026.png)

You must have permissions to View an object before you can find it in a search. For this reason, search results vary from user to user.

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
   <td> <p>Contributor or higher<p>
   <p>Request or higher </p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td>[!UICONTROL View] access to the type of object/td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td>You must have permissions to View an object before you can find it in a search.</td> 
  </tr> 
 </tbody> 
</table>

For information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Understand Search

### Objects available for search 

You can search for the following objects in Workfront:

* Projects
* Tasks
* Issues
* Reports
* Users
* Templates
* Documents
* Portfolios
* Programs
* Dashboards
* Companies
* Notes

### Fields available for search 

The fields available for search are based on the type of search: Basic or [!UICONTROL Advanced Search].

* **Basic Search**: When searching for objects in a Basic Search, [!DNL Workfront] looks for text that might contain your keywords in the following fields:

    * Object names
    * Descriptions
    * Custom data fields
    * Updates
    * Document names (in specific document searches and in a Basic Search)

   For more information about Basic Searching in [!DNL Workfront], see the following section in this article: [Basic Search](#basic-search).

* **[!UICONTROL Advanced Search]**: In an [!UICONTROL Advanced Search], you can set up filters to search fields not available in Basic Search. Therefore, [!UICONTROL Advanced Search] allows you to search any field in the object.

   For more information about [!UICONTROL Advanced Search], see the following section in this article: [Advanced Search](#advanced-search).

>[!NOTE]
>
>To perform an [!UICONTROL Advanced Search], you must select the [!UICONTROL Advanced Search] option when beginning your search. You cannot refine a Basic Search into an [!UICONTROL Advanced Search].

## Understand limitations of [!DNL Workfront] searches

Consider the following limitations when using [!UICONTROL Search] in [!DNL Workfront]:

* Searches are not case-sensitive.
* [!DNL Workfront] doesn't correct or understand typos.
* Searching in [!DNL Workfront] doesn't support wildcards.
* Searching in [!DNL Workfront] supports partial word searches but doesn't support substring searches.
   
   For example, the search keyword "stand" would return results including the word "standard" but would not return results including the word "understand."

## Search for multiple words

When you include multiple words in a search and you want to find only objects that match all of the words in the Search box, you can type the words in any order.

For example, searching for "Marketing Demo" (without quotation marks) finds objects with the following names:

* Marketing Demo
* Demo Marketing
* January Market Analysis Demo

All search terms must match within a searched field (for example, both in the name), rather than one term in the name and another in the description.

However, you can do the following in the [!UICONTROL Search] box to adjust the search results that appear:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Include quotation marks</td> 
   <td> <p>Entering words in the correct order inside of double quotation marks allows you to find only objects that are an exact match.<br>For example, searching for "Marketing Demo" (with quotation marks) finds objects with the following names:</p> 
    <ul> 
     <li> Marketing Demo</li> 
     <li> January Marketing Demo</li> 
     <li>Marketing Demo Plan</li> 
    </ul> <p>Note: Basic Search does not strictly enforce word order for quoted queries and may also return reversed-order matches such as "Demo Marketing."</p> </td> 
  </tr> 
  <tr> 
   <td>Include OR</td> 
   <td> <p>Connecting words by "OR" (without quotation marks) allows you to find only objects that match at least one of the words in the [!UICONTROL Search] box. These words can be entered in any order.<br>For example, searching for "Marketing OR Demo" (without quotation marks) finds objects with the following names:</p> 
    <ul> 
     <li> Market Analysis Demo</li> 
     <li>January Market Analysis Demo</li> 
     <li>Demo</li> 
     <li>Market Analysis</li> 
    </ul> <p>Note:  "OR" must be in all caps to act as a boolean operator. Lowercase "or" is ignored as a stopword.</p> </td> 
  </tr> 
  <tr> 
   <td>Include AND</td> 
   <td> <p>Connecting words by "AND" (without quotation marks) allows you to find only objects that match all words in the [!UICONTROL Search] box. These words can be entered in any order.<br>For example, searching for "Marketing AND Demo" (without quotation marks) finds objects with the following names:</p> 
    <ul> 
     <li>Marketing Demo</li> 
     <li>Demo Marketing</li> 
     <li>January Market Analysis Demo</li> 
    </ul> <p>Note:  "AND" must be in all caps. Otherwise, it is interpreted as another word in the phrase you are searching for. Likewise, including "&amp;" (without quotation marks) searches only for objects that include the ampersand character.</p> </td> 
  </tr> 
 </tbody> 
</table>

## Use Search in [!DNL Workfront]

[!DNL Workfront] features two types of searches: Basic and Advanced. Use Basic Search if you want to find keywords in common object fields such as name or description. Use [!UICONTROL Advanced Search] if you want to use filters to search other object fields.

* [Basic Search](#basic-search)
* [Advanced Search](#advanced-search)

### Basic Search 

A Basic Search allows you to search for keywords across all objects in the system or on just one object at a time (such as projects). [!DNL Workfront] then searches for those keywords in a few specific fields. You can then refine your search results based on other object-specific fields selected by [!DNL Workfront].

For a list of the specific fields searched in Basic Search, see the following section in this article: [Fields available for search](#fields-available-for-search).

>[!NOTE]
>
>To perform an [!UICONTROL Advanced Search], you must select the [!UICONTROL Advanced Search] option when beginning your search. You cannot refine a Basic Search into an [!UICONTROL Advanced Search].

* [Perform a Basic Search](#perform-a-basic-search)
* [Refine a Basic Search](#refine-a-basic-search)

#### Perform a Basic Search 

You can do a Basic Search in either of the following ways:

* Across all objects in the system (general search).
* On just one object at a time (object-specific search).

To perform a Basic Search:

1. Click the magnifying glass ![Search icon](assets/search-icon.png) in the upper-right corner of the page. 

1. (Optional) To search for a specific object, click the **[!UICONTROL All]** drop-down menu and select the object you want to search for.

   ![Search by object type](assets/search-by-object-type-2026.png)

1. In the **[!UICONTROL Search]** box, start typing the information you are searching for.
   For information about what fields are searched in [!DNL Workfront], see the following section in this article: [Understand Search](#understand-search).
   ![Search dropdown](assets/search-dropdown-suggestions-2026.png)

   As you begin typing in the search bar, [!DNL Workfront] makes recommendations based on your viewing history and it highlights the keyword you are searching for in blue.

1. If the item you are looking for displays in the [!UICONTROL typeahead] menu, click it.

   Or

   Press Return (Mac) or [!UICONTROL Enter] (Windows) on your keyboard to perform a comprehensive search. This search queries the entire database instead of your most recently viewed items, and opens the **Search** page.

   If you performed a general search, [!DNL Workfront] returns results for any object that matches the search term in any of the fields searched, as described in [Understand Search](#understand-search). The objects that match your search display in a list.

   >[!NOTE]
   >
   >Sometimes, variations of a word display in the list of found items.
   >For example, searching for "marketing" displays objects that contain either "marketing" or "market" in the name.

1. (Optional) If your search generated too many results, refine your search as described in [Refine a Basic Search](#refine-a-basic-search).

#### Refine a Basic Search 

After performing a Basic Search, you can refine the search.

Use the toolbar to the left of your search results to narrow down the information you are looking for.

To refine a search:

1. (Conditional) If you performed a general search, select the object you were searching for in the list of objects to the upper left of your results.
1. Locate the fields available for the objects displayed in the search in the toolbar to the left of your results. The values of each field display, sorted by count, up to 10 values for each field.
1. Click inside any of the fields available to shorten the list of results. The selections you make are highlighted in blue and the field values that you do not select are hidden.
   After you select each new value, the results to the right update dynamically.
  
   ![Basic Search tab](assets/basic-search.png)

1. (Optional) Click the selected values to deselect them and display all values for each field again.

### [!UICONTROL Advanced Search] 

[!UICONTROL Advanced Search] allows you to search using fields and filters not available to Basic Search. For example, you could search for projects with a specific Priority or Document Owner Name.

>[!NOTE]
>
>To perform an [!UICONTROL Advanced Search], you must select the [!UICONTROL Advanced Search] option when beginning your search. You cannot refine a Basic Search into an [!UICONTROL Advanced Search].

* [Use [!UICONTROL Advanced Search]](#use-advanced-search)

#### Use [!UICONTROL Advanced Search] 

You can use [!UICONTROL Advanced Search] to filter your search based on specific criteria.\
This type of search is helpful when you can't remember a keyword associated with an object but you know some specific information about that object (example: Project Priority, Document Owner Name, etc.).

To perform an advanced search:

1. In the upper-right corner of any page in [!DNL Workfront], click the **[!UICONTROL Search]** icon ![Search icon](assets/search-icon.png). The **Search** menu displays.

1. At the bottom of the **Search** menu, click **[!UICONTROL Advanced Search]**. The **Search** page opens with the **Advanced Search** tab selected by default.

   ![Advanced search](assets/advanced-search-2026.png)
  

1. Select the type of object you are searching for. **[!UICONTROL Tasks]** is selected by default.

   ![Advanced search objects](assets/advanced-search.png)

1. (Optional) Type a keyword in the field at the top of the list.
1. (Optional) Toggle **[!UICONTROL Filter your results]** to **On** to build a filter to refine your search. Click **Apply** when finished.

1. Click **[!UICONTROL Search]**. A list of items that match your search displays to the right of the **[!UICONTROL Advanced Search]** toolbar.
