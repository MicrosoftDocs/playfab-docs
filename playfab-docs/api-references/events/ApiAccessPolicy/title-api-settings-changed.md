---
title: title_api_settings_changed
author: joannaleecy
description: title_api_settings_changed event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_api_settings_changed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/ApiAccessPolicy/title-api-settings-changed)

This event is triggered when an API Features setting is changed for the title.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|DeveloperId|String||
|PreviousSettingsValues|[APISettings](../data-types/apisettings.md)|Settings values before the change.|
|SettingsValues|[APISettings](../data-types/apisettings.md)|Settings values after the change.|
|UserId|String||

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
