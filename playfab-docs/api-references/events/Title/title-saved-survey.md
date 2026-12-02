---
title: title_saved_survey
author: joannaleecy
description: title_saved_survey event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_saved_survey

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Title/title-saved-survey)

This event is triggered when a game's survey is saved.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Genre|String|Title Genre|
|Monetization|[]|Array of Monetization methods used by the Title|
|Platforms|[]|Array of Platforms used by the Title|
|PlayerModes|[]|Array of PlayerModes used by the Title|
|TitleName|String|Name of the Title|
|TitleWebsite|String|Website for the Title|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
