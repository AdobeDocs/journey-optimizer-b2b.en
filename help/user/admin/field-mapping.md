---
title: Default XDM Fields
description: Review the default attribute fields that are synchronized between the Adobe Experience Platform and Journey Optimizer B2B Edition.
feature: Data Management, Integrations
role: User
exl-id: 8c65fdec-e32d-4ba8-be7b-48522cc3dace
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
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
autotag-review: 2026-03-27T22:51:15.469Z
TQID: https://experienceleague.adobe.com/7GJOfL-V3OmCfzdgBIMFSxxLgwpw2Yuk0iBbmModKqQ
---
# Default XDM fields

Account audience data is stored as attributes in both XDM Business Account and XDM Business Person classes. The data is periodically synchronized between Adobe Experience Platform and Journey Optimizer B2B Edition. The following sections list the default sets of attributes. For the data types and value limits that apply to these and other managed fields, see [Supported field types and limits](./xdm-field-management.md#field-types-limits).

>[!TIP]
>
>You can model XDM Business Person and XDM Business Account classes in a many-to-many relationship by using the XDM Business Account Person Relation class as described in the [Experience Platform XDM documentation](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/tutorials/relationship-b2b){target="_blank"}.

>[!NOTE]
>
>Data Mirror and relational schemas are available to Adobe Journey Optimizer Orchestrated campaigns license holders. They are also available as a limited release for Customer Journey Analytics users, depending on your license and feature enablement. Contact your Adobe representative for access. Relational schemas are also available as a limited release for Adobe Journey Optimizer B2B Edition.

## XDM Business Account Person Relation attributes

| [Property](https://github.com/adobe/xdm/blob/master/docs/reference/mixins/profile/b2b-person-details.schema.md){target="_blank"} | Display name | Journey Optimizer B2B display name | Data type | Description |
| --- | --- | --- | --- | --- |
| `personRoles` | Person Roles | Role | String array | An array of roles associated with the person on the account, such as `owner, accountant, designer`. |

## XDM Business Person attributes

>[!IMPORTANT]
>
>The email address attribute is required and must be populated for proper functionality. By default, the system uses `workEmail.Address`. If you intend to use a different attribute, contact Adobe Support before publishing any journeys to ensure proper configuration.<br/>
>
>Ensure that the email attribute is not null, as this can impact data sync and downstream processes.
><ul><li>If the email attribute is null in Real-time CDP B2B and the person exists in Journey Optimizer B2B Edition, the attribute in is overwritten in Journey Optimizer B2B Edition with a null value during sync. It subsequently persists in Marketo Engage as null.<li>If the email attribute is null in Real-time CDP B2B and the person does not exist in Journey Optimizer B2B Edition, the person record is not synched.<ul/>

| [Property](https://github.com/adobe/xdm/blob/master/docs/reference/mixins/profile/b2b-person-details.schema.md){target="_blank"} | Display name | Journey Optimizer B2B display name | Data type | Description |
| --- | --- | --- | --- | --- |
| `b2b.isMarketingSuspended` | Marketing Suspended Indicator | Marketing Suspended | Boolean | The value indicates whether marketing is suspended for the person. |
| `b2b.marketingSuspendedCause` | Marketing Suspended Cause | Marketing Suspended Cause | String | If marketing is suspended for the person, this property provides the reason why. |
| `b2b.personStatus` | Person Status | Lead Status | String | Field recording the current marketing/sales status of the Person. |
| `consents.marketing.email.reason` | Opt-out reason | Unsubscribed Reason | String | Reason associated with the email opt-out. |
| `consents.marketing.email.val` | Unsubscribed | Unsubscribed | String | If unsubscribed is true (for example, value = 1), then set `consents.marketing.email.val` as (n). If unsubscribed is false (for example, value = 0), then set `consents.marketing.email.val` as null. |
| `extendedWorkDetails.jobTitle` | Job Title | Job Title | String | Job title of the person. |
| `faxPhone.number` | Number | Fax Number | String | Fax phone number. |
| `mobilePhone.number` | Number | Mobile Phone Number | String | The mobile phone number associated with the person. |
| `person.birthDate` | Birth date(YYY-MM-DD) | Date of Birth | String | The full date that a person was born. YYYY-MM-DD |
| `person.name.courtesyTitle` | Courtesy Title | Salutation | String | Normally an abbreviation of a person's title, honorific, or salutation. The courtesyTitle is used in front of the full or last name in opening texts. For example, Mr., Ms., or Dr. |
| `person.name.firstName` | First Name | First Name | String | The first segment of the name in the written order that is most commonly accepted in the language of the name. In many cultures, it is the preferred personal or given name. The firstName and lastName properties have been introduced to maintain compatibility with existing systems that model names in a simplified, non-semantic, and non-internationalizable way. Using `xdm:fullName` is always preferable. |
| `person.name.lastName` | Last Name | Last Name | String | The last segment of the name in the written order that is most commonly accepted in the language of the name. In many cultures, it is the inherited family name, surname, patronymic, or matronymic name. The firstName and lastName properties have been introduced to maintain compatibility with existing systems that model names in a simplified, non-semantic, and non-internationalizable way. Using `xdm:fullName` is always preferable. |
| `person.name.middleName` | Middle Name | Middle Name | String | Middle, alternative, or additional names supplied between the first name and last name. |
| `workAddress.city ` | City | City | String | The name of the city. |
| `workAddress.country` | Country | Country | String | The name of the government-administered territory. Other than `xdm:countryCode`, it is a free-form field that can have the country name in any language. |
| `workAddress.postalCode` | Postal code | Postal Code | String | The postal code of the location. Postal codes are not available for all countries. In some countries, it contains only part of the postal code. |
| `workAddress.state` | State | State | String | The name of the state for the address. It is a free-form field. |
| `workAddress.street1` | Street 1 | Address | String | Primary street level information, apartment number, street number, and street name. |
| `workEmail.address` | Address | Email Address | String | **Required field** <br/>The technical address, for example, `<name@domain.com>` as commonly defined in RFC2822 and subsequent standards. |
| `workEmail.status` | Status | Email Suspended | String | An indication as to the ability to use the email address. |
| `workPhone.number` | Number | Phone Number | String | Work phone number. |

## XDM Business Account attributes

>[!IMPORTANT]
>
>The `accountName` attribute is required. If it is empty for an account in an account audience, that account is not ingested and is omitted from account journeys and buying groups that reference the audience. 

| [Property](https://github.com/adobe/xdm/blob/master/docs/reference/mixins/account/account-details.schema.md){target="_blank"} | Display name | Journey Optimizer B2B display name | Data type | Description |
| --- | --- | --- | --- | --- |
| `accountBillingAddress.city` | City | City | String | The name of the city used in the billing address. |
| `accountBillingAddress.country` | Country | Country | String | The name of the government-administered territory used in the billing address. Other than `xdm:countryCode`, it is a free-form field that can have the country name in any language. |
| `accountBillingAddress.postalCode` | Postal code | Address Postal Code | String | The postal code of the location of the billing address. Postal codes are not available for all countries. In some countries, it contains only part of the postal code. |
| `accountBillingAddress.region` | Region | Address Region | String | The region, county, or district portion of the billing address. |
| `accountBillingAddress.state` | State | State | String | The name of the state for the billing address. It is a free-form field. |
| `accountBillingAddress.street1` | Street 1 | Street 1 | String | Primary street level information for the billing address, which would typically include the apartment number, street number, and street name. |
| `accountName` | Name | Name | String | **Required field** <br/>Name of the company. Up to 255 characters are allowed in this field. |
| `accountOrganization.annualRevenue.amount` | Annual Revenue | Annual Revenue | Number | Estimated amount of annual revenue of the organization. |
| `accountOrganization.industry` | Industry | Industry | String | The industry attributed to the organization. It is a free-form field, and it is advisable to use a structured value for queries or to use the `xdm:classifier` property. |
| `accountOrganization.logoUrl` | Logo Url | Logo Url | String | Path to be combined with the URL of a Salesforce instance (for example, `https://yourInstance.salesforce.com/`) to generate a URL to request the social network profile image associated with the account. The generated URL returns an HTTP redirect (code 302) to the social network profile image for the account. |
| `accountOrganization.numberOfEmployees` | Number of employees | Num Employees | Integer | The number of employees at the organization. |
| `accountOrganization.SICCode` | SIC Code | SIC Code | String | The Standard Industrial Classification (SIC) code is a four-digit code that categorizes the industries that companies belong to based on their business activities. |
| `accountOrganization.website` | Website URL | Domain Name | String | The URL of the organization's website. |
| `accountPhone.number` | N/A | Account Phone Number | String | The phone number associated with the account. |
| `accountSourceType` | N/A | Source Type | String | Source type for the account. |

<!--
 ## XDM Business Opportunity attributes

Additionally, opportunity data is stored as attributes in the XDM Business Opportunity class, which can be associated with the XDM Business Account class through a many-to-one relationship, as described in the [Experience Platform documentation](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/tutorials/relationship-b2b#relationship-field){target="_blank"}.

| [Property](https://github.com/adobe/xdm/blob/master/docs/reference/adobe/experience/marketo/opportunity-marketo.schema.md){target="_blank"} | Display name | Journey Optimizer B2B display name | Data type | Description |
| --- | --- | --- | --- | --- |
| `expectedCloseDate` | Expected Close Date | Expected opportunity close date | String | Expected date of closure for the opportunity. |
| `expectedRevenue.amount` | Expected Revenue | Total opportunity expected revenue | String | Calculated revenue based on the Amount and Probability. |
| `fiscalQuarter` | Fiscal Quarter | Opportunity fiscal quarter | String | The targeted fiscal quarter for the opportunity. |
| `fiscalYear` | Fiscal Year | Opportunity fiscal year | String | The targeted fiscal year for the opportunity. |
| `forecastCategory` | Forecast Category | Opportunity Forecast category | String | Forecast Category determined by the opportunity Stage value. |
| `forecastCategoryName` | Forecast Category Name | Opportunity forecast category name | String | Forecast category name that is displayed in reports for a particular forecast category. |
| `isClosed` | Closed Flag | Opportunity closed | String | Flag that indicates if the opportunity is closed. |
| `isWon` | Won Flag | Opportunity won | String | Flag that indicates if the opportunity is won. |
| `lastActivityDate` | Last Activity Date | Last activity date | String | Last activity date for the opportunity. |
| `leadSource` | Lead Source | Lead source | String | Source of the opportunity, such as Advertisement, Partner, or Web. |
| `nextStep` | Next Step | Opportunity next step | String | Description of the next task for closing the opportunity. |
| `opportunityAmount.amount` | Opportunity Amount | Total Opportunity Amount | String | Estimated total sale amount for the opportunity. |
| `opportunityDescription` | Opportunity Description | Opportunity description | String | Additional information to describe the opportunity, such as possible products to sell or past purchases from the customer. |
| `opportunityName` | Opportunity Name | Opportunity name | String | Subject or descriptive name, such as the expected order or company name, for the opportunity. |
| `opportunityQuantity` | Opportunity Quantity | Opportunity quantity | String | Total of all quantity field values for all products in the related Products list for the opportunity. |
| `opportunityStage` | Opportunity Stage | Opportunity stage | String | Sales stage of the opportunity to aid the sales team in their efforts to win it. |
| `opportunityType` | Opportunity Type | Opportunity type | String | Type assigned to the opportunity, such as _Existing Business_ or _New Business_ |
| `probabilityPercentage` | Probability Percentage | Opportunity probability percentage | String | Likelihood of closing the opportunity, stated as a percentage. |
 
-->