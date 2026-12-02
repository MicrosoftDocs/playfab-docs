---
title: studio_created
author: joannaleecy
description: studio_created event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# studio_created

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/DeveloperIdentity/studio-created)

This event is triggered when a studio is created.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|CreatorAuthenticationId|String|Authentication provider's id for the user who created the studio|
|CreatorPlayFabId|String|PlayFab id of the user who created the studio|
|StudioName|String|Name of the new studio|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
