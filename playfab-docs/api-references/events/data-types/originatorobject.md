---
title: OriginatorObject
author: valexao
description: OriginatorObject data type.
ms.author: vorelien
ms.date: 01/21/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# OriginatorObject

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/originatorobject)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Id|String|Source of the Playstream event - will be PlayFab if the event originated from us.|
|Type|String|The type of the source of this event. List of possible values found here: [SourceType](../data-types/sourcetype.md)|