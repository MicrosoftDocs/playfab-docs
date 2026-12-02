---
title: title_added_cloudscript
author: joannaleecy
description: title_added_cloudscript event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_added_cloudscript

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/CloudScript/title-added-cloudscript)

This event is triggered when new CloudScript is uploaded to PlayFab.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|DeveloperId|String||
|Published|Boolean|Whether the CloudScript that was uploaded is live.|
|Revision|int32|Revision number of the CloudScript file that was added.|
|ScriptNames|[]|Names of the individual script files modified. Currently this is just 'CloudScript.js' but later we'll support multiple files.|
|UserId|String||
|Version|int32|Version number of the CloudScript file that was added.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
