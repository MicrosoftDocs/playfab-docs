---
title: PlayerCustomPropertiesChangedDetails
author: ronnyparedes
description: PlayerCustomPropertiesChangedDetails data type.
ms.author: ronnyparedes
ms.date: 02/12/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# PlayerCustomPropertiesChangedDetails

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/playercustompropertieschangeddetails)

Details about a custom property change.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Name|String|The name of the custom property that was changed.|
|OperationType|[PlayerCustomPropertiesChangedOperationTypes](playercustompropertieschangedoperationtypes.md)|The operation that was performed.|
|Value|object|The last set value of the custom property.|
