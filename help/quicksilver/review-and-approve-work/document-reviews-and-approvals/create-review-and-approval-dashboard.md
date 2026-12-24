---
product-area: documents
navigation-topic: approvals
title: Create a review and approval dashboard
description: You can review approvals metrics in Canvas Dashboards.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 48f8605b-c342-493b-96e7-f73248e34b35
TQID: 'https://experienceleague.adobe.com/c8-TIFSw6jfjZq-S76dP7SSrf69EFAfjB-OPAJJdVOQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
---
# Create a report dashboard for review and approvals

You can create a report dashboard in the Canvas Dashboards area to display both high-level and detailed information about reviews and approvals with Unified Approvals functionality.

>[!IMPORTANT]
>
>This functionality is available only for customers using Unified Approvals service and enrolled in the Canvas Dashboards beta. For more information, see [Canvas Dashboards beta information](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md).


![example dashboard](assets/whole-dashboard.png)

## Create a dashboard

{{step1-to-dashboards}}

1. In the left panel, click **Canvas Dashboards**.
1. Click **New Dashboard**. 
1. Name your dashboard.
1. (Optional) Add a description.
1. (Optional) If you have multiple currencies defined in your Workfront instance, you can also select a default currency for the dashboard.
1. Click **Create**.
    ![Add dashboard name and description](assets/create-a-dashboard.png)

Once you create a dashboard, you can start adding KPIs, Charts, and Tables. See the following sections for more information:

* [Add high-level review and approval information with KPIs and Charts](#add-high-level-review-and-approval-information-with-kpis-and-charts)
* [Add detailed review and approval information with Tables](#add-detailed-review-and-approval-information-with-tables)

## Add high-level review and approval information with KPIs and Charts

You can view high-level information about document approvals with KPIs and charts. 

For more information, see [Build a KPI report](/help/quicksilver/reports-and-dashboards/canvas-dashboards/add-reports/build-kpi-report.md) and [Build a chart report](/help/quicksilver/reports-and-dashboards/canvas-dashboards/add-reports/build-chart-report.md).

### KPIs

![KPI examples](assets/kpi-dashboard.png)

#### Pending approvals

1. [Create a dashboard](#create-a-dashboard) as described in the section above. 
1. In the top-right corner of the dashboard details page, click **Add report**. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **KPI**.

1. In the upper-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Type *Pending* in the **Name** field. 
    1. Type *Pending approvals* in the **Description** field. This displays as a caption below the KPI value. 

1. Follow the steps below to configure the **Build KPI** section: 

    1. In the left panel, click the **Build KPI** ![Build KPI icon](assets/build-kpi-icon.png).

    1. Click **Select field**.  

    1. Locate and select the **Approval** folder.

    1. Select **Status**.

    1. In the **Aggregation type** drop-down, select **Count**. 

1. Follow the steps below to configure the **Filter** section: 

    1. In the left panel, click the **Filter** ![Filter icon](assets/filter-icon.png) icon. 

    1. Select **Edit filter**. 

    1. Click **Add condition**. 

    1. Click into the empty condition filter, click **Pick a Field**, then choose **Status**.
    1. Leave the operator as **Equal**, then choose **Pending Review**.

    1. Click **Add condition**. 
    1. Click into the empty condition filter, click **Pick a Field**, then choose **Approval Type**.
    1. Leave the operator as **Equal**, then select **Document Version**.

    ![pending kpi filter example](assets/pending-kpi-filter.png)

   

1. Click **Save** in the top-right corner of the screen.


#### Overdue approvals

1. [Create a dashboard](#create-a-dashboard) as described in the section above. 
1. In the top-right corner of the dashboard details page, click **Add report**. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **KPI**.

1. In the upper-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Type _Overdue_ in the **Name** field. 
    1. Type _Approval Stage Deadline in the Past_ in the **Description** field. This description displays as a caption below the KPI value. 

1. Follow the steps below to configure the **Build KPI** section: 

    1. In the left panel, click the **Build KPI** ![Build KPI icon](assets/build-kpi-icon.png).

    1. Click **Select field**.  

    1. Locate and select the **Approval** folder.

    1. Select **Status**.

    1. In the **Aggregation type** drop-down, select **Count**. 

1. Follow the steps below to configure the **Filter** section: 

    1. In the left panel, click the **Filter** ![Filter icon](assets/filter-icon.png) icon. 

    1. Select **Edit filter**. 

    1. Click **Add condition**. 

    1. Click into the empty condition filter, then click **Pick a Field**.
    
    1. Select **Approval Stages** > **Deadline**.
    1. Change the operator to **Less Than**.
    1. Toggle **Set relative date** to **ON**, then type _$$TODAY_ in the textbox.
    ![overdue kpi filter example](assets/overdue-kpi-filter.png)
    1. Click **Add condition**.
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Status**.
    1. Change the operator to **Not Contains**, then choose **Approved**.
    ![overdue kpi filter example 2](assets/overdue-kpi-filter-2.png)

    1. Click **Add condition**. 
    1. Click into the empty condition filter, click **Pick a Field**, then choose **Approval Type**.
    1. Leave the operator as **Equal**, then select **Document Version**.

1. Click **Save** in the top-right corner of the screen.


#### Completed approvals


1. [Create a dashboard](#create-a-dashboard) as described in the section above. 
1. In the top-right corner of the dashboard details page, click **Add report**. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **KPI**.

1. In the upper-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Type _Completed_  in the **Name** field. 
    1. Type _Approval Status Count_ in the **Description** field. This description displays as a caption below the KPI value.  

1. Follow the steps below to configure the **Build KPI** section: 

    1. In the left panel, click the **Build KPI** ![Build KPI icon](assets/build-kpi-icon.png).

    1. Click **Select field**.  

    1. Locate and select the **Approval** folder.

    1. Select **Status**.

    1. In the **Aggregation type** drop-down, select **Count**.

1. Follow the steps below to configure the **Filter** section: 

    1. In the left panel, click the **Filter** ![Filter icon](assets/filter-icon.png) icon. 

    1. Select **Edit filter**. 

    1. Click **Add condition**. 

    1. Click into the empty condition filter, then click **Pick a Field**.
    
    1. Select **Status**.

    1. Change the operator to **Contains**, and choose **Approved**.
    ![completed kpi filter example](assets/completed-kpi-filter.png)
    1. Click **Add condition**. 
    1. Click **And** to change it to **Or**.
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Status**.
    1. Change the operator to **Equal**, then choose **Reviewed**.
    ![completed kpi filter example](assets/completed-kpi-filter-2.png)

    1. Click **Add condition**. 
    1. Click into the empty condition filter, click **Pick a Field**, then choose **Approval Type**.
    1. Leave the operator as **Equal**, then select **Document Version**.

1. Click **Save** in the top-right corner of the screen.

#### Abandoned approvals

1. [Create a dashboard](#create-a-dashboard) as described in the section above. 
1. In the top-right corner of the dashboard details page, click **Add report**. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **KPI**.

1. In the upper-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Type _Abandoned_  in the **Name** field. 
    1. Type _Approval deadline over 2 weeks past_ in the **Description** field. This description displays as a caption below the KPI value. 

1. Follow the steps below to configure the **Build KPI** section: 

    1. In the left panel, click the **Build KPI** ![Build KPI icon](assets/build-kpi-icon.png).

    1. Click **Select field**.  

    1. Locate and select the **Approval stage** folder.

    1. Select **Deadline**.

    1. In the **Aggregation type** drop-down, select **Count**.

1. Follow the steps below to configure the **Filter** section: 

    1. In the left panel, click the **Filter** ![Filter icon](assets/filter-icon.png) icon. 

    1. Select **Edit filter**. 

    1. Click **Add condition**. 

    1. Click into the empty condition filter, click **Pick a Field**.
    
    1. Select **Status**.

    1. Change the operator to **Not Contains**, and choose **Approved**.
    ![abandoned kpi filter example](assets/abandoned-kpi-filter.png)
    1. Click **Add condition**.
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Deadline**.
    1. Change the operator to **Less Than**, then toggle **Set relative date** to **ON**.
    1. Type _$$TODAY-2w_ in the textbox.
    ![abandoned kpi filter example](assets/abandoned-kpi-filter-2.png)

    1. Click **Add condition**.
    1. Click into the empty condition filter, click **Pick a Field**, then choose the **Approval relationship** and then **Approval Type**.
    1. Leave the operator as **Equal**, then select **Document Version**.

1. Click **Save** in the top-right corner of the screen.

### Charts

![Chart examples](assets/chart-dashboard.png)

#### Approvals by decision bar chart

1. [Create a dashboard](#create-a-dashboard) as described in the section above. 
1. In the top-right corner of the dashboard details page, click **Add report**. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **Chart**.

1. In the upper-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Type _Approvals by decision_ in the **Name** field. 
    1. (Optional) Type a description in the **Description** field. This text displays as a tooltip next to the chart name. 
1. Follow the steps below to configure the **Build chart** section: 

    1. In the left panel, click the **Build chart** ![Build chart icon](assets/build-chart-icon.png) icon.

    1. In the **Chart type** drop-down menu, leave **Bar** selected. 
    1. In the **Bar type** drop-down menu, leave **Simple** selected.
    1. Click **Update field** for the **Bottom (X) axis**, then select **Approval** > **Status**. 
    1. Set the **Aggregation type** to **Count**. 
    1. Click **Update field** for the **Left (Y) axis**, then select **Status**. 
1. Follow the steps below to configure the **Filter** section: 
    1. In the left panel, click the **Filter** ![filter tab icon](assets/filter-tab.png) icon.
    1. Click **Edit Filter**, then **Add condition**.
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Document Version** > **Version**.
    1. Change the operator to **Is Not Null**.
    ![filter example](assets/approvals-by-decision-chart-filter.png)

    1. Click **Add condition**. 
    1. Click into the empty condition filter, click **Pick a Field**, then choose **Approval Type**.
    1. Leave the operator as **Equal**, then select **Document Version**.

1. Click **Save** in the top-right corner of the screen.


#### Revisions bar chart

1. [Create a dashboard](#create-a-dashboard) as described in the section above. 
1. In the top-right corner of the dashboard details page, click **Add report**. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **Chart**.

1. In the upper-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Type _Revisions_ in the **Name** field. 
    1. Type _Number of revisions for documents with incomplete decisions planned before the end of this month_ in the **Description** field. This text displays as a tooltip next to the chart name. 

1. Follow the steps below to configure the **Build chart** section: 

    1. In the left panel, click the **Build chart** ![Build chart icon](assets/build-chart-icon.png) icon.

    1. In the **Chart type** drop-down menu, leave **Bar** selected. 
    1. In the **Bar type** drop-down menu, leave **Simple** selected.
    1. Click **Update field** for the **Bottom (X) axis**, then select **Approval** > **Document Version** > **Version**. 
    1. Set the **Aggregation type** to **Count**. 
    1. Click **Update field** for the **Left (Y) axis**, then select **Approval** > **Document Version** > **Document** > **Name**. 

1. Follow the steps below to configure the **Filter** section: 
    1. In the left panel, click the **Filter** ![filter tab icon](assets/filter-tab.png) icon.
    1. Click **Edit Filter**, then **Add condition**.
    1. Click into the empty condition filter, then click **Pick a Field**.

    1. Select the applicable decision date field under **Approval stages** (note: **Approval stage participants** is not currently available under **Approval stages** in the filter picker).

    1. Change the operator to **Is Null**.
    ![revisions chart filter example](assets/revision-chart-filter.png)
    1. Click **Add condition**.
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Approval stages** > **Deadline**.
    1. Change the operator to **Less Than or Equal**, then toggle **Set relative date** to **ON**.
    1. Type _$$TODAYem_ in the textbox.
    ![Revisions chart filter example](assets/revision-chart-filter-2.png)

    1. Click **Add condition**. 
    1. Click into the empty condition filter, click **Pick a Field**, then choose **Approval Type**.
    1. Leave the operator as **Equal**, then select **Document Version**.

1. Click **Save** in the top-right corner of the screen.

## Add detailed review and approval information with Tables

For more information on building a table report, see [Build a table report](/help/quicksilver/reports-and-dashboards/canvas-dashboards/add-reports/build-table-report.md).

![table example](assets/table-dashboard.png)

### Pending approvals list 

1. [Create a dashboard](#create-a-dashboard) as described in the section above. 
1. In the top-right corner of the dashboard details page, click **Add report**. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **Table**.

1. In the upper-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Type _Pending approvals_ in the **Name** field. 
    1. Type a description in the **Description** field. This text displays as a tooltip next to the chart name. 

1. Follow the steps below to configure the **Build table** section: 

    1. In the left panel, click the **Table columns** ![Table columns icon](assets/drilldown-column.png) icon.
    1. Click **Add column**.
    1. Scroll down and select **Approval** > **Status**.
    1. Add the following columns:

    <table>
    <tr>
    <td><strong>Project name</strong></td>
    <td>Document Version > Document > Project > Name</td>
    </tr>
    <tr>
    <td><strong>Document name</strong></td>
    <td>Document Version > Document > type <em>Name</em> in the search box.</td>
    </tr>
    <tr>
    <td><strong>Document version</strong></td>
    <td>Document Version > Document > Current Version > Version</td>
    </tr>
    <tr>
    <td><strong>Deadline</strong></td>
    <td>Approval > Approval Stages > Deadline</td>
    </tr>
    <tr>
    <td><strong>Requested by</strong></td>
    <td>Approval > Approval Stages > Approval Stage Participants* > Requester > type <em>Name</em> in the search box.</td>
    </tr>
    <tr>
    <td><strong>Requested date</strong></td>
    <td>Approval > Approval Stages > Approval Stage Participants* > Created at</td>
    </tr>
    <tr>
    <td><strong>Approver</strong></td>
    <td>Approval > Approval Stages > Approval Stage Participants* > Participant User > type <em>Name</em> in the search box.</td>
    </tr>
    </table>


    *Approval Stage Participants is truncated to _Approval Stage Pa.._
    

1. Follow the steps below to configure the **Filter** section: 
    1. In the left panel, click the **Filter** ![filter tab icon](assets/filter-tab.png) icon.
    1. Click **Edit Filter**, then **Add condition**.
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Status**.
    1. Change the operator to **Equal**, then choose **Pending Review**.
        ![pending approval table filter example](assets/pending-approval-table-filter.png)


    1. Click **Add condition**. 
    1. Click into the empty condition filter, click **Pick a Field**, then choose **Approval Type**.
    1. Leave the operator as **Equal**, then select **Document Version**.

    1. (Optional) Add additional filters as described in the **Optional filters** section below.
1. Click **Save** in the top-right corner of the screen.


**Optional filters**

To view more specific information depending on your use case, you can add additional filter conditions. You may want to recreate the table and add new filter conditions per use case.

+++ Expand to view additional filter options

**My Projects**

1. Click **Edit Filter** > **Add condition**:
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Document version** > **Document** > **Project** > **Owner** > type _Name_ in the search box. 
    1. Change the operator to **Equal**, then choose **Me (Logged in user)** to display projects in Workfront where you are marked as the project owner.
        ![pending approval table filter example](assets/pending-approvals-my-project-filter.png)
1. Click **Save** in the top-right corner of the screen.

**Approvals I've submitted**

1. Click **Edit Filter** > **Add condition**:
    1. Click into the empty condition filter, click **Pick a Field**.
    1. Select **Approval Stages** > **Approval Stage Participants** > **Requester** > type _Name_ in the search box. 
    1. Change the operator to **Equal**, then choose **Me (Logged in user)** to display projects in Workfront where you are marked as the project owner.
        ![pending approval table filter example](assets/pending-approvals-my-project-filter.png)
1. Click **Save** in the top-right corner of the screen.

+++

### Overdue approvals list

1. [Create a dashboard](#create-a-dashboard) as described in the section above. 

1. In the top-right corner of the dashboard details page, click **Add report**. 

1. In the **Add report** box, select **Create report**.  

1. On the left side, select **Table**.

1. In the upper-right corner, click **Create report**.  

1. Follow the steps below to configure the **Details** section: 

    1. Type _Overdue approvals_ in the **Name** field. 
    1. (Optional) Type a description in the **Description** field. This text displays as a tooltip next to the chart name. 

1. Follow the steps below to configure the **Build table** section: 

    1. In the left panel, click the **Table columns** ![Table columns icon](assets/drilldown-column.png) icon.
    1. Click **Add column**.
    1. Scroll down and select **Approvals** > **Status**.
    1. Add the following columns:

        <table>
        <tr>
        <td><strong>Project name</strong></td>
        <td>Document Version > Document > Project > Name</td>
        </tr>
        <tr>
        <td><strong>Document name</strong></td>
        <td>Document Version > Document > type <em>Name</em> in the search box.</td>
        </tr>
        <tr>
        <td><strong>Document version</strong></td>
        <td>Document Version > Document > Version</td>
        </tr>
        <tr>
        <td><strong>Deadline</strong></td>
        <td>Approval > Approval Stages > Deadline</td>
        </tr>
        <tr>
        <td><strong>Requested by</strong></td>
        <td>Approval > Approval Stages > Approval Stage Participants* > Requester > type <em>Name</em> in the search box.</td>
        </tr>
        <tr>
        <td><strong>Requested date</strong></td>
        <td>Approval > Approval Stages > Approval Stage Participants* > Created at</td>
        </tr>
        <tr>
        <td><strong>Approver</strong></td>
        <td>Approval > Approval Stages > Approval Stage Participants* > Participant User > type <em>Name</em> in the search box.</td>
        </tr>
        </table>

        *Approval Stage Participants is truncated to _Approval Stage Pa.._

1. Follow the steps below to configure the **Filter** section: 
    1. In the left panel, click the **Filter** ![filter tab icon](assets/filter-tab.png) icon.
    1. Click **Edit Filter**, then **Add condition**.
    1. Click into the empty condition filter, then click **Pick a Field**.
    1. Select **Approval Stages** > **Deadline**.
    1. Change the operator to **Less than**, then toggle **Set relative date** to **ON**.
    1. Type _$$TODAY_ in the text field. 
        ![overdue approval table filter example](assets/overdue-approval.png)
    1. (Optional) Add additional filters as described in the **Optional filters** section below.
1. Click **Save** in the top-right corner of the screen.



**Optional filters**

To view more specific information depending on your use case, you can add additional filter conditions. You may want to recreate the table, and add new, optional filter conditions per use case.

+++ Expand to view additional filter options

**My Projects**

1. Click **Edit Filter** > **Add condition**:
    1. Click into the empty condition filter, click **Pick a Field**.
    1. Select **Document version** > **Document** > **Project** > **Owner** > type _Name_ in the search box. 
    1. Change the operator to **Equal**, then choose **Me (Logged in User)** to display projects in Workfront in which you are marked as the project owner.
        ![pending approval table filter example](assets/pending-approvals-my-project-filter.png)
1. Click **Save** in the top-right corner of the screen.

**Approvals I've submitted**

1. Click **Edit Filter** > **Add condition**:
    1. Click into the empty condition filter, click **Pick a Field**.
    1. Select **Approval Stages** > **Approval Stage Participants** > **Requester** > type _Name_ in the search box. 
    1. Change the operator to **Equal**, then choose **Me (Logged in User)** to display projects in Workfront in which you are marked as the project owner.
        ![pending approval table filter example](assets/pending-approvals-my-project-filter.png)
1. Click **Save** in the top-right corner of the screen.

**My team**

1. Click **Edit Filter** > **Add condition**:
    1. Click into the empty condition filter, click **Pick a Field**.
    1. Select **Approval Stages** > **Approval Stage Participants** > **Participant Team** > type _Name_ in the search box. 
    1. Change the operator to **Equal**, then choose **My default teams (Logged in User)** or **My other teams (Logged in User)** to display projects assigned to either your default team or other teams you are on.
        ![pending approval table filter example](assets/approvals-ive-submitted-filter.png)

    1. Click **Add condition**.
    1. Click into the empty condition filter, click **Pick a Field**, then choose the Approval relationship and then Approval Type.
    1. Leave the operator as **Equal**, then select Document Version.

1. Click **Save** in the top-right corner of the screen.
+++
