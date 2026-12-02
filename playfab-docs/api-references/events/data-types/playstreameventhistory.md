---
title: PlayStreamEventHistory
author: joannaleecy
description: PlayStreamEventHistory data type.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# PlayStreamEventHistory

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/playstreameventhistory)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|ParentEventId|String|The ID of the previous event that caused this event to be created by hitting a trigger.|
|ParentTriggerId|String|The ID of the trigger that caused this event to be created.|
|TriggeredEvents|Boolean|If true, then this event was allowed to trigger subsequent events in a trigger.|
