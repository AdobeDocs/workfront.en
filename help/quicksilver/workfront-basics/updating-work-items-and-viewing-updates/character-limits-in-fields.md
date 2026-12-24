---
content-type: reference
product-area: projects
navigation-topic: update-work-items-and-view-updates
title: Character limits in fields
description: Certain fields in Adobe Workfront limit the number of characters that can be included in the field. Workfront indexes content so that it can be searched at a later time. A character limit is enforced in order to ensure high-quality performance of the Workfront system.
author: Alina
feature: Get Started with Workfront
exl-id: f09dadf4-24f2-46d9-85ae-6081731d917d
TQID: 'https://experienceleague.adobe.com/5oa9RRT-VOFngI2UJncfwlVYfHXilftl8kpetBBY7-k'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Character limits in fields

Certain fields in Adobe Workfront limit the number of characters that can be included in the field. Workfront indexes content so that it can be searched at a later time. A character limit is enforced in order to ensure high-quality performance of the Workfront system.

When you approach the limit, a counter appears. When you exceed the limit, Workfront displays an error message stating how many characters you are over the limit and disables posting until you delete enough characters. Delete characters until you are within the allowed limit.

The character limit differs depending on the field you are using. The limits shown below apply to languages that use a Latin alphabet (such as English). The limit might be lower for languages that contain extended or double-byte characters.

Workfront or group administrators cannot modify the character limits in fields.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <thead> 
  <tr> 
   <th> <p><strong>Field Type</strong> </p> </th> 
   <th> <p><strong>Character Limit (</strong><strong>including spaces)</strong> </p> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td>Text field with formatting in a Custom Form</td> 
   <td>15,000</td> 
  </tr> 
  <tr> 
   <td> <p>Status update</p> </td> 
   <td> <p>15,000</p>
   <p> 4,000 when using the API</p> </td> 
  </tr> 
  <tr> 
   <td> <p>Update</p> </td> 
   <td> <p>15,000</p> 
   <p> 4,000 when using the API</p></td> 
  </tr> 
  <tr> 
   <td> <p>Description (documents, tasks, issues, portfolios, programs, and projects)</p> </td> 
   <td> <p>4,000</p> </td> 
  </tr> 
  <tr> 
   <td>Description field in a Custom Form</td> 
   <td>4,000</td> 
  </tr> 
  <tr> 
   <td> <p>Custom Data Paragraph or Single Line Text  </p> </td> 
   <td> <p>2,000</p> </td> 
  </tr> 
  <tr> 
   <td> <p>Description field in the Report Builder</p> </td> 
   <td> <p>512</p> </td> 
  </tr> 
  <tr> 
   <td> <p>Drop-Down Menu Label</p> </td> 
   <td> <p>255</p> </td> 
  </tr> 
  <tr> 
   <td> <p>Object Name</p> </td> 
   <td> <p>255</p> </td> 
  </tr> 
 </tbody> 
</table>
