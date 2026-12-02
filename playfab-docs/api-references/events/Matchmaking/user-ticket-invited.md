---
title: user_ticket_invited
author: anaislawson
description: user_ticket_invited event.
ms.author: anaislawson
ms.date: 02/10/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events, matchmaking
ms.localizationpriority: medium
---

# user_ticket_invited

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Matchmaking/user-ticket-invited)

This event is triggered when a user is invited to a ticket.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|QueueName|String|The name of the queue the ticket was created in.|
|TicketId|String|Id of the ticket that the user was invited to.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]