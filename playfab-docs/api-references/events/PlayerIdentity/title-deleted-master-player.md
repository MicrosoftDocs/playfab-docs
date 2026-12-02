---
title: title_deleted_master_player
author: joannaleecy
description: title_deleted_master_player event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_deleted_master_player

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/PlayerIdentity/title-deleted-master-player)

This event is triggered when a GDPR delete is finished.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|MetaData|String|Identifying information for title entered by developer.|
|PlayerId|String|Master Player ID who was deleted.|
|ReceiptId|String|Receipt ID of the delete that has been finished.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
