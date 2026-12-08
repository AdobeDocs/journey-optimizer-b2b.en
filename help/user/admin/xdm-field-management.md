---
title: XDM Field Management
description: Use XDM field management to control the data that is available to Journey Optimizer B2B Edition.
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
---
# XDM field management

Experience Data Model (XDM) fields are schema elements that provide data to the [!DNL Journey Optimizer B2B Edition] application. Use XDM fields as filters and constraints in journey nodes, buying groups, and for content features, such as email personalization and conditional content.

Schemas define fields based on standard XDM profiles. Standard XDM configurations include Individual Profile, Business Account, and Experience Event. Relational schemas also define fields that allow you to model structured data similarly to traditional relational databases.

Adobe Experience Platform (AEP) schemas typically contain many fields in complex hierarchies. Traversing XDM schema trees takes time. XDM field management streamlines field selection by displaying only the fields that are relevant to your journeys, buying groups, and personalization.  Administrators enable these fields for use in Journey Optimizer B2B Edition, including which are read-only or editable.

Administrators who understand XDM and collaborate with data engineers or B2B customer data platform (CDP) data modeling stakeholders use the following steps to configure XDM fields for [!DNL Journey Optimizer B2B Edition].

## Access XDM configurations

1. In the left navigation, choose **[!UICONTROL Administration]** > **[!UICONTROL Configuration]**.

1. Click **[!UICONTROL XDM Configurations]** on the intermediate panel.

   * Use the **[!UICONTROL Standard]** and **[!UICONTROL Relational]** tabs to add new fields and make them available in Journey Optimizer B2B Edition.

   * Use the **[!UICONTROL Events]** tab to [select specific AEP Experience Events and their associated fields](./configure-aep-events.md) to use for journey event nodes.

## Supported field types and limits {#field-types-limits}

[!DNL Journey Optimizer B2B Edition] maps each XDM field that you select to a compatible field type. The target type can have a tighter limit than the XDM schema. For example, an XDM string field has no default length limit, but [!DNL Journey Optimizer B2B Edition] limits string values to 255 or 2,000 characters.

The following table lists the supported XDM types and the limits that apply to their values:

| XDM type | Journey Optimizer B2B Edition type | Limit |
| --- | --- | --- |
| String | String | 255 characters for [default XDM fields](./field-mapping.md). 2,000 characters for other managed fields. |
| Number (double) | Float | Decimal values might be rounded. |
| Integer, long, short, byte | Integer | -2,147,483,648 to 2,147,483,647 |
| Boolean | Boolean | `true` or `false` |
| Date | Date | Year 1000 through 9999 |
| DateTime | DateTime | Year 1000 through 9999 |

Object, map, and array types are not supported. Enum fields use the limit of their underlying type. For example, a string enum field uses the string limit.

For person custom string attributes, values over 2,000 characters are trimmed. Account and opportunity sync reject over-limit values with error 610.

## Field selections

>[!IMPORTANT]
>
>You can update your field selection at any time by selecting new fields or deselecting fields that you no longer need. When you publish a journey using this schema, you lock the schema structure. Deleting or renaming the schema, adding new fields, or changing field types is not supported and could cause journey failures.

Use the following guideline for making field selections:

* Select only fields with [supported field types](#field-types-limits), and make sure that their values stay within the limits for each type.
* You can add new fields only after a schema is being used in a journey.
* Deleting, renaming, or changing field types can cause journey functionality issues. Exercise caution when manipulating schemas.
* Do not rename or delete schemas or modify keys in relational schemas.

### Standard schemas

In the _[!UICONTROL Standard]_ tab, you can edit _Managed fields_ and _Updatable fields_ for the standard classes:

* Managed fields appear in journeys, buying groups, and personalization features.
* Updatable fields serve as constraints for the _Update Account Profile_ and _Update Person Profile_ journey nodes.

![Standard classes tab showing XDM configuration](./assets/xdm-standard.png){width="600" zoomable="yes"}

The list includes two classes:

* **[!UICONTROL XDM Individual Profile]**
* **[!UICONTROL XDM Business Account]**

The displayed class information includes:

* Number of Managed fields
* Number of Updatable fields
* Last update time

To select fields from the union schema, click the class name to open the Managed fields selection dialog. Or, click the _More menu_ (**...**) icon and choose between Managed and Updatable fields.

![Click the More menu icon to choose between managed fields and updatable fields](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>A field must first be _Managed_ before it can be _Updatable_. The _Updatable fields_ that you select must exist in your user-provided schema. Your schema may not include required fields, except for system-defined fields.

#### Managed fields

When you choose **[!UICONTROL Managed fields]**, the _Select fields_ dialog lists all configurable fields.

1. Select up to 100 fields for each XDM schema.

   Use the _[!UICONTROL Search]_ field to filter the displayed list by name. Use the **[!UICONTROL Only show selected fields]** slider to review the current selections.

   ![Managed fields selection dialog for standard XDM schemas displaying configurable fields options](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. Click **[!UICONTROL Save]** to confirm your selections.

#### Updatable fields

To choose which fields are modified through **[!UICONTROL Update Account Profile]** or **[!UICONTROL Update Person Profile]** journey actions, set the updatable fields.

Before you configure updatable fields, they must reside in a custom dataset. For a walkthrough of the custom dataset workflow, see [Create datasets and ingest data](https://experienceleague.adobe.com/en/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"}, and use the **[!UICONTROL Create dataset from schema]** option. This dataset is used to isolate updatable fields. All updatable fields must be in this dataset.

>[!IMPORTANT]
>
>Guardrails for updatable fields:
>
>* Schemas - The schema must use the B2B Person primary identity (`b2b.personKey.sourceKey`). On the XDM Individual Profile class, any required fields in the schema must be system-defined, such as `identityMap` or `personID`.
>* Datasets - Do not use a dataset that is already in use for another purpose. As a best practice, create dedicated datasets specifically for storing updatable fields. Use a separate dataset for each XDM schema.

Create a dataset for Individual Profile, and another for Business Account. Select each new dataset during the configuration process:

1. For **[!UICONTROL Datasets]**, select the new data source that you created.

1. Choose the fields from the selected dataset.

   ![Dialog for selecting updatable fields from datasets in XDM schema configuration](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. Click **[!UICONTROL Save]** to apply your changes.

### Relational schemas

Relational schemas allow you to create custom data classes. With access to multiple datasets, you can create classes specifically tailored to your data needs. Use [relational schemas](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/schema/relational#) for business entities, such as purchases, licenses, and event registrations, in journey decisions and email personalization. You can select up to 20 schemas and up to 50 fields per schema.

There are multiple features that support the use of the configured relational schemas and fields:

* [Content personalization](../content/personalization.md#custom-datasets)
* [Journey decisioning (split paths)](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [Buying group roles](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) (B2B Person only)

>[!NOTE]
>
>This feature currently supports account-related and people-related custom object use cases, with plans to support more standard object use cases in the future.

You can create relational schemas using the schema editor (go to **[!UICONTROL Data Management]** > **[!UICONTROL Schemas]** in the left navigation).

>[!BEGINSHADEBOX]

**Schema requirements**

When [creating a schema for use with [!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/en/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data), the following configuration values are required:

* Behavior: Record
* Segmentation: Enabled
* Relationship type: Many-to-one
* Reference schema: B2B Account or B2B Person
* Required fields: Primary key, foreign key, and version descriptor
* Associated dataset: Defined and mapped to the schema

>[!ENDSHADEBOX]

To select relational schema fields for use in [!DNL Journey Optimizer B2B Edition]:

1. Select the **[!UICONTROL Relational]** tab to view your schemas.

   ![Relational schemas tab in Schema Editor showing business entity fields for Adobe Journey Optimizer B2B Edition](assets/xdm-relational.png){width="600" zoomable="yes"}

1. Click **[!UICONTROL Select relational XDM schema]**.

   >[!NOTE]
   >
   >In this beta feature release, only _Account and People many-to-one Custom Objects_ are supported.

1. Select a relational schema and click **[!UICONTROL Next]**.

   ![Select a relational schema in the dialog](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}      

1. Enter a namespace or use the default namespace. Click **[!UICONTROL Next]**.

   You can only set the namespace once and cannot reverse this action.

   ![The default namespace in the Create namespace dialog](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}   

1. Review the relational schema fields. 

   Click the _Info_ ![Info icon](../assets/do-not-localize/icon-info-light.svg) icon to view the field metadata.

1. Select the fields to enable for journeys and personalization.

   The platform automatically selects the following required fields:

   * Foreign key
   * Primary key
   * Version descriptor

   Use the _[!UICONTROL Search]_ field to filter the displayed list by name. Use the **[!UICONTROL Only show selected fields]** slider to review the current selections.

   ![Select fields for the relational schema in the dialog](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}   

1. Click **[!UICONTROL Save]**.
