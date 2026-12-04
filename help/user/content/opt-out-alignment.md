---
title: Align Email Opt-Outs with [!DNL Marketo Engage]
description: Learn how to keep email unsubscribes aligned across [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform], and a production [!DNL Marketo Engage] instance.
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
---
# Align email opt-outs with [!DNL Marketo Engage] {#align-opt-outs}

If you also use a production [!DNL Marketo Engage] instance, you can keep email opt-outs (unsubscribes) aligned across [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform], and [!DNL Marketo Engage]. A person who unsubscribes in one system is then suppressed in all of them. A production [!DNL Marketo Engage] instance is optional, so this page applies only if you use one. For information about how [!DNL Journey Optimizer B2B Edition] evaluates consent when sending, see [Consent preferences](./channels-consent-preferences.md).

## Systems involved {#align-systems}

| System | Role in opt-out alignment |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | The profile store and source of truth for [!DNL Journey Optimizer B2B Edition]. It holds the consent attribute that all sources update. |
| [!DNL Journey Optimizer B2B Edition] | Sends email and captures unsubscribes through an email unsubscribe event. |
| [!DNL Marketo Engage] instance provisioned for [!DNL Journey Optimizer B2B Edition] | A background instance that powers email delivery and workflows for [!DNL Journey Optimizer B2B Edition]. It is not customer-facing, and you do not use it directly. |
| Production [!DNL Marketo Engage] instance | Your primary [!DNL Marketo Engage] instance. It can run actions triggered from [!DNL Journey Optimizer B2B Edition], but it does not share data with [!DNL Journey Optimizer B2B Edition]. Its data reaches [!DNL Experience Platform] only when you set it up as a source connection. |

The following diagram shows how opt-outs move between these systems for each alignment option described later on this page.

![Three options align email consent across journey emails, [!DNL Marketo Engage], and [!DNL Experience Platform].](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## How consent is stored {#align-consent-storage}

All sources update a single consent attribute (opt-in or opt-out) on the [!DNL Experience Platform] profile. [!DNL Journey Optimizer B2B Edition] and [!DNL Marketo Engage] both write to the same attribute. Separately, an unsubscribe event is generated when a person opts out through an email, in both [!DNL Journey Optimizer B2B Edition] and [!DNL Marketo Engage].

| System | Field | Values |
| --- | --- | --- |
| [!DNL Experience Platform] (source of truth for [!DNL Journey Optimizer B2B Edition]) | `consents.marketing.email.val` | `n` (opted out), or no value |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

The [!DNL Marketo Engage] source connection maps `unsubscribed` to `consents.marketing.email.val`. `TRUE` becomes `n`. `FALSE` results in no value, which [!DNL Journey Optimizer B2B Edition] treats as opted in.

>[!CAUTION]
>
>The fields use different value formats and meanings. For example, in [!DNL Marketo Engage] `unsubscribed = TRUE` means the person opted out, while in [!DNL Experience Platform] `val = n` means the person opted out. Map the values carefully.
>
>Because [!DNL Journey Optimizer B2B Edition] and [!DNL Marketo Engage] write to the same consent attribute, syncing on the attribute alone can cause the last update to overwrite earlier ones and create feedback loops. The following options avoid this by syncing from the unsubscribe event or from a single origin.

## Synchronization schedule {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition] and [!DNL Experience Platform] synchronize consent in the background on an asymmetric schedule:

* [!DNL Journey Optimizer B2B Edition] to [!DNL Experience Platform]: about every 4 hours
* [!DNL Experience Platform] to [!DNL Journey Optimizer B2B Edition]: about every 24 hours

[!DNL Marketo Engage] data that enters [!DNL Experience Platform] through a source connection streams in about every 15 minutes.

>[!NOTE]
>
>The latencies on this page are approximate values observed during testing. They are not service-level commitments.

## Alignment options {#align-options}

The following options cover both directions of synchronization. Options 1 and 2 send opt-outs from [!DNL Journey Optimizer B2B Edition] to [!DNL Marketo Engage]. Option 3 sends opt-outs from [!DNL Marketo Engage] to [!DNL Journey Optimizer B2B Edition] and also supports opt-in.

| | Option 1: Journey action | Option 2: Audience activation | Option 3: [!DNL Marketo Engage] unsubscribe page |
| --- | --- | --- | --- |
| Direction | [!DNL Journey Optimizer B2B Edition] to [!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition] to [!DNL Marketo Engage] | [!DNL Marketo Engage] to [!DNL Journey Optimizer B2B Edition] |
| Where the unsubscribe is captured | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| Approximate latency | About 30 minutes | About 24–48 hours | About 24 hours |

### Option 1: Journey action {#align-option-journey}

A [!DNL Journey Optimizer B2B Edition] person journey listens for the unsubscribe event and calls a [!DNL Marketo Engage] campaign directly. This option is the fastest, and it provides near real-time suppression. The change returns to [!DNL Experience Platform] through the existing [!DNL Marketo Engage] source connection.

![A person journey requests a [!DNL Marketo Engage] campaign to record an email unsubscribe and sync consent.](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**Data flow:**

1. A person unsubscribes through a [!DNL Journey Optimizer B2B Edition] email. This generates the `directMarketing.emailUnsubscribed` event, scoped by `mailingKey.sourceType`.
1. A person journey listens for the event and runs the **Request Campaign** action.
1. A trigger campaign in the production [!DNL Marketo Engage] instance runs a **Change Data Value** flow step that sets `unsubscribed` to `TRUE`.
1. The update returns to [!DNL Experience Platform] through the [!DNL Marketo Engage] source connection.

The unsubscribe also reaches [!DNL Experience Platform] directly through the background synchronization from [!DNL Journey Optimizer B2B Edition] (about 4 hours).

**Latency:** About 30 minutes. This includes [!DNL Journey Optimizer B2B Edition] to [!DNL Marketo Engage] (near real-time), the [!DNL Marketo Engage] smart campaign, and [!DNL Marketo Engage] to [!DNL Experience Platform] (about 15 minutes).

**What you set up:**

* In [!DNL Journey Optimizer B2B Edition]: the integration with the production [!DNL Marketo Engage] instance, the XDM event configuration for `emailUnsubscribed` (including `mailingKey.sourceType`), and a person journey with the **Request Campaign** action.
* In [!DNL Marketo Engage]: an operational program with a trigger campaign on **Request Campaign** that runs **Change Data Value**.

**Benefits:**

* Fastest of the three options.
* Scoped by `sourceType`, so only unsubscribes that originate in [!DNL Journey Optimizer B2B Edition] propagate.

**Considerations:** You must build and maintain a journey action and a receiving smart campaign.

### Option 2: Audience activation {#align-option-audience}

[!DNL Experience Platform] builds an audience from the unsubscribe event and activates it to [!DNL Marketo Engage]. The logic lives in [!DNL Experience Platform]. A time-based criterion is required to support opt-in.

![[!DNL Experience Platform] activates an unsubscribe audience to [!DNL Marketo Engage], where a campaign records opt-outs.](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**Data flow:**

1. A person unsubscribes through a [!DNL Journey Optimizer B2B Edition] email, and the unsubscribe event is sent to [!DNL Experience Platform].
1. In [!DNL Experience Platform], an audience is built on the unsubscribe event, using a time-based criterion for opt-in.
1. The audience is activated to [!DNL Marketo Engage] through the [!DNL Marketo Engage] destination.
1. A [!DNL Marketo Engage] smart campaign reads audience membership and sets `unsubscribed` to `TRUE`.

**Latency:** About 24–48 hours. This includes [!DNL Journey Optimizer B2B Edition] to [!DNL Experience Platform] (about 4 hours), [!DNL Experience Platform] batch segmentation (every 24 hours), activation (about 2 hours), the [!DNL Marketo Engage] smart campaign, and [!DNL Marketo Engage] to [!DNL Experience Platform] (about 15 minutes).

**What you set up:**

* In [!DNL Experience Platform]: an audience based on the unsubscribe event (not the shared consent attribute), a time-based criterion for opt-in, and a [!DNL Marketo Engage] destination with activation.
* In [!DNL Marketo Engage]: a smart campaign that reads audience membership and runs **Change Data Value**.

**Benefits:**

* Built on the event rather than the shared attribute, which avoids feedback loops.
* The time-based criterion removes people from the unsubscribe audience when they opt back in.

**Considerations:**

* Slower than the other options, because it depends on the batch segmentation schedule.
* More systems to align ([!DNL Journey Optimizer B2B Edition] to [!DNL Experience Platform], [!DNL Experience Platform] to [!DNL Marketo Engage], and [!DNL Marketo Engage] to [!DNL Experience Platform]).

### Option 3: [!DNL Marketo Engage] unsubscribe page {#align-option-marketo-page}

Instead of using a [!DNL Journey Optimizer B2B Edition] unsubscribe page, use the [!DNL Marketo Engage] unsubscribe page in your production instance. When a person unsubscribes, [!DNL Marketo Engage] sets the person's `unsubscribed` field to `TRUE`. The [!DNL Marketo Engage] source connection syncs the person record to [!DNL Experience Platform] and maps the field to the consent attribute. The background synchronization then passes the change to [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] unsubscribes update [!DNL Experience Platform] profiles to suppress journey emails.](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**Data flow:**

1. A person unsubscribes through the [!DNL Marketo Engage] unsubscribe page (or through a web form or CRM update). [!DNL Marketo Engage] sets `unsubscribed` to `TRUE` on the person record.
1. The [!DNL Marketo Engage] source connection syncs the person record to [!DNL Experience Platform] and maps `unsubscribed` to `consents.marketing.email.val` (set to `n`).
1. The background synchronization passes the updated consent attribute from [!DNL Experience Platform] to [!DNL Journey Optimizer B2B Edition].
1. The person is suppressed in [!DNL Journey Optimizer B2B Edition].

**Latency:** About 24 hours. This includes [!DNL Marketo Engage] to [!DNL Experience Platform] (about 15 minutes) and [!DNL Experience Platform] to [!DNL Journey Optimizer B2B Edition] (about 24 hours).

**What you set up:** The existing [!DNL Marketo Engage] unsubscribe options (email, web form, or CRM) and the existing [!DNL Marketo Engage] source connection in [!DNL Experience Platform].

**Benefits:**

* Reuses the existing source connection, so little new setup is needed.
* Provides one path for both unsubscribes and opt-in.

**Considerations:**

* Unsubscribes that occur on the [!DNL Marketo Engage] unsubscribe page are not included in [!DNL Journey Optimizer B2B Edition] email reports.
* Enforcement in [!DNL Journey Optimizer B2B Edition] takes about 24 hours, because of the background synchronization from [!DNL Experience Platform].

## Opt-in recommendation {#align-opt-in}

Keep opt-in on the [!DNL Marketo Engage] route. Re-consent originates in [!DNL Marketo Engage] and flows through the same source connection path as Option 3, rather than through a separate preference center built in [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] opt-ins update [!DNL Experience Platform] profiles to restore eligibility for journey emails.](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. A person opts back in through a [!DNL Marketo Engage] web form, or a sales representative updates the record in the CRM.
1. The [!DNL Marketo Engage] source connection syncs the person record to [!DNL Experience Platform]. With `unsubscribed` set to `FALSE`, the consent attribute is cleared, and the person is treated as opted in.
1. The person is eligible to receive email from [!DNL Journey Optimizer B2B Edition] again.

This route reuses existing setup, keeps a single origin for re-consent, and avoids writing the shared consent attribute from multiple systems, which is where overwrite and feedback-loop risks occur. If you use Option 2, also use the audience's time-based criterion so that people who opt back in drop out of the unsubscribe audience.
