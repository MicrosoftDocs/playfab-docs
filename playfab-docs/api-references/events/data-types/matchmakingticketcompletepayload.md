---
title: MatchmakingTicketCompletePayload
author: joannaleecy
description: MatchmakingTicketCompletePayload data type.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# MatchmakingTicketCompletePayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/matchmakingticketcompletepayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|CancellationReason|String|If the ticket result is "Canceled" then this string provides the reason why the ticket was canceled otherwise it is null. The possible list of values are "User", "Service", "Internal", "Timeout".|
|CompletionTime|DateTime|Time at which this ticket was completed.|
|CreationTime|DateTime|Time at which this ticket was created.|
|QueueName|String|The name of the queue the ticket was created in.|
|Result|String|The final state of the ticket. It could be "Matched" or "Canceled".|
|SubmissionTime|DateTime|Time at which this ticket was submitted into the matchmaking queue.|
|TicketEntities|[EntityKey](entitykey.md)|The list of entities that are part of this ticket.|
|TicketId|String|Id of the ticket that was completed.|
