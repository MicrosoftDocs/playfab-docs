---
title: title_queue_config_updated
author: anaislawson
description: title_queue_config_updated event.
ms.author: anaislawson
ms.date: 02/10/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events, matchmaking
ms.localizationpriority: medium
---

# title_queue_config_updated

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Matchmaking/title-queue-config-updated)

This event is triggered when a queue config is changed.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Deleted|Boolean|Was the queue config deleted.|
|DeveloperId|String||
|MatchQueueName|String|Name of the queue config that was updated.|
|UserId|String||

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
