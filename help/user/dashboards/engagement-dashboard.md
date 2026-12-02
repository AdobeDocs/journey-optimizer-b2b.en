---
title: Engagement Overview Dashboard
description: Understand how activity and filters determine engaged and not engaged counts for accounts, buying groups, and people in the Engagement Overview dashboard.
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
---
# Engagement Overview dashboard

Use the Engagement Overview dashboard in [!DNL Adobe Journey Optimizer B2B Edition] to monitor engagement across accounts, buying groups, and people. Donut charts summarize engagement status, and line charts show changes over time.

To access the _Engagement dashboard_, select the **[!UICONTROL Dashboard]** item in the left navigation. Then select the **[!UICONTROL Engagement]** tab at the top of the page.

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![Engagement dashboard](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## Dashboard population rules {#dashboard-population}

The dashboard counts distinct accounts, buying groups, and people with activity matching the selected date range and attribute filters. Counts exclude deleted records and require the relevant active relationships.

The matching records are classified as follows:

* **[!UICONTROL Engaged]**: Records with at least one qualifying inbound engagement activity during the selected reporting period.
* **[!UICONTROL Not engaged]**: Records with matching activity but no qualifying inbound engagement activity during that period.

The [!UICONTROL Not engaged] count does not include every inactive record in your database. A record must have activity matching the selected date range and filters to appear in either category.

These classifications are separate from [engagement scores](../buying-groups/engagement-scores.md), which use weighted activities and roles to calculate numerical scores. The dashboard uses qualifying activity during the reporting period, not a numerical score threshold.

Unlike the [Web engagement dashboard](./web-engagement-dashboard.md), which counts page views, this dashboard counts distinct records with matching activity. The two dashboards measure different aspects of engagement, so their totals are not directly comparable.

## Engagement by accounts / buying group / people {#engagement-accounts-buying-groups-people}

The circle charts divide matching accounts, buying groups, or people into [!UICONTROL Engaged] and [!UICONTROL Not engaged] categories. The central figure displays the total count of matching records for that chart.

![Engagement by accounts and by people](assets/engagement-accounts.png){width="500"}

## Accounts / buying groups / people engaged over time {#engagement-over-time}

These line charts display counts of matching accounts, buying groups, or people over time. Separate lines show [!UICONTROL Engaged] and [!UICONTROL Not engaged] records. Hover over a line to view the count for a given date.

![Engagement by accounts and by people over time](assets/engagement-accounts-over-time.png){width="500"}

## Filter the data {#filter-data}

You can filter the displayed data by date range and attributes.

### Date range filter {#date-range-filter}

Use the _[!UICONTROL Date range filter]_ at the top right to filter the data according to the date range.

![Filter the displayed data by date range](./assets/engagement-date-filter.png){width="380"}

For the **[!UICONTROL Custom]** range, click the _Calendar_  ( ![Calendar icon](../assets/do-not-localize/icon-calendar.svg) ) icon to specify a start and end date. The end date defaults to the current day.

![Filter the displayed data by attributes](./assets/engagement-date-filter-custom.png){width="380"}

### Attribute filter {#attribute-filter}

Click the _Filter_ ( ![Filter icon](../assets/do-not-localize/icon-filter.svg) ) icon at the top left to filter the displayed data using any of these attributes:

* Solution interest
* Engagement type
* Region
* Industry
* Buying group member role

![Filter the displayed data by attributes](./assets/engagement-dashboard-filters.png){width="500"}

Select as many values for each attribute as you want to use to filter the data and click **[!UICONTROL Apply]**.

## Engage with the data {#engage-with-data}

To engage with the data, use the _More_ ( **...** ) menu at the top-right of each chart.

![Engagement dashboard data - action menu](assets/engagement-action-menu.png){width="300"}

### Drill through {#drill-through}

For a circle chart, choose **[!UICONTROL Drill through]** for an in-depth analysis of individual group engagement data.

The global filters (data range and attributes) applied to the dashboard are carried over. Click the _Filter_ ( ![Filter icon](../assets/do-not-localize/icon-filter.svg) ) icon at the top left to [change the attribute filters](#filter-data) for the drill-through view. Use the date range selector at the top right to [change the date range](#date-range-filter) for the drill-through view.

![Drill through to access the graph data](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| Engagement by accounts | Engagement by buying groups | Engagement by people |
| ---------------------- | --------------------------- | -------------------- |
| <li>Account name <li>Status <li>People engaged (number)<li>Engagement activities (number) <li>Last Engagement (date) | <li>Buying group <li>Account <li>Solution interest <li>Status <li>Engagement activities (number) | <li>Name <li>Status <li>Email (address) <li>Engagement activities (number) <li>Last engagement (date) |

You can click the _More_ menu icon ( **...** ) at the top-right and choose **[!UICONTROL View more]** to [view extended data and insights](#view-more).

### View more {#view-more}

Choose **[!UICONTROL View more]** for extended data and insights.

![Engagement by accounts and by people](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

Depending on the chart, there is extended data for the following:

| Engagement by accounts / buying groups / people | Accounts /buying groups / people engaged over time |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>Engaged <li>Not Engaged | <li>Date <li>Accounts / Buying groups / People (number) <li>Engaged / Not engaged |

To copy the extended data, click **[!UICONTROL Download CSV]** at the top right.
