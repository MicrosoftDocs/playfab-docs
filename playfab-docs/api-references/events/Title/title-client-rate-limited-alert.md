---
title: title_client_rate_limited_alert
author: joannaleecy
description: title_client_rate_limited_alert event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_client_rate_limited_alert

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Title/title-client-rate-limited-alert)

This event is triggered when a single IP address generates too many API calls to PlayFab and is throttled.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|AlertEventId|String|Unique identifier of the alert that triggered this event.|
|AlertState|[AlertStates](../data-types/alertstates.md)|State of the alert. Values include Triggered, Recovered, ReTriggered.|
|API|String|The PlayFab API that was called too frequently.|
|ErrorCode|String|Error message that was returned to the client.|
|GraphUrl|String|URL of an image graph of the counter that triggered the alert.|
|Level|[AlertLevel](../data-types/alertlevel.md)|Level of the alert. Values include Warn, Alert, Critical.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
